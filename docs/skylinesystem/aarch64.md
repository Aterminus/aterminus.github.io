<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# aarch64 bring-up 说明

> 状态：**bring-up 阶段（v1，QEMU 启动里程碑已实测通过）**。本文描述 aarch64 通道
> 当前真实落地的部分、构建/冒烟方式、启动链与内存布局，以及尚未完成的事项。
> 除明确标注“已验证”外，其余能力仅为骨架或未接线，不代表已可用。

## 1. 当前状态

- 已落地并实测（见 §2）：
  - 交叉编译通道：`config/aarch64.config`、`cmake/toolchain-aarch64.cmake`、根与 kernel CMake
    的 `SKY_ARCH=aarch64` 分支，产物 `kernel/bin-aarch64/kernel`（AArch64 ELF）；
  - 启动链：`start.S`（BSS/.boot_data 清零、早期 PL011 里程碑串、EL2→EL1）+ linker 重写
    （低恒等 `.boot` 段 + 高半单 `PT_LOAD`，VMA/LMA 逐字节对齐）+ `init.cpp`；
  - MMU 引导映射：4 KiB granule、4 级页表、TTBR0 低恒等 / TTBR1 高半内核 2 MiB 块 +
    HHDM，MAIR/TCR 配置；
  - 异常向量表（VBAR_EL1）与同步异常 EC/ESR/FAR/ELR 解码；
  - GICv3 分发器 + 本核 redistributor 初始化（按 MPIDR 定位 RD 帧，不触碰未实现的片）；
  - ARM 通用定时器 CNTP（PPI30）100 Hz tick 与 `aarch64_uptime_ticks()`，串口可观测 tick 递增；
  - 上下文切换 `aarch64_switch_context`（x19–x30 / d8–d15）；
  - klib/CPU 骨架可移植性修复（features/el、regs/tcr/plvldescs 头、stallwatch、mem、
    serial 的 aarch64 分支，x86 专有路径用 `#ifdef` 隔离）；
  - PL011 UART 轮询驱动、framebuffer 最小探测（fw_cfg `etc/ramfb` + PCIe virtio-gpu）；
  - SMP 与系统调用边界骨架：PSCI（hvc）调用、per-CPU 数据、spinlock、从核入口 `secondary.S`、
    SVC 分派（x8=系统调用号，x0–x5 参数，x0 返回）、`aarch64_enter_el0`；
  - 构建脚本 `res/scripts/build-aarch64.sh`、冒烟脚本 `res/scripts/qemu-aarch64-smoke.sh`、
    GitHub Actions `aarch64` job。
- 尚未接通/未验证：SMP 从核由 PSCI CPU_ON 拉起（代码已落盘，`-smp 2` 下未观测到从核上线）、
  用户态 EL0 运行与完整系统调用表（当前默认返回 `-ENOSYS`）、PMM/VMM 完整初始化
  （启动期打印 `PMM/VMM: bootinfo not ready, skipping early init`）、文件系统/网络/渲染后端、
  framebuffer 成功探测路径、定时器作为调度器 tick 接入。

## 2. 验证结果（终态实测）

实测环境：WSL Ubuntu 24.04，`aarch64-linux-gnu-g++` 13.3.0，QEMU 8.2.2。

**交叉编译（零错误）**

```bash
bash res/scripts/build-aarch64.sh
# [47/47] LD kernel (aarch64)
# [build-aarch64] ELF 头:   系统架构:                          AArch64
# [build-aarch64] OK: kernel/bin-aarch64/kernel
```

- 仅剩一条链接告警 `LOAD segment with RWX permissions`；个别共享源文件有既有 -
  `-Wunused-variable` / `-Wreturn-type` 警告，非本次新增、非错误。
- `x86_64` 默认配置构建未回归（回归检查产出 `kernel/bin-x86_64/kernel`）。

**QEMU 启动冒烟（PASS）**

```bash
bash res/scripts/qemu-aarch64-smoke.sh 12
# 等价：timeout 12 qemu-system-aarch64 -M virt,gic-version=3 -smp 1 \
#         -cpu cortex-a72 -m 256M -nographic -no-reboot -no-shutdown \
#         -kernel kernel/bin-aarch64/kernel
```

