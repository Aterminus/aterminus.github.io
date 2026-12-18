<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 文件系统栈

源码：`kernel/modules/common/fs/`（`fc.cpp` 文件缓存、`fd.cpp` 描述符、`saf/`、`fatfs/`、`lwext4/`），`kernel/modules/common/drivers/`（块设备）。

## 1. 栈

```
syscall FOPEN/FREAD/FWRITE/... (0..5)
        ↓
fd.cpp        分片红黑树 fd 分配器（线性探测）
        ↓
VFS / mount    哈希表挂载点解析
        ↓
┌─────────────┬────────────────────────────┬────────────────┐
│ SAF         │ lwext4 (ext4)              │ fatfs          │
│ 只读归档     │ 真正的磁盘文件系统           │ FAT（桩）       │
│             │ （带日志的读写）             │ 未接通          │
└─────────────┴────────────────────────────┴────────────────┘
        ↓
块设备抽象（blockdev / Disk_Interfaces）
        ↓
NVMe / AHCI / USB MSC（ATA/ATAPI/RAM disk 未注册）
```

## 2. 支持哪些

| 文件系统 | 角色 | 实现 |
|---|---|---|
| ext4 | 根、`/mp/`，挂在 `sata0` | 移植自 [lwext4](https://github.com/gkostka/lwext4)，带自己的日志、extent 和位图代码 |
| FAT | 可移动介质/互操作，目前不可用 | fatfs 移植过来了，但 `diskio.cpp` 胶水是返回 RES_ERROR 的桩；见根 README 的功能表 |
| SAF | 启动期资源打包（只读归档） | 移植自 [chocabloc/SAF](https://github.com/chocabloc/saf)，见 `fs/saf/`；镜像在 `programs/programs.saf`、`res/saf/` |

启动时 `ext4_kernel_init("sata0", "/mp/", 0)` 失败就直接 `hcf()`。没有根文件系统就不启动。

### SAF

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
- `open/read/dir_at` 回调全走 VFS 接口，和 ext4、FAT 在同一层派发。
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

`drivers/Disk_Interfaces/` 把「能随机读写的盘」收敛成一个接口，文件系统不用关心底下是哪条总线。

- `sata/`：SATA 磁盘接口。
- `ram/`：RAM 盘。实现有，但从不注册；别把它当成无盘启动支持。
- 真总线驱动：`ahci/`、`nvme/`、USB `msc`。`ata/`、`atapi/` 是没注册的死代码。

## 5. 分区

`kernel/modules/common/partition/`：`mbrgpt.cpp`（MBR/GPT 识别）、`identfstype.cpp`（探测各分区上的文件系统类型）、`mgr.cpp`（分区管理器）。

## 6. 当前状态

- ext4 和 SAF 能用：挂载后能加载 `desktop.elf` / `hw.elf`。FAT 没接通。
- lwIP 接上了（e1000 82574L 加 DHCP/ICMP ping/TCP，经 `NetStackInit` 较晚拉起），见 [network.md](network.md)。
- 分区层在休眠。`USE_VIRT_IMAGE` 让分区管理器跳过偏移计算，ext4 直接读裸 LBA；MBR/GPT 解析有，但没生效。
- 真机磁盘兼容性还在反复。README 说现阶段不要上真机，这句仍然算数。