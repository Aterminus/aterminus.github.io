<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# GUI 栈与合成器

源码：`programs/desktop/`（`main.cpp`、`loader.cpp`、`synthesizer/window.cpp`）、`lib/graphic/`、`kernel/modules/common/drivers/framebuffer/`。

整个桌面跑在用户态。内核只交出一块 framebuffer、共享内存和 sysinfo，别的什么都不给。下面写的都是代码实际在做的事，包括缺陷。

## 1. 渲染模型（代码真正在做的）

`Compositor::StartWorkers()` 把屏幕切成**最多 3 条横带**：主线程渲染第 0 条，每条带一个工作线程（钉到另一个 CPU）渲染其余。工作线程数刻意封顶在 2：2026-10 试过 3 个 worker，4 vCPU 上把 DOOM 饿死了（`R_InitData +18.2s` 对 `+8.6s`），不过那一版用的是**自旋/yield 等待**。现在的 worker 也还不能 `Sleep`（见下），但两个 worker 至少能给客户端留一个核；同一负载（开关开始菜单，4 vCPU QEMU）实测合成耗时中位 10.1 ms，单线程 26.0 ms——2.6 倍。

- `Schedule::Sleep()` 现在在每个 CPU 上都能用：`Switch()` 从本核自己的 SCHED_VEC 推进该核的定时轮（`timer.cpp` 的 `TimerTickWheels()`），有睡着的线程时 idle 会重装 1 ms tick。修之前定时轮只由 BSP 的 PIT IRQ 推进，被偷到 AP 上的线程一睡不醒——当时的症状是指针冻住、点击还有反应。worker 现在仍靠自旋 → `sys_yield` 等（`comp_backoff`）；换成真正的 1 ms 睡眠是下一步（该去掉 idle 的 CPU 开销，又不动帧延迟）。
- 没有离屏后备缓冲。`back_ = screen_.BaseAddress`，合成直接写扫描输出缓冲。省下 4 MiB（64 MiB 目标需要），代价是能看到局部更新而不是原子换帧。
- 每个 worker 有自己的一行暂存，所以一条带按行合成，不用先清屏（清屏→合成闪一下的修法）。
- 屏障按条带、按代号：发布 `frame_seq_`，每个 worker 写 `worker_done_seq_[id] = seq`，主线程等每条带都到 `seq`。第 N−1 帧迟到的 ack 不再能冒充第 N 帧。`worker_busy_[id]` 告诉超时路径哪些带可以自己重渲染；worker 正在写的那条永不重渲染，桌面下一次改图层表之前也会（有上限地）等在途 worker 退出。
- `StartWorkers()` 用带符号转换检查启动结果：`sys_thread_launch` 返回 `uint64_t`，老的 `>= 0` 判定恒真，worker 启动失败也被当成成功（屏障接着去等一个不存在的线程）。
- 桌面二进制在 `disk.img:/desktop.elf` 里，不在 ISO 里：改完 `programs/desktop` 要跑 `make -C programs`（或 `make cm`）让镜像拿到新 ELF。之前指针冻住、点击还有反应，就是实验版 sleep-wait 构建留下的旧 `desktop.elf` 干的。

## 2. 遍历开销

- 两级动态链表：图层，以及图层里的窗口。
- 每个窗口每条带做一次裁剪测试；命中就整行 blit。
- 每帧开销是 O(条带 × 窗口)，不是旧文档说的 O(窗口数)。

## 3. 视觉效果

- SDF 抗锯齿圆角，8px。
- 方向性软阴影，二次衰减。
- 逐像素 ARGB source-over，连续不透明像素段退化成 `memcpy`。
- Win11/Fluent 外观：扁平深色标题栏，1px 浅色描边。
- 没有脏矩形比较：比较再 blit 的路径跟着后备缓冲一起删了。每轮合成都会重画自己的范围，旧说的「静止时零扫描输出写入」不再成立。

## 4. 光标

- 光标不是独立图层，也不在合成器之外直接写扫描输出。移动时重合成它盖住的两条 16 行带，底下像素从场景行恢复（见 `ComposeRangeToBack` 第 3 步）。
- 专门的的光标线程大约每 2 ms 采样一次指针，只重画这两条带；主循环把钳好的位置写进一个普通全局变量（`g_mouse_pos`，一次 64 位原子写），不让线程去读内核映射的鼠标页。同一进程两个线程时我们量到过：一个线程在同一虚地址上读到的鼠标状态全是 0，另一个线程却看到它在更新（跨 CPU 转换过期）；走共享全局变量彻底绕开。
- 这样鼠标移动不会触发整帧重合成，代价是每次移动画两条带。
- 旧的那个「先把新方块画上再恢复旧位置」的缺陷跟着这个方案一起没了。

## 5. 文字

- `lib/base/font/ttf.c` 基于 stb_truetype（第三方），带 LRU + 哈希的字形缓存、CJK 排版和按边界裁剪的 alpha 混合。
- 控制台输出由 flanterm 画的，也是第三方。

## 6. WM / 应用边界

- 窗口装饰归 WM；应用只画自己的客户区。
- 控制台窗口功能全套：拖动、最大化、最小化到任务栏还原、8 方向缩放、关闭按钮，关闭时经 `sys_kill` 回收整个客户端进程。
- 通用客户端（Notepad、DOOM、Settings、Installer）现在走同一条 WM 路径：命中测试、标题栏拖动、边缘缩放、最大化/最小化/关闭、点击置顶。
- 子进程退出是事件驱动的。内核在 `FinalizeProcExit`/`DeleteProc` 里把 `{pid, exit_code}` 推进父进程的子事件环，桌面每轮循环排空固定 syscall 31 `child_event`，立刻摘窗口。2 秒一次的 `sys_kill(pid,0)` 扫尾只留作环溢出时的兜底。
- z 序与焦点：叠放顺序就是合成器图层的 `z`。点窗口，或者从任务栏还原并置顶，会在同一帧里把它提到最上并装上键盘焦点。`wm_refocus()` 在焦点窗口被最小化或关闭时退到最上面的可见窗口，命中测试跳过隐藏窗口。
- 最小化保留最大化状态：通用客户端存 `pre_minimized_max`，控制台存 `wm_prior`，标题栏按钮和任务栏药丸两条路都管。还原时重新套上最大化几何并置顶。键盘兜底：`Ctrl+Alt+C` 聚焦控制台，`Ctrl+Alt+M` 切最大化，`Ctrl+Alt+H` 最小化焦点窗口。
- 以前说控制台客户端「是纯标准 C、任何宿主工具链都能原样编」是错的。它依赖树里的 libc：`-nostdlib`、树里的 `_start`、钉在 0x400000 的协议页。只能对着本项目的 libc 编。
- 客户端和合成器共享一块 surface，没有翻转也没有 fence，所以合成器可能采到客户端还在画的帧。
- `programs/desktop/loader.cpp` 把 ELF 装进新进程并挂到窗口上。