<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 内存子系统

源码：`kernel/src/arch/x86_64/vmm/`（`vmm.cpp`、`vma.cpp`、`ua.cpp`），`kernel/src/mem/`（`pmm.cpp`、`heap.cpp`、`new.cpp`）。

## 1. 分层

```text
用户态 mmap / munmap  ← syscall 14/15
        ↓
VMA 管理（vma.cpp）         区域抽象、缺页处理、扩展/切分
        ↓
VMM 页表（vmm.cpp）         四级页表（PML4→PDPT→PD→PT）、大页映射
        ↓
PMM（pmm.cpp）              物理页框分配（分片位图锁 + per-CPU 缓存）
        ↓
SLUB / SLAB（mem/heap）    小对象内核堆 kmalloc(16..1024B)
```

## 2. VMM：四级分页与大页

- `CONFIG_VMM_5LVL_MAP = 0`，跑的配置是四级分页；五级路径被编掉了。有个 bug 值得记：`IsPM5LVL` 的极性一度写反，导致用户地址上界用的是五级常量。现在两处都用四级上界。
- 1 GB 和 2 MB 大页能分配、能映射。
- 写时复制：fork 和共享映射把 PTE 标成只读并置 COW 位，第一次写触发缺页，换一张新页。粒度是个坑：2 MB 大页缺页时整页复制，不拆成 4 KB；只有 1 GB 页会拆，拆到 2 MB。没有拆分后再合并，以前某篇文档说有的。
- 进程地址空间和 `kernel_pagemap` 是分开的；每个进程的 PML4 都复制内核高半区表项。
- `VMM::Alloc/EAlloc/Free` 是内核侧分配原语。`sys_munmap` 已经支持按长度部分释放一段 VMA。

## 3. TLB shootdown

源码：`kernel/src/arch/x86_64/vmm/vmm.cpp`（`LazyTLB` 命名空间）、`kernel/include/arch/x86_64/vmm/vmm.h`（`pagemap_t`）、`kernel/include/arch/x86_64/smp/smp.h`（`cpu_t` 的 `last_pm`/`last_tlb_gen`）。向量：`SCHED_VEC=48`、`TLB_FLUSH_VEC=49`（`SCHED_VEC + 1`）。

### 3.1 批量上下文

- per-CPU 批量上下文在 `g_tlb_batch[MAX_CPU]`。同一个临界区里的失效会攒起来，提交时每个目标 CPU 只收一条 IPI。
- 批量溢出时降级成一次整 pm 失效（type 2），不是逐页回退。早先的文档写反了。
- 每条 shootdown 请求带发起方 CPU 编号，远端服务完显式 `DoAck` 递减本核 `shootdown_acks`，等待方等的是显式 ACK 而不是看队列是否排空；另有 `shootdown_ack_mask` 记未应答核位图。ACK 计数是饱和递减（只在 >0 时 CAS 减），迟到 ACK 变成无害空操作，不会把计数减成负数让下一轮白等。

### 3.2 代际与 lazy flush-on-attach（PCID）

`pagemap_t` 新增 `tlb_gen`（TLB 失效代际），`cpu_t` 末尾追加 `last_pm` / `last_tlb_gen` 两条本核私有记录（只在本核 `OnAttach` 读写，与 `pagemap` 当前在跑的 pm 不同）：

- 任何可能让远端/非本核条目陈旧的改动（整 pm 失效、COW 只读化、批量释放）之后，`BumpGen(pm)` 把 `tlb_gen` 原子加 1；新 pagemap 创建时 `tlb_gen = 0`。
- `OnAttach(pm)`：本核上次挂到的 pm 与当前不同，或本 pm 在本核离开期间代际被推进过，就先在本地把该 pcid 的整 pm 条目刷掉（`LocalFullFlush(pm)`）再跑；随后记下 `last_pm`/`last_tlb_gen`，并把本核写进 `cpus_with_tlb`。这样一个没在跑本 pm 的核即使没收到早退的远程失效，重新挂回本 pm 前也不会命中陈旧条目。
- `OnDetach` 在无 PCID 路径下把本核从 `cpus_with_tlb` 清掉；PCID 路径下不清。

### 3.3 两级屏障：保守全量 vs active-only

屏障分两条路径，`vmm.h` 分别声明为 `ShootdownFence` / `ShootdownFenceActive`，实现是同一个 `Fence(pm, active_only)`：

- **保守路径 `ShootdownFence`（`active_only=false`）**：用于 `DestroyPM`——pm 自身页与页表要回收。对每个在线核都发整 pm 失效并等 ACK，返回时保证无远端仍持有指向本 pm 的陈旧条目。
- **active-only 路径 `ShootdownFenceActive`（`active_only=true`）**：用于页释放、COW 只读化等 pm 仍存活的路径。只对**当前正在跑本 pm 的核**（`t->pagemap == pm`）等 ACK；其他核照样下发整 pm 失效但 fire-and-forget，不计入等待。非 active 核即使晚到，陈旧条目由 3.2 的 OnAttach lazy flush 兜底；PCID 标签下，被释放的物理页交给别的 pm 也不会和本 pm 的旧条目撞车。
- 批量提交（`BatchCommit`）里的逐条 inval 与批量溢出整 pm 失效，同样只对 active 核等 ACK。这条路径避免了 TCG 争核下串行等一个忙核的 ACK——那是之前 100 ms 超时降级、桌面被拖慢的主因。

