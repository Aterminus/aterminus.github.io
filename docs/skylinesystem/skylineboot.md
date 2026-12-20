<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# SkylineBoot 引导器

源码：`boot/`、`kernel/include/boot/skyboot.h`、`tools/mkfat.c`、`tools/mkbootdisk.c`。

SkylineBoot 是树内的 x86_64 引导器，不再依赖外部预编译引导器。同一套代码同时出 BIOS 和 UEFI 两个版本，既能按原生 SBP v1 启动 SkylineSystem 内核，也能按 Multiboot1/2 引导 ELF32 内核。当前只支持 x86_64；其他架构构建 ISO/HDD 时顶层 Makefile 会直接报错。

| 项 | 当前值 |
|---|---|
| 原生协议 | SBP v1：`SKYBOOT_MAGIC = 0x31544F4F42594B53`（小端字节为 `SKYBOOT1`）、`SKYBOOT_VERSION = 1` |
| 引导器名字 | `SkylineBoot 1.0`（`SKYBOOT_BOOTLOADER_NAME`） |
| 固件 | 传统 BIOS（MBR 硬盘、El Torito 光盘）、UEFI x86_64（`BOOTX64.EFI`） |
| 引导协议 | 原生 SBP v1、Multiboot1、Multiboot2 |
| 文件系统 | FAT12/16/32、ISO9660，只读 |
| 配置 | `/boot/skyboot.cfg`，最多 6 个入口、每个入口最多 8 个模块 |
| 内核镜像 | ELF64 `ET_EXEC` / `ET_DYN`（`R_X86_64_RELATIVE`、`R_X86_64_64`、`R_X86_64_GLOB_DAT` 重定位；`ET_DYN` 且 `kaslr` 开启时随机选 2 MiB 对齐 slide） |
| 内存模型 | 4 级页表；恒等映射 + HHDM，基址 `0xffff888000000000` |

## 1. 目录与启动主线

```text
boot/
├── include/boot.h        公共类型、低内存布局、各平台钩子
├── common/
│   ├── util.c            字符串/内存/snprintf 等最小运行时
│   ├── console.c         串口 + 帧缓冲文字控制台
│   ├── font_data.c       内嵌 8x16 字体
│   ├── memory.c          原始内存图、保留区、boot_alloc、最终内存图
│   ├── fs.c              FAT12/16/32 与 ISO9660 只读解析
│   ├── config.c          /boot/skyboot.cfg 解析与默认入口
│   ├── elf.c             ELF64 原生加载、ELF32 Multiboot 加载
│   ├── paging.c          恒等映射、HHDM、内核 4 KiB 映射
│   ├── acpi.c            从 RSDP 找 MADT，枚举 LAPIC ID
│   ├── ap.c              AP 停泊页、INIT/SIPI、MP 表
│   ├── ap_trampoline.asm 实模式 → 长模式停泊代码（4 KiB）
│   ├── multiboot.c       Multiboot1/2 信息块
│   └── handoff.c         主流程：菜单、加载、组内存图、交接
├── bios/
│   ├── stage1.asm        512 字节 MBR / El Torito 引导扇区
│   ├── stage2_head.asm   16 位入口：E820、VBE、进 32 位、BIOS 调用门
│   ├── start32.asm       32 位入口、端口/MSR 辅助、进长模式
│   ├── platform_bios.c   BIOS 平台实现
│   └── linker.ld         32 位引导加载器链接脚本
├── uefi/
│   ├── efi.h             手写的 UEFI 结构体/函数表定义
│   ├── platform_uefi.c   UEFI 平台实现
│   ├── helpers.asm       MS ABI 辅助、切 GDT/CR3、进 Multiboot 存根
│   └── mb_stub.asm       32 位兼容模式存根（退出长模式/分页）
└── Makefile              构建 BIOS 与 UEFI 产物到 boot/build/
```

两个固件最终都汇到 `boot/common/handoff.c` 的 `boot_main()`：