串口实际输出：

```text
[boot] SkylineSystem aarch64 _start
EL:1
[INFO] Welcome to the SkylineSystem in aarch64 architecture!
[ OK ] Collected CPU Features in aarch64 architecture.!
[INFO] Current EL:1
[WARN] PMM/VMM: bootinfo not ready, skipping early init
[ OK ] KERNEL STARTED!
[INFO] [irq] selftest: GICv3 + generic timer @100 Hz
[INFO] [gicv3] distributor + local redistributor initialised
[INFO] [timer] CNTFRQ=62500000 interval=625000 target=100 Hz
[INFO] [timer] tick=100
...（100 递增至 1100）
```

- 两条硬里程碑 `Welcome to the SkylineSystem in aarch64 architecture!` 与
  `KERNEL STARTED!` 均已出现；此后 GICv3 初始化成功、CNTP 中断以 100 Hz 进入 C handler
  并重装，tick 稳定递增，无同步异常 / panic。
- `-smp 2` 复测串口输出与 `-smp 1` 一致，无挂死无 abort（从核未接入）。
- ELF 布局（`readelf -l kernel/bin-aarch64/kernel` 摘要）：`.boot` VMA=LMA=`0x40100000`；
  高半单 `PT_LOAD` VMA `0xffffffff80000000`、Paddr=`0x40200000`；`aarch64_high_entry`
  VMA `0xffffffff80001050` 映射到 PA `0x40201050`，与 2 MiB 块映射一致。

### 2.1 启动安静模式白名单修复（2027-01-01）

- **现象**：`WELCOME_AARCH64` 经 `kinfo()` 输出（定义在 `kernel/include/arch/pinc.h`），属
  INFO 级行。启动安静模式（boot quiet，`g_log_boot_quiet=1`，见 `kernel/src/klib/kprintf.cpp`）
  在安静期默认抑制 INFO 标签行，这条欢迎里程碑因此被过滤掉，串口里看不到。
  `res/scripts/qemu-aarch64-smoke.sh` 的两条硬里程碑断言之一就是
  `Welcome to the SkylineSystem in aarch64 architecture!`，行被丢弃后门禁 FAIL。
- **修复**：f58733f6 在 `klog_keep_sub[]` 白名单加入子串
  `"Welcome to the SkylineSystem"`。该子串同时覆盖 pinc.h 中四条架构欢迎行
  （x86_64 / aarch64 / riscv64 / loongarch64）；白名单命中的行在安静期原样出现在串口，
  其余 INFO 噪声（组件摘要、驱动逐项探测、周期遥测等）仍被抑制。
- **修复后状态**：交叉编译 + QEMU virt（cortex-a72）冒烟通过。GitHub Actions 的
  `SkylineSystem aarch64 bring-up` job（`.github/workflows/aarch64.yml`）依次跑
  `res/scripts/build-aarch64.sh` 交叉编译与 `res/scripts/qemu-aarch64-smoke.sh 15`，
  Welcome 行与 `KERNEL STARTED!` 两条里程碑断言均命中；失败时上传串口日志为 artifact。
- 该修复只放行欢迎里程碑子串，不改变下文未完成项清单的真实状态。

**尚未验证**

- SMP 多核从核上线（`[smp] cpu N online`）、用户态 EL0 进入与系统调用分派实测、
  PMM/VMM 完整初始化、文件系统/网络/渲染后端、framebuffer 成功探测路径。

## 3. 宿主依赖（WSL Ubuntu 24.04）

```bash
sudo apt-get update
sudo apt-get install -y gcc-aarch64-linux-gnu g++-aarch64-linux-gnu \
  qemu-system-arm qemu-efi-aarch64 cmake ninja-build
```

- `qemu-system-arm` 包提供 `qemu-system-aarch64`；`qemu-efi-aarch64` 为可选
  OMRI 固件，`-kernel` 直启当前不需要它。
- 宿主机不需要 aarch64 硬件；全部交叉编译与 QEMU 模拟都在 x86_64 WSL 内完成。

## 4. 交叉编译

在仓库根执行：

