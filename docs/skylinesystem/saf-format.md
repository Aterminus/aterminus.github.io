<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# SAF 归档格式与规范

## 概述

SAF 是一种为便于快速解析而设计的归档格式，移植自 chocabloc/saf，是一种只读归档格式。它可以作为爱好者操作系统的 ramdisk 格式，是 `tar`、`cpio` 等其他格式的简化替代方案。其特性包括：

* 易于解析
* 文件名与目录名最长支持 256 个字符
* 归档大小最大支持 4 GB
* 可选借助其他程序进行压缩

### 构建说明

将仓库克隆到一个空目录，然后运行 `make`。

## 规范

SAF 归档中的每个文件和文件夹都由一个 *节点*（node）表示。每个节点有一个 *头部*（header），其后跟随其他数据，具体取决于节点类型，即 *文件*（file）或 *文件夹*（folder）。可以保证每个归档都以一个类型为 *文件夹*、名称为空的节点开头，其余所有节点都直接或间接地作为该根节点的子节点。节点头部结构如下：

```C
typedef struct {
    uint64_t magic; // must be equal to 0x766863726c706d73
    uint64_t len; // length of node in bytes
    char name[256]; // null-terminated string containing name of the node
    uint64_t flags; // described below
} __attribute__((packed)) saf_node_hdr_t;
```

`flags` 的第 0 位在节点为文件夹时置位，在节点为文件时清零。其余位保留。

### 文件夹节点

文件夹节点的结构如下：

```C
typedef struct {
    saf_node_hdr_t hdr; // the node header, described above
    uint64_t num_children; // no of children nodes of this folder
    saf_offset_t children[]; // array containing offsets of children
} __attribute__((packed)) saf_node_folder_t;
```

`saf_offset_t` 类型保存相对于归档起始位置的任意数据偏移量。此处 `children[]` 保存作为本节点直接子节点的各节点的偏移量。

### 文件节点

```C
typedef struct {
    saf_node_hdr_t hdr; // described above
    uint64_t size; // size of file in bytes
    saf_offset_t addr; // offset of file data
} __attribute__((packed)) saf_node_file_t;
```

这里 `addr` 保存文件内容相对于归档起始位置的偏移量。请注意，头部中的 `len` 字段不包含文件自身的长度，仅表示节点本身的长度。
