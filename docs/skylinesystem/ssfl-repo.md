<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# SSFL

SSFL 是 SkylineSystem 外挂的 Linux 系统调用兼容层，独立放在这个仓库里，许可为 MIT。它只以 `kernel.ssfl.linux` 模块的形式加载，不改内核镜像，所有调用都走内核的二维全局系统调用表，从 eco=1 行进入。

## 目录

```text
SSFL/
├── include/ssfl_linux.h               374 个 Linux 系统调用号常量和调用封装
├── module/ssfl_internal.h             模块内部共享声明、进程/描述符状态与各子模块原型
├── module/ssfl_core.cpp               模块初始化、eco=1 表注册、原生槽 400/401/402
├── module/ssfl_vfs.cpp                虚拟文件地址层、路径解析、基础读写、目录枚举
├── module/ssfl_fileops.cpp            描述符复制、statx/openat2、删除/重命名/链接/时间修改
├── module/ssfl_mem.cpp                mmap/munmap/mremap/mprotect/brk
├── module/ssfl_proc.cpp               进程、管道、执行、等待、时间与调度杂项
├── module/ssfl_signal.cpp             信号处理、屏蔽字、信号栈与信号投递
├── module/ssfl_ipc.cpp                SysV IPC、POSIX 消息队列、epoll、timerfd、eventfd、signalfd
├── module/ssfl_socket.cpp             AF_UNIX、AF_INET/AF_INET6 环回套接字与 socketpair
├── module/ssfl_fs_extra.cpp           xattr、statfs、fallocate、copy_file_range、splice、sendfile
├── module/ssfl_misc.cpp               itimer、alarm、adjtimex、sysinfo、rlimit、seccomp、NUMA 占位
├── module/ssfl_entries.cpp            374 个 Linux 调用号处理入口与路由计数
├── module/ssfl_syscall_table.cpp      512 项 eco=1 系统调用表
├── manifest/ssfl_syscalls.tsv         374 行系统调用清单（编号、名称、类别、状态、说明）
├── tools/ssfl_audit.c                 纯 C11 审计工具，交叉核对清单、头文件、入口与路由表
├── tests/ssfl_probe.c                 不依赖 libc 的 eco=1 用户态自检探针（89 处 check 断言）
├── tests/ssfl_probe_ext.h             扩展探针：信号、定时器、IPC、套接字、inotify 等（29 处 check，27 个唯一名分组）
├── tests/run_probe_checks.sh          宿主侧探针静态构建 + ELF 检查脚本（镜像 CI probe job）
├── tests/run_probe_qemu.sh            探针静态构建 + 可选注入 + 无头 QEMU 回归（WSL/Linux）
├── tests/ssfl_probe_round2.h          第二轮语义探针（22 条 check，已并入主探针）
├── tests/gcc_compile_launcher.c       原生宿主：驱动真实 GCC 编译并验收产物
├── tests/tool402_launcher.c           原生宿主：经槽 402 启动 GCC 工具链并验收产物
├── tests/gcc_hello.c                  真实 GCC 编译用的无 libc 测试源码
├── gui/skygui_client.c/.h              纯 C 无 libc 图形 SDK（调用号 335 窗口/提交/轮询/销毁）
├── gui/linux_gui_demo.c                既有 skygui 演示程序（静态 ET_EXEC）
├── gui/x11/                            X11 Core 协议子集：x11_server / x11_demo
├── gui/wayland/                        Wayland wire 子集：wayland_server / wayland_demo
├── gui/Makefile                        四个协议 ELF + 演示程序的无 libc 静态构建
├── Makefile
└── LICENSE
```

## 构建与审计

在 `SSFL/` 目录执行：

```sh
make
make check
```

产物是 `../kernel/bin-x86_64/modules/ssfl_linux.ko`。`make check` 做两件事：检查 `.ko` 的分配段重定位，只允许 `R_X86_64_64`、`R_X86_64_PC32`、`R_X86_64_PLT32`、`R_X86_64_32`、`R_X86_64_32S`；编译并运行 `tools/ssfl_audit.c`，核对公开头的 374 个 `SSFL_NR_*`、入口文件的 374 个 `SSFL_ENTRY`、eco 路由表的 374 个非空项和 `manifest/ssfl_syscalls.tsv` 中的 374 行是否逐项一致。审计还检查：非废弃入口不返回 `-ENOSYS`；19 个废弃入口只返回 `-ENOSYS`；完整/简化项不得是只返回一条负 errno 的裸错误占位；受限项必须返回明确错误码；`g_supported_count` 必须等于完整+受限+简化之和，有效入口数与清单总数一致。除废弃 19 个外，完整/受限/简化数量全部由 manifest 动态统计，不在工具内硬编码预期值。成功输出：

```text
[OK] SSFL 系统调用审计通过：374 个入口（完整 271，受限 44，简化 40，废弃 19）
```

主仓库的 `make kernel` 会在 `SSFL/Makefile` 存在时顺带执行这里的构建；干净检出没有 `SSFL/` 目录时自动跳过。`modules-saf` 打包时会把 `kernel/bin-x86_64/modules/*.ko` 全部收进 `modules.saf`。

### CI

