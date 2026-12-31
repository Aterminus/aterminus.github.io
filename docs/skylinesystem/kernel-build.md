<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 内核组件构建说明

> 面向两类读者：想把内核/组件改动构建出来并验证的人，以及想新增一个内建组件或
> `.ko` 的人。文中所有命令、路径、段名、宏行为均对应本仓库当前的
> `kernel/Makefile`、`kernel/linker-x86_64.ld`、`kernel/include/kmod/*`、
> `boot/Makefile` 与顶层 `Makefile`。
>
> 相关文档：[kernel-components.md](kernel-components.md)（组件清单/迁移状态）、
> [kernel-modules.md](kernel-modules.md)（kmod ABI/治理/加载器）、
> [kernel-dynlink.md](kernel-dynlink.md)（DynModule / modules.saf 统一模型与注入）、
> [skylineboot.md](skylineboot.md)（引导器构建、配置与镜像布局）。

## 0. 三条流水线

构建分成三条互相独立、最终被同一 ISO/SAF 打包的流水线：

1. **kernel 共享实现库**：`kernel/src` 的 Tier 0 + 尚未迁出的
   `kernel/modules/**` 实现代码，用内核编译参数编进镜像。内核导出
   260 个符号，其中 **197 个** `kernel.component.v1` 由构建期生成的
   `.kout` 表提供：`kernel/Makefile` 在链接前用 `nm` 扫描组件 `.ko`
   的未定义符号，生成 `obj-<arch>/generated/component_exports.S`（每条记录
   `.quad <symbol>`，地址由最终链接重定位），不再提交符号清单源码；已被
   其他 `.ko` 定义的符号会跳过，交给跨 .ko 解析。
2. **组件 .ko**：`kernel/modules/x86_64/components/**` 用
   `-DKMOD_COMPONENT_AS_KO=1` + `-fno-pic -mcmodel=large` 编成 40 个独立 ET_REL
   `.ko`；`KCOMPONENT_*` 映射到 `.kmod_manifest`/`.in`/`.out`。实现文件
   由 `modules/mcr/<component>.sources` 追加链接进同一个 `.ko`（AHCI、NVMe、
   xHCI/USB、PS/2 键鼠、e1000+lwIP 胶水、原创 SkyExt4、原创 SkyFAT、
   syscall.{file,proc,time,mem,random,dev,info}、display.fb、dev.core、block.core、
   lwIP 协议栈、file-cache core、ACPI 解析/MADT、RTC、
   fd_manager core、HPET、LAPIC/IOAPIC、sched_bench 已迁）。
3. **demo .ko + SAF**：`kernel/modules/loadable/*.cpp` 编成 18 个 demo/扩展
   `.ko`；`make modules-saf` 用 `tools/bin/make_modules_saf` 把 58 个
   `.ko` 打进一个 `bin-x86_64/modules.saf`。SkylineBoot 只加载这个 SAF；启动时
   `KmodSafIngest` 解析入池，`KmodBootLoad` 按依赖拓扑加载 43 个 BOOT 模块。

引导器是另一条独立流水线：`make boot` 调用 `boot/Makefile`，用 `gcc`、`nasm`、
GNU `ld`、`objcopy` 和 `x86_64-w64-mingw32-ld` 生成 BIOS 的 `skyboot-bios.bin` 与 UEFI 的 `BOOTX64.EFI`；
顶层 ISO/HDD 目标再把它们和内核、`modules.saf`、`skyboot.cfg` 装进镜像。细节见
[skylineboot.md](skylineboot.md)。

> 关键点：依赖拓扑排序发生在启动期，不是构建期。组件 .ko 的 manifest/.in/.out
> 和 trusted 标记在加载时校验；kernel 实现符号通过 .kout 表在重定位时回填，
> 已迁入其他 .ko 的符号由 `.out` 表 + `.kmod_dep_names` provider 先序解析。
>
> 构建顺序固定为：组件 .ko → 内核（链接前生成 .kout 导出表）→ demo/SAF。
> 修改 kmod 结构体头后必须 clean build，否则部分目标文件仍是旧布局。

## 1. 构建入口与命令

### 1.1 顶层命令（推荐）

