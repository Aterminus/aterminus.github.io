<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# Linux 图形程序桌面窗口（skygui）

源码：`lib/include/graphic/skygui_abi.h`（冻结 ABI 头）、`SSFL/module/ssfl_gui.cpp`（eco=1 桥接与原生桥导出）、`programs/desktop/synthesizer/linux_gui.cpp`（桌面适配器）、`SSFL/gui/`（纯 C 客户端 SDK 与演示程序）。

skygui 是 v1 自研的 Linux 图形协议，不是 X11 或 Wayland 的移植。它让运行在 eco=1（SSFL Linux 兼容行，见 [ssfl-linux.md](ssfl-linux.md)）里的程序，以普通桌面窗口的形式出现在 Skyline 原生 desktop（eco=0）上：Linux 程序创建窗口、绘制 ARGB8888 内容、接收鼠标和键盘事件；窗口装饰（标题栏、按钮、圆角阴影）、合成、拖动、缩放、最小化和关闭全部复用现有桌面 WM，Linux 侧只管自己的内容区。

## 架构与两侧分工

链路分三段，中间由 SSFL 桥接模块持有窗口对象：

- **Linux 客户端（eco=1）**：演示程序与后续 Linux 图形程序，经 Linux 行调用号 335 创建窗口、提交脏带、轮询事件、销毁窗口。内容表面由 SSFL 分配连续物理页并映射进调用者地址空间，像素格式 32 位 ARGB8888，小端 `0xAARRGGBB`，每行字节数 `pitch = width * 4`。
- **SSFL 桥接模块（`ssfl_gui.cpp`）**：全局持有在册窗口（上限 8 个），每窗口一条容量 64 的事件环（环满丢最旧），记录属主 pid、标题、宽高、pitch、物理页引用、提交序号与最近脏带；同时向 eco=0 导出原生桌面桥槽 403，供桌面枚举窗口、投递输入、请求关闭、强制回收和投递焦点事件。
- **桌面适配器（`linux_gui.cpp`）**：desktop 启动后经槽 402 的 `tool_id=1` 拉起演示程序；随后按节拍用槽 403 的 PING 探测桥就绪，ENUM 枚举在册窗口，为新窗口建立桌面自有阴影表面与窗口装饰，把 Linux 内容按脏带或整窗镜像进内容区；鼠标移动、按下、抬起、滚轮和键盘输入命中内容区时换算成局部坐标，经桥送回对应窗口。

窗口内容面是两侧共享的物理页，不走桌面协议页的鼠标槽：Linux 窗口的脏带判断依据是提交序号 `commit_seq`，而不是原生客户端那套 `CLIENT_READY`/`OUT_SEQ` 握手。

## 客户端协议：调用号 335

客户端 `syscall(335, op, a1, a2, a3, a4, a5)`，返回非负为成功，负数为 Linux 约定的负 errno。操作码：

| 操作码 | 语义 |
|---|---|
| `CREATE`（1） | `a1=宽(32..1024)`，`a2=高(32..768)`，`a3=` 窗口信息结构指针，`a4=` NUL 结尾标题指针（可为 0）。SSFL 分配并映射内容表面，填回 `surface_va/width/height/pitch/win_id/abi_version`，返回 0。 |
| `COMMIT`（2） | `a1=win_id`，`a2=脏带上沿 y0`，`a3=脏带下沿 y1`（不含）；`y0==y1==0` 表示整窗脏。SSFL 原子递增 `commit_seq` 并记录脏带，返回 0。 |
| `POLL`（3） | `a1=win_id`，`a2=` 事件结构指针；非阻塞弹出最旧事件，有事件写回并返回 1，无事件返回 0。 |
| `DESTROY`（4） | `a1=win_id`；回收窗口与映射，返回 0。 |

错误约定：未知操作码或窗口号返回 `-EINVAL`；尺寸非法、标题过长返回 `-EINVAL`；用户指针非法返回 `-EFAULT`；窗口已满返回 `-ENOMEM`/`-EMFILE`；非属主访问返回 `-EPERM`。

## 桌面桥协议：原生槽 403

仅 eco=0 受信桌面进程调用；`syscall(403, op, a1, a2, a3, ...)`。返回非负为成功数量或 0，负数为负 errno（非受信调用方返回 `-EPERM`，宿主测试桩返回 `-ENOSYS`）。操作码：

