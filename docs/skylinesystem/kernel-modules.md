<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 内核模块机制：私有契约型 DynModule 链接与治理 (kmod)

> Tier 0 的固定机制都在这份文档里：加载器、拓扑、能力、事务、回滚、syscall 边界、座位，
> 以及 resident / relocatable DynModule 共用的线格式。Tier 1/Tier 2 已合并为
> 单一 DynModule 类别，注入 API 与迁移细节见
> [kernel-dynlink.md](kernel-dynlink.md)；全内核的组件清单见
> [kernel-components.md](kernel-components.md)。

---

## 1. 总体定位

它既不是微内核，也不是「万物皆可热替换」的全模块内核，准确说是一套运行在内核态、
给宏内核补上可加载能力的私有契约链接与治理机制。

- 系统调用对外契约固定；
- 内核内部组件实现可插拔；
- 组件之间私有接口自治（不强制全局统一接口）；
- 内核只负责依赖加载、能力治理、回填安全、失败回滚；
- 在低隔离的内核态环境下，用治理层补足开放生态的可控性。

## 2. 分层与 Tier

| 层 | 内容 | 镜像后端 / 可否热替换 | 代码位置 |
|---|---|---|---|
| **Tier 0 核心** | 启动、页表、中断、上下文切换、syscall 入口、模块加载器、回滚机制、能力注册表、组件句柄/生命周期 | 固定，不可模块化 | `kernel/src/arch/x86_64/kmod/`、arch 核心 |
| **DynModule（组件 .ko）** | 41 个原组件壳 + `ssfl_linux.ko`（Release 共 42 个；Debug 另含 18 个 demo，共 60 个） | 独立 ET_REL .ko，从 **modules.saf** 加载；kernel.* 为 trusted | `kernel/modules/`、`bin-x86_64/components/**/*.ko` |
| **resident 核心节点** | pmm/vmm/heap/syscall 入口 | 无代码镜像，仅模块表 READY 节点 | `kdll.cpp` |
| **DynModule（relocatable）** | 外部实现/扩展/诊断；ET_REL `.ko` | 运行期布局/重定位；加载/热替换/卸载/注入（受治理） | `kernel/modules/loadable/`、任意外部 `.ko` |

Tier 0 与 DynModule 的边界是机制 vs 策略：

- 调度器核心（队列/上下文切换/时钟）固定，调度策略可由座位替换；
- VFS 契约固定，文件系统实现是组件；
- syscall 入口/编号/语义固定，实现可注册；
- PCI 枚举/中断分发固定，驱动是组件；
- 分配页表/slab 机制固定，分配策略/回收策略可由座位替换。

### 2.1 统一注入面（kernel.dynlink.v1）

组件 .ko 与 resident 核心节点都由 `KdllInject(name, flags)` 注入；已加载的模块
幂等返回，`KMOD_INJ_PIN` 增加引用计数，`KdllEject` 释放。依赖 provider
可以是 resident 核心节点或镜像池里的 .ko，治理层按 .in 自动拉起。
`KdllResolve(provider, symbol)` 提供 dlsym 式解析，`KdllInjectFile(path)`
支持运行期从 VFS 读 `.ko`。能力门禁：导入注入契约要求
`KMOD_CAP_MODULE_LOAD`，直接导入 `KdllEject` 要求 `KMOD_CAP_MODULE_UNLOAD`。

Tier0 核心机制（pmm/vmm/heap/syscall 入口）以 resident DynModule 登记为
`kernel.mem.pmm`、`kernel.mem.vmm`、`kernel.mem.heap`、
`kernel.arch.syscall`，因此模块可以显式注入它们（dosvm 的 init 即示例）。

## 3. 线格式（模块 ABI v1）

头文件：`kernel/include/kmod/kmod_abi.h`（唯一边界）、`kmod_module.h`（`.ko` 作者宏）、
`kmod_component.h`（内建组件宏）。

### 3.1 段布局（`.ko`，ET_REL/ELF64/x86_64）

