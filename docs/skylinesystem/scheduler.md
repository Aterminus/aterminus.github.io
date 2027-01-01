<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 调度器：EEVDF 放置、进度反馈与定时器/唤醒延迟

源码：`kernel/src/arch/x86_64/schedule/sched.cpp`、`task.cpp`、`timer.cpp`、`syscall/`。

这篇写调度器实际在做什么，以及在要紧的地方，它刻意**不**做什么。

## 1. 结构

每个 CPU 一棵红黑树运行队列，按虚拟截止期排序。入队时 `deadline = vruntime + slice × 1024 / weight`（基础时间片是固定墙钟时间；权重只缩放**虚拟**截止期，跟 Linux EEVDF 一样）。偏移跟权重走，所以截止期序不再是 vruntime 序：高权重线程拿更早的虚拟截止期，被选中的次数更多。节点带 `min_vruntime_subtree` 增广，比较时先预取（`PREFETCH_R`）。

放置用的是完整 EEVDF 的 `place_entity` 形状，不再把 vruntime 往均值上钳：

- 新实体：START_DEBIT —— `vruntime = avg + slice × 1024 / weight`；
- 睡醒：恢复保存的加权 lag，对称钳到 ±2 × slice；
- 持续可运行 / 迁移：lag 两边都钳到 ±2 × slice。落后那边限制攒下的额度；领先那边限制低权重线程能跑到多前（不然它会长时间没资格被选——如果它正握着别的核在自旋等的锁，这是要命的）。

`vruntime` 按真实经过的毫秒数 × 1024 / weight 推进，`avg_vruntime` 按负载加权的速率推进。

`Pick()` 在有资格的实体（`vruntime <= avg_vruntime`）里取虚拟截止期最早的；一个都没有时退到全场截止期最早的那个。

### 1b. 线程级 eco 行号覆盖（`eco_override`）

`thread_t`（`kernel/include/arch/x86_64/schedule/sched.h`）带一个 `uint32_t eco_override` 字段，作为进程级 `proc_t::eco` 之外的线程级临时行号覆盖：

- **编码**：`0` = 未覆盖，系统调用路由仍用所属进程的 `proc->eco`；非 `0` 时编码为 `eco + 1u`（行号 0 也要可覆盖，所以做 +1 编码）。字段零初始化即为「无覆盖」——线程创建点 `memset` 清零整个 `thread_t`，不需要显式构造。
- **取值**：内联函数 `thread_effective_eco(const proc_t *p, const thread_t *t)` 优先返回线程覆盖值（解码后），否则返回进程 `eco`；线程或进程指针为空时退回 0。
- **用途**：SSFL 的原生行 400/402 端口在调用线程上临时借用外部行（eco=1）执行 `sys_load`，让新子进程继承 eco=1；覆盖只对本线程可见，不破坏进程级 eco 语义。分派与加载路径规则见 [syscall.md](syscall.md)，竞态根因与修复见 [ssfl-linux.md](ssfl-linux.md)；启动时序侧的并行改动见 [boot-speed-2026-12.md](boot-speed-2026-12.md)。

## 2. 进度反馈（默认 AUTO → 有 PMU 就用，没有就关）

`sched_feedback_mode` 默认 AUTO：PMU 可用就是模式 2（PMU），否则模式 0（纯 EEVDF）。原版 QEMU/TCG 不暴露 PMU，所以跑的是纯 EEVDF；`tests/pmu/` 里打过补丁的 QEMU 8.2.2 TCG 模型在没有硬件的情况下练模式 2。RIP 是模式 1，只在显式强制时才用。

为什么默认不用 RIP：同一张 ISO 上跑 DOOM A/B，开 RIP 33.96 FPS，不开 33.84 FPS（差 0.35%，在轮间噪声里），模型里 p99 唤醒延迟差一个 tick。`tests/sched` 的 SCENARIO 10（4 忙 + 1 交互）同样显示 RIP 反馈只把最坏唤醒延迟挪了约一个 tick，p50/p99 和切换次数基本一样。反馈路径留着做实验，但默认不开：RIP 当进度代理太弱；AUTO 有 PMU 就解析成 PMU，没有就关；模式 2 的存在是为了给同一套机制一个真信号。