```text
固件
 ├─ BIOS: stage1(0x7C00) → stage2(0x8000) → 32 位 C 加载器(0xA000)
 └─ UEFI: BOOTX64.EFI（PE32+，基址 0x10000000）
          ↓
boot_main()
  serial_init → platform_init → console_init → boot_mem_init
  → cfg_load(/boot/skyboot.cfg) → select_entry（有超时/多入口才显示菜单）
  → 扫描块设备，找到入口指定的 kernel
  → skyline:   elf64_load_native → 加载模块 → ACPI/AP → 建页表/内存图 → SBP v1 交接
  → multiboot: ELF32 加载到 4 GiB 以下 → Multiboot1/2 信息块 → 32 位入口
```

## 2. BIOS 链路

### 2.1 stage1 与 stage2 头部

`stage1.asm` 编出来正好 512 字节，既当 MBR 也当 El Torito 引导镜像的开头。偏移 8 留了 56 字节的 Boot Info Table：

- ISO：`xorriso -boot-info-table` 回填 `bi_pvd`、`bi_file`、`bi_length` 等字段；
- 硬盘：`tools/mkbootdisk` 回填，`bi_pvd = 0`，单位按 512 字节计。

stage1 打开快速 A20，用 `INT 13h AH=42` 从引导设备读 stage2 到物理 `0x8000`，然后 `jmp 0x0000:0x8000`。光驱分支的读单位是 2048 字节，硬盘分支是 512 字节；每次最多搬 32 KiB，目标地址按 16 字节段对齐。

`stage2_head.asm` 占 8 KiB，开头是 16 位实模式初始化：

- 保存启动盘号；
- 收集 E820 内存图到 `0x1000`，最多 64 项，每项 24 字节；
- 查 VBE 控制器信息（`0x2000`）和模式信息（`0x2200`），只选 32bpp、直接色（内存模型 6）、线性帧缓冲非零且非 `0xFFFFFFFF` 的模式；优先级是 1024×768，其次 ≥800×600，再次 ≥640×480；
- 切到 32 位平坦保护模式，跳到 `0xA000` 的 C 加载器。

实模式调用靠 `bios_thunk32`（`0x8200`）：C 侧把寄存器写进 `0x9E00` 的 `struct bios_regs`、中断号写进 `0x9D24`，thunk 保存栈指针，经 16 位门回到实模式，只放行 `INT 10h/13h/15h/16h`，执行完再切回 32 位。

### 2.2 BIOS 低内存布局

| 物理地址 | 用途 |
|---|---|
| `0x1000` | E820 内存图缓冲区（64 × 24 字节） |
| `0x2000` | VBE 控制器信息块 |
| `0x2200` | VBE 模式信息块 |
| `0x7000` | AP 停泊页 trampoline（4 KiB，BIOS/UEFI 共用） |
| `0x7C00` | stage1 |
| `0x8000` | stage2 头部（16 位入口 + 调用门 + 16 位 GDT） |
| `0x9000` | GDT（32 位代码/数据、16 位代码/数据、64 位代码/数据） |
| `0x9D00` | BIOS DAP / 临时区；`0x9D40` 放原生入口地址，`0x9D48` 放 info 的 HHDM 指针 |
| `0x9E00` | BIOS 寄存器帧 `bios_regs` |
| `0xA000` | 32 位 C 加载器 |
| `0x7F000` | 32 位加载器启动栈顶 |

`platform_bios.c` 的 `platform_init()` 先把 8259 PIC 重映射到 `0x20/0x28` 并全部屏蔽，再把 `0..1 MiB` 标为保留。这样即使内核在接管 APIC 之前短暂开中断，SeaBIOS 留下的 IRQ0 向量也不会被当成异常处理。随后它把 E820 类型映射成 SBP 内存图类型、填 VBE 帧缓冲信息，并通过 EDD `AH=48h` 查启动盘参数。

BIOS 路径的 `boot_alloc` 不是通用堆，只是一个从 16 MiB 起步的游标分配器，只在 4 GiB 以下、E820 标为可用且不与保留区重叠的范围里找页。和它匹配，`platform_read_blocks()` 每次读盘都把目标缓冲区按 64 KiB 物理边界切开，避免一次 `INT 13h` 跨段。

### 2.3 进长模式

`start32.asm` 从 `0xA000` 起步，设栈到 `0x7F000`、清 `.bss`、调 `boot_main()`。原生交接前 `bios_enter_long_native()` 做这几件事：

