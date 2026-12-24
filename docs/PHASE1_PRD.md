# PhantomCore Phase 1（Seed MVP）需求清单

| 项 | 内容 |
| :--- | :--- |
| 项目 | PhantomCore —— 免 Root 内核穿透安卓虚拟机 |
| 阶段 | Phase 1：种子验证（Seed MVP） |
| 基准机 | iQOO Z6 / Android 14 / Snapdragon 778G / Adreno 642L / 4KB 页 |
| 编写 | 项目经理（PM）（立项 / 需求） |
| 交接对象 | 「架构设计（Architect）」（技术方案设计）、「独立测试（QA）」（独立验收基准） |
| 依据 | `skills/android-userspace-vm-architect/SKILL.md`（第 1–9 节红线与分阶段顺序）、`references/01`–`05` |
| 状态 | v1.1 已拍板（2026-12-24，含架构方案 `docs/PHASE1_ARCH.md` 与测试可测性补齐），进入 Phase 1 开发与测试准备 |

---

## 1. 目标

在**单一基准机 iQOO Z6（Android 14 / Snapdragon 778G / 4KB 页）**上，免 Root 跑通「内核穿透」主链路：

> 宿主 App 启动 → 环境探针确认可用 → ULX 在匿名内存中加载受控 Guest 可执行文件 → 最小 Seccomp-BPF 拦截 + SIGSYS 兜底 → 纯 C17 用户态 `binderd` 完成最小 Binder 闭环 → 虚拟 PID 表正确翻译 → Guest 动态渲染程序 `pc_gfxdemo` 画面经基础宿主 GPU Surface 上屏 → 点亮受控 AOSP 命令行基线（`system_server` 与 Launcher 不纳入 Phase 1 验收门槛）。

Phase 1 只回答一个问题：**免 Root 条件下，Guest 能否在宿主内核上稳定启动并完成基础显示与 IPC。** 验证通过之前，不进入 Phase 2 及之后的内容。

---

## 2. 使用者与使用场景

| 角色 | 使用场景 |
| :--- | :--- |
| 项目维护者（Maintainer） | 在 iQOO Z6 上安装宿主 App，完成一次性前置设置，启动 Guest，观察是否点亮命令行 / 最小 Launcher，并按验收表核对证据。 |
| 开发 / 架构 Agent（架构设计（Architect） 等） | 以本清单为输入做技术方案与实现，遵守 SKILL.md 红线。 |
| 测试 Agent（独立测试（QA）） | 以第 5 节 AC-01 ~ AC-08 为独立验收基准，逐项实测并给出证据。 |

典型场景：用户打开宿主 App → 点击「启动」→ Guest 受控 AOSP 启动 → 宿主界面出现 Guest 命令行或最小 Launcher，可输入命令并看到输出。

---

## 3. Phase 1 功能范围

### M1 宿主引导与环境探针

- 宿主 App 从 `nativeLibraryDir` 中的可执行文件（命名为 `lib*.so`）引导引擎，不在可写 App 数据目录 `execve()`。
- 启动时探测并记录：宿主页大小 `sysconf(_SC_PAGESIZE)`、内核版本、`memfd_create` 可用性（失败回落 `O_TMPFILE` 或已 unlink 的私有临时文件）、Android 版本、`/proc/self/status` 的 `Seccomp` / `TracerPid`。
- 监督进程与 `binderd` 启动时把 `RLIMIT_NOFILE` 提升到系统硬上限。
- 提供 Phantom Process Killer 解除状态的检测与引导提示（解除命令见第 6 节）。

### M2 ARM64 ULX 用户态 ELF 加载器

- 拦截 Guest `execve()`，在保持同一 PID 前提下可经 `nativeLibraryDir` 加载器执行一次真实 `execve` 后再由 ULX 复刻内核 `fs/binfmt_elf.c` 行为：映射目标 ELF 与 `linker64`（PT_INTERP）到匿名内存，逐段复制、清零 `.bss`，按 `PF_R/W/X` 调用 `mprotect()`（必要时带 `PROT_BTI`）。
- 在 16 字节对齐的新栈顶构造 `argc` / `argv` / `envp` / `auxv` / `AT_RANDOM` 16 字节 / 字符串区；填充 `AT_PHDR`(3)、`AT_PHENT`(4)、`AT_PHNUM`(5)、`AT_PAGESZ`(6)、`AT_BASE`(7)、`AT_ENTRY`(9)、`AT_UID/EUID/GID/EGID`(11–14)、`AT_HWCAP`(16)、`AT_SECURE`(23)=0、`AT_RANDOM`(25)、`AT_HWCAP2`(26)、`AT_EXECFN`(31)。
- 处理 `FD_CLOEXEC` 语义并保留引擎 Cloaked FD；支持 `#!` Shebang 递归加载。
- 避免加载器自身地址空间踩踏（trampoline 搬迁）。
- 不使用 zpoline 等改写只读可执行页的技术（`execmod`）。