```bash
bash res/scripts/build-aarch64.sh
```

脚本实际做的事：

1. 检查 `aarch64-linux-gnu-g++` / `gcc` / `cmake` / `ninja` 是否可用；
2. 存在 `cmake/toolchain-aarch64.cmake` 时启用该工具链，存在
   `config/aarch64.config` 时作为配置文件传入；
3. 调用 CMake 配置（等价于）：

   ```bash
   cmake -S . -B build-aarch64 -G Ninja \
     -DSKY_ARCH=aarch64 \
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

## 5. QEMU 串口冒烟

在仓库根执行（可选超时秒数，默认 15）：

```bash
bash res/scripts/qemu-aarch64-smoke.sh 15
```

等价命令：

```bash
timeout 15 qemu-system-aarch64 \
  -M virt,gic-version=3 -smp 1 -cpu cortex-a72 -m 256M \
  -nographic -no-reboot -no-shutdown \
  -kernel kernel/bin-aarch64/kernel
```

`virt` 板卡默认带 GICv2，本通道使用 GICv3，必须显式加 `gic-version=3`；`-smp 1`
为单核冒烟，多核验证可手动改跑 `-smp 2`。

脚本捕获完整串口日志到临时文件，断言两条启动里程碑同时出现：

- `Welcome to the SkylineSystem in aarch64 architecture!`
- `KERNEL STARTED!`

任一条缺失即判定 FAIL，保留完整日志，不通过放宽断言来凑通过。

## 6. 启动链与内存布局

### 6.1 启动链

ELF 直启（`-kernel`），入口 `_start`（低恒等地址），进入时处于 EL1；
QEMU 对 ELF 直启不一定在 `x0` 传入 DTB 地址（实测为 0），bootinfo 在 `dtb_pa == 0`
时回退到 QEMU virt 固定内存布局（`0x40000000` 起 256 MiB）。

```text
_start（低恒等映射，.text.boot）
  -> 清 .boot_data / .bss（物理别名）
  -> 早期 PL011 原始 MMIO 输出（不依赖驱动）
  -> EL2 降 EL1（若由 EL2 进入；HCR_EL2.RW=1、SPSR_EL2=0x3c5、ELR_EL2=el1_entry）
  -> aarch64_mmu_bootstrap(dtb_pa)（.text.boot 段，构建静态页表池，开 MMU）
  -> 绝对地址跳转高半 aarch64_high_entry(dtb_pa)
  -> aarch64_bootinfo_init(dtb_pa) -> aarch64_init()
       WELCOME_AARCH64 / CollectCPUFeatures / PMM::Init / VMM::Init
       -> aarch64_exception_init() -> "KERNEL STARTED!" -> 弱钩子 irq/smp/syscall 自测