1. 开 `CR4.PAE`；
2. 把加载器建好的 PML4 物理地址写进 `CR3`；
3. 读 MSR `0xC0000080`，置 `EFER.LME`；
4. 查 CPUID `0x80000001` 的 EDX bit 20，支持就把 `EFER.NXE` 也置上；
5. 置 `CR0.PG`，远跳到 64 位代码段 `0x28`，装载 `0x30` 数据段；
6. 把 `0x9D48` 里的 `info_hhdm` 放进 `RDI`，跳到 `0x9D40` 里的入口。

交接时中断保持关闭，`CR4.SMEP/SMAP` 不由引导器打开，留给内核按自己的节奏处理。

## 3. UEFI 链路

`BOOTX64.EFI` 是原生 PE32+ 应用，入口 `efi_main`，链接基址 `0x10000000`，不依赖 GNU EFI。需要用到的那部分 UEFI 结构体在 `boot/uefi/efi.h` 里手写，靠 `_Static_assert` 和 `offsetof` 把字段偏移钉死，避免头文件定义和固件 ABI 对不上。

`platform_init()` 的顺序：

- 关掉固件看门狗；
- 把 `0x7000`、`0x8000` 两页标为保留；
- `GetMemoryMap` 取固件内存图，按下表映射成 SBP 类型：

| UEFI 类型 | SBP 类型 |
|---|---|
| 7（ConventionalMemory） | `SKYBOOT_MEMMAP_USABLE` |
| 1/2/3/4（加载器/BootServices 内存） | `SKYBOOT_MEMMAP_BOOTLOADER_RECLAIMABLE` |
| 9（ACPIReclaimMemory） | `SKYBOOT_MEMMAP_ACPI_RECLAIMABLE` |
| 10（ACPIMemoryNVS） | `SKYBOOT_MEMMAP_ACPI_NVS` |
| 11/12（MMIO/MMIOPortSpace） | `SKYBOOT_MEMMAP_RESERVED_MAPPED` |
| 其他 | `SKYBOOT_MEMMAP_RESERVED` |

- 用 `LocateProtocol(GOP)` 取当前模式：记录分辨率、pitch、像素格式（RGBX/BGRX 或 bit mask），把帧缓冲区标成 `SKYBOOT_MEMMAP_FRAMEBUFFER`；
- 用 `LocateHandleBuffer(BlockIo)` 枚举块设备，跳过逻辑分区（`logical_partition`）和媒体不存在的设备，设备命名 `efi0`、`efi1`……；
- 从系统配置表里找 ACPI 2.0 RSDP，找不到再退回 ACPI 1.0；
- 读 CMOS RTC 得到启动时间。

`platform_boot_prepare()` 在交接前关掉 Boot Services。`ExitBootServices` 失败时会重新取一次内存图拿新的 `map_key` 再试，最多 16 次，全失败就把日志打在串口后停机。随后按 CPUID 决定是否开 `EFER.NXE`，切到引导器自己的 64 位 GDT（`0x08`/`0x10`），再把 `CR3` 换成加载器的 PML4。

UEFI 下的 Multiboot 需要退回 32 位，路径单独处理：先把 `mb_stub.bin` 复制到 `0x8000`，参数写在 `0x8100`（magic）、`0x8104`（入口）、`0x8108`（信息块物理地址）；`uefi_enter_mb_stub()` 用 `0x8C00` 的临时 GDT 远跳到 32 位存根。存根依次清 `CR0.PG`、`EFER.LME`、`CR4.PAE`，再按 Multiboot 约定把 magic 放 `EAX`、信息块物理地址放 `EBX`，跳到 32 位入口。

## 4. 公共层：块设备、文件系统、配置、菜单

### 4.1 挂载与路径

`fs_mount()` 先看物理块 16（字节偏移 32768）有没有 ISO9660 主卷描述符（`CD001`，逻辑块 2048），有就按 ISO 挂。没有就试 FAT：

- 扇区 0 以 `0xEB` 或 `0xE9` 开头时，先当成无分区表的整盘 FAT；
- 否则读 MBR；看到分区类型 `0xEE` 就按 GPT 表找分区，否则遍历 4 个 MBR 主分区；
- 对每个候选分区尝试 `fat_mount_at()`，解析 BPB 并按簇数判定 FAT12/16/32。

