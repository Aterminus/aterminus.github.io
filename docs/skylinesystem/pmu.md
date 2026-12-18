<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# PMU：把退休指令数当调度器的进度信号

源码：`kernel/src/arch/x86_64/pmu/pmu.cpp`、`kernel/include/arch/x86_64/pmu/pmu.h`。

## 为什么要有

调度器原来的进度信号是两次 tick 之间 RIP 有没有动。RIP 增量量的是**代码位置的变化**，不是干活：一个紧的计算循环和一个自旋循环看起来都像「RIP 卡住」。PMU 层给出更好的信号——退休指令数——同时不让内核长成一个 perf 子系统。

## 检测

`CPUID.0AH` 由 `pmu_decode_cpuid()` 解码（纯 inline，放在头文件里，宿主测试不链内核也能查）：

| 字段 | 位 | 含义 |
|---|---|---|
| `version` | EAX[7:0] | 0 = 没有架构 PMU |
| `num_gp` / `gp_width` | EAX[15:8] / [23:16] | 通用计数器 |
| `num_fixed` / `fixed_width` | EBX[4:0] / [12:5] | 固定功能计数器 |
| `fixed_instr` | EDX[0] | 固定计数器 0 = 退休指令数 |

只有过三道闸 PMU 才会启用：`CPUID.0` 厂商是 `GenuineIntel` 且最大基础叶 ≥ `0x0A`；解出的 `CPUID.0AH` 字段在架构上说得通（`version` 1..6、`num_fixed` 1..4、`fixed_width == 48`、支持退休指令计数）；以及编程后的自检增量非零。AMD 和未知厂商刻意跳过这个叶、绝不碰 MSR（AMD 的架构 PMU 不是 Intel 0x0A 那个模型）。

## 编程

按逻辑 CPU（MSR 是 per-CPU 的，所以 AP 在第一次用到时懒初始化）：

```text
IA32_PERF_GLOBAL_OVF_CTRL (0x390) <- (1<<num_fixed)-1   清固定计数器溢出
IA32_FIXED_CTR_CTRL       (0x38D) <- 0x3                计数器 0：OS + User
IA32_PERF_GLOBAL_CTRL     (0x38F) |= 1 << 32            使能固定计数器 0
IA32_FIXED_CTR0           (0x309) <- 0                  清零
```

`PmuInstructions()` 返回计数值，并按宣称的固定计数器位宽掩码（`pmu_delta_w()`；目前启用门要求 48，所以等于 `pmu_delta()`，但哪天 CPU 报了别的位宽也能让调度器保持老实）。调度器在派发时快照，切出时做差；一个线程在时间片内不能迁移，所以两次读来自同一个 per-CPU 计数器。

派发快照在**解析后**的反馈模式是 PMU 时才拍（所以真实硬件上的 AUTO 也走得通，不只是显式模式 2）；快照还是 0 的线程只在第一次采样时装上它，而不是把整个历史计数值当成进度扣进去。

## 自检与回退

`PmuInitBsp()` 编程完跑一段已知循环，要求计数器增量非零。如果 CPUID 叶宣称支持但计数器不走，PMU 直接禁用——零增量绝不能被当成「没有进度」喂给反馈。此后每次读都返回 0。显式的模式 2 请求解析成模式 1（RIP）；PMU 不可用时 AUTO 解析成模式 0（关），所以没有可用 PMU 的机器默认不会跑 RIP。

## 用打过补丁的 QEMU 8.2.2 TCG 做非硬件验证

原版 QEMU 10.1 TCG 拿 `qemu64`、`max,pmu=on`、`Skylake-Client,pmu=on` 都探过，`CPUID.0AH` 各寄存器全是 0。WSL2 KVM 也是 0，因为宿主这层 Hyper-V 不暴露硬件 PMU。所以给了一个小巧的可选 TCG 实现，专门做功能测试：

- `tests/pmu/qemu-8.2.2-tcg-pmu.patch` —— CPUID、固定计数器 MSR、按 vCPU 记账。
- `tests/pmu/qemu-pmu-probe.asm` —— 512 字节实模式探针；编程 `IA32_FIXED_CTR0`，经 QEMU debugcon 打原始结果。
- 补丁宣称 PMU 版本 2、通用计数器 0 个、一个 48 位固定退休指令计数器。不宣称 cycles、PMI/PEBS 或其他事件。
- 带 `pmu=on` 时关闭 TB 链接，每个完成的 TB 把 `tb->icount` 加进对应 vCPU 的计数器。这是 TB 级的功能模型，不是周期精确的退休模型；异常/MSR 使能边界可能和硬件不同。正常运行和 `pmu=off` 不受影响。

在 WSL/Linux 里复现，从 SkylineSystem 项目根开始：

```sh
sudo apt-get install -y build-essential meson ninja-build pkg-config \
  libglib2.0-dev libpixman-1-dev zlib1g-dev curl nasm qemu-system-x86
export PROJECT="$PWD"
export WORK=/tmp/skyline-qemu-pmu
mkdir -p "$WORK"
cd "$WORK"
curl -L -o qemu-8.2.2.tar.xz https://download.qemu.org/qemu-8.2.2.tar.xz
tar -xf qemu-8.2.2.tar.xz
patch -d qemu-8.2.2 -p1 < "$PROJECT/tests/pmu/qemu-8.2.2-tcg-pmu.patch"
mkdir qemu-build
cd qemu-build
../qemu-8.2.2/configure --target-list=x86_64-softmmu \
  --disable-werror --disable-docs --disable-guest-agent --disable-gtk \
  --disable-sdl --disable-vnc --disable-spice --disable-opengl --disable-slirp
ninja -j6 qemu-system-x86_64
```

