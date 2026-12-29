<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# aarch64 bring-up 说明

> 状态：**bring-up 阶段（v1）**。本文描述 aarch64 通道当前真实落地的部分、
> 构建/冒烟方式、启动链与内存布局，以及尚未完成的事项。除明确标注“已验证”
> 外，其余能力仍在并行开发中，不代表已可启动。

## 1. 当前状态

- 已落地：
  - PL011 UART 驱动（早期轮询串口，MMIO 直读直写）；
  - framebuffer 最小探测（fw_cfg `etc/ramfb` + PCIe virtio-gpu 两路）；
  - aarch64 交叉编译脚本、QEMU 串口冒烟脚本、GitHub Actions aarch64 门禁；
  - 启动链、异常/GICv3、MMU bootstrap、bootinfo、SMP 桩、syscall 桩等由各
    架构通道并行落地。
- 尚未完成：完整内核链接与 QEMU 串口启动里程碑、SMP 多核、用户态、
  文件系统/网络接入、framebuffer 渲染后端、完整中断与定时器策略。
- 默认 QEMU virt 板卡不带显示设备，framebuffer 探测在无显示设备时安全
  返回失败并打印一行提示，不导致崩溃。

## 2. 宿主依赖（WSL Ubuntu 24.04）

```bash
sudo apt-get update
sudo apt-get install -y gcc-aarch64-linux-gnu g++-aarch64-linux-gnu \
  qemu-system-arm qemu-efi-aarch64 cmake ninja-build
```

- `qemu-system-arm` 包提供 `qemu-system-aarch64`；`qemu-efi-aarch64` 为可选
  OMRI 固件，`-kernel` 直启当前不需要它。
- 宿主机不需要 aarch64 硬件；全部交叉编译与 QEMU 模拟都在 x86_64 WSL 内完成。

## 3. 交叉编译

在仓库根执行：

```bash
bash res/scripts/build-aarch64.sh
```

脚本实际做的事：

1. 检查 `aarch64-linux-gnu-g++` / `gcc` / `cmake` / `ninja` 是否可用；
2. 存在 `cmake/toolchain-aarch64.cmake` 时启用该工具链，存在
   `config/aarch64.config` 时作为 menuconfig 配置文件传入；
3. 调用 CMake 配置（等价于）：

   ```bash
   cmake -S . -B build-aarch64 -G Ninja \
     -DSKY_ARCH=aarch64 -DCONFIG_ARCH_AARCH64=y \
     -DCMAKE_TOOLCHAIN_FILE=cmake/toolchain-aarch64.cmake \
     -DSKY_CONFIG_FILE=config/aarch64.config
   ```

4. `cmake --build build-aarch64 --target kernel`；
5. 断言产物 `kernel/bin-aarch64/kernel` 存在，并校验 ELF 为 AArch64。

单文件探针编译（不经过 CMake，仅验证某源码自身可被 aarch64 编译器接受）：

```bash
mkdir -p /tmp/a64cfg
printf '#define CONFIG_ARCH_AARCH64 1\n#define CONFIG_MAX_CPUS 16\n' \
  > /tmp/a64cfg/skylin_config.h
aarch64-linux-gnu-g++ -std=gnu++17 -ffreestanding -nostdinc \
  -fno-exceptions -fno-rtti -O2 -fpermissive -w \
  -include /tmp/a64cfg/skylin_config.h \
  -I kernel/include -I ablib -I kernel/src -I lib/include \
  -I kernel/fakestdlib -isystem ablib/freestndchdrs/aarch64/include \
  -c <源码> -o /tmp/a64cfg/x.o
```

## 4. QEMU 串口冒烟

在仓库根执行（可选超时秒数，默认 15）：

```bash
bash res/scripts/qemu-aarch64-smoke.sh 15
```

等价命令：

```bash
timeout 15 qemu-system-aarch64 \
  -M virt -cpu cortex-a72 -m 256M \
  -nographic -no-reboot -no-shutdown \
  -kernel kernel/bin-aarch64/kernel
```

脚本捕获完整串口日志到临时文件，断言两条启动里程碑同时出现：

- `Welcome to the SkylineSystem in aarch64 architecture!`
- `KERNEL STARTED!`

任一条缺失即判定 FAIL，保留完整日志，不通过放宽断言来凑通过。

## 5. 启动链与内存布局

### 5.1 启动链

