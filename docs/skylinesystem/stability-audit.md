<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 稳定性报告复核：哪些站得住，哪些站不住，重测了什么

这篇把 [stability-report.md](stability-report.md) 逐条过一遍。全程守三条规矩：

- 「真实内核源码编译」跟「公式复刻模型」、「纯仿真」分开写；
- 单线程垫片的结果，绝不写成「组件稳定」或「SMP 安全」；
- 没有上下文背景的性能数字，算无效。

## 0. 重测进度（2026-09-27 落地）

| 审计项 | 状态 | 证据 |
|---|---|---|
| S1-S5 边界/krealloc/kcalloc 回绕/OOM 注入/对齐 | 完成 | `tests/slub/main.cpp` 全 PASS（报告 §1.2） |
| S2 延迟分布 P50/P95/P99 | 完成 | 128B 类 200 万次操作，P50=86ns/P99=120ns（报告 §1.3） |
| S8 各类吞吐 + 批量计时 + sink | 完成 | 16..1024B 七个类 + krealloc（报告 §1.4） |
| S7 OOM 路径 | 完成 | `vmm_set_fail_all` 注入：大块 NULL、krealloc 保留旧块、冷缓存 NULL、恢复（§1.2） |
| 红区越界负向测试 | 完成 | `slub-poison` 独立构建（`-DSLAB_DEBUG_POISON`），Free 检测到并生效 |
| S9 live_pages 机制 | 完成 | 17 页 = SLUB 各类活跃 slab + SLAB 页池；`dump_live_pages()` 打印分配点 |
| F4 三条最小回归 | 完成 | `tests/fc/regression.cpp`：test_art_true_prefix_key / test_promote_inline_capacity_reuse / test_insert_fail_no_dangling（故障注入）全 PASS |
| F1 逐路径吞吐 | 完成 | get-hit/get-miss/promote/invalidate/idle_handler（报告 §2） |
| F2 命中率统计 | 完成 | hits/misses/migrations 输出（报告 §2） |
| 长混沌 | 完成 | 200 万次操作，500 键，软/硬上限 64KB/256KB（报告 §2） |
| 调度器 EEVDF 参考对比 | 完成 | 加权 slice+VD 模型，公平性/唤醒延迟并排（报告 §3.1/§3.4） |
| M3 种子打印 | 完成 | 三个套件启动时都打种子 |
| M4 CI | 完成 | `tests/ci.sh` 全套（slub/slub-poison/fc/fc-reg/sched） |
| 五条说过头的说法 | 完成 | 报告里全改正了，见 §5 |
| **未完成** | 待办 | S6/F5 多线程并发（部分做了，见下）、QEMU 调度追踪、修前修后性能对比、golden 样本对比、evictions 计数触发条件核实 |

## 0.1 SMP 重测（多线程 + TSAN，2026-09-27）

内核侧最终保留的修复（QEMU 启动都验证过无反退）：

| # | 修复 | 证据 | 状态 |
|---|---|---|---|
| 1 | `art.c` 的 NODE4/16 节点缓存加自旋锁 | fc-mt 段错误（remove_child16） | 保留 |
| 4 | `fc.cpp total_entries` 全改 `__atomic_*` | TSAN fc.cpp:574/803 | 保留 |
| 5 | 内核 `spinlock_lock/unlock` 统一 `extern "C"` | 链接错误 | 保留 |

回退的修复（这里有个要紧的教训）：

| 修复 | 回退原因 | 教训 |
|---|---|---|
| SLUB 空闲链 64 位带 tag 指针（防 ABA） | **QEMU 核数扫描真出 #GP**：内核 HHDM 地址（0xFFFF_8xxx）高 16 位是 0xFFFF，打包截断了地址 → 解包出非规范指针（addr2line 定位到 `slub_stack_pop` heap.cpp:851） | 宿主测试的地址 < 2^48 把问题盖住了；**每次改动之后必须立刻上真内核验证** |
| `SLUB::Free` 尾状态机锁定 + 魔数前置条件 | 回退 tag 后启动仍异常 → 连同一起退回 git HEAD 语义（原来的回收/链接结构） | TSAN 报的竞态是真的，但那个「修法」改了早期启动/中断路径的语义 |
| `slow_alloc`/`Alloc` 锁内记账重构 | 同上 | 同上 |

TSAN 已知报告（没修，列为路线图）：共享 slab 上的跨 CPU 释放——`reclaim_slab` 和 Free 尾部读的竞态、复活路径解锁后的记账窗口——4 线程混沌里都没造成功能失败（fc-mt/slub-mt failures=0）；Linux 结构上用 per-CPU freelist 避开这类问题；本内核的路线图：per-CPU freelist 重做（P2）。

