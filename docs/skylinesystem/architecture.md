<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 架构与启动流程

## 1. 分层

```
┌────────────────────────────────────────────────────────────────┐
│  用户态 ELF（desktop.elf / hw.elf / helloworld）                │
│  programs/  —— 窗口管理器、控制台、合成器（MIT）                │
├────────────────────────────────────────────────────────────────┤
│  lib/  —— 独立 libc（printf/string/malloc/TTF）                 │
│  syscall 边界（syscalln.h，内核槽位）                           │
├────────────────────────────────────────────────────────────────┤
│  kernel（GPL-2.0-only）                                        │
│  ├─ 调度    schedule/  3EVDF、线程、信号、定时器                │
│  ├─ 内存    vmm/ mem/  4 级分页（5 级桩），PMM、SLUB、VMA       │
│  ├─ 并发    smp/  per-CPU、AP 唤醒、IPI                         │
│  ├─ 中断    interrupt/  GDT/IDT/ISR，LAPIC/IOAPIC/PIC          │
│  ├─ 文件    fs/  VFS（fd/fc），SAF、SkyExt4、SkyFAT             │
│  ├─ 驱动    drivers/  NVMe/AHCI、USB（xHCI）、PS/2、FB         │
│  ├─ 网络    net/  e1000 82574L + lwIP 已接通（DHCP/ping/TCP）   │
│  └─ 数据结构 klib/algorithm/ ART、RBTree、hashmap（改编）       │
├────────────────────────────────────────────────────────────────┤
│  SkylineBoot 引导器（BIOS + UEFI，SBP v1）→ 64 位直接执行        │
└────────────────────────────────────────────────────────────────┘
```

用户态和内核各占独立地址空间，只通过 syscall 打交道。也正因为这样，内核的 GPLv2 传不到 `programs/` 里的 MIT 代码上。

## 2. 目录布局

`kernel/src` 放 Tier 0 固定核心。驱动/文件系统/网络/调度的实现代码和 40 个组件壳子也都在 `kernel/modules` 下：实现编成共享库链进内核，壳子编成独立的 `.ko`。58 个 `.ko`（40 个组件 + 18 个示例）打进一个 **modules.saf**，由 SkylineBoot 按 `/boot/skyboot.cfg` 加载。内核里已经没有 `.kbuiltin` 组件表了。见 [kernel-dynlink.md](kernel-dynlink.md)、[kernel-modules.md](kernel-modules.md)、[kernel-components.md](kernel-components.md)。

| 路径 | 职责 |
|---|---|
| `boot/` | SkylineBoot 引导器：`common/` 公共层、`bios/` stage1/stage2、`uefi/` `BOOTX64.EFI`、`include/boot.h`；协议头在 `kernel/include/boot/skyboot.h` |
| `tools/` | 宿主构建工具：`mkfat`/`mkbootdisk` 生成启动镜像，`make_modules_saf`/`build_os_pkg` 打包内核模块与系统包 |
| `kernel/src/arch/<arch>/` | Tier 0 架构核心：`start.S/init.cpp`、`interrupt/`（GDT/IDT/ISR）、`vmm/`、`cpu/`、`simd/`、`schedule/`（调度核心和 syscall 入口）、`kmod/`（加载与治理） |
| `kernel/src/mem/` | Tier 0 内存机制：`pmm.cpp`（物理页）、`heap.cpp` / `new.cpp` / `new2.cpp`（SLAB/SLUB） |
| `kernel/src/klib/` | Tier 0 内核库：kprintf、串口、stallwatch、字符串、ART、hashmap、rbtree、队列 |
| `kernel/src/elf/` | Tier 0 用户 ELF 动态链接器（`elf_dyn.cpp`） |
| `kernel/src/flanterm/ print/` | Tier 0 控制台和打印后端 |
| `kernel/modules/common/` | 全架构共享实现：`acpi/`、`drivers/`、`fs/`（VFS/SAF/原创 skyext4/skyfat）、`net/`（lwIP）、`partition/`、`smbios/`；经 `kernel.component.v1` 导出给组件 `.ko` |
| `kernel/modules/<arch>/` | 架构实现加 `components/`（分类的 KCOMPONENT 壳 → 独立 `.ko`）、`dev/`（PCI）、`drivers/`（HPET）、`lapic/ ioapic/ pit/ rtc/ smp/`、`syscall/` |
| `kernel/modules/loadable/` | 18 个可重定位 `.ko` 示例/扩展，打进 modules.saf |
| `kernel/include/` | 共享头：Tier 0 契约、kmod ABI、组件接口 |
| `programs/` | 用户态：`desktop/`（窗口管理器和合成器）、`helloworld*/` |
| `lib/` | 用户态 libc（`stdc/`、`graphic/`、`base/`） |
| `ablib/` | 手写热路径 libc 原语（memcpy/memset，AVX/AVX2 分派） |
| `res/scripts/` | QEMU 启动脚本（Linux / WSL / Windows）；`res/skyboot.cfg` 是 SkylineBoot 的默认配置 |

