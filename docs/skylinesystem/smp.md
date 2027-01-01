<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# SMP：多核启动与 per-CPU 状态

源码：`kernel/modules/x86_64/smp/smp.cpp`（约 9 KB）。

## 1. 启动

CPU 通过 SkylineBoot 的 SBP v1 多处理器表枚举：引导器把 AP 停泊在物理 `0x7000` 的 trampoline，交接 `skyboot_mp_response`；BSP 进 `smp_init()` 后给每个 `skyboot_mp_info.goto_address` 填上 `smp_cpu_init` 再放行。

```text
smp_init()  (在 BSP 上)
  ├─ 记下 bsp_cpu->lapic_id，建立 apic_id_to_logical[] 映射
  ├─ smp_setup_thread_queue(bsp)   // 每 CPU 一棵红黑树运行队列
  ├─ smp_setup_kstack(bsp)         // 内核栈 + TSS IST/RSP0
  ├─ EnableFSGSBASE(bsp)
  ├─ simd_cpu_init(bsp)
  └─ 遍历 mp_response->cpus[]：
        给每个 AP 分配 cpu_t，填 lapic_id/logical_id，
        设 mp_info->goto_address = smp_cpu_init，
        BSP 在 pause 循环里等到 started_count == 剩余核数
```

每个 AP 进 `smp_cpu_init(mp_info)`：

```text
切到 kernel_pagemap
  → GDT::Init(logical_id) + idt_reinit(logical_id)
  → mp_mbox_setup_cpu(logical_id)（挂上 MP_MBOX_VEC=50 邮箱 handler）
  → 拿 smp_lock，填 cpu_t：self/id/lapic_id，初始化 cslab 空闲链
  → wrmsr KERNEL_GS_BASE / IA32_GS_MSR = cpu_t*   ← this_cpu() 的根基
  → LAPIC::Init + InitTimer
  → EnableFSGSBASE(cpu)（不支持时 WRFSBASE 走普通版本）
  → smp_setup_kstack
  → idt_install_irq_cpu(SCHED_VEC, Schedule::Internal::Switch)
  → syscall_init()
  → smp_setup_thread_queue()
  → sse_enable / fpu_init / simd_cpu_init / cpu_simd_mask
  → enable_smep_smap()
  → 清零 tv1/tv2/tv3 定时桶
  → 分配 per-CPU file_cache 并注册回写回调
  → started_count++，更新 smp_last_cpu
  → LAPIC::Oneshot(SCHED_VEC, base_quantum*ticks)   // 装上第一拍
  → sti
  → sched_idle()   ← 不返回；第一次 Switch 把这个上下文快照成 idle 线程
```

## 2. 怎么拿到 per-CPU 指针

- `smp_started` 置位之后，`this_cpu()` 就是 `movq %%gs:0, %0`。GS 基址在 AP 启动时写进 `IA32_GS_MSR`，所以每个核读自己的 `cpu_t*`，不用锁也不用数组下标。
- `smp_started` 之前的最早期启动里，它返回 `bsp_cpu`。
- per-CPU 数据：`dyn_ctx[]`（调度反馈统计）、`per_cpu_steal_throttle[]`、`per_cpu_steal_cursor[]`、`g_tlb_batch[]`、`cslab`（SLAB 空闲链）、`file_cache`、`last_pm`/`last_tlb_gen`（TLB lazy flush-on-attach 的本核私有记录，见 [memory.md](memory.md) 第 3.2 节）。

## 3. 特性检测与回退

| 特性 | 检测 | 不支持时 |
|---|---|---|
| FSGSBASE | `cpuid.(7,0).ebx & (1<<5)` | `WRFSBASE` 走普通版本，不崩 |
| SMEP/SMAP | `enable_smep_smap()` | — |
| XSave / AVX | `simd_cpu_init` 存下 `XsaveSize/MaskLo/MaskHi` | 线程的 fx_area 按 CPU 实际提供的尺寸分配 |
| SSE/FPU | `fpu_init()` | 直接 `hcf()` |

## 4. 两个启动期卡顿和它们的修法

1. AP 进 idle 之前必须先装好第一拍。LAPIC 定时器关着就 `hlt` 的 AP，如果唤醒 IPI 丢了，可能要等到一条不相干的 IPI 才醒——观测到过 14 秒。先装 oneshot 再 `hlt`，保证调度器至少把每个基础时间片拉回来一次。
2. push 时立刻 IPI 唤醒。把一个任务推到已经 `hlt` 的核上之后，立刻发 `LAPIC::IPI(target->lapic_id, SCHED_VEC)`，别等它自己醒。

## 5. 中断与定时桶