### 3.4 ACK 超时与降级

- `TLB_ACK_TIMEOUT_MS = 1000`、`TLB_ACK_MAX_SPINS = 10_000_000`（早先为 100 ms / 100 万次自旋）。判死阈值抬高到 1000 ms：active-only 屏障已把等待面压到真正跑本 pm 的核，忙但活着的核在 1 s 内基本都能回 ACK，不再每 100 ms 误判一次；真正挂死的对端仍由自旋上限兜底退出，不会无限期卡住本核。
- 等待期间开中断，每 5 ms 对仍未应答的核重发一次 IPI（防同向量屏蔽丢掉的唤醒）；判定超时前最后再 `DrainLocal` 一次本核队列，避免把刚到的 ACK 误判成丢失。
- 队满兜底（`PutLocked` 超时）：旧请求逐条 `DoAck` 销账，ACK 计数与诊断掩码位一并清掉，不残留诊断位；替换项是 type 3 全局 TLB 刷新，覆盖前面被丢弃的逐条 inval，不留陈旧 TLB。
- 超时后降级为 async：计数/掩码清零，打一条限流的 KERR（10 s 内最多一条，附累计与抑制条数）。这是记账层面的降级，失效动作本身已在 `DrainLocal` 执行完。

### 3.5 仍在的边界

- `cpus_with_tlb` 在 PCID 路径下只增不减，一次失效仍会广播给所有曾经跑过这个地址空间的内核；这是离「不制造 IPI 风暴」的理想还差的口气。
- active-only 屏障的正确性依赖 3.2 的代际 lazy flush 与 PCID 标签隔离；无 PCID 环境下的兜底语义以 `OnDetach`/位图清理为准。
- 阻塞等 ACK 的时钟口径用 `PIT::MonotonicMS()`（TSC 优先，不受 IF 影响），配套自旋计数下限；冻钟场景与 `WaitForThreadOffCpu` 之类退出路径的规矩见 [smp.md](smp.md) 第 7 节。

## 4. PMM：物理页

- 位图是分片的：每片管 2 GiB 窗口（`SHARD_PAGES`），各带自己的 L1/L2/L3 摘要字和锁，分配器轮询各片。旧文档里「一把全局 `pmm_lock` 串行化」的说法已经过时：`pmm_lock` 只在慢路径（能力/慢操作）里拿，不再串行化普通分配。更早的文档说的「CAS 无锁位图」也是错的，没有 CAS 位图。
- 每个 CPU 带一个小页缓存。单页请求命中缓存就不碰分片锁。大页（2MB/1GB）在分片锁下扫描自己的片。
- 释放路径对 per-CPU 缓存做了基本保护，初始化时内核/保留区排除是对的。

## 5. SLUB / SLAB 堆

启动顺序是死的：`PMM::Init() → VMM::Init() → SLAB::Init() → SLUB::InitKmalloc() → SLUB::SelfTest()`。自检失败打 `LastFailStage()` 并退回 SLAB。

- 尺寸类 16..1024B，per-CPU magazine，页内空闲链带 XOR cookie，CAS Treiber 空闲栈。
- `krealloc/kcalloc` 查溢出。SLUB 的 `Free` 能抓二次释放（`inuse==0`），经 `slab_fatal` 拒掉；SLAB 那边先有的同一个守卫。
- QSBR 不在这儿。延迟回收属于用户态分配器 `lib/stdc/allocator/allocator.c`；内核堆没有宽限期回收。以前的文档把它记到了别的子系统头上。

## 6. 热路径原语

`ablib/arch/x86_64/x86mem/` 提供多版本 `memcpy/memset/memmove/memcmp`（base、AVX、AVX2，启动时按 CPUID 选）。来自第三方 x86mem 库，出处写在文件头里。

## 7. VMA、缺页、用户拷贝

- `vma.cpp` 管 `[start, end)`、权限和红黑树索引。缺页派发到匿名页、文件页或 CoW。
- `ua.cpp`（`CopyToUser/CopyFromUser`）强制 `MM_USER` 检查和四级用户半区上界。在这之前，用户态能经 `0x800000000000+p` 别名读写任意物理内存。已修。
- CoW 页发生写缺页时看 COW 位：对一份 fork 出来的只读映射写入，就分配一张新页。

## 8. 安全状态

- NX/W^X：CPUID 允许时置 EFER.NXE。ELF 装载完成后按 `p_flags` 收紧段权限（不可写的去掉 W，不可执行的加 NX）。NXE 没开的时候 NX 位是保留位，置上会吃 #PF。
- KASLR 已实际启用：Release 内核用 GCC `-fPIE -fno-plt -mcmodel=large -pie` 构建，SkylineBoot 按 `R_X86_64_RELATIVE`、`R_X86_64_64`、`R_X86_64_GLOB_DAT` 重定位，并在 512 MiB 内核窗口里按 2 MiB 对齐随机选 slide（1 到 255 号槽位）。`make kaslr-check` 用来确认不残留 `R_X86_64_32/32S` 绝对重定位。
- SMEP 和 SMAP 开着。内核访问用户缓冲走 `ua.cpp` 的包装。
- `CR0.WP` 在早期启用，只读页对内核态写入同样触发缺页；CPUID 支持时开 `CR4.UMIP`，内核态不能执行普通用户页指令。