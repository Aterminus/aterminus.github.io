<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# SSFL：内核之外的 Linux 系统调用兼容层

SSFL 是一个独立仓库（[Aterminus/SSFL](https://github.com/Aterminus/SSFL)），MIT 许可。它把 Linux x86_64 的系统调用接到 SkylineSystem 已有的模块导出、VFS 契约、时间契约，以及原创 SkyExt4 与 SkyFAT 的公开接口上，产物只有一个 `ssfl_linux.ko`。内核只提供通用的二维全局系统调用表和整行注册接口，没有写死 Linux 调用号，固定槽位编号也没有为它改动。

主仓库的 `.gitignore` 忽略了 `SSFL/`，所以它和内核源码分开提交、分开打标签。`make kernel` 会在工作区存在 `SSFL/Makefile` 时多构建这一步；GitHub 的干净检出没有这个目录，构建脚本直接跳过，不影响原来的 43 个启动模块。

## 二维全局系统调用表

内核在 `syscall_registry.cpp` 里维护 `g_eco_syscall_table[KMOD_ECO_MAX][KMOD_ECO_SYSCALL_MAX]`，16 行 eco、每行 512 个槽。进程描述符 `proc_t::eco` 直接作为行号，`syscall_handler` 一律把完整的 `syscall_frame_t` 交给 `KmodEcoDispatch(eco, frame)`，按 `frame->rax` 查对应列，没有第二条分发路径。

`eco=0` 是 Skyline 原生行：固定契约槽 0 到 63 和动态命名空间槽 128 到 511 查表时落到治理哨兵，再进入 `KmodSyscallEntry(frame)` 查治理注册表，沿用模块 epoch 保护、能力校验和 `-ENOSYS`/`-EAGAIN` 语义。32 号是 `sched_ctl`，33 号是 `SYSCALL_ECO`，其余保留槽没有实现。

`eco=1` 是 Linux 兼容行。SSFL 模块 init 阶段调用 `KmodEcoRegisterTable(KMOD_ECO_LINUX, "kernel.ssfl.linux", g_ssfl_eco_table, KMOD_ECO_SYSCALL_MAX)` 整行注册，内核会校验模块存在且具备 `KMOD_CAP_SYSCALL_IMPL`、条目数在 1 到 512 之间、至少有一个非空表项，并记录行所有者和非空项数。已被别的模块占用的行返回 `-EEXIST`，同一模块可以整行重注册覆盖旧内容。非 0 行调用前检查行所有者并进入模块 epoch，空槽或越界号返回 `-ENOSYS`；模块卸载、撤销导出或注册新行失败时，治理层把该模块名下的非原生行整行清空。

Linux x86_64 系统调用表在 WSL 的 `/usr/include/x86_64-linux-gnu/asm/unistd_64.h` 里一共 373 项，编号从 0 到 127，再到 128 到 461 之间的各项，最高到 461。`ssfl_linux.cpp` 为这 373 个调用号各生成一个 `ssfl_eco_entry_<号>` 处理入口，`ssfl_syscall_table.cpp` 把它们按 Linux 调用号填进 512 项的 `g_ssfl_eco_table`，其余列是 `nullptr`。低号和 200、210 到 214 这些以前要避开动态槽占用的编号，现在都只是 eco=1 行里的不同列，彼此不会冲突。

SSFL 不再注册 239 个动态直连槽，也没有 511 网关和 `rbx` 转存调用号的约定。用户态 `ssfl_linux_call(nr, a0..a5)` 与 `ssfl_linux_direct(nr, a0..a5)` 都在 eco=1 下按 Linux 寄存器约定发 `syscall`，`rax` 就是调用号，内核直接从第 1 行取对应列。启动日志为：

```text
[kmod] eco[1] table <- kernel.ssfl.linux (373/512)
[ssfl] kernel.ssfl.linux ready: eco=1 table=512 entries=373 implemented=136
```

`entries=373` 是表行里的非空项数，`implemented=136` 是其中接了实际逻辑的调用号数量，包含完整语义、简化语义和兼容桩，其余有效号是返回 `-ENOSYS` 的空实现。

33 号 `SYSCALL_ECO` 控制进程描述符里的 `eco` 编号。`a0=0` 返回当前 eco，`a0=1, a1=eco` 请求切换行，`a0=2, a1=eco` 查询该行是否已注册并就绪；目标未注册返回 `-ENOSYS`，参数越界返回 `-EINVAL`。`fork` 与 `sys_load` 创建的新进程继承 `eco`，进程默认 `eco=0`。切到 `eco=1` 后 33 号按 Linux 的 `dup2` 解释，当前没有切回 0 的入口。

## 用到的内核接口

`ssfl_linux.cpp` 的清单名是 `kernel.ssfl.linux`，版本 `1.0.0`，启动时加载。它声明依赖 `kernel.fs.vfs`、`kernel.fs.ext4`、`kernel.fs.fatfs`、`kernel.time.pit`、`kernel.time.rtc`、`kernel.syscall.proc`，实际导入分为五类：

- 内核已有导出：`Schedule::this_proc`、`Schedule::this_thread`、`Schedule::Sleep`、`Schedule::Yield`、`Schedule::Exit`、`Schedule::ForkProcess`、`Schedule::ForkThread`、`Schedule::PAUSE`、`Schedule::Resume`、`Schedule::ConsumeChildExitEvent`、`VMM::Alloc`、`VMM::Free`、`VMM::UserAccess::CopyToUser`、`VMM::UserAccess::CopyFromUser`、`VMM::VMA` 的查找/添加/拆分/移除、`Serial::_Write`、`kmalloc`、`kfree`、`printf_`、`KmodSeatRandomFill`，以及内核导出表里的 `sys_load` 和 `sys_launch`。
- `kernel.eco.v1` 契约：`KmodEcoRegisterTable`，在模块 init 时把 512 项表行整行注册到 eco=1。
- `kernel.vfs.v1` 契约：打开、关闭、读、写、定位、文件大小、挂载解析和文件描述符管理器操作。
- `kernel.time.v1` 与 `kernel.rtc.v1` 契约：单调毫秒和实时时间转 Unix 秒。
- `kernel.fs.ext4` 的原始导出：目录建/开/枚举/关、`ext4_stat`、`ext4_truncate`、`ext4_unlink`、`ext4_rmdir`、`ext4_rename`、`ext4_link`、`ext4_symlink`、`ext4_readlink`、`ext4_chmod`、`ext4_chown`、`ext4_utimens`。
- `kernel.fs.fatfs` 的原始导出：目录建/开/枚举/关、`fatfs_stat`、`fatfs_statfs`、`fatfs_truncate`、`fatfs_unlink`、`fatfs_rmdir`、`fatfs_rename`、`fatfs_set_attr`、`fatfs_utime`。

### eco 编号路由

每个进程描述符 `proc_t` 里有一个 `eco` 字段，默认 0，含义是二维全局系统调用表的行号：0 使用 Skyline 原生行，1 使用 SSFL 整行注册的 Linux 兼容行。内核 `syscall_handler` 在完成用户 RIP 合法性检查后，无论 eco 是 0 还是非 0 都调用 `KmodEcoDispatch(current->eco, frame)`；`eco=0` 行里的治理哨兵继续把调用送进 `KmodSyscallEntry(frame)`，`eco=1` 行直接调用 SSFL 表项。

`SYSCALL_ECO` 是固定槽 33（在 32..63 调试保留区，不占 0..31 固定契约表）。`ssfl_linux.h` 提供 `ssfl_eco_get()`、`ssfl_eco_set()` 以及 `SSFL_ECO_NATIVE`/`SSFL_ECO_LINUX` 常量，它们只能在进程还是 eco=0 时使用。`fork` 复制父进程 `eco`，`sys_load` 创建的新进程继承调用者 `eco`，Linux 兼容进程 fork 或 exec 出来的进程继续从标量为 1 的行取调用。

## 覆盖范围

模块就绪时会打印 `implemented=136`，这是表项里接入实际逻辑的 Linux 调用号数量。这个数字包含完整行为的实现、简化语义的实现和只返回成功的兼容桩，不代表 136 个调用都达到了 Linux 原版语义。

### 文件和目录

`open`、`openat`、`openat2`、`creat`、`read`、`write`、`pread64`、`pwrite64`、`readv`、`writev`、`lseek`、`close`、`dup`、`dup2`、`dup3`、`fcntl`、`fstat`、`stat`、`lstat`、`newfstatat`、`statx`、`access`、`faccessat`、`chdir`、`getcwd`、`fchdir`、`mkdir`、`mkdirat`、`getdents64`、`readlink`、`readlinkat`、`unlink`、`unlinkat`、`rmdir`、`rename`、`renameat`、`renameat2`、`link`、`linkat`、`symlink`、`symlinkat`、`truncate`、`ftruncate`、`chmod`、`fchmod`、`chown`、`fchown`、`lchown`、`utime`、`utimes`、`futimesat`、`utimensat`、`fsync`、`fdatasync`、`flock`、`fadvise64`。

普通文件读写经 VFS 契约完成。目录枚举、新建、删除、重命名、链接和元数据操作先调用 `kernel.vfs.v1` 的 `resolve` 取挂载点 `fstype`：`KMOD_VFS_FST_FATFS` 走 `fatfs_*` 导出，其余挂载点走 `ext4_*` 导出，所以同一个系统调用在 `/mp` 和 FAT 卷上会自动切到各自后端，不再写死 ext4。`stat`、`fstat`、`lstat`、`newfstatat`、`statx` 从文件系统返回的块内元数据构造结果，填充真实 inode、链接数、权限位、大小、块数、属主和访问/修改/状态变更时间；只有底层没有返回有效元数据时才退回按路径生成的合成值。`lstat` 和带 `AT_SYMLINK_NOFOLLOW` 的 `newfstatat` 保留符号链接自身属性，普通 `stat` 跟随链接。`statx` 支持基础字段掩码并写满 256 字节结果，`openat2` 校验 `open_how` 的长度、不支持标志和尾部零字节。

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

`/proc/self/fd/N` 的 `readlink` 返回目标虚拟路径；`open` 复制目标描述符的状态，普通文件共享同一个 VFS 句柄，目录和虚拟目录重新分配独立枚举位置。`/proc/self/cwd` 的 `open`、`stat`、`chdir` 都跟随当前目录。虚拟目录的 `getdents64` 条目按索引生成，每个目录的当前位置记在描述符里，64 字节小缓冲连续读取不会重头开始。`/tmp` 的真实目录 `/mp/.ssfl_tmp` 会出现在 `/mp` 的目录列表里；`/tmp` 下的删除、重命名、截断、链接现在和 `/mp` 下的普通文件一样经路径转换进入 VFS，不再单独返回 `-ENOSYS`。命名空间之外的路径一律返回 `-ENOENT`。

### 管道、进程与执行

`pipe` 和 `pipe2` 维护全局 8 条管道，每条 4 KiB 环形缓冲，两个端口各有引用计数。`O_NONBLOCK` 和 `O_CLOEXEC` 生效：非阻塞读空返回 `-EAGAIN`，写端全部关闭且缓冲排空后读到 0，无读端写入返回 `-EPIPE`。`close` 减引用，`dup` 和 `fork` 增引用。

`fork` 和 `vfork` 走内核已有的暂停、`Schedule::ForkProcess`、`Schedule::ForkThread`、恢复流程，同时复制父进程在 SSFL 里的逻辑描述符表、当前目录、umask 和管道端口引用；`clone` 在不带 `CLONE_VM` 时退回这条路径。`exit` 和 `exit_group` 调用 `Schedule::Exit`；`wait4` 消费 `Schedule::ConsumeChildExitEvent` 的退出事件。`execve` 不再返回 `-ENOSYS`：它调用内核 `sys_load` 把用户态可执行文件装入当前进程，再用 `sys_launch` 启动并等待退出；`sys_load` 自己检查 `caller->IsTrusted`，非可信进程调用会得到 `-EPERM`。`kill`、`tgkill`、`tkill` 只处理发给自己进程的请求，`pause`、`alarm`、`getitimer` 做成可返回的简化实现。

进程身份类调用（`getpid`、`gettid`、`getppid`、`getuid`、`geteuid`、`getgid`、`getegid`、`getpgrp`、`getpgid`、`getsid`、`setpgid`、`setsid`、`setuid`、`setgid`、`setreuid`、`setregid`、`setresuid`、`setresgid`、`getresuid`、`getresgid`、`getgroups`、`setgroups`、`setfsuid`、`setfsgid`）在 Skyline 上没有多用户模型，统一返回 0 或空组。

调度相关调用（`sched_yield`、`sched_getaffinity`、`sched_setaffinity`、`sched_getparam`、`sched_setparam`、`sched_getscheduler`、`sched_setscheduler`、`sched_get_priority_max`、`sched_get_priority_min`、`sched_rr_get_interval`）以及 `getrlimit`、`setrlimit`、`prlimit64`、`prctl`、`set_tid_address`、`set_robust_list`、`sigaltstack`、`rt_sigaction`、`rt_sigprocmask`、`rt_sigpending`、`personality`、`setpriority`、`getpriority`、`umask`、`futex` 均有分支。其中大部分是简化语义：`futex` 用用户内存轮询和超时，不建立内核等待队列；`sched_setaffinity` 和一系列 `set*` 调用只做参数校验或返回成功。`arch_prctl` 支持 `ARCH_SET_FS` 和 `ARCH_GET_FS`，写 MSR 的同时更新线程的 `fs` 字段。

### 内存

`mmap`、`munmap`、`mremap`、`mprotect`、`brk`、`msync`、`mincore`、`madvise`。

匿名映射用 `VMM::Alloc` 分配物理页并登记 VMA；文件映射把文件内容按页预读进匿名页，之后按普通匿名页读写，写入暂不写回磁盘。`mremap` 支持在同一虚拟区间上扩大和缩小，扩大时分配新页并复制旧内容。`mprotect` 只检查 VMA 是否存在，不改页表权限。`brk` 第一次调用分配 2048 页也就是 8 MiB 的堆场，之后在区间内调整。

### 时间、随机数与系统信息

`clock_gettime`、`clock_getres`、`clock_nanosleep`、`nanosleep`、`gettimeofday`、`times`、`sysinfo`、`getrusage`、`uname`、`getrandom`、`getcpu`。

单调时钟来自 `kernel.time.v1`，实时秒数来自 `kernel.rtc.v1`；`uname` 返回的系统名是 `Skyline`，机器名是 `x86_64`；`getrandom` 调用 `KmodSeatRandomFill` 再复制到用户态。

## 做不到的部分

这些调用目前明确返回 `-ENOSYS`：`io_uring_setup`、`socket`、`socketpair`、`bind`、`connect`、`listen`、`accept`、`accept4`、`sendto`、`recvfrom`、`sendmsg`、`recvmsg`、`shutdown`、`setsockopt`、`getsockopt`。`ioctl` 返回 `-ENOTTY`。

所以这套兼容层能跑通静态链接、只依赖基础文件、内存、时间、管道和进程调用的探测程序，也补上了运行简易 Linux GCC 所需的一组文件、管道、重定向和 fork/exec 调用；它不是完整的 Linux 用户态。虚拟命名空间只有 `/mp`、`/tmp`、`/dev` 和 `/proc/self` 这几块，没有 `/etc`、`/home`、`/bin`；`/dev` 只有三个设备文件和 `random` 别名，没有终端和套接字；`/proc` 只有 `self`、`self/fd`、`self/cwd`，`/proc/self/fd` 只列出 3 号及以上的描述符，标准流 0、1、2 不在里面。

另外有几个实现细节需要提前知道：

- `dup` 复制目录描述符时复制当前位置，不共享游标；普通文件描述符共享同一个 VFS 句柄，最后一个引用关闭时才真正关闭 VFS 文件。
- `/tmp` 的内容实际放在 `/mp/.ssfl_tmp`，第一次访问 `/tmp` 时创建，会出现在 `/mp` 的目录枚举里。QEMU 测试用 `-snapshot` 时这些写入不会回到磁盘镜像。
- FAT 后端的自动分派已经写进代码并通过编译，但当前 QEMU 探针盘挂载的是 ext4，实机只实测了 ext4 挂载点的自动识别；FAT12/16/32 的下层接口由主仓库宿主测试覆盖，还没有在 QEMU 里挂一个 FAT 卷跑同一份探针。
- 文件映射不写回，`mprotect` 不改页表权限；`clone` 只覆盖不带 `CLONE_VM` 的进程复制，线程克隆尚未实现；`execve` 复用内核的 `sys_load`/`sys_launch`，受后者的可信进程检查约束。
- 每个进程最多 16 个状态槽，每个进程最多 32 个文件描述符，路径上限 256 字节；状态按需创建，进程退出后没有额外回收回调。
- 普通 Linux GCC 编译的不依赖 libc 的静态探针可以直接运行，探针入口用 `__attribute__((force_align_arg_pointer))` 处理入口栈对齐，不再依赖 `-mgeneral-regs-only` 和 `-mstackrealign`。进程默认在 eco=0，Linux 低号会被 Skyline 原生行截获，例如编号 9 在那行是 `exit`；探针先在 eco=0 做预检查，再通过 `SYSCALL_ECO` 切到 eco=1，之后所有 Linux 调用都由第 1 行查表。直接链接 glibc 的静态二进制还需要入口先切 eco 或在加载器里继承 eco，仓库里还没有现成的极简 Linux GCC 二进制或自举驱动脚本，当前验证用的是宿主 GCC 编出的 freestanding Linux ABI 探针。

## 构建与验证

SSFL 自己的 `Makefile` 用主仓库的 `gdef.mk` 和内核头文件，编译选项与内核模块一致：`-fno-pic -fno-pie -mcmodel=large -mno-red-zone -mno-sse -mno-sse2 -fno-stack-protector -fno-exceptions -fno-rtti -ffreestanding -nostdinc`。在 WSL 里执行：

```sh
cd SSFL
make
make check
```

产出 `../kernel/bin-x86_64/modules/ssfl_linux.ko`。重定位白名单只放行 `R_X86_64_64`、`R_X86_64_PC32`、`R_X86_64_PLT32`、`R_X86_64_32`、`R_X86_64_32S`。

用户态探针在 `SSFL/tests/ssfl_probe.c`，不依赖 libc。入口先在 eco=0 下用固定槽 24 输出预检查结果，再切到 eco=1；之后日志改走 Linux `write(1, ...)`，退出走 Linux `exit`。编译使用普通 Linux GCC 静态选项即可，不再需要 `-mgeneral-regs-only -mstackrealign`；探针入口带 `__attribute__((force_align_arg_pointer))`，避免 GCC 生成的 16 字节对齐 SSE 存储在入口栈上触发通用保护异常。编译后把探针替换到临时磁盘的 `/hw.elf`，用 QEMU 启动，串口日志实测结果：

```text
[kmod] eco[1] table <- kernel.ssfl.linux (373/512)
[ssfl] kernel.ssfl.linux ready: eco=1 table=512 entries=373 implemented=136
[kmod] boot load: 44 requested, 44 ready, 0 failed
[ssfl] PROBE_SUMMARY passed=66
[ssfl] PROBE_FAILED=0
[ssfl] PROBE_PASS
```

探针覆盖：

- eco=1 表行的低号 `getpid`、`uname`、`gettimeofday`、`mmap` 等，以及高号 `gettid`、`openat`、`getdents64`、`arch_prctl`、`getrandom` 等；
- `arch_prctl` 读写 FS 基址并恢复；
- 匿名映射、`mprotect`、`munmap`、`mremap` 扩缩、`brk` 扩堆、文件 `mmap` 读入内容；
- 打开 `/mp/README.md` 读、`lseek`、`fstat`、关闭；新建 `/mp/ssfl_probe.txt` 写入、回读、真实 `stat` 元数据核对；
- `statx`、`openat2`、`truncate`/`ftruncate`、`chmod`、`chown`、`utimensat`；
- 硬链接共享 inode、符号链接创建和 `readlink`、`rename`、`unlink`、`rmdir`；
- `pipe2` 非阻塞读写、排空后 EOF、`fork` 继承管道并回收子进程退出事件；
- 打开 `/mp` 枚举目录，再用 64 字节小缓冲连续读取直到返回 0，确认目录位置跨调用保持；
- `chdir("/mp")`、`getcwd`、`mkdir` 后 `stat` 目录类型；
- `set_tid_address`、`prctl`、`set_robust_list`、`nanosleep`、`getrlimit`、`futex` 值不匹配返回 `-EAGAIN` 与唤醒返回 0、`getcpu`、`umask`、`dup` / `dup2` / `fcntl`、`writev` 写标准输出；
- 虚拟根 `/`、`/dev` 三个设备文件的读写和 `stat` 设备号、`/tmp` 建文件读写和 `chdir`、`/proc/self/cwd` 和 `/proc/self/fd/N` 的 `readlink`，通过 `/proc/self/fd/N` 复制描述符再读回，`lstat` 看链接类型、`stat` 跟随到目标，`/proc` 与 `/proc/self` 目录项枚举，虚拟根用 64 字节小缓冲续读，命名空间外 `/etc/passwd` 打开返回 `-ENOENT`；
- eco 路由：在 eco=0 验证未注册 eco 目标被拒绝并切到 eco=1，随后直接用 Linux 低号 `getpid`、`fork`、`wait4`、`exit`，孙进程继承 eco=1 并正常退出，父进程也在 eco=1 下回收子进程。

探针运行日志里 `Yield under spinlock` 出现 0 次，`STALL WATCHDOG` 出现 0 次；不带探针的桌面启动也通过了 `res/scripts/test/qemu_smoke.sh`，启动模块数显示为 44。主仓库的 `qemu_smoke.sh` 把模块数断言改成同时接受 43 和 44，CI 没有 SSFL 目录时仍检查 43。

## 许可

SSFL 使用 MIT 许可，源码文件头带 `SPDX-License-Identifier: MIT`。它和主仓库内核代码的 GPL 加链接例外是两套授权，模块加载依赖的是主仓库为内核模块准备的导出与链接例外。