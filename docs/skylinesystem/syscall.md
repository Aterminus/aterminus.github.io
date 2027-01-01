<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 系统调用 ABI（不是 POSIX）

源码：`kernel/include/arch/x86_64/schedule/syscalln.h`、`kernel/src/arch/x86_64/schedule/syscall.cpp`、`syscall/*.cpp`。

SkylineSystem 不追求 Linux/POSIX ABI 兼容。下表按编号顺序列出 0-16 的基础调用，再加上后来补到 31 槽的新增。kmod 的固定契约表现在是 0..31（32 项，没有保留空洞）；槽 32 是保留区 32..63 里的一个 Tier0 调试入口，33 是 `SYSCALL_ECO` 生态编号控制槽，34 是 `SYSCALL_VPERM` 虚拟权限管理槽，其余保留槽仍未定义。寄存器约定以 `lib/base/arch/x86_64/syscall.c` 和各调用在 `syscall/` 下的实现为准，这篇文档只钉编号和语义。

2026-11 新增：固定槽 22 = `mkdir`（`ext4_dir_mk`，Setup 用来建 `/mp/system`），固定槽 23 = `readdir`（`ext4_dir_open` / `ext4_dir_entry_next`，Explorer 用来枚举真正的 ext4 目录），固定槽 31 = `child_event`（桌面排空子进程退出事件，取代 500ms 一次的 `sys_kill(pid,0)` 轮询），以及保留调试槽 32 = `sched_ctl`（见 §1）。

2026-12 调整：保留调试槽 33 = `SYSCALL_ECO` 读写当前进程的 `eco` 行号（见 §1）；系统调用分发统一改为查二维全局表 `g_eco_syscall_table[eco][nr]`，`eco=0` 为 Skyline 原生行，非 0 行由模块整行注册。

## 1. 调用约定

- 入口走 MSR `LSTAR`，由 `syscall_init()` 安装。
- 调用号在 `rax`；参数按 System V 的寄存器顺序。
- 返回值在 `rax`；负数是错误码。
- 内核侧处理要么关中断收尾，要么在自旋锁下收尾。返回时 `swapgs` 切回用户 GS。

### 调试：调度器进度反馈控制（32，2026-11）

| # | 名称 | 语义 |
|---|---|---|
| 32 | `SCHED_CTL` | `(op, arg)`：op 0 = 取解析后的模式（`0` 关、`1` RIP、`2` PMU）；op 1 = 设置，`arg` 取 0..3（`3` = AUTO），返回解析后的新模式；op 2 = 取原始存储模式（可能是 `3` AUTO）；op 3 = 取 PMU 信息位图（bit0 可用，bits 8..15 版本，bits 16..23 固定计数器数，bit24 退休指令计数器，bit25 CPUID 宣称/通过门限，bit26 宣称但自检失败，bit27 MSR 访问出错）；op 4 = 唤醒抢占请求数；op 5 = `CheckPreempt` 自发 IPI 次数；op 6 = 同 CPU 请求数；op 7 = 跨 CPU 抢占 IPI 次数；op 8 = `Switch` 入口消费掉挂起 `need_resched` 的次数；op 9 = PIT `Tick` 入口消费并让出 CPU 的次数；op 10/11/12 = 同 CPU 唤醒到消费的延迟计数 / TSC 周期和 / TSC 周期最大值；op 13/14/15 = 跨 CPU IPI 到下一次 `Switch` 的延迟计数 / TSC 周期和 / TSC 周期最大值；op 16 = 向 CPU `arg` 注入一条诊断 SCHED_VEC（仅可信）；op 17 = HPET 校准的 TSC 每毫秒周期数；op 18 = 清零 IPI 延迟计数（仅可信）；op 19/20/21 = 每 CPU 相邻两次调度器 `Switch` 入口的间隔：次数 / 微秒和 / 微秒最大值；op 22 = 清零 tick 间隔计数（仅可信）；op 23 = 耗时超过 5 ms 的系统调用次数；op 24 = 诊断用安全 MSR 自检（喂非法 MSR；bit0 = 读 #GP 被捕获，bit1 = 写 #GP 被捕获；仅可信）；op 25 = 当前持有的 kmod 平台锁数（正常为 0；STALL 转储会打出每把锁的调用者栈）；op 26 = 跑一次 PMU 自检并返回退休指令增量（0 = 不可用/没在计数；仅可信）；op 27 = 每 CPU 的 PMU 延迟初始化位图；op 28/29/30 = 每 CPU 上下文切换次数 / `(thread_steals<<32 \| steal_attempts)` / `(push_success<<32 \| try_pushes)`，`arg` = CPU 号；op 31 = 每 CPU 运行队列状态 `(thread_count<<32 \| bit0 has_runnable \| bit1 has_surplus)`；其余 op 返回 `-EINVAL`。 |