模式可以在运行期经 syscall 32（`sched_ctl`，槽 32）改，也可以在启动时用可选的 `/mp/sched.mode` 文件：`hw` 启动探针读第一行（0..3）套上去，打 `[hw] sched.mode=... -> resolved=...` 和内核的 `[sched] feedback mode old -> new`。同一张 ISO 做 A/B 只要改 `disk.img` 里这一个文件，不用重编内核。

- **1 = RIP 增量**（老路）：采样两次 tick 之间 RIP 动了多少。RIP 增量量的是代码位置变化，不是干活——一个紧计算循环和一个自旋循环长得一样。
- **2 = PMU 退休指令数**：读 `IA32_FIXED_CTR0`（CPUID.0AH 固定计数器 0）；PMU 不可用时显式模式 2 请求解析成模式 1（RIP）。AUTO 从不选 RIP。见 §2b。
- **3 = AUTO**（默认）：PMU 可用解析成 2，否则 0。`SetMode(0/1/2)` 覆盖它；`SetMode(3)` 恢复自动。

开着的时候，采样经一条 Q10 定点双通道 EWMA，产出快/慢乘数 `mult`（钳在 [0.25x, 2.5x]）加一个带符号修正 `adj`（±4 tick）。两者一起定线程的时间片长度：

```text
eff_quantum = (base × fused_mult >> 10) + adj
```

这个值只用在一个地方：LAPIC oneshot 定时器的时长，即 `sched.cpp` 里 `get_dynamic_quantum()` 的调用点。

它不碰的东西：

- `Pick()` 根本看不到 `mult` 和 `adj`；选择仍由截止期决定，反馈从不进记账路径。
- `vruntime` 按真实时间记，不被乘数缩放。
- 所以反馈调的是抢占节奏和中断延迟——忙等的线程被打断得更勤，在推进的线程能连续多跑一会儿——不改 CPU 份额。公平性归 vruntime 管。

### 2b. PMU 信号（模式 2）

`kernel/src/arch/x86_64/pmu/pmu.cpp` 按逻辑 CPU 编程固定计数器 0：

- 用 CPUID.0AH 检测（版本、固定计数器个数、固定计数器 0 = 退休指令数）；
- `IA32_FIXED_CTR_CTRL = 0b11`（OS+User），`IA32_PERF_GLOBAL_CTRL |= 1<<32`，复位 `IA32_FIXED_CTR0`；
- 第一次用时懒初始化 per-CPU；启动自检跑一段已知循环，计数器不走就禁用 PMU（有些虚拟化/TCG 环境宣称有这个叶但不计数）。

调度器在派发时快照计数器、切出时做差；一个线程在时间片内不能迁移，所以两次读来自同一个 per-CPU 计数器。已知偏差：时间片里执行的中断和内核指令都记在正在跑的线程头上。

### 2c. 唤醒抢占

`TriggerPreempt()` 在一个刚醒的线程该压过当前线程时请求抢占。远端 CPU 立刻收一条 `SCHED_VEC` IPI；同 CPU 的请求置 `need_resched`，等下一个 timer tick 消费——除非 `CheckPreempt()` 先跑。现在它在 syscall 退出时被调（处理函数已经放完锁之后），所以 syscall 里的一次 mutex 解锁会在解锁者回到用户态之前就抢占它，而不是干等一整个时间片。