`.github/workflows/ci.yml` 是 SSFL 作为独立项目的门禁：不 clone、不拉取 SkylineSystem，只依赖本仓库和 runner 自带的 gcc/binutils。`push` 和 `pull_request` 时跑三个 job：

- `audit`：用 `gcc -std=c11 -O2 -Wall -Wextra -Werror` 编译 `tools/ssfl_audit.c` 并运行清单审计；
- `probe`：用 `gcc -nostdlib -static -no-pie -fno-stack-protector -fno-builtin -O2 -I include` 编译 `tests/ssfl_probe.c`，再用 `readelf` 校验产物是 `ET_EXEC`、无 `PT_INTERP`、无 `NEEDED`；
- `spdx`：检查受控源文件（`.c/.cpp/.h/.sh/.md/Makefile/*.yml`）的 SPDX 头覆盖。

模块 `ssfl_linux.ko` 的构建与重定位检查、`gui/` 静态 ELF（依赖 `graphic/skygui_abi.h`）和 QEMU 实机探针需要 SkylineSystem 的内核头文件、lib 头与完整镜像，属于主仓库构建/验证环节（主仓库 `make kernel` 会顺带构建 SSFL 模块），不在本仓库独立 CI 内执行；QEMU 探针按「验证」一节手动执行。

### 图形协议栈（X11 / Wayland）

`gui/` 下除既有 skygui 演示程序外，另有四个无 libc 静态 ELF，均由槽 402 `tool_id=2..5` 直接 `sys_load` 拉起（不套 `linux_ld.so`）：`x11_server`、`x11_demo`、`wayland_server`、`wayland_demo`。服务端监听标准 `AF_UNIX` 套接字（`/tmp/.X11-unix/X0`、`/tmp/wayland-0`），完成标准线协议握手后经调用号 335 建窗合成；客户端握手、建窗、绘制并响应输入，连接失败自行重试。构建口径与探针一致（`-nostdlib -static -no-pie -ffreestanding`，入口 `_start`，无动态依赖），源文件缺失时对应目标跳过不打断构建。主仓库 `res/scripts/pack_linux_protocols.sh` 用 e2tools 增量把四个 ELF 写入 `disk.img` 根目录（`/mp/<name>`）；无头冒烟门禁为 `res/scripts/test/linux_gui_protocol_smoke.ps1`（`-HostOnly` 只跑宿主侧镜像条目、ABI 布局与打包 dry-run 检查）。

## 二维全局系统调用表

内核在 `syscall_registry.cpp` 里维护 `g_eco_syscall_table[KMOD_ECO_MAX][KMOD_ECO_SYSCALL_MAX]`，16 行 eco、每行 512 个槽，行号就是进程描述符里的 `eco`。所有系统调用从 `syscall_handler` 进入 `KmodEcoDispatch(eco, frame)` 后按 `frame->rax` 查表，没有第二条分发路径。

- `eco=0` 是 Skyline 原生行。固定契约槽 0 到 63 和动态命名空间槽 128 到 511 初始化时装入治理哨兵，查表遇到哨兵后进入 `KmodSyscallEntry(frame)`，沿用原有治理注册表和模块 epoch 保护；32 号是 `sched_ctl`，33 号是 `SYSCALL_ECO`。
- `eco=1` 是 Linux 兼容行，SSFL 在模块 init 阶段通过 `KmodEcoRegisterTable(1, "kernel.ssfl.linux", g_ssfl_eco_table, 512)` 整行注册。注册时校验模块具备 `KMOD_CAP_SYSCALL_IMPL`、条目数在 1 到 512 之间且至少有一个非空表项，并记录整行所有者。其他模块已经占用的行不能重复注册，同一模块可以整行重注册覆盖旧内容。
- 非 0 行的表项调用前检查行所有者和模块状态，并在模块 epoch 内执行；空槽或越界号返回 `-ENOSYS`。模块卸载或撤销导出时，治理层清空它名下的整行。

SSFL 不占动态直连槽，也没有 511 网关或 `rbx` 转存调用号的约定。`ssfl_entries.cpp` 按 Linux x86_64 调用号生成 374 个 `ssfl_eco_entry_<号>` 入口，`ssfl_syscall_table.cpp` 把它们填进 512 项的 `g_ssfl_eco_table`，0 到 334 的有效号与 424 到 461 的有效号都在同一行里按列直查。模块启动日志为：

```text
[kmod] eco[1] table <- kernel.ssfl.linux (374/512)
[ssfl] kernel.ssfl.linux ready: eco=1 table=512 entries=374 implemented=355
```

`entries=374` 是表行里的非空项数。`implemented=355` 是其中能进入实际处理逻辑的调用号数量，按清单分为完整 271 项、受限 44 项、简化 40 项；剩余 19 项是 Linux 本身已经废弃或在 x86_64 上不存在的调用，只返回 `-ENOSYS`：`uselib`、`sysfs`、`_sysctl`、`create_module`、`get_kernel_syms`、`query_module`、`nfsservctl`、`getpmsg`、`putpmsg`、`afs_syscall`、`tuxcall`、`security`、`set_thread_area`、`get_thread_area`、`lookup_dcookie`、`epoll_ctl_old`、`epoll_wait_old`、`remap_file_pages`、`vserver`。未定义的 Linux 编号在表里是 `nullptr`。