| ELF 段 | 内容 | 说明 |
|---|---|---|
| `.in` | `kmod_import_t[]` | 导入声明：`{provider 组件名, symbol, contract 私有契约名, slot 回填地址, abi_min, abi_max, expect_size, flags}` |
| `.out` | `kmod_export_t[]` | 导出：函数/数据/私有契约 ops/座位/syscall 实现 |
| `.kmod_manifest` | `kmod_manifest_t`（256B） | 名称/版本/Tier/flags/能力/生命周期回调/预算 |

`kmod_import_t.slot` 指向模块内指针变量；加载器把 provider 导出的地址写进去，模块代码
经该槽调用。`provider="kernel"` 表示 Tier 0 内核导出（`.kout` 表）。

### 3.2 manifest（节选）

```c
typedef struct kmod_manifest {
    uint32_t magic;  uint16_t abi_version;  uint16_t tier;  uint32_t flags;
    char name[48];            /* 命名空间名，如 vendor.demo.hello；kernel.* 保留给内建 */
    char version[24];         /* 语义版本 x.y.z */
    char description[80];
    uint64_t required_caps, optional_caps;
    int32_t (*init)(void);  void (*exit_hook)(void);
    void (*quiesce)(void);  int32_t (*drain)(void);
    uint32_t init_budget_ms, quiesce_budget_ms;   /* 看门狗预算 */
    ...
} kmod_manifest_t;
```

### 3.3 加载器支持的重定位（x86_64）

`R_X86_64_NONE/64/PC32/PLT32/32/32S`。`.ko` 用 `-fno-pic -fno-pie -mcmodel=large`
编译（`-mcmodel=kernel` 会生成 32 位绝对地址，模块在 HHDM 高地址会溢出）。未知类型
整体拒绝（`KMOD_ERR_RELOC`），绝不把未重定位的槽放进内核。

### 3.4 组件 .ko 线格式（原 resident/builtin）

同一份组件壳源码用 `-DKMOD_COMPONENT_AS_KO=1` 编译时，`KCOMPONENT_BEGIN/END`
被映射为 `.kmod_manifest` / `.in` / `.out`，链接成独立 ET_REL .ko；不再生成
`.kbuiltin.*` 静态段，内核镜像里也没有 .kbuiltin 组件表。组件 .ko 从
modules.saf 入池，`kernel.*` 镜像标记 trusted（允许保留名/固定 syscall 槽/
能力按清单授予），其余与普通 .ko 完全同构：拓扑、引用计数、epoch、热替换、
`KdllInject` 相同。组件壳直接调用的未迁实现符号由 `kernel.component.v1`
生成导出表解析；**已迁入其他 .ko 的实现符号**走跨 .ko 的 `.out` 表：

- 导出方用 `KCOMPONENT_EXPORT_RAW` 按 mangled name 登记；
- 导入方直接 `extern "C"`/原符号声明，加载器在 `.kout` 未命中时调用
  governance resolver；
- `.kmod_dep_names` 让 provider 先 prepare，resolver 可读 `g_prep[]`；
- 同一事务拓扑保证 provider init 先于 consumer。

## 4. 私有契约（模块间自治）

模块之间自行约定函数、槽位、布局、版本；内核只做机械校验（不解释语义）：

- 契约名命名空间：`<vendor>.<area>.<vN>`，如 `vendor.sched.v1`；`kernel.*`/`core.*` 保留；
- 导出 `kind=KMOD_SYM_CONTRACT` 声明 ops 结构体地址 + `size` + `abi_version`；
- 导入方用 `KMOD_IMPORT_EX(..., abi_min, abi_max, expect_size)` 给出可接受范围；
- 加载期校验：契约字符串相等、版本落在区间、`provider.size == expect_size`（结构布局漂移
  在加载期暴露，而不是运行时踩坏内存）；失败则整个加载事务回滚。

## 4.1 Tier0 共享服务：klib 等公共工具共享给每个模块

Tier0 的 klib 公共工具以两种方式共享给所有模块（内建组件与可加载 `.ko` 一致）：