桌面的 `[perf]` 行报 `preempt=req/fires/self/ipi/consumed/tick`（syscall 32 op 4..9）、`wake=<avg_us>/<max_us>`（op 10..12）、`ipi=<avg_us>/<max_us>`（op 13..15），全是 TSC 周期按桌面的 TSC-per-ms 换算的。桌面和 DOOM 两种负载实测 `wake` 都是**平均 4–5 µs / 最大约 190 µs**，同 CPU 请求约 1.3k 次，`CheckPreempt` 自发 IPI 0 次，消费都发生在同一次调度/定时调用里的 `Switch` 或 PIT tick 的 `Yield`。两个负载都没出现真正的跨 CPU 抢占 IPI，所以 `hw` 在启动时往 CPU 1..3 各注一条诊断 `SCHED_VEC`（`sched_ctl` op 16，仅可信，随后 op 18 清 IPI 延迟计数）；量到的 IPI 到 `Switch` 延迟是**平均 113 µs / 最大 212 µs**。`CheckPreempt` 仍然是 syscall 上下文唤醒的兜底。

桌面光标线程（绝对周期 2 ms）另外量它实际晚了多少才被唤醒（`t1 − due`，含 yield 补的那段），在 `[perf]` 里报 `cursor=<avg_us>/<max_us>`；第二对 `csleep=<avg_us>/<max_us>` 只记相对 `due` 的睡眠返段，把「定时器醒晚了」和「yield 拖久了」拆开。第一次拆分量到 `csleep` 在约 1.3 ms 总延迟里占约 0.85 ms，所以拖后腿的是定时器时钟，不是 yield 路径。

定时轮和 `Sleep` 现在用 `PIT::FineMS()`：有 HPET 就是 HPET 纳秒 / 1e6，没有就退回 PIT 毫秒钟。`vruntime` 记账仍用 `TimeSinceBootMS()`。换成细钟后 `csleep` 降到**约 0.58 ms**，`cursor` 降到**约 0.81 ms**（最大约 10 ms）。剩下的地板是定时轮截止期的 1 ms 量化。

线程放置作为尾延迟修法试过：让内核给光标线程挑最闲的 CPU（`sys_thread_launch` hint 传 `UINT64_MAX`），DOOM 负载下平均延迟反而更差（约 2.2 ms，固定 CPU 0 是约 1.2 ms），约 140 ms 的最大值也还在。尖刺是定时器唤醒本身被长内核段/关中断段耽误，不是选核的问题，所以保留固定放置。

`[perf]` 还报 `tgap=<avg_us>/<max_us>`：一个 CPU 上相邻两次进 `Schedule::Switch` 的间隔（syscall 32 op 19..21，微秒；op 22 清零——仅可信——免得启动阶段污染最大值）。它把「中断一直关着，定时轮没机会跑」（`tgap` 大）和「标志/定时器都到了，但线程没被选中」（`tgap` 正常而 `csleep` 大）分开。

`syscall_entry` 每次 syscall 都 `cli`，所以一个长 syscall 屏蔽定时器中断的方式和长内核锁段一样。`sched_ctl` op 23 和 `[syscall] slow nr=...` 记超过 5 ms 的 syscall（`[perf]` 里显示为 `sslow=`）。一次空闲启动记到：`nr=2 (fread) 273 ms`、`nr=12 (load) 124 ms`、`nr=0 (fopen) 11 ms`、`nr=21 (dev_mmap) 8 ms`；`nr=28 (sleep)` 看着长，是因为测量包含了请求的睡眠本身。这些 `fread`/`load` 就是 10–20 ms tick 空档和 669 ms 启动尖刺的来由；要修就是缩短关中断等盘的路径（比如 AHCI 轮询），或者把 I/O 挪出调用线程。

先在 8 KiB `fread` 大读循环里按 16 KiB 间隔试过协作让出（`Schedule::Yield()`，软件 `SCHED_VEC`，不需要开 IF）。它把最慢 `fread` 从 273 ms 压到约 150 ms，启动光标尖刺从 669 ms 压到 33 ms，但一次 DOOM 运行出了 `STALL WATCHDOG`（CPU 1 在等 CPU 0 在中断上下文里握着的锁），所以回退了。