`include/ssfl_linux.h` 给出 374 个 `SSFL_NR_*` 常量，以及 `ssfl_linux_call(nr, a0..a5)` 和 `ssfl_linux_direct(nr, a0..a5)` 两个内联封装；两者在 eco=1 下都按 Linux 寄存器约定发 `syscall`，由内核按 `rax` 查第 1 行。`ssfl_eco_get()` 和 `ssfl_eco_set()` 只能在进程还是 eco=0 时调用。

`SYSCALL_ECO` 是固定槽 33：`a0=0` 查询当前 eco，`a0=1, a1=eco` 设置，`a0=2, a1=eco` 查询目标行是否已注册。目标未注册返回 `-ENOSYS`。`fork` 和 `sys_load` 创建的新进程继承父进程的 `eco`。切到 eco=1 后 33 号按 Linux 的 `dup2` 解释，当前没有切回 0 的入口。

## 实现内容

模块版本 `1.0.0`，清单名 `kernel.ssfl.linux`，依赖 `kernel.fs.vfs`、`kernel.fs.ext4`、`kernel.fs.fatfs`、`kernel.time.pit`、`kernel.time.rtc`、`kernel.syscall.proc`。用到的接口包括模块导入函数、VFS 契约、时间契约、`ext4_*` 与 `fatfs_*` 原始导出、内核已有导出符号，以及 `kernel.eco.v1` 契约里的 `KmodEcoRegisterTable`。二维表和 eco 行是内核通用的生态编号机制，内核源码里没有 Linux 分支。

实现按职责放在不同文件里，共享状态和原型统一放在 `ssfl_internal.h`。按功能分：

- **文件与目录**：`open`、`openat`、`openat2`、`creat`、`read`、`write`、`pread64`、`pwrite64`、`readv`、`writev`、`preadv`、`pwritev`、`preadv2`、`pwritev2`、`lseek`、`close`、`close_range`、`dup`、`dup2`、`dup3`、`fcntl`、`flock`、`stat`、`fstat`、`lstat`、`newfstatat`、`statx`、`access`、`faccessat`、`faccessat2`、`chdir`、`getcwd`、`fchdir`、`mkdir`、`mkdirat`、`getdents`、`getdents64`、`readlink`、`readlinkat`、`unlink`、`unlinkat`、`rmdir`、`rename`、`renameat`、`renameat2`、`link`、`linkat`、`symlink`、`symlinkat`、`truncate`、`ftruncate`、`chmod`、`fchmod`、`fchmodat`、`fchmodat2`、`chown`、`fchown`、`lchown`、`fchownat`、`utime`、`utimes`、`futimesat`、`utimensat`、`mknod`、`mknodat`、`fsync`、`fdatasync`、`sync`、`syncfs`、`fadvise64`、`readahead`、`sendfile`、`splice`、`tee`、`vmsplice`、`copy_file_range`、`fallocate`、扩展属性 12 项、`inotify_init`、`inotify_init1`、`inotify_add_watch`、`inotify_rm_watch`。普通文件读写走 VFS 契约；目录枚举、元数据、删除、重命名和链接按挂载点 `fstype` 自动切到 SkyExt4 或 SkyFAT 后端。标准流 0、1、2 是虚拟的：读 0 返回 0，写 1 和 2 走串口，关闭返回成功。`fallocate` 在真实文件上通过打开的描述符把文件扩到目标长度，同时同步句柄缓存的大小，支持零填充区间与 `KEEP_SIZE`。`inotify` 在 open、write、mkdir、unlink、rename 时发出事件。
- **虚拟文件地址层**：每个进程有独立的虚拟命名空间，路径进入文件操作前统一规范化和分类。`/` 是虚拟根目录，列出 `mp`、`dev`、`proc`、`tmp`；`/mp/...` 映射到真实 VFS 挂载点；`/tmp/...` 映射到真实目录 `/mp/.ssfl_tmp/...`，第一次使用时自动创建；`/dev` 提供 `null`、`zero`、`urandom` 和 `random`；`/proc/self` 提供 `fd` 目录和 `cwd` 符号链接，`/proc/self/fd/N` 是当前进程描述符的符号链接，`readlink` 返回目标虚拟路径，`open` 复制目标描述符状态，普通文件共享同一个 VFS 句柄。虚拟目录的 `getdents64` 按索引动态生成目录项，支持小缓冲续读。命名空间外的路径返回 `-ENOENT`。
- **文件系统信息与扩展属性**：`statfs`、`fstatfs` 按挂载点读取文件系统统计并把结果写回用户态；`setxattr`/`getxattr`/`listxattr`/`removexattr` 及其 `l*`、`f*` 变体按路径或描述符保存扩展属性，跟随链接与不跟随链接分开处理。
- **管道与进程间传递**：`pipe`、`pipe2` 支持 `O_NONBLOCK` 和 `O_CLOEXEC`，全局 8 条管道、每条 4 KiB 环形缓冲，读写端各有引用计数；读端在写端全关且缓冲排空后返回 0，写端无读者返回 `-EPIPE`，非阻塞空读写返回 `-EAGAIN`。`close` 减引用，`dup` 和 `fork` 增引用。`shmget`/`shmat`/`shmdt`/`shmctl`、`semget`/`semop`/`semtimedop`/`semctl`、`msgget`/`msgsnd`/`msgrcv`/`msgctl` 提供 SysV 共享内存、信号量和消息队列；`mq_open`/`mq_unlink`/`mq_timedsend`/`mq_timedreceive`/`mq_notify`/`mq_getsetattr` 提供 POSIX 消息队列；`memfd_create` 提供内存文件；`memfd_secret` 占位恒返 `-EOPNOTSUPP`。
- **事件与定时**：`epoll_create`、`epoll_create1`、`epoll_ctl`、`epoll_wait`、`epoll_pwait`、`epoll_pwait2` 用就绪队列管理描述符，支持 `eventfd`、`timerfd`、`signalfd`、管道和套接字；`poll`、`ppoll`、`select`、`pselect6` 同步轮询这些描述符；`timerfd_create`、`timerfd_settime`、`timerfd_gettime` 支持单次和周期定时；`signalfd`、`signalfd4` 把信号转成可读描述符；`timer_create`、`timer_settime`、`timer_gettime`、`timer_getoverrun`、`timer_delete` 提供 POSIX 定时器；`alarm`、`setitimer`、`getitimer`、`nanosleep`、`clock_nanosleep`、`clock_gettime`、`clock_getres`、`clock_settime`、`clock_adjtime`、`adjtimex`、`gettimeofday`、`settimeofday`、`time` 均已接入。
- **进程、信号与执行**：`getpid`、`gettid`、`getppid`、`getpgrp`、`getpgid`、`getsid`、`setpgid`、`setsid`、`getuid`、`geteuid`、`getgid`、`getegid`、`setuid`、`setgid`、`setreuid`、`setregid`、`setresuid`、`setresgid`、`getresuid`、`getresgid`、`getgroups`、`setgroups`、`setfsuid`、`setfsgid`、`capget`、`capset`、`fork`、`vfork`、`clone`、`clone3`、`execve`、`execveat`、`exit`、`exit_group`、`wait4`、`waitid`、`kill`、`tgkill`、`tkill`、`pause`、`pidfd_open`、`pidfd_getfd`、`pidfd_send_signal`。身份类调用统一返回 0 或空组；`kill` 系列处理发给自己的信号；`fork` 使用内核已有的 `Schedule::ForkProcess` 和 `Schedule::ForkThread`，同时把父进程的 SSFL 逻辑描述符、工作目录、umask、管道引用和进程状态复制给子进程；`clone` 在不带 `CLONE_VM` 时退回 `fork`，`clone3` 读取结构体后走同一路径。`rt_sigaction`、`rt_sigprocmask`、`rt_sigpending`、`rt_sigreturn`、`rt_sigtimedwait`、`rt_sigqueueinfo`、`rt_tgsigqueueinfo`、`rt_sigsuspend`、`sigaltstack` 已接入真实信号帧与挂起信号集合；`set_tid_address`、`set_robust_list`、`get_robust_list` 保存每进程状态。