```bash
# 完整构建：clean + SAF 用户态打包 + 可选 x86mem + disk.img(缺失时) +
#          lib + programs + 内核 + .ko + 引导器 + ISO + os.pkg
make cm

# 增量构建：内核 + .ko + 引导器 + ISO（复用已存在的 disk.img / programs.saf）
make SkylineSystem-x86_64.iso -j4

# 只构建内核 + .ko，不出 ISO
make kernel

# 只构建 SkylineBoot（BIOS + UEFI 产物到 boot/build/）
make boot

# 生成 BIOS + UEFI 可启动的硬盘镜像（MBR stage1 + FAT32 ESP）
make all-hdd
```

> 首次构建会执行 `kernel-deps` 目标里的 `kernel/get-deps`，检查树内 vendored
> 依赖（lwIP、flanterm、`kernel/include/boot/skyboot.h` 等）是否
> 齐全；不再下载外部引导器。全树默认工具链是 GCC 和 GNU binutils：内核、模块、
> 引导器都用 `gcc`/`g++`/`ld`，另外需要 `nasm`、`objcopy` 和 `x86_64-w64-mingw32-ld`
> （CI 装 `binutils-mingw-w64-x86-64`）。

### 1.2 内核目录命令

```bash
cd kernel
make SS_BUILD_DIR="$(cd .. && pwd)" components     # 40 组件 .ko（含实现文件）
make SS_BUILD_DIR="$(cd .. && pwd)"        # 内核镜像（Tier0 + 未迁实现库）
make SS_BUILD_DIR="$(cd .. && pwd)" modules        # 18 demo + 40 组件 .ko
make SS_BUILD_DIR="$(cd .. && pwd)" modules-saf    # 58 .ko -> bin-x86_64/modules.saf
make SS_BUILD_DIR="$(cd .. && pwd)" modules-check  # 58 .ko 重定位白名单自检
make SS_BUILD_DIR="$(cd .. && pwd)" DEBUG=1        # 非 KASLR 调试构建（GDB 地址=链接地址）
make SS_BUILD_DIR="$(cd .. && pwd)" kaslr-check    # 检查 R_X86_64_32/32S 绝对重定位是否清零
make clean                                          # 删除 bin-*/obj-*
```

引导器目录另有 `make -C boot`（构建 `stage1.bin`、`skyboot-bios.bin`、`BOOTX64.EFI`）
和 `make -C boot clean`。

> 直接 `cd kernel && make` 时必须显式传 `SS_BUILD_DIR=<仓库根绝对路径>`；
> 顶层 Makefile 会自动处理并 export。

### 1.3 产物位置

| 产物 | 路径 | 说明 |
|---|---|---|
| 内核镜像 | `kernel/bin-$(KARCH)/kernel` | PIE（默认，KASLR 随机 slide）或 DEBUG 固定地址构建；无 `.kbuiltin` 组件表 |
| demo `.ko` | `kernel/bin-$(KARCH)/modules/*.ko` | 18 个 ET_REL demo/扩展 |
| 组件 `.ko` | `kernel/bin-$(KARCH)/components/**/*.ko` | 40 个 ET_REL 组件 |
| SAF 归档 | `kernel/bin-$(KARCH)/modules.saf` | 58 个 .ko 的单一 SkylineBoot 模块 |
| 引导器 | `boot/build/stage1.bin`、`skyboot-bios.bin`、`BOOTX64.EFI` | BIOS 与 UEFI 引导产物，`make boot` 生成 |
| ISO | `SkylineSystem-$(KARCH).iso` | 混合镜像：内核 + modules.saf + SkylineBoot + 配置 + 可选 programs.saf |
| HDD 镜像 | `SkylineSystem-$(KARCH).hdd` | MBR stage1 + 64 MiB FAT32 ESP，`make all-hdd` 生成 |
| 用户程序盘 | `disk.img`（ext4，2 GB） | desktop/DOOM 等，`make cm` 在缺失时创建 |

ISO 内部布局：`/boot/kernel`、`/boot/modules.saf`、`/boot/skyboot.cfg`、
`/boot/skyboot-bios.bin`（BIOS El Torito 引导镜像）、`/boot/efiboot.img`（内含
`/EFI/BOOT/BOOTX64.EFI` 的 FAT12 El Torito 镜像）、`/EFI/BOOT/BOOTX64.EFI`，
以及存在时拷入的 `/boot/programs.saf`。