FAT 目录项和 ISO 目录记录都只做引导需要的那部分：路径按 `/` 分段查，ISO 名字剥掉 `;1` 版本后缀和尾随的 `.`，不做长文件名扩展、不写盘。

### 4.2 `/boot/skyboot.cfg`

`cfg_load()` 按块设备顺序找第一个能挂载且读得到 `/boot/skyboot.cfg` 的卷。读不到文件或文件里没有任何 `entry` 时，回退到单个默认入口：`protocol: skyline`、`kernel: /boot/kernel`、`module: /boot/modules.saf`。

当前配置（`res/skyboot.cfg`）：

```text
# SkylineBoot 配置（SBP v1）
timeout: 0
default: 0

entry {
    name: SkylineSystem
    protocol: skyline
    kernel: /boot/kernel
    module: /boot/modules.saf
}
```

解析器很克制：`key: value` 和 `key = value` 都收，`#` 后是注释，块外键值也允许；单个值最长按行缓冲 512 字节截断。支持的键：

| 键 | 说明 |
|---|---|
| `timeout` | 菜单等待秒数；`<= 0` 或只有一个入口时不显示菜单 |
| `default` | 默认入口下标，越界回退到 0 |
| `resolution` | 只解析成 `resolution_w/h`，当前两个平台都没有应用显示模式切换 |
| `entry { ... }` | 开一个启动入口，最多 6 个 |
| `name` | 菜单显示名，最长 64 字节 |
| `protocol` | `skyline`（别名 `native`/`sbp`）、`multiboot1`（`multiboot`/`mb1`）、`multiboot2`（`mb2`） |
| `kernel` | 内核文件路径，最长 128 字节 |
| `cmdline` | 内核命令行，最长 256 字节；原生内核从 `skyboot_info.cmdline` 读 |
| `module` | 追加一个模块；路径后第一个空格起算参数，最多 8 个 |
| `kaslr` | 解析成入口的 `kaslr` 标志（`no` 或 `0` 关闭，默认开启）；只对 ELF64 `ET_DYN` 生效，`ET_EXEC` 忽略 |

入口名字默认 `Entry N`，协议默认 `skyline`，`kaslr` 默认 1。`timeout > 0` 且入口多于一个时，`select_entry()` 在控制台画菜单，支持上下方向键、数字键直接选和回车；每次按键会重置倒计时。

## 5. 原生交接：SBP v1

协议头只有一份：`kernel/include/boot/skyboot.h`。引导器和内核都静态断言同一组尺寸：

| 结构 | 大小 | 用途 |
|---|---|---|
| `skyboot_info` | 176 字节 | 根信息块，`RDI` 传它的 HHDM 指针 |
| `skyboot_framebuffer` | 50 字节 | 物理地址、HHDM 地址、宽高、pitch、bpp、掩码 |
| `skyboot_module` | 152 字节 | `address`（HHDM）、`physical`、`size`、`path[128]` |
| `skyboot_mp_info` | 32 字节 | `processor_id`、`lapic_id`、`goto_address`、栈顶等 |
| `skyboot_mp_response` | 32 字节 | revision、flags、BSP LAPIC ID、CPU 数量、CPU 指针数组 |
| `skyboot_memmap_entry` | 24 字节 | `base`、`length`、`type` |
| `skyboot_memmap_response` | 24 字节 | revision、entry_count、entries（HHDM 指针数组） |

`skyboot_info` 的字段：

```text
magic, version, size
hhdm_offset            固定 0xffff888000000000
kernel_virtual_base, kernel_physical_base
paging_mode            4（SKYBOOT_PAGING_MODE_4LVL）
rsdp                   ACPI RSDP 的 HHDM 地址，找不到为 0
boot_time              CMOS RTC 读出的 Unix 秒
entry                  内核入口虚拟地址
memmap                 skyboot_memmap_response 的 HHDM 地址
modules, module_count  skyboot_module[] 的 HHDM 地址与数量
mp                     skyboot_mp_response 的 HHDM 地址
boot_loader_name       指向 HHDM 里的 "SkylineBoot 1.0"
cmdline                指向 HHDM 里的命令行
fb                     skyboot_framebuffer
```

内存图类型一共 9 种：

