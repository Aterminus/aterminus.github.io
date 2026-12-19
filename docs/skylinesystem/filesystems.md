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

`skyext4_core.{h,cpp}` 是不依赖内核服务的磁盘格式核心，宿主测试可以直接把它和一份临时镜像文件编在一起跑；`ext4_api.cpp` 负责把它接到内核的挂载点表、全局锁和 `kmod` 文件操作表上，挂载前把 `RTC::ToUnixTime()` 作为时钟回调注入核心，宿主测试则注入固定时钟。

核心覆盖范围：

- 超级块与块组描述符的 32 位/64 位字段解析，块大小、inode 大小、每组块数、位图位置都按卷上实际值算；格式化器写入 64 字节组描述符和完整功能位，支持多个块组，每组备份超级块和组描述符。
- 位图按块组分配、回收，文件写完后同步 inode 的块计数、512 字节扇区计数和大小；`skyext4_stats()` 除几何信息外还返回 `desc_size`、三个功能位字段和只读状态。
- extent 树深度 0/1/2 的查找、插入、叶分裂和根扩展，连续写会合并成一个 extent：连续写 300 个块只占 300 个数据块；1361 个互不相邻的 extent 会形成深度 2 的树（8 个叶块加 1 个索引块）。经典直接块/单级/双级/三级间接块仍可只读和释放。
- 线性目录项和 dx root/leaf 目录扫描，目录项追加、目录块扩容、递归建目录、`unlink`、`rmdir`；目录删除后回收数据块并维护父目录链接计数。
- `rename` 支持文件与目录在同一目录或跨目录移动，覆盖目标文件或空目录，拒绝把目录移进自身子树（返回 `SK_E_INVAL`），目标为非空目录时返回 `SK_E_NOTEMPTY`，目标类型冲突返回 `SK_E_ISDIR` 或 `SK_E_NOTDIR`。
- 硬链接共享 inode 并维护链接计数；符号链接支持短路径内联和跨块目标，`readlink` 返回原始目标，`stat(..., follow=1)` 跟随符号链接，`follow=0` 返回链接本身。
- `truncate` 支持任意收缩和增长，收缩回收不再使用的 extent/间接块，增长用稀疏洞补齐；稀疏写跳过未写区间，读洞返回全零，`seek` 可以越过文件末尾。
- `chmod`、`chown`、`utimens` 更新权限、属主和 atime/mtime/ctime，时间戳使用 ext4 的 64 位秒字段，`SKY_EXT4_TIME_NOW` 哨兵取当前时钟；新建和修改路径都会写入时间戳。
- 挂载时清掉 `INCOMPAT_RECOVER` 标志并把 `s_state` 置为 1，卸载时写回超级块、组描述符和两份位图。
- `skyext4_format(dev, blocks)` 是原创的格式化器，只给宿主测试和镜像冒烟用，不参与正常启动路径。当前格式化器固定 4096 字节块、256 字节 inode，最多 64 个块组。

内核适配层 `ext4_api.cpp` 维护 16 个设备上下文槽位，向 `HMapS_MP` 注册 `FS_EXT4` 挂载点，提供 `ext4_kernel_init/umount`、`mount_point_stats`、`fopen2/fclose/...` 和 `IdentifyExtx` 探测入口。新增的 `ext4_stat/truncate/unlink/rmdir/rename/link/symlink/readlink/chmod/chown/utimens/set_clock` 全部用 `SkyFsLock g_skyext4_lock` 包住，并把核心返回的正 errno 转成负 errno。

当前边界：没有实现 `metadata_csum`，校验真实镜像和 CI 建卷时使用 `mkfs.ext4 -O ^metadata_csum`；日志重放不在核心范围内。宿主测试已用 `e2fsck -fn` 检查格式化器生成的镜像。

### 2.2 SkyFAT 原创实现

`skyfat_core.{h,cpp}` 负责 FAT12/16/32 的 BPB 解析、簇链、目录项和元数据操作，`fat_api.cpp` 把它挂到 VFS 的 `FS_FATFS` 槽位，挂载前注入 `RTC::ToUnixTime()` 时钟回调。