1. 直接符号共享（无需 `.in`）：klib 中 C 链接函数以真实 ELF 符号名进入内核
   `.kout` 导出表；模块直接声明/调用即可，加载器按未定义符号名解析到内核地址：

   ```c
   extern "C" size_t strlen(const char *);          /* 直接调用 */
   extern "C" int32_t snprintf_(char *, size_t, const char *, ...);
   ```
   覆盖：`strlen/strcmp/strncmp/strcpy/strncpy/strcat/strchr/strtok/atoi`、
   `printf_/sprintf_/snprintf_/vsnprintf_/vprintf_/fctprintf`、
   `hashmap_*`、`art_*`、`spinlock_lock/unlock`、`kcalloc/krealloc/kmalloc_aligned`
   （`kernel.mem.v1` 追加符号；既有 kmalloc/kfree 不变）。

2. 契约 ops 共享（可批量、含 C++ 链接工具）：模块用
   `KMOD_IMPORT_KLIB/SYNC/ALGO` 导入版本化结构体，治理层做
   contract 相等 + abi 区间 + `expect_size == sizeof(ops)` 强校验：

   | 契约 | 内容 |
   |---|---|
   | `kernel.klib.v1` | 字符串/`sprintf_`/`snprintf_`/qsort/bitmap/kld16-32-64/随机/panic |
   | `kernel.sync.v1` | `spinlock_lock/unlock`、`irq_save/irq_restore/irq_state` |
   | `kernel.algo.v1` | hashmap 子集、ART、Queue/FIFO/List（不透明句柄，布局内核私有） |

   ```c
   #include <kmod/kmod_module.h>
   KMOD_IMPORT_KLIB(klib);
   KMOD_IMPORT_SYNC(sync);
   static int32_t init(void) {
       uint8_t bm[4] = {0};
       klib->bitmap_set(bm, 3);
       uint64_t f = sync->irq_save();
       sync->irq_restore(f);
       return KMOD_OK;
   }
   ```

ABI 规则：ops 结构只允许末尾追加字段；追加必须升 ABI 版本并保留旧版本导出
（`kernel.klib.v2` ...），模块用 `abi_min/abi_max` + 精确 `expect_size` 锁定布局。
明确不共享：转置序旧 API `_memcpy/_memset/_memmove/_memcmp`、静态缓冲
`to_string/ConvertHexToString`（非线程安全）、header-only 模板（rbtree 等由模块自行
编译头文件）、渲染器/随机后端内部实现。内建组件因同镜像静态链接可直接调用 klib；
它们同样可以使用上述导入宏/契约（不强制迁移）。

## 5. 能力（capability）与信任模型

能力位（`KMOD_CAP_*`）覆盖：内存分配/DMA/日志/IRQ/MMIO/设备/块设备/FS/网络/调度策略/
分配策略/syscall 实现/syscall 覆写/座位提供者/热替换/加载/卸载/诊断。

- 策略模式：`STRICT`（默认，仅内置可信清单 + 能力=清单∩声明）、`OPEN`（诊断，未知模块
  按声明授予）、`DISABLED`（拒绝一切加载）；
- `KMOD_CAP_RESERVED_CORE` 与未定义高位：任何 `.ko` 声明即拒绝；
- 能力位只能当治理和审计边界，不是内存隔离沙箱。模块代码与内核同地址空间；
  治理层靠"最小导出面 + 加载期机械校验 + 事务回滚 + 引用计数 + 看门狗"降低误用风险，
  但拦不住恶意模块越界写内核内存（与 Linux 内核模块同一信任级）。

## 6. syscall 边界（固定入口，实现可注册）

- 编号 0..63 为固定契约槽（`syscalln.h` + `syscall_registry.cpp` 契约表）：参数/返回/错误码/语义固定；
- 固定槽分三类：`FIXED`（不可替换实现，如文件 IO）、`FIXED|SWAPPABLE`（语义固定但实现允许
  受治理热替换，如诊断探针 30）、`FIXED|KMOD`（kmod 自省 29）；
- 128..511 为动态命名空间槽：`CAP_SYSCALL_IMPL` 模块注册，未绑定返回 `-ENOSYS`，重复槽拒绝；
- `kernel.arch.dosvm`（resident）注册 210..214（READ/ENTER/STAGE/KEYS/MEM）；
  原 `dosvm.ko` 门面已合并进该 DynModule，用户态 ABI 不变；