| 操作码 | 语义 |
|---|---|
| `ENUM`（0） | `a1=` 窗口描述数组指针，`a2=` 容量；返回写入条数。首次枚举到某窗口时，SSFL 把其内容页映射进调用方（desktop）地址空间并填 `surface_va`（映射失败填 0，下轮重试）；按窗口号升序。 |
| `INPUT`（1） | `a1=win_id`，`a2=` 事件结构指针；把事件压入该窗口事件环，环满丢最旧，返回 0。 |
| `CLOSE`（2） | `a1=win_id`；投递关闭事件，返回 0。 |
| `RELEASE`（3） | `a1=win_id`；强制回收窗口与映射（桌面发现属主已死后清理用），窗口不存在也返回 0。 |
| `FOCUS`（4） | `a1=win_id`，`a2=1/0`；投递焦点进入/离开事件，返回 0。 |
| `PING`（5） | `a1=` uint32 指针；写回就绪魔数 `0x53474C31`（`SGL1`），返回 0，用于探测桥是否就绪。 |

## 事件与按键

事件结构由类型、鼠标键位、局部坐标、滚轮档数、键码、修饰键和保留位组成。事件类型：无事件、鼠标移动、按下、抬起、滚轮、键盘按下、抬起、焦点进入、焦点离开、关闭。鼠标键位位图为左键、右键、中键；修饰键位图为 Shift、Ctrl、Alt。

可打印 ASCII 原样透传；方向键、回车、Esc、退格、Tab、Delete、Home、End 等功能键以 `0x100` 起的专用编码标识。坐标一律是内容区局部像素，原点在内容区左上角。

## 演示程序与运行方式

客户端 SDK 与演示程序在 `SSFL/gui/`：`skygui_client.c`/`skygui_client.h` 是纯 C、无 libc 依赖的 SDK（raw `syscall` 直调，绘制原语含填色、矩形、渐变、圆角填充、连线和 8×8 点阵文本，绘制自动并入脏带）；`linux_gui_demo.c` 是 560×360 演示窗口：渐变背景、标题栏、鼠标/滚轮/键盘状态面板、可点击按钮和随帧位移动画方块，收到关闭事件或 Esc 后销毁并退出。

编译口径与 SSFL 现有探针一致：`-nostdlib -static -no-pie -ffreestanding`，入口 `_start`，无动态依赖。产物 `linux_gui_demo` 由打包脚本增量写入 `disk.img` 根目录（客体内视图 `/mp/linuxgui_demo`），桌面经槽 402 `tool_id=1` 直接 `sys_load` 拉起（静态 ET_EXEC，不套 `linux_ld.so`），环境 `LD_LIBRARY_PATH=/mp HOME=/mp PATH=/mp TMPDIR=/mp`。在这套自研通道之上，X11 / Wayland 标准线协议子集另见 [x11-wayland.md](x11-wayland.md)。

打包与门禁：

- 打包脚本 `res/scripts/pack_linuxgui_demo.sh`：源 ELF 存在才增量入盘，缺失时跳过，干净检出不打断 programs 打包；目标已存在时先删再拷，避免 e2tools 覆盖刚新建文件时把 inode 截成 0 字节；拷贝后回读校验大小一致。`make linuxgui-demo` 可单独触发。
- 宿主 ABI 校验 `tests/skygui/abi_check.c`：编译期与运行期核对冻结头的结构体大小、字段偏移和协议常量，`make -C tests skygui-abi` 构建并运行。
- 串口冒烟 `res/scripts/test/linux_gui_smoke.ps1`：无头启动 ISO + 镜像，断言演示进程拉起、桥 PING 就绪、Linux 窗口挂载、客户端启动打点，且无崩溃或 panic 关键字。

## 限制与约定

- v1 只覆盖自研 skygui 协议：没有窗口管理协议之外的剪贴板、拖放、多显示器、输入法或高 DPI 缩放。
- 同时在册窗口上限 8 个；单窗口宽 32..1024、高 32..768；标题最长 47 字节加 NUL 结尾。
- 属主进程退出或被杀后，窗口由 SSFL 回收；桌面巡检到属主死亡后经 `RELEASE` 兜底清理。`fork`/`exec` 不继承窗口所有权，窗口归原属主。
- 内容表面为 ARGB8888 连续页，不做跨进程纹理共享；桌面侧按脏带镜像，整窗重绘时走整窗脏带提交。
- 演示程序是无 libc 的静态 ELF；后续 Linux 图形程序若需要动态链接，仍需测试盘上的 `/mp/linux_ld.so` 与基础运行库。