- BPB 里每扇区字节数、每簇扇区数、保留扇区、FAT 副本数、根目录项数、总扇区数都按卷读取，按 FAT 表项宽度自动判断 FAT12/16/32；格式化按指定宽度写出规范引导扇区、FAT 表、根目录和根目录卷标项，FAT32 同时写备份引导扇区（第 6 扇区）、FSInfo（第 1 扇区）及其备份（第 7 扇区）。
- FAT 表项读写同步卷上所有 FAT 副本；分配器带循环扫描提示并维护空闲簇计数，FSInfo 的空闲计数和下一空闲提示随分配/释放同步到主备两份。挂载时读取 FSInfo，签名无效或计数未知时退回逐项扫描 FAT。
- VFAT 长名支持读写：UTF-8 与 UTF-16LE 双向转换包含代理对，名称上限 255 个 UTF-16 码元且不超过 255 个 UTF-8 字节；最多使用 20 个 LFN 槽位，写入 LFN 序列号、结束标记和短名校验和，读取时按校验和与 LFN 序号解析。
- 精确 8.3 名称保留 NT 大小写标志（`0x08`/`0x10`）并在读取时还原大小写；混合大小写或非 ASCII 长名生成 `PREFIX~N.EXT` 唯一短名别名，自动避开已有名称。目录槽位分配支持跨簇连续分配，簇用完后自动追加；删除目录项时同步删除关联的 LFN 槽位和短名槽位。
- `skyfat_stat`、`skyfat_statfs`、`skyfat_truncate`、`skyfat_unlink`、`skyfat_rmdir`、`skyfat_rename`、`skyfat_set_attr`、`skyfat_utime`、`skyfat_check` 已实现并在 `skyfat.h` 暴露 `fatfs_*` 锁封装。`skyfat_statfs` 返回几何信息、总簇/空闲簇、空闲字节、卷标和只读状态。
- 文件语义：`skyfat_seek` 允许越过文件末尾到 32 位上限，稀疏写把旧末尾到写入位置之间补零，新分配簇自动清零；`truncate` 可收缩或增长，释放或补齐簇链并清零旧尾和末簇空隙；只读属性拒绝写入、截断和删除；`O_TRUNC`/`O_APPEND` 会更新访问时间、修改时间和创建时间字段。
- 时间戳按 DOS 日期时间与 Unix 秒互转，范围 1980 至 2107 年，修改时间 2 秒粒度，访问时间存日期；目录项完整读写创建、修改、访问字段，`skyfat_utime` 支持 `SKY_FAT_TIME_NOW` 哨兵。
- `rename` 支持同目录/跨目录、覆盖目标文件或空目录、仅大小写改名、长名改短名和目录移动；移动目录时更新新父目录的 `..`，根目录直属目录的 `..` 簇号写 0（FAT32 也不指向根簇本身），路径解析里的 `.` 和 `..` 同样能回到根目录；禁止目录移入自身子树返回 `SK_E_INVAL`，覆盖非空目录返回 `SK_E_NOTEMPTY`，类型冲突返回 `SK_E_ISDIR`/`SK_E_NOTDIR`。
- 一致性检查 `skyfat_check(mount, repair, &issues)` 检查链交叉、循环、孤儿簇、坏簇、文件大小超过簇链容量、空闲计数不一致以及 FSInfo 签名/计数；修复会清零孤儿簇、修正大小、重算空闲计数并同步主备 FSInfo。问题位掩码定义在 `skyfat_core.h`。
- `skyfat_format(dev, bits, total_sectors)` 按指定 FAT 位宽构造可挂载卷，根目录写入与引导扇区一致的卷标项，目录遍历隐藏卷标项；宿主测试用它验 FAT12/16/32 三条路径。

`fat_api.cpp` 向挂载点表注册 `FS_FATFS`，`fs_fatfs.cpp` 从原来的空桩改成真正调用 `fatfs_kernel_init/umount` 的组件，并导出 `kernel.fs.fatfs.v1` 契约；所有新核心操作都有 `fatfs_*` 锁封装并返回负 errno。当前边界：文件名最多 255 个 UTF-8 字节；`skyfat_rename` 在删除目标后新目录项创建失败时没有完整回滚；已打开的 `SkyFatFile` 在文件被改名后仍保留旧槽位偏移；`SKY_FAT_CHK_LFN` 位已预留但检查器暂未使用。`sys_mkdir` 和 `sys_readdir` 系统调用仍只接受 `FS_EXT4` 挂载点，SkyFAT 的建目录和遍历已经在内核适配层与宿主测试中打通，但还没有扩到这两个系统调用。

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

