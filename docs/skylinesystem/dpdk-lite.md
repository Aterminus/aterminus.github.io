<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# DPDK-lite 数据面（e1000e 82574L + lwIP）

想法是把 lwIP 的数据面往 DPDK 那套做法上推：轮询、每核数据结构、批处理、校验和卸载。它不是 DPDK 的复刻——没有用户态驱动框架，没有大页，没有 RSS 库——只挑在这个内核里讲得通的部分做。

## DPDK 有什么，这个内核到哪了

| DPDK 概念 | 这里的现状 | 差距 / 计划 |
|---|---|---|
| PMD 轮询驱动 | `E1000::PollRX()` 轮询收包；lwIP 线程每 5ms 来拉一次 | IRQ 模式已经接上（INTx 经 IOAPIC 重映射）；MSI-X 有计划 |
| 每核无锁数据结构 | RX FIFO 是单生产者单消费者（IRQ 到 lwIP 线程）；TX 环只归 lwIP 线程 | 每核 pbuf 池、每核 TX 队列（计划中） |
| rte_mempool（预分配池） | lwIP 的 `PBUF_POOL` 是 32×2048 的单一全局池 | 改成 per-CPU pbuf 池，见下 |
| Burst API | 一帧一帧来 | PollRX 批量出队、批量推进协议栈（计划中） |
| 零拷贝 | 没有：IRQ→FIFO 拷一次，FIFO→pbuf 再拷一次，两次拷贝 | 直接拿 RX 缓冲当 pbuf 池条目（计划中） |
| 校验和卸载 | 没有：两个方向都是软件校验和（TX 可以卸载，RX 验证是关的） | e1000e TX 上下文描述符卸载，先核对 82574 寄存器布局 |
| 多队列 + 每核 MSI-X | 没有：单 RX 队列（82574 支持 2+2） | MRQC/RXDCTL1 加 MSI-X 表（计划中，同样要核寄存器） |
| rte_ring | 普通环形 FIFO，单生产者下无锁 | 形状有了；多生产者要 CAS 版本 |

## 每核 pbuf 池（下一步）

```
per_cpu:
  pbuf_pool[MAX_CPU][PBUF_POOL_PER_CPU]     // 64×2048B per core = 128KB/core
  pbuf_free_head[MAX_CPU]                   // per-core free list, single consumer = this core
```

- 分配先从本核池里拿；空了再落回自旋锁保护下的全局池。
- 释放把对象还回本核池，DPDK 的路数：对象留在产出它的核上，跨核归还走慢路径。
- lwIP 改动点：`PBUF_POOL` 分配得走自定义的 `pbuf_alloc` 钩子。`LWIP_MEM_ALIGN` 和自定义 memp 没法整个换掉，要么给 `PBUF_POOL` 做自定义分配宏，要么重写 `pbuf_alloc` 里的 POOL 分支。

## 零拷贝接收（计划）

现在的路径：网卡 DMA → RX 缓冲页 → FIFO 拷贝 → pbuf 拷贝 → 协议栈。两次拷贝。

计划：让 RX 缓冲页就是 pbuf 池页，PollRX 把描述符缓冲直接挂成 `PBUF_REF`（引用外部内存的 pbuf）。协议栈消费完驱动收回描述符、重新挂 DMA。lwIP 这边要 `PBUF_REF` 加一个自定义回收回调（`pbuf_free_custom`）。

风险在背压：协议栈握着 pbuf 的时候描述符必须原地停着。82574 只有单队列，RX 的停顿预算就是 256 描述符 × 2048B = 512KB 缓冲深度，还能接受。

## 校验和卸载（计划）

e1000e 的 TX 路径：先发一个上下文描述符（cmd=0x04，带 IPCSS/IPCSO/TUCSS/TUCSO），再发带 IFCS 的数据描述符，硬件自己算 IP/TCP/UDP 校验和。lwIP 这边要 `CHECKSUM_GEN_IP/UDP/TCP=0`，加上 `NETIF_FLAG_..._CHECKSUM_OFFLOAD` 这组 netif 标志。