- 每个 CPU 有自己的三级定时轮 `tv1/tv2/tv3`。`timer_cpu` 字段记着一个线程的定时器归哪个核，线程被偷或被推时跟着更新，定时器不会在旧核上过期。
- SCHED_VEC 是调度 IPI 向量；`LAPIC::IPI` 和 `IPIOthers` 驱动跨核调度。
- IOAPIC 把 GSI 路由到指定的 LAPIC。PIT GSI0 重定向到 BSP 上的 32 号向量，见 [architecture.md](architecture.md)。

### 5.1 启动期 AP 并行邮箱（mp_mailbox）

源码：`kernel/include/arch/x86_64/smp/mp_mailbox.h`、`kernel/modules/x86_64/smp/mp_mailbox.cpp`；装配点在 `kernel/modules/x86_64/smp/smp.cpp`（`smp_init()` 里 `mp_mbox_init()`、`smp_cpu_init()` 里 `mp_mbox_setup_cpu()`）。

- **用途**：`KmodBootLoad` 在 sti 前、调度器/内核线程尚未上线时运行，AP 在 `smp_init()` 拉起后进入 `sched_idle` 空闲循环。这条邮箱提供一条不依赖调度器线程的多核 worker 通道，把启动期 kmod 的只读/纯计算工作项投到在线 AP 上执行（两段式并行的 AP 侧，见 [kernel-modules.md](kernel-modules.md)）。
- **向量**：`MP_MBOX_VEC = 50`。IRQ 占 `0x20..0x3F`，`SCHED_VEC=48`、`TLB_FLUSH_VEC=49`、DOSVM `0xF0`，50 空闲；通用 idt_irq_handler 对 `0x20..0x3F` 统一 EOI，本 ISR 不自行 EOI。
- **工作模型**：BSP 把一批工作项挂到全局共享批次（`mbox_n`/`mbox_next`/`mbox_done`/`mbox_fn`/`mbox_arg`），向所有在线 AP 发 `MP_MBOX_VEC` IPI；AP 在邮箱 ISR 中断上下文里从原子计数器 `mbox_next` 取下标（`__atomic_fetch_add` 工作窃取，每项恰好执行一次），跑完批次后 `mbox_done` 回执 +1；BSP 自旋等回执数 == 在线 AP 数后返回，随后拆臂（`mbox_n=0`、清函数指针）。
- **工作项契约（MP-safe）**：不得获取治理/座位/syscall 全局注册表自旋锁后阻塞；不得在没有 BSP 串行提交保护的情况下改动模块全局表；允许只读解析镜像、纯计算、只写本条目私有存储；不要求可分配堆，不确定就不要在 fn 里 `kmalloc/kfree`。
- **降级路径**：`mp_mbox_online_aps()` 统计在线 AP（不含 BSP，跳过下线核）；SMP 未拉起或没有 AP 时，`mp_mbox_run_parallel()` 直接在 BSP 上串行跑完所有项，语义与并行版本逐项等价。
- **边界**：本模块只依赖 Tier0 的 smp 表 / LAPIC IPI / IDT 装配，不触碰调度器、模块治理注册表或堆分配策略；BSP 等待是有界忙等（批次耗尽即返回），治理事务的单写者语义仍由 BSP 串行提交保证。

## 6. 亲和性

- `cpu_simd_mask(cpu)` 是核的 SIMD 指令集位图，不是 SMT 或拓扑掩码。内核根本不持有 APIC-ID 或核兄弟拓扑数据。
- 负载均衡优先在同一掩码内推或偷；见 [scheduler.md](scheduler.md)。
- 合成器的 worker 按在线 CPU 数钉核，一核一条横带；见 [gui.md](gui.md)。

## 7. 墙钟会冻住，所以别拿 `PIT::TimeSinceBootMS()` 当截止期

PIT GSI0 只送到 BSP（`init.cpp` 里的 `IOAPIC::RemapIRQ(bsp_cpu->lapic_id, 0, 32)`），也就是说 `TicksSinceBoot` 只在 BSP 的中断上下文里加。任何关中断自旋等锁的 CPU——尤其是 BSP——都会把全局墙钟冻住，所有以 `PIT::TimeSinceBootMS()` 为界的等待就变成无限自旋。

一次普通的锁争用就是这样变成整机卡死的：

```
BSP 关中断（IF=0）自旋等锁
  -> PIT IRQ0 送不进来 -> TicksSinceBoot 冻住
  -> LazyTLB::WaitAcks 里持锁的一方永远到不了它的 100 ms 截止期
  -> 它永远不放 pt_lock/vma_lock
  -> BSP 永远自旋
```

`VMM::Free` 直接一脚踩进去：它拿 `pm->vma_lock` 和 `pm->pt_lock`，`LazyTLB::BatchBegin()` 发 `cli`，紧接着 `FreeOwnedRegion` 就在这个窗口里调 `LazyTLB::ShootdownFence`——关着中断等远端 ACK，等的还是自己被冻住的钟。