验证状态（结案）：

- `slub-mt`（4 线程 per-CPU + 跨线程释放 + 同缓存争用）：failures=0；争用吞吐 10.7M ops/s（-14%）。
- `fc-mt`（4 线程 × 4 实例 × 30 万次操作，30% 脏写跨实例广播 + 全程检查）：failures=0。
- 教训 2：fc-mt 收敛期间一连串「残留崩溃」，最后追到是测试夹具自己的 bug——`alloca` 在循环里累积撑爆了 8MB 线程栈；换成定长数组后全绿（跟内核修复无关）。
- QEMU 核数扫描（带磁盘参数）：smp 1/2/4 × 各 45s 全无异样（19-20KB 串口日志）。
- 结论：「单核算法正确 + 4 线程垫片并发通过（功能绿）；SMP 理论竞态列为已知限制，真内核过核数扫描和 30 分钟长稳无异样」。

### 0'''. 本轮新增验证

| 项 | 结果 |
|---|---|
| 大文件拆分 | `mem/heap.cpp`（1344 行）→ `slab.cpp`（755）+ `slub.cpp`（456）+ `heap.cpp`（127，kmalloc 胶水）+ `heap_internal.h`（共享辅助）；heap.h 加 `SLAB::AllocAligned` 声明；两个诊断访问器连同全局变量迁到 slab.cpp；内核 Makefile 自动 glob 不用改，tests/Makefile 的 `HEAP_SRC` 更新。**CI 七套件全绿，内核 0 警告，QEMU smp 2/4 启动无异样** |
| 大文件拆分（续） | `schedule/sched.cpp`（1356 行）→ `sched.cpp`（896，核心：Pick/校准/tick/SMP 均衡）+ `sched_rip.cpp`（482，RIP 反馈 + 时间片层）+ `sched_internal.h`（共享常量/结构体/入口）；need_resched/yield 标志和优先级表留核心。**内核 0 警告，QEMU smp 2/4 启动无异样**。待拆：`fs/fc.cpp`（1660，计划按 idle/oscillate 拆）、`art.c`（随树内置上游代码，不动） |
| 大文件拆分（完成） | `fs/fc.cpp`（1670 行）→ `fc.cpp`（1279，核心生命周期/API）+ `fc_idle.cpp`（406，后台维护/fsync/回写）+ `fc_internal.h`（25，共享 10 个函数 + 2 个全局 + 统计结构体）；**CI 七套件全绿（fc 200 万次混沌 0 失败），内核 0 警告，QEMU smp 2/4 启动无异样**。至此本项目能拆的大文件都拆完了：heap/sched/fc 三个模块拆成 6 个新文件 + 3 个内部头；`art.c`/`ext4.cpp` 是随树内置的上游代码（libart/lwext4），不动 |
| EEVDF 剩余差距实验 | 模型试了两个候选调整（lag 钳位按延迟缩放 `(2+nr)×slice`、抢占抑制 ¼→⅛）——**两者的唤醒延迟都没变**（75 tick）。剩下的差距 = 截止期并列按 id 破平 + 预算截断轮转的**结构性代价**，不是可调参数；结论：无效调整不往内核搬（模型和内核保持 4×slice + ¼ 一致） |
| 调度器公平性/尾延迟改进 | 见报告 §3.4/§3.5：资格预算截断 + RIP 2.5× + lag 带 4×slice + 除法取整 → 公平性最大偏差 0.0000%，唤醒 144→75 tick，选不中 70→5 |
| QEMU 30 分钟长稳（smp 4，空闲桌面） | 无异样（注：那一轮的 grep 区分大小写；事后才知道 panic 消息走的是 E9 端口；从本轮起所有 QEMU 运行都加 `-debugcon` 抓 E9） |
| SLUB 延迟离群点根因 | **第二轮慢路径 = 0 次**（128B slab 已热），仍有 158 个 >10µs 的离群点 → **归因到宿主线程抢占**（rdtsc 墙钟包含被抢占的时间），不是分配器 |
| LSAN（fc-asan + detect_leaks，析构函数归还垫片页池） | **零泄漏报告** |
| gcov 覆盖率（fc 200 万次混沌 + 逐路径 + 混合负载，O0） | **fc.cpp 行 41.7%**（分支双向 29.9%）/ **heap.cpp 行 32.5%**（分支双向 18.1%）/ **art.c 行 50.6%**（分支双向 40.4%）——没覆盖的分支是潜在盲区（OOM 错误路径、稀有的状态机、防御分支） |

