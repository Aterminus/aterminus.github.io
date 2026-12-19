<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 文件系统栈

源码：`kernel/modules/common/fs/`（`fc.cpp` 文件缓存、`fd.cpp` 描述符、`saf/`、`skyext4/`、`skyfat/`），`kernel/include/fs/sky*.h`（原创磁盘格式核心与挂载适配头），`kernel/modules/common/drivers/`（块设备）。

## 1. 栈

```
syscall FOPEN/FREAD/FWRITE/... (0..5)
        ↓
fd.cpp        分片红黑树 fd 分配器（线性探测）
        ↓
VFS / mount    哈希表挂载点解析（HMapS_MP）
        ↓
┌─────────────┬────────────────────────────┬────────────────┐
│ SAF         │ SkyExt4（ext4）             │ SkyFAT（FAT）   │
│ 只读归档     │ 原创读写实现，extent/位图/GDT│ 原创读写实现    │
│             │ 挂载在 /mp/                 │ FAT12/16/32     │
└─────────────┴────────────────────────────┴────────────────┘
        ↓
块设备抽象（SkyBlkDev / Disk_Interfaces）
        ↓
NVMe / AHCI / USB MSC（ATA/ATAPI/RAM disk 未注册）
```

## 2. 支持哪些

| 文件系统 | 角色 | 实现 |
|---|---|---|
| SkyExt4 | 根、`/mp/`，挂在 `sata0` | 本仓库原创，源码在 `kernel/modules/common/fs/skyext4/`；旧的 lwext4 源码和头目录已删除 |
| SkyFAT | 可移动介质与 FAT 互操作 | 本仓库原创，源码在 `kernel/modules/common/fs/skyfat/`；旧的 FatFs 源码和头目录已删除 |
| SAF | 启动期资源打包（只读归档） | 移植自 [chocabloc/saf](https://github.com/chocabloc/saf)，见 `fs/saf/`；镜像在 `programs/programs.saf`、`res/saf/` |

启动时 `ext4_kernel_init("sata0", "/mp/", 0)` 失败就直接 `hcf()`。没有根文件系统就不启动。

### 2.1 SkyExt4 原创实现

`skyext4_core.{h,cpp}` 是不依赖内核服务的磁盘格式核心，宿主测试可以直接把它和一份临时镜像文件编在一起跑；`ext4_api.cpp` 负责把它接到内核的挂载点表、全局锁和 `kmod` 文件操作表上。

核心覆盖范围：

- 超级块与块组描述符的 32 位/64 位字段解析，块大小、inode 大小、每组块数、位图位置都按卷上实际值算；
- 块位图与 inode 位图的分配、回收和写回，文件写完后同步更新 inode 的块计数与大小；
- extent depth 0 与 depth 1 的读写路径，以及经典直接块/单级/双级/三级间接块的只读与释放；
- 线性目录项和 dx root/leaf 目录扫描，目录项追加、目录块扩容与递归建目录；
- `O_CREAT`、`O_EXCL`、`O_TRUNC`、`O_APPEND` 打开语义，`read/write/seek/fstat/close`，数据按 4 KiB 块补齐并写回；
- 挂载时清掉 `INCOMPAT_RECOVER` 标志并把 `s_state` 置为 1，卸载时写回超级块、组描述符和两份位图；
- `skyext4_format(dev, blocks)` 是原创的格式化器，只给宿主测试和镜像冒烟用，不参与正常启动路径。

内核适配层 `ext4_api.cpp` 维护 16 个设备上下文槽位，向 `HMapS_MP` 注册 `FS_EXT4` 挂载点，提供 `ext4_kernel_init/umount`、`mount_point_stats`、`fopen2/fclose/...` 和 `IdentifyExtx` 探测入口。挂载和文件操作共用全局 `SkyFsLock g_skyext4_lock`。

### 2.2 SkyFAT 原创实现

`skyfat_core.{h,cpp}` 负责 FAT12/16/32 的 BPB 解析、簇链和目录项操作，`fat_api.cpp` 把它挂到 VFS 的 `FS_FATFS` 槽位。

- BPB 里每扇区字节数、每簇扇区数、保留扇区、FAT 副本数、根目录项数、总扇区数都按卷读取，按 FAT 表项宽度自动判断 FAT12/16/32；
- FAT 表项读写会同步卷上所有 FAT 副本；簇链分配、释放、清零和遍历共用同一套分配器；
- 支持 8.3 短名与 VFAT 长名目录项的读取，查找不区分大小写，目录遍历返回短名和长名；
- 支持递归建目录，文件创建、截断、追加、读写、定位和关闭，目录项跨扇区时自动延展；
- `skyfat_format(dev, bits, total_sectors)` 按指定 FAT 位宽构造一份可挂载的卷，宿主测试用它验 FAT12/16/32 三条路径。

`fat_api.cpp` 向挂载点表注册 `FS_FATFS`，`fs_fatfs.cpp` 从原来的空桩改成真正调用 `fatfs_kernel_init/umount` 的组件，并导出 `kernel.fs.fatfs.v1` 契约。当前边界：`sys_mkdir` 和 `sys_readdir` 系统调用仍只接受 `FS_EXT4` 挂载点；SkyFAT 的建目录和遍历已经在内核适配层与宿主测试中打通，但还没有扩到这两个系统调用。

### 2.3 挂载锁：SkyFsLock

多核环境下，一次文件读写可能同时从多个 CPU 进入同一份文件系统核心。这里没有用裸自旋锁，而是 `kernel/include/fs/skyfslock.h` 里的 `SkyFsLock`：

- 记录持有线程、递归深度和关中断标志，同一线程重入时只加深度；
- 另一个 CPU 已经持锁时，当前 CPU 先恢复中断再调用 `Schedule::Yield()` 让出时间片，避免持锁者等一个被自己挡住的时间片；
- 唤醒后重新检查持有者，拿到锁才进入核心。

早期适配层用裸 `spinlock_t` 时，QEMU 里出现过 `STALL WATCHDOG` 和 `Yield under spinlock`，CPU 0 卡在 `fs_read` 等锁，另一个 CPU 持锁回到用户态。换成 `SkyFsLock` 后，挂载点并发访问不再把调度器卡死。

### 2.4 SAF

SAF（Simple Archive Format）是只读树状归档，思路上接近 initramfs：镜像本身就是一棵带偏移值的目录树，内核按路径就能取文件，不需要块设备。这是 [chocabloc/SAF](https://github.com/chocabloc/saf) 的移植，不是自创格式——见根 README 的致谢列表。

镜像布局（`fs/saf/saf.h`）：

```
#define MAGIC_NUMBER 0x766863726c706d73   // per-node header check

// node header: magic | len | name[256] | flags(bit0=IS_FOLDER)
// file node: hdr + size + addr(content offset within the image)
// directory node: hdr + num_children + children[](array of child-node offsets)
```

- `initrd_mount(image)` 把镜像包成 VFS 的 `initrdMount` 并挂上。
- `initrd_find(path, base, cur)` 递归走 `children[]` 偏移树解析路径。
- `open/read/dir_at` 回调全走 VFS 接口，和 SkyExt4、SkyFAT 在同一层派发。
- 用途是把挂盘之前就要用的 ELF、字体和资源塞进 ISO 或硬盘镜像里。

## 3. per-CPU 文件缓存（fc.cpp）

每个 CPU 起来时分配一个 `file_cache_cpu_t`——BSP 和 AP 都在 `smp.cpp` 里做——并带一个回写回调：

```c
int32_t file_cache_writeback_callback(const uint8_t *key, uint32_t key_len,
                                      void *data, size_t data_len);
```

- 每个核算自己最近碰过的文件块，少重复读 NVMe/AHCI。
- 脏页回写走注册的回调（`file_cache_writeback_callback`，返回契约 0=成功，负=失败）。写这一节那会儿机制在但不在生产路径上——当时写是写穿加跨核失效广播，`file_cache_fsync` 没人调。后来 [fc-semantics.md](fc-semantics.md) 的审计发现 `sys_fclose` 和进程退出都会刷盘，两处说法打架时以那份文档为准。
- 命中路径查条目状态（INVALID 的条目不再命中），写后跨核失效广播是后加的，修掉了读到旧数据的问题。CRC 只覆盖前 256 字节。
- 形状和 per-CPU 页缓存、per-CPU SLAB 空闲链一样：把争用压到本核，各核只在批量对账时碰头。

## 4. 块设备

`drivers/Disk_Interfaces/` 把「能随机读写的盘」收敛成一个接口，文件系统不用关心底下是哪条总线。`kernel/include/fs/skyblkdev.h` 是原创文件系统核心用的最小块设备接口：一个上下文指针、读回调、写回调和总扇区数，宿主测试用 `pread/pwrite` 填这三个回调，内核适配层则转给真实磁盘驱动。

- `sata/`：SATA 磁盘接口。
- `ram/`：RAM 盘。实现有，但从不注册；别把它当成无盘启动支持。
- 真总线驱动：`ahci/`、`nvme/`、USB `msc`。`ata/`、`atapi/` 是没注册的死代码。

## 5. 分区

`kernel/modules/common/partition/`：`mbrgpt.cpp`（MBR/GPT 识别）、`identfstype.cpp`（探测各分区上的文件系统类型）、`mgr.cpp`（分区管理器）。`identfstype.cpp` 里 ext4 和 FAT 的识别都调用原创探测函数 `IdentifyExtx` / `IdentifyFat`。

## 6. 测试与验证

- 宿主套件：`tests/fs/ext4_test.cpp` 在 2048 个 4 KiB 块的临时卷上验格式化、挂载、统计、递归建目录、70000 字节跨 extent 写读、追加、截断、180 个目录项和卸载重挂；`tests/fs/fat_test.cpp` 对 FAT12（4096 扇区）、FAT16（10000 扇区）、FAT32（70000 扇区）各跑一遍格式化、挂载、目录、5000 字节写读、大小写不敏感查找、追加截断、30 个目录项和重挂。命令：`cd tests && make -B skyfs && ./bin/skyext4_test && ./bin/skyfat_test`，输出 `SKYEXT4 HOST TEST PASS`、`SKYFAT HOST TEST PASS`。
- 真实镜像冒烟：`tests/fs/ext4_image_check.cpp` 在 `disk.img` 副本上执行挂载、读文件、写文件，确认原创核心能解析真实的 ext4 布局。
- 内核构建：`fs_ext4.ko` 能解析出 `ext4_kernel_init`、目录和探测符号，`fs_fatfs.ko` 能解析出 `fatfs_kernel_init` 和 `IdentifyFat`；`modules-check` 全部 `[OK]`；`qemu_smoke.sh --wait 120 --disk disk.img` 以 `qemu-smoke: PASS` 结束（249 个内核导出）。
- 持续集成：`.github/workflows/ci.yml` 的 `host-suites` 作业已加入 `make -B skyfs && ./bin/skyext4_test && ./bin/skyfat_test`，`kernel-build` 作业的全量构建、模块门禁和 QEMU 冒烟覆盖内核侧改动。

## 7. 当前状态

- SkyExt4 和 SAF 能用：`/mp/` 能挂载并加载 `desktop.elf`、`hw.elf`，读写路径通过宿主测试与真实镜像冒烟。
- SkyFAT 已接入 VFS 挂载层并注册 `FS_FATFS`，核心读写通过 FAT12/16/32 宿主测试；`sys_mkdir`/`sys_readdir` 还没放开到 FAT 挂载点。
- lwIP 接上了（e1000 82574L 加 DHCP/ICMP ping/TCP，经 `NetStackInit` 较晚拉起），见 [network.md](network.md)。
- 分区层在休眠。`USE_VIRT_IMAGE` 让分区管理器跳过偏移计算，ext4 直接读裸 LBA；MBR/GPT 解析有，但没生效。
- 真机磁盘兼容性还在反复。README 说现阶段不要上真机，这句仍然算数。