槽 32 在保留区 32..63 里，不在 0..31 的固定契约表里，所以契约数还是 32。它由 Tier0 实现（`syscall_registry.cpp` → `SchedCtlGet/Set/Raw/PmuInfo`），启动期的 `hw` 探针在用：原版 QEMU 打 `[hw] sched_ctl: before=0 set_auto=0 after=0 raw=3 pmu=0x0`，其中 AUTO 因 PMU 不可用解析为关；`tests/pmu/` 里打过补丁的 TCG 模型则是 `before=2 set_auto=2 after=2 raw=3 pmu=0x3010201`。同一个探针退出前还会套用一个可选的 `/mp/sched.mode` 文件（第一行 0..3），并打 `[hw] sched.mode=N -> resolved=M raw=K`，所以做模式 A/B 只要在磁盘镜像里换一个文件。原版 QEMU 上 `sched.mode=2` 打 `resolved=1 raw=2`：请求存下来了，但没有 PMU，生效信号回落到 RIP。

### 调试：生态编号控制（33）

| # | 名称 | 语义 |
|---|---|---|
| 33 | `SYSCALL_ECO` | `(op, arg)`：op 0 = 查询当前进程 `eco`；op 1 = 设置 `eco=arg`，目标行未注册返回 `-ENOSYS`；op 2 = 查询目标行是否已注册并就绪，返回 0 或 1；其余 op 或越界参数返回 `-EINVAL`。 |

`eco` 是进程描述符里的行号，默认 0。`syscall_handler`（`kernel/src/arch/x86_64/schedule/syscall.cpp`）完成用户 RIP 检查后，先经内联函数 `thread_effective_eco(cur_proc, Schedule::this_thread())` 取生效行号：线程级 `eco_override` 覆盖优先，否则用所属进程的 `proc->eco`；再统一执行 `frame->rax = KmodEcoDispatch(eco, frame)`：第 0 行的固定槽和动态槽装治理哨兵，遇哨兵进 `KmodSyscallEntry(frame)`；第 1 行由 SSFL 通过 `KmodEcoRegisterTable` 注册 374 个 Linux 调用入口（完整 271/受限 44/简化 40，废弃 19 只返回 `-ENOSYS`）。`fork` 复制父进程 `eco`；`sys_load` 创建的新进程继承调用者的**生效 eco**（`thread_effective_eco` 取值，见 [ssfl-linux.md](ssfl-linux.md) 原生启动槽一节），子进程 vperm 子掩码也按生效 eco 取交集。切到非 0 行后 33 号按该行的语义解释（Linux 行是 `dup2`），没有切回 0 的入口。

### 调试：虚拟权限管理（34）

| # | 名称 | 语义 |
|---|---|---|
| 34 | `SYSCALL_VPERM` | `(op, a1, a2, ...)`：op 0 = 读自身 vperm 与行策略；op 1 = 查询指定 eco 行策略（需模块查询位）；op 2 = 单向降权清位；op 3 = 落权到指定域（仅受信）；op 4 = 审计环快照（仅受信）；op 5 = 审计计数（仅受信）。位布局、行策略与默认域掩码见 [vperm.md](vperm.md)。 |

`kernel.eco.v1` 契约导出 `KmodEcoRegisterTable(eco, module_name, entries, count)`，要求模块具备 `KMOD_CAP_SYSCALL_IMPL`，行所有者唯一，整行可重注册覆盖，模块卸载或撤销时整行清空；空槽或越界调用号返回 `-ENOSYS`。

