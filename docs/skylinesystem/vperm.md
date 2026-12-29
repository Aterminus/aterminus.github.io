<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 跨生态虚拟权限系统（vperm）

源码：`kernel/include/kmod/kmod_perm.h`（位布局、行策略与默认掩码的内联定义）、`kernel/src/arch/x86_64/kmod/perm.cpp`（需求表、分派强制点、审计环与计数）、`kernel/src/arch/x86_64/kmod/syscall_registry.cpp`（管理槽 34 实现）。

vperm 是挂在二维全局系统调用表上的每进程位掩码权限系统（见 [syscall.md](syscall.md) 与 [ssfl-linux.md](ssfl-linux.md)）。内核不给 uid/gid，也没有文件权限位；跨生态（原生 eco=0、Linux 兼容 eco=1）调用能不能放行，由进程自己的 vperm 位掩码和所在行策略求交后，对照该调用号的需求位判定。

## 48 位权限位布局

有效位 48 个，分 6 类、每类 8 个动作；位 48..63 预留为 0，所有 SET/DROP/交集路径都先与有效掩码求交，预留位不得置位。位号 = 类序号 × 8 + 动作序号。

| 类 | 位号 | 动作位 |
|---|---|---|
| 文件系统 | 0..7 | 读、写、创建、删除、元数据、枚举、挂载（其余位预留） |
| 内存 | 8..15 | 分配、映射、设备映射、调试（其余位预留） |
| 进程 | 16..23 | 自省、派生、杀他进程、控制他进程、切换 eco、加载执行、自退出（其余位预留） |
| IPC 与网络 | 24..31 | 管道、共享内存、信号、网络连接、网络 IO、网络监听、网络管理 |
| 设备 | 32..39 | 控制台、输入、块设备、网络设备、IOCTL、设备信息 |
| 治理与系统 | 40..47 | 模块装载、模块卸载、模块查询、调度控制、时钟、随机数、日志、调试 |

## 行策略：eco=0 与 eco=1

行策略是按进程 eco 编号封顶的掩码，编译期内联、运行时表一致：

- **eco=0（原生行）**：`NATIVE_TRUSTED` 掩码。
- **eco=1（Linux 兼容行）**：`LINUX_COMPAT` 掩码，覆盖 GCC 工具链、编译器、链接器和 shell 所需；不含设备直连、调试、跨进程控制、eco 切换、模块装载、调度控制和日志调试。
- **eco=2..15**：行策略为 0，需求表未注册，一律 fail-closed。

## 分派强制点

每次系统调用进入 `KmodEcoDispatch` 前先过 vperm 门禁 `KmodPermDispatchGate(eco, nr)`：

1. 取该 `(eco, nr)` 的需求位；号段未收录则记录一条拒绝审计，返回 `-ENOSYS`。
2. 有效权限 `eff = 行策略[eco] & 进程 vperm`（再与有效掩码求交）。
3. 放行当且仅当 `(eff & 需求位) == 需求位`；位不足记录拒绝审计并返回 `-EPERM`。

原生行动态命名空间槽（128..511）保守按自省位对待；Linux 行按收录的需求表逐项判定。无进程上下文（内核线程或宿主直调）时放行并计入 `contextless` 观测，不拦截。

需求表分两份：原生行固定槽 0..34 逐项收录；Linux 行由生成脚本产出 `perm_linux_req.inc`，逐号记录需求位与是否收录。例如 Linux 行 335（skygui 客户端调用，见 [skygui-linux-apps.md](skygui-linux-apps.md)）需求位为内存映射与控制台，`LINUX_COMPAT` 行已放行。

## 管理槽 34

槽 34 是 vperm 管理槽（保留区调试槽，不进 0..31 固定契约表），`syscall(34, op, a1, a2, ...)`：