### 多用户凭据与安全

身份与权限判定通过可选导入的 `kernel.cred.v1` 契约桥接内核当前凭据：`getuid`/`geteuid`/`getgid`/`getegid`/`getresuid`/`getresgid`/`getgroups` 进入进程状态前先从内核回读当前 cred，内核符号缺失时退回本地 root 初始身份；`setuid`/`setgid`/`setreuid`/`setregid`/`setresuid`/`setresgid`/`setfsuid`/`setfsgid`/`setgroups` 按 Linux 规则做权限判定——euid 为 0 可任意切换，非 root 只能在现有 uid/euid/suid（组对应 gid/egid/sgid）之间切换，`setfsuid`/`setfsgid` 不被允许时静默保留旧值，`setgroups` 仅 root 可用；改动写回内核 cred 并在失败时回读刷新本地，避免两侧漂移。

文件权限判定以 fsuid/fsgid 与附加组为准：`access`/`faccessat`/`faccessat2` 用真实凭据做 UNIX 读/写/执行位检查；`chmod`/`fchmod`/`fchmodat`/`fchmodat2` 仅属主或 root 可用；`chown`/`fchown`/`lchown`/`fchownat` 仅 root 可用，uid/gid 传 `-1`（0xFFFFFFFF）表示该项不变，属主实际变化后清除 suid/sgid 位；`stat`/`fstat`/`lstat`/`statx` 的 uid/gid/mode 取自 VFS 真实元数据；新建文件按进程 umask 落权限并归当前 fsuid/fsgid 所有，umask 随 fork 继承。