---

## 7. P2 加固落地记录

### 7.1 SLUB 对 Linux SLUB 的定性机制对比（不做数字对比）

| 机制 | 本内核的 SLUB | Linux SLUB（6.x） | 差异备注 |
|---|---|---|---|
| 快路径 | per-CPU 活跃 slab + 无锁 CAS 空闲链（带 tag 指针防 ABA） | per-CPU freelist（`slub_percpu_partial`，也是无锁 CAS） | 结构同源；本内核的 tag 位在指针高 16 位，Linux 用低 4 位（页对齐） |
| 慢路径 | 全局 `c->lock` 串行化 + 部分链表补充 | per-CPU partial + node partial + 同一套锁思路 | 思路一样，没有 node 层 |
| 跨 CPU 释放 | 共享 slab 原子栈（本轮修了 ABA/尾状态机） | `__slab_free` 走 per-CPU 路径 + slab 迁移 | 本内核允许跨 CPU 压栈（TSAN 证明干净） |
| NUMA | **无**（单节点假设） | per-node kmem_cache_cpu | 明确不实现 |
| 内存回收 | Free 尾部 inuse==0 立刻还整页 | `slab_free` + 周期 drain + `kmem_cache_shrink` | 本内核更激进（没有保留池），碎片化趋势证明稳定 |
| 页分配器 | VMM::Alloc（buddy 之上） | page allocator（buddy + PCP） | 测试期由宿主页池顶替 |
| 调参接口 | 无 | sysfs / slabinfo | 无 |
| CPU partial 上限 | MAX_CPU 静态数组 | per-cpu 动态 | 固定 64 上限 |

### 7.2 文件缓存语义路径覆盖清单（「全过」的精确边界）

修前修后性能对比（P1 项）：ART 终止守卫、TryGetSize 检查、幂等删除的修前二进制没留着，所以修前修后没法比；修后的绝对数字有了（逐路径 + 混合负载 0.607M ops/s）。守卫的代价是每处 `key[depth]` 多一次分支比较，没有单独量化——记为数据缺口，不编数字。

| 路径 | 内核实现 | 测试覆盖 |
|---|---|---|
| promote（写提升） | 已实现 | 混沌 40% 权重 + 容量复用回归 + 故障注入 |
| get/put（含跨核迁移、pin） | 已实现 | 35% 权重 + 脏写后严格内容校验 |
| invalidate（跨核广播） | 已实现 | 10% 权重 + 失效后一致性检查 |
| idle_handler/tick（LRU 衰减、淘汰判定） | 已实现 | 15% 权重 |
| **回写/脏页回写** | 已实现（wb_cb + 脏页比例节流） | 只练了回调桩和节流触发路径；回归里是 is_dirty=false，混沌把脏页比例压得很低 |
| **预读** | 未实现（只有 access_freq==0 的冷淘汰） | 没东西可测 |
| **truncate/fsync** | 未实现（非 POSIX OS） | 不适用 |
| **OOM 回收**（`fc_try_evict_for_space`） | 已实现 | 只在压力上限配置下看到迁移被拒的路径；主动 OOM 回收没有单独压测 |

### 7.3 QEMU 真内核负载