**128 KiB 间隔**的有界重试（2 MiB 的读让 16 次，所以交互线程最多等约一个 128 KiB 磁盘块而不是整次读）跑了四轮（两次 50 s 空闲启动、两次 65 s DOOM）：**全部 `stalls=0 panic=0`**。DOOM 的 `tgap` 最大值从 669 ms 降到 152 ms，光标最大值从 669 ms 降到 215 ms；光标平均值仍看宿主负载（那轮约 2.7 ms）。有界版留着，但要注明卡顿是间歇性的——四轮干净不能证明锁/中断的根因已经没了。

在 `kelf_read_file` 里做类似的有界让出（128 KiB 一块，块间让）**已回退**：一次 DOOM 运行撞上内核缺页（`memcpy_fscpuf`，内核栈指针是垃圾，持锁快照落在 `printf_`）。通用 ELF 读取器可能被持锁的上下文调用，也可能跑在调度器装好之前/周围，不是安全的让出点；`load` 仍是长的关中断 syscall。回退后两次 DOOM 运行，一次间歇性 `STALL WATCHDOG`，一次干净——卡顿仍是环境性/预先存在的，没证明修好。

一次 DOOM 运行量到 `tgap` 平均约 0.47 ms，单个 **669 ms** 最大值正好对上 `t≈8.6 s` 处 669 ms 的光标/`csleep` 尖刺；日常的 10–21 ms 空档夹在动态 `kmod` 加载和 ELF 映射中间。稳态（启动之后）光标尾巴约 20–30 ms。所以交互大尾巴来自模块/ELF 加载时的长关中断内核段，不是定时轮，也不是线程跑在哪个核上。

留个记录，HPET 之前的定时器重装史：第一次量到的是**平均约 1.5 ms / 最大 26 ms**，因为定时轮只在运行线程的时间片到期时才走，一个 2 ms 的睡眠者和一个长时间片线程共核时等得太久。现在 `Schedule::Switch` 在 `TimerPending()` 为真时把 LAPIC oneshot 钳到 1 ms（idle 路径本来就这么干），这样 `TimerTickWheels` 会跑，长时间片在飞的时候也能叫醒短睡者。光靠这个 1 ms 重装，光标指标就变成**各轮平均约 0.7–1.2 ms / 最大 10–12 ms**（从约 1.5 ms / 21–26 ms 下来）。还量过并否掉了两个别的方案：把 PIT 提到 1000 Hz 更差（平均约 2.0 ms，中断更多）；按最近一个定时器到期武装差得多（约 6.2 ms，因为粗糙的 PIT 毫秒会让到期时间一直显示「还没到」，而 LAPIC 一直在打）。固定的 1 ms 重装留着，上面说的 HPET 细钟叠在它上面。

### 2d. 观察到的间歇性锁停滞（与模式无关）

启动测试里，有个 CPU 偶尔在自旋等一把锁（`FFFF90000000EE20`，在某个模块调用点拿的）时不再被调度。全 CPU 全景里：被等的锁的持有者在所有 CPU 槽位里都不见，其他 CPU 在各自 `sched_lock` 里关着中断，还有一个负的 TSC 年龄（在报告采 TSC 和读槽位之间拿了锁导致的，现在钳到 0）。反馈关和开时签名一样，所以这是预先存在的锁/IRQ 生命周期问题（自旋锁跨了 schedule/sleep，或者嵌套重入），不是 EEVDF 记账。

第 3 轮补了认主的工具：每个 CPU 现在维护一个深度 4 的**持锁栈**（`held_lock`/`held_site`/`held_tsc`），报告把被等的锁对着每个 CPU 的栈解析并打出持有者 CPU + 深度（或 `not tracked`），kmod 装载器按模块打 `img=<base>+<size>`，地址能反查回模块。12 次带仪器的启动（两种反馈模式都试了）没复现，所以还挂着；下次出现应该能直接点名。

后来一次 DOOM 运行复现了：CPU 1 坐了 3.75 s，而 CPU 0 在中断上下文里握着 `kmod_lock_acquire` 的一把锁。一份 kmod 锁自旋日志（等待者的锁地址、调用者、等待时长）正在验证，用来点出死锁对；根因仍未定——别当已经解决。