- 覆写固定槽实现需要 `CAP_SYSCALL_OVERRIDE` 且槽位带 `SWAPPABLE`；
- 全局系统调用表是二维数组 `g_eco_syscall_table[eco][nr]`（16 行 × 512 槽），
  `proc_t::eco` 直接作为行号。`syscall_handler` 统一调用
  `KmodEcoDispatch(eco, frame)`：`eco=0` 原生行的治理槽装治理哨兵，查表遇到哨兵后进入
  `KmodSyscallEntry(frame)`，由治理注册表做 epoch 保护并返回 `-EAGAIN`（模块静默中）或
  `-ENOSYS`（无实现）。非 0 行由模块用 `KmodEcoRegisterTable` 整行注册，要求
  `CAP_SYSCALL_IMPL`、行所有者唯一、至少一个非空项；调用在模块 epoch 内执行，空槽或越界
  号返回 `-ENOSYS`，卸载或撤销导出时清空整行。入口/编号/语义永不因模块而变。

## 7. 座位（seat）：开放策略，不开放核心机制

座位是 Tier 0 固定机制的"策略插槽"，内核定义 ops 结构（ABI 尺寸硬校验），模块实现：

```c
/* kernel.seat.random.v1 —— 随机数来源；sys_getrandom 消费此座位 */
typedef struct kmod_seat_random_ops {
    uint32_t abi_version; uint32_t ops_size;
    uint64_t (*u64)(void);
    void (*fill)(uint8_t *buf, uint64_t len);
} kmod_seat_random_ops_t;
```

模块 `KEXPORT_SEAT(KMOD_SEAT_RANDOM, ops, 1)` 提供实现；内核调用点
`KmodSeatCurrent(name)` 原子读取"模块实现优先，否则 Tier 0 默认"，热替换/卸载由治理事务
保障 epoch 排空与失败回退。已落地座位：`kernel.seat.random.v1`（随机源）、
`kernel.seat.sched.policy.v1`（调度策略：base/dynamic/eligibility quantum 覆盖）、
`kernel.seat.alloc.policy.v1`（分配策略：large-alloc 阈值 / OOM 决策，仅冷路径）。

## 8. 拓扑图与依赖加载

- 图顶点 = 组件（内建/Tier0 kernel 节点/`.ko`）；边 = `.in` 中的 `provider` 声明（模块级依赖）；
- 规划：从目标镜像开始，按 provider 名递归求依赖闭包（镜像池允许多版本，选最高满足版本）；
- `KmodTopoSort`（Kahn）给出 provider 先序；环 -> `KMOD_ERR_CYCLE` + 打印 `a->b->a` 路径，
  不产生任何半加载残留；
- 运行时同一张图维护 `deps[]/consumers[]`，用于引用计数、卸载校验与热替换重绑定；
- 未声明 `.in` 的隐式依赖不允许：模块代码只能通过导入槽/内核导出表引用外部符号。

## 9. 事务化加载（全成功或全回滚）

```
plan(镜像池闭包+拓扑序) -> prepare(每个镜像: 布局/拷贝/重定位/清单与契约校验)
  -> commit(逐组件: 分配节点 -> bind 导入槽/建图边 -> 注册导出/座位/syscall
            -> 运行 init_array -> 调 manifest->init -> READY)
  -> 任一步失败: 逆序回滚(exit/fini -> 撤销导出注册 -> 解绑边 -> 释放镜像/节点)
```

约束：init/exit/quiesce/drain 回调不得在持治理锁时调用（避免模块内再入公共 API 死锁）；
init 有看门狗预算（默认 500ms），超预算即失败回滚（`stats.budget_exceeded`）。

### 9.1 启动期两段式并行加载（Kahn 分层 + AP 只读 prep）

入口 `KmodBootLoad()`，源码 `kernel/src/arch/x86_64/kmod/kmod_core.cpp`；治理事务在 `kernel/src/arch/x86_64/kmod/governance.cpp`。并行通道是 SMP 邮箱，见 [smp.md](smp.md) 第 5.1 节。

