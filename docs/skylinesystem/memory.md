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

- per-CPU 批量上下文在 `g_tlb_batch[MAX_CPU]`。同一个临界区里的失效会攒起来，提交时每个目标 CPU 只收一条 IPI。
- 批量溢出时降级成一次整页表刷，不是逐页回退。早先的文档写反了。
- `DestroyPM` 释放 pagemap 之前会等各远端的 shootdown 队列排空。这个等待是简版：自旋上限加日志。per-CPU 完成计数没做，所以窗口只是缩小，没有关上。
- PCID 路径下 `cpus_with_tlb` 只增不减，一次失效会广播给所有曾经跑过这个地址空间的内核。这就是离「不制造 IPI 风暴」的理想还差的口气。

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