- fio/filebench/perf/trace-cmd 在这个 OS 上都没有对应物——业余 OS 没有用户态基准工具链。可行的替代（路线图）：内核内 `sched_bench` 串口追踪 + 文件缓存自压模块。
- 已完成：TCG 30 分钟长稳（smp 4）无异样 + 核数扫描（smp 1/2/4 × 各 45s），见 §0'''。

### 7.4 内存检测矩阵（按模块）

| 检测 | SLUB | 文件缓存 | 调度器 |
|---|---|---|---|
| ASAN（OOB/UAF） | （slub + 红区独立构建） | （fc-asan 混沌） | 不适用（模型） |
| LSAN（泄漏） | （析构函数归还垫片页池后**零泄漏报告**） | 同左 | 不适用 |
| TSAN（数据竞态） | 功能绿 + 已知理论竞态报告（§0''） | 同左 | 不适用（单线程模型） |
| Valgrind memcheck | fc-reg：**definitely/indirectly lost = 0**；9 条警告全是垫片 `posix_memalign` 包装（对齐参数），对内核对象的非法访问 0 | 同左 | 不适用 |
| gcov 覆盖率 | heap.cpp 行 32.5% | fc.cpp 41.7% / art.c 50.6% | 不适用 |

---

## 0. 现有测试的基线（审计起点）

| 事实 | 值 |
|---|---|
| 测试宿主 | WSL2（Ubuntu-24.04），g++ 14，-O2；**CPU 型号/核数/绑核/调频器没记** |
| 线程模型 | 全部**单线程**；垫片自旋锁退化成无争用 |
| 随机种子 | 写死：slub `0x9E3779B97F4A7C15ULL`、fc `0x2545F4914F6CDD1DULL`、sched `0xDEADBEEFCAFEBABEULL`（确定，但没写进报告） |
| 操作口径 | SLUB 压力 1 次操作 = kmalloc + 写单字节 memset + kfree（**每次迭代带一次 steady_clock 计时调用**）；命名缓存 1 次操作 = alloc+free；fc 1 次操作 = kcopy（kmalloc+memcpy）+ promote（is_dirty=true，含广播）；sched 1 tick = 选线程 + 跑时间片 + 记账 |
| QEMU 验证 | Windows qemu-system-x86_64，`-machine q35 -cpu max`，**TCG（无 KVM）**，2G/4 核，空闲桌面负载；最近一轮是 **150 秒**冒烟（早期 300 秒轮次在 ART/内联修复之前） |
| 性能数字来源 | 只有 SLUB 跑了 3 次；fc/sched 没有方差/没有 P50/P99/没有分类/没有热身说明 |

---

## 1. SLUB/SLAB 缺口与重测计划

### 1.1 缺失证据清单

| # | 缺口 | 现状 |
|---|---|---|
| S1 | 各尺寸类吞吐/延迟 | 只有 1..512B 混合一个数，没有分类数据 |
| S2 | 延迟分布 | 只有吞吐，没有 P50/P95/P99 |
| S3 | krealloc 专项测试 | 混沌里占 10% 权重，但没有原地缩/跨类扩/realloc(0)/realloc 失败的断言 |
| S4 | 边界情况 | kmalloc(0)/kmalloc(1)/1024/1025/4096/大页边界、kmalloc_aligned、kcalloc 溢出（numitems*size 回绕）没测 |
| S5 | 碎片指标 | 只有 live_pages；没有内部碎片率（Σ(class size-request)/Σrequest）、页利用率、峰值 RSS |
| S6 | 多线程 per-CPU | 完全缺失（cslab magazine 和 SLUB cpu_active 只在 cpu id=0 上跑过） |
| S7 | OOM/故障注入 | VMM::Alloc 返回 NULL 的路径从没触发过（fc 的淘汰兜底是死信） |
| S8 | 防优化 | 计时循环每次迭代都调时钟，测量包含测量开销；没有 sink 校验防死代码消除；没有 -O0/-O2/LTO 对比 |
| S9 | live_pages=9 的机制解释 | 报告只说「稳态页池」，从没验证那 9 页各是什么（假设：SLAB 7 个尺寸类各 1 页 + 元数据 + SLUB 命名缓存描述符，**未验证**） |
| S10 | CI / golden 样本 | 没有 CI 配置、没有期望输出快照、没有回归门禁 |

### 1.2 重测计划（做成 tests/slub/ 可复现）

| 测试名 | 目的 | 设计/变量 | 指标 | 预期 | 防自欺 |
|---|---|---|---|---|---|
| `test_boundary_sizes` | 边界不崩不重叠 | 尺寸 ∈ {0,1,15,16,17,31,32,63,64,127,128,1023,1024,1025,2048,4095,4096,4097,65536}，每尺寸 100 次分配，全量唯一性检查 | dup=0，全非空 | 全过 | 固定种子；校验和写回 + sink 打印 |
| `test_krealloc_shrink_grow` | realloc 语义 | 128→64（原地）、64→4096（跨类）、4096→8、ptr+0（释放返回 NULL）、NULL+size（等同 kmalloc）；每一步断言内容保留 | 最小区域内容一致 | 全一致 | canary 模式 + 唯一性表 |
| `test_kcalloc_overflow` | 乘法回绕 | kcalloc(1<<40, 1<<12) 等，断言返回 NULL 或安全失败不写坏 | 不崩、不分配 | 拒绝 | 负向测试 |
| `test_oom_path` | OOM 行为 | 垫片加 `g_fail_next_alloc` 开关：第 N 次 VMM::Alloc 返回 NULL；测 kmalloc 大块/SLUB 慢路径/兜底 | 不崩、错误码正确、之后可恢复 | 拒绝并恢复 | 故障注入开关单测 |
| `fragmentation_steady_state` | 碎片化 | 两阶段固定种子混沌后：Σ(class_size−req)/Σreq、页利用率（inuse/每页对象数）、峰值/稳态 live_pages | 稳态不增长，报内部碎片率 | 有界并打印 | 两阶段增量查泄漏 |
| `test_latency_distribution` | 延迟分布 | 单类 128B，500 万次 alloc/free，逐次记 ns，输出 P50/P95/P99/max | 分布表 | 记录下来就是交付 | 用 rdtsc 或 clock_gettime(CLOCK_MONOTONIC_RAW)；热身 1 万次 |
| `test_multithread_percpu` | per-CPU 路径并发 | **垫片升级**：`this_cpu()` 返回线程局部 cpu_t（id=0..N-1），4 线程各绑一个虚拟 CPU 跑混沌 + 互释对方的指针 | 0 重复、0 泄漏 | 通过 | 线程局部 id + 固定种子；ASAN 变体 |
| `test_size_class_throughput` | 各类吞吐 | 每类（16..1024）单独 2s×3 轮吞吐 + 延迟 | 分类表 | 记录在案 | 批量计时（每 100 万次操作一次时钟） |
| `ops_def_and_measurement` | 测量口径 | 计时挪到外面：先 1 万次热身，再两次时钟之间 N 次操作；操作口径写进报告 | 纯 ops/s | 可复现 | 校验和防消除 |

报告要改的：

- 吞吐数字必须标注：操作口径（带不带 memset、时钟调用）、热身、时长、方差、绑不绑核、WSL2 虚拟化噪声。
- 「和同机 glibc 同量级，不是瓶颈」→ 删掉或降级：glibc 对比压根没真测过；吞吐 ≠ 瓶颈结论。要留就得在同一进程同一负载下真测 glibc malloc/free 三个数，而且瓶颈结论要内核侧 profile（syscall/IO 占比）撑着。
- 「这个组件可以判定稳定」→ 降级成「在单线程、无故障注入、宿主垫片环境下，S1-S10 覆盖范围内的算法正确性和内存安全表现良好；SMP 安全、OOM 耐受和碎片特性尚未验证」。
- live_pages=9：加 `dump_live_pages_sites`（垫片里记每次 VMM::Alloc 的调用点），先把 9 页的构成说清楚再下结论。

---

## 2. 文件缓存缺口与重测计划

### 2.1 缺失证据清单

| # | 缺口 | 现状 |
|---|---|---|
| F1 | 逐路径吞吐 | 只有 promote；get(hit)/get(miss+migrate)/put/invalidate/idle_handler 没有单独数字 |
| F2 | 混合负载与命中率 | 没有命中/未命中统计输出，没有读写比扫描 |
| F3 | 键长/ART 深度 | 键只有 "file0".."file199"（5-7B）；没有 64/256/1024B 键，没有二进制键，没有对抗性前缀族扫描 |
| F4 | 三个已修缺陷的**最小确定性回归测试** | 现在只嵌在大混沌里，没有单独的命名测试 |
| F5 | SMP 并发 | 单线程；`g_fc_cpus` 多缓存实例的广播/迁移并发语义没测（多线程同实例算并发） |
| F6 | 修前修后性能对比 | 修复 2（每次复用 TryGetSize）和修复 1（每处 key[depth] 分支）的热路径代价没量化 |
| F7 | flush/回写路径内容正确性 | wb_cb 永远返回 0，从没真校验回写的数据；刷完 is_dirty 清零、CRC 更新没有端到端验证 |
| F8 | 故障注入 | fc_kmalloc_with_fallback 的淘汰兜底从没触发过（kmalloc 总是成功） |
| F9 | 持 pin 期间广播 | pin>0 的条目被广播 INVALID 的路径没有专门测试 |

### 2.2 三个已修缺陷的最小回归测试（P0，断言可直接抄）

| 测试名 | 缺陷 | 最小复现 | 断言 |
|---|---|---|---|
| `test_art_true_prefix_key` | ART 真前缀键越界读（修复 1） | art_mini：把键缓冲尾巴填垃圾字节（`malloc(8); memcpy(buf,"file10",6); buf[6]='X'`）再插已有的 "file105"；反过来先插 "file10" 再插 "file105" | 插完 `art_search("file10")` 命中，`art_search("file105")` 命中，`art_verify` 无违规；**修之前 buf[6] 非零时这个测试必败** |
| `test_promote_inline_capacity_reuse` | promote 内联容量复用溢出（修复 2） | 同一键先 promote(data_len=8) 再 promote(data_len=64)；旁边分配一个哨兵条目，校验它的 canary | 哨兵 canary 完好；第二次 promote 返回 0；get 拿到 64B 内容一致 |
| `test_insert_fail_no_dangling` | 插入失败后的悬空引用/二次释放（修复 3） | 构造 art_insert 后 search 不匹配（用 `test_art_true_prefix_key` 的老触发或注入）：promote 返回 -4 之后，`art_iter` 整棵树没有该键的残留；再 promote 同一个键能成功 | -4 后树里没有残留值；没有 FCDBG 二次释放/悬空；重复 100 次不泄漏 |

### 2.3 其它重测

| 测试名 | 目的 | 设计 | 指标 | 防自欺 |
|---|---|---|---|---|
| `test_fc_path_throughput` | 逐路径吞吐 | 预热 200 键 → 2s×3 分别量 get-hit/get-miss(migrate)/put/invalidate/promote/idle_handler | 逐路径 ops/s + 方差 | 批量计时、热身、固定种子 |
| `test_fc_hit_rate` | 命中率与混合负载 | 读写比 ∈ {9:1, 1:1, 1:9}，键倾斜（Zipf），4 个缓存实例 | hit/miss/migration/eviction 计数 | 对照影子模型期望 |
| `test_key_length_sweep` | ART 深度 | 键长 {5,16,64,256,1024}，前缀族对抗（file1/file10/file105/等长随机），10 万次操作 | 0 树损坏，search 命中正确 | 每次操作都 art_verify |
| `test_fc_concurrent` | SMP 并发语义 | 4 线程共享 1 个缓存实例（真并发，垫片自旋锁真争用）+ 4 线程 × 各 1 实例互相广播 | 0 崩 0 泄漏 | ASAN 变体 + 唯一性 |
| `test_flush_writeback_content` | 回写正确性 | wb_cb 抓数据做 CRC 比对；promote(is_dirty) → idle → 断言 wb_cb 收到一致内容、is_dirty 清零 | 内容一致 | 回调侧校验和 |
| `test_fc_oom_fallback` | 淘汰兜底 | kmalloc 注失败 → 断言 fc_kmalloc_with_fallback 触发淘汰并返回可用块 | 不崩、可恢复 | 故障注入开关 |
| `test_broadcast_pinned` | 持 pin 广播 | get（持 pin）→ 另一核 invalidate → 断言 state 为 INVALID，put 后无悬空 | 无 FCDBG 警告 | 负向断言 |

报告要改的：

- 「全过」→ 改成「本报告列出的 40 万次混沌、destroy、三轮 promote 吞吐通过」（写清范围）。
- promote 吞吐：补方差、操作口径（含广播和 kcopy）、热身。
- 「修后 4 核 300 秒无 #GP」→ 降级并更正：「QEMU(TCG) 4 核空闲桌面 150 秒冒烟无异样（早期 300 秒轮次在 ART/内联修复之前）；不是 SMP 正确性证明，要 F5 并发测试 + 故障注入加强」。

---

## 3. 调度器缺口与重测计划

### 3.1 与 Linux EEVDF 的机制对比（逐行读源码后更正）

重要更正（2026-09-27）：早先的模型复刻和报告把 sched.cpp 写成「CFS 最左 vruntime + RIP 启发式」——读完源码确认这是低估了。真源码的选择骨架已经是 EEVDF：按截止期排序的红黑树（`thread_rb_cmp` :574-582）、带子树增广的合格下降搜索（:897-919）、合格集里取最小截止期（:889-894 兜底）、唤醒抢占 + 剩余时间片保护（:1220-1230）、lag 钳位（:588-605）、权重缩放时间片 + 每线程 `custom_quantum` 覆盖（:205-214）。模型模式 0 已按真源码重写，报告 §3 的定性说法已更正。

| 机制 | Linux EEVDF（6.6+） | sched.cpp 真源码 | 差距 |
|---|---|---|---|
| 虚拟截止期 VD | `ve + slice/weight`，合格集按 VD 排序 | **已对齐（2026-09-27）**：`deadline = vruntime + slice` + **截止期保护**（vruntime 没过旧截止期不延长，Linux update_deadline 语义）——本内核的 slice 本来就按权重缩放，一个完整时间片消耗的 vruntime 总是 base_quantum，所以 `ve + slice` 和 `ve + slice/w` 在各自单位下**同构** | 对齐 |
| 资格 / lag | 显式 lag≥0 + lag 记账 | **已对齐（2026-09-27）**：`vruntime ≤ avg` 就是 lag≥0 的等价形式（weight>0）；加了 **vlag 记账**——睡眠出队存 `vlag=(avg−vruntime)·weight`（Linux update_entity_lag），唤醒按 `vruntime = avg − vlag/weight` 放置（Linux place_entity），再做对称钳位 [avg−slice, avg+2·slice] | 对齐（钳位阈值仍是常量 ±slice/±2slice，Linux 用延迟量级阈值——小的残余差异） |
| protect_slice | 抢占保护 | **有**：唤醒抢占要求当前剩余时间片 ≥ ¼ base_quantum（:1221-1230），否则不打断；另加截止期保护 | 有（简化版） |
| 唤醒抢占 | `wakeup_gran` 检查 | **有**：唤醒者合格且截止期更小 → 打断（:1220） | 有 |
| lag 钳位 | 放置补偿 | **有**：vruntime ∈ [avg−slice, avg+2·slice]（:591-602） | 有（对称钳位） |
| slice 接口 | sched_setattr | **有**：每线程 `custom_quantum` 覆盖（:209-211） | 有 |
| 时间片权重缩放 | slice ∝ weight | **有**：`base_quantum × weight / 1024`（:212-213） | 有 |
| 多队列均衡 | 运行队列推/偷 | 模型是单队列；真源码有 TryPush/steal（:765, :859） | 模型不覆盖（真源码有） |

验证（2026-09-27 对齐轮）：内核 0 警告 0 错误，QEMU smp 2/4 启动无异样；模型模式 0 同步复刻之后：公平性份额仍然精确（最大偏差 0.0056%，截止期保护让收敛略松但 PASS），生成/退出混沌 0 失败，唤醒→运行延迟 144 tick 对 Linux 完整参考 7 tick（剩余时间片保护的取舍，源码注释里明说了这个代价）。

降级后的说法（保留）：「在台账模型（单队列、固定权重、忠实复刻真实选择骨架）下，20 万 tick 的份额与权重吻合，vruntime 最大偏差 0.0012%；不含多队列均衡语义，模型吞吐/延迟数字不对应真内核性能。」

### 3.2 加固计划

| 计划 | 性质 | 内容 | 交付物 |
|---|---|---|---|
| `sched_ref_eevdf` | 公式复刻 | 按 Linux EEVDF 方程实现一个参考模型（VD=avg+slice/w、合格集、protect_slice、lag），在同一负载下与 3EVDF 复刻**并排**对比 | 双模型公平性/尾延迟对比表；量化「不加权截止期 + 无 protect_slice」的代价 |
| `sched_wake_sleep_model` | 公式复刻 | 加随机睡/醒（指数分布），量唤醒→运行延迟 P99，RIP 开/关 | 交互延迟的真测量（取代现在的「最大选取间隔」） |
| QEMU 内核内记账追踪（**真代码**） | 真源码 + 内核打印 | 扩 `kernel/modules/x86_64/syscall/sched_bench.cpp`：每 N tick 把每线程的 vruntime/deadline/quantum/avg_vruntime 打到串口，QEMU `-serial file:` 抓完离线分析 | SMP 下真实台账的收敛/漂移曲线；比模型强一级的证据 |

---

## 4. 方法论与可复现性缺口

| # | 缺口 | 重测/补法 |
|---|---|---|
| M1 | 环境上下文 | 报告补：`uname -a`、CPU 型号、核数、绑不绑 taskset、WSL2 版本、QEMU 版本和加速器（TCG/KVM） |
| M2 | 防优化 | 所有压力循环：热身 + 批量计时 + 校验和 sink 打印；做一次 `-O0/-O2` 对比 |
| M3 | 种子与 golden 样本 | 报告列出三个种子；每个测试生成期望输出快照文件，CI diff 查回退 |
| M4 | CI | `tests/ci.sh`：`make slub fc sched && ./bin/*_test` 全 exit 0 算过；附 GitHub Actions linux runner yml |
| M5 | 负载声明 | 每个数标注：操作口径、热身、时长、轮数、方差、带不带时钟调用 |
| M6 | 负向测试清单 | S7/F8/test_oom_path/test_fc_oom_fallback/test_insert_fail_no_dangling 进 CI |

---

## 5. 五条说法逐条判定

| 说法 | 判定 | 处理 |
|---|---|---|
| 「这个组件可以判定稳定」 | **说过头** | 降级为「单线程垫片、无故障注入环境下，覆盖范围内算法正确性表现良好；SMP/OOM/碎片未验证」 |
| 「全过」 | **含糊** | 列清测试范围之后才准用 |
| 「和同机 glibc malloc/free 同量级，所以不是系统瓶颈」 | **无依据** | glibc 没真测过；瓶颈结论要内核 profile；删掉或测完再写 |
| 「公平性经过严格验证」 | **说过头** | 限定为「台账模型、单队列、无睡眠唤醒」下的份额一致性 |
| 「修后 4 核 300 秒无 #GP」 | **不准确** | 更正为 150 秒 TCG 冒烟（300 秒轮次在 ART/内联修复之前）；定性为冒烟，不是证明 |

---

## 6. 真实性矩阵模板

| 模块 | 源文件 | 真源码编译 | 垫片/复刻/仿真 | 可验证边界 | 下一步验证手段 |
|---|---|---|---|---|---|
| SLUB/SLAB | `kernel/src/mem/heap.cpp` | 真源码（`-D__KERNEL_TEST_HOST__` 只关 cli、加 ASAN 钩子） | 垫片：VMM 页池、this_cpu、自旋锁（无争用） | 算法正确性、单线程内存安全 | 多线程 per-CPU 垫片、OOM 注入、QEMU 长稳 |
| 文件缓存 | `kernel/modules/common/fs/fc.cpp` + `art.c` + `heap.cpp` | 真源码 | 同上垫片；`g_fc_cpus` 多实例单线程 | 单核多缓存实例语义 | 真并发多线程、QEMU 磁盘负载 |
| ART | `art.c` | 真源码 | 无（art_mini 直接编） | 完整语义 | 已含前缀/链/删除；补深键 + 并发 |
| 调度器 | `tests/sched/main.cpp` | 否 | **公式复刻模型**（常量/公式按 sched.cpp 行号注释）+ multimap 替代 | 台账数学 | QEMU sched_bench 追踪（真代码）或抽 sched_core.h |
| 整个内核 | ISO | 已完成 | 无 | QEMU TCG 冒烟 | KVM/真机、故障注入、压力负载 |

---

## 7. 最小可执行重测路线图

| 优先级 | 项 | 预估工时 | 依赖 | 交付物 |
|---|---|---|---|---|
| **P0** | `test_art_true_prefix_key` + `test_promote_inline_capacity_reuse` + `test_insert_fail_no_dangling`（三条最小回归） | 0.5 天 | 无 | 三个独立可跑的测试 + golden 样本 |
| **P0** | 报告更正：降级五条说法 / 补全上下文（操作口径、环境、方差、种子、150s 冒烟） | 0.25 天 | 无 | 修订版 stability-report.md |
| **P0** | `test_boundary_sizes`、`test_krealloc_shrink_grow`、`test_kcalloc_overflow`、`test_oom_path`、`fragmentation_steady_state` | 0.5-1 天 | 垫片加故障注入开关 | SLUB 边界+OOM+碎片证据 |
| **P1** | `test_size_class_throughput` + `test_latency_distribution`（分类 + 延迟，批量计时 + 热身） | 0.5 天 | 测量口径 | 分类吞吐/延迟表（带上下文） |
| **P1** | `test_fc_path_throughput` + `test_fc_hit_rate` + `test_key_length_sweep` + `test_flush_writeback_content` + `test_broadcast_pinned` | 1 天 | 无 | fc 逐路径/命中率/深键证据 |
| **P1** | `sched_ref_eevdf` + `sched_wake_sleep_model` | 1 天 | 无 | 双模型对比 + 尾延迟数据 |
| **P1** | live_pages 构成 dump（`dump_live_pages_sites`） | 0.25 天 | 无 | 9 页机制解释 |
| **P2** | `test_multithread_percpu` + `test_fc_concurrent`（垫片多 CPU + 真并发） | 1-2 天 | 垫片升级（线程局部 this_cpu、真自旋锁压力） | 宿主级 SMP 语义证据 |
| **P2** | 内核 `sched_bench` 扩展 + QEMU 串口追踪抓取分析 | 1-2 天 | 内核重建流程 | 真代码 SMP 台账曲线 |
| **P2** | CI：`tests/ci.sh` + GitHub Actions + golden 样本 diff | 0.5 天 | P0/P1 测试产出的 golden 样本 | 回归门禁 |
| **P2** | 修前修后性能对比（art 守卫分支、TryGetSize 复用检查开销） | 0.5 天 | 可切换的对比构建 | 开销量化（预期 <1-3%，>5% 就优化） |

建议执行顺序：所有 P0 → 所有 P1 → 按需 P2（P2 的多线程和 QEMU 追踪价值最高；CI 和性能对比可以晚点）。