安全相关子集落在模块本地状态：`capget`/`capset` 读写每进程的有效/许可/可继承能力位；`prctl` 支持 `PR_SET_NAME`/`PR_GET_NAME`（线程名）、`PR_SET_DUMPABLE`/`PR_GET_DUMPABLE`、`PR_SET_NO_NEW_PRIVS`/`PR_GET_NO_NEW_PRIVS`。这些状态不引入内核分支，内核 cred ABI 布局保持逐字节冻结。
- **内存与调度杂项**：`mmap`、`munmap`、`mremap`、`mprotect`、`brk`、`msync`、`mincore`、`madvise`、`mlock`、`munlock`、`mlockall`、`munlockall`、`mlock2`、`process_vm_readv`、`process_vm_writev`、`process_madvise`、`process_mrelease`、`userfaultfd`、`pkey_mprotect`、`pkey_alloc`、`pkey_free`、`membarrier`、`rseq`、`map_shadow_stack`、`cachestat`、`kcmp`。匿名映射用 `VMM::Alloc` 加 VMA 登记实现；文件映射把文件内容预读进匿名页；`brk` 第一次调用分配 2048 页（8 MiB）堆场。`sched_yield`、`sched_getaffinity`、`sched_setaffinity`、`sched_getparam`、`sched_setparam`、`sched_getscheduler`、`sched_setscheduler`、`sched_get_priority_max`、`sched_get_priority_min`、`sched_rr_get_interval`、`sched_setattr`、`sched_getattr`、`getrlimit`、`setrlimit`、`prlimit64`、`prctl`、`arch_prctl`、`personality`、`setpriority`、`getpriority`、`umask`、`futex`、`futex_waitv`、`futex_wake`、`futex_wait`、`futex_requeue`、`ioprio_set`、`ioprio_get`、`getcpu`、`getrusage`、`times`、`uname`、`sysinfo`、`getrandom` 都有对应分支。`arch_prctl` 支持读写 `FS_BASE`，会同时更新 MSR 和线程的 `fs` 字段。
- **网络**：`socket`、`socketpair`、`bind`、`connect`、`listen`、`accept`、`accept4`、`sendto`、`recvfrom`、`sendmsg`、`recvmsg`、`sendmmsg`、`recvmmsg`、`shutdown`、`getsockname`、`getpeername`、`setsockopt`、`getsockopt` 已接入。AF_UNIX 流式与数据报、socketpair 完整可用；AF_INET/AF_INET6 支持环回地址的绑定、连接、监听、接受和收发；非环回外部地址返回 `-ENETUNREACH`。
- **权限与内核子系统边界**：`swapon`、`swapoff`、`reboot`、模块加载、`kexec`、`fanotify`、NUMA 策略、`quotactl`、`setns`、`open_tree`/`move_mount`/`mount_setattr`/`statmount`/`listmount`、`userfaultfd`、`process_mrelease`、io_uring 资源注册、LSM 设置等在没有相应内核能力的路径上返回 `-EPERM` 或 `-EOPNOTSUPP`，清单标“受限”。`ptrace`、`chroot`/`pivot_root`、`mount`/`umount2`、`acct`、`unshare`、AIO 上下文与事件队列、`io_uring_setup`/`enter`、`bpf` HASH/ARRAY map、`landlock` 规则集与规则快照、`seccomp` 经典 BPF 链、`futex_waitv`、pkey 槽位、`rseq` 登记等已落地本地或 VFS 契约子集，但仍缺内核后端（无停止态钩子、无 swap、无调度驱动、无 PMU/验证器/JIT、无阻塞唤醒等），清单标“简化”，边界逐项写在 manifest 说明列。

### 受限 / 简化审阅口径（2026-12-29）

本轮对清单中受限与简化条目逐项核对，能落地真实语义的做参数与边界校验，缺后端的子系统返回诚实错误码，不伪造成功：

- **套接字选项**：`setsockopt`/`getsockopt` 仅对 `SO_REUSEADDR`、`SO_REUSEPORT`、`SO_RCVTIMEO`、`SO_SNDTIMEO` 校验并生效（超时项校验 `len==16`、sec/usec 非负且 `usec<1e6`）；其余选项接收后不生效，未知 opt 返回 `-ENOPROTOOPT`，`SO_ERROR` 恒为 0。
- **epoll / poll**：`epoll_wait`/`epoll_ctl`/`epoll_pwait`/`epoll_pwait2` 为水平触发，`EPOLLET` 边沿触发位仅存储、未做边沿去重；`ppoll`/`pselect6` 的信号掩码参数当前忽略；`poll`/`select` 超时、`POLLNVAL` 与就绪路径已覆盖。
- **memfd**：`memfd_create` 的 `MFD_CLOEXEC` 生效，`MFD_ALLOW_SEALING` 与 fcntl seals 未实现；`memfd_secret` 固定返回 `-EOPNOTSUPP`。
- **冲刷族**：`fsync`/`fdatasync`/`sync`/`syncfs`/`sync_file_range`/`readahead` 经可选导入的 `kernel.fs.vfs` v2 契约尝试回写/预读；内核写路径为 write-through、脏条目稀少，无独立页缓存与 journal 冲刷后端，因此不承诺数据已落盘，非文件描述符按类别返回 `-EINVAL`/`-ESPIPE`/`-EBADF`。
- **安全与调度**：`seccomp` 落地经典 BPF 静态校验、解释器与每进程过滤链（STRICT 白名单、TRAP 发 SIGSYS、KILL 置标记、ERRNO 返回指定 errno），无 notify fd，KILL 的真实线程/进程终止由上层接线；`ioprio_set`/`ioprio_get` 在进程本地保存 ioprio 值，调度器/IO 路径不读取。
- **已知未覆盖**：`EPOLLET` 边沿去重、memfd seals、ppoll/pselect6 信号掩码透传、`ECONNREFUSED`/`EPIPE` 连接拒绝路径，以及 SCM_CREDENTIALS、抽象套接字等；逐项边界以 manifest 说明列为准。