由此定下的规矩：

1. 截止期用 `PIT::MonotonicMS()`（`sched_tsc_per_ms()` 校准后走 TSC，否则走 PIT）。`TimeSinceBootMS()` 只用于记账和 uptime。
2. 每个墙钟截止期都要配一个自旋计数上限，就算钟完全坏了也不能把一个核楔死。
3. 别为了「保险」把拿远端锁包进 `cli/sti`。`LazyTLB::SendTarget` 以前在目标队列锁外头这么干过；在 BSP 上它挡住 PIT IRQ，而本地 IPI 处理只拿本核的队列锁、我们也从不给自己发，这个 `cli` 什么也没买来。
4. 队列合并或短路时，每个被丢掉的请求都要收尾 ACK（`DoAck`）。丢掉工作却不销账，发起方就会一直等一个到不了的完成。
5. `spinlock_unlock` 必须是 release 存储。放松的 `movl` 会让编译器把临界区写操作沉到解锁之后。

### 7.1 把钟做成不怕停顿

光把所有等待方换成 `MonotonicMS()` 不够：定时轮、`Schedule::Sleep` 和 vruntime 记账都在读 `TimeSinceBootMS()`，两个打架的钟比一个坏钟更糟。所以 `TimeSinceBootMS()` 自己也加了守卫：当 PIT 落后 TSC 超过 `PIT_STALL_GUARD_MS`（250 ms）时返回 TSC 值，并用一个 CAS 抬高的单调下限（`g_ms_floor`）防止 PIT 追上来时 `now` 倒退。

250 ms 远大于任何可能的 TSC 与 PIT 漂移，健康机器上这个函数逐位不变，只有真冻住时才介入。

### 7.2 被楔死的 `printk` 会让机器噤声

`printf_` 先在栈缓冲里格式化，再一个字节一个字节往串口吐，全程持 `ptf_lock`。那里一旦无限等待就不是本地的事：其他核一查日志就堵在同一把锁上，串口日志戛然而止，还常常停在半行（`[INFO] [lw`）。日志静了，不等于最后打出来的那行就是卡住的地方。

`Serial::_Write` 原来是 `while (!_CanWrite());`，现在有界了。

> 后来的变化：全局 `ptf_lock` 整个删掉了。串口所有权改成 CAS 令牌（`ptf_writer = cpu_id + 1`）——持锁期间开着中断时，一旦中断里的代码 `Schedule::Yield()`，自旋锁会跟着被换下去的线程走，令牌不会。本核重入的打印改走每核 512B 延迟缓冲，由外层消息写完、仍持令牌时补发，这样 `[fc-nn] ...` 这样的行不会再插进别的核的半个行里。

### 7.3 调度侧的等待

`task.cpp` 里的 `wait_for_transfer`、`kill_thread_batch` 和 `WaitForThreadOffCpu` 跑在进程退出路径上。它们「放弃而不是 Panic」的逃逸条件原来按 `TimeSinceBootMS()` 算，钟一冻逃逸就永远不触发，循环变成静默死转。现在用 `MonotonicMS()` 加自旋计数下限。`WaitForThreadOffCpu` 仍然拒绝提前返回：释放一个在别的核上还是 current 的线程就是 use-after-free。

### 7.4 TSC 拿 HPET 校准，别拿 PIT

`sched_calibrate_tsc()` 原来对着 `PIT::TimeSinceBootMS()` 量，而那个钟只在 BSP 的 IRQ0 处理里走。校准跑在启动路径上、紧跟 `Schedule::Install()`，这时 BSP 通常正处在关中断的窗口里——于是量出来的窗口是 0 ms，`g_tsc_per_ms` 永远是 0。这静默废掉了所有 `MonotonicMS()` 截止期（TLB shootdown ACK、进程退出等待）和停顿守卫，系统全靠自旋计数下限活着。

基线换成 `HPET::GetTimeNS()`：直接 MMIO 读主计数器，不依赖中断。两个坑：

- 没有 HPET 时 `HPET::GetTimeNS()` 会回退到 `PIT::TicksSinceBoot`，那是 ticks 不是纳秒。拿它当 ns 基线之前先查 `HPET::Available()`。
- 结果按 100 MHz – 100 GHz 做合理性检查；`counter_clk_period` 解析错了会一次毒化所有截止期。

### 7.5 判 PIT 冻住看停顿，不看漂移

`TimeSinceBootMS()` 的守卫在「PIT 读数自己不变、而 TSC 已经走过 `PIT_STALL_GUARD_MS`」时触发——不是 TSC 稍微领先 PIT 就触发。差别很要紧：漂移测试挡不住校准误差，一个跑快 2 倍的 TSC 会让它永久触发、悄悄改变调度行为；停顿测试只会在 tick 真的停了时开火。健康机器上它从不触发，函数逐位不变。