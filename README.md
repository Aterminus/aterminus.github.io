<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

A Simple Computer Science Research Group

# SkylineSystem

SkylineSystem 是一个从零写起的 x86_64 操作系统：启动路径、调度器、虚拟内存、文件系统、网络栈、窗口合成器和应用都在同一棵树里。它不实现 POSIX/Linux ABI——接口按现代桌面系统的需要来设计，不从 Unix 继承。

有几条规则框住了整个设计：

- **先把一个架构做透，再开第二条通道。** x86_64 是已验证主线；aarch64 处于 bring-up 阶段，只落地了串口、探测与构建脚本，启动里程碑、SMP 和用户态还没验证。其他架构只留了构建参数。
- **机制在内核，策略在用户态。** 窗口装饰、合成策略和 shell 都在用户态。内核提供共享帧、线程和 sysinfo，到此为止。
- **核心小而固定，其余做成可加载组件。** 驱动、文件系统和其他子系统都编译成组件 `.ko`，打进 `modules.saf`，通过带契约检查的 manifest 加载。
- **用测量说话。** 把系统塞进 64 MiB 是一份带数字的优化账本；稳定性结论也都附带浸泡测试数据。

目前包含：自研的 SkylineBoot 引导器（BIOS + UEFI，原生 SBP v1 与 Multiboot1/2）、派生自 EEVDF 的调度器（带 PMU 进度反馈）、CPU 并行的窗口合成器、带桌面应用的安装器、PureDOOM 移植、DOS 虚拟机，以及 e1000 + lwIP 网络栈。

## 文档

文档放在 [`docs/`](docs/) 下，共 66 篇——架构笔记、设计台账、实测数据和调试报告，全部对着 `kernel/`、`boot/`、`tools/` 下的源码写，不从 changelog 抄。

- [项目总览](docs/skylinesystem/overview.md) —— 系统是什么、怎么编、怎么跑（原主仓库根 README）
- [文档索引](docs/README.md) —— 入口页，按子系统分组
- [完整文档地图](docs/skylinesystem/README.md) —— 每篇文档对应哪些源码
- [架构与启动流程](docs/skylinesystem/architecture.md) —— 想读内部实现，从这里开始
- [SkylineBoot 引导器](docs/skylinesystem/skylineboot.md) —— BIOS/UEFI 引导链路、SBP v1 协议与镜像布局
- [X11 / Wayland 协议兼容层](docs/skylinesystem/x11-wayland.md) —— 标准 AF_UNIX 套接字 + 真实协议子集经 skygui 通道挂上桌面
- [凭据（uid/gid）与文件权限](docs/skylinesystem/uid-gid-vperm.md) —— 进程身份镜像、UNIX 属主/属组权限矩阵，与 vperm 调用门禁的分工
- [CMake 构建入口与 menuconfig](docs/skylinesystem/build-cmake-menuconfig.md) —— 顶层构建目标、配置项与生成头文件链路
- [aarch64 bring-up 说明](docs/skylinesystem/aarch64.md) —— 第二条架构通道：已落地的串口/探测/构建脚本与未完成项
- [目标状态](docs/skylinesystem/goal-status.md) —— 目标、清单和还欠着的账

```text
docs/
├── README.md          入口页和索引
└── skylinesystem/     文档正文（全部中文，MIT）
```

正文一律用中文写；代码里的标识符、命令、路径、寄存器名保持原样，不然对不上源码。

这个仓库只承载文档，内核源码不在这里。