```

### 6.2 地址布局

| 区域 | 地址 | 说明 |
|---|---|---|
| 低恒等引导区 `.boot` | VMA = LMA = `0x40100000` | `.text.boot` + `.boot_data`（页表池、引导栈、DTB 槽） |
| 高半内核 | VMA `0xffffffff80000000` | 单一 `PT_LOAD`，LMA 2 MiB 对齐于 `0x40200000` |
| 高半映射 | TTBR1 2 MiB 块 | `VA = 0xffffffff80000000 + i*2M → PA = 0x40200000 + i*2M` |
| HHDM | `0xffff000000000000` | `HIGHER_HALF(p) = p + hhdm_offset` |
| TTBR0 低恒等 | `0x40000000` 1 GiB 块（RAM） | `.boot` 与低地址运行代码所在 |
| HHDM 设备窗口 | 2 MiB 块 | `0x08000000`（GICD+GICR）、`0x09000000`（PL011）Device nGnRnE |
| RAM | `0x40000000 .. 0x50000000` | QEMU virt 默认 256 MiB |
| GICD | `0x08000000` | GICv3 分发器 |
| GICR | `0x080a0000` | GICv3 Redistributor（每核 128 KiB，按 Aff0 定位） |
| PCIe ECAM | `0x3f000000` | virtio-gpu-pci 扫描窗口 |
| PL011 UART0 | `0x09000000` | 控制台串口 |

页表属性：4 KiB granule、48-bit VA、4 级页表，T0SZ=T1SZ=16，TG0=4K、TG1=4K，
SH=inner，ORGN/IRGN=Normal，IPS=40-bit；MAIR attr0=`0xFF`（Normal WB）、
attr1=`0x00`（Device nGnRnE）。

### 6.3 PL011 寄存器映射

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

## 7. 中断与定时器

- 向量表 2 KiB 对齐 16 项，每槽 128 B，跳入公共 `vec_common` 保存/恢复 `trap_frame_t`
  （x0–x30、SP、ELR_EL1、SPSR_EL1、ESR_EL1、FAR_EL1）；`aarch64_exception_init()` 写
  `VBAR_EL1`、`isb`、清 DAIF。
- 同步异常按 `ESR_EL1.EC` 解码打印；SVC（EC=0x15/0x16）分派到 `aarch64_svc_dispatch`
  （强符号，转 `aarch64_syscall_dispatch`，默认返回 `-ENOSYS`）。
- GICv3：GICD 使能 ARE_NS|Grp1NS；`gicv3_init()` 初始化本核 redistributor
  （`GICR_BASE + Aff0 * 0x20000`）后使能 CPU 接口；`gicv3_init_this_cpu()` 留给从核。
  PPI/SGI 走本核 SGI 帧，SPI 走 GICD。
- 定时器：CNTP_TVAL/CNTP_CTL/CNTFRQ_EL0，PPI 30；实测 `CNTFRQ=62500000`，
  100 Hz 时 `interval=625000`，handler 重装并递增 tick，串口每 100 tick 打印一行。

## 8. framebuffer 探测

`aarch64_fb_probe()` 按顺序尝试两路，成功其一即返回 1，都失败则返回 0
并打印 `[fb] no framebuffer on this board`：

1. **fw_cfg（MMIO `0x09020000`）**：读取目录找到 `etc/ramfb` 项，解析
   物理地址、宽、高、行步长、fourcc，bpp 固定 32；
2. **PCIe ECAM（`0x3f000000`）**：总线 0 扫描 virtio-gpu（`1af4:1050`），
   记录 BAR0 窗口；模式协商不在本探测范围内，宽/高保持 0。

该模块只负责探测与登记显示帧缓冲，不接入渲染后端（flanterm/合成器）。
默认 virt 板卡无显示设备，ramfb 成功路径尚未在本地实测；需加
`-device ramfb` 或 `-device virtio-gpu-pci` 才可能命中。

## 9. 与 x86_64 的差异

| 维度 | x86_64 | aarch64 |
|---|---|---|
| 串口 | x86 I/O 端口 in/out（16550） | PL011 MMIO 32-bit 直读直写 |
| 中断 | APIC/IOAPIC | GICv3（GICD + GICR） |
| 定时 | PIT/HPET/TSC | ARM 通用定时器 CNTP（PPI30） |
| 内存 | 4 级页表、x86 TLB Flush | 48-bit VA、4 级、TLBI |
| 引导 | SkylineBoot BIOS/UEFI/Multiboot | ELF 直启，`_start` 入口，低恒等 + 高半跳转 |
| 编译 | nasm + GCC/ld | aarch64-linux-gnu 工具链，freestanding |

## 10. 未完成项清单

- SMP 多核：PSCI CPU_ON、per-CPU、从核入口与从核 GIC 初始化已落盘，但未在 `-smp 2` 实测到
  从核上线，调度器多核路径未接；
- 用户态：`aarch64_enter_el0` 与 SVC 分派已落盘，尚未实际进入 EL0 运行用户程序，
  系统调用表为空（默认 `-ENOSYS`）；
- PMM/VMM 完整初始化：DTB 解析在 `dtb_pa=0` 时走固定布局回退，当前启动期跳过早期 PMM/VMM，
  后续需对接真实内存发现与映射扩展；
- 文件系统、lwIP 网络栈、渲染后端（flanterm/合成器）在 aarch64 的接入；
- framebuffer 成功探测路径与显示模式协商；
- UEFI（AAVMF `BOOTAA64.EFI`）引导路径；
- 定时器中断接入调度器 tick 与上下文切换实跑。