**先分层，再按层两段提交。** 引导期所有 BOOT 模块在 `KmodBootLoad` 内由 BSP 单线程提交（治理层是单写者事务模型）。先把整张 boot 图按 provider 依赖切成 Kahn 层次：

- 规划表 `boot_plan_node`（`g_boot_plan[KMOD_MAX_IMAGES]`）：`img`（`g_kmod_images` 下标）、`level`（从 1 起）、`dep[]`/`n_dep`；依赖名段经 `KmodElfForEachDep()`（`kernel/include/kmod/kmod_internal.h`）遍历 `.kmod_dep_names` 收集。
- 层次计算：`level[node] = 1 + max(level[provider in pool])`；不在池内的 provider（内核内置 / 已驻留 / kernel 导出）视为就绪，不向上推层。层内按 `(level, 原索引)` 稳定排序得到提交顺序。
- 层摘要日志：`[kmod] boot layer %u: %u module(s)`，随后逐模块打 `  L%u  %s`。同一层内的模块互不构成依赖边，是将来治理层具备 MP 安全性后可并行提交的候选集；**当前提交顺序仍按层序、层内 BSP 串行**，单写者事务与失败回滚语义不变。

**两段式（每层各一轮，先 prep 后提交）：**

1. **AP 并行只读 prep（先）**：同层尚未提交的模块经 `mp_mbox_run_parallel(layer_n, boot_prep_worker, nullptr)` 投到在线 AP。worker `boot_prep_worker` 只对镜像 blob 做只读 ELF 前置解析（依赖名段遍历，栈上 `ParseCtx`，不分配堆、不取治理锁），结果写进本条目私有记录 `g_boot_prep[i]`（`plan_idx`/`cpu_id`/`dep_count`/`parse_rc`/`cycles`）。这一步与规划阶段的依赖扫描同源，作为提交前的并行预热/校验。
2. **BSP 串行治理提交（后）**：`KmodGovLoad(name, nullptr, KMOD_LOAD_NORMAL)`，已在表中的模块跳过。注册表/导出表/堆/VMA/座位/syscall 仍是单写者，由 BSP 串行完成 prepare/commit/绑定/导出发布/init 回调。

**日志口径（WARN 子串在启动安静模式白名单保留，见 [boot-speed-2026-12.md](boot-speed-2026-12.md) 第 3.2 节）：**

- 每模块 prep：`[kmod] WARN par-prep cpu=%u mod=%s deps=%u rc=%d t=%llu cyc`（执行 prep 的核、依赖数、解析返回值、TSC 周期）。
- 每层汇总：`[kmod] boot layer %u: prep ap=%u items=%u t=%llu cyc`（在线 AP 数、本层项数、prep 耗时周期）。
- init 执行点：`KmodCallInit()`（`governance.cpp`）记录执行 init 的 CPU 与 TSC 周期，打 `[kmod] WARN init cpu=%u mod=%s t=%llu cyc`；治理提交当前仍为 BSP 串行。
- 兜底重试：解析后置 provider（如 `ssfl_linux` ← `syscall_proc` 的 `sys_load/sys_launch`）沿用原有多轮语义，一轮轮重试直到全部就绪或某轮无进展。
- 收尾：`[kmod] boot load: %u requested, %u ready, %u failed`，其中 `ready = requested - failed`；实测串口记录 `42 requested, 42 ready, 0 failed`。

**边界：**

- AP 工作项必须满足邮箱的 MP-safe 契约（不阻塞取治理锁、不改全局表、只读/纯计算/写私有存储、不依赖堆分配）；
- 无在线 AP 时 `mp_mbox_run_parallel` 自动退化为 BSP 串行，语义等价；
- 并行的只是只读 prep，治理提交、init 回调与回滚路径没有并行化；层内并行提交要等治理层 MP 化。

## 10. 热替换（quiesce / 状态迁移 / 原子切换 / 看门狗 / 失败回退）

1. prepare：加载新版镜像并校验（旧实现保持在线）；
2. `state=REPLACING`：调用 quiesce 回调（停止接收新工作），等待 `epoch_active==0` 或
   `drain()` 返回 0，预算是 `quiesce_budget_ms`（默认 200ms）；