一次 PMU 修复的启动里出现了另一种签名：CPU 3 的调度器心跳停了 3–15 s（反复报），其余系统还在跑；CPU 0 的快照落在 `TimerTickWheels` 里握着 `sched_lock`（同一构建符号化出来的）。心跳只在一个 CPU 进 `Switch` 时才推进，所以这更像丢了 LAPIC tick，不是锁死锁。

第 25/26 轮加的诊断：每个 CPU 槽位记它的 LAPIC 定时器是否武装，以及最近一次 `StopTimer` 的站点码（1 = Switch 入口，2 = Yield，3 = PAUSE，4 = Sleep，5 = Exit）；stall 转储打 `LAPIC timer: armed/STOPPED` 和站点码。还防御性修了两条可能带着停掉的定时器返回的路径：`Sleep` 的截止期已过时重装 1 ms tick，而不是不 `Yield` 直接返回；`Resume` 在自发 IPI 之后武装一次本地 oneshot，这样一对 `PAUSE`/`Resume` 不会让 CPU 变成无 tick。

每个 CPU 还留了最近八次 `Switch` 间隔的环（微秒 + 原始 TSC），stall 转储打作 `recent tick gaps`，下次报告就能看出调度节奏是慢慢变差（中断延迟爬升）还是在两次入口之间突然消失（定时器停了/向量没送到）。

每 CPU 的调度计数经 `sched_ctl` op 28（上下文切换）/ op 29（`thread_steals<<32 | steal_attempts`）/ op 30（`push_success<<32 | try_pushes`）暴露；`hw` 启动时打 `[hw] cpuN: ctx=... steal=... push=...`，能看出 SMP 负载均衡路径有没有真的被走到，而不是从代码里猜。桌面的 `[perf]` 行把它们汇总成 `sched=<ctx>/<steal_ok>:<attempts>/<push_ok>:<attempts>`，再加上每 CPU 队列长度 `runq=c0,c1,c2,c3`（op 31：`thread_count<<32 | has_runnable | has_surplus`）。

一次 35 s 空闲跑量到约 75k 次上下文切换、0 steal、2 push；60 s DOOM 跑约 130k 次切换、0 steal、3 push，`runq` 显示一个 CPU 排了 2 个线程，其余 0–1。steal 只在空闲 CPU 上跑，而这里每个 CPU 都有 current 线程；push 的调用点门槛是 `thread_count > 2`，所以「1 运行 + 2 排队」的 CPU 连试都不试。把门槛降到 `> 1` 后均衡变活跃了（空闲 42 次 push，DOOM 下约 245 次），但一次 DOOM 跑出了 13 条重复的「CPU 0 has not run」看门狗报告；激进门槛实验回退了，保守阈值保留。所以这个不均衡是记录在案，不算「修好」——更安全的再均衡触发条件得避开这里看到的卡顿。

全局慢自旋记录器实验试过并撤了：在 `spinlock_lock` 里记超过 38 ms 的等待会自死锁桌面启动（`kprintf` 要拿 `ptf_lock`），换成只记录到环上的版本同样挂在同一启动阶段，所以整个实验回退。锁争用诊断继续靠 stallwatch（持锁栈 + kmod 追踪 + 定时器/tick 空档状态）；没先在启动测试里证明安全，别往锁原语里加自旋计时。

`kmod_lock_acquire/release` 另外维护一张小的 per-lock 追踪表（锁、CPU、调用者、获取 TSC）。每次 stall 转储开头是 `kmod held-lock trace:`，点名每把当前持有的 kmod 平台锁的调用者，`sched_ctl` op 25 报持有数（正常为 0）。那些反复出现的「held at `kmod_lock_acquire`（site …）」行从此能变成真正的调用路径。

网络驱动锁争用也测了（有人怀疑过）：e1000 驱动现在记 `[e1000] tx lock spin/hold`（>20 ms / >5 ms）和 `[e1000] PollRX ...`（>5 ms 关中断接收），编译期 `NET_PING_STRESS` 模式把网关 ping 从 3 s 缩到 50 ms。在那个约 60 倍流量下跑两次 DOOM，`stalls=0 panic=0`，没有 TX 锁或慢 PollRX 日志，所以这个实验不支持网卡锁假设；诊断留着，压力模式默认关。

