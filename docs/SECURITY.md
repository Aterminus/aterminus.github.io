<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 安全状态与漏洞上报

SkylineSystem 是个单用户的业余内核。现有的只是架构层面的加固，不是一层权限策略：没有 uid/gid，也没有文件权限位。发现问题请按本文末尾的流程来。

## 已有的机制

| 机制 | 位置 | 状态 |
|---|---|---|
| 内核/用户地址空间隔离 | VMM | 有 |
| SMEP / SMAP | `enable_smep_smap()` | 有 |
| NX（EFER.NXE） | CPUID 允许时打开 | 有 |
| 用户态 W^X | ELF 装载时按 `p_flags` 收紧 | 有 |
| KASLR | 内核按 `-fPIE/-pie` 构建，SkylineBoot 支持 ELF64 `ET_DYN` 相对重定位，但当前加载 slide 恒为 0，随机化未启用（`make kaslr-check` 只查 `R_X86_64_32/32S` 绝对重定位） | 未启用 |
| 用户指针校验 | `ua.cpp` 查 `MM_USER` 并卡住用户半区上界（早期 HHDM 别名穿透的洞已堵上） | 有 |
| syscall 入口校验 | 越界或未注册的槽返回 `-ENOSYS` | 有（第 9 轮审计） |
| 敏感操作的可信位 | kill/exec/跨进程 mmap 都要求 `IsTrusted` | 有 |
| 内核栈 | 默认 16KB，调用链深的地方用 32KB | 有（第 14 轮） |

### 2026-11 用户指针清查

`SmapGuard` 只负责切 AC 位让内核能碰用户页，它**不校验**这个地址到底是不是用户地址。此前好几个处理函数在 `SmapGuard` 里直接解引用调用方给的指针，等于任何进程都能借机读写任意内核地址。这一轮修掉的：

- `SYSCALL_TIME` / `gettimeofday` / `settimeofday` / `clock_gettime`（`kernel/modules/x86_64/syscall/time.cpp`）：所有拷贝都走 `VMM::UserAccess::CopyToUser/CopyFromUser`；原先那条死掉的 `pv & MM_READ & MM_WRITE` 检查和全零 usec 的 `gettimeofday` 一起换成了真正的 timeval/timespec 构造。
- `SYSCALL_KMOD_INFO`（29，`kernel/src/arch/x86_64/kmod/syscall_registry.cpp`）：模块表快照改用 `CopyToUser`；缓冲区不可写时返回 `-EFAULT`，不再往裸指针上写。
- `SYSCALL_GETRANDOM`（`kernel/modules/x86_64/syscall/random.cpp`）：每次按 256 字节的内核缓冲填好再拷出去；单次请求超过 16 MiB 返回 `-EINVAL`。

ELF 装载器也补了一处：重定位和符号如果指向布局扫描时被跳过的节（`SHT_NOTE`、工具链元数据），这些节的 `sec_off == 0`，原来的越界检查会退化成攻击者可控的 `sh_size`，写出镜像边界。回归用例在 `tests/kmod` 的 `reloc target SHT_NOTE`。还没堵上的口子见下面「已知风险」（模块代码仍然跑在 ring 0，模块镜像也不做 W^X）。

`CopyFromUser` 现在和 `CopyToUser` 一样按 `vma_lock -> pt_lock` 加锁，堵住了调用方检查与拷贝之间页表的 TOCTOU。页错误诊断路径改走 `CopyFromUserNoLock`，因为它可能已经在持这两把锁的上下文里跑。

同轮还有两处中断/返回路径加固：

- `syscall_handler` 在派发前拒绝落在用户半区之外的 RCX。`sysret` 会把那个值装进 RIP 并在 CPL0 吃一个 #GP（直接 hcf）；这种非规范地址只可能来自用户程序，所以直接终止该进程。
- `#DF`(8) / `NMI`(2) / `#MC`(18) 改用 TSS 里早就分配好的 per-CPU IST1 栈。内核栈被写坏引发的 double fault，现在能在干净栈上进 C 处理函数，不再一路 triple fault。

## 边界

下面这些是设计决定，不是等着修的 bug。

- 没有 uid/gid，没有权限位，没有 chmod/access。单用户系统，敏感操作靠每进程一个可信位来拦。
- 用户态 ASLR 内核这边是支持的：ELF 装载器会处理 ET_DYN 的 load bias，只是树里的程序都按静态基址链接，没开而已。本文旧版写过「不支持用户态 ASLR」，那是错的（P3-79 措辞更正）。
- 没有安全模块，也没有自己的 CVE 编号。内置的 lwIP/lwext4/FatFs 的 CVE 只能手工跟，见下面的观察清单。

## 已知风险

1. `_vsnprintf` 的加固没做完。`%s` 的 NULL 保护有了；之前调 lwIP 多模块输出时看到的崩溃，后来查明是线程栈的问题（第 14 轮修掉）。又长又嵌套的格式串还没穷尽覆盖。
2. 零拷贝接收是实验性的，默认 `NET_ZEROCOPY=0`，见 [dpdk-lite.md](skylinesystem/dpdk-lite.md)。
3. `sched_bench` 只在模型上跑过，没对着真内核跑。
4. 内置组件的版本没有钉到上游 tag，安全公告没法机械比对。
5. 模块镜像被装进普通内核堆（`kmod_alloc`），映射成 RWX：`.ko` 的 text/rodata/data 没有分节页保护，模块代码也没有 W^X。能加载模块的人就能写自己的代码、写内核的可写数据——这跟 Linux 内核模块是同一级信任，谈不上沙箱。
6. `KdllResolve(name, sym)` 返回裸地址，不 pin 住 provider。只有调用方同时持有该模块的 `KMOD_INJ_PIN`（或者一条消费者 import 边）时才安全；否则一次卸载/热替换就能把指针背后的代码释放掉。

## 漏洞上报

1. 建一个标题以 `[SECURITY]` 开头的 issue，附复现步骤、用到的 QEMU 参数和串口日志。
2. 如果问题出在上游（lwIP/lwext4/FatFs），转给上游，并在 issue 里记下引用。
3. 修复合并后，更新本文件和 [stability-audit.md](skylinesystem/stability-audit.md)。

## 上游 CVE 观察清单（C6，第 15 轮）

在做出自动化之前，每季度人工过一遍：拿下面的版本逐条对 NVD 公告。以后真要做自动化，方向是一个 GitHub Action 拉 NVD 的 `cpeMatch`，和这里钉的版本比较，命中就开 issue。

| 组件 | 内置位置 | 钉住的版本 | 最近检查 | 待办 |
|---|---|---|---|---|
| lwIP | `kernel/src/net` | 随树内置，未记录上游 tag | 第 15 轮 | 补记上游 tag |
| lwext4 | `kernel/modules/common/fs/lwext4` | 随树内置 | 第 15 轮 | 补记上游 tag |
| FatFs | `kernel/modules/common/fs/fatfs` | 随树内置 | 第 15 轮 | 补记上游 tag |
| mpaland/printf | `lib/stdc/outfb/printf.c` | 上游 MIT 版本 | 第 15 轮 | 跟进上游修复 |
| x86mem | `ablib/arch/x86_64/x86mem` | 本仓库自写（MIT） | — | 无 |