ELF 直启（`-kernel`），入口 `_start`，进入时处于 EL1，`x0` 存放 DTB 物理地址：

```text
_start（低恒等映射，.text.boot）
  -> 清 .boot_data / .bss（物理别名）
  -> 早期 PL011 原始 MMIO 输出（不依赖驱动）
  -> EL2 降 EL1（若由 EL2 进入）
  -> aarch64_mmu_bootstrap(dtb_pa)
  -> 跳转高半地址 aarch64_high_entry(dtb_pa)
  -> aarch64_bootinfo_init(dtb_pa) -> aarch64_init()
```

### 5.2 地址布局

| 区域 | 地址 | 说明 |
|---|---|---|
| 低恒等映射 | VMA = LMA = `0x40100000` | MMU 开启前的物理别名区间 |
| 高半内核 | `0xffffffff80000000` | 内核镜像高半 VMA |
| HHDM | `0xffff000000000000` | 高半直接映射偏移 |
| RAM | `0x40000000 .. 0x50000000` | QEMU virt 默认 256 MiB |
| GICD | `0x08000000` | GICv3 分发器 |
| GICR | `0x080a0000` | GICv3 Redistributor |
| PCIe ECAM | `0x3f000000` | virtio-gpu-pci 扫描窗口 |
| PL011 UART0 | `0x09000000` | 控制台串口 |

### 5.3 PL011 寄存器映射

时钟 24 MHz，115200 8N1（IBRD=13，FBRD=1）。全部 32-bit MMIO 访问：

| 偏移 | 寄存器 | 关键位 |
|---|---|---|
| `0x00` | DR | 数据寄存器 |
| `0x18` | FR | BUSY bit3、RXFE bit4、TXFF bit5 |
| `0x24` | IBRD | 整数波特率分频 |
| `0x28` | FBRD | 小数波特率分频 |
| `0x2C` | LCR_H | 8N1 + FEN = `0x70` |
| `0x30` | CR | UARTEN bit0、TXE bit8、RXE bit9 |
| `0x38` | IMSC | 中断屏蔽（轮询驱动，全屏蔽） |
| `0x44` | ICR | 中断清零 |

## 6. framebuffer 探测

`aarch64_fb_probe()` 按顺序尝试两路，成功其一即返回 1，都失败则返回 0
并打印 `[fb] no framebuffer on this board`：

1. **fw_cfg（MMIO `0x09020000`）**：读取目录找到 `etc/ramfb` 项，解析
   物理地址、宽、高、行步长、fourcc，bpp 固定 32；
2. **PCIe ECAM（`0x3f000000`）**：总线 0 扫描 virtio-gpu（`1af4:1050`），
   记录 BAR0 窗口；模式协商不在本探测范围内，宽/高保持 0。

该模块只负责探测与登记显示帧缓冲，不接入渲染后端（flanterm/合成器）。
默认 virt 板卡无显示设备，ramfb 成功路径尚未在本地实测；需加
`-device ramfb` 或 `-device virtio-gpu-pci` 才可能命中。

## 7. 与 x86_64 的差异

| 维度 | x86_64 | aarch64 |
|---|---|---|
| 串口 | x86 I/O 端口 in/out（16550） | PL011 MMIO 32-bit 直读直写 |
| 中断 | APIC/IOAPIC | GICv3（GICD + GICR） |
| 定时 | PIT/HPET/TSC | ARM 通用定时器 |
| 内存 | 4 级页表、x86 TLB Flush | 48-bit VA、4 级、TLBI VAAE1IS |
| 引导 | SkylineBoot BIOS/UEFI/Multiboot | ELF 直启，`_start` 入口，x0=DTB |
| 编译 | nasm + GCC/ld，x86_64-32 多abi | aarch64-linux-gnu 工具链，freestanding |

## 8. 未完成项清单

- 完整内核链接与 QEMU 串口双里程碑（welcome / KERNEL STARTED）本地验证；
- SMP 多核启动（PSCI、secondary CPU、调度器多核路径）；
- 用户态进入、EL0 上下文与系统调用完整实现；
- 文件系统、lwIP 网络栈在 aarch64 的接入；
- framebuffer 渲染后端接入与显示模式协商；
- GICv3 中断分发、定时器中断、上下文切换的实机/模拟验证；
- ramfb / virtio-gpu 成功探测路径在带显示设备的 QEMU 上实测。
