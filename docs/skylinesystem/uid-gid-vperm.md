<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 凭据（uid/gid）与文件权限、vperm 分工

> 源码：`SSFL/module/ssfl_internal.h`（凭据镜像与状态字段）、
> `SSFL/module/ssfl_core.cpp`（契约导入、同步/提交、权限判定）、
> `SSFL/module/ssfl_misc.cpp`（102..123 凭据调用）、
> `SSFL/module/ssfl_proc.cpp`（`getresuid`/`getgroups`）、
> `SSFL/module/ssfl_vfs.cpp`（open/access/mkdir 门禁）、
> `SSFL/module/ssfl_fileops.cpp`（unlink/rename/chmod/chown 门禁）、
> `SSFL/module/ssfl_fs_extra.cpp`（`faccessat2`）。
> 宿主策略测试：`tests/uidgid/cred_test.cpp`。
>
> 相关文档：[vperm.md](vperm.md)（ECO 调用门禁）、[ssfl-linux.md](ssfl-linux.md)
> （SSFL 整行注册）、[syscall.md](syscall.md)（二维全局表）、
> [multiuser-security.md](multiuser-security.md)（内核凭据核心、能力与审计、桌面登录）。

## 1. 两套权限，正交分工

SkylineSystem 里有两套互相独立的权限判断，不要混在一起：

- **vperm（槽 34，48 位需求位）**：判断「这个进程能不能调这条系统调用」。
  按进程 `eco` 行策略与自身 vperm 位掩码求交，对照该调用号的需求位放行或拒绝。
  细节见 [vperm.md](vperm.md)。
- **凭据（uid/gid）与文件权限**：判断「进程以什么身份访问一个文件对象」。
  内核给进程一份 cred（真实用户/组身份、附加组、会话号），SSFL 把它镜像到
  本地进程状态，文件操作按属主、属组、其他位判定 R/W/X。

一句话：vperm 管「能不能进这个门」，凭据管「进门之后算不算这个文件的自己人」。
前者 fail-closed 按调用号查需求表，后者按 UNIX 属主/属组位查文件权限位。

## 2. 凭据 ABI 镜像

SSFL 模块自己保留一份定长镜像布局，与内核侧 `sky_cred_t` 同布局；内核头文件
由内核侧并行提供，模块不直接依赖它。镜像结构（`ssfl_cred_t`，172 字节，
`static_assert` 钉死）：

| 字段 | 含义 |
|---|---|
| `uid, euid, suid, fsuid` | 真实/有效/保存的设置用户 ID、文件系统用户 ID |
| `gid, egid, sgid, fsgid` | 真实/有效/保存的设置组 ID、文件系统组 ID |
| `ngroups, groups[32]` | 附加组数量与附加组表（上界 32） |
| `session_id` | 登录会话号 |
| `securebits` | 安全位预留（当前未参与判定） |

### 契约导入与回退

凭据符号经 `"kernel.cred.v1"` 契约可选导入，两个槽位：

| 导出名 | 签名 | 作用 |
|---|---|---|
| `KmodCredGetCurrent` | `int32_t (*)(ssfl_cred_t *out)` | 读内核当前进程 cred |
| `KmodCredSetCurrent` | `int32_t (*)(const ssfl_cred_t *in)` | 写内核当前进程 cred |

导入走 `KMOD_IMPORT_OPTIONAL`：内核侧契约还没就绪时槽位留空，不影响模块编译
与装载。两侧桥接规则：

- `ssfl_cred_sync_from_kernel(p)`：从内核 cred 回填本地 uid/euid/suid/fsuid、
  gid/egid/sgid/fsgid、附加组、会话号；读不到就保留本地值。附加组数量超过 32
  截断到 32。
- `ssfl_cred_commit(p)`：把本地状态打包提交内核；内核拒绝或不可用时回读内核当前
  状态刷新本地，避免两侧身份漂移。
- 进程槽位创建时先置本地 root，再从内核同步。模块初始化时若契约不可用，打一条
  警告日志，之后退回本地 root 桩。

## 3. 本地进程身份镜像

`ssfl_proc_state` 在原有 uid/euid/suid、gid/egid/sgid、fsuid/fsgid、umask、
pgid、sid 之外，补了 `ngroups`、`groups[32]`、`session_id`。

