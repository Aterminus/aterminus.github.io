<!-- SPDX-FileCopyrightText: 2026 Yo-yo-ooo -->
<!-- SPDX-License-Identifier: MIT -->

# 多用户与安全模型增强

> 内核凭据与用户库：`kernel/include/security/{cred.h,userdb.h}`、
> `kernel/src/arch/x86_64/security/{cred,perm,userdb,login}.cpp`、`kernel/modules/x86_64/syscall/exec.cpp`。
> 能力模型与审计：`kernel/include/security/{sky_cap.h,sec_audit.h}`、
> `kernel/src/arch/x86_64/security/{cap,sec_audit}.cpp`、`kernel/include/kmod/kmod_perm.h`、`kernel/src/arch/x86_64/kmod/perm.cpp`、`kernel/modules/x86_64/syscall/task.cpp`。
> 文件属主与权限：`kernel/modules/common/fs/skyext4/`、`skyfat/`、`kernel/modules/x86_64/syscall/{cred_fs,fops}.cpp`。
> SSFL 同步：`SSFL/module/{ssfl_core,ssfl_proc,ssfl_misc,ssfl_fileops}.cpp`、`SSFL/tests/ssfl_probe.c`。
> 用户态：`programs/desktop/`、`programs/settings/`、`programs/explorer/`。
> 相关文档：[uid-gid-vperm.md](uid-gid-vperm.md)、[vperm.md](vperm.md)、[ssfl-linux.md](ssfl-linux.md)。

这一轮把「多用户」从凭据结构补成完整链路：内核凭据核心 → 文件属主与权限强制执行 → 能力与审计 → SSFL 同步 → 桌面登录与用户切换。`kernel.cred.v1` 的五个结构体布局（172 / 272 / 48 / 96 / 48 字节）与契约版本号保持不变，所有新增能力都是新头文件与新规则，不改冻结 ABI。

## 1. 内核凭据核心

**exec 的 setuid/setgid 真正生效**：新增 `SkyCredApplyExec(cred, file_mode, file_uid, file_gid, nosuid)`。

- 文件带 04000 → `euid=suid=file_uid`、`fsuid` 跟随；带 02000 → `egid=sgid=file_gid`、`fsgid` 跟随；`nosuid` 或没有执行位时忽略两个位。
- `exec.cpp` 在继承凭据后经 `ext4_stat` 只读取得被加载文件的 mode/uid/gid 再调用；stat 失败退回纯继承。

**securebits**：与 Linux 同值的六个常量 `SECBIT_NOROOT(0x01)`、`NOROOT_LOCKED(0x02)`、`NO_SETUID_FIXUP(0x04)`、`NO_SETUID_FIXUP_LOCKED(0x08)`、`KEEP_CAPS(0x10)`、`KEEP_CAPS_LOCKED(0x20)`。

- `SkyCredSetSecurebits` 仅 root 可调，锁定位一旦置位不可清。
- `SkyCredIsRoot`、`security/perm.cpp` 的 chmod/chown 判定尊重 `NOROOT`：置位后 euid==0 不再按特权处理。
- setuid/setgid 全家族落实 fixup：euid 从 0 降为非 0 且无 `NO_SETUID_FIXUP`/`KEEP_CAPS` 时清 saved set；`fsuid/fsgid` 跟随 `euid/egid`；`setresuid/setresgid` 的 saved 按调用方入参保留。

**用户库与登录防护**（`userdb.cpp`、`login.cpp`）：

- 内置口令不再存明文：每账户 16 字节盐 + 32 字节 SHA-256 摘要（纯 C 自包含实现），校验用常量时间比较。
- 连续失败 5 次锁定 60000 ms，成功清零；时钟可注入，宿主测试不依赖真实时间。
- 同一用户重复登录复用既有活动会话；会话表 16 条；`logout` 仅会话属主或 euid==0 允许。
- 登录返回码：密码错 `-EACCES(13)`、用户不存在 `-ENOENT(2)`、会话满 `-EAGAIN(11)`、锁定 `-EBUSY(16)`。

宿主测试 `tests/uidgid` 改为直接编译四个真实内核源码（`-D__KERNEL_TEST_HOST__`），`pass=96 fail=0`。

## 2. 文件属主与权限强制执行

