<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# SSFL：内核之外的 Linux 系统调用兼容层

SSFL 是一个独立仓库（[Aterminus/SSFL](https://github.com/Aterminus/SSFL)），MIT 许可。它把 Linux x86_64 的系统调用接到 SkylineSystem 已有的模块导出、VFS 契约、时间契约，以及原创 SkyExt4 与 SkyFAT 的公开接口上，产物只有一个 `ssfl_linux.ko`。内核只提供通用的二维全局系统调用表和整行注册接口，没有写死 Linux 调用号，固定槽位编号也没有为它改动。

主仓库的 `.gitignore` 忽略了 `SSFL/`，所以它和内核源码分开提交、分开打标签。`make kernel` 会在工作区存在 `SSFL/Makefile` 时多构建这一步；GitHub 的干净检出没有这个目录，构建脚本直接跳过，不影响原来的 43 个启动模块。

## 二维全局系统调用表

内核在 `syscall_registry.cpp` 里维护 `g_eco_syscall_table[KMOD_ECO_MAX][KMOD_ECO_SYSCALL_MAX]`，16 行 eco、每行 512 个槽。进程描述符 `proc_t::eco` 是进程级行号；实际分派时由 `thread_effective_eco` 取值——线程级 `eco_override` 覆盖优先，否则用 `proc_t::eco`。`syscall_handler` 一律把完整的 `syscall_frame_t` 交给 `KmodEcoDispatch(eco, frame)`，按 `frame->rax` 查对应列，没有第二条分发路径。

`eco=0` 是 Skyline 原生行：固定契约槽 0 到 63 和动态命名空间槽 128 到 511 查表时落到治理哨兵，再进入 `KmodSyscallEntry(frame)` 查治理注册表，沿用模块 epoch 保护、能力校验和 `-ENOSYS`/`-EAGAIN` 语义。32 号是 `sched_ctl`，33 号是 `SYSCALL_ECO`，其余保留槽没有实现。

`eco=1` 是 Linux 兼容行。SSFL 模块 init 阶段调用 `KmodEcoRegisterTable(KMOD_ECO_EXTERNAL, "kernel.ssfl.linux", g_ssfl_eco_table, KMOD_ECO_SYSCALL_MAX)` 整行注册，内核会校验模块存在且具备 `KMOD_CAP_SYSCALL_IMPL`、条目数在 1 到 512 之间、至少有一个非空表项，并记录行所有者和非空项数。已被别的模块占用的行返回 `-EEXIST`，同一模块可以整行重注册覆盖旧内容。非 0 行调用前检查行所有者并进入模块 epoch，空槽或越界号返回 `-ENOSYS`；模块卸载、撤销导出或注册新行失败时，治理层把该模块名下的非原生行整行清空。

清单覆盖 Linux x86_64 调用号 374 项，编号从 0 到 334，再跳到 424 到 461。模块源码按职责拆开：`ssfl_entries.cpp` 为这 374 个调用号各生成一个 `ssfl_eco_entry_<号>` 入口，`ssfl_syscall_table.cpp` 把它们按 Linux 调用号填进 512 项的 `g_ssfl_eco_table`，其余列是 `nullptr`；`ssfl_core.cpp` 管模块初始化和原生入口，`ssfl_vfs.cpp`、`ssfl_fileops.cpp`、`ssfl_mem.cpp`、`ssfl_proc.cpp`、`ssfl_signal.cpp`、`ssfl_ipc.cpp`、`ssfl_socket.cpp`、`ssfl_fs_extra.cpp`、`ssfl_misc.cpp` 分别承担不同调用族。

SSFL 不再注册 239 个动态直连槽，也没有 511 网关和 `rbx` 转存调用号的约定。用户态 `ssfl_linux_call(nr, a0..a5)` 与 `ssfl_linux_direct(nr, a0..a5)` 都在 eco=1 下按 Linux 寄存器约定发 `syscall`，`rax` 就是调用号，内核直接从第 1 行取对应列。启动日志为：

```text
[kmod] eco[1] table <- kernel.ssfl.linux (374/512)
[ssfl] kernel.ssfl.linux ready: eco=1 table=512 entries=374 implemented=355
```

`entries=374` 是表行里的非空项数。`implemented=355` 是其中能进入实际处理逻辑的调用号数量，按清单分为完整 271 项、受限 44 项、简化 40 项；剩余 19 项是 Linux 本身已经废弃或在 x86_64 上不存在的调用，只返回 `-ENOSYS`：`uselib`、`sysfs`、`_sysctl`、`create_module`、`get_kernel_syms`、`query_module`、`nfsservctl`、`getpmsg`、`putpmsg`、`afs_syscall`、`tuxcall`、`security`、`set_thread_area`、`get_thread_area`、`lookup_dcookie`、`epoll_ctl_old`、`epoll_wait_old`、`remap_file_pages`、`vserver`。清单文件 `manifest/ssfl_syscalls.tsv` 逐行记录编号、名称、类别、状态和说明；`tools/ssfl_audit.c` 会把清单、公开头、入口文件和 eco 路由表四份内容按编号与名称对齐，并检查 `g_supported_count` 等于完整+受限+简化之和（当前基线 355）。

33 号 `SYSCALL_ECO` 控制进程描述符里的 `eco` 编号。`a0=0` 返回当前 eco，`a0=1, a1=eco` 请求切换行，`a0=2, a1=eco` 查询该行是否已注册并就绪；目标未注册返回 `-ENOSYS`，参数越界返回 `-EINVAL`。`fork` 与 `sys_load` 创建的新进程继承 `eco`，进程默认 `eco=0`。切到 `eco=1` 后 33 号按 Linux 的 `dup2` 解释，当前没有切回 0 的入口。

## 用到的内核接口

模块的清单名是 `kernel.ssfl.linux`，版本 `1.0.0`，启动时加载；实现分散在 `SSFL/module/` 下的多个源文件里，由 `ssfl_internal.h` 共享声明。它声明依赖 `kernel.fs.vfs`、`kernel.fs.ext4`、`kernel.fs.fatfs`、`kernel.time.pit`、`kernel.time.rtc`、`kernel.syscall.proc`，实际导入分为五类：

- 内核已有导出：`Schedule::this_proc`、`Schedule::this_thread`、`Schedule::Sleep`、`Schedule::Yield`、`Schedule::Exit`、`Schedule::ForkProcess`、`Schedule::ForkThread`、`Schedule::PAUSE`、`Schedule::Resume`、`Schedule::ConsumeChildExitEvent`、`VMM::Alloc`、`VMM::Free`、`VMM::UserAccess::CopyToUser`、`VMM::UserAccess::CopyFromUser`、`VMM::VMA` 的查找/添加/拆分/移除、`Serial::_Write`、`kmalloc`、`kfree`、`printf_`、`KmodSeatRandomFill`，以及内核导出表里的 `sys_load` 和 `sys_launch`。
- `kernel.eco.v1` 契约：`KmodEcoRegisterTable`，在模块 init 时把 512 项表行整行注册到 eco=1。
- `kernel.vfs.v1` 契约：打开、关闭、读、写、定位、文件大小、挂载解析和文件描述符管理器操作。
- `kernel.time.v1` 与 `kernel.rtc.v1` 契约：单调毫秒和实时时间转 Unix 秒。
- `kernel.fs.ext4` 的原始导出：目录建/开/枚举/关、`ext4_stat`、`ext4_truncate`、`ext4_unlink`、`ext4_rmdir`、`ext4_rename`、`ext4_link`、`ext4_symlink`、`ext4_readlink`、`ext4_chmod`、`ext4_chown`、`ext4_utimens`；`kernel.fs.fatfs` 的同组导出覆盖对应操作与 `fatfs_statfs`、`fatfs_set_attr`、`fatfs_utime`。

### eco 编号路由

每个进程描述符 `proc_t` 里有一个 `eco` 字段，默认 0，含义是二维全局系统调用表的行号：0 使用 Skyline 原生行，1 使用 SSFL 整行注册的 Linux 兼容行。内核 `syscall_handler` 在完成用户 RIP 合法性检查后，无论生效 eco 是 0 还是非 0 都调用 `KmodEcoDispatch(eco, frame)`（行号由 `thread_effective_eco` 取线程覆盖优先的值）；`eco=0` 行里的治理哨兵继续把调用送进 `KmodSyscallEntry(frame)`，`eco=1` 行直接调用 SSFL 表项。

`SYSCALL_ECO` 是固定槽 33（在 32..63 调试保留区，不占 0..31 固定契约表）。`ssfl_linux.h` 提供 `ssfl_eco_get()`、`ssfl_eco_set()` 以及 `SSFL_ECO_NATIVE`/`SSFL_ECO_LINUX` 常量，它们只能在进程还是 eco=0 时使用。`fork` 复制父进程 `eco`，`sys_load` 创建的新进程继承调用者的生效 eco（线程覆盖优先），Linux 兼容进程 fork 或 exec 出来的进程继续从标量为 1 的行取调用。

## 覆盖范围

清单里 355 个有处理逻辑的调用分成三档：完整 271 项实现常规语义，受限 44 项返回明确错误码或只支持部分输入，简化 40 项落地本地或 VFS 契约子集但仍缺内核后端。这个数字不代表 355 个调用都达到 Linux 原版语义，具体边界逐项见 manifest 说明列与下文。

### 文件和目录

`open`、`openat`、`openat2`、`creat`、`read`、`write`、`pread64`、`pwrite64`、`readv`、`writev`、`preadv`、`pwritev`、`preadv2`、`pwritev2`、`lseek`、`close`、`close_range`、`dup`、`dup2`、`dup3`、`fcntl`、`flock`、`stat`、`fstat`、`lstat`、`newfstatat`、`statx`、`access`、`faccessat`、`faccessat2`、`chdir`、`getcwd`、`fchdir`、`mkdir`、`mkdirat`、`getdents`、`getdents64`、`readlink`、`readlinkat`、`unlink`、`unlinkat`、`rmdir`、`rename`、`renameat`、`renameat2`、`link`、`linkat`、`symlink`、`symlinkat`、`truncate`、`ftruncate`、`chmod`、`fchmod`、`fchmodat`、`fchmodat2`、`chown`、`fchown`、`lchown`、`fchownat`、`utime`、`utimes`、`futimesat`、`utimensat`、`mknod`、`mknodat`、`fsync`、`fdatasync`、`sync`、`syncfs`、`fadvise64`、`readahead`、`sendfile`、`splice`、`tee`、`vmsplice`、`copy_file_range`、`fallocate`、扩展属性 12 项、`inotify_init`、`inotify_init1`、`inotify_add_watch`、`inotify_rm_watch`。

普通文件读写经 VFS 契约完成。目录枚举、新建、删除、重命名、链接和元数据操作先调用 `kernel.vfs.v1` 的 `resolve` 取挂载点 `fstype`：`KMOD_VFS_FST_FATFS` 走 `fatfs_*` 导出，其余挂载点走 `ext4_*` 导出，同一个系统调用在 `/mp` 和 FAT 卷上会自动切到各自后端。`stat`、`fstat`、`lstat`、`newfstatat`、`statx` 从文件系统返回的块内元数据构造结果，填充 inode、链接数、权限位、大小、块数、属主和访问/修改/状态变更时间；底层没有返回有效元数据时才退回合成值。`statx` 写满 256 字节结果，`openat2` 校验 `open_how` 的长度、不支持标志和尾部零字节。

`fallocate` 的模式支持 `KEEP_SIZE`、`ZERO_RANGE` 与 `UNSHARE`，写入真实文件时经已打开的 VFS 句柄把文件扩到目标长度并同步该句柄缓存的大小，零填充区间用 `write` 写入零字节，位置保持在调用前的位置。`copy_file_range`、`sendfile`、`splice`、`tee`、`vmsplice` 在 VFS 句柄与管道之间搬运数据。扩展属性存放在 SSFL 的每路径表里，`setxattr`/`getxattr`/`listxattr`/`removexattr` 和 `l*`/`f*` 变体按跟随链接与否分开查询。`inotify` 在 open、write、mkdir、unlink、rename 时发出事件，描述符由 `read` 读出事件结构。

标准流 0、1、2 不落到 VFS：`read(0)` 返回 0，写 1 或 2 走 `Serial::_Write`，关闭它们直接返回成功。目录描述符的枚举位置写在描述符状态里，小缓冲多次 `getdents64` 会从上次位置继续；目录项类型从文件系统目录项字段翻译成 Linux 的 4、8、10。

### 虚拟文件地址层

文件操作不把用户路径直接交给 VFS。模块先把相对路径按 `AT_FDCWD` 或目录描述符保存的虚拟路径拼成绝对路径，折叠 `//`、`.`、`..`，再按虚拟命名空间分类。每个进程的文件描述符和当前目录都保存规范化后的虚拟路径，路径上限仍是 256 字节。

| 虚拟路径 | 行为 |
|---|---|
| `/` | 虚拟根目录，列出 `mp`、`dev`、`proc`、`tmp` |
| `/mp/...` | 映射真实 VFS 挂载点 |
| `/tmp/...` | 映射真实目录 `/mp/.ssfl_tmp/...`，第一次访问 `/tmp` 时自动创建 |
| `/dev/null` | 读返回 0，写丢弃，字符设备主设备号 1、次设备号 3 |
| `/dev/zero` | 读返回全零，写丢弃，字符设备主设备号 1、次设备号 5 |
| `/dev/urandom`、`/dev/random` | 读用 `KmodSeatRandomFill` 填随机字节，写丢弃，字符设备主设备号 1、次设备号 9 |
| `/proc`、`/proc/self` | 虚拟目录，只包含 `self` 以及 `fd`、`cwd` |
| `/proc/self/fd`、`/proc/self/fd/N` | 动态目录和符号链接，只枚举和映射当前进程 3 号及以上的已打开描述符 |
| `/proc/self/cwd` | 指向当前工作目录的符号链接 |

`/proc/self/fd/N` 的 `readlink` 返回目标虚拟路径；`open` 复制目标描述符的状态，普通文件共享同一个 VFS 句柄，目录和虚拟目录重新分配独立枚举位置。`/proc/self/cwd` 的 `open`、`stat`、`chdir` 都跟随当前目录。虚拟目录的 `getdents64` 条目按索引生成，每个目录的当前位置记在描述符里，64 字节小缓冲连续读取不会重头开始。`/tmp` 的真实目录 `/mp/.ssfl_tmp` 会出现在 `/mp` 的目录列表里；命名空间之外的路径一律返回 `-ENOENT`。

### 管道、进程与执行

`pipe` 和 `pipe2` 维护全局 8 条管道，每条 4 KiB 环形缓冲，两个端口各有引用计数。`O_NONBLOCK` 和 `O_CLOEXEC` 生效：非阻塞读空返回 `-EAGAIN`，写端全部关闭且缓冲排空后读到 0，无读端写入返回 `-EPIPE`。`close` 减引用，`dup` 和 `fork` 增引用。

`fork` 和 `vfork` 走内核已有的暂停、`Schedule::ForkProcess`、`Schedule::ForkThread`、恢复流程，同时复制父进程在 SSFL 里的逻辑描述符表、当前目录、umask、管道端口引用和进程状态；`clone` 在不带 `CLONE_VM` 时退回这条路径，`clone3` 读取 64 字节参数结构后同样处理。`exit` 和 `exit_group` 调用 `Schedule::Exit`；`wait4` 和 `waitid` 消费内核的子进程退出事件，阻塞模式一直让出到事件到达，`WNOHANG` 没有事件时返回 0。内核 `sys_load` 只创建通用的初始用户栈、把线程挂进 `proc->threads` 并暂放 `NOT_RUNQ_P`，不解析 ELF 解释器，不构造辅助向量，也没有 eco 特判；原生行仍保留 `caller->IsTrusted` 检查。SSFL 在 `sys_load` 返回、`sys_launch` 之前接手：`ssfl_elf_probe` 读 ELF 头和程序头，取 `PT_INTERP`、`PT_PHDR` 以及 `p_offset == 0` 的 `PT_LOAD` 计算程序头虚拟地址；`ssfl_auxv_finalize_child` 按 pid 在 `pid2proc_tree` 里查子进程，通过 `VMM::UserAccess::CopyFromUser/ToUser` 读旧栈上的 argc/argv/envp，再按内核相同的栈布局重写为带辅助向量的栈。`AT_PHDR`、`AT_PHENT`、`AT_PHNUM` 只在有程序头时写入，另外写 `AT_PAGESZ=4096`、`AT_ENTRY`、`AT_UID/EUID/GID/EGID/SECURE=0`、16 字节 `AT_RANDOM`、`AT_EXECFN=argv[0]` 与 `AT_NULL`，最后更新 `ctx.rsp` 与 `thread_stack` 并校验 16 字节对齐。`execve` 对带 `PT_INTERP` 的动态 ELF 会改走 `/mp/linux_ld.so`，把新 argv/envp 放进由 `VMM::Alloc` 分配的两页临时用户区，`sys_load` 返回后立即 `VMM::Free`；随后等待子进程退出并传递退出码。`clone3`、`pidfd_open`、`pidfd_getfd`、`pidfd_send_signal` 提供进程描述符相关操作；`kill`、`tgkill`、`tkill` 处理发给自己的信号。

进程身份类调用（`getpid`、`gettid`、`getppid`、`getuid`、`geteuid`、`getgid`、`getegid`、`getpgrp`、`getpgid`、`getsid`、`setpgid`、`setsid`、`setuid`、`setgid`、`setreuid`、`setregid`、`setresuid`、`setresgid`、`getresuid`、`getresgid`、`getgroups`、`setgroups`、`setfsuid`、`setfsgid`、`capget`、`capset`）在 Skyline 上没有多用户模型，统一返回 0、空组或全零能力位。

信号相关调用由 `ssfl_signal.cpp` 处理：`rt_sigaction` 保存和替换处理动作，`rt_sigprocmask` 更新屏蔽字，`rt_sigpending` 返回被屏蔽而挂起的信号，`rt_sigreturn` 从信号帧恢复寄存器与屏蔽字，`rt_sigtimedwait`、`rt_sigqueueinfo`、`rt_tgsigqueueinfo`、`rt_sigsuspend`、`sigaltstack` 均已接入；`signalfd` 与 `signalfd4` 把挂起信号包装成可读描述符。

### 内存、事件与系统调用族

`mmap`、`munmap`、`mremap`、`mprotect`、`brk`、`msync`、`mincore`、`madvise`、`mlock`、`munlock`、`mlockall`、`munlockall`、`mlock2`、`process_vm_readv`、`process_vm_writev`、`process_madvise`、`process_mrelease`、`pkey_mprotect`、`pkey_alloc`、`pkey_free`、`membarrier`、`rseq`、`map_shadow_stack`、`cachestat`。匿名映射用 `VMM::Alloc` 分配物理页并登记 VMA；文件映射把文件内容按页预读进匿名页，之后按普通匿名页读写，写入暂不写回磁盘；`mremap` 支持在同一虚拟区间上扩大和缩小；`brk` 第一次调用分配 2048 页也就是 8 MiB 的堆场，之后在区间内调整。

`epoll_create`、`epoll_create1`、`epoll_ctl`、`epoll_wait`、`epoll_pwait`、`epoll_pwait2`、`poll`、`ppoll`、`select`、`pselect6` 轮询描述符就绪状态，`eventfd`、`eventfd2`、`timerfd_create`、`timerfd_settime`、`timerfd_gettime` 和 `signalfd` 作为可轮询描述符工作；`timer_create`、`timer_settime`、`timer_gettime`、`timer_getoverrun`、`timer_delete` 提供 POSIX 定时器。`clock_gettime`、`clock_getres`、`clock_settime`、`clock_nanosleep`、`clock_adjtime`、`adjtimex`、`gettimeofday`、`settimeofday`、`time`、`nanosleep`、`alarm`、`setitimer`、`getitimer` 使用 `kernel.time.v1` 和 `kernel.rtc.v1`；`uname` 返回的系统名是 `Skyline`，机器名是 `x86_64`；`getrandom` 调用 `KmodSeatRandomFill` 再复制到用户态。

SysV 共享内存、信号量和消息队列由 `shmget`、`shmat`、`shmdt`、`shmctl`、`semget`、`semop`、`semtimedop`、`semctl`、`msgget`、`msgsnd`、`msgrcv`、`msgctl` 提供，POSIX 消息队列由 `mq_open`、`mq_unlink`、`mq_timedsend`、`mq_timedreceive`、`mq_notify`、`mq_getsetattr` 提供；`memfd_create` 创建内存文件，`memfd_secret` 占位恒返 `-EOPNOTSUPP`。`socket`、`socketpair`、`bind`、`connect`、`listen`、`accept`、`accept4`、`sendto`、`recvfrom`、`sendmsg`、`recvmsg`、`sendmmsg`、`recvmmsg`、`shutdown`、`getsockname`、`getpeername`、`setsockopt`、`getsockopt` 已接入：AF_UNIX 流式与数据报、socketpair 完整可用，AF_INET/AF_INET6 支持环回地址的绑定、连接、监听、接受与收发，非环回地址返回 `-ENETUNREACH`。

调度相关调用（`sched_yield`、`sched_getaffinity`、`sched_setaffinity`、`sched_getparam`、`sched_setparam`、`sched_getscheduler`、`sched_setscheduler`、`sched_get_priority_max`、`sched_get_priority_min`、`sched_rr_get_interval`、`sched_setattr`、`sched_getattr`）以及 `getrlimit`、`setrlimit`、`prlimit64`、`prctl`、`set_tid_address`、`set_robust_list`、`get_robust_list`、`personality`、`setpriority`、`getpriority`、`umask`、`futex`、`futex_waitv`、`futex_wake`、`futex_wait`、`futex_requeue`、`ioprio_set`、`ioprio_get`、`getcpu` 均有分支。其中大部分是简化语义：`futex` 用用户内存轮询和超时，不建立内核等待队列；`sched_setaffinity` 和一系列 `set*` 调用只做参数校验或返回成功。`arch_prctl` 支持 `ARCH_SET_FS` 和 `ARCH_GET_FS`，写 MSR 的同时更新线程的 `fs` 字段。

## 做不到的部分

19 个 Linux 废弃或 x86_64 不存在的调用只返回 `-ENOSYS`，清单见上文。其余 355 项按实现程度分两档：

- **受限（固定返回 `-EPERM` 或 `-EOPNOTSUPP`，部分带本地对象子集）**：`swapon`/`swapoff`、`reboot`、`init_module`/`finit_module`/`delete_module`、`kexec_load`/`kexec_file_load`、`fanotify_init`/`fanotify_mark`、NUMA 族（`mbind`、`set_mempolicy`、`get_mempolicy`、`migrate_pages`、`move_pages`、`set_mempolicy_home_node`）、`quotactl`/`quotactl_fd`、`setns`、`open_tree`/`move_mount`/`mount_setattr`、`statmount`/`listmount`、`userfaultfd`、`process_mrelease`、`io_uring_register`、LSM 设置/列举调用、`iopl`/`ioperm`、`modify_ldt`、`syslog`、`restart_syscall`、`vhangup`、`memfd_secret`、`fsopen`/`fsconfig`/`fsmount`/`fspick`、`perf_event_open`（软件事件建本地对象但无 PMU）、`name_to_handle_at`/`open_by_handle_at`（仅本进程缓存句柄，无反向 inode 查表）。
- **简化（本地或 VFS 契约子集已落地，仍缺内核后端）**：`ptrace` 模块级跟踪子集、`chroot`/`pivot_root` 根视图、`mount`/`umount2` 挂载表切换、`acct` 记账记录、`unshare` 本地标志、原生 AIO 上下文与事件队列、`io_uring_setup`/`enter` 队列环、`bpf` HASH/ARRAY map、`landlock` 规则集与快照、`seccomp` 经典 BPF 链、`futex_waitv` 轮询、`pkey` 槽位、`rseq` 登记、`mlock` 族本地记账、`ioprio` 本地保存、冲刷族经 v2 契约回写。逐项边界写在 manifest 说明列。

`ioctl` 对标准流实现 `TCGETS`/`TIOCGWINSZ` 等终端查询，其余请求返回 `-ENOTTY`。

这套兼容层能驱动宿主发行版的真实 GCC 动态驱动、`cc1`、`as`、`collect2` 和 `ld` 完成一次无 libc 静态程序编译；它不是完整的 Linux 用户态，带系统头文件和 crt 对象的常规 `gcc hello.c` 还没有验证。虚拟命名空间只有 `/mp`、`/tmp`、`/dev` 和 `/proc/self` 这几块，没有 `/etc`、`/home`、`/bin`；`/dev` 只有三个设备文件和 `random` 别名，没有终端设备；`/proc` 只有 `self`、`self/fd`、`self/cwd`，`/proc/self/fd` 只列出 3 号及以上的描述符，标准流 0、1、2 不在里面。

其他实现边界：

- `dup` 复制目录描述符时复制当前位置，不共享游标；普通文件描述符共享同一个 VFS 句柄，最后一个引用关闭时才真正关闭 VFS 文件。
- `/tmp` 的内容实际放在 `/mp/.ssfl_tmp`，第一次访问 `/tmp` 时创建，会出现在 `/mp` 的目录枚举里。QEMU 测试用 `-snapshot` 时这些写入不会回到磁盘镜像。
- 文件映射不写回，`mprotect` 不改页表权限；`clone` 只覆盖不带 `CLONE_VM` 的进程复制，线程克隆尚未实现；`execve` 在原生行仍受内核 `sys_load` 的可信检查约束，Linux 行（eco=1）允许递归加载，动态 ELF 需要测试盘上的 `/mp/linux_ld.so`。
- 冲刷族 `fsync`/`fdatasync`/`sync`/`syncfs`/`sync_file_range`/`readahead` 经可选导入的 `kernel.fs.vfs` v2 契约尝试回写或预读；内核写路径为 write-through、脏条目稀少，无独立页缓存与 journal 冲刷后端，不承诺数据已落盘，非文件描述符按类别返回 `-EINVAL`/`-ESPIPE`/`-EBADF`。受限条目里，`setsockopt`/`getsockopt` 仅对 `SO_REUSEADDR`/`SO_REUSEPORT`/`SO_RCVTIMEO`/`SO_SNDTIMEO` 校验生效，未知 opt 返回 `-ENOPROTOOPT`；epoll 为水平触发，`EPOLLET` 边沿去重未实现；`ppoll`/`pselect6` 信号掩码被忽略；`memfd` seals 与 `memfd_secret` 未实现（后者固定 `-EOPNOTSUPP`）。
- FAT 后端的自动分派已经写进代码并通过编译，但当前 QEMU 探针盘挂载的是 ext4，实机只实测了 ext4 挂载点的自动识别；FAT12/16/32 的下层接口由主仓库宿主测试覆盖，还没有在 QEMU 里挂一个 FAT 卷跑同一份探针。
- 每个进程最多 16 个状态槽，每个进程最多 32 个文件描述符，路径上限 256 字节；状态按需创建，进程退出后没有额外回收回调。全局最多 8 条管道，每条 4 KiB。
- `arch_prctl` 只接受 `ARCH_SET_FS` 和 `ARCH_GET_FS`，复制到用户态的地址不能落在内核半区。
- eco=1 是单向切换：进程在 eco=1 下 `rax` 按 Linux 调用号解释，33 号会落到 Linux 的 `dup2`，没有从 eco=1 切回 0 的 Skyline 调用；父进程和 fork 前的 eco=0 进程不受影响。

## 构建与验证

SSFL 自己的 `Makefile` 用主仓库的 `gdef.mk` 和内核头文件，编译选项与内核模块一致：`-fno-pic -fno-pie -mcmodel=large -mno-red-zone -mno-sse -mno-sse2 -fno-stack-protector -fno-exceptions -fno-rtti -ffreestanding -nostdinc`。在 WSL 里执行：

```sh
cd SSFL
make
make check
```

产出 `../kernel/bin-x86_64/modules/ssfl_linux.ko`。重定位白名单只放行 `R_X86_64_64`、`R_X86_64_PC32`、`R_X86_64_PLT32`、`R_X86_64_32`、`R_X86_64_32S`。`make check` 随后编译并运行 `tools/ssfl_audit.c`，把公开头、入口文件、eco 路由表和 `manifest/ssfl_syscalls.tsv` 逐项对齐，并断言 19 个废弃入口只返回 `-ENOSYS`、完整/简化项不是只返回一条负 errno 的裸错误占位、受限项返回明确错误码，且 `g_supported_count` 等于完整+受限+简化之和（当前基线 355；除废弃 19 外其余三档数量由清单动态统计）。

用户态探针在 `SSFL/tests/ssfl_probe.c`、`SSFL/tests/ssfl_probe_ext.h` 和 `SSFL/tests/ssfl_probe_round2.h`，不依赖 libc。入口先在 eco=0 下用固定槽 24 输出预检查结果，再切到 eco=1；之后日志改走 Linux `write(1, ...)`，退出走 Linux `exit`。编译使用普通 Linux GCC 静态选项即可；探针入口带 `__attribute__((force_align_arg_pointer))`，避免 GCC 生成的 16 字节对齐 SSE 存储在入口栈上触发通用保护异常。

源码级 `check()` 调用点共 **140 处**：`ssfl_probe.c` 89 处、`ssfl_probe_ext.h` 29 处、`ssfl_probe_round2.h` 22 处；其中 16 处是同一断言名的成功/回退条件分支（运行时只走一支），因此访客实跑执行 **123 条断言**。ext 头含 27 个唯一名分组。扩展部分含 7 个唯一名用例：`scm_rights_multi_fd`、`scm_rights_msg_ctrunc`、`memfd_mmap_lifecycle`、`tcp_multi_client_poll_timeout`、`eventfd_semaphore_drain`、`timerfd_periodic_two_reads`、`epoll_multi_fd_exist_mod`；第二轮覆盖落盘冲刷、mlock/pkey/ioprio、ptrace/unshare/setns/chroot/mount 视图、EPOLLET/ppoll 掩码/futex_waitv、seccomp、landlock、原生 AIO 与 io_uring、memfd_secret。宿主侧可用 `SSFL/tests/run_probe_checks.sh` 复现静态编译与 ELF 检查（`Type: EXEC`、无 `PT_INTERP`、无 `NEEDED`）。一键静态构建、可选注入与无头 QEMU 回归由 SSFL `tests/run_probe_qemu.sh` 和主仓 `res/scripts/test/ssfl_probe_qemu.ps1` 封装，缺测试盘时以退出码 3 跳过。

**访客内核内探针已通过 CI 的 QEMU 实机回归**（主仓 run `52523962575` / job `162500180141`）：模块加载、探针执行与退出码均通过，无 `STALL WATCHDOG`/`Yield under spinlock`/`PANIC`/`General protection`。串口实测摘要：

```text
[kmod] eco[1] table <- kernel.ssfl.linux (374/512)
[ssfl] kernel.ssfl.linux ready: eco=1 table=512 entries=374 implemented=355
[kmod] boot load: 44 requested, 44 ready, 0 failed
[ssfl] PROBE_SUMMARY passed=123
[ssfl] PROBE_FAILED=0
[ssfl] PROBE_PASS
```

探针覆盖范围：

- 基础部分：eco=1 表行的低号 `getpid`、`uname`、`gettimeofday`、`mmap` 等与高号 `gettid`、`openat`、`getdents64`、`arch_prctl`、`getrandom` 等；`arch_prctl` 读写 FS 基址并恢复；匿名映射、`mprotect`、`munmap`、`mremap` 扩缩、`brk` 扩堆、文件 `mmap` 读入内容；打开 `/mp/README.md` 读、`lseek`、`fstat`、关闭，新建 `/mp/ssfl_probe.txt` 写入、回读、真实 `stat` 元数据核对；`statx`、`openat2`、`truncate`/`ftruncate`、`chmod`、`chown`、`utimensat`，以及越过 EOF 的 `lseek` 返回值和 `pread64` 位置校验；硬链接共享 inode、符号链接创建和 `readlink`、`rename`、`unlink`、`rmdir`；`pipe2` 非阻塞读写、排空后 EOF、`fork` 继承管道并回收子进程退出事件；打开 `/mp` 枚举目录并用 64 字节小缓冲连续读取直到返回 0；`chdir("/mp")`、`getcwd`、`mkdir` 后 `stat` 目录类型；`set_tid_address`、`prctl`、`set_robust_list`、`nanosleep`、`getrlimit`、`futex` 值不匹配返回 `-EAGAIN` 与唤醒返回 0、`getcpu`、`umask`、`dup`/`dup2`/`fcntl`、`writev` 写标准输出；虚拟根 `/`、`/dev` 三个设备文件的读写和 `stat` 设备号、`/tmp` 建文件读写和 `chdir`、`/proc/self/cwd` 和 `/proc/self/fd/N` 的 `readlink`、通过 `/proc/self/fd/N` 复制描述符再读回、`lstat` 看链接类型、`stat` 跟随到目标、`/proc` 与 `/proc/self` 目录项枚举、命名空间外 `/etc/passwd` 打开返回 `-ENOENT`；eco 路由：未注册 eco 目标被拒绝并切到 eco=1，`fork`/`wait4`/`exit` 在 eco=1 下运行，孙进程继承 eco=1。
- 扩展部分：`rt_sigaction` 处理函数与 `rt_sigreturn`、`sigprocmask`/`rt_sigpending`、`signalfd4`、`eventfd2`、`timerfd` 单次与周期定时、`epoll` 配合 `eventfd`、`poll`/`ppoll`/`select`、`inotify` 创建/修改/删除事件、Unix `socketpair` 的 `sendmsg`/`recvmsg`/`shutdown` 与 SCM_RIGHTS 多 fd/截断、IPv4 环回 TCP 多客户端、SysV 共享内存/信号量/消息队列、POSIX 消息队列、`memfd` 读写截断与 mmap 生命周期、扩展属性读写列举删除、`statfs`、`fallocate`/`copy_file_range`、`close_range`/`pidfd_open`/`get_robust_list`、`itimer`/`alarm`/`adjtimex`/`sysinfo`。

不带探针的桌面启动模块数显示为 44；主仓库的 `qemu_smoke.sh` 把模块数断言改成同时接受 43 和 44，CI 没有 SSFL 目录时仍检查 43。

## 原生启动槽

模块导出三个原生行入口：槽 400 `ssfl_spawn_linux_entry`（`ssfl_core.cpp`）接受宿主传入的 ELF 路径和参数，完成动态 ELF 重定向、辅助向量重写和 eco 切换；槽 401 `ssfl_wait_child_entry` 供原生宿主等待 Linux 子进程退出；槽 402 `ssfl_launch_tool_entry`（`ssfl_proc.cpp`）是通用外部工具入口，`tool_id=0` 表示 GCC 工具链。槽 402 在 SSFL 内部构造 `/mp/linux_ld.so`、`/mp/gcc`、编译参数和环境变量，写完辅助向量和 exe 路径后 `sys_launch` 并返回子进程 pid。参数数组和字符串放在 `VMM::Alloc` 的临时用户页里，加载完成立即释放。

### 400/402 借用外部行的线程级覆盖（402 异步 spawn 竞态修复）

这两个原生端口本身跑在原生行（eco=0）的调用线程上，但需要借用外部行（eco=1）执行 `sys_load`，让新子进程继承 eco=1。早先直接改写 `proc->eco`：在加载窗口内，同进程其它线程发出的原生系统调用（如 `mmap=14`）会被按进程级 eco 路由到 Linux 行（14 在 Linux 行是 `rt_sigprocmask`），表项不匹配，返回 `-EINVAL(-22)` 并打崩调用方；并发异步 spawn 时这个窗口被并行命中，竞态才暴露出来。

修法是把进程级改写换成线程级覆盖：入口在调用线程上先保存 `saved_ov = self->eco_override`，再置 `self->eco_override = KMOD_ECO_EXTERNAL + 1u`（非 0 值编码为 eco+1，字段语义见 [scheduler.md](scheduler.md) 线程级覆盖一节）；`sys_load` 返回后立刻把 `eco_override` 恢复为 `saved_ov`。覆盖只对本线程可见，同进程其它线程仍按 `proc->eco` 路由，进程级 eco 语义不被破坏。`sys_load`（`kernel/modules/x86_64/syscall/exec.cpp`）内部用 `thread_effective_eco(caller, my_thread)` 取生效 eco：原生行（eco=0）仍只信任受信进程，非原生行允许递归加载；子进程 `parent->eco = eff_eco`，vperm 子掩码按生效 eco 与调用者现有 vperm 取交集，任何路径不提权。

## 真实 Linux GCC 实测

`SSFL/tests/gcc_compile_launcher.c` 和 `SSFL/tests/tool402_launcher.c` 是两个原生宿主，用 `x86_64-linux-gnu-gcc -O2 -nostdlib -static -no-pie -fno-pie -fno-stack-protector -ffreestanding -Wl,--build-id=none` 编译后放进测试盘 `/hw.elf`。桌面启动会把它当作窗口程序拉起：前者通过槽 400 启动 `/mp/linux_ld.so`，后者只调槽 402 并要求 `tool_id=0`，由 SSFL 自己构造解释器、GCC 路径、编译参数和 `LD_LIBRARY_PATH/HOME/PATH/TMPDIR=/mp`。两种方式都会让真实 GCC 编译 `/mp/gcc_hello.c`，等待编译进程结束，再运行生成的 `/mp/hello_linux` 并检查退出状态。QEMU 以 `-m 512` 启动时的串口结果：

```text
[gcccompile] spawn real gcc gcc_hello.c -> hello_linux
[gcccompile] gcc_pid=6
[gcccompile] gcc_status=0
[gcccompile] gcc_wait=6
[gcccompile] run compiled linux binary
[gcccompile] hello_pid=19
hello from linux gcc on skyline
[gcccompile] hello_wait=19
[gcccompile] hello_status=10752
[gcccompile] PASS
```

中途卡住的直接原因在内核 `kernel/modules/x86_64/components/fs/fs_vfs.cpp` 的 `vfs_seek`：它算完偏移后把结果夹回当前 `file_size`。BFD 写对象文件时会先 seek 到 624、64、848 这些尚未写到的位置，旧实现分别返回 0、31、740，后续写入全部错位，对象文件只剩 1636 字节，缺掉最后 108 字节的节头表，`ld` 报 `file too short`。改成有符号计算目标偏移、直接以 `SEEK_SET` 交给文件系统并允许越过 EOF 后，对象恢复为 1744 字节，整个链接阶段通过。桌面开始菜单项改名为 `GCC Toolchain`，`programs/desktop/loader.cpp` 的 `SpawnExternalTool` 只调用原生槽 402，`wm_client_spawn_external` 只负责通用外部工具窗口；解释器路径、GCC 路径、编译参数和 Linux 环境变量全部留在 SSFL，主项目源码和注释里不再出现 Linux/SysV ABI 细节。此前槽 400 偶发 `cc1` 在 `/mp/linux_ld.so` 里段错误，查到的原因是临时 argv/envp 写进了仍存活的用户栈；改成独立的两页临时用户区后连续多次 QEMU 运行都得到 `[gcccompile] gcc_status=0`、`[gcccompile] hello_status=10752` 和 `[tool402] PASS`。工具链二进制由测试盘提供，不进入仓库。

## 许可

SSFL 使用 MIT 许可，源码文件头带 `SPDX-License-Identifier: MIT`。它和主仓库内核代码的 GPL 加链接例外是两套授权，模块加载依赖的是主仓库为内核模块准备的导出与链接例外。