卡点：82574 上下文描述符的字段布局还得对数据手册核；QEMU 的 e1000e 模拟（e1000e_core.c 里的 tso/校验和路径）要真测。

## 多队列 + MSI-X（计划）

82574L 有 2 个 RX 和 2 个 TX 队列。RX 多队列要把 MRQC（0x5818）设成 RSS 或 VT 模式，开 RXDCTL[0/1]，配好队列 1 的环寄存器（RDBAL1，0x2900 那组），再弄一张每个队列一个向量、路由到不同核的 MSI-X 表。然后每个核跑自己的 PollRX 线程拉自己的队列，这才算真正的每核数据面。卡点和校验和卸载一样：先核寄存器布局，再测 QEMU 实际怎么模拟。

## 基线与目标

- 现在：轮询加两次拷贝，跑在 QEMU TCG 下——ping 往返是通的，吞吐还没压测过（TX 洪泛基线是下一步）。
- 目标路径是零拷贝 + 批处理 + 卸载，瞄着单核线速。TCG 下只有相对提升有意义；绝对数字得上 KVM 或真机。

## 零拷贝生命周期审计

对 `pbuf_alloced_custom(PBUF_RAW, len, PBUF_REF, &c->pc, data, len)` 逐段追了一遍所有权：

1. 入口。`ethernet_input` 对 REF pbuf 调 `pbuf_remove_header(14)`。REF pbuf 没有头部预留，慢路径新分配一个 PBUF_RAM 头，把原 REF 链在后面（各自引用计数 1）。链是完整的。
2. 消费。`ip_input` 等消费完释放链头；顺着链走会把 REF 释放，触发 `custom_free_function` → `kfree(container) + RecycleRx(idx)`。这里释放一次是对的——早先的二次释放已修。
3. 归还。RecycleRx 置 state=1，`rx_arm_advance` 把 RDT 往前挪。借出去的那个洞挡住推进。

还有一个没想通的现象：二次释放修掉之后，零拷贝路径仍然在第一次统计打印之后就没声了；同样配置的拷贝路径却稳在 10 分钟 21 ticks。已排除：二次释放、探测卡死、栈溢出、索引反推。

把源码逐行重读之后确定的事：

- `pbuf_alloced_custom`：PBUF_RAW 的层偏移是 0，所以 payload = data，对齐正确。`LWIP_PBUF_CUSTOM_DATA_INIT` 是空宏，预设的 `custom_free_function` 不会被覆盖。
- `ethernet_input` 的成功路径（L248）不释放 pbuf；派发目标 `ip_input`/`etharp` 会释放。所以「只在失败时释放」方向是对的，二次释放来自更早的双分支路径。
- raw pcb 契约：`recv` 返回 1 表示已消费，`ping_recv` 自己释放并返回 1。
- 剩下的嫌疑面很窄：DHCP 慢路径头链（PBUF_RAM 头加 REF 链）里的释放计数，或者和桌面进程负载时序相关的串口/线程交互。两个都得靠运行时追踪。

决定：生产默认留在验证过稳定的拷贝路径。零拷贝继续是实验性的（`NET_ZEROCOPY=0`），上面那份嫌疑清单就是后续要做的事。

## 已落地的部分

- 驱动计数：rx/tx 包数和字节数、丢包、描述符错误、环满、IRQ 次数。
- lwIP 线程每 10 秒打一次 rx/s 和 tx/s，长期趋势、泄漏和回退不用额外仪器就看得见。
- RTT 分位：每 5 分钟打一次 ping RTT 的 min/P50/P90/P99/max 加丢包计数。
- 零拷贝（显式传索引）：pbuf_custom 直接挂 DMA 缓冲、check-out/RecycleRx 状态机和借出洞的处理。路上踩了两个坑，都修了：索引靠地址差反推（页是各自分配的，不连续，每次都错）；16KB 内核线程栈扛不住 lwIP 深路径加 DHCP 帧处理，溢出后线程静默死掉——这一条被误诊成环上的竞态好一阵。网络线程现在要 `NewKernelThreadEx(..., 8)`。
- 停滞自诊断：30 秒没有 RX 帧就把整个环状态机打出来。