一次 19 分钟 DOOM 浸泡（38 016 帧）出了四条 `LOCK STALL WATCHDOG` 但没有 panic，系统继续渲染；每次报告时 `kmod held-lock trace` 都是空的，同一批转储显示报告 CPU 在 `Schedule::Yield`（`int SCHED_VEC`）里，定时器站点码是 1——是正常的软件让出，不是死锁。持锁报告原来的条件是「持有者自称 >1 s + **任意** CPU 有新的等待记录」；一个刚进自旋的 CPU 也会设 `wait_since`，所以这对条件会误报。现在条件还要求等待者的 `wait_since` 年龄超过 0.25 s。这是诊断质量修复；长控制台锁下归因仍可能吵，卡顿根因仍未定。

## 3. 这里的 EEVDF 是（和不是）什么

删掉的（CFS 时代遗留）：

- 每次入队都做对称的 `vruntime` 钳位 `[avg−q, avg+2q]`（「睡眠者公平性」）；
- 不对称的唤醒钳位 `[avg−4q, avg+8q]`；
- 常量 `deadline = vruntime + base_quantum` 的偏移（它让截止期序等于 vruntime 序）；
- 权重缩放的墙钟时间片（`base_quantum × weight / 1024`）——虚拟截止期按权重缩放之后，它把权重算了两遍。

还不是教科书 EEVDF 的地方：

- 运行预算截在 `avg_vruntime`（「跑到 lag 用完」）。测过且否掉过按截止期截断的版本：它让 RIP 反馈改动了 CPU 份额（1.9% 的分散），还把模型里 p99 唤醒延迟从 48 tick 推到 63 tick，因为缩短的时间片会在同一截止期下重新选中同一个实体；
- 开了反馈模式后它仍然会改有效墙钟时间片，受资格预算约束（模式 0 从不）；
- 基础时间片每 100 ms 自适应一次（[2,15] tick），不是固定的。

测试：`tests/sched`（SCENARIO 6–9）断言 START_DEBIT、对称 lag 钳位、加权虚拟截止期、截止期优先选择、份额 ∝ 权重，以及 RIP 反馈不改份额。

## 4. 动态基础时间片与老化

`dynamic_adjust_quantum()` 每 100 ms 按空闲率和上下文切换数移动 `base_quantum`（钳在 [2,15] tick）。

反馈这一侧：

- 50 ms 没有样本，`mult` 按 1/16 步长向 1.0 衰减，`adj` 向 0 衰减。源码注释记着这里的老 bug：`(x+7)>>4` 对 |adj| ≤ 8 恒为 0。
- 超过 16x 的观测钳到 16x。
- `mult == 0` 的新线程按 1.0 算。

## 5. SMP 负载均衡

- 主动推（`TryPush`）：本核有富余且至少两个线程时，按总权重找最轻的目标，优先同 SIMD 特性掩码。注意 `cpu_simd_mask()` 是指令集位图，不是 SMT 拓扑——内核不存 APIC-ID 或核兄弟数据。锁按 `cpu.id` 顺序拿避免 ABBA，批量是 `SCHED_STEAL_BATCH=8`，目标在 `hlt` 里时 push 完立刻发 IPI 唤醒。
- 懒偷（`StealThread`）：每 8 次节流扫一次，先同掩码，再任意核。`spin_trylock` 最多试 100 次。偷到之后线程标 `THREAD_TRANSFER`，然后换锁、入队。

## 6. 抢占与上下文切换

`Schedule::Switch()`（SCHED_VEC ISR）先停 LAPIC 定时器，`this_cpu == nullptr` 时也照样 EOI。AP 在返回前的早期窗口里重新武装。`preempt_count > 1` 时标志留着，只重排 oneshot。自愿的 `yield()` 走单独的 `yield_request_flags` 路径。

