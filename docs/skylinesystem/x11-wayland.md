<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# X11 / Wayland 协议兼容层

源码：`SSFL/gui/x11/`（X11 服务端与客户端演示）、`SSFL/gui/wayland/`（Wayland 服务端与客户端演示）、`SSFL/module/ssfl_proc.cpp`（槽 402 工具入口与 `tool_id` 分派）、`programs/desktop/synthesizer/linux_gui.cpp`（桌面适配器）、`lib/include/graphic/skygui_abi.h`（冻结 ABI 头，只读）。

在自研 skygui 通道（见 [skygui-linux-apps.md](skygui-linux-apps.md)）之上，本层把两套真实图形协议接进桌面：X11 客户端与 Wayland 客户端分别通过标准 `AF_UNIX` 套接字、标准线协议与各自的服务端通信；服务端作为 eco=1 的 Linux 程序，经调用号 335 创建 skygui 窗口，把协议画面合成或镜像进窗口，desktop 无需感知 X11/Wayland，继续经原生桥槽 403 把它显示为普通桌面窗口并回送输入。客户端与服务端之间跑的是真实 X11 Core 协议 / Wayland wire 消息，不使用私有报文冒充标准协议。

## 总体架构与两侧分工

链路分三段，与 skygui 演示程序同构，只是把「客户端直连 335」换成「客户端先连本地协议服务端，服务端再连 335」：

- **协议客户端（eco=1）**：`x11_demo` 与 `wayland_demo` 按各自标准线协议握手、建窗、绘制并响应输入；连接失败时循环重试，容忍服务端后启动。客户端不直接调用 335。
- **协议服务端（eco=1）**：`x11_server` 监听 X11 套接字并完成 Core 协议握手，`wayland_server` 监听 Wayland 套接字并完成 display/registry/xdg/shm 握手；两者解析请求、把画面合成进 skygui 表面并提交，再从 skygui 事件轮询鼠标键盘，转换成对应协议事件回送客户端。
- **SSFL 桥与桌面适配器**：服务端经 335 拿到的内容表面由 SSFL 桥持有；desktop 经槽 403 的 ENUM 枚举窗口、把内容镜像进桌面装饰窗口，命中内容区的输入经桥送回。窗口装饰、合成、拖动、关闭全部复用现有桌面 WM。

套接字路径（标准名字，`sockaddr_un` 清零，`addrlen = 2 + strlen(path) + 1`）：

| 协议 | 路径 | 角色 |
|---|---|---|
| X11 | `/tmp/.X11-unix/X0` | 服务端 `bind`/`listen`，客户端 `connect` |
| Wayland | `/tmp/wayland-0` | 服务端 `bind`/`listen`，客户端 `connect` |

SSFL 的 `AF_UNIX` 是纯内核命名空间，不要求目录或文件真实存在；`bind` 之后 `listen`/`connect`/`accept` 已可用。

## 启动接线：槽 402 的 tool_id

原生槽 402 `ssfl_launch_tool_entry`（见 [ssfl-linux.md](ssfl-linux.md) 原生启动槽一节）在原有基础上扩展 `tool_id`。二进制均以静态 ELF 直接 `sys_load`，不套 `linux_ld.so`，`argv[0]` 为进程内路径，环境至少含 `LD_LIBRARY_PATH=/mp HOME=/mp PATH=/mp TMPDIR=/mp DISPLAY=:0 WAYLAND_DISPLAY=wayland-0 XDG_RUNTIME_DIR=/tmp`，返回子进程 pid 或负 errno；其余 `tool_id` 返回 `-EINVAL`。

| tool_id | 二进制 | 客体内路径 | 角色 |
|---|---|---|---|
| 0 | GCC 工具链 | — | 既有，不回归 |
| 1 | `linux_gui_demo` | `/mp/linuxgui_demo` | 既有 skygui 演示程序，不回归 |
| 2 | `x11_server` | `/mp/x11_server` | X11 服务端 |
| 3 | `wayland_server` | `/mp/wayland_server` | Wayland 服务端（合成器） |
| 4 | `x11_demo` | `/mp/x11_demo` | X11 客户端演示 |
| 5 | `wayland_demo` | `/mp/wayland_demo` | Wayland 客户端演示 |

desktop 开机在既有 `linuxgui_start_demo()` 之后自动拉起两套栈（2、3 先启动，4、5 后启动），客户端连接失败自行重试。桌面侧打点为 `[linuxgui] x11 stack launched server_pid=... demo_pid=...` 与 `[linuxgui] wayland stack launched ...`；既有 `[linuxgui] bridge ready`、窗口挂载与首帧日志保留不变。