## 2. 组件 .ko（原 Tier 1）如何构建

### 2.1 源文件发现：`find_sources` / `find_module_sources` / 组件 KO 列表

`kernel/Makefile` 用两条递归 `find` 规则收集源文件（无需手工列文件）：

```make
# Tier 0：src/**（排除 arch） + src/arch/$(KARCH)/
define find_sources
  ... find src -type f -name "*.<ext>" -not -path "*/arch/*" ...
  ... find src/arch/$(KARCH) -type f -name "*.<ext>" ...
endef

# 共享实现库：排除 components/ 与 dosvm/（它们走独立 .ko）
define find_module_sources
  ... find modules/common -type f -name "*.<ext>" -not -path "*/components/*" ...
  ... find modules/$(KARCH) -type f -name "*.<ext>" \
        -not -path "*/components/*" -not -path "*/dosvm/*" ...
endef

# 组件壳 .ko 源（40 个）
KMOD_COMPONENT_SRCS := $(shell find modules/$(KARCH)/components -name "*.cpp") \
                       $(wildcard modules/$(KARCH)/dosvm/*.cpp)
```

扩展名覆盖 `.c`、`.cpp`、`.S`、`.asm`。对象路径约定：

- `kernel/src/.../foo.cpp` → `obj-$(KARCH)/.../foo.cpp.o`
- `kernel/modules/common/fs/fc.cpp` → `obj-$(KARCH)/modules/common/fs/fc.cpp.o`
- `kernel/modules/x86_64/components/fs/fs_vfs.cpp` →
  `obj-$(KARCH)/component-ko/x86_64/components/fs/fs_vfs.cxx.o` →
  `bin-$(KARCH)/components/x86_64/components/fs/fs_vfs.ko`

对应的编译规则分别打印 `C++`/`[MOD-C++]` 等前缀。新增文件不需要改 Makefile，
只要放在上述目录内。

### 2.2 编译参数

共享实现库与 Tier 0 共用 `KCFLAGS/KCPPFLAGS`；组件壳 .ko 用
`KMOD_CXXFLAGS + -DKMOD_COMPONENT_AS_KO=1`（`-fno-pic -fno-pie -mcmodel=large`，
绝对地址重定位）。共享实现库的编译参数：

- `gcc`/`g++`，C 用 `-std=gnu17`，C++ 用 `-std=gnu++17`，freestanding
- `-nostdinc -ffreestanding -fno-stack-check -fno-lto`
- `-ffunction-sections -fdata-sections`（配合链接期 `--gc-sections`）
- `-O2 -g3`，`-Wall -Wextra`
- Release：`-fPIE -fno-plt -mcmodel=large`，GNU ld 链接加 `-pie -Bsymbolic`，配合 SkylineBoot 的随机 slide 启用 KASLR；`DEBUG=1`：`-fno-PIC -mcmodel=kernel`，非 PIE，地址固定
- include 路径：`kernel/include`、`ablib`、`lib/include`、`fakestdlib` 等

### 2.3 组件宏在编译期生成的段（AS_KO 模式）

一个组件是一个 TU，通常位于
`kernel/modules/x86_64/components/<类别>/<组件>.cpp`，形如：

```cpp
#include <kmod/kmod_component.h>

KCOMPONENT_BEGIN(fs_vfs, "kernel.fs.vfs", "1.0.0", KMOD_TIER_POLICY,
                 KMOD_MF_BOOT,
                 (uint64_t)(KMOD_CAP_FS | KMOD_CAP_LOG | KMOD_CAP_MEM_ALLOC),
                 0, "VFS core: fs registry + path resolve + fd file ops",
                 comp_fs_vfs_init, comp_fs_vfs_exit, 0, 0, 1000u, 200u)
KCOMPONENT_IMPORT_FN(fs_vfs, kprintf_, int, (const char *, ...),
                     "kernel", "kprintf_", "kernel.log.v1")
KCOMPONENT_DEPENDS(fs_vfs, "kernel.dev.core", dev_core)   /* 纯拓扑依赖 */
KCOMPONENT_EXPORT_CONTRACT(fs_vfs, KMOD_CONTRACT_VFS_V1, g_vfs_ops, 1)
KCOMPONENT_END(fs_vfs)
```