## 真实 Linux GCC

实机验证用的是宿主发行版的真实工具链，不是自写的极简编译器：动态链接的 `/mp/gcc` 由 `/mp/linux_ld.so` 启动，依次拉起真实 `/mp/cc1`、`/mp/as`、`/mp/collect2` 和 `/mp/ld`，读取 `/mp/gcc_hello.c`，生成 1744 字节的 `hello_linux-gcc_hello.o` 和 9408 字节的静态 ELF `/mp/hello_linux`。运行这个产物会向 1 号描述符写出 `hello from linux gcc on skyline`，退出码 42，宿主通过原生槽 401 等待到状态 `10752`。

这条链路需要的兼容改动都落在 SSFL 和通用内核接口上：

- 内核 `sys_load` 只创建一份通用初始用户栈，把新线程挂进 `proc->threads` 并暂放 `NOT_RUNQ_P`，不解析 ELF 解释器，不构造辅助向量，也没有 eco 特判。调度器和执行路径都不认识 Linux ABI。
- SSFL 在 `sys_load` 返回、`sys_launch` 之前接手。`ssfl_elf_probe` 读取 ELF 头和程序头，取 `PT_INTERP`、`PT_PHDR` 以及 `p_offset == 0` 的 `PT_LOAD` 计算程序头虚拟地址；`ssfl_auxv_finalize_child` 按 pid 在 `pid2proc_tree` 里查子进程，用 `VMM::UserAccess::CopyFromUser/ToUser` 读旧栈上的 argc/argv/envp，再按内核相同的栈布局重写为带辅助向量的栈。`AT_PHDR`、`AT_PHENT`、`AT_PHNUM` 只在存在程序头时写入，另外写 `AT_PAGESZ=4096`、`AT_ENTRY`、`AT_UID/EUID/GID/EGID/SECURE=0`、16 字节 `AT_RANDOM`、`AT_EXECFN=argv[0]` 和 `AT_NULL`，最后更新 `ctx.rsp` 与 `thread_stack` 并检查 16 字节对齐。
- 临时参数区改用 `VMM::Alloc` 分配的两页用户页，`sys_load` 返回后立刻释放，不再写调用者或 clone 子进程仍存活的栈数据。此前 slot 400 编译 GCC 时偶发 `cc1` 在 `/mp/linux_ld.so` 里段错误，原因就是临时 argv/envp 与仍在使用的栈数据重叠；改成独立临时页后连续多次 QEMU 运行都通过。
- `execve` 把动态 ELF 转交给 `/mp/linux_ld.so`，`clone` 在无 `CLONE_VM` 时按 fork 复制地址空间，父进程阻塞在 `wait4` 的退出事件上等待子进程完成；`wait4` 不设让出次数上限，编译期间可以一直等。
- 原生槽 400 `ssfl_spawn_linux_entry` 接受宿主传入的路径和参数，完成动态 ELF 重定向、辅助向量重写和 eco 切换；槽 401 `ssfl_wait_child_entry` 供原生宿主等待 Linux 子进程退出；槽 402 `ssfl_launch_tool_entry` 是通用外部工具入口，`tool_id=0` 表示 GCC 工具链，由 SSFL 自己构造 `/mp/linux_ld.so`、`/mp/gcc`、编译参数和 `LD_LIBRARY_PATH=/mp`、`HOME=/mp`、`PATH=/mp`、`TMPDIR=/mp`，把调用者临时切到 eco=1 执行 `sys_load`，写完辅助向量和 exe 路径后 `sys_launch` 并返回子进程 pid。
- 内核 `vfs_seek` 先按有符号偏移算出目标位置，再以 `SEEK_SET` 交给文件系统，不再把偏移夹回当前 `file_size`。BFD 生成目标文件时会先定位到尚未写到的节头位置，旧实现把 624、64、848 这些偏移夹回 0、31、740，导致 as 写入错位、目标文件被截成 1636 字节，ld 报 `file too short`。修好后对象大小回到 1744 字节，节头完整。

桌面开始菜单项改名为 `GCC Toolchain`，`programs/desktop/loader.cpp` 里的 `SpawnExternalTool` 只调用原生槽 402，不再携带 `/mp/linux_ld.so`、编译器参数或 Linux 环境变量；`wm_client_spawn_external` 也只负责通用外部工具窗口。这样主项目源码和注释里不再出现 Linux/SysV ABI 细节，兼容逻辑全部留在 SSFL。真实工具链二进制体积大且受各自许可证约束，不随仓库分发；测试盘需要把 `gcc`、`cc1`、`as`、`ld`、`collect2`、`liblto_plugin.so`、`libbfd-2.42-system.so`、`libsframe.so.1`、`libctf.so.0`、`libjansson.so.4` 和基础运行库放到 `/mp`。完整的 `gcc hello.c` 还需要系统头文件和 crt 对象，目前验证范围是 `-nostdinc -nostdlib -static -no-pie` 的无 libc 程序。