`lwip`、`flanterm`、`stb_truetype` 和 SAF 归档格式是第三方移植，不是原创；SkyExt4 与 SkyFAT 是本仓库重写的原创实现，旧的 lwext4 和 FatFs 目录已经删除。lwIP 是真接通的：e1000 驱动加 DHCP、ICMP ping、TCP，见 [docs/network.md](network.md)。

## 3. 启动顺序

### 引导阶段（第 0 层）

固件先把控制权交给 SkylineBoot：BIOS 走 `stage1` → `stage2`，UEFI 直接跑 `BOOTX64.EFI`。它在控制台画启动菜单，读 `/boot/skyboot.cfg`，从 FAT/ISO 卷加载 `/boot/kernel` 和 `/boot/modules.saf`（还有入口里列出的其他模块），建好 4 级页表、恒等映射、HHDM 和 AP 停泊页，然后按 SBP v1 交接。协议细节、低内存布局和 Multiboot1/2 兼容路径单独写在 [skylineboot.md](skylineboot.md)。

`kernel/src/arch/x86_64/init.cpp` 里的 `x86_64_init()` 分两层跑。

第 1 层：Tier 0 固定核心。内联代码，这部分没法模块化。

```text
cli（组件图初始化全程外部中断保持关闭）
  → 串口输出就绪
  → SSE
  → GDT / 写 KERNEL_GS_BASE / IA32_GS_MSR（per-CPU 指针）
  → IDT
  → FPU（不支持就 hcf）
  → PMM（物理页）
  → VMM（内核页表，4 级映射；5 级路径编掉了）
  → SLAB → SLUB kmalloc（16..1024 B）→ SLUB 自检
  → simd_cpu_init(0)                              ← XSave/AVX 特性探测
  → enable_smep_smap()                            ← 按 CPUID 开 SMEP/SMAP + EFER.NXE
  → syscall_init()                                ← MSR_LSTAR / 固定 syscall 入口 + 治理哨兵
  → KmodInit()                                    ← 注册表/能力/席位/syscall 契约表
                                                  → KdllInit() 常驻核心服务
```

第 2 层：DynModule 图。SkylineBoot 通过 SBP v1 把 `/boot/modules.saf` 放进 `skyboot_info.modules[]`；`main.cpp` 的 `GetBootModuleCount()`/`GetBootModuleInfo()` 把它交给 kmod 层，`KmodSafIngest()` 解析归档（当前 `modules.saf` 为 **SAF v2 扁平键值索引格式**，仅接受 `SAF2ARCH`/version=2，无目录树或 v1 兼容分支），把镜像里的 `.ko` 全注册进镜像池（`kernel.*` 标可信）。然后 `KmodBootLoad()` 按提供者优先的顺序加载 BOOT 模块（治理自动拉依赖），每个走绑定 → 应用 → 初始化。

