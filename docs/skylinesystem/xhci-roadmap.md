<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# xHCI 枚举深度（审计 C12）

审计条目 C12 指的是 xHCI 的枚举深度——集线器、HID 描述符、EP0 最大包长。这条以前只是一份路线图，没有文档，这篇补上。

## 已经做了的

- 控制器初始化、MSI-X、命令环、事件环。
- EP0 控制传输走同步路径；IRQ 上下文里阻塞的问题已修。
- 端口复位/使能、设备地址分配（`PORTSC` 的 W1C 处理修过）。
- 单设备枚举，在 QEMU xHCI 上验证过。

## 缺口（按优先级）

| # | 缺口 | 影响 | 备注 |
|---|---|---|---|
| 1 | 集线器遍历：不扫外部 hub 的下游端口 | 真机上的多级 USB 拓扑用不了 | 需要 hub 类请求和下游端口枚举 |
| 2 | 读 HID Report Descriptor | `hid.cpp` 按启发式剥 report ID（B7 已经用 `bInterfaceProtocol` 收窄过） | 读了描述符就能精确解析 |
| 3 | EP0 最大包长协商：没按设备描述符调整 | 低速/全速设备 EP0 用 8 或 64 而不是 512 时传输出错 | Get Device Descriptor 之后按 `bMaxPacketSize0` 更新 |
| 4 | 同步/异步链式 SG TRB（B5 异步路径） | 跨页 DMA 出错 | 异步走 bounce buffer 或链式 TRB |
| 5 | 批量传输重试与流控、等时传输 | 音频和存储设备 | 新功能 |

## 动手之前

- 一台带真实 xHCI 控制器的机器。QEMU 只覆盖单设备路径。
- USB 2.0/3.x 规范里的 hub 类和描述符章节。

## 怎么验证

有硬件之后：在多级 hub 上挂混搭的键盘鼠标，跑枚举和热插拔回归。