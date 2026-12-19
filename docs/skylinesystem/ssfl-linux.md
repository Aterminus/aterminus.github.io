<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# SSFL：内核之外的 Linux 系统调用兼容层

SSFL 是一个独立仓库（[Aterminus/SSFL](https://github.com/Aterminus/SSFL)），MIT 许可。它把 Linux x86_64 的系统调用接到 SkylineSystem 已有的模块导出、VFS 契约、时间契约和 ext4 目录接口上，产物只有一个 `ssfl_linux.ko`。内核镜像里的系统调用表、固定槽位编号和模块机制都没有为它改动。

主仓库的 `.gitignore` 忽略了 `SSFL/`，所以它和内核源码分开提交、分开打标签。`make kernel` 会在工作区存在 `SSFL/Makefile` 时多构建这一步；GitHub 的干净检出没有这个目录，构建脚本直接跳过，不影响原来的 43 个启动模块。

## 槽位为什么这样排

SkylineSystem 固定系统调用 0 到 31，32 号是留给调试的可替换槽，33 到 63 没有定义，模块也不能注册；可注册的动态槽是 128 到 511。

Linux x86_64 系统调用表在 WSL 的 `/usr/include/x86_64-linux-gnu/asm/unistd_64.h` 里一共 373 项。编号 128 以上的有 245 项，其中 239 项能直接注册到同名动态槽：

| 情况 | 数量 | 处理 |
|---|---:|---|
| 编号 128 以上、无冲突 | 239 | `ssfl_syscall_table.cpp` 逐项生成入口，直接注册动态槽 |
| 编号 200 | 1 | 避开 `vendor.demo.syscall` 自检占用的 200 |
| 编号 210 到 214 | 5 | 避开 DOSVM 的读、进入、阶段、按键、内存五个调用 |
| 编号 0 到 127 及其余冲突号 | 134 | 走 511 网关 |

511 网关的约定是：`rax` 放 511，`rbx` 放 Linux 调用号，参数仍放在 `rdi`、`rsi`、`rdx`、`r10`、`r8`、`r9`。网关从内核传进来的 `syscall_frame_t` 里读 `rbx`，再和直连槽调用同一个分发函数。用户态的 `ssfl_linux_call` 按编号自动选路，`ssfl_linux_direct` 和 `ssfl_linux_gateway` 用来单独验证两条路径。

这里没有往内核里加“Linux 兼容模式”开关，也没有改 `syscall_lists` 的治理逻辑。模块拿到的是内核本来就给 `KMOD_CAP_SYSCALL_IMPL` 模块的 240 个动态槽，其中 239 个是直接入口，1 个是 511 网关。

## 用到的内核接口

`ssfl_linux.cpp` 的清单名是 `kernel.ssfl.linux`，版本 `1.0.0`，启动时加载。它声明依赖 `kernel.fs.vfs`、`kernel.time.pit`、`kernel.time.rtc`、`kernel.fs.ext4`，实际导入分为四类：

- 内核已有导出：`Schedule::this_proc`、`Schedule::this_thread`、`Schedule::Sleep`、`Schedule::Yield`、`Schedule::Exit`、`Schedule::ForkProcess`、`Schedule::ForkThread`、`Schedule::PAUSE`、`Schedule::Resume`、`Schedule::ConsumeChildExitEvent`、`VMM::Alloc`、`VMM::Free`、`VMM::UserAccess::CopyToUser`、`VMM::UserAccess::CopyFromUser`、`VMM::VMA` 的查找/添加/拆分/移除、`Serial::_Write`、`kmalloc`、`kfree`、`printf_`、`KmodSeatRandomFill` 以及内存和互斥锁基础符号。
- `kernel.vfs.v1` 契约：打开、关闭、读、写、定位、文件大小和挂载解析，操作对象是当前进程的文件描述符管理器。
- `kernel.time.v1` 与 `kernel.rtc.v1` 契约：单调毫秒和实时时间转 Unix 秒。
- `kernel.fs.ext4` 的原始导出：`ext4_dir_mk`、`ext4_dir_open`、`ext4_dir_entry_next`、`ext4_dir_close`，只用于建目录和枚举目录。

## 覆盖范围

模块就绪时会打印 `implemented=115`，这是分发分支里接入的 Linux 调用号数量。这个数字包含有完整行为的实现、只做简化语义的实现和只返回成功的兼容桩，不代表 115 个调用都能按 Linux 语义使用。

### 文件和目录

`open`、`openat`、`creat`、`read`、`write`、`pread64`、`pwrite64`、`readv`、`writev`、`lseek`、`close`、`dup`、`dup2`、`dup3`、`fcntl`、`fstat`、`stat`、`lstat`、`newfstatat`、`access`、`faccessat`、`chdir`、`getcwd`、`fchdir`、`mkdir`、`mkdirat`、`getdents64`、`fsync`、`fdatasync`、`flock`、`fadvise64`。

普通文件通过 VFS 契约打开和读写，路径解析支持相对路径以及 `/mp` 挂载点。标准流 0、1、2 不落到 VFS：`read(0)` 返回 0，写 1 或 2 走 `Serial::_Write`，关闭它们直接返回成功。目录描述符用 `ext4_dir_open` 校验，枚举用 `ext4_dir_entry_next`，目录项位置写在文件描述符状态里，小缓冲多次 `getdents64` 不会每次从头返回。

`stat` 系列填充 144 字节的 Linux x86_64 布局；目录项类型从 ext4 的目录项类型字段翻译成 Linux 的 4、8、10。

### 内存

`mmap`、`munmap`、`mprotect`、`brk`、`msync`、`mincore`、`madvise`。

`mmap` 只接受匿名私有映射，用 `VMM::Alloc` 分配物理页并登记 VMA。`MAP_FIXED` 返回 `-ENOSYS`。`munmap` 复刻内核已有的拆区逻辑。`mprotect` 只检查 VMA 是否存在，不改页表权限。`brk` 第一次调用分配 256 页也就是 1 MiB 的堆场，之后在区间内调整。

### 进程、身份和调度

进程身份类调用（`getpid`、`gettid`、`getppid`、`getuid`、`geteuid`、`getgid`、`getegid`、`getpgrp`、`getpgid`、`getsid`、`setpgid`、`setsid`、`setuid`、`setgid`、`setreuid`、`setregid`、`setresuid`、`setresgid`、`getresuid`、`getresgid`、`getgroups`、`setgroups`、`setfsuid`、`setfsgid`）在 Skyline 上没有多用户模型，统一返回 0 或空组。

`fork` 和 `vfork` 走内核已有的暂停、`Schedule::ForkProcess`、`Schedule::ForkThread`、恢复这一套流程；`exit` 和 `exit_group` 调用 `Schedule::Exit`；`wait4` 消费 `Schedule::ConsumeChildExitEvent` 的退出事件。`kill`、`tgkill`、`tkill` 只处理发给自己进程的请求。`pause`、`alarm`、`getitimer` 做成可返回的简化实现。

调度相关调用（`sched_yield`、`sched_getaffinity`、`sched_setaffinity`、`sched_getparam`、`sched_setparam`、`sched_getscheduler`、`sched_setscheduler`、`sched_get_priority_max`、`sched_get_priority_min`、`sched_rr_get_interval`）以及 `getrlimit`、`setrlimit`、`prlimit64`、`prctl`、`set_tid_address`、`set_robust_list`、`sigaltstack`、`rt_sigaction`、`rt_sigprocmask`、`rt_sigpending`、`personality`、`setpriority`、`getpriority`、`umask`、`futex` 均有分支。其中大部分是简化语义：`futex` 用用户内存轮询和超时，不建立内核等待队列；`sched_setaffinity` 和一系列的 `set*` 调用只做参数校验或返回成功。

`arch_prctl` 是其中稍实在的一项：`ARCH_SET_FS` 同时写 MSR 和线程的 `fs` 字段，`ARCH_GET_FS` 把当前基址复制回用户态。

### 时间、随机数与系统信息

`clock_gettime`、`clock_getres`、`clock_nanosleep`、`nanosleep`、`gettimeofday`、`times`、`sysinfo`、`getrusage`、`uname`、`getrandom`、`getcpu`。

单调时钟来自 `kernel.time.v1`，实时秒数来自 `kernel.rtc.v1`；`uname` 返回的系统名是 `Skyline`，机器名是 `x86_64`；`getrandom` 调用 `KmodSeatRandomFill` 再复制到用户态。

## 做不到的部分

这些调用目前明确返回 `-ENOSYS`：`statx`、`openat2`、`io_uring_setup`、`execve`、`clone`、`socket`、`pipe`、`pipe2`、`mremap`、`unlink`、`unlinkat`、`rmdir`、`rename`、`renameat`、`renameat2`、`link`、`linkat`、`symlink`、`readlink`、`truncate`、`ftruncate`。`ioctl` 返回 `-ENOTTY`。

所以这套兼容层能跑通静态链接、只依赖基础文件、内存、时间和进程调用的探测程序，但还不足以直接运行常见的动态链接 Linux 用户态，也不能把 glibc 整个搬上来。`/mp` 之外的挂载点、设备文件、终端和管道都不在覆盖范围内。

另外有两个实现细节需要提前知道：

- `dup` 复制目录描述符时复制当前位置，不共享游标；普通文件描述符共享同一个 VFS 句柄，最后一个引用关闭时才真正关闭 VFS 文件。
- 每个进程最多 16 个状态槽，每个进程最多 32 个文件描述符，路径上限 256 字节；状态按需创建，进程退出后没有额外回收回调。

## 构建与验证

SSFL 自己的 `Makefile` 用主仓库的 `gdef.mk` 和内核头文件，编译选项与内核模块一致：`-fno-pic -fno-pie -mcmodel=large -mno-red-zone -mno-sse -mno-sse2 -fno-stack-protector -fno-exceptions -fno-rtti -ffreestanding -nostdinc`。在 WSL 里执行：

```sh
cd SSFL
make
make check
```

产出 `../kernel/bin-x86_64/modules/ssfl_linux.ko`。重定位白名单只放行 `R_X86_64_64`、`R_X86_64_PC32`、`R_X86_64_PLT32`、`R_X86_64_32`、`R_X86_64_32S`。

用户态探针在 `SSFL/tests/ssfl_probe.c`，不依赖 libc，用固定系统调用 24 打串口日志、用固定系统调用 9 退出。编译时加 `-mgeneral-regs-only -mstackrealign`，避免编译器生成对齐的 SSE 存储指令而内核给的用户栈入口只保证 8 字节对齐。编译后把探针替换到临时磁盘的 `/hw.elf`，用 QEMU 启动，串口日志实测结果：

```text
[kmod] pool: + kernel.ssfl.linux@1.0.0 (479400 bytes, tier=2, flags=0x1, caps=0x885, trusted)
[kmod] syscall bind: kernel.ssfl.linux (builtin) -> 240 dynamic, 0 builtin fixed, 0 fixed override
[ssfl] kernel.ssfl.linux ready: direct_slots=239 gateway=511 implemented=115
[kmod] boot load: 44 requested, 44 ready, 0 failed
[ssfl] PROBE_SUMMARY passed=34
[ssfl] PROBE_FAILED=0
[ssfl] PROBE_PASS
```

探针覆盖：

- 511 网关的低号 `getpid`、`uname`、`gettimeofday`、`mmap` 等，以及直连槽的 `gettid`、`openat`、`getdents64`、`arch_prctl`、`getrandom` 等；
- `arch_prctl` 读写 FS 基址并恢复；
- 匿名映射、`mprotect`、`munmap`、`brk` 扩堆；
- 打开 `/mp/README.md` 读、`lseek`、`fstat`、关闭；新建 `/mp/ssfl_probe.txt` 写入、回读、查大小；
- 打开 `/mp` 枚举目录，再用 64 字节小缓冲连续读取直到返回 0，确认目录位置跨调用保持；
- `chdir("/mp")`、`getcwd`、`mkdir` 后 `stat` 目录类型；
- `set_tid_address`、`prctl`、`set_robust_list`、`nanosleep`、`getrlimit`、`futex` 值不匹配返回 `-EAGAIN` 与唤醒返回 0、`getcpu`、`umask`、`dup` / `dup2` / `fcntl`、`writev` 写标准输出。

探针运行日志里 `Yield under spinlock` 出现 0 次，`STALL WATCHDOG` 出现 0 次；不带探针的桌面启动也通过了 `res/scripts/test/qemu_smoke.sh`，启动模块数显示为 44。主仓库的 `qemu_smoke.sh` 把模块数断言改成同时接受 43 和 44，CI 没有 SSFL 目录时仍检查 43。

## 许可

SSFL 使用 MIT 许可，源码文件头带 `SPDX-License-Identifier: MIT`。它和主仓库内核代码的 GPL 加链接例外是两套授权，模块加载依赖的是主仓库为内核模块准备的导出与链接例外。