```text
kernel.arch.acpi → kernel.arch.apic → kernel.time.pit/hpet/rtc → kernel.fs.cache
  → kernel.arch.smp → kernel.sched.core → kernel.dev.core → kernel.pci.core
  → kernel.driver.{ahci,nvme,xhci,e1000} / kernel.input.ps2.{kbd,mouse}
  → kernel.fs.vfs → kernel.pci.enumerate → kernel.block.core → kernel.fs.ext4/fatfs
  → kernel.fs.rootfs → kernel.arch.irq → kernel.display.fb
  → kernel.sched.install → kernel.sched.policy.eevdf / kernel.alloc.policy
  → kernel.syscall.{file,proc,mem,info,time,dev,random}
  → kernel.net.netdev → kernel.net.lwip → kernel.user.init
```

之后任何时候都能用 `KdllInject()` 按名注入 DynModule（`kernel.dynlink.v1`）；见 [kernel-dynlink.md](kernel-dynlink.md)。`KMOD_SELFTEST` 只在 **Debug 构建**（`CONFIG_BUILD_DEBUG=y`）编入并在 `sti` 之前单线程跑完；Release 构建不编入、不执行自检，demo/扩展模块也不进启动事务（门控口径见 [kernel-modules.md §13.1](kernel-modules.md)）。接着 Tier 0 收尾：

```text
PrintFSERIAL=1 → sys_sysinfo_init() → sti
  → 给 BSP 和其它 CPU 发 SCHED_VEC IPI（调度器正式接管）
  → BSP 进 hlt 死循环
```

### 三个值得记住的启动坑

1. PIT 处理程序还没就位之前，IRQ0 不能开罩。所以图里把 `IOAPIC::RemapIRQ(IRQ0→vec32)` 单独放在自己的组件 `kernel.arch.irq` 里（依赖：apic、time.pit、arch.smp），`x86_64_init` 开头就是 `cli`。否则一条乱入的 IRQ 会在 kprintf 握着 `ptf_lock` 的时候落进「未处理 IRQ → 打印」的路径，递归自死锁看起来就像随机卡启动。
2. 引导栈比老那串写死的调用链更深，因为组件图加上日志本身就深。`start.S` 在 `.bss` 里显式开了 64 KiB 的 `__boot_stack`，不再信引导器留下的栈。
3. 初始化线程入队之前必须先 `cli`。要是中断驱动的调度在它刚入队就选中了它，RIP 会落在一份没填完的上下文上，机器当场就死。

### 启动里程碑耗时（SAF v2 扁平化轮次，历史基线）

下表为 SAF v2 扁平化轮次的改前/改后对照，**不是当前最新结论**；最新一轮实测见
下文「提速轮次最新实测（7335f9ac / f58733f6）」小节与
[boot-speed-2026-12.md](boot-speed-2026-12.md)。

下表串口里程碑以 HEAD `0f358c25` 为改前基线，改后为扁平 SAF v2 哈希索引 + 模块加载
优化落地后的 Release 构建（`CONFIG_BUILD_DEBUG=n`）。测量口径：QEMU
`-machine q35 -cpu max` 默认 TCG 软件模拟，带 `disk.img`，串口里程碑时间戳；改前/改后各
3 次冷启动，表中为范围。

| 里程碑 | 改前（HEAD 0f358c25，v1 树形 + 60 `.ko`） | 上一轮改后（扁平 v2 哈希索引 + 42 `.ko` + 加载优化） |
|---|---|---|
| `arch_init` | 0.80–0.82 s | 0.46–0.54 s |
| `kmod_init`（`KmodInit` 起点） | 0.87–0.89 s | 0.51–0.60 s |
| `saf_ingest`（`KmodSafIngest` 解析入池） | 1.17–1.21 s | 0.56–0.66 s（中位 0.61 s） |
| `kmod_boot_done`（BOOT 模块加载完成） | 4.69–4.86 s（中位 4.78 s） | 3.58–3.91 s（中位 3.73 s） |
| `desktop_ready` | 25.7–31.0 s（旧测） | 23.1–26.3 s（上一轮口径，非最新） |