### M3 最小 Seccomp-BPF 拦截与 SIGSYS 兜底

- 最小过滤器：高频无害系统调用 `SECCOMP_RET_ALLOW`；需拦截的系统调用 `SECCOMP_RET_TRAP`（SIGSYS），兼容老内核，**不使用 `SECCOMP_RET_USER_NOTIF`**。
- SIGSYS 信号处理器能接管绕过 `libc.so` 的内联 `svc #0`，不得破坏 `x18`（Shadow Call Stack），信号处理边界保持 `sp` 16 字节对齐。
- Phase 1 拦截集合至少覆盖 ULX（`execve`）、虚拟 PID（`getpid` / `getppid` / `kill` / `tgkill` / `wait4`）、`binderd` 相关 `ioctl` 所需的最小集合；具体清单由架构设计给出。

### M4 纯 C17 用户态 `binderd` 最小闭环

- 独立用户态 `binderd`，`epoll` 事件循环；Guest `servicemanager` 注册为 `binderd` 的 handle 0。
- 最小支持：`binder_write_read`、`BC_TRANSACTION` / `BC_REPLY`、`BC_FREE_BUFFER`、`BR_TRANSACTION` / `BR_REPLY` / `BR_NOOP` / `BR_TRANSACTION_COMPLETE` 等基础命令；节点 / 引用模型（`binder_node` / `binder_ref`），`BINDER_TYPE_BINDER` ↔ `BINDER_TYPE_HANDLE` 翻译，`BINDER_TYPE_FD` 经 `SCM_RIGHTS` 转发。
- 为 Guest `mmap` 提供 `binderd` 分配的 `memfd` 作为事务缓冲区。
- 同步事务栈：回调精准投递回正在等待的线程，避免跨进程重入死锁。
- **按 Android 14 的 `libbinder` 要求**支持 SELinux 安全上下文传递（`binder_transaction_data_secctx` / `BR_TRANSACTION_SEC_CTX`）、`TF_ONE_WAY` 串行派发与死亡通知（`BR_DEAD_BINDER`），确保命令行就绪与独立 Android 14 `libbinder` 协议测试全程无 `abort()`（注：经架构核对 `android14-release` `libbinder` 源码无 `BC_REQUEST_FREEZE_NOTIFICATION`，Phase 1 不实现）。
- 及时关闭转发的 `SCM_RIGHTS` FD，防止 `EMFILE`。

### M5 虚拟 PID 映射表

- 无 PID 命名空间，Guest PID 1（`guest_init`）及子进程都是宿主子进程。
- 维护双向 `vpid <-> host_pid` 表，翻译 `getpid`、`getppid`、`kill`、`tgkill`、`wait4`、`binderd` 发送方 PID、`/proc/[pid]`。
- 通过进程退出回收钩子处理宿主 PID 快速复用。

### M6 基础宿主 GPU Surface 上屏

- Guest 测试程序 `pc_gfxdemo` 绘制的动态画面（720×1280，强制带递增帧号、单调时间戳与移动动画条防静态假帧）能显示到宿主 App 的 `SurfaceView` / `TextureView` 上。
- Phase 1 只要求「能上屏、持续动态刷新、无明显花屏」，不要求真实 Android UI、gfxstream、零拷贝 AHB 链路或 GLES 兜底（属 Phase 2）。

### M7 点亮受控 AOSP 命令行基线

- Phase 1 唯一交付基线锁死为「命令行基线」：受控 AOSP 镜像经 `guest_init`（虚拟 PID 1）启动早期环境与镜像自带 `servicemanager`，点亮可用 `sh` / `service` / `dumpsys`，并运行独立 Android 14 `libbinder` 协议测试程序与动态渲染程序 `pc_gfxdemo`。
- `system_server` 与最小 Launcher 不纳入 Phase 1 验收门槛（镜像采用 Google 官方 Android 14 ARM64 GSI `UP1A.231005.007` 裁剪产出，见 D-03）。

