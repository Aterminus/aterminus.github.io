<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# SkylineBoot 引导器（boot/ 目录说明）

> 本文是 `boot/` 目录的说明，完整引导链路与验证矩阵见 [skylineboot.md](./skylineboot.md)。

SkylineBoot 是 SkylineSystem 树内的 x86_64 引导器。它通过 **Skyline Boot Protocol v1（SBP v1）** 启动原生内核，同时也能加载 **Multiboot1 / Multiboot2** 内核，不依赖任何外部预编译引导器。

## 固件与协议

| 平台 | 原生 SBP v1 | Multiboot1 | Multiboot2 |
|---|---|---|---|
| 传统 BIOS（MBR 硬盘、El Torito 光盘） | yes | yes | yes |
| UEFI x86_64（`BOOTX64.EFI`，El Torito ESP） | yes | yes | yes |

- **BIOS**：`stage1`（512 B MBR / El Torito 引导镜像，偏移 8 处放 Boot Info Table）把 `stage2` 加载到 `0x8000`；低内存头部收集 E820 并设置 32bpp VBE 模式，随后进入位于 `0xA000` 的 32 位 C 加载器。交接前，传统 8259 PIC 被重映射到 `0x20/0x28` 并屏蔽。
- **UEFI**：一个 PE32+ 应用，直接与 UEFI 协议对话（BlockIO、GOP、ConIn、内存图、ACPI RSDP）。交接前它退出 Boot Services，使能 `EFER.NXE`，加载自己的 GDT 并切换到引导器页表。
- **Multiboot**：把 ELF32 内核加载到 4 GiB 以下，提供 Multiboot1/2 命令行、模块、引导器名、内存图、基本内存信息和帧缓冲 tag。UEFI 路径启动一个小型兼容模式存根，在跳入 32 位 Multiboot 入口之前移除长模式和分页。

## 文件

```
boot/
├── include/boot.h        shared types, low-memory layout, platform hooks
├── common/               console, FAT12/16/32, ISO9660, ELF64/32, config,
│                         paging, ACPI/MADT, AP trampoline, Multiboot, handoff
├── bios/                 stage1.asm, stage2_head.asm, start32.asm,
│                         platform_bios.c, linker.ld
├── uefi/                 efi.h, platform_uefi.c, helpers.asm, mb_stub.asm
└── Makefile              builds all BIOS + UEFI artifacts into build/
```

构建产物：`boot/build/stage1.bin`（512 B）、`stage2.bin`、`skyboot-bios.bin`（`stage1` 补零到 2048 B + `stage2`；El Torito BIOS 镜像）以及 `BOOTX64.EFI`。

宿主机工具：
- `tools/mkfat.c` + `tools/fatwrite.h` —— 纯 C 的 FAT12/16/32 镜像写入器，用于创建 UEFI El Torito `efiboot.img`。
- `tools/mkbootdisk.c` —— 构建裸硬盘镜像：MBR（`stage1`）+ LBA 2048 处的 64 MiB FAT32 ESP，其中包含 `/boot/*` 和 `/EFI/BOOT/BOOTX64.EFI`。

## 配置：`/boot/skyboot.cfg`

从第一个带有可读 FAT 或 ISO9660 文件系统的块设备加载。若文件缺失，则使用默认原生入口（`/boot/kernel`、`/boot/modules.saf`）。

```
# SkylineBoot configuration (SBP v1)
timeout: 0          # seconds to wait in the boot menu
default: 0          # default entry index
entry {
    name: SkylineSystem
    protocol: skyline        # skyline | multiboot1 | multiboot2
    kernel: /boot/kernel
    cmdline: root=/dev/sda1  # optional kernel command line
    module: /boot/modules.saf
    # module: /boot/initrd.img rdinit=/init   # module args after the path
    # kaslr: no
}
```

## 原生交接（SBP v1）

`kernel/include/boot/skyboot.h` 是该 ABI 的唯一权威定义。SkylineBoot 以 64 位长模式进入内核，状态如下：

- 内核 `PT_LOAD` 段位于其链接虚拟地址（ELF64 `ET_EXEC`；支持 `ET_DYN` 相对重定位，KASLR slide 当前为 0）；
- HHDM（`0xffff888000000000`）以及覆盖 RAM、ACPI 和帧缓冲的恒等映射；
- `RDI = HHDM + phys(skyboot_info)`，其中 `skyboot_info` 携带 HHDM 偏移、内核物理/虚拟基址、4 级分页标记、RSDP、启动时间、内存图、模块、命令行、帧缓冲和 MP CPU 表；
- AP 停泊在位于物理 `0x7000` 的引导器实模式/固件无关 trampoline 中，可通过 SBP 的 `mp_response` 表访问；
- `CR4.SMEP/SMAP` 留给内核处理；中断关闭。

BIOS 低内存布局：`0x1000` E820 缓冲区、`0x2000` VBE 控制器信息、`0x2200` VBE 模式信息、`0x7000` AP trampoline、`0x7C00` stage1、`0x8000` stage2 头部、`0x9000` GDT、`0x9D00` BIOS DAP/临时区、`0x9E00` 寄存器帧。

## 构建与测试

```bash
make boot                       # build BIOS + UEFI loaders
make tools                      # build mkfat / mkbootdisk + other host tools
make SkylineSystem-x86_64.iso   # hybrid BIOS + UEFI ISO
make SkylineSystem-x86_64.hdd   # BIOS + UEFI raw HDD (MBR + FAT32 ESP)
make run-bios                   # QEMU legacy BIOS from ISO
make run-x86_64                 # QEMU OVMF from ISO
make run-hdd-bios               # QEMU legacy BIOS from HDD
make run-hdd-x86_64             # QEMU OVMF from HDD
```

`QEMU_ACCEL` 默认为 `tcg`；真机上可用 `QEMU_ACCEL=kvm` 覆盖。OVMF 路径可用 `OVMF_CODE=` 和 `OVMF_VARS=` 覆盖。

已在 QEMU（SeaBIOS 与 OVMF）中验证：BIOS HDD、BIOS CD、UEFI HDD、UEFI CD 均可引导到 SkylineSystem 内核并打印 `KMOD_SELFTEST PASS 14/14`；Multiboot1 与 Multiboot2 测试内核（携带命令行、模块、内存图和帧缓冲信息）在两条固件路径上均可启动。