## X11 协议子集（Core 协议，小端）

连接与握手：客户端发 12 字节 Setup 请求（首字节 `0x6C('l')`，主版本 11、次版本 0，认证协议名与数据长度均为 0）；服务端回 8 字节前缀（状态 1、主版本 11、次版本 0、附加长度按字计）加附加数据。固定字段按 X11 规范：发布号 1、资源 ID 基址 `0x02000000`、掩码 `0x001FFFFF`、vendor 字符串 `"Skyline"`、最大请求长度 65535 字、单格式；像素格式 depth 24、bpp 32、扫描行对齐 32 位；屏幕 560×360、root `0x00000020`、默认 colormap `0x00000021`、白底 `0xFFFFFF`、黑底 `0`、root 视觉 `0x00000022`（TrueColor，RGB 掩码 `0xFF0000`/`0xFF00`/`0xFF`，每通道 8 位，colormap 256 项）。客户端用 `0x02000000 | 序号` 分配窗口与 GC 资源 id。服务端预留 **4 个并发客户端槽位**（`MAX_X11_CLIENTS=4`）。

已实现 **35 个 Core 请求**（`handle_request()` 按 opcode 分发），覆盖窗口树、GC、绘制与查询族：`CreateWindow`、`ChangeWindowAttributes`、`GetWindowAttributes`、`DestroyWindow`、`DestroySubwindows`、`MapWindow`、`MapSubwindows`、`UnmapWindow`、`UnmapSubwindows`、`ConfigureWindow`、`GetGeometry`、`QueryTree`、`InternAtom`、`GetAtomName`、`ChangeProperty`、`QueryPointer`、`SetInputFocus`、`GetInputFocus`、`QueryKeymap`、`CreateGC`、`ChangeGC`、`CopyGC`、`FreeGC`、`ClearArea`、`CopyArea`、`PolyRectangle`、`PolyFillRectangle`、`PutImage`、`GetImage`、`QueryExtension`、`ListExtensions`、`ChangeKeyboardMapping`、`GetKeyboardMapping`、`ChangeKeyboardControl`、`GetKeyboardControl`。其中 `PutImage` 为 ZPixmap、depth 24、BGRX 小端、stride = 宽×4，按行裁剪复制并提交，支持分条多次提交；`PolyRectangle` 与 `PolyFillRectangle` 共用同一绘制处理器。未知 opcode 按请求长度跳过，不断连；长度小于 1 则断开连接。

服务端到客户端共 **12 类事件**（每个 32 字节，type 在首字节，序号小端在第 2、3 字节）：`KeyPress`(2)、`KeyRelease`(3)、`ButtonPress`(4)、`ButtonRelease`(5)、`MotionNotify`(6)、`FocusIn`(9)、`FocusOut`(10)、`Expose`(12)、`DestroyNotify`(17)、`UnmapNotify`(18)、`MapNotify`(19)、`PropertyNotify`(28)。鼠标按键映射左键 1、中键 2、右键 3，滚轮上 4、下 5；坐标为内容区局部像素。事件来源是服务端轮询 `skygui_poll()` 的 `SKYGUI_EV_*`。错误通道实现 **14 个错误码**（`Request`/`Value`/`Window`/`Pixmap`/`Atom`/`Cursor`/`Match`/`Drawable`/`Access`/`Alloc`/`GContext`/`IDChoice`/`Length`/`Implementation`）。

**MIT-SHM 扩展**：major opcode 经 `QueryExtension` 协商分配（128），minor 请求含 `Attach`、`Detach`、`PutImage`、`GetImage`、`QueryVersion`、`QueryImageFormat`；共享段经 SysV `shmget`/`shmat` 挂接，`SHM_RDONLY` 只读位支持。

## Wayland 协议子集（wire 协议，小端）

消息格式：`uint32 object_id` + `uint32 size_opcode`（`size` 含 8 字节头、4 字节对齐）；字符串为 `u32` 长度（含 NUL）加字节再补齐；数组同构；`new_id` 作为 `u32` 出现在参数中。

客户端连接后先 `wl_display.get_registry(new_id)` 加 `wl_display.sync(new_id)`。服务端预留 **4 个并发客户端槽位**（`WL_MAX_CLIENTS=4`），在 registry 上公告 7 个全局：`wl_compositor`（1）、`wl_shm`（2）、`wl_seat`（3，v7）、`wl_output`（4）、`wl_output`（5，双 output）、`xdg_wm_base`（6）、`zxdg_decoration_manager_v1`（7）；`sync` 回调对象上回 `wl_callback.done(serial)`。客户端经 `wl_registry.bind(name, 接口名, 版本, new_id)` 绑定全部全局。

