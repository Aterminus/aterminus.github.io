<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 启动与性能（2026-12 提速轮次实测台账）

- 对应提交：`7335f9ac` BIG CHANGE:SPEED、`f58733f6` fix(aarch64): keep Welcome milestone in boot quiet whitelist。
- 源码范围：`kernel/src/klib/kprintf.cpp`、`kernel/include/klib/kprintf.h`、`kernel/src/elf/elf_image.cpp`、`kernel/src/elf/elf_dyn.cpp`、`programs/desktop/loader.cpp`、`programs/desktop/main.cpp`。
- 测量环境：QEMU `-machine q35 -cpu max` 默认 TCG 软件模拟，`-snapshot` 只读挂载启动盘，带 `disk.img`；墙钟时间由宿主单调时钟读取，guest 打点由内核/用户态 TSC 计算。
- 口径提醒：`desktop_ready` 受宿主 CPU 调度、QEMU TCG 波动与后台桌面进程影响明显，下面的区间与中位数只作同口径对照，不作为单一性能结论；不同轮次的串口日志行数/字节数口径不同，不要横向混用。

## 1. 结论摘要

启动耗时从改前基线约 **24.8 s**（旧测范围 23.1–31.0 s，见 [历史基线](#5-历史基线)）压到本轮 **约 2.3 s**：最近实测宿主墙钟中位 `desktop_ready` **2.266 s**，总时长（QEMU 启动到 `desktop ready` 标记）中位 **2.288 s**；guest 内 `[perf] desktop ready` 打点落在 **745–880 ms**。启动预算门禁为 **≤5 s**，本轮实测余量充足。

提速由三块叠加构成：

1. **启动安静模式**：日志层门控 INFO/DEBUG 与噪声行，115200 轮询串口不再拖在启动关键路径上；
2. **只读 ELF 镜像缓存**：同一份执行镜像/共享库不再每次从块设备重读，命中后从内核堆克隆交付；
3. **并发加载与桌面 spawn 改造**：动态链接器可重入化、桌面客户端握手失败回滚，配合同轮 SMP/模块加载侧改动（见 [同轮改动导航](#6-同轮改动导航)）。

## 2. 本轮实测数据

| 指标 | 本轮最新实测 | 口径与说明 |
|---|---|---|
| 宿主墙钟 `desktop_ready` | 中位 **2.266 s** | 从 QEMU 启动到串口出现 `desktop ready` 标记的宿主单调时钟时间；TCG 下存在波动 |
| 宿主墙钟 total | 中位 **2.288 s** | 同上口径，取整段启动观测窗口结束时刻 |
| guest `[perf] desktop ready` | **745–880 ms** | 用户态 TSC 打点（`programs/desktop/main.cpp`，`boot_t0` 到首屏就绪），仅反映 guest 内部耗时，不含引导与 TCG 调度抖动 |
| 串口日志量 | **108 行 / 5.7 KB** | 本轮安静模式下的完整串口转储口径；历史值见 [历史基线](#5-历史基线) |
| 启动预算 | ≤5 s | 门禁上限；本轮墙钟中位 2.288 s，未触限 |

> guest 打点与宿主墙钟是两套时钟：前者是虚拟机内部 TSC 折算毫秒，后者是宿主墙上秒数，两者差值即 TCG 模拟开销与宿主调度抖动，不能互相替代。

## 3. 启动安静模式

### 3.1 开关与访问器

源码：`kernel/src/klib/kprintf.cpp`、`kernel/include/klib/kprintf.h`。

- `g_log_boot_quiet` 为 `volatile int`，**默认 1**（启动期默认安静）；
- `klog_set_quiet(int quiet)`：原子存储切换安静状态；
- `klog_quiet_active(void)`：原子读取当前是否处于安静期。

过滤只作用于串口 flush 路径；`snprintf`/`sprintf` 写内存的路径不受影响。`klog_set_quiet(0)` 接口留给后续阶段/模块放开安静状态（当前 HEAD 源码中未见调用点，启动全程保持默认安静）；宿主测试桩在 `tests/common/kernel_shim.cpp` 提供同名桩定义。

### 3.2 行级判定 `klog_line_allowed()`

安静期内逐行判定，顺序为：

1. **白名单子串放行**：命中 `klog_keep_sub[]` 任一子串的门禁/错误/警告/致命行，安静期也原样出现在串口；
2. **INFO / DEBUG 标签抑制**：带青色 INFO 或紫色 DEBUG 标签的行，安静期丢弃（白名单已在第 1 步放行）；
3. **噪声标签抑制**：跳过 ANSI 转义序列与前导空白后，行首匹配 `klog_noise_tag[]` 的裸标签行丢弃；
4. **噪声正文抑制**：命中 `klog_noise_body[]` 任一正文子串的行丢弃；该判定先于绿色 `[ OK ]` 白名单，以便把走绿色宏的进程生成通知（`LOAD ELF` / `LOADED PID` 等）一并压掉；
5. **绿色 `[ OK ]` 行保留**；未归类的未知行保留，避免误杀未登记的诊断信息。

当前 `klog_keep_sub[]` 放行的子串包括：

`boot load:`、`boot layer `、`kernel exports:`、`desktop ready`、`linuxgui`、`KMOD_SELFTEST`、`self-test: PASS`、`PANIC`、`STALL`、`HALT`、`Exception`、`KERR`、`WARN`、`kmod] saf:`、`kmod] boot ingest`、`kmod] core ready`、`kmod] boot selftest done`、`kdll] dynlink`、`ssfl] kernel.ssfl`、`INIT x86_64 ARCH`，以及提交 `f58733f6` 加入的 `Welcome to the SkylineSystem`。

### 3.3 aarch64 Welcome 里程碑白名单修复

提交 `f58733f6` 在 `klog_keep_sub` 中新增 `"Welcome to the SkylineSystem"` 子串。

- 各架构的欢迎行由 `kernel/include/arch/pinc.h` 里的 `WELCOME_*` 宏经 `kinfo()` 发出（aarch64 行为 `Welcome to the SkylineSystem in aarch64 architecture!`），属于 INFO 标签行；
- 安静模式的 INFO 过滤原本会把它丢掉，导致 aarch64 QEMU 冒烟（`res/scripts/qemu-aarch64-smoke.sh`）等待的 Welcome 里程碑缺失；
- 白名单按子串匹配，`Welcome to the SkylineSystem` 同时覆盖 x86_64 / aarch64 / riscv64 / loongarch64 四条 Welcome 文本，其余 INFO 噪声仍保持抑制。

## 4. 只读 ELF 镜像缓存

### 4.1 机制

源码：`kernel/src/elf/elf_image.cpp`（缓存主体）、`kernel/src/elf/elf_dyn.cpp`（可重入改造）、`programs/desktop/loader.cpp`（spawn 健壮性）。

桌面启动会依次拉起 desktop / hw / notepad / settings 等进程，每个动态链接进程都要重新从块设备读同一份 `/mp/libsky.so`（1,066,088 B）与 `luajit.so`。TCG 下块设备吞吐有限，重复读盘是单次 `sys_load` 的主要固定开销之一。缓存把“已经完整读出并通过结构校验”的只读镜像按路径留一份规范副本：

- **查找键**：路径 + 规范副本长度；命中后直接克隆出缓冲区交给调用方，不再触碰块设备；
- **容量**：8 个表项，规范副本总字节上限 4 MiB；超过上限的过大镜像不进缓存；
- **只交克隆**：规范副本绝不直接交付，调用方照旧 `kfree` 自己那份，不会污染缓存；
- **并发安全**：自旋锁（irqsave）保护表项查找/插入；克隆的 `memcpy` 在锁外完成，临界区尽量短；表项 `refs` 为正在取用规范副本的并发数，`refs > 0` 时不得淘汰/释放；
- **回收**：LRU（`seq` 使用次序）回收，只挑 `refs == 0` 的表项；全部忙则本轮不入缓存；
- **开关**：`ELFIMG_CACHE_ENABLED` 旁路走原始读盘路径，便于对照测量。

### 4.2 语义约束

- 缓存只覆盖会话期内不被改写的执行镜像/共享库；启动期挂载盘为只读数据（测量与桌面均走 `-snapshot`），路径加长度一致即视为同一版本；
- 若运行期存在改写同一镜像路径的安装器/写盘流程，必须先失效对应表项，不能在可变盘上依赖本缓存；
- 镜像结构校验仍然每次执行：缓存只省重复读盘，不省 ELF/动态链接合法性检查。

### 4.3 配套的可重入与 spawn 改造

- `elf_dyn.cpp`：动态链接器不再持有文件级静态共享对象表与全局 TLS 偏移——`objs[]` 在 `elf_dyn_prepare` 内堆分配、用完释放，线程指针偏移 `fs_off` 改为调用内局部量并沿 `dl_relocate` 参数透传，多个 `sys_load` 并发进入时不再共享静态状态；
- `loader.cpp`：桌面客户端在启动握手期内退出判为明确失败，回滚共享页并杀进程后回 0；`pid <= 0` 视为失败，调用方据此重试或上报，不把死客户端挂成伪成功窗口。

## 5. 历史基线

下表各列分属不同轮次、不同口径，仅用于说明变化趋势，**不能当作同轮对照**：

| 阶段 | `desktop_ready`（宿主墙钟） | 串口日志量 | 说明 |
|---|---|---|---|
| 改前基线（v1 树形 SAF，60 `.ko`） | 25.7–31.0 s（旧测） | 975–978 行 / 72.5–72.8 KB，`[kmod]` 416 行 | 最早一轮记录，见 [saf-format.md](saf-format.md) |
| SAF v2 扁平化 + 加载优化轮次 | 23.1–26.3 s | 508–509 行 / 36.6–36.9 KB，`[kmod]` 9 行 | 上一轮 Release 构建口径 |
| 本轮（`7335f9ac` / `f58733f6`） | 中位 2.266 s（total 中位 2.288 s）；guest 745–880 ms | 108 行 / 5.7 KB | 本文第 2 节口径 |

> 安静模式代码注释里另有一组早期基线：26.6 KB / 506 行，光 UART 发送就 ≥2.3 s；那是安静模式引入前的串口体积口径，与上表行数/字节数口径不同，不并入趋势对照。

历史里程碑细分（`arch_init` / `kmod_init` / `saf_ingest` / `kmod_boot_done` 的改前改后范围）见 [architecture.md](architecture.md) 的启动里程碑小节；SAF 归档体积与 `.ko` 数量对照见 [saf-format.md](saf-format.md)。

## 6. 同轮改动导航

本轮提速与下列子系统改动同批落地，各篇由对应文档维护，此处只放链接：

| 页面 | 本轮相关内容 |
|---|---|
| [memory.md](memory.md) | 分页与物理内存侧的配套调整。 |
| [smp.md](smp.md) | TLB shootdown、PCID、批量 IPI、active-only ACK 与 1000 ms 超时。 |
| [kernel-modules.md](kernel-modules.md) | kmod 两段式并行加载、`mp_mailbox`、42 requested / 42 ready / 0 failed。 |
| [syscall.md](syscall.md) | per-thread `eco_override` / `thread_effective_eco` 与槽 402 竞态。 |
| [ssfl-linux.md](ssfl-linux.md) | SSFL 兼容层同轮配套修复。 |
| [filesystems.md](filesystems.md) | `skyext4_read` 块内偏移 bug。 |
| [lock-diagnostics.md](lock-diagnostics.md) | 自旋锁诊断。 |
| [desktop-features.md](desktop-features.md) | 底栏 `bar=bottom` 与 Task View hover 鸟瞰图。 |
| [aarch64.md](aarch64.md) | CI 白名单修复（Welcome 里程碑保留）。 |

## 7. 运行截图

启动完成后的桌面底部任务栏（右侧可见 Task View 按钮）：

![启动后底部任务栏与 Task View 按钮](./taskview-01-boot.png)

鼠标悬停在 Task View 按钮上弹出的程序鸟瞰图（6 张窗口缩略图）：

![悬停 Task View 按钮弹出鸟瞰图](./taskview-02-hover.png)

完整的悬停 → 移开 → 点击固定 → 移开保持 → 再次点击关闭六张时序截图与逐张说明见
[desktop-features.md §18.6](desktop-features.md)
（图片同样位于 `docs/skylinesystem/`：`taskview-01-boot.png` … `taskview-06-close.png`）。