### 横切约束（为 Phase 2 16KB 留口）

- 运行时动态页对齐：页大小一律通过 `sysconf(_SC_PAGESIZE)` 获取并存入 `g_pc_host_page_size`，`mmap`、RingBuffer、ELF 段对齐统一经 `PC_PAGE_ALIGN_UP(sz)`；代码中不得出现硬编码 `4096` 或编译期 `PAGE_SIZE`。
- 所有宿主与受控 Guest 原生产物链接加 `-Wl,-z,max-page-size=16384`。
- C17 核心：`-std=c17 -O3 -fvisibility=hidden -fno-plt`，固定宽度类型，热路径零隐藏分配。
- 共享核心代码不依赖 `io_uring`。

---

## 4. 明确不做什么（Phase 1 范围外）

| 编号 | 不做的内容 | 归属阶段 |
| :--- | :--- | :--- |
| N-01 | 16KB 荣耀 Magic7 Pro（Android 17 / 8 Elite）全量适配与真机回归 | Phase 2 |
| N-02 | OPPO R11 老核（Adreno 512）原生 GLES 指令流兜底、`:gpu_probe`、gfxstream Vulkan AHB | Phase 2 |
| N-03 | Codec2 代理、Camera / GNSS / RIL / Wi-Fi / Sensors / Bluetooth 等外设 HAL | Phase 2 |
| N-04 | 软件夹层 KernelSU（双协议 Supercall、宿主机控制台）、用户态 OverlayFS / Whiteout、Zygisk 夹层 | Phase 3 |
| N-05 | 双态分区、虚拟 Fastboot / Recovery、A/B 槽与回滚 | Phase 3 |
| N-06 | Coherence 融合模式、多任务卡片与桌面快捷方式、按应用「隐身真后台」、OffscreenSink、宿主输入法 / 通知 / Intent 桥接 | Phase 4 |
| N-07 | 全量 `/proc` & `NETLINK_ROUTE` 反检测与环境一致性净化 | Phase 5 |
| N-08 | 编译期多态（`pc_build_poly.h`）、GitHub Actions 自动编译 16KB 对齐 AOSP 镜像、三机回归 | Phase 5 |
| N-09 | 宿主 Root、KVM / Gunyah、`mount()`、命名空间、加载 `.ko` / KPM 等任何依赖提权的方案 | 永不（红线） |

说明：横切约束中的 16KB 链接参数与运行时页大小查询只是「留口」，不等于做 16KB 适配。

---

## 5. 可量化验收标准（独立测试（QA） 独立验收基准）

通用规则：每项必须附真机实测证据（`adb` 输出、logcat、截图 / 录屏、单测结果），并注明设备、系统版本与测试时间（UTC+8）。日志显示成功但现象不符，按不通过处理。**免 Root 验收前置**：Phase 1 验收构建 APK 必须开启 `debuggable=true`，所有 `/proc/<pid>` 核验统一经 `adb shell run-as <host_pkg>` 执行（验收前先确认 iQOO Z6 OriginOS 未禁用 `run-as`）。下列全部阈值已按 `docs/PHASE1_ARCH.md` 与 Owner 拍板（2026-12-24）锁死。

