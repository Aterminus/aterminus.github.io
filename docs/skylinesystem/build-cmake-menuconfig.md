<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# CMake 构建入口与 menuconfig 配置

> 面向想把内核、组件、用户态改动编出来并跑测试的人。本文命令、路径、目标名
> 对应主仓根 `CMakeLists.txt`、`cmake/SkyConfig.cmake`、
> `cmake/SkyTools.cmake`、`tools/menuconfig/menuconfig.cpp` 与
> `config/schema.txt`。
>
> 相关文档：[kernel-build.md](kernel-build.md)（组件与 SAF 流水线历史台账）、
> [kernel-modules.md](kernel-modules.md)（kmod ABI）、
> [uid-gid-vperm.md](uid-gid-vperm.md)（凭据与权限门禁）。

## 1. 构建入口

主仓现在以 CMake 作为唯一构建入口。原先手写的顶层与各层 Makefile 已退役；
SSFL 是独立 git 仓，不并入主仓 CMake，仍通过自身 `SSFL/Makefile` 构建，
主仓在检测到本地存在 SSFL 目录时把它作为外部目标挂到 ISO 依赖链上。

顶层 `CMakeLists.txt` 依次 `add_subdirectory`：`tools`、`res/saf`、`ablib`、
`kernel`、`lib`、`boot`、`programs`、`tests`，目标级依赖决定真实编译顺序。
聚合目标沿用旧的习惯名：

| 目标 | 作用 |
|---|---|
| `kernel` | 内核镜像与 `modules.saf` |
| `iso` | 打包 `SkylineSystem-<arch>.iso`（依赖 `kernel`、`boot`、`tools`、`programs`、SSFL 外部目标） |
| `hdd` | 打包 `SkylineSystem-<arch>.hdd` |
| `os-pkg` | 生成 `os.pkg` / 磁盘映像 |
| `linuxgui-demo` | 打包 linuxgui_demo 进磁盘映像 |
| `linux-protocols` | 打包 X11 / Wayland 协议 ELF（依赖 `ssfl_gui` 外部目标） |
| `ssfl` | 外部构建：调用 `SSFL/Makefile`（仅本地检出 SSFL 时存在） |
| `config` | 打印当前生效的 menuconfig 头文件路径 |
| `check` | 跑 CTest 宿主测试套件 |
| `userspace` | 依赖 `lib`、`programs` |
| `skyline-default` | 默认 ALL 目标，依赖 `iso` |

## 2. 快速开始（WSL Ubuntu 24.04）

```sh
# 配置（Ninja 生成器；未装 Ninja 可换 -G "Unix Makefiles"）
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release

# 编内核
cmake --build build --target kernel

# 出可引导 ISO
cmake --build build --target iso

# 跑宿主测试门禁
ctest --test-dir build
```

构建类型未显式指定时默认为 `Release`。架构由 menuconfig 选中的架构项解析，
见 `cmake/SkyConfig.cmake` 里的 `SKY_ARCH_CONFIG`。

### Release 与 Debug 构建

`CONFIG_BUILD_DEBUG`（menuconfig 键，默认 `n`）区分两类构建：

| 口径 | Release（默认） | Debug |
|---|---|---|
| 配置文件 | `config/default.config`（或缺省） | `config/debug.config`（`CONFIG_BUILD_DEBUG=y`） |
| CMake 二进制目录 | `build/` | 独立 `build-debug/` |
| 配置命令 | `cmake -S . -B build -G Ninja` | `cmake -S . -B build-debug -G Ninja -DSKY_CONFIG_FILE="$PWD/config/debug.config"` |
| 自检 / demo 模块 | 不编入启动事务、不执行（见 [kernel-modules.md §13.1](kernel-modules.md)） | 完整保留，供自检与注入调试 |
| QEMU 门禁 | Release 冒烟，默认**不要求**自检 PASS | Debug 自检门禁，`--require-selftest` 断言自检通过 |

配置文件名 `config/debug.config` 与 `qemu_smoke.sh --require-selftest` 参数均已在
仓库与 CI 中落地；Debug job 使用独立 `build-debug/` 目录，与 Release job 并行运行。