在 `-DKMOD_COMPONENT_AS_KO=1` 下，`KCOMPONENT_*` 被映射成模块宏，产生：

| 生成物 | 所在段 | 作用 |
|---|---|---|
| `static kmod_manifest_t` | `.kmod_manifest` | 名称/版本/类别/flags/能力/生命周期回调/预算 |
| 每条 `kmod_import_t` / `kmod_export_t` | `.in` / `.out` | 该组件的导入/导出条目 |
| 无 `.kbuiltin.*` 段 | — | 内核镜像里不再有静态组件表 |

- 所有条目带 `__attribute__((used, aligned(8)))`，避免 `--gc-sections` 回收；
- 组件 .ko 使用 `-mcmodel=large`，直接引用的 kernel 实现符号由构建期生成的
  `.kout` 表（`kernel.component.v1`）解析；
- 组件 .ko 的 syscall 导出指向 kernel 镜像内的实现函数，使用
  `KMOD_EXF_EXTERNAL` 标记，loader 跳过"导出地址必须在本镜像内"的检查。

### 2.4 链接：描述符表与内核导出表

内核链接命令：

```bash
ld <obj...> [x86mem/memops.o] -nostdlib -static -z max-page-size=0x1000 \
    -gc-sections -Bsymbolic -T linker-$(KARCH).ld [-pie] -o bin-x86_64/kernel
# release 构建追加 -pie（配合编译期 -fPIE -fno-plt -mcmodel=large）；
# 链接脚本把 .lrodata/.ldata/.lbss 一并归位并保留 PT_DYNAMIC/.dynamic，
# SkylineBoot 处理 R_X86_64_RELATIVE/64/GLOB_DAT 并在 2MiB×256 槽位中随机选 slide；
# DEBUG=1 构建不加 -pie，地址固定便于 GDB。
```

`kernel/linker-x86_64.ld` 仍保留 `.kbuiltin.*` 的 KEEP 与
`__kbuiltin_desc_start/end`（向后兼容/宿主测试），但组件壳不再编进内核，
所以该区间为空（start == end）。`.kout` 是真正的导出表：

```ld
.data : {
    *(.data .data.*)
    KEEP(*(.kbuiltin.in.*)) / KEEP(*(.kbuiltin.out.*)) / KEEP(*(.kbuiltin.desc))
    . = ALIGN(8); __kout_start = .; KEEP(*(.kout)); __kout_end = .;
} :data
```

- `.kout` 当前 260 项：mem/log/epoch/libc/time/klib/sync/algo/dynlink
  + 197 项 kernel.component.v1；
- 197 项由 `tools/bin/gen_component_exports` 在**构建期**从 40 个组件
  .ko 的未定义符号生成：`kernel/Makefile` 在链接前把它写成
  `obj-<arch>/generated/component_exports.S`，每条记录 `.quad <symbol>`，
  地址由最终链接重定位；仓库里不再保存符号清单源码。已被其他 `.ko`
  定义的符号会被跳过（例如 HID 键盘回调、`keyboard_feed_byte`），
  交给跨 .ko `.out` 解析；
- 链接后建议执行 `kaslr-check`：`readelf -r` 中不允许残留 `R_X86_64_32/32S`。

### 2.5 启动期：SAF 如何变成组件图

```text
KmodInit()                 # 注册表/能力/座位/syscall 契约表/KdllInit
KmodBootIngest()           # 扫描 SkylineBoot module: /boot/modules.saf
  └─ KmodSafIngest()       # 解析扁平 SAF v2 哈希索引，Release 42 / Debug 60 个 .ko 入池
       └─ kernel.* → trusted=true（保留名/能力/固定 syscall 槽）
       └─ vendor.* → trusted=false（STRICT 能力策略）
KmodBootLoad()             # Release 42 / Debug 60 个 BOOT 模块
  └─ KmodGovLoad() 逐模块：依赖闭包 → 拓扑排序 → bind/apply/init
       └─ provider="kernel" 查 .kout（contract/ABI/size 校验）
       └─ provider=组件 .ko 查其 .out
```