| 值 | 含义 |
|---|---|
| 0 | `SKYBOOT_MEMMAP_USABLE` |
| 1 | `RESERVED` |
| 2 | `ACPI_RECLAIMABLE` |
| 3 | `ACPI_NVS` |
| 4 | `BAD_MEMORY` |
| 5 | `BOOTLOADER_RECLAIMABLE` |
| 6 | `KERNEL_AND_MODULES` |
| 7 | `FRAMEBUFFER` |
| 8 | `RESERVED_MAPPED` |

### 5.1 内核加载与页表

`elf64_load_native()` 接受 ELF64 小端文件，校验 machine 为 62、类型为 `ET_EXEC` 或 `ET_DYN`、程序头不超过 32 个、每个 `PT_LOAD` 的 `filesz <= memsz` 且文件范围不越界。加载时按各段最低页对齐虚拟地址算 `link_base`，把整个镜像大小向上按 4 KiB 对齐，通过 `boot_alloc(..., SKYBOOT_MEMMAP_KERNEL_AND_MODULES, 0)` 分配物理内存，清零后把各段按 `vaddr - link_base` 拷进去。

`ET_DYN` 会读 `PT_DYNAMIC` 里的 `DT_RELA`、`DT_RELASZ`、`DT_RELAENT`，逐条处理 `R_X86_64_RELATIVE`（把 `addend + slide` 写回槽位）、`R_X86_64_64`（符号为 0 时把 `addend + slide` 写回）和 `R_X86_64_GLOB_DAT`（同 `R_X86_64_64`）；其他重定位类型打一条警告日志。入口开启 `kaslr` 且镜像是 `ET_DYN` 时，`elf64_load_native()` 用启动时间、TSC、CPUID 以及 CPUID 报告支持时的 RDRAND 混合成 64 位熵，在 `0xffffffff80000000` 起 512 MiB 的内核窗口里按 2 MiB 对齐选 256 个槽位之一，0 号槽改成 1 号槽，避免落在链接地址。交接日志会打印实际偏移，例如 `boot: kernel loaded ... slide=0x7e00000`；镜像超过窗口可容纳大小时退回 slide 0。

`paging_init()` 建 4 级页表：

- 恒等映射和 HHDM 都用 2 MiB 大页，覆盖 `0 .. top`；`top` 取最高可用 RAM 上界、保留区上界和帧缓冲上界中的最大值，向上对齐 2 MiB，且至少覆盖低 4 GiB（给 LAPIC 等 MMIO 留窗口）；
- HHDM 虚拟地址从 `0xffff888000000000` 起算；
- 内核镜像另外用 4 KiB 页按 `kernel_virtual_base` 映射到 `kernel_physical_base`，这一段不走大页。

### 5.2 AP 停泊与内存图收尾

引导器不把 AP 直接交给内核的 `smp_cpu_init`。它先把 `ap_trampoline.asm`（正好 4 KiB）拷到物理 `0x7000`：

1. 走 ACPI MADT 找到所有 LAPIC ID，记下 BSP；
2. 给每个 AP 分配 64 KiB 栈和一份 `skyboot_mp_info`，把 `goto_address` 清零；
3. 在 `0x7000` 页内打补丁：`0x7800` 放 PML4 物理地址，`0x7804` 放 AP 启动表物理地址；
4. 打开 xAPIC（如果固件留在 x2APIC 就先关掉），发 INIT，再发两次 SIPI（向量 `0x07`，间隔 200 µs），等每个 AP 在长模式下把 `alive` 置 1；
5. AP 在 trampoline 里循环读 `mp_info->goto_address`，为 0 就 `pause`，非 0 就带 `RDI = mp_info` 跳过去；这一步留给内核的 `smp_init()` 写。

`ap_start_all()` 结束后 `g_mp_resp->cpu_count` 只统计真正响应的 CPU，后续 `boot_build_memmap()` 再把最终内存图合并好：

- 原始 E820/UEFI 内存图作为底；
- 把 `0` 页、低端保留区以及引导器自己的分配（页表、`skyboot_info`、模块表、AP 表、栈、info 块）按实际类型叠进保留区；
- 同类型相邻或重叠项合并，不同类型重叠时裁掉后来项；
- 最终按固定格式写入 `g_memmap_response` / `g_memmap_entries`，地址经 HHDM 挂到 `skyboot_info.memmap`。

