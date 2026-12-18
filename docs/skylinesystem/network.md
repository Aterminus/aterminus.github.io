<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 网络栈：e1000 82574L 与 lwIP 移植

## 组成

| 组件 | 位置 | 是什么 |
|---|---|---|
| e1000 驱动 | `kernel/modules/common/drivers/net/e1000.cpp` + `kernel/include/drivers/net/e1000.h` | 82574L/82540EM 兼容子集：探测、复位、从 EEPROM 读 MAC、256 项 RX/TX 环、IRQ 加轮询 |
| lwIP 胶水 | `kernel/modules/common/drivers/net/e1000_lwip.cpp` | 零拷贝实验开关、拷贝式生产路径、DHCP、ping 统计、多核 TX 洪泛 |
| lwIP 本体 | `kernel/modules/common/net/**`（随树内置） | `NO_SYS=1`，轮询模式 |
| 移植配置 | `kernel/include/lwip/lwipopts.h` + `cc.h` | 见下面的移植修复 |
| 启动接线 | `init.cpp` 的 `NetStackInit`（调度器装好之后跑） | e1000 在 PCI 枚举阶段探测 |

## 证据

下面这些在 `serial.log` 里都能看到：

- DHCP：`[lwip] DHCP success: 10.0.2.15`，外加掩码和网关。
- ping 全路径：`[lwip][ping] reply from 10.0.2.2`，连续应答，累计几百条。
- 多核 TX：三个核洪泛 2.2-2.7k 帧/秒，`tx_full=0 loss=0 errors=0`。
- 每 5 分钟一次的 RTT 分位：min/P50/P90/P99/max 加丢包计数，在专门的 ping 统计模式里打。
- 长跑：多次干净的 10-55 分钟浸泡，零断言零异常。2 小时那次记在 goal-status.md。
- 故障注入：往最前面 5 个 RX 帧里注 OOM，记一次丢包计数，然后自愈。

## 吞吐快照

QEMU TCG，guest 虚拟时间；墙上时钟大约快 3 倍。

| 轮次 | 场景 | 结果 |
|---|---|---|
| 1 | 30 分钟浸泡 | tx=1,169,054 帧 / 74.8MB，持续 2815/s；loss=0 errors=0 full=0；连续 144 次 ping |
| 2 | 5 分钟采样 | tx=199,935 帧 / 12.8MB，从 2441→2510/s 爬升后走平；loss=0 errors=0 full=0 |

各轮速率都落在 2400-2800 帧/秒这条带里，这是 TCG 的抖动，全程无丢包、无环满。要更细的 RTT 数字就用 ping 统计模式，每 5 分钟打一次分位。

## 移植修复

1. `lwipopts`：软件校验和（去掉 STM32 的 `CHECKSUM_BY_HARDWARE` 定义）、16B 对齐、pbuf 池大小、`LWIP_DHCP_DOES_ACD_CHECK=0`（不然 slirp 的 ARP 代理会被当成地址冲突）。
2. `cc.h`：`LWIP_PLATFORM_DIAG` 把变参直接透传。原来的实现把所有参数经一个 assert 的 `%s` 转发，参数全丢了。
3. `sys_now`：从 RTC 日期编码换成 PIT 单调毫秒。跨午夜会把超时算乱。
4. 网络线程栈经 `NewKernelThreadEx` 给到 32KB。默认 16KB 在 lwIP 的深路径加 DHCP 处理上会溢出，线程静默死掉——有一阵子这被误判成好几个不同的竞态。
5. 驱动内 DMA 缓冲：BSS 里的静态缓冲过不了 `GetPhysics`，改成 `VMM::Alloc` 一页再加页内偏移。
6. 零拷贝的黑历史：索引靠地址差反推（独立页之间不连续）、pbuf 二次释放、探测时 `PIT::Sleep` 卡死。都修完了，剩下的写在 [dpdk-lite.md](dpdk-lite.md)。

## 边界

- RX 校验和验证是关的（见 `lwipopts.h` 里的注释）。TX 校验和全开；RX 验证那条路会把 slirp 本来合法的帧丢掉，打开之前得对着这个 lwIP 版本再核一遍。
- 零拷贝是实验性的，`NET_ZEROCOPY=0`。生产走拷贝路径，验证过是稳定的。
- IRQ 模式现在已经启用：`e1000.cpp` 把 INTx 线经 IOAPIC 重映射接上，收包由中断驱动。旧文档里「未启用、只轮询」的说法已经过时。MSI-X 多队列卡在还要核对 82574 数据手册。
- IPv6 和 TCP 还没有真实流量测试。默认移植配置把两者都编进去了。
- 这里所有速率和延迟数字都是 QEMU TCG guest 虚拟时间，墙上时钟大约快 3 倍。

## 相关

- DPDK-lite 设计与零拷贝审计：[dpdk-lite.md](dpdk-lite.md)
- 目标台账与剩余债务：[goal-status.md](goal-status.md)
- 回归门禁：`tests/net_smoke.ps1`（QEMU 冒烟）