| 编号 | 验收项 | 实测方式 / 命令方向 | 量化通过判据 |
| :--- | :--- | :--- | :--- |
| AC-01 | M1 宿主引导与环境探针 | `adb shell getconf PAGE_SIZE`、`adb shell uname -r`；宿主 App 导出探针日志；`adb shell run-as <host_pkg> readlink /proc/<engine_pid>/exe`、`cat /proc/<engine_pid>/status` 与 `limits`；验证 PPK 未解除/已解除两种状态 | `readlink /proc/<engine_pid>/exe` 指向 `.../lib/arm64/lib*.so` 且 `Uid != 0`；探针日志页大小 = `getconf PAGE_SIZE`（基准机 4096）；`memfd_create` 可用或回落生效；监督进程与 `binderd` 的 `Max open files` 软限制 = 硬限制；PPK 未解除/已解除双态检测与引导提示正确；全程无宿主 Root。 |
| AC-02 | M2 ULX 加载器 | 在可写虚拟目录放静态/动态测试 ELF 与 `#!` 脚本，做正负对照（原生 `execve` vs ULX 100 次循环）；`adb logcat -b all -d | grep -E 'avc:.*(execute|execmod)'`；测 `FD_CLOEXEC` 与 Cloaked FD | 原生直接 `execve` 可写目录预期 `EACCES`，经 ULX 连续 100 次成功率 100% 且返回预期退出码；`logcat -b all` 无该文件 `execute`/`execmod` 拒绝；`#!` 脚本可递归执行；`AT_PAGESZ` = 运行时页大小；`FD_CLOEXEC` 按语义关闭且引擎 Cloaked FD 存活。 |
| AC-03 | M3 最小 Seccomp-BPF + SIGSYS 兜底 | Guest 内分别经 `libc` 与内联 `svc #0` 发起被拦截调用；`adb shell run-as <host_pkg> cat /proc/<guest_pid>/status`；静态扫描源码 | 两条路径接管结果一致，绕过率 0%；`Seccomp: 2`、`TracerPid: 0`；无 `x18`/栈对齐导致的 `SIGSEGV`/`SIGBUS`；源码静态扫描零出现 `SECCOMP_RET_USER_NOTIF` 与 `SECCOMP_FILTER_FLAG_NEW_LISTENER`。 |
| AC-04 | M4 `binderd` 最小闭环 | Guest 内 `service list` / `service check` / `dumpsys`；运行独立 Android 14 `libbinder` 协议压测；压测前后执行 `adb shell run-as <host_pkg> ls /proc/<binderd_pid>/fd | wc -l` | `servicemanager` 在 handle 0 注册成功且 `service list` 可查；启动到命令行就绪及独立协议测试全程无 `libbinder` `abort()`；100,000 次同步事务（含 10,000 次 `BINDER_TYPE_FD` / `SCM_RIGHTS`）失败 0 且 `binderd` FD 净增量 = 0；另通过 10,000 次 `TF_ONE_WAY`、1,000 次嵌套回调（无死锁）、100 次 `BR_DEAD_BINDER` 死亡通知。 |
| AC-05 | M5 虚拟 PID 映射表 | Guest 内 `ps -A`、`echo $$`、`kill`/`wait` 与宿主 `ps -A` 对照；跑 ≥ 1,000 次 fork/exit 后读取架构预留的只读映射表诊断口/退出快照日志 | Guest 内 `guest_init` 为 PID 1，Guest 仅见虚拟 PID；`kill`/`wait4` 命中正确宿主进程；≥ 1,000 次创建退出后映射表无错配、只读诊断口实测残留条目数 = 0。 |
| AC-06 | M6 基础 GPU Surface 上屏 | 运行 `pc_gfxdemo`（720×1280，带递增帧号 + 单调时间戳 + 移动动画条）；10s/30s/60s 执行 `adb exec-out screencap -p` 比对像素哈希；`adb shell dumpsys gfxinfo <host_pkg>` / `SurfaceFlinger` | 连续 60 秒无崩溃/黑屏/明显花屏；10s/30s/60s 截图哈希持续变化（排除静态假帧）；平均帧率 ≥ 30fps、任一秒 ≥ 24fps、最大帧间隔 ≤ 500ms。 |
| AC-07 | M7 点亮受控 AOSP 命令行基线 | 连续 20 轮：每次先 `adb shell am force-stop <host_pkg>` 确认残余进程归零 → `am start` 计时 → Guest 执行 `id`、`ps -A`、`getprop ro.build.version.sdk` 并留证 | 连续冷启动 20 次成功 ≥ 19 次，单次启动超时上限 ≤ 30 秒；`getprop ro.build.version.sdk` 输出 `34`，`id` 与 `ps -A` 输出正确；启动耗时全部记录在案。 |
| AC-08 | 横切：页对齐与稳定性 | 源码扫描 `\b4096\b|0x1000|PAGE_SIZE` 及 `io_uring`/`SECCOMP_RET_USER_NOTIF`/`execmod`/`mount(`/Namespace；`readelf -lW` 查自编译产物 `LOAD Align`；带周期负载连续运行 30 分钟 | 源码无未登记硬编码 `4096`/`0x1000`/`PAGE_SIZE` 且零 `io_uring` 等禁令依赖；**本项目自编译产物** `LOAD` 段 `Align == 0x4000`（官方预编译 GSI 二进制豁免）；在周期负载（Binder 事务 + `pc_gfxdemo` 动态帧 + 定时子进程 spawn/exit，非空转）下连续运行 ≥ 30 分钟无崩溃、无 `EMFILE`、无被 PPK/LMKD 查杀。 |

---

## 6. 前置硬依赖、核心风险与可逆退路