这里有个边界要注意：`BOOTLOADER_RECLAIMABLE` 虽然名字叫可回收，内核目前没有回收器，PMM 初始化时会把整段标成已分配（见 [pmm-boot-fix.md](pmm-boot-fix.md)）。引导器页表所在的物理页没有映射进内核可见地址空间，靠 CR3 逐页反查并不可行，保守保留是当前唯一的硬保证。

### 5.3 交接寄存器与内核侧接应

原生入口时：

- CPU 在 64 位长模式，`CR0.PG=1`、`CR4.PAE=1`、`EFER.LME=1`，`EFER.NXE` 按 CPUID 打开；
- `CR3` 指向引导器的 PML4，恒等映射和 HHDM 都已就位；
- `RDI = HHDM + skyboot_info 的物理地址`；
- 中断关闭；`RSP` 由引导器设置，内核 `start.S` 随后切到自己的 `__boot_stack`；
- `RAX` 没有约定含义。

内核侧 `start.S` 第一件事把 `RDI` 存进 `skyboot_boot_info_ptr`，`kmain()` 先检查 `magic`、`version` 和 `size >= sizeof(struct skyboot_info)`，不对就 `hcf()`。之后 `hhdm_offset`、`paging_mode`、`RSDP_ADDR`、`fb`、`mp_response`、模块表都从 `skyboot_info` 取。kmod 需要的 SAF 镜像通过 `main.cpp` 的 `GetBootModuleCount()` / `GetBootModuleInfo()` 暴露，`/boot/modules.saf` 的路径匹配用结尾比较，所以配置里写 `/boot/modules.saf` 或 `modules.saf` 都能命中。

## 6. Multiboot1/2 兼容路径

Multiboot 入口和原生入口共用配置、文件系统、ELF 解析和内存图代码，差别集中在 ELF 格式和最终跳转：

- `boot_multiboot()` 先在 4 GiB 以下分配一块缓冲读入内核文件，用 `elf32_parse()` 校验 ELF32 小端、x86 machine（3）、最多 16 个 `PT_LOAD` 段，并检查每段不越过 4 GiB；
- 模块同样分配在 4 GiB 以下，每个模块的命令行存成 `<路径> [参数]`；模块内容也是先复制到分配好的物理区，因为最终内核运行在 32 位环境，拿不到引导器的临时缓冲；
- 内存图仍用 `boot_build_memmap()` 的最终结果，经 `map_type()` 转回 Multiboot 的 `1=可用 / 2=保留 / 3=ACPI / 4=NVS / 5=坏页`；
- 末尾用 `elf32_place()` 把段搬到各自 `paddr`，把 magic 和信息块物理地址放进寄存器后跳转。

两种信息块当前填的东西：

| 内容 | Multiboot1 | Multiboot2 |
|---|---|---|
| 命令行 | `cmdline` 字段 | tag 1 |
| 引导器名 | `boot_loader_name` 字段 | tag 2 |
| 模块 | `mods_count/mods_addr` | tag 3（每项 start/end/cmdline） |
| 基本内存 | `mem_lower/mem_upper` | tag 4 |
| 内存图 | `mmap_length/mmap_addr` | tag 6 |
| 帧缓冲 | `framebuffer_*`（32bpp 线性才填） | tag 8 |
| ACPI | 无独立字段 | RSDP v1 tag 14、v2 tag 15（RSDP 有效时） |
| 结束 | `flags` 对应位 | tag 0 |

交接寄存器：Multiboot1 要求 `EAX = 0x2BADB002`、`EBX = 信息块物理地址`；Multiboot2 要求 `EAX = 0x36D76289`、`EBX = 信息块物理地址`。BIOS 路径在 32 位保护模式、分页关闭状态下直接跳入；UEFI 路径经 `mb_stub` 清掉长模式和分页后再跳。Multiboot 信息块和模块都分配在 4 GiB 以下并标进保留/内核区，32 位内核按物理地址访问它们不会越界，也不会覆盖已经被标为占用的区域。

## 7. 构建、镜像与运行

### 7.1 构建