已实现的接口与 opcode：

- `wl_compositor`：`create_surface`（0）、`create_region`（1，忽略）。
- `wl_shm`：`create_pool`（0，fd 经 `SCM_RIGHTS` 传递）；绑定后向该对象发 `format`（0 ARGB8888、1 XRGB8888）。`wl_shm_pool`：`create_buffer`（0）、`destroy`（1）、`resize`（2）；`wl_buffer`：`destroy`（0）、合成后 `release`（0）。
- `wl_surface`：`destroy`（0）、`attach`（1）、`damage`（2）、`frame`（3）、`set_opaque_region`（4）、`set_input_region`（5）、`commit`（6）、`set_buffer_transform`（7）、`set_buffer_scale`（8）、`damage_buffer`（9）。`commit` 时若已 attach 缓冲，按 shm 映射读像素（XRGB8888/ARGB8888，stride 可大于宽×4）复制到 skygui 窗口并提交；有 frame 回调则回 `wl_callback.done(serial)`，并向缓冲发 `release`。
- `xdg_wm_base`：`destroy`（0）、`create_positioner`（1）、`get_xdg_surface`（2）、`pong`（3）；可定时发 `ping(serial)`。
- `xdg_surface`：`destroy`（0）、`get_toplevel`（1）、`get_popup`（2）、`set_window_geometry`（3）、`ack_configure`（4）；事件 `configure(serial)`（0）。
- `xdg_toplevel`：`destroy`（0）、`set_parent`（1）、`set_title`（2）、`set_app_id`（3）、`show_window_menu`（4）、`move`（5）、`resize`（6）、`set_max_size`（7）、`set_min_size`（8）、`set_maximized`（9）、`unset_maximized`（10）、`set_fullscreen`（11）、`unset_fullscreen`（12）、`set_minimized`（13）；事件 `configure(width, height, states)`（0）、`close`（1）。标题在首次 commit 前记录（≤47 字节）。
- `wl_seat`（v7）：`get_pointer`（0）、`get_keyboard`（1）、`get_touch`（2）；绑定后发 `capabilities(caps)`（pointer=1、keyboard=2、touch=4）。
- `wl_pointer`（v1）：`set_cursor`（0，忽略）；事件 `enter`（0）、`leave`（1）、`motion`（2）、`button`（3）、`axis`（4）、`axis_source`（5）、`axis_discrete`（6）、`frame`（7）；垂直与水平两通道，含滚轮离散步长与事件源。定点坐标为 `int32 × 65536`；按钮码 `BTN_LEFT=0x110`、`BTN_RIGHT=0x111`、`BTN_MIDDLE=0x112`，状态 1/0。
- `wl_keyboard`（v1）：绑定后经 `SCM_RIGHTS` 下发一个 XKB 风格文本 memfd 作为 `keymap`（format=1）；事件 `key`（3）、`enter`（1）、`leave`（2）、`modifiers`（4，可选）；键码直接用 skygui 键码，客户端与文档按同一约定解释。
- `wl_touch`：事件 `down`、`up`、`motion`、`frame`、`cancel`，按触点 ID 跟踪多点触摸。
- `zxdg_decoration_manager_v1` / `zxdg_toplevel_decoration_v1`：`get_toplevel_decoration` 绑定后协商客户端侧/服务侧装饰，默认走服务端装饰。

### SCM_RIGHTS 与共享内存

Wayland 客户端 `wl_shm.create_pool` 用 `sendmsg` 携带 `cmsg_level=SOL_SOCKET=1`、`cmsg_type=SCM_RIGHTS=1` 的控制消息传递 memfd fd：内存文件经 `memfd_create(319, 名, 0)` 创建、`ftruncate(77)` 截断，`mmap` 取 `PROT_READ|PROT_WRITE=3`、`MAP_SHARED=1`。SSFL 在 `AF_UNIX` 流套接字上解析 `sendmsg` 控制消息中的 `SCM_RIGHTS`，把 fd 对应对象的新引用挂到对端套接字的待接收辅助数据队列；`recvmsg` 接收数据时把该对象安装为调用者（服务端）新 fd，并在回写的 `msghdr` 控制区填回合法 `cmsghdr`（`cmsg_len`、level 1、type 1、int fd）与 `msg_controllen`；对端无控制消息时保持 `msg_controllen=0`。同一 memfd 引用计数正确：fd 关闭或进程退出释放引用，不 double-free；服务端 mmap 新 fd 得到与客户端共享的同一物理页内容。