- **初始**：新进程从内核当前 cred 同步（缺省退回 root）。
- **fork**：子进程整体复制父进程本地状态（含附加组、umask、会话号）。
- **exec**：执行新镜像时保留凭据；登录会话与 userdb 归属由内核侧建立。

## 4. 凭据系统调用（eco=1，编号 102..123）

编号沿用 Linux x86_64，固定不动；103 是 `syslog`，仍返回 `-EPERM`，不参与
凭据判定。

| 编号 | 调用 | 语义与本地规则 |
|---|---|---|
| 102 | `getuid` | 同步内核后返回本地 `uid` |
| 104 | `getgid` | 同步内核后返回本地 `gid` |
| 105 | `setuid` | euid=0：置 `uid=euid=suid=fsuid=u`；非 root：仅当 `u==uid` 或 `u==suid` 时置 `euid=fsuid=u`，否则 `-EPERM` |
| 106 | `setgid` | euid=0：置 `gid=egid=sgid=fsgid=g`；非 root：仅当 `g==gid` 或 `g==sgid` 时置 `egid=fsgid=g`，否则 `-EPERM` |
| 107 | `geteuid` | 返回本地 `euid` |
| 108 | `getegid` | 返回本地 `egid` |
| 113 | `setreuid` | 非 root：`ruid` 只能取当前 uid/euid，`euid` 只能取当前 uid/euid/suid；合法后 `suid=euid`、`fsuid=euid`。`-1` 表示不改 |
| 114 | `setregid` | 非 root：`rgid` 只能取当前 gid/egid，`egid` 只能取当前 gid/egid/sgid；合法后 `sgid=egid`、`fsgid=egid`。`-1` 表示不改 |
| 115 | `getgroups` | `size==0`（`getgroups(0, NULL)`）返回附加组数量 `ngroups`；非零且缓冲小于 `ngroups` 返回 `-EINVAL`；`size>32` 返回 `-EINVAL` |
| 116 | `setgroups` | 仅 `euid==0` 允许，否则 `-EPERM`；数量 `>32` 返回 `-EINVAL`；用户指针坏返回 `-EFAULT` |
| 117 | `setresuid` | 非 root：r/e/s 三者只能取当前 uid/euid/suid；合法后 `fsuid=euid`。`-1` 表示不改 |
| 118 | `getresuid` | 同步内核后回填本地 `uid/euid/suid` 到三个用户指针 |
| 119 | `setresgid` | 非 root：r/e/s 三者只能取当前 gid/egid/sgid；合法后 `fsgid=egid`。`-1` 表示不改 |
| 120 | `getresgid` | 同步内核后回填本地 `gid/egid/sgid` |
| 122 | `setfsuid` | euid=0，或目标取当前 uid/euid/suid/fsuid 时改 `fsuid`；**返回旧 fsuid**（不成功也返回旧值，不报错） |
| 123 | `setfsgid` | euid=0，或目标取当前 gid/egid/sgid/fsgid 时改 `fsgid`；**返回旧 fsgid** |

所有 setter 都先 `sync_from_kernel`、在锁内按本地规则改、再 `commit` 回内核；
getter 先同步再返回，读到的是内核当前身份。

## 5. 文件权限判定

### 5.1 R/W/X 矩阵

`ssfl_perm_check(p, mode, uid, gid, want)` 按 `mode & 0777` 取权限位，
`want` 为 R(04)/W(02)/X(01) 位组合：

- **root（`fsuid==0`）**：R/W 直接放行；执行 X 仍需任一 x 位（`0111`），没有
  x 位返回 `-EACCES`。
- **普通用户**：按身份选一组位——`fsuid==属主` 取属主位（右移 6），
  否则 `fsgid==属组` 或附加组命中属组取属组位（右移 3），其余取其他位；
  对应 R/W/X 位缺一位即 `-EACCES`。

### 5.2 各操作门禁