> 体积口径：`modules.saf` 从 8,674,008 B / 60 `.ko` 降至 1,548,536 B / 42 `.ko`；
> 串口日志从 975–978 行 / 72.5–72.8 KB 降至 508–509 行 / 36.6–36.9 KB。`desktop_ready`
> 属用户态与宿主调度噪声较大，仅作参考；内核 `saf_ingest` 中位约 -48%，
> `kmod_boot_done` 中位约 -22%。
> 详细 SAF 布局与证据见 [saf-format.md](saf-format.md)；DEBUG 门控对自检/demo 的裁剪
> 影响启动路径，见 [kernel-modules.md](kernel-modules.md)。

### 提速轮次最新实测（7335f9ac / f58733f6）

提交 `7335f9ac`（BIG CHANGE:SPEED）与 `f58733f6`（aarch64 Welcome 白名单修复）落地后，
启动耗时从改前基线约 24.8 s 压到约 2.3 s。同一 QEMU TCG 口径下最近实测：宿主墙钟中位
`desktop_ready` **2.266 s**、总时长中位 **2.288 s**，guest 内 `[perf] desktop ready`
打点 **745–880 ms**，串口日志收缩到 **108 行 / 5.7 KB**，启动预算门禁 ≤5 s。

提速来源为启动安静模式（`kernel/src/klib/kprintf.cpp` 的 `g_log_boot_quiet` 默认开启，
白名单放行门禁/错误/致命行，INFO/DEBUG 与噪声行抑制）、只读 ELF 镜像缓存
（`kernel/src/elf/elf_image.cpp`，`/mp/libsky.so` 与 `luajit.so` 不再重复读盘），以及配套的
动态链接器可重入化与桌面 spawn 失败回滚。机制、源码路径与分轮历史基线见
[boot-speed-2026-12.md](boot-speed-2026-12.md)。

## 4. 地址空间与安全

- 内核从 `skyboot_info->hhdm_offset` 拿 HHDM 偏移（SkylineBoot 当前固定传 `0xffff888000000000`）；早期启动打 `HHDM OFFSET`。
- 内核在 Release 构建下用 GCC `-fPIE -fno-plt -mcmodel=large` 编译、GNU ld `-pie -Bsymbolic` 链接。SkylineBoot 处理 `R_X86_64_RELATIVE`、`R_X86_64_64`、`R_X86_64_GLOB_DAT` 重定位，并从 2 MiB×256 个槽位里随机挑一个 slide；QEMU 实机日志里出现过 `slide=0x7e00000`。`make kaslr-check` 仍用来确认没有残留 32 位绝对重定位。
- 用户态和内核地址空间分开。`enable_smep_smap()` 开 SMEP 和 SMAP（内核访问用户页要显式开关），CPUID 允许的地方设 EFER.NXE；`safe.cpp` 在早期置 `CR0.WP` 让只读页对内核态也生效，CPUID.7.0:ECX bit 2 置位时再开 `CR4.UMIP`。内核只读段和 NX 段按页表权限映射。
- 用户态 W^X 在 ELF 加载后按段的 `p_flags` 执行：不可写段去掉 W，不可执行段加 NX。
- `ua.cpp` 里的用户/内核拷贝校验 MM_USER 和 4 级用户半区上界。在那之前用户态能经 HHDM 别名读写任意物理内存；这个口子堵死了。
- 权限模型直说：没有 uid/gid，没有权限位，没有 chmod/access。这是单用户系统，敏感操作走进程级信任位 `IsTrusted`（kill、exec、跨进程 mmap）。见 [fc-semantics.md](fc-semantics.md) 和 [syscall.md](syscall.md)。