### 磁盘镜像 staging 与 QEMU 冒烟

内核从 ext4 磁盘镜像挂载的 `/mp/desktop.elf`、`/mp/hw.elf` 启动用户态程序，
所以只打 ISO 不够。`programs` 目标在全部 ELF、`programs.saf`、`libsky.so`、
`luajit.so` 就绪后会调用 `cmake/StageProgramsImage.cmake`，把 9 个用户态 ELF、
`desktop.lua`、`libsky.so`、`luajit.so`、`README.md` 用 `e2rm` + `e2cp` 写入仓库
根的 `disk.img`；`doom.wad` / 字体存在时才写入，linuxgui 与协议栈 ELF 通过原有
打包脚本增量入盘。镜像或 e2tools 缺失时跳过写盘，不影响纯宿主构建。

CI 的 `kernel-build`（Release）会在构建 `programs` 前新建 256M `disk.img`：

```sh
truncate -s 256M disk.img
mkfs.ext4 -q -F -O metadata_csum disk.img
cmake --build build --target programs -j2
# Release 冒烟：不传 --require-selftest，默认不要求自检 PASS 行
sh res/scripts/test/qemu_smoke.sh --wait 420 --disk disk.img
```

Debug 自检门禁走独立 `build-debug` 目录与 `config/debug.config`，复用（或新建）
`disk.img` 后跑带自检断言的冒烟：

```sh
cmake -S . -B build-debug -G Ninja -DSKY_CONFIG_FILE="$PWD/config/debug.config"
cmake --build build-debug --target kernel -j2
cmake --build build-debug --target lib -j2
cmake --build build-debug --target programs -j2
cmake --build build-debug --target iso -j2
# Debug 自检门禁：--require-selftest 额外断言 KMOD_SELFTEST PASS 行
sh res/scripts/test/qemu_smoke.sh --require-selftest --wait 420 --disk disk.img
```

冒烟等待串口出现 `desktop ready`（或 `--no-desktop` 等待 BOOT 模块就绪），失败时打印
`STALL WATCHDOG` / panic 检查结果以及串口日志最后 80 行。`cmake -P` 调用的 `-D`
参数必须整体加引号，例如 `"-DSKY_STAGE_IMG=${SKY_ROOT_DIR}/disk.img"`；写成
`-DKEY="value"` 会把双引号保留进变量值，导致 `EXISTS` 判断失败、staging 被静默跳过。

## 3. menuconfig 配置链路

配置分三层，权威定义在 `config/schema.txt`，源码兜底在 `menuconfig.cpp` 内建
schema：

1. **schema（模式表）**：`config/schema.txt` 每行一条。注释与空行忽略；字段以
   ` | ` 分隔。`GROUP` 定分组，`ITEM` 定义 `CONFIG_KEY`、类型（`bool` / `int` /
   `string`）、默认值、界面标签与帮助文本，`MUTEX` 声明互斥组（组内一个 bool
   置 `y`，其余自动置 `n`）。
2. **配置值（.config）**：`KEY=VALUE`；布尔关闭写作 `# KEY is not set`；字符串
   无引号；数字十进制。预置默认值在 `config/default.config`。
3. **生成头文件**：CMake 解析生效的配置文件，写出
   `<build>/generated/skylin_config.h`，内核 / 组件 / SSFL / menuconfig 目标经
   `-include` 引入。

配置文件查找优先级（`SkyConfig.cmake`）：

1. `-DSKY_CONFIG_FILE=<path>` 显式指定；
2. 源码根 `.config`；
3. `config/default.config`；
4. CMake 内建默认值（与契约一致：x86_64、KASLR=y 等）。

生效配置文件登记进 `CMAKE_CONFIGURE_DEPENDS`，改动 `.config` 会触发重新配置。
生成的 `skylin_config.h` 是自动产物，不要手改。

### menuconfig 命令

工具源码：`tools/menuconfig/menuconfig.cpp`。非交互模式直接给产物：

```sh
# 生成默认配置到 --config（缺省 .config）；- 表示 stdout
menuconfig --defconfig [--config PATH]

# 读配置生成 autoconf 风格头文件；- 表示 stdout
menuconfig --gen-header PATH [--config PATH]

# 非交互自测
menuconfig --selftest

# 可选：显式指定 schema 路径
menuconfig --schema PATH ...
```