串口日志（正常）：

```text
[kmod] saf: 58 .ko accepted, 0 rejected (size=3768952)
[kmod] loaded kernel.arch.acpi@1.0.0 ...（38 条 kernel.*）
[kmod] boot load: 43 requested, 43 ready, 0 failed
```

失败时（坏 manifest/契约、缺 provider、环、init 失败、能力拒绝）会整批回滚。

## 3. relocatable DynModule（原 Tier 2 `.ko`）如何构建

### 3.1 源码与目标

- 源码：`kernel/modules/loadable/*.cpp`（每个文件一个模块，不递归）。
- 编译：`obj-$(KARCH)/loadable/<name>.cxx.o`。
- 链接：`ld -m elf_x86_64 -r` → `bin-$(KARCH)/modules/<name>.ko`（ET_REL，可重定位）。
- 平台：当前仅 x86_64；其它架构的 `modules` 目标打印 skipped。

### 3.2 专用编译 flags（不能与内核镜像混用）

```make
KMOD_CXXFLAGS := -std=gnu++17 -O2 -g \
    -fno-pic -fno-pie -mcmodel=large \
    -mno-red-zone -mno-sse -mno-sse2 -mno-80387 -mno-mmx \
    -fno-stack-protector -fno-stack-check -fno-lto \
    -fno-exceptions -fno-rtti -ffreestanding -nostdinc \
    -I kernel/include -isystem ablib/freestndchdrs/x86_64/include
KMOD_LDFLAGS := -m elf_x86_64 -r
```

原因：`.ko` 走"绝对地址 + 加载期回填"模型，必须 `-mcmodel=large` 且非 PIE；
内核镜像走 `-fPIE -fno-plt -mcmodel=large -pie` 的 GCC KASLR 模型。两套 flags 刻意分离，
混用会导致加载器拒绝的重定位类型。

### 3.3 宏生成的段

`kernel/include/kmod/kmod_module.h` 的宏生成：

- `.in`：`kmod_import_t` 数组（provider/symbol/contract/slot/abi 区间/flags）
- `.out`：`kmod_export_t` 数组（FUNC/DATA/CONTRACT/SEAT/SYSCALL/NAMESPACE）
- `.kmod_manifest`：256B `kmod_manifest_t`（含 init/exit/quiesce/drain 与预算）

所有段内对象必须非 const + `used` + 8 字节对齐，否则加载器按段大小
`size / sizeof(entry)` 解析时会失败。

### 3.4 构建后自检：`modules-check`

```bash
make -C kernel modules-check
# == kmod reloc check (allowed: R_X86_64_64/PC32/PLT32/32/32S) ==
[OK]   bin-x86_64/components/x86_64/components/arch/arch_acpi.ko
[OK]   bin-x86_64/modules/demo_hello.ko
...（58 个）
kmod reloc check OK
```

它用 `readelf -rW` 检查每个 `.ko` 的重定位类型是否都落在加载器白名单内。
加载器在运行时还会再次做结构/边界/manifest/符号解析校验，非法镜像整体拒绝。

### 3.5 ISO 打包与启动加载

顶层 `Makefile` 的 ISO 目标：

```bash
cp kernel/bin-$(KARCH)/kernel          iso_root/boot/
cp kernel/bin-$(KARCH)/modules.saf     iso_root/boot/modules.saf
cp res/skyboot.cfg                     iso_root/boot/skyboot.cfg
cp boot/build/skyboot-bios.bin         iso_root/boot/skyboot-bios.bin
cp boot/build/BOOTX64.EFI              iso_root/EFI/BOOT/BOOTX64.EFI
tools/bin/mkfat boot/build/efiboot.img 2949120 fat12 F /EFI/BOOT/BOOTX64.EFI \
        boot/build/BOOTX64.EFI
cp boot/build/efiboot.img              iso_root/boot/efiboot.img
test -f programs/programs.saf && cp programs/programs.saf iso_root/boot/
xorriso -as mkisofs -R -J -V SKYLINE \
        -b boot/skyboot-bios.bin -no-emul-boot -boot-load-size 4 -boot-info-table \
        -eltorito-alt-boot -e boot/efiboot.img -no-emul-boot -isohybrid-gpt-basdat \
        -o SkylineSystem-x86_64.iso iso_root
```