测试宿主有两个：`tests/gcc_compile_launcher.c` 走原生槽 400，`tests/tool402_launcher.c` 走原生槽 402。它们用主机的 `x86_64-linux-gnu-gcc` 编成不依赖 libc 的静态原生程序后替换测试盘的 `/hw.elf`，桌面启动时会自动拉起。用 QEMU 的 `-m 512` 启动，槽 400 日志里能看到 `[gcccompile] gcc_status=0`、`hello from linux gcc on skyline` 和 `[gcccompile] PASS`；槽 402 日志里能看到 `[tool402] pid=6`、`[tool402] gcc_status=0`、`[tool402] hello_status=10752` 和 `[tool402] PASS`。256 MiB 内存下 `ld` 加载 libbfd 会报物理页不足，需要 512 MiB。

## 已知边界

- 19 个废弃/不存在调用只返回 `-ENOSYS`，清单与 `g_supported_count=355` 已按这个口径固定；其余 355 项中，完整项走真实内核/VFS 机制，简化项落地本地或契约子集但仍缺内核后端，受限项返回 `-EPERM` 或 `-EOPNOTSUPP`；具体归类与边界逐项见 manifest 说明列。
- 虚拟命名空间外没有 `/etc`、`/home`、`/bin` 等顶层路径，访问它们返回 `-ENOENT`。`/dev` 只有三个设备文件和 `random` 别名，没有终端设备；`/proc` 只有 `self`、`self/fd`、`self/cwd`，`/proc/self/fd` 只列出 3 号及以上的已打开描述符，标准流 0、1、2 不在枚举结果里。
- `/tmp` 的真实内容放在 `/mp/.ssfl_tmp`，会出现在 `/mp` 的目录枚举里；该目录在首次访问 `/tmp` 时创建，QEMU 测试使用 `-snapshot` 时不会写回原盘。
- 文件映射的 `mmap` 只把内容读进匿名页，写入不会同步回文件；`mprotect` 只检查 VMA 是否存在，不改页表权限。`clone` 处理不带 `CLONE_VM` 的进程复制，线程克隆与共享地址空间还没有完整实现。
- `execve` 在原生行仍受内核 `sys_load` 的可信检查约束，非可信进程调用会拿到 `-EPERM`；Linux 行（eco=1）允许进程加载新 ELF，动态 ELF 依赖测试盘上的 `/mp/linux_ld.so`。
- AF_INET/AF_INET6 目前只实现环回收发，外部网络地址返回 `-ENETUNREACH`；`ioctl` 只对标准流实现 `TCGETS`/`TIOCGWINSZ` 等终端查询，其余返回 `-ENOTTY`。
- FAT 分支的目录、元数据和删除接口已经按挂载点类型分发并编译进模块，但当前 QEMU 测试盘是 ext4，实机只覆盖 ext4 自动识别路径；FAT12/16/32 的底层核心操作由主仓库宿主测试覆盖。
- `getdents64` 用目录项计数保存当前位置，小缓冲多次读取会重新打开目录并跳过已消费项；`dup` 复制当前位置，不共享目录游标。
- `futex` 是用户内存轮询加超时，不建立内核等待队列；`FUTEX_WAIT` 值不匹配返回 `-EAGAIN`，超时返回 `-ETIMEDOUT`，`FUTEX_WAKE` 返回 0。`wait4` 消费内核的子进程退出事件；阻塞模式下持续让出直到事件到达，`WNOHANG` 没有事件时返回 0。
- 每个进程最多 16 个状态槽，每个进程最多 32 个文件描述符，路径上限 256 字节；进程状态按需创建，不随内核进程回收通知主动清理。全局最多 8 条管道，每条缓冲区 4 KiB。
- `arch_prctl` 只接受 `ARCH_SET_FS` 和 `ARCH_GET_FS`，复制到用户态的地址不能落在内核半区。
- eco=1 是单向切换：进程在 eco=1 下 `rax` 按 Linux 调用号解释，33 号会落到 Linux 的 `dup2`，没有从 eco=1 切回 0 的 Skyline 调用；父进程和 fork 前的 eco=0 进程不受影响。

## 验证

模块构建后做重定位检查、清单审计，再把用户态探针替换到测试磁盘的 `hw.elf` 跑 QEMU。探针不依赖 libc，入口先在 eco=0 下做预检查，再通过固定槽 33 切到 eco=1；切过去之后日志用 Linux `write(1, ...)` 输出，退出用 Linux `exit`。探针入口声明了 `__attribute__((force_align_arg_pointer))`，用 Linux GCC 的普通静态编译选项即可：

```sh
gcc -nostdlib -static -no-pie -fno-stack-protector -fno-builtin -O2 \
    -I SSFL/include -o /tmp/ssfl_probe SSFL/tests/ssfl_probe.c
cp --sparse=always disk.img /tmp/ssfl_disk.img
e2rm /tmp/ssfl_disk.img hw.elf
e2cp /tmp/ssfl_probe /tmp/ssfl_disk.img:/hw.elf
```