不启动 SkylineSystem，直接探模拟出来的 MSR 契约：

```sh
nasm -f bin "$PROJECT/tests/pmu/qemu-pmu-probe.asm" -o "$WORK/pmu_probe.bin"
timeout 5s "$WORK/qemu-build/qemu-system-x86_64" \
  -L /usr/share/qemu -machine pc,accel=tcg -cpu Skylake-Client,pmu=on \
  -drive format=raw,file="$WORK/pmu_probe.bin",if=floppy -boot a \
  -display none -monitor none -serial none -debugcon stdio -no-reboot -no-shutdown
```

成功时先报 `A=00000002 ... D=00000601`，然后是非零的 `CTR` 和 `COUNTING`。2 万次迭代的探针实测返回 `0xEA65`（60005）。带 `pmu=off` 时同一个二进制报全零的 0x0A 叶和 `NO_PMU`。

用只读快照盘启动完整 OS（不落盘）：

```sh
timeout 120s "$WORK/qemu-build/qemu-system-x86_64" \
  -L /usr/share/qemu -machine q35,accel=tcg -cpu Skylake-Client,pmu=on \
  -m 2G -smp 4 -cdrom "$PROJECT/SkylineSystem-x86_64.iso" \
  -drive file="$PROJECT/disk.img",format=raw,if=ide,snapshot=on -boot d \
  -display none -monitor none -serial stdio -no-reboot -no-shutdown
```

4 vCPU 启动的实测输出：

```text
[pmu] instructions-retired enabled: ver=2 gp=0/0b fixed=1/48b self-test delta=72032
[sched] progress feedback: mode=2 (raw=3, pmu=available)
[hw] sched_ctl: before=2 set_auto=2 after=2 raw=3 pmu=0x3010201
[hw] pmu_selftest=72032 ready=0x1
```

`ready` 位图是懒的：`0x1` 只说明这次运行里只有 BSP 动过计数器，不代表 AP 支持失败。计时、中断、迁移和精确退休数还得靠真机验证。

## 边界

- 时间片里执行的中断和内核指令都记在正在跑的线程头上。这和以前 RIP 信号是同一份偏差，没去纠正。
- 计数器在 2^48 回绕。`pmu_delta()` 在合理性检查前先掩到 48 位，真回绕会得到正确的小增量；复位/迁移造成的跳变（now < prev 且远远超出任何说得通的时间片）被 `pmu_delta_sane()` 拒掉，这一样本直接丢弃，而不是当成巨大的进度喂给反馈。
- `sched_ctl` op 3 带 `bit25 = advertised`（过了 CPUID 门）和 `bit26 = self_test_failed`（CPUID 宣称支持但计数器不走）。真机上不用翻内核日志就能分清「CPUID 里没有 PMU」和「宣称了但没在计数」；原版 QEMU/TCG 是前者（`pmu=0x0`），打过补丁的测试模型报非零信息。
- 运行时验证：`sched_ctl` op 26 重跑 `PmuSelfTest()` 返回增量（0 = 不可用/没在计数，仅可信）；op 27 返回 per-CPU 懒初始化位图。`hw` 打 `[hw] pmu_selftest=<delta> ready=0x<bitmap>`；原版 QEMU 返回 0，补丁测试模型返回正增量，真机也必须返回正增量。位图只包含走过懒初始化路径的 CPU，不一定是全部在线 CPU。
- 非法/缺失的 MSR 由异常表 shim 兜底：`PmuMsrReadSafe()` / `PmuMsrWriteSafe()` 在 `rdmsr`/`wrmsr` 周围放全局标签；`#GP` 处理函数认得这些 RIP，置一个故障位，然后从指令后继续，而不是 `hcf`。`sched_ctl` op 3 的 bit27 报捕获到的 MSR 故障，op 24 是可信自检，故意访问非法 MSR，读/写故障被捕获就返回 bit0/bit1（`hw` 打 `[hw] msr_safe: failmask=...`）。注意 QEMU/TCG 通常**忽略**未实现的 MSR 访问而不是报错，所以那里 `failmask=0` 是正常的；fixup 只有在真机或会抛 `#GP` 的 VMM 上才会被走到。曾试过用合成的 `int` 在 QEMU 里验这个处理函数，结果把启动搞挂了（#GP 配了个坏帧），已经删掉——没有正经的异常桩之前别再加。
- CPUID 是过闸的，不是闭眼信：厂商/最大叶、字段合理性（`pmu_info_sane()`）和自检全过了才写 MSR。否则一个宣称有这个叶却没实现 MSR 的 hypervisor 会在第一条 `wrmsr` 上出错；原版 QEMU/TCG 报版本 0，是安全的。一个全 `0xFF` 的 CPUID 解码会被合理性门拒掉，哪怕单个字段解出来都是非零（解码器报宣称了什么；合理性才是启用策略）。
- 原版 QEMU/TCG（包括 `-cpu max,pmu=on`）不暴露 `CPUID.0AH`。功能计数由上面的补丁模型覆盖；CPUID 解码由 `tests/pmu/main.cpp` 和 CI 覆盖。在原版不可用路径上 AUTO 解析成关（模式 0）；日志里「回落到 RIP」的说法只针对显式模式 2 请求，它解析成模式 1。

## 调度器集成

`sched_feedback_mode` 选信号：`0` 关（纯 EEVDF）、`1` RIP、`2` PMU（PMU 不可用时显式模式 2 解析成 RIP）、`3` AUTO（默认：有 PMU 就用，没有就关）。只有解析后的模式是 2 才会读 PMU。见 [scheduler.md](./scheduler.md) §2b。