启动路径：

```text
SkylineBoot 读取 /boot/skyboot.cfg，加载 /boot/kernel 和该入口唯一的 module:
      /boot/modules.saf
  → 按 SBP v1 填 skyboot_info.modules[]，RDI 传 info 的 HHDM 指针
  → main.cpp GetBootModuleCount/Info 取得 SAF 原始镜像
  → KmodBootIngest() 识别 .saf，KmodSafIngest 解析扁平 v2 文件表与哈希桶
       → 每个 .ko Inspect + 登记到镜像池（kernel.* = trusted）
  → KmodBootLoad() 加载 Release 42 / Debug 60 个 KMOD_MF_BOOT 模块（依赖拓扑）
  → KmodElfLoadImage() 解析 .in/.out/.kmod_manifest、应用重定位，
      未定义符号按 .kout（含 kernel.component.v1）解析
  → governance：契约/版本/能力/依赖/回填/init（失败逆序回滚）
  → Debug 另保留 18 个非 BOOT/回归 demo 模块（合计 60 个），供 KmodLoadVersion / 热替换 / selftest 使用
```

注意：组件 .ko 与 demo .ko 都通过 `modules-saf` 自动进 SAF；`res/skyboot.cfg`
只挂一个 `module: /boot/modules.saf`，新增 `.ko` 后不需要改配置。新增组件壳后只需
重新 `make modules modules-saf`，再重新打 ISO（顶层 `make SkylineSystem-x86_64.iso`
会顺带跑 `make boot`）。

## 4. 组件 .ko vs demo .ko：差异速查

| 维度 | 组件 .ko（原 Tier 1） | demo/扩展 .ko（原 Tier 2） |
|---|---|---|
| 源码 | `modules/<arch>/components/**` + `dosvm/` | `modules/loadable/*.cpp` |
| 编译 | `KMOD_CXXFLAGS + -DKMOD_COMPONENT_AS_KO=1` | `KMOD_CXXFLAGS` |
| 链接 | GNU `ld -r`（ET_REL） | GNU `ld -r`（ET_REL） |
| 段 | `.kmod_manifest/.in/.out`（KCOMPONENT_* 映射） | 同样三段 |
| 装载 | modules.saf，trusted；43 个 BOOT 模块 | modules.saf；2 个 BOOT，其余按需 |
| 名称 | `kernel.*`（trusted 放行） | `vendor.*`（STRICT 白名单） |
| 能力 | 按清单直接授予 | STRICT 交集；未知模块拒绝 |
| syscall | 可注册固定槽 0..63 + 动态槽 | 动态槽/可 SWAPPABLE 覆写 |
| 卸载 | 拒绝（trusted 永不卸载） | 引用计数为 0 时 `KmodUnload` |
| 注入 | `KdllInject` 与普通 .ko 相同 | `KdllInject` |

## 5. 新增/修改组件的工作流

### 5.1 新增一个内建组件

1. 实现：把驱动/FS/服务实现放到
   `kernel/modules/common/<area>/` 或 `kernel/modules/<arch>/<area>/`。
2. 组件壳：在 `kernel/modules/<arch>/components/<category>/`
   新增一个 TU，写 `KCOMPONENT_BEGIN/END`：
   - 唯一 ID token 与组件名（如 `kernel.fs.myfs`）
   - 类别/flags/所需能力/描述
   - `KCOMPONENT_IMPORT*` 声明依赖的私有契约/provider 符号
   - `KCOMPONENT_EXPORT*` 声明对外导出的函数/数据/契约/座位/syscall
   - 生命周期回调（init 返回 `KMOD_OK` 才 READY；exit/quiesce/drain 可空）
3. 构建：无需改 Makefile；`make -C kernel modules modules-saf` 会自动把新
   组件壳编成 `.ko` 并打进 modules.saf。
