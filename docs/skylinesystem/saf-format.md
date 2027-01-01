<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# SAF 归档格式与规范

## 概述

SAF 是为便于快速解析而设计的只读归档格式，思路受 chocabloc/saf 启发，可作为爱好者
操作系统的 ramdisk/启动模块归档，是 `tar`、`cpio` 等格式的简化替代方案。SkylineSystem
当前的 SAF 为 **v2 扁平键值索引格式**：

* 无目录树：所有文件处在同一扁平命名空间，每个文件一条 32 字节定长记录；
* 文件名经 FNV-1a 64-bit 哈希 + 开放寻址桶表索引，按名查找平均 O(1)；
* 文件名最长 1023 字节，归档总长度字段为 u64（受读入缓冲实际长度约束）；
* 顺序遍历直接扫描记录数组，按记录下标可直接取得数据地址与大小；
* 可选借助其他程序对归档做外层压缩；
* 当前 `modules.saf` 与 `programs.saf` 均由打包工具以该扁平 v2 格式产出，内核 ingest 只接受此格式
  （见下文 [SAF v2 扁平键值索引格式](#saf-v2-扁平键值索引格式modules-saf-当前编码)）。

> 本文档的 v2 与旧 v1（256 字节节点头的树形 chocabloc/saf 格式）**不兼容**：v1 的
> 目录/文件节点、children 数组与按路径递归查找均已从工具和内核中移除，格式版本仍为 2。

> 字段级布局的唯一实现来源是 `res/saf/saf2.h` 与 `res/saf/saf2_core.c`；主机工具
> `saf-make`、`saf-extract`、`make_modules_saf` 与内核解析器（`KmodSafIngest`、VFS
> SAF reader）按同一套偏移/宽度镜像实现。v2 全部字段采用**小端**，偏移均相对归档起点。

### 设计定位与版本策略

* **无目录树**：SAF v2 是纯扁平文件表，没有 folder/dir 记录、子项数组、根目录或
  递归目录语义，也不提供按目录路径查找。归档内每个文件只有一条定长记录，名字一律是
  单层文件名（非空、长度 ≤ 1023、不含 `/`）。
* **哈希索引**：每条文件记录保存 64 位 `name_hash`（FNV-1a，offset basis
  `0xcbf29ce484222325`，prime `0x100000001b3`，对不含 NUL 的名字字节计算）；归档内
  另有开放寻址哈希桶表，指向文件记录下标。按名查找为 **O(1)** 平均复杂度，顺序遍历直接
  扫描记录数组，按记录下标可直接取得数据地址与大小。
* **单版本**：当前只定义并接受 v2（magic `0x4843524132464153`，ASCII `SAF2ARCH`，
  version=2）。旧的 v1 节点头/目录树格式已移除，不再有 v1 读取、写入或双版本分支，
  也不引入 v3；所有工具与内核解析器统一读写这一套扁平 v2。
* **接口不变**：v2 只改变归档内部编码，不改变模块 manifest / `.in` / `.out`
  线格式，也不改变 SkylineBoot 只挂一个 `/boot/modules.saf` 的启动方式。

### 归档头（96 字节）

| 偏移 | 宽度 | 字段 | 含义 |
|---:|---:|---|---|
| 0 | u64 | `magic` | `0x4843524132464153`（磁盘字节 `53 41 46 32 41 52 43 48`） |
| 8 | u32 | `version` | 必须为 `2` |
| 12 | u32 | `flags` | 预留，必须为 `0` |
| 16 | u64 | `total_size` | 归档总字节数，同时作为全部偏移/长度的边界上限 |
| 24 | u64 | `file_count` | 文件记录数（0 表示空归档） |
| 32 | u64 | `files_off` | 文件记录数组起始偏移 |
| 40 | u64 | `hash_off` | 开放寻址哈希桶表起始偏移 |
| 48 | u64 | `hash_count` | 桶数量；2 的幂，且 `hash_count >= 2 * file_count`（非空归档） |
| 56 | u64 | `str_off` | 字符串表偏移 |
| 64 | u64 | `str_size` | 字符串表字节数 |
| 72 | u64 | `data_off` | 数据区起始偏移，按 8 字节对齐 |
| 80 | u64 | `data_size` | 数据区字节数 |
| 88 | u32 | `crc32` | zlib CRC32（多项式 `0xEDB88320`，初值/结果异或 `0xFFFFFFFF`）；覆盖 `[0,88)` 与 `[92,total_size)`，计算时本字段与 `reserved` 按 0 计 |
| 92 | u32 | `reserved` | 预留，必须为 `0` |

### 文件记录（每条 32 字节）

记录数组按**文件名 `strcmp` 升序**排列（严格递增，无重名），因此顺序遍历确定且可直接
按下标访问；`flags` 当前为 0。

| 偏移 | 宽度 | 字段 | 含义 |
|---:|---:|---|---|
| 0 | u32 | `name_off` | 相对 `str_off` 的文件名偏移，指向 NUL 结尾字符串 |
| 4 | u32 | `flags` | 预留，必须为 `0` |
| 8 | u64 | `name_hash` | 名字的 FNV-1a 64-bit 哈希 |
| 16 | u64 | `data_off` | 文件数据绝对偏移（位于数据区；空文件 `size=0` 且 `data_off=0`） |
| 24 | u64 | `size` | 文件字节大小 |

### 开放寻址哈希桶表与辅助区域

* **哈希桶表**（`hash_off` 起，`hash_count` 个 u32）：`bucket[name_hash & (hash_count-1)]`
  存放 `文件记录下标 + 1`，0 表示空桶。插入与查找都使用线性探测
  `bucket[(hash + i) & (hash_count - 1)]`，直到命中或遇到空桶。
* **碰撞与重名**：哈希只决定探测起点；命中桶后先比较记录的 `name_hash`，相等再与
  字符串表中的名字做精确 `strcmp`。哈希碰撞但名字不同会继续探测；写端与读端对
  “哈希相同且名字完全相同”判定为重复文件名并拒绝。
* **字符串表**（`str_off..str_off+str_size`）：按文件记录顺序拼接的 NUL 结尾唯一文件名。
* **数据区**（`data_off..data_off+data_size`）：各文件内容连续存放，逐项按 8 字节对齐。
* **直接地址访问**：给定文件记录下标 i，`data_off` 即指向归档缓冲内该文件数据的起始
  地址，`size` 即长度，无需再经过任何目录/路径解析。

### 限制与完整性校验

* 名称长度上限 `S2_MAX_NAME = 1023`（不含 NUL）；文件数上限 `S2_MAX_FILES = 65536`；
  非空归档 `hash_count` 为 2 的幂且 `hash_count >= 2 * file_count`（空归档使用最小桶数）。
* 打开归档时校验：magic、version、`flags/reserved`、`total_size` 与实际缓冲长度、
  `file_count/files_off/hash_off/hash_count/str_off/str_size/data_off/data_size`
  的边界与对齐、名字非空/NUL 终止/长度上限/不含 `/`、每个名字的 FNV-1a 与 `name_hash`
  一致、记录按名严格升序无重复、桶表 2 的幂与每个非空桶下标合法、非空桶计数等于
  `file_count`、以及整归档 CRC32。任一失败即整归档拒绝。
* 写入端以哈希表插入 + 名字精确比较检测重名（兼容哈希碰撞），并检查排序、上限与
  边界；输出完全确定（同一文件集合两次序列化字节一致）。
* `saf-extract` 把全部文件平铺解到输出目录，直接用归档内文件名落盘，不创建子目录。
* 内核侧 `KmodSafIngest()` 在 VFS reader 之外**独立再做一次边界、哈希桶与 CRC32 校验**，
  不依赖主机侧工具写盘正确性。

### 归档体积与解析耗时证据（SAF v2 扁平化轮次，历史基线）

下表为 HEAD `0f358c25` 基线（改前，v1 树形编码、含 18 个 demo/自检模块）与扁平 v2 哈希
索引 + 模块加载优化落地后（上一轮，Release，`CONFIG_BUILD_DEBUG=n`）的实测对照。**表中
`desktop_ready` 与串口日志量是上一轮口径，不是当前最新结论**；提速轮次最新实测见
[boot-speed-2026-12.md](boot-speed-2026-12.md)。测量环境：
Windows 11 宿主机 WSL2 Ubuntu 24.04，QEMU `-machine q35 -cpu max` 默认 TCG 软件模拟，
带 `disk.img`，串口里程碑时间戳；改前/改后各取 3 次冷启动，下表为 3 次范围。

| 指标 | 改前（HEAD 0f358c25，v1 口径） | 上一轮改后（扁平 v2 哈希索引 + 加载优化，Release） |
|---|---|---|
| `modules.saf` 体积 | 8,674,008 B | 1,548,536 B（-82.1%） |
| `.ko` 数量 | 60（BOOT 加载 45 个） | 42（41 组件 + `ssfl_linux.ko`，全部 BOOT 加载；18 个 demo/注入/回归模块仅 Debug 构建，Debug 为 60 个） |
| `arch_init` | 0.80–0.82 s | 0.46–0.54 s |
| `kmod_init` | 0.87–0.89 s | 0.51–0.60 s |
| `saf_ingest`（`KmodSafIngest` 解析入池完成） | 1.17–1.21 s | 0.56–0.66 s（中位 0.61 s） |
| `kmod_boot_done`（BOOT 模块加载完成） | 4.69–4.86 s（中位 4.78 s） | 3.58–3.91 s（中位 3.73 s） |
| `desktop_ready` | 25.7–31.0 s（旧测） | 23.1–26.3 s（上一轮口径，非最新） |
| 串口日志量 | 975–978 行 / 72,504–72,766 B，`[kmod]` 416 行 | 508–509 行 / 36,647–36,877 B，`[kmod]` 9 行（上一轮口径） |

> 注：`desktop_ready` 受宿主 CPU 调度与 QEMU TCG 波动影响明显，不作为单一性能结论。
> 内核侧改善为 SAF ingest 从 1.17–1.21 s 降至 0.56–0.66 s（中位 -48%）、`kmod_boot_done`
> 中位由 4.78 s 降至 3.73 s（-22%）、归档体积 -82.1%、`[kmod]` 串口行数由 416 收敛至
> 9 行。Debug 构建 `build-debug/` 实测 `modules.saf` 为 8,659,264 B / 60 个 `.ko`
> （保留 DWARF，不 strip；Release stage 副本全部 `objcopy --strip-debug`），QEMU
> `--require-selftest` 实测 `KMOD_SELFTEST PASS`、两项 VMM split self-test PASS、
> `boot modules ready (0 failed)`，最终 `qemu-smoke: PASS`。
> 主机 `saf_test` 为 196 checks / 0 failures，CTest 23/23 全部通过。
> 性能优化的完整背景（模块加载路径、DEBUG 门控对自检/demo 的影响）见
> [kernel-modules.md](kernel-modules.md)、[architecture.md](architecture.md)。

> **提速轮次最新口径**：提交 `7335f9ac` / `f58733f6` 之后，`desktop_ready` 宿主墙钟中位
> 2.266 s、total 中位 2.288 s，guest `[perf] desktop ready` 745–880 ms，串口日志
> 108 行 / 5.7 KB；改善主要来自启动安静模式与只读 ELF 镜像缓存，机制与分轮历史基线见
> [boot-speed-2026-12.md](boot-speed-2026-12.md)。上表的体积/`.ko` 数量与 ingest 里程碑
> 范围仍为 SAF 扁平化轮次记录，未被新一轮改动推翻。