| 操作 | 门禁 |
|---|---|
| `open`/`openat` | 打开前先 stat 做权限检查：按访问模式取 R/W，`O_TRUNC` 再加 W；`O_CREAT` 要求父目录 W\|X。新建对象模式先过 umask，再把属主/属组置为当前 `fsuid/fsgid` |
| `mkdir` | 父目录需 W\|X；新建模式过 umask；属主/属组置 `fsuid/fsgid` |
| `access`/`faccessat2`/`accessat` | 按传入 mode 走 `ssfl_perm_check` |
| `chmod`/`fchmodat` | 允许条件：`euid==0` 或 `fsuid==文件属主` |
| `chown`/`fchownat` | 仅 `euid==0` 允许；`-1(0xFFFFFFFF)` 表示该项不变；属主或属组实际变化后清 suid/sgid |
| `unlink`/`rmdir` | 父目录需 W\|X |
| `rename` | 源父目录与目标父目录均需 W\|X |
| `stat`/`fstat`/`statx` | 输出真实 `st_uid`/`st_gid`/`st_mode`（ext4 取 inode 元数据） |

### 5.3 用户库与会话（契约口径）

按契约 §3，内核侧 userdb 口径如下（SSFL 只镜像 `session_id`，userdb 与登录
会话表由内核侧提供）：

| 主体 | uid/gid | 附加组 |
|---|---|---|
| root | 0 / 0 | `{0}` |
| sky | 1000 / 100 | `{100, 10}` |
| guest | 1001 / 100 | `{100}` |

组：root=0，wheel=10，users=100。登录会话表 16 条，会话号从 1 起。

## 6. 宿主测试

`tests/uidgid/` 是纯 C++17 宿主测试，不依赖第三方库，直接编译真实内核源码
`cred.cpp`、`perm.cpp`、`userdb.cpp`、`login.cpp`（`-D__KERNEL_TEST_HOST__`），
覆盖：凭据 ABI 布局、setuid/setgid/setresuid/setresgid 的 root 与非 root 分支、
setfsuid/setfsgid 返回旧值、附加组判定、umask、属主/属组/其他位权限矩阵、
chmod/chown 属主与 euid0 策略、securebits（NOROOT / 锁定 / fixup）、
`SkyCredApplyExec`（nosuid、无 x 位、非 root、双位）、口令加盐 SHA-256 散列、
登录失败锁定与会话建立/复用/越权/注销。

编译与运行（WSL Ubuntu 24.04）：

```sh
cd /mnt/c/ZSY/SkylineSystem/tests/uidgid
bash run.sh
```

CMake 侧亦可单独配置：

```sh
cmake -S tests/uidgid -B /tmp/uidgid-build -G "Unix Makefiles"
cmake --build /tmp/uidgid-build
/tmp/uidgid-build/uidgid_cred_test
```

实测结果：

```text
[uidgid] g++ -std=gnu++17 -D__KERNEL_TEST_HOST__ cred_test.cpp ... cred/perm/userdb/login.cpp ...
[uidgid] run ../../tests/bin/uidgid_cred_test
[uidgid] pass=96 fail=0
```

## 7. 已知边界

- **sticky bit 未实现**：目录粘滞位下「非属主不能删他人文件」的检查没做，
  unlink/rename 只看父目录 W\|X。
- **FAT 无归属元数据**：FAT 项没有 uid/gid/mode 存储，合成 `0644`/`0755`、
  uid0 gid0；在 FAT 上做 chmod/chown 不会落盘归属。
- **已打开 fd 不回溯授权**：打开期做一次权限检查，之后持有的 fd 按打开时的
  授权用；文件属主/权限事后变化不影响已打开描述符。
- **chmod/chown 在建对象后施加**：新建文件的属主/属组由 open/mkdir 落上，
  后续 ext4 chmod/chown 直接改 inode；元数据写失败按底层返回码上报。
- **会话与登录语义依赖内核**：`session_id` 只做镜像与透传，登录会话表、userdb
  查询、口令散列与锁定在内核侧；内核 `sky_cap` 能力模型与 `sec_audit` 审计环
  见 [multiuser-security.md](multiuser-security.md)。SSFL 的 `capget/capset` 是
  模块本地能力位，不与内核能力联动；setuid 类规则按 `euid==0` 判定。
- **内核契约未就绪时回退 root 桩**：`KmodCredGetCurrent`/`KmodCredSetCurrent`
  槽位为空时，模块以本地 root 身份跑，权限门禁按 root 口径放行 R/W；待内核侧
  `"kernel.cred.v1"` 导出落地后，两侧身份才双向对齐。