4. 新实现符号：无需手工改导出清单；组件壳引用新的 kernel 实现函数/数据后
   直接重新构建，`kernel/Makefile` 会在链接前重新用 `nm` 扫描 .ko 并生成
   `obj-<arch>/generated/component_exports.S`。若单独 `make -C kernel`，
   请先确保组件 .ko 已构建（顶层 `make kernel` 会保证顺序）。
5. 验证：串口出现 `[kmod] loaded kernel.xxx` 与拓扑顺序，再跑
   `kmod_smoke.ps1`；文档在 [kernel-components.md](kernel-components.md) 补一行。

### 5.2 新增一个 `.ko`

1. 在 `kernel/modules/loadable/` 新增 `.cpp`（一个文件 = 一个模块）。
2. 用 `KMOD_IMPORT*` / `KMOD_EXPORT*` / `KMOD_MANIFEST` 声明；所需能力在
   `kernel/src/arch/x86_64/kmod/capability.cpp` 的 STRICT 可信清单登记。
3. `make -C kernel modules modules-check`。
4. `make modules-saf` 会自动把新 .ko 收进 modules.saf；`res/skyboot.cfg` 仍只挂
   `/boot/modules.saf`，不需要改配置。若 `KMOD_MF_BOOT` 启动自动加载，否则由
   selftest/`KdllInject` 按名加载。
5. 更新 `docs/kernel-modules.md` 的演示模块表（如新增 demo）。

### 5.3 修改现有组件/头文件时

- 只改组件 `.cpp`：增量 `make SkylineSystem-x86_64.iso -j4` 即可。
- 改头文件：注意 `kernel/Makefile` 只为 `.c/.S` 生成 header deps（`.d`），
  C++ 头文件依赖未跟踪。修改共享头后请 `make -C kernel clean`（或删除相关
  `obj-<arch>/` 对象）再构建，否则可能出现"改头文件不生效"的假象。
- 改 `KCFLAGS/KCPPFLAGS`/`DEBUG` 等构建参数：必须 clean 重建。
- 改组件宏/段名：同时检查 `linker-$(KARCH).ld` 的 KEEP 段与加载器段名常量
  （`kmod_abi.h` 的 `KMOD_SEC_*`）。

## 6. 验证门禁（构建后跑什么）

> 构建入口已切换为顶层 CMake；旧 `make` 命令仅为历史台账，当前口径以
> [build-cmake-menuconfig.md](build-cmake-menuconfig.md) 为准。

1. **内核/组件构建 + `.ko` 契约**：`cmake --build <build> --target kernel`，
   `modules-check` 目标做段/重定位白名单自检。
2. **宿主测试（CTest）**：`ctest --test-dir build --output-on-failure` 统一跑
   kmod 加载器/拓扑/能力/治理/组件模型/共享服务、SAF `saf_test` 等全部注册套件。
3. **QEMU 串口门禁（Release）**：默认 Release ISO 冒烟，不传 `--require-selftest`，
   不要求自检 PASS 行；等待桌面就绪并拒绝 STALL/PANIC/异常/HALTED。
4. **QEMU 自检门禁（Debug）**：`config/debug.config` + 独立 `build-debug` 目录构建，
   `qemu_smoke.sh --require-selftest` 额外断言 `KMOD_SELFTEST PASS n/n`。
   Release 下自检与 demo/扩展模块不编入启动事务、不执行（门控口径见
   [kernel-modules.md §13.1](kernel-modules.md)）。

历史口径（旧 Makefile + 旧 Release 全量自检时期的串口期望）：

```text
KMOD SMOKE: PASS
KMOD_SELFTEST PASS 14/14
[kmod] saf: 58 .ko accepted / kernel exports: 260
[kmod] boot load: 43 requested, 43 ready, 0 failed
```

## 7. 常见构建问题

