<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# TTF 按需加载器宿主验证

对三个字体加载器进行逐字节对比：

| 加载器 | 驻留内存的内容 |
|---|---|
| `TTF_ReadFont()` | 整个文件（基线） |
| `TTF_ReadFontLazy()` | stb_truetype 访问的 7 张表，包含 `glyf` |
| `TTF_ReadFontGlyfLazy()` | 仅 6 张小表；`glyf` 按字形逐个取入 512 KB 滑动窗口 |

在仓库根目录下运行（测试使用相对字体路径）：

```sh
gcc -O2 -std=gnu17 -Ilib/include -Iablib -Iablib/freestndchdrs/x86_64/include \
    -include res/scripts/test/ttf_ondemand/ttfprelude.h \
    -c lib/base/font/ttf.c -o /tmp/ttf_host.o
gcc -O2 -std=gnu17 -Ilib/include -Iablib \
    -c res/scripts/test/ttf_ondemand/ttftest.c -o /tmp/ttftest.o
gcc -O2 -o /tmp/ttftest.exe /tmp/ttftest.o /tmp/ttf_host.o
./ttftest.exe
```

分为两个阶段：

1. 一段简短的 ASCII/CJK 混合字符串，依次经过三个加载器；
2. 2000 个不同的 CJK 字形——数量远超窗口容量，因此窗口必须被反复回收多次。这一阶段能够暴露错误的驱逐、过期的 `loca` 表项或遗漏的复合组件。

通过标准：两个阶段的差异字节数均为 0。

## 为什么需要 `ttfprelude.h`

`ttf.c` 是针对 Skyline 的 libc 编写的，因此宿主构建需要：

- `fsize()` —— Skyline 的扩展，任何宿主 libc 中都没有；
- `#define fopen(p, m) fopen(p, "rb")` —— Skyline 的 `"r"` 就是普通的 `O_RDONLY`，而宿主的 `"r"` 会做 CRLF 转换，此时 `fread` 返回的字节数会少于请求的字节数，从而在无提示的情况下破坏二进制读取。