### SSFL eco=1 行内原生槽（400/401/402/403）

除 Linux 标准调用号外，SSFL 在 eco=1 行内注册了四个供原生桌面调用的原生入口（细节见 [ssfl-linux.md](ssfl-linux.md) 原生启动槽一节与 [skygui-linux-apps.md](skygui-linux-apps.md)）：

| 槽 | 名称 | 语义 |
|---|---|---|
| 400 | `ssfl_spawn_linux_entry` | 接受 ELF 路径与参数，完成动态重定向、辅助向量重写和 eco 切换后启动 Linux 子进程 |
| 401 | `ssfl_wait_child_entry` | 原生宿主等待 Linux 子进程退出 |
| 402 | `ssfl_launch_tool_entry` | 通用外部工具入口，按 `tool_id` 分派：0 GCC 工具链、1 `linuxgui_demo`、2 `x11_server`、3 `wayland_server`、4 `x11_demo`、5 `wayland_demo`；其余 `tool_id` 返回 `-EINVAL` |
| 403 | 桌面原生桥 | 供 desktop 枚举在册窗口、投递输入、请求关闭、强制回收与投递焦点事件 |

402 的 `tool_id` 2..5 对应 X11 / Wayland 协议栈四个静态 ELF，套接字路径、协议子集与 `SCM_RIGHTS` 共享内存见 [x11-wayland.md](x11-wayland.md)。

### eco=1 行内凭据调用（102..123）

SSFL 在 Linux 兼容行内把 uid/gid 凭据类调用接到内核 cred 上：`getuid`/`getgid`/`geteuid`/`getegid`/`getresuid`/`getresgid` 先从内核同步再返回本地身份；`setuid`/`setgid`/`setreuid`/`setregid`/`setresuid`/`setresgid`/`setfsuid`/`setfsgid`/`setgroups`/`getgroups` 按 UNIX 规则校验后改本地状态再提交内核。凭据镜像布局、root 与非 root 判定、附加组上界、文件属主/属组权限矩阵，以及与 vperm 门禁的分工，见 [uid-gid-vperm.md](uid-gid-vperm.md)。

桌面的 `[perf]` 行还会追加 `preempt=<req>/<fires>/<self>/<ipi>/<consumed>/<tick>`（op 4..9）、`wake=<avg_us>/<max_us>`（op 10..12）、`ipi=<avg_us>/<max_us>`（op 13..15）、`cursor=<avg_us>/<max_us>` 和 `csleep=<avg_us>/<max_us>`（用户态光标延迟：总耗时，以及睡眠返回那一段）、`slow=<n20>/<n50>`（超过 20/50 ms 的光标事件数）、`tgap=<avg_us>/<max_us>`（op 19..21）、`sslow=<count>`（op 23）。一次实机启动就能看出请求是跨 CPU（IPI）还是同 CPU（need_resched）、`CheckPreempt` 有没有把它转成自发 IPI、挂起标志有多少是在 `Switch` 入口还是 PIT tick 的 `Yield` 里被消费的，以及两条唤醒→消费路径各自多长。`hw` 探针也会故意走跨 CPU 路径：QEMU 上 `[hw] ipi_lat: sent=3 n=3 avg_us=113 max_us=212`（经 op 16/18/13..15/17）。

## 2. 调用表

### 文件 I/O（0-5）

| # | 名称 | 语义 |
|---|---|---|
| 0 | `FOPEN` | 打开路径，返回文件描述符 |
| 1 | `FWRITE` | 按 fd 写 |
| 2 | `FREAD` | 按 fd 读 |
| 3 | `FCLOSE` | 关闭 fd |
| 4 | `FLSEEK` | 移动文件偏移 |
| 5 | `FSIZE` | 查询文件大小 |

底下是 VFS 层：哈希表挂载点解析加分片红黑树 fd 分配器。见 [filesystems.md](filesystems.md)。

### 进程与线程（6-13）