- 宿主套件：`tests/fs/ext4_test.cpp` 覆盖 2048 块和 33000 块两种临时卷，包含深度 2 extent 树（1361 个不连续 extent 形成 8 个叶块加 1 个索引块）、300 块连续写合并、33000 块双块组与 64 字节组描述符、70000 字节跨 extent 读写、180 个目录项、稀疏写与洞读、`truncate` 收缩回收、`chmod`/`chown`/`utimens`、硬链接、符号链接、`rename` 与卸载重挂。`tests/fs/fat_test.cpp` 对 FAT12（4096 扇区）、FAT16（10000 扇区）、FAT32（70000 扇区）各跑基础读写和现代路径：UTF-8 目录、混合大小写与 emoji 长文件名、`PREFIX~N` 短名冲突、只读属性阻塞、时间戳、文件与目录重命名和 `..` 更新、跨簇 40 个 LFN 长名目录、重挂载持久化、FAT32 FSInfo/备份引导同步、损坏注入修复以及只读挂载拒绝写入。命令：`cd tests && make -B skyfs && ./bin/skyext4_test && ./bin/skyfat_test`，输出 `SKYEXT4 HOST TEST PASS`、`SKYFAT HOST TEST PASS`。
- 外部工具校验：`skyext4_format()` 生成的镜像经 `e2fsck -fn` 检查；用独立格式化程序分别生成 FAT12（4096 扇区）、FAT16（10000 扇区）、FAT32（70000 扇区）镜像，写入含中文长文件名、重命名和截断后的内容后，`fsck.vfat -n -v` 三种卷的退出码都是 0。
- 真实镜像冒烟：`tests/fs/ext4_image_check.cpp` 在 `disk.img` 副本上执行挂载、读文件、写文件，确认原创核心能解析真实的 ext4 布局。
- 内核构建：`make kernel -j4` 通过；`fs_ext4.ko` 能解析出 `ext4_kernel_init`、目录、元数据和探测符号，`fs_fatfs.ko` 能解析出 `fatfs_kernel_init`、`fatfs_stat`、`fatfs_check` 和 `IdentifyFat`；`make -C kernel SS_BUILD_DIR="$PWD" modules-check` 全部 `[OK]`；`make SkylineSystem-x86_64.iso -j2` 构建成功；`sh res/scripts/test/qemu_smoke.sh --wait 180 --disk disk.img` 以 `qemu-smoke: PASS` 结束（249 个内核导出、43/44 个启动模块就绪、无停滞看门狗/异常/恐慌）。
- 持续集成：`.github/workflows/ci.yml` 的 `host-suites` 作业已加入 `make -B skyfs && ./bin/skyext4_test && ./bin/skyfat_test`，`kernel-build` 作业的全量构建、模块门禁和 QEMU 冒烟覆盖内核侧改动；`spdx` 作业的 `tools/bin/check_spdx` 报告 1495/1495 个文件全覆盖。

## 7. 当前状态

- SkyExt4 和 SAF 能用：`/mp/` 能挂载并加载 `desktop.elf`、`hw.elf`，读写路径通过宿主测试、`e2fsck` 外部检查和真实镜像冒烟；现代元数据、extent 深度 2、稀疏文件和目录操作已同步到内核适配层。
- SkyFAT 已接入 VFS 挂载层并注册 `FS_FATFS`，核心读写和现代目录/元数据/检查接口通过 FAT12/16/32 宿主测试与 `fsck.vfat` 外部检查；`sys_mkdir`/`sys_readdir` 还没放开到 FAT 挂载点。
- lwIP 接上了（e1000 82574L 加 DHCP/ICMP ping/TCP，经 `NetStackInit` 较晚拉起），见 [network.md](network.md)。
- 分区层在休眠。`USE_VIRT_IMAGE` 让分区管理器跳过偏移计算，ext4 直接读裸 LBA；MBR/GPT 解析有，但没生效。
- 真机磁盘兼容性还在反复。README 说现阶段不要上真机，这句仍然算数。