```bash
make boot              # 构建 BIOS + UEFI 引导器到 boot/build/
make -C boot clean     # 清理 boot/build/
```

`boot/Makefile` 用到的工具：`gcc`、GNU `ld`、`objcopy`、`x86_64-w64-mingw32-ld`、`nasm`。编译参数刻意关掉 MMX/SSE/SSE2/x87 和栈保护：

- BIOS 32 位目标：`gcc -m32`，GNU `ld -m elf_i386` 按 `boot/bios/linker.ld` 链接；
- UEFI 64 位目标：`gcc` 加 `-mabi=ms`、`-mno-red-zone`、`-mno-stack-arg-probe`，`x86_64-w64-mingw32-ld` 按 `-m i386pep --subsystem 10 --entry efi_main --image-base 0x10000000` 链接，`objcopy -O binary` 产出裸 BIOS 镜像。

产物：

| 文件 | 说明 |
|---|---|
| `boot/build/stage1.bin` | 512 字节 MBR / El Torito 头 |
| `boot/build/stage2.bin` | stage2 头部 + 32 位 C 加载器，补齐到 2048 字节整数倍 |
| `boot/build/skyboot-bios.bin` | `stage1.bin` 补零到 2048 字节后接 `stage2.bin`，即 BIOS El Torito 引导镜像 |
| `boot/build/BOOTX64.EFI` | UEFI PE32+ 应用 |
| `boot/build/ap_trampoline.bin` | 4 KiB AP 停泊页（编译期嵌进两个平台） |
| `boot/build/mb_stub.bin` | 32 位 Multiboot 存根（编译期嵌进 UEFI 版） |

顶层 `Makefile` 的 `boot` 目标就是 `$(MAKE) -C boot`，ISO/HDD/os-pkg 都先依赖 `boot`。

### 7.2 ISO 与硬盘镜像

混合 ISO（`SkylineSystem-x86_64.iso`）由 `xorriso` 打，卷标 `SKYLINE`，同时挂两套 El Torito 引导：

```text
xorriso -as mkisofs -o SkylineSystem-x86_64.iso -R -J -V SKYLINE \
  -b boot/skyboot-bios.bin -no-emul-boot -boot-load-size 4 -boot-info-table \
  -eltorito-alt-boot -e boot/efiboot.img -no-emul-boot -isohybrid-gpt-basdat \
  iso_root
```

`iso_root` 里放：

```text
/boot/kernel
/boot/modules.saf
/boot/skyboot.cfg
/boot/skyboot-bios.bin
/boot/efiboot.img        （FAT12，2,949,120 字节，内含 /EFI/BOOT/BOOTX64.EFI）
/boot/programs.saf       （存在才拷）
/EFI/BOOT/BOOTX64.EFI
```

`efiboot.img` 由 `tools/mkfat` 生成，这一步不依赖 `mtools`。`tools/mkfat.c` 与 `tools/fatwrite.h` 是一套最小的 FAT12/16/32 镜像写入器，往镜像里按路径建目录、写文件；UEFI El Torito 只需要 `-no-emul-boot` 加载这个 FAT 镜像。

硬盘镜像（`SkylineSystem-x86_64.hdd`）由 `tools/mkbootdisk` 生成：LBA 0 写 `stage1.bin`（补上 `0x55AA` 和单个 `0xEF` 可引导分区项），LBA 1 起紧接着写 `stage2.bin` 并回填 Boot Info Table 的 `bi_file=1`、`bi_length=stage2 大小`；LBA 2048 开始放 64 MiB FAT32 ESP，里面按路径写 `/boot/kernel`、`/boot/modules.saf`、`/boot/skyboot.cfg`、`/EFI/BOOT/BOOTX64.EFI`（有 `programs.saf` 时再加一个）。同一个 FAT32 分区既供 BIOS 的 stage1/stage2 读文件，也供 UEFI 固件找 `BOOTX64.EFI`。

### 7.3 QEMU 运行目标

```bash
make run-bios            # Legacy BIOS + ISO
make run-x86_64          # OVMF + ISO（默认目标 run 走这里）
make run-hdd-bios        # Legacy BIOS + HDD
make run-hdd-x86_64      # OVMF + HDD
```