| # | 名称 | 语义 |
|---|---|---|
| 6 | `THREAD_LAUNCH` | 在当前进程里起一个线程 |
| 7 | `GETTID` | 当前线程 id |
| 8 | `GETPID` | 当前进程 id |
| 9 | `EXIT` | 线程或进程退出 |
| 10 | `PMMAP` | 把物理或设备内存映射进用户地址空间 |
| 11 | `YIELD` | 主动让出 CPU（3EVDF 很少需要，留着） |
| 12 | `LOAD` | 装载 ELF 镜像 |
| 13 | `LAUNCH` | 建进程并启动 ELF；`/mp/desktop.elf` 就是这么起来的 |

进程和线程描述符挂在 `pid2proc_tree` 上，一棵 ART 基数树，由 `PID2PROC_TREE_LOCK` 保护。`NOT_RUNQ_P` 是当前不在运行队列上的线程集合。

### 内存（14-15）

| # | 名称 | 语义 |
|---|---|---|
| 14 | `MMAP` | 用户 mmap：匿名、文件映射或共享帧 |
| 15 | `MUNMAP` | 解除映射 |

底下是 VMA 层（`vma.cpp`）、大页和 CoW。见 [memory.md](memory.md)。

### 系统信息（16）

| # | 名称 | 语义 |
|---|---|---|
| 16 | `SYSINFO` | 在线 CPU 数、内存布局、特性位；合成器读它来决定起几个 worker |

### 目录枚举（23，2026-11）

| # | 名称 | 语义 |
|---|---|---|
| 23 | `READDIR` | `(const char* path, char* buf, uint64_t cap, uint64_t flags)` → 写入字节数，或负 errno |

`sys_readdir` 在 `kernel/modules/x86_64/syscall/fops.cpp`，由内建组件 `kernel.syscall.file` 注册到固定槽 23——以前这里是个保留空洞。它用 `GetMount()` 解析挂载点，只接受 ext4（其他文件系统返回 `-ENOSYS`），然后用树里 lwext4 层的 `ext4_dir_open()` / `ext4_dir_entry_next()` / `ext4_dir_close()` 枚举。不加额外的挂载锁。

输出是按行文本而不是二进制结构体，内核和用户态不用就布局和对齐达成一致：

```
d|<name>\n     目录
f|<name>\n     普通文件
?|<name>\n     其他 inode 类型
\0             结尾符（不计入返回值）
```

- `.`、`..` 和 `inode == 0` 的空洞在内核里滤掉。
- 名称是 ext4 目录条目的原始字节（≤ 255），不带路径前缀。
- `cap` 钳到 64 KiB。溢出时内核停在最后一个完整行，绝不截在名字中间。
- 错误：`-EINVAL`（cap=0 或过大）、`-EFAULT`（用户指针坏）、`-ENOENT`（没有挂载点）、`-ENOMEM`、`-ENOSYS`（非 ext4）、`-EIO`（ext4 返回码）。

用户态这样调：`syscall(SYSCALL_READDIR, path, buf, cap, 0, 0, 0)`。`programs/explorer/` 是第一个用户：排序时目录在前，经 `fopen`/`fsize` 问大小，内核返回 `-ENOSYS` 时回退到老的静态 `/mp/files.index`。

## 3. 取舍

- 故意薄。没有信号投递（`syscall/signal.cpp` 是桩），没有完整 socket 家族，没有 futex。那些策略在用户态。
- 机制最小：线程、内存映射、文件、sysinfo。窗口系统、合成器、shell 全在用户态拼。
- 编号区间保持稳定。0..31 固定契约已满；槽 32 是 Tier0 调试入口，槽 33 是 `SYSCALL_ECO`，槽 34 是 `SYSCALL_VPERM`，35..63 保留给后续原生扩展，所以新调用不能插进已有编号——重编过的用户 ELF 会调到错误的入口。eco=1 Linux 行的编号（102 起）走 SSFL 整行注册，不在原生 0..63 区间内。
- 分发只有一条路径：`syscall_handler` 查二维全局表 `g_eco_syscall_table[eco][nr]`，行号来自 `thread_effective_eco`——线程级 `eco_override` 覆盖优先，否则用 `proc_t::eco`。`eco=0` 原生行靠治理哨兵接回 `KmodSyscallEntry`，非 0 行由模块整行注册并在模块 epoch 内调用表项。