`CheckPreempt()` 在 syscall 退出时被调（正常、哨兵、ENOSYS 三条路径）。它的自发 IPI 计数（`sched_ctl` op 5）在桌面/DOOM 运行里一直是 0，因为通常 `Switch` 或 PIT tick 先把 `need_resched` 消费掉了；它是 syscall 上下文唤醒的兜底，不是没修好的缺陷。

## 7. 新线程记账

新线程原来在每个创建点都没初始化 `last_run_time`，于是第一次 `delta` 等于 uptime，把 vruntime 一下拉起。创建点现在都初始化它，记账点还加了防御性的 `== 0` 检查。各创建点都在 `memset` 之后赋值，行为是确定的。

## 8. sched_bench 到底发现了什么

基准现在能在真内核上端到端跑：QEMU，一个专用线程钉在 cpu 1，网络栈延后拉起来让机器保持安静。

| 阶段 | 结果 |
|---|---|
| Step（RIP 反馈收敛） | t90=4ms，无过冲 |
| 污染抗性 | 起初失败：base=[41,2057]，mult=[785,2211] |
| 短窗口 | 起初失败：windows=0，stalled=5 |
| 振荡滞回 | w=[64,64]，toggles=0，滞回成立 |

那两个失败最后证明不是单个 bug，而是一串，一个盖着下一个：

- 短窗口从来没被检测到。第一个假设：`dynamic_adjust_quantum` 把时间片挪离了基准的静态假设。测量给出 `actual base_quantum = 5 ms`，否掉了它。真正的原因：采样跑在 timer tick 上，目标 1.4ms 的时间片里很少落进一个 tick，样本就全落在伴随线程的片上。加了线程级的 `rip_short_windows`/`rip_stalled` 计数和目标自采样，确认目标自己 shortwin=0、stalled=0。
- 底下还压着第二个采样问题。`CheckPreempt()` 的软件陷阱 `int SCHED_VEC` 把帧里 RIP 留在陷阱指令的固定地址上，所以截止期抢占的采样永远报进度 0。只有硬件 LAPIC tick 才带真 RIP。而大多数时间片是被截止期抢占结束的，于是 stalled 计数虚高。修法：在切出时采样，要走的线程的 `ctx.rip` 才是真正的最后 RIP，再和 tick 采样去重。
- 一次 spawn 失败伪装成「目标从来没跑过」。早先某次 `replace_all` 只抓到 `Schedule::Exit(0)` 的独立行形式，污染线程和伴随线程里的内联调用漏了。阶段 2 杀掉了基准进程，退出守卫又拒了阶段 3 的 spawn，后面所有测量读的是一个不存在的目标。现在所有阶段线程都空转不退出，`NewKernelThreadEx`/`NewThread` 在进程正在退出时显式失败。
- 一个 UAF，是符号化出来的不是猜的。退出路径的缺页报 RIP 在 `atomic_test_and_set`、CR2=0xFFFF90000211D044——一个 kmalloc 对象里的锁字，被释放时另一个线程还在上面自旋。原因：阶段线程退出杀死了基准进程，后面的阶段就 spawn 进残帧里。堵上这个也顺带解释了早先 `DrainProcZombieList` 释放 FDMan 和 pagemap 而没做全局同步的怀疑。
- 污染振荡：修到能过了。分母起初是错的（`exec_ms` 跨了别的线程的片），改成线程自己的片长。被截止期抢占截断的短片仍会把 `obs_rate` 压低，所以采样移到累加窗口：RIP 增量和时长在线程自己的 4ms 运行时间里累加，逐片噪声被平均掉。修完后 base 阶段过了，base=[1067,1309]，最大偏差 25% 以内；mult 阶段 [962,1463] 仍超过其 [820,1230] 的边界，还要在窗口内加仪器。
- PIT 钟在饱和下冻住了。污染阶段里 TCG CPU 饱和停掉了 PIT 虚拟钟，`wait_done` 超时不触发，阶段 2 结构性挂死。所有阶段超时改走 TSC 基线（rdtsc × tsc_per_ms），基准能在 600s 内跑完。`sched_calibrate_tsc()` 是同一份工出来的：PIT 基线，忙等加毫秒级守卫，因为早期版本守卫一大、PIT 还没跑，启动就挂在里面了。它把 `sched_tsc_per_ms` 发布成强符号。
- 定时轮活过来了。`Schedule::Sleep` 加 tv1/2/3 三个轮以前是死代码。调度器就绪后 `PIT::Sleep` 现在会调它们，早期启动仍忙等。
- Sleep 在 AP 上能用了。定时轮原来只由 PIT IRQ 里的 `Schedule::Tick()` 推进，那只跑在 BSP 上；在 AP 上睡的线程永远等不到 tick，一睡不醒（症状：桌面指针冻住，点击还有反应，因为光标线程被偷到了 AP）。现在 `Schedule::Switch()` 在每条 SCHED_VEC 上调 `TimerTickWheels()`，任何 `Switch` 在 `TimerPending()` 报告有睡者时重装 1 ms LAPIC tick（idle 本来就这么做），所以睡眠唤醒延迟约 1 ms，而不是「永不」（或者最好也就是一整个时间片）。