`QEMU_ACCEL` 默认 `tcg`，真机/开了嵌套虚拟化时可在命令行覆盖成 `kvm`。OVMF 路径用 `OVMF_CODE`/`OVMF_VARS` 覆盖，顶层 Makefile 会自动在 `/usr/share/OVMF/OVMF_CODE_4M.fd`、`/usr/share/OVMF/OVMF_CODE.fd`、`/usr/share/edk2/x64/OVMF_CODE.4m.fd`、`/usr/share/edk2-ovmf/x64/OVMF_CODE.4m.fd` 里找；第一次运行会把 `OVMF_VARS` 拷成仓库根下的 `ovmf-vars.fd`（已忽略）。HDD 目标给 `qemu-system-x86_64` 传 `file.locking=off`，否则 QEMU 会因镜像文件锁拒绝启动。

### 7.4 验证矩阵

2026-12 重写完成时在 QEMU（SeaBIOS + OVMF，TCG）上跑过下面这组：

| 固件 | 介质 | 协议 | 结果 |
|---|---|---|---|
| BIOS | HDD | 原生 SBP v1 | 引导到 SkylineSystem 内核，`KMOD_SELFTEST PASS 14/14` |
| BIOS | ISO | 原生 SBP v1 | 同上 |
| UEFI | HDD | 原生 SBP v1 | 同上 |
| UEFI | ISO | 原生 SBP v1 | 同上 |
| BIOS | HDD / ISO | Multiboot1、Multiboot2 | 测试内核打印的 magic、内存图、`module=1`、帧缓冲、命令行均正确 |
| UEFI | HDD / ISO | Multiboot1、Multiboot2 | 同上 |

Multiboot1 侧收到的 `EAX = 0x2BADB002`，Multiboot2 侧收到 `0x36D76289`。这组 Multiboot 测试用的是仓库里的自写 ELF32 测试内核，没有接 GRUB 或第三方内核。

串口正常启动的标志：

```text
SkylineBoot 1.0 (BIOS)        # 或 (UEFI)
boot: config loaded from hda
boot: kernel /boot/kernel on hda (<字节数> bytes)
boot: module /boot/modules.saf loaded at 0x... size=...
boot: handing off to native kernel BIOS
...
KMOD_SELFTEST PASS 14/14
```

## 8. 已知边界

- **KASLR 的熵强度有限。** 随机 slide 已经启用，但熵源只是启动时间、TSC、CPUID 和可用时的 RDRAND，不是经过审计的密码学随机源；没有 RDRAND 的机器上，同一秒内反复冷启动的偏移可能重复。`kaslr-check` 只检查是否残留 32 位绝对重定位，运行时偏移要看交接日志里的 `slide=`。
- **只支持 x86_64。** `boot/` 目录只有 BIOS 和 UEFI x86_64 两套平台代码，其他架构构建镜像直接报错。
- **真机未验证。** 目前所有结果都来自 QEMU（SeaBIOS、OVMF），没有在真实主板/笔记本上跑过；UEFI 也没处理 Secure Boot、TPM 或固件安全启动策略。
- **Multiboot 只过了自写测试内核。** 没有用 GRUB、Linux 或别的 Multiboot 内核做兼容性测试；ELF32 解析只认 `PT_LOAD` 段，最多 16 段，不支持 ELF 符号/节区。
- **`resolution` 不生效。** 配置能解析 `resolution`，但 BIOS 仍按自己的 VBE 优先级选模式，UEFI 用 GOP 当前模式。
- **文件系统只读且只做引导所需子集。** FAT 不解析长文件名，ISO9660 不解析 Rock Ridge/Joliet；没有写盘接口，也没有日志/恢复。
- **内存上限按实际拓扑走。** BIOS 的游标分配器只在低 4 GiB 找页，且 E820 最多记 64 项；UEFI 由固件 `AllocatePages` 决定物理位置。AP 只支持 xAPIC ID < 256 的 CPU，超过 64 个 CPU 直接按 `MAX_CPUS` 截断。
- **SBP v1 没有 ABI 版本协商。** `skyboot_info` 只有 `version` 和 `size` 两个字段做校验，不向后兼容旧布局；改结构体尺寸必须同时改 `kernel/include/boot/skyboot.h` 的静态断言并重新构建引导器与内核。