3. 原子切换：导出表指针/版本/代次一次性替换；重绑定所有消费者的导入槽（旧地址 -> 新地址）；
   重新发布座位/syscall 实现；
4. 新实现 init（含 init_array）；成功 -> 旧实现 exit/fini 后释放，`generation++`，`READY`；
5. 任一步失败 -> 恢复旧导出表/槽位/座位/syscall 注册，`READY`，`stats.rollbacks++`；
6. 消费者若缓存了函数指针必须用 `KmodEpochEnter(provider)/Exit` 包住使用区间，否则替换期间
   的旧指针可能指向已卸载镜像（治理层以 epoch + 看门狗兜底；这是协作式 quiesce，不是抢占式）。
7. 座位提供者（`KMOD_MODF_SEAT_PROVIDER`）的**旧镜像不释放**：sched/heap 的座位调用
   在内核最热路径上，没有 epoch 包裹（不能每次调用都进治理层），热替换/卸载时释放旧镜像
   存在 UAF 窗口。代价是每次替换泄漏一份镜像（几十 KB）；座位仍回退到内核默认实现，
   模块状态、引用计数与统计不变。

trusted 组件 .ko（manifest 名 kernel.*，从 modules.saf 加载）不允许外部同名
热替换/卸载：`KmodGovUnload` 对 `KMOD_MODF_TRUSTED` 返回 POLICY，避免运行期
把内核依赖的组件换掉。宿主测试仍用非保留名合成组件验证 builtin→.ko takeover 的
失败回滚路径；现网可替换的是座位策略（random/sched/alloc）与固定 syscall 探针
实现（vendor.* demo）。

## 11. 卸载与引用计数

- 硬门禁：`refcount==0`（无消费者导入边）且 `manifest.flags & KMOD_MF_UNLOADABLE`；
- 有消费者 -> `KMOD_ERR_BUSY`；未声明可卸载 -> `KMOD_ERR_POLICY`；Tier 0 核心与
  trusted 组件 .ko 永不卸载；
- 卸载流程：quiesce + epoch 排空 -> 撤销座位/syscall 导出 -> exit/fini -> 解绑/释放；
  座位提供者的镜像按 §10.7 保留（不释放）；
- 正在执行的 syscall/座位调用通过 epoch 排空；看门狗超时 -> 放弃卸载并恢复 READY。

## 12. 观测面

- 串口日志统一前缀 `[kmod]`（池/拓扑/事务/回滚/热替换/座位/syscall 逐条可审计）；
- `KmodDump()`：模块表（state/tier/caps/refcount/epoch/deps/consumers）、图边、统计计数；
- syscall 29 `SYSCALL_KMOD_INFO`：用户态只读快照（`kmod_sysinfo_t` + records）；
- syscall 22 `SYSCALL_MKDIR`（`mkdir`，固定契约）：`mkdir(path, mode)` → 0/负
  errno；当前仅 ext4（`ext4_dir_mk`，幂等），供 Setup 创建 `/mp/system`
  目录树；SAF/FAT 返回 `-ENOSYS`；
- syscall 31 `SYSCALL_CHILD_EVENT`（`child_event`，固定契约）：从当前进程的
  child-exit ring 取一条 `{int32 pid; int32 code;}` 到用户缓冲，返回 1/0/-EINVAL/
  -EFAULT；供 desktop 事件驱动回收客户端窗口（替代 500ms `sys_kill(pid,0)` 轮询）；
- 统计：loads/unloads/hotswaps/rollbacks/reject_cap/cycle/version/format/reloc/name/policy/
  busy/seat_swaps/syscall_binds/syscall_overrides/epoch_waits/budget_exceeded/selftest 通过数。

## 13. 构建与使用

当前构建入口是顶层 CMake（旧手写 Makefile 已退役）；命令、目标名与配置口径见
[build-cmake-menuconfig.md](build-cmake-menuconfig.md)。模块侧流水线：