上面的手工步骤由两个可复现脚本封装：SSFL 仓内 `tests/run_probe_qemu.sh`（WSL/Linux）与主仓 `res/scripts/test/ssfl_probe_qemu.ps1`（Windows）。两者先在宿主侧静态编译探针并做 readelf ELF 检查；检测到已暂存的 ext4 测试盘时，先备份镜像、把探针注入为 `/hw.elf` 并回读大小校验，再无头启动 QEMU，抓取 `PROBE_SUMMARY`/`PROBE_FAILED`/`PROBE_PASS`，并禁止 `STALL WATCHDOG`、`PANIC`、`General protection`、`Unhandled Exception`、`SYSTEM HALTED`、段错误等致命模式。退出码：0 通过、1 断言或致命模式失败、2 环境缺失、3 缺盘等前置未就位而跳过。脚本自身不调用 `mkfs.ext4`。

CI 的 `kernel-build` job 已用当前 ext4 测试盘完成访客内核 QEMU 回归（run `52523962575` / job `162500180141`）：SSFL 模块成功加载，探针执行 123 条运行时断言全部通过，输出 `[ssfl] PROBE_SUMMARY passed=123`、`[ssfl] PROBE_FAILED=0`，脚本判定 PASS 且无 `STALL WATCHDOG`/`PANIC`/`General protection`。本地仍保留缺盘时退出码 3 跳过注入与启动的行为，不自行生成 ext4 镜像。

串口实测摘要：

```text
[kmod] eco[1] table <- kernel.ssfl.linux (374/512)
[ssfl] kernel.ssfl.linux ready: eco=1 table=512 entries=374 implemented=355
[ssfl] PROBE_SUMMARY passed=123
[ssfl] PROBE_FAILED=0
[ssfl] PROBE_PASS
```

探针源码共 **140 处 `check()` 调用点**：`tests/ssfl_probe.c` 89 处、`tests/ssfl_probe_ext.h` 29 处、`tests/ssfl_probe_round2.h` 22 处；其中 16 处是同一断言名的成功/回退条件分支（运行时只走一支），因此访客实跑执行 **123 条断言**。ext 头含 27 个唯一名分组。本轮新增 7 个唯一名用例（每个含失败回退同名 check）：`scm_rights_multi_fd`、`scm_rights_msg_ctrunc`、`memfd_mmap_lifecycle`、`tcp_multi_client_poll_timeout`、`eventfd_semaphore_drain`、`timerfd_periodic_two_reads`、`epoll_multi_fd_exist_mod`。覆盖范围：身份与时间调用、`arch_prctl` FS 基址读写、匿名映射与堆伸缩、文件打开读写与真实 `stat` 元数据、新建文件写读回环、目录枚举与小缓冲续读、`chdir`/`getcwd`、建目录、描述符复制、`fcntl`、`futex` 的 `-EAGAIN` 与唤醒路径、串口标准输出、虚拟文件地址层 `/`、`/dev`、`/tmp`、`/proc/self/fd`、`/proc/self/cwd`、`readlink`、`lstat`/`stat` 链接跟随差异、命名空间外路径拒绝，以及 `statx`、`openat2`、`pipe2`、`fork` 继承管道并回收退出事件、`truncate`/`chmod`/`chown`/`utimensat`、硬链接、符号链接、`rename`/`unlink`/`rmdir`、越过 EOF 的 `lseek` 与 `pread64`、`mremap`、文件 `mmap`、eco 路由；扩展部分覆盖 `rt_sigaction`/`rt_sigreturn`、`sigprocmask`/`rt_sigpending`、`signalfd4`、`eventfd2`、`timerfd`、`epoll` 配合 `eventfd`、`poll`/`ppoll`/`select`、`inotify`、Unix `socketpair` 与 SCM_RIGHTS 多 fd/截断、IPv4 环回 TCP 多客户端、SysV 共享内存/信号量/消息队列、POSIX 消息队列、`memfd` 读写截断与 mmap 生命周期、扩展属性、`statfs`、`fallocate`/`copy_file_range`、`close_range`/`pidfd_open`/`get_robust_list`、`itimer`/`alarm`/`adjtimex`/`sysinfo`。

第二轮语义探针 `tests/ssfl_probe_round2.h` 已由 `ssfl_probe.c` include 并在 `probe_extended_tests()` 之后调用，含 22 条 `r2_` 前缀 check（落盘 fsync/fdatasync/syncfs/sync_file_range/readahead；mlock/munlock/mlockall/mlock2/pkey_alloc-free/ioprio；ptrace/unshare/setns/chroot/mount 视图；EPOLLET/ppoll 掩码/futex_waitv；seccomp；landlock；原生 AIO 与 io_uring；memfd_secret）。辅助函数用 `r2_` 前缀避免与 `ssfl_probe_ext.h` 的 `e0/e1/...` 静态符号冲突；各条按“成功或明确受限 errno”的实测口径判定。

**已测口径**：宿主侧 `tests/run_probe_checks.sh` 完成静态编译并通过 ELF 检查（`Type: EXEC`、无 `PT_INTERP`、无 `NEEDED`）；模块 `make` 与 `tools/ssfl_audit.c` 清单审计退出码 0；主仓 CI 的 QEMU 访客内核回归 `PROBE_SUMMARY passed=123`、`PROBE_FAILED=0`、`PROBE_PASS`，无 `STALL WATCHDOG`/`Yield under spinlock`。

不带探针的正常启动里，模块计数从原来的 43 个变成 44 个，`qemu_smoke.sh` 同时接受 43 和 44 两种启动模块数，干净检出的 CI 仍走 43。