| 操作码 | 语义 | 授权 |
|---|---|---|
| `GET`（0） | 写回当前 vperm 与所在行策略，返回有效权限 eff。 | 自身可读 |
| `QUERY`（1） | 返回指定 eco 的行策略掩码。 | 需具备模块查询位 |
| `DROP`（2） | 单向降权：只清不置，返回剩余 vperm。 | 自身可降权 |
| `SET`（3） | 把指定域掩码落权到目标进程（`a1=域`，`a2=pid`，0 为自身）。 | 仅受信进程 |
| `AUDIT`（4） | 按起始序号读取拒绝审计环快照，返回写入条数。 | 仅受信进程 |
| `AUDIT_COUNTERS`（5） | 写回拒绝总数、分 eco 拒绝数、管理操作数、审计溢出数、无上下文计数。 | 仅受信进程 |

## 预定义域与默认效果

域掩码是编译期常量，落权时再与目标 eco 行策略求交，不会越过行封顶：

| 域 | 说明 |
|---|---|
| `ROOT` | 内核线程与系统管理上下文，持全部有效位。 |
| `NATIVE_TRUSTED` | 受信原生进程，在用户域之上追加凭据变更（`PROC_SET_CRED`）、他进程信号、设备 IOCTL、eco 切换、调度控制和监听。 |
| `NATIVE_USER` | 非信任原生应用：文件、内存、自省派生、IPC、基础网络、输入输出、时钟随机与自省；**不含**凭据变更（`PROC_SET_CRED` 已从本域剥离）。 |
| `LINUX_COMPAT` | Linux 兼容行默认域：工具链/编译器/shell 所需位集。 |
| `SANDBOX` | 最小隔离：只读、元数据、内存分配映射、自省自退出、管道共享内存、时钟随机。 |
| `MINIMAL` | 极简：自省、自退出、时钟、随机。 |

新进程初始掩码按身份选择再与所在行策略求交：内核线程为 `ROOT`；用户进程按是否受信取 `NATIVE_TRUSTED` 或 `NATIVE_USER`。子进程掩码按父进程所在行取兼容域或用户域，并与调用者现有 vperm 求交，任何路径都不得提权。`fork` 继承父进程 vperm，并按父进程所在行策略封顶；`exec`/加载子进程在 eco=1 用 `LINUX_COMPAT`，其余行用 `NATIVE_USER`。经槽 33 切换 eco 后，vperm 与新行策略求交，清掉新行不授予的残留位。

## 审计与计数

拒绝事件（未收录号、位不足）写入容量 16 的环形审计记录，每条记录含 eco、pid、调用号、需求位和单调序号；环满后覆盖最旧条目并计入审计溢出计数。计数包括拒绝总数、分 eco 拒绝数、管理操作数、审计溢出数和无上下文次数。`AUDIT` 快照按序号升序返回，覆盖后槽位序不等于序号序，读出前先排序。

分派拒绝同时写入统一安全审计环（`kernel/src/arch/x86_64/security/sec_audit.cpp`，64 条、事件类别 `VPERM_DENY`，含 seq/kind/pid/uid/nr/result），供凭据、文件权限、能力拒绝共用；能力模型 `SkyCapCheck(cred, vperm, cap)` 把 vperm 位投影为 Linux 风格能力位（root 且未设 `SECBIT_NOROOT` 时全能力），详见 [multiuser-security.md](multiuser-security.md)。

## 已知限制

- vperm 本身不存 uid/gid 与文件权限位：多用户归属由凭据（uid/gid）与文件权限位判定（见 [uid-gid-vperm.md](uid-gid-vperm.md)、[multiuser-security.md](multiuser-security.md)），vperm 只作为能力投影的输入。
- `NATIVE_USER` 仍保留 `MEM_DEVMAP`（桌面帧映射依赖），`LINUX_COMPAT` 行未收紧（保护 GCC 工具链与 SSFL）。
- 需求表按调用号收录；未收录号段一律 `-ENOSYS`，不在表内的新调用号要先补需求位才能放行。
- 审计环容量固定 16 条，长跑下早期记录会被覆盖；计数只累计次数，不保留历史明细。
- 管理槽 `SET`/`AUDIT`/`AUDIT_COUNTERS` 仅受信进程可用；普通用户进程只能读自身、单向降权。
- 动态槽的需求位目前按自省位保守对待，后续按模块契约再细分。