免费优先：全流程使用开源工具链（Android NDK / SDK、CMake、`adb`、AOSP 源码），不需要付费服务或绑卡。

### 6.1 前置硬依赖

| 编号 | 依赖 | 说明 | 责任 / 需要谁 |
| :--- | :--- | :--- | :--- |
| D-01 | 真机 ADB 连接 | iQOO Z6（Android 14）需通过 USB 或无线调试接入可执行 `adb` 的机器，否则无法做真实验收。当前协作环境未接通该真机。 | 项目维护者 |
| D-02 | Phantom Process Killer 解除 | Android 12–17 默认限制非托管子进程总数不超过 32（`MAX_PHANTOM_PROCESSES = 32`），Guest 会派生大量进程。经无线调试或 Shizuku 执行一次：<br>`adb shell "/system/bin/device_config set_sync_disabled_for_tests persistent"`<br>`adb shell "/system/bin/device_config put activity_manager max_phantom_processes 2147483647"`<br>`adb shell "settings put global settings_enable_monitor_phantom_procs false"`<br>退路：托管的宿主 `<service>` 进程池。 | 项目维护者（在真机上操作） |
| D-03 | 受控 AOSP 镜像来源 | 已拍板采用 Google 官方公开 Android 14 ARM64 GSI `UP1A.231005.007` + 本地轻量解包裁剪脚本（架构侧已实测校验 SHA-256 `68dd726a…6c29`，产出 400MB rootfs / 120MB 压缩包，静态依赖缺失 0）；可逆退路为 Android SDK 系统镜像或 GitHub Actions 免费 Runner 运行同脚本。 | 架构已定案，开发集成脚本 |
| D-04 | Android NDK 工具链 | 编译 ARM64 C17 产物并加 `-Wl,-z,max-page-size=16384`。 | 开发侧 |

### 6.2 核心风险与可逆退路

| 编号 | 风险 | 影响 | 可逆退路 |
| :--- | :--- | :--- | :--- |
| R-01 | AOSP 镜像构建算力不足 | 无法自编受控镜像，M7 卡住 | 先用现成 4KB AOSP / GSI 镜像验证主链路；自编镜像推迟到有构建机或 CI（Phase 5） |
| R-02 | 真机未接通 / 厂商系统限制（OriginOS 后台查杀） | 无法验收或 Guest 被宿主杀 | 验收前先确认 ADB 与后台白名单；宿主使用前台服务保活 |
| R-03 | Phantom Process Killer 未解除 | Guest 子进程超过 32 被 SIGKILL，启动中断 | 执行 D-02 命令；或改用托管宿主 `<service>` 进程池 |
| R-04 | Android 14 `libbinder` 新协议缺失或虚拟 selinuxfs 阻断 `servicemanager` | `servicemanager` 或独立协议测试 `abort()` | 按 `references/04_binder_ipc_protocol.md` 补齐协议；虚拟 selinuxfs 同一问题连修 3 次不过即切换自研最小 ServiceManager（止损） |
| R-05 | GPLv2 工具许可证传染 | 影响核心引擎宽松协议 | GPLv2 工具（如 e2fsprogs）编译为独立 CLI，经进程边界调用 |
| R-06 | 范围蔓延到 Phase 2–5 | 延误 Seed MVP 验证 | 以第 4 节 N-01 ~ N-09 为准，新增需求先回到项目经理（PM） 立项 |

---

## 7. 下游交接约定

| 环节 | 角色 | 输入 | 输出 / 约定 |
| :--- | :--- | :--- | :--- |
| 上游 | 项目经理（PM） | 项目维护者需求、Skill 原文 | 本需求清单；维护任务清单与进度；范围变更统一回到此处 |
| 下游设计 | 架构设计（Architect） | 本清单 + `SKILL.md` + 按需 `references/01`–`05` | Phase 1 技术方案：模块划分、拦截系统调用清单、`binderd` 最小命令集、上屏路径、镜像来源、确认第 5 节「待架构确认」阈值 |
| 下游验收 | 独立测试（QA） | 本清单第 5 节 AC-01 ~ AC-08 + 架构方案 | 逐项真机实测并附证据；不合格项打回上一环并写明失败项与证据；同一项打回两次仍不过，停下来交项目维护者拍板 |
| 文档交接 | 文档维护（Docs） | 跨阶段 / 停工时的进度与产物 | 更新交接文档 |

最终拍板权在项目维护者。