这一轮的终态：目标有采样（mf=823/msl=1056），dispatch=47 且是高频率 EEVDF 选择，片长 min=1 max=9ms 说明抢占截断看得见，零异常。

还挂着的两件事：上面 mult 阶段的过冲；kill 路径的 fd 清理和 `DrainProcZombieList` 的 FDMan 释放之间的退出/回收竞态。后者只在密集 bench 退出时开火，生产浸泡里从没出现，所以是中优先级。

`sched_bench` 以前只有模型路径。挡住它的真内核挂死——bootstrap init 直接调 `Yield`、早期 `PIT::Sleep`、init 忙等饿死同核线程——都定位并绕开了：专用线程、init 不等、包装器最后才拉网络。

## 9. 空闲线程入口先关中断

桌面门禁里 Explorer 退出时偶发 `STALL WATCHDOG`，锁地址落在每核文件缓存内部，日志先出现 `Yield under spinlock`。顺着调用栈看，持锁的是空闲线程：`sched_idle()` 里调用 `file_cache_idle_handler_hook(cpu->file_cache)`，它先拿 `s->lock`，再走文件缓存空闲回收。

`NewKernelThreadEx` 创建内核线程时把初始 `thread->ctx.rflags` 设成 `0x202`，IF 是开的。`sched_idle()` 的函数体只在循环末尾用 `sti; hlt; cli` 开一次中断，首轮进入时中断仍然开着。桌面和 Explorer 一直有可运行任务，CPU 0 的空闲线程进循环后可能在持 `s->lock` 期间被定时器抢占切走，长期排不回来，这把锁就留在被挂起的栈上。别的 CPU 一碰同一个每核缓存锁，就关中断自旋等一把不会释放的锁，最后触发停滞看门狗；CPU 级的 `held_lock_depth` 也残留成 1，后续每次 `Yield` 都重复打印警告。

修法是在 `sched_idle()` 开头补一条 `cli`，让入口状态和循环内部假设一致：中断只在 `hlt` 那一条指令期间打开。改完后用 SSFL 探针跑桌面负载，串口日志里 `Yield under spinlock` 和 `STALL WATCHDOG` 都是 0 次，`qemu_smoke.sh` 的 44 模块桌面启动也通过。

## 10. 常量

| 常量 | 值 | 含义 |
|---|---|---|
| `SCHED_STEAL_BATCH` | 8 | 推/偷批量 |
| `SCHED_STEAL_THROTTLE` | 8 | 偷扫描节流 |
| `ZOMBIE_RECLAIM_THRESHOLD/BATCH` | 8 / 16 | 僵尸线程回收阈值和批量 |
| `RIPRATE_AGING_MS` | 50 | 速率老化窗口 |
| `RIPADJ_MIN/MAX` | -4 / +4 | 直接修正范围 |
| `base_quantum` 初值 | 5 tick | 约 5 ms |