## 构建、打包与验证

- 构建：WSL 下 `sh SSFL/gui/build.sh protocols`（或 `make -C SSFL/gui`）。四个协议 ELF 与既有 `linux_gui_demo` 同口径：`-nostdlib -static -no-pie -ffreestanding`，入口 `_start`，raw syscall 直调，无动态依赖；头文件路径 `-I SSFL/gui -I lib/include`。
- 打包：`res/scripts/pack_linux_protocols.sh` 用 e2tools 增量把四个 ELF 写入 `disk.img` 根目录；源 ELF 缺失跳过，目标已存在先 `e2rm` 再 `e2cp`，拷贝后回读校验大小一致，重复运行幂等；支持 `--dry-run`、`--list`、`--img`。`make linux-protocols` 先构建 `SSFL/gui` 再打包；`programs/Makefile` 打包阶段同样调用该脚本，缺源时告警跳过。
- 冒烟：`res/scripts/test/linux_gui_protocol_smoke.ps1` 无头启动 ISO + 镜像，断言原 skygui 通道不回归、X11 与 Wayland 两套栈的服务端/客户端打点与首帧齐全，且无崩溃或 panic 关键字；`-HostOnly` 只跑宿主侧镜像条目、ABI 布局与打包 dry-run 检查，`-AllowPending` 把缺失打点按告警处理。
- 字节级协议测试在 `tests/x11_wayland/`，注册为 CTest 目标 `proto_golden`（纯 C 宿主可执行文件，include `tests/x11_wayland`），校验 X11 setup/`CreateWindow`/`PutImage`/`Expose`/`ButtonPress` 与 Wayland `get_registry`/`bind`/`create_pool` 含 `SCM_RIGHTS` 的消息布局及固定字段字节常量。WSL 下 `ctest -R proto_golden` 通过，输出 `proto golden: PASS (82 checks)`。
- **当前验证状态（2026-12-29）**：已测为宿主侧——四个协议 ELF 在 WSL GCC 下静态编译通过（`ET_EXEC`、无 `PT_INTERP`、无 `NEEDED`、UND 仅空），SSFL `make check`  reloc + 清单审计通过（374 入口），`proto_golden` 宿主字节级测试 82 项 PASS；默认构建链已把 `ssfl_gui` 挂到 `programs`/`iso` 依赖上，暂存阶段会先构建四协议 ELF 再打包。**访客内核内的 QEMU 实机回归尚未跑**：服务端/客户端在访客内核的建窗、首帧合成、事件回送与 SCM_RIGHTS fd 交付，以及 `linux_gui_protocol_smoke.ps1` 真机冒烟，需待主仓库 QEMU 镜像流程跑完后回填，本文不预先声称 QEMU PASS。

## 已知边界

- 这是协议子集兼容层，不是完整桌面环境：没有独立窗口管理器、合成器装饰或会话管理；窗口装饰、合成与关闭由 Skyline 原生 desktop WM 负责。
- X11 侧是 Core 协议子集 + MIT-SHM：预留 4 个并发客户端；除 MIT-SHM 外未实现其它 X 扩展；键盘不做完整 XKB 键位翻译，键码按两侧约定直传；无剪贴板/选择板完整协商、无光栅字体/多屏幕管线。
- Wayland 侧已支持多客户端、双 output、单 seat、触摸事件与 keymap memfd；未覆盖输入法协议、dmabuf 缓冲、EGL/OpenGL/Vulkan 硬件加速、多 seat 与配置持久化。
- 两服务端均经调用号 335 创建 skygui 窗口并合成/镜像内容，不跨进程共享纹理；shm 缓冲只在 Wayland 客户端与服务端之间经 `SCM_RIGHTS` 共享，X11 共享段走 SysV 共享内存。
- 客户端连接与 wire 消息均遵循真实 X11 / Wayland 规范；本层没有、也不提供私有协议伪装成标准协议的路径。
- SCM_RIGHTS 当前按单缓冲池建模，多 fd 批次、数据报辅助数据与多客户端并发竞争路径未在访客内核压测；memfd 收缩不回收已分配物理帧，OOM 回滚路径未压测。
- 历史观察：早期 X11 客户端按 24 条半宽细粒度 `PutImage` 上传整窗时，长驻冒烟曾出现一次瞬态 `STALL WATCHDOG`（CPU 0 约 3 秒未调度，系统随后继续输出桌面日志）；改为整宽四条上传后未再复现。该观察来自此前一轮 QEMU 冒烟，本轮访客内核实机回归尚未重跑，长期满载压测仍列为待跟踪边界。