```sh
# Release（默认，CONFIG_BUILD_DEBUG=n）
cmake -S . -B build -G Ninja
cmake --build build --target kernel -j2     # 内核 + 组件/demo .ko + modules.saf
cmake --build build --target iso  -j2

# Debug（CONFIG_BUILD_DEBUG=y，独立 build-debug 目录）
cmake -S . -B build-debug -G Ninja -DSKY_CONFIG_FILE="$PWD/config/debug.config"
cmake --build build-debug --target kernel -j2
cmake --build build-debug --target iso  -j2
```

* `modules.saf` 由打包工具以 **SAF v2 扁平键值索引格式** 产出（无目录树；FNV-1a 64
  哈希 + 开放寻址桶表按名查找），内核 ingest 只接受该 v2（`SAF2ARCH`），不再兼容旧
  v1 目录树归档；
  格式与体积/耗时口径见 [saf-format.md](saf-format.md)。
* ISO 构建把全部 `.ko` 打成 `/boot/modules.saf`，`res/skyboot.cfg` 只挂这一个 module。
* 内核启动路径：`KmodInit` → `KmodBootIngest`（解析 `modules.saf`）→
  `KmodSafIngest` 入池 → `KmodBootLoad`（`KMOD_MF_BOOT`）。

### 13.1 DEBUG 门控：自检与 demo 在 Release 下不加载/不执行

`CONFIG_BUILD_DEBUG`（menuconfig 键，默认 `n`）控制调试与诊断内容是否进构建、
是否在启动期执行：

| 内容 | Release（`CONFIG_BUILD_DEBUG=n`） | Debug（`CONFIG_BUILD_DEBUG=y`） |
|---|---|---|
| `KMOD_SELFTEST` 内核自检（拓扑/引用计数/回滚/热替换/座位/共享服务/跨 .ko 解析等） | **不编入、不执行** | 完整编入，`sti` 前单线程跑完，串口报 `KMOD_SELFTEST PASS n/n` |
| demo / 扩展 `.ko`（`vendor.demo.*`、负向 `badinit/badcap/cycle_*` 等） | **不加载进启动事务**，不参与 BOOT 拓扑 | 完整入池，可由 `KdllInject` 注入并被自检用例拉起 |
| 其他诊断打点 / 断言 / 调试符号 | 关部分优化之外的诊断路径按 Release 裁剪 | 保留，带调试符号与断言 |

> 门控的具体编译宏、模块清单与裁剪点由 DEBUG 门控线在内核/组件源码落地；
> 本节描述的是对外行为口径。`config/debug.config` 是 Debug 预设配置文件（`CONFIG_BUILD_DEBUG=y`），
> 与 `res/scripts/test/qemu_smoke.sh --require-selftest` 配套使用（见 [tests.md](tests.md)）。

`.ko` 作者最小示例：

```c
#include <kmod/kmod_module.h>
KMOD_IMPORT_FN(kprintf_, int, (const char *, ...), "kernel", "kprintf_", "kernel.log.v1");
KMOD_IMPORT_KLIB(klib);   /* 或直接用 extern "C" 调用 strlen/snprintf_ 等直接符号 */
static int32_t my_init(void)
{
    char buf[32];
    klib->snprintf_(buf, sizeof(buf), "strlen=%u", (unsigned)klib->strlen("x"));
    kprintf_("hello .ko: %s\n", buf);
    return KMOD_OK;
}
static void my_exit(void) {}
KMOD_EXPORT_FN(my_fn, "vendor.me.v1", 1);
KMOD_MANIFEST("vendor.demo.me", "1.0.0", KMOD_TIER_IMPL, KMOD_MF_BOOT|KMOD_MF_UNLOADABLE,
              KMOD_CAP_LOG, my_init, my_exit);
```

## 14. 测试与验证