不带子命令进入交互模式；stdin 不是 TTY 时交互模式不可用，提示改用
`--defconfig` / `--gen-header` / `--selftest`。

### 现有配置项

下表是 `config/schema.txt` 当前收录的项；schema 是权威，新增项先改 schema 再
补 `SkyConfig.cmake` 的键表。

| 分组 | 键 | 类型 | 默认 | 说明 |
|---|---|---|---|---|
| 架构 | `CONFIG_ARCH_X86_64` | bool | y | 64 位 x86，当前唯一可引导目标 |
| 架构 | `CONFIG_ARCH_AARCH64` | bool | n | 占位，工具链移植中 |
| 架构 | `CONFIG_ARCH_RISCV64` | bool | n | 占位，工具链移植中 |
| 架构 | `CONFIG_ARCH_LOONGARCH64` | bool | n | 占位，工具链移植中 |
| 内核 | `CONFIG_BUILD_DEBUG` | bool | n | 调试符号与断言，关部分优化；=y 时编入并执行内核自检、保留 demo/扩展模块，=n（Release）下自检与 demo 不加载/不执行 |
| 内核 | `CONFIG_KASLR` | bool | y | 内核映像/符号基址随机化 |
| 内核 | `CONFIG_HOST_CPU_EXTENSIONS` | bool | y | 允许使用宿主 SIMD / 现代指令扩展 |
| 内核 | `CONFIG_KERNEL_X86MEM` | bool | n | x86 实/保护内存直拷路径 |
| 内核 | `CONFIG_MAX_CPUS` | int | 16 | SMP 与每 CPU 数据结构上界，范围 1..512 |
| 安全 | `CONFIG_UID_GID` | bool | y | 进程凭据、属主与文件权限判断；关闭退回 root 桩 |
| 安全 | `CONFIG_VPERM` | bool | y | ECO 调用门禁；与凭据分工：vperm 管调用放行，凭据管属主 |
| 安全 | `CONFIG_LINUX_COMPAT` | bool | y | 允许 SSFL 以 Linux ABI 运行用户态程序 |
| 用户态与图形 | `CONFIG_GUI_PROTOCOLS` | bool | y | 桌面 GUI 协议服务 |
| 打包 | `CONFIG_PACKAGE_ISO` | bool | y | 产出可引导 ISO |
| 打包 | `CONFIG_PACKAGE_HDD` | bool | n | 产出硬盘映像 |

## 4. 验证结果

menuconfig 自测（Ubuntu 24.04，g++ 17）：

```text
== 自测完成: 28 项, 失败 0 ==
```

覆盖：默认值读回、互斥组自动置位、`.config` 轮询改值、整数与布尔写头文件、
`# KEY is not set` 解析为关闭、头文件守卫宏存在。

CMake 侧门禁：`check` 目标调 `ctest --test-dir <build> --output-on-failure`。
宿主测试套件在 `tests/` 下，各套件自带 `CMakeLists.txt` 独立可配；新增宿主套件
（含 SAF 归档往返/兼容性的 `saf_test`）一律在 `tests/CMakeLists.txt` 注册为 CTest
用例，由 `ctest` 统一覆盖，CI `host-suites` 步骤自动跑。`tests/uidgid/` 的凭据策略
测试见 [uid-gid-vperm.md](uid-gid-vperm.md)。

## 5. 已知边界

- aarch64 / riscv64 / loongarch64 只有配置占位，工具链与移植并不存在；选中后
  构建能否出映像尚未验证。
- 交互配置需要 TTY；CI / 非交互环境用 `--defconfig` 生成配置，再由 CMake 解析。
- SSFL 不走主仓 CMake：主仓 `ssfl`、`ssfl_gui` 目标只是外部 `make` 调用，
  SSFL 自身的头文件与工具链依赖在独立仓内解决。
- 旧手写 Makefile 的台账记录在 [kernel-build.md](kernel-build.md)，其中部分
  流水线步骤已被 CMake 目标取代，以本文与顶层 `CMakeLists.txt` 为准。