- **SkyExt4**：新建文件/目录属主写当前 `fsuid`，经 `SkyPermFileMode/SkyPermDirMode` 过 umask；父目录有 setgid（02000）时继承父属组，新建子目录继承 setgid 位；`chown` 成功后清 suid/sgid 并落盘；`chmod` 保留类型位只改 07777。
- **SkyFAT**：没有原生属主元数据，按固定策略合成 `root:root`、文件 0644、目录 0755（含类型位）；`stat`/权限判定走同一套 `SkyPermCheckFile`，FAT 上的 chmod/chown 不落盘。
- **fops.cpp**：打开已有对象按访问模式判 R/W；`O_CREAT`、`mkdir` 要求父目录 W|X；新建对象属主=fsuid（setgid 目录继承 gid）；非 root 且非属主写入带 suid/sgid 的 ext4 文件后清掉特殊位。
- **cred_fs.cpp**：`sys_chmod` 仅属主或 root，非 root 不能设 setuid，设 setgid 需属于文件组；`sys_chown` 仅 root，`0xFFFFFFFF` 透传不变；`sys_stat` 填满 `sky_stat_t`；`sys_access` 的 `F_OK` 只看存在性，其余用 fsuid/fsgid/附加组走权限位（root 的 X 仍需任一 x 位）。

## 3. 能力模型、审计与 vperm 收紧

**无状态能力模型**（`sky_cap.h` / `cap.cpp`，不改结构体）：

- 位号沿用 Linux：`CHOWN=0`、`DAC_OVERRIDE=1`、`DAC_READ_SEARCH=2`、`FOWNER=3`、`FSETID=4`、`KILL=5`、`SETGID=6`、`SETUID=7`、`SETPCAP=8`、`NET_RAW=13`、`SYS_MODULE=16`、`SYS_RAWIO=17`、`SYS_ADMIN=21`、`SYS_NICE=23`。
- `SkyCapCheck(cred, vperm, cap)`：euid==0 且未设 `SECBIT_NOROOT` → 全能力放行；否则由 `SkyCapSetToMask(vperm)` 投影：`PROC_SET_CRED→SETUID|SETGID`、`PROC_KILL_OTHER→KILL`、`FS_META→CHOWN|FOWNER|FSETID`、`FS_READ+FS_WRITE→DAC_OVERRIDE`、`FS_READ→DAC_READ_SEARCH`、`GOV_MOD_LOAD→SYS_MODULE`、`GOV_SCHED_CTL→SYS_NICE`、`MEM_DEVMAP→SYS_RAWIO`、`GOV_MOD_LOAD+GOV_SCHED_CTL→SYS_ADMIN`、`NET_CONNECT+NET_IO→NET_RAW`。

**安全审计环**（`sec_audit.h` / `sec_audit.cpp`）：固定 64 条环形缓冲、零堆分配，计数走原子；事件类别 `CRED_CHANGE`、`CRED_LOGIN_FAIL`、`FS_PERM_DENY`、`VPERM_DENY`、`CAP_DENY`、`KILL_DENY`；提供 `SecAuditPush`、`SecAuditSnapshot`、`SecAuditCounters` 与测试复位钩子。当前实际接线点：vperm 分派拒绝（EPERM/ENOSYS 两分支）、`sys_kill` 拒绝；其余四类已定义待后续挂点。

**vperm 收紧**：`VPERM_NATIVE_USER_MASK` 剥离 `VPERM_PROC_SET_CRED`（非信任原生应用不能再调 setuid/login 等槽），`VPERM_NATIVE_TRUSTED_MASK` 显式保留；`SANDBOX`/`MINIMAL` 本就不含特权位并用测试锁定。`LINUX_COMPAT` 未动，保护 GCC 工具链与 SSFL。

**sys_kill 权限校验**：非 root 只能向同 uid 或同 euid 进程发信号；跨 uid 需要 `CAP_KILL`；非特权禁止向 uid 0/euid 0 目标发信号；`sig==0` 探测走同一校验；拒绝返回 `-EPERM` 并写入 `KILL_DENY` 审计。

## 4. SSFL 同步