| 现象 | 原因 / 处理 |
|---|---|
| `Please run the ./get-deps script first` | 首次构建未拉取依赖：`make kernel-deps` 或直接 `make cm` |
| 直接 `cd kernel && make` 报找不到 `kernel/include/...` | 缺 `SS_BUILD_DIR`：用 `make SS_BUILD_DIR="$(cd .. && pwd)"` |
| 改了头文件但行为没变 | C++ header deps 未跟踪：`make -C kernel clean` 后重建 |
| `.ko` 加载失败 `UNRESOLVED` | 组件壳引用了新的 kernel 实现符号但导出表没更新：确认先构建组件 .ko 再构建 kernel（顶层 `make kernel` 会处理；单独 `make -C kernel` 需先有 .ko），生成物在 `kernel/obj-<arch>/generated/component_exports.S`；demo 则改用 `.in` 导入 |
| `.ko` 加载失败 `reloc`/`modules-check FAIL` | 编译 flags 混用（误用内核 PIE flags）或新增重定位类型；使用 `KMOD_CXXFLAGS` |
| 新组件没出现 | 源码不在 `modules/<arch>/components/`；或没执行 `make modules-saf` |
| 启动 `prepare ... bad name` | 组件 .ko 未被 SAF 标记 trusted（manifest 名不是 kernel.*），或普通 .ko 冒用保留名 |
| 启动 `EXTERNAL export not allowed` | 普通 .ko 的导出指向 kernel 镜像；只有 trusted 组件可使用 `KMOD_EXF_EXTERNAL` |
| 组件 init 失败导致启动失败 | 查看 `[kmod] load ... transaction failed ... rollback`，确认依赖/能力/契约条件 |
| 新 `.ko` 不在池中 | 未执行 `make modules-saf`（SAF 才是 SkylineBoot 的加载入口） |
| STRICT 下 `.ko` 被拒 | 未在 `capability.cpp` 可信清单登记能力 |

## 8. 关键文件速查

| 文件 | 作用 |
|---|---|
| `Makefile`（根） | `cm`/`kernel`/`boot`/ISO/HDD/run/os-pkg/clean |
| `boot/Makefile` | SkylineBoot BIOS/UEFI 构建、`stage1.bin`/`skyboot-bios.bin`/`BOOTX64.EFI` |
| `boot/include/boot.h`、`kernel/include/boot/skyboot.h` | 引导器内部接口与 SBP v1 协议定义 |
| `kernel/Makefile` | `find_sources`/`find_module_sources`、编译/链接规则、`.ko`、`modules-check` |
| `kernel/linker-x86_64.ld` | `.kbuiltin.in/out/desc`、`.kout` 的 KEEP 与边界符号 |
| `kernel/include/kmod/kmod_abi.h` | ABI 版本、段名、结构体、Tier/flags/能力/契约常量 |
| `kernel/include/kmod/kmod_component.h` | 组件 `KCOMPONENT_*` 宏（默认 static；AS_KO 时映射为 .kmod_manifest/.in/.out） |
| `kernel/include/kmod/kmod_module.h` | `.ko` 作者宏（生成 `.in/.out/.kmod_manifest`） |
| `kernel/include/kmod/kmod_services.h` | Tier0 共享服务 ops 契约（klib/sync/algo） |
| `kernel/src/arch/x86_64/kmod/builtin.cpp` | 描述符扫描/校验/拓扑加载/回滚 |
| `kernel/src/arch/x86_64/kmod/saf.cpp` | SAF 解析 + trusted 入库 |
| `kernel/Makefile` 生成的 `obj-<arch>/generated/component_exports.S` | 构建期 `.kout` 导出表（197 项；`.quad <symbol>` 由链接器解析地址） |
| `tools/bin/gen_component_exports` | 构建期从组件 .ko 未定义符号生成上述汇编 |
| `tools/bin/make_modules_saf` | 58 个 .ko -> modules.saf |
| `kernel/src/arch/x86_64/kmod/kmod_core.cpp` | `KmodInit`/`KmodBootIngest`/`KmodBootLoad` 入口 |
| `kernel/src/arch/x86_64/kmod/elf_loader.cpp` | ET_REL 加载器（`.ko`） |
| `kernel/src/arch/x86_64/kmod/governance.cpp` | 加载事务/依赖图/热替换/卸载 |
| `kernel/modules/x86_64/components/` | 40 个组件壳（13 类子目录） |
| `kernel/modules/loadable/` | 18 个 `.ko` 演示/扩展源码 |
| `res/skyboot.cfg` | 单一 `module: /boot/modules.saf`，协议 `skyline` |
| `res/scripts/test/kmod_smoke.ps1` | QEMU 串口门禁 |
