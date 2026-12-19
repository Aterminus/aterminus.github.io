<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 许可证与内核链接例外

SkylineSystem 主仓库按目录分许可，根目录的 `LICENSE` 是各目录的总说明，具体许可证全文在 `LICENSES/` 目录里。本轮改动只动了内核源码和内核模块的链接例外，其他目录的许可不变。

## 1. 内核统一加链接例外

`kernel/` 下原本使用 `GPL-2.0-only` 的 370 个文件，现在统一写成：

```
GPL-2.0-only WITH LicenseRef-Skyline-Kernel-Linking-Exception
```

例外全文放在 `LICENSES/LicenseRef-Skyline-Kernel-Linking-Exception`。新增这个例外是为了让非 GPL 模块、闭源模块也能和内核链接，不必把整个模块生态都压进 GPL 里；同时内核源码本身的 copyleft 没有被放弃：

- 独立模块或其他单独作品，即使不是 GPL-2.0-only 许可（包括专有、闭源或其他非 GPL 代码），也可以和内核代码链接，并按自己选择的条款复制、分发这个组合作品。
- 内核代码本身仍然必须遵守 GPL-2.0-only。分发修改后的内核二进制时，要给出内核以及所修改内核代码的完整对应源码。
- 不允许把内核源码本身改成别的许可证，也不能删掉源码里的版权声明、SPDX 头和例外声明；修改内核源码时要标清楚。
- 这个例外只覆盖“独立模块或单独作品与内核链接、分发组合作品”这件事，不覆盖把内核代码本身重新许可或闭源分发。

`kernel/` 里还有一批第三方原样代码没有改动：vendored 的 lwIP（212 个 BSD-3-Clause 文件）、flanterm（8 个 BSD-2-Clause 文件），以及一个带 `GPL-2.0 WITH Linux-syscall-note` 的 UAPI 头 `kernel/include/arch/x86_64/asm/prctl.h`。这些代码本来就是宽松许可或 UAPI 例外，已经允许非 GPL 模块链接，不需要也不能套上 GPL 链接例外；`tools/check_spdx` 仍按每个文件自己的 SPDX 表达式检查覆盖率。

## 2. 哪些文件改了

- `kernel/modules/`、`kernel/include/`、`kernel/src/`、`kernel/fakestdlib/` 以及内核链接脚本、`start.S`、`skyboot.h`、`kernel/Makefile` 等纯 `GPL-2.0-only` 文件，SPDX 头统一加上 `WITH LicenseRef-Skyline-Kernel-Linking-Exception`。
- `LICENSES/LicenseRef-Skyline-Kernel-Linking-Exception` 是新增的例外全文。
- 根目录 `LICENSE` 第 1 节的覆盖范围、许可表达式和说明同步更新；`README.md` 的许可章节和徽章也改成带链接例外的写法。
- 不在 `kernel/` 下的代码、文档、编辑器配置和第三方许可文本不动。

## 3. 验证

- `tools/bin/check_spdx`：`SPDX coverage: 1495/1495 files (100.0%) inline=1263 annotated=232`，`SPDX check: PASS`。
- `tools/check_spdx` 会把 `WITH` 右边的例外标识符也当作 `LICENSES/<名字>` 文件来查，所以例外标识符 `LicenseRef-Skyline-Kernel-Linking-Exception` 与新增文件名必须完全一致。
- 改完 SPDX 头后重新构建内核与 ISO 通过；`make -C kernel SS_BUILD_DIR="$PWD" modules-check` 全部 `[OK]`；`sh res/scripts/test/qemu_smoke.sh --wait 120 --disk disk.img` 输出 `qemu-smoke: PASS`（249 个内核导出）。