- 凭据读写仍经 `kernel.cred.v1` 的 `KmodCredGetCurrent/SetCurrent`，ABI 镜像 172 字节不变；setter 先同步、按规则改、提交内核并回读。
- `chown/fchown/lchown/fchownat` 补 `-1(0xFFFFFFFF)` 不变语义，属主或属组实际变化后清 suid/sgid。
- `prctl` 的 `PR_SET_NAME/PR_GET_NAME` 真正读写每进程 `comm[16]`（最多 15 字节）；`PR_SET_DUMPABLE/PR_SET_NO_NEW_PRIVS` 落模块进程状态。
- `capget(125)/capset(126)` 从固定桩改为读写每进程本地能力位（版本号与 pid 判定保留）；不与内核 `sky_cap` 联动，属模块本地状态。
- `tests/ssfl_probe.c` 新增 7 项 eco=1 自检（getresuid/getresgid、getgroups、prctl 线程名往返、dumpable、no_new_privs、capget、新建文件 fstat 属主）。

## 5. 用户态桌面

- **desktop**：启动先进登录门禁（半透明遮罩 + 居中卡片）：内置用户 root/sky/guest 列表（`userdb_lookup`）、用户名与密码框（`*` 掩码）、回车提交、失败按返回码给中文提示。托盘显示当前 `name (uid)`，开始菜单新增「锁定」「切换用户」（`logout(当前 sid)` 后回门禁）。门禁不阻塞主循环已发出的 `desktop ready` 打点。
- **settings**：新增「外观 / 账户」页签。账户页显示当前用户（名称/uid/gid/组）、内置用户列表、活动会话列表（`session_info` 0..15，仅 active），底部「注销 / 切换用户」按钮经 WM 命令槽 6 通知 desktop 注销。
- **explorer**：预览打开失败时先 `access(R_OK)`，权限拒绝给中文「权限不足」。
- 公共 ABI 镜像头 `programs/desktop/include/sky_cred_abi.h` 冻结 `sky_user_info_t`(272B)/`sky_session_info_t`(96B) 布局。

## 6. 验证记录

| 门禁 | 结果 |
|---|---|
| `cmake --build build`（全量） | 188/188，产出 `SkylineSystem-x86_64.iso` 与全部 `.ko`（含 `ssfl_linux.ko`） |
| `ctest --test-dir build` | 19 项：18 项直接通过；`stdc_test` 需先 `--target stdc_test` 后 PASS 217/0，最终 19/19 |
| `tests/uidgid` | `pass=96 fail=0`（直接编译真实内核源码） |
| `tests/kmod` | `KMOD-TEST RESULT PASS 10/10`（cap 37 断言、sec_audit 26 断言、perm 83 断言）；ASAN 版 10/10 |
| `tests/fs` | `skyext4_test` PASS（322 断言，新增 23）、`skyfat_test` PASS（276 断言，新增 4） |
| SSFL CI audit | `[OK] SSFL 系统调用审计通过：374 个入口（完整 277，受限 61，简化 17，废弃 19）` |
| SSFL CI probe | 静态编译通过；readelf：ET_EXEC、无 PT_INTERP、无 NEEDED |
| SSFL CI spdx | 受控文件无缺失 |
| 程序目标 | `prog_desktop` / `prog_settings` / `prog_explorer` 链接通过 |

## 7. 已知边界

- **未做 QEMU 实机验证**：无头冒烟需要 `disk.img`（`mkfs.ext4`），本次环境无法生成磁盘镜像，只跑到 `rootfs: NO usable root filesystem` 就停；登录界面交互、真机 setuid exec、sys_kill 门禁均只到编译与宿主测试层。
- **原生系统调用表没有 unlink/rmdir/rename/truncate 槽**：sticky 位只有元数据持久化，删除/改名路径的父目录门禁与 sticky 规则无法挂接；祖先目录逐级 X 检查也未做。SSFL 侧的 unlink/rename 门禁是完整的。
- **FAT 属主为策略性固定映射**（root:root、0644/0755），不代表真实多用户权限。
- **securebits 无原生系统调用槽**：规则在 cred.cpp 生效，尚未对外暴露调用号。
- **SSFL 本地能力位与内核 `sky_cap` 不联动**；`execve` 不继承 SSFL 本地 `comm`/能力位（既有模型约束）。
- **审计类别未全部接线**：`CRED_CHANGE`、`CRED_LOGIN_FAIL`、`FS_PERM_DENY`、`CAP_DENY` 已定义但 cred.cpp / security/perm.cpp / fops 路径尚未推事件。
- **vperm 收紧的运行时影响**：非信任原生应用调用凭据变更槽会被拒；`MEM_DEVMAP` 仍留在 `NATIVE_USER`（桌面帧映射依赖）；`LINUX_COMPAT` 未收紧。