| 层 | 内容 |
|---|---|
| 宿主测试 `tests/kmod` | 加载器正/负向 + 2000 次随机 fuzz(ASAN)、拓扑 DAG/环/版本/命名、能力策略、syscall/座位、治理事务（见 `tests/kmod/`）；由 CTest 注册（`ctest --test-dir build`） |
| SAF 宿主测试 `saf_test` | 扁平 v2 归档打包/解析往返、FNV-1a 哈希与开放寻址桶查找/碰撞探测、顺序遍历、平铺解包、重复名/非法名/坏头/坏桶/CRC 校验（196 checks）；新增 SAF 套件一律由 CTest 覆盖，CI `host-suites` 的 `ctest` 步骤自动跑（套件名与注册方式以 `tests/CMakeLists.txt` 为准） |
| 内核自检（仅 Debug） | `KMOD_SELFTEST` 在 **Debug 构建**、`sti` 之前单线程跑完：引导拓扑/引用计数/依赖自动拉起/环拒绝/能力拒绝/init 失败回滚/随机座位热替换与失败回退/syscall 命名空间与覆写/卸载清理/调度策略座位/分配策略座位/Tier0 共享服务/统一 DynModule 注入/跨 .ko ELF 符号解析等；串口输出 `KMOD_SELFTEST PASS n/n`。**Release 构建不编入、不执行自检**（见 §13.1） |
| QEMU 无头门禁（Release 冒烟） | Release ISO 用 `res/scripts/test/qemu_smoke.sh` 默认口径冒烟：等待 `desktop ready`（或 `--no-desktop` 等待 BOOT 模块就绪），拒绝 `STALL WATCHDOG`/`PANIC`/`Unhandled Exception`/`SYSTEM HALTED`；**不传 `--require-selftest`，不要求自检 PASS 行** |
| QEMU 自检门禁（Debug） | Debug ISO 用 `qemu_smoke.sh --require-selftest`：除 Release 冒烟的致命模式检查外，额外断言 `KMOD_SELFTEST PASS n/n` 与自检通过计数；配置走 `config/debug.config`，独立 `build-debug` 目录 |
| 构建门禁 | `modules-check`（`.ko` 段/重定位白名单）+ 内核构建零错误 + 宿主 CTest 套件全绿 |

## 15. 已知限制

1. 无内存隔离：模块与内核同地址空间；HHDM 直接映射为 RW 且未置 NX，模块镜像可执行。
   治理层降低误用风险，不构成安全沙箱（与 Linux 模块同一信任级）。W^X 因 HHDM 别名暂不可强制。
2. quiesce 是协作式的：模块必须按契约在消费导入槽时进入 epoch；恶意/错误模块可绕过。
3. `.ko` 只支持 x86_64 ET_REL 与有限重定位集；其他架构需补对应 `arch/<arch>/kmod/` 重定位后端。
4. `.ko` 不得调用未声明的外部符号；编译器生成的 `mem*` 引用由 `kernel.libc.v1` 兜底。
5. 能力策略表内置在 Tier 0 代码中（可信清单），尚无签名/加密校验链；生产化需要镜像签名绑定。
6. 热替换的"状态迁移"由模块 `quiesce/drain` 自行实现；内核只提供时序与回退，不迁移业务状态。
7. 既有并发风险（pre-existing，非 kmod 引入）：`file_cache_tick` 在 PIT IRQ 上下文持文件
   缓存锁做较重工作，与 VMM/heap 锁存在跨核 AB-BA 窗口（高负载 QEMU 下概率性 STALL
   WATCHDOG）。kmod 的缓解是把自检移到 sti 前单线程执行；根治方向见 kernel-components.md §11。
8. 异常处理路径若在已持 kprintf `ptf_lock` 时再次打印会自死锁（pre-existing）；本次通过
   IRQ 顺序 + 引导期 `cli` 规避，生产化建议 panic 输出走无锁串口旁路。
9. 组件壳已经是独立 .ko（modules.saf）；AHCI/NVMe/xHCI/USB/PS2 键鼠的实现也已迁入
   各自 .ko。剩余 driver/FS/net/sched/syscall 实现仍在 kernel 共享库，通过
   kernel.component.v1 导出。全量迁移的难点是共享状态/全局注册表、以及
   PMM/VMM/中断这类 bootstrap 环——这些必须留在 Tier 0。跨 .ko 符号表目前是
   `.out` 显式导出 + provider 先序，不是完整 ELF dlsym。
   `KdllInjectFile` 需要已挂载 VFS/当前进程上下文，未提供用户态 syscall 包装。
