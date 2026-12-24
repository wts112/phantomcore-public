# PhantomCore Phase 1（Seed MVP）技术方案

| 项 | 内容 |
| :--- | :--- |
| **付费门槛** | **无。全链路免费、免绑卡**（GitHub 私有仓库 Actions 超过 2000 分钟/月才计费，本方案不依赖 CI） |
| 编写 | 架构设计（Architect），2026-12-24（UTC+8） |
| 基准机 | DEV-A：iQOO Z6 / Android 14 / 骁龙 778G / Adreno 642L / 4KB 页（只对这一台验收） |
| 基线 | 本地 `abf1898`；项目经理同步其 14 个文件与 GitHub `wts112/PhantomCore` main `30b89d84` SHA-256 一致（本机无 remote，未独立复核） |
| 上游 | `docs/PHASE1_PRD.md` |
| 范围红线 | N-01～N-09 不做。仅保留运行时页大小查询与 `-Wl,-z,max-page-size=16384` 两个留口 |

**唯一拍定的交付基线：Guest 命令行。** 验收门槛是 `guest_init`(vpid 1) + 镜像自带 `servicemanager` + `sh`/`toybox`/`service`/`dumpsys` + 独立协议测试程序 + 一路动态测试画面。**`system_server`、`zygote64`、`surfaceflinger`、最小 Launcher 不在 Phase 1 门槛内，也不建任何占位代码。**

理由：(1) 免费镜像 GSI 只有 system 分区，没有 vendor 的 composer/gralloc 等 HAL，启动到 Launcher 需要自编或补齐虚拟 HAL，当前无构建机；(2) PRD M7 把命令行定为最低交付，并授权架构取舍；(3) Phase 1 要回答的是"能否稳定启动并完成基础显示与 IPC"，命令行基线可回答。

与 PRD 的口径冲突及本方案处理（需项目经理同步改 PRD、Owner 拍板）：

| 冲突 | 处理 |
| :--- | :--- |
| M7 最低交付=命令行，AC-04 却要求"启动到 `system_server` 就绪无 abort" | AC-04 该句改为"Guest 启动到命令行就绪 + 协议套件全程无 `libbinder` abort" |
| M6 要求"Guest 画面"，命令行基线没有 SurfaceFlinger | "Guest 画面"= 经 ULX 启动的 Guest 进程 `pc_gfxdemo` 产生的帧 |
| AC-08 要求"所有原生产物 Align=0x4000"，预编译 AOSP 无法重链接 | 只检查本项目编出的产物；GSI 二进制豁免（抽查 `sh/toybox/servicemanager/linker64` 为 `0x10000`） |

---

## 1. 技术选型与免费优先

**唯一推荐：纯 C17 引擎（NDK r30 LTS + CMake）+ Kotlin 原生 View 宿主 App + Google 官方 Android 14 ARM64 AOSP GSI（`UP1A.231005.007`）裁成命令行 rootfs。**

免费上限：NDK/SDK/AOSP/GSI 无用量限制；GitHub 公开仓库标准 Runner 免费不限时，私有仓库免费档 2000 分钟/月，Linux Runner 磁盘 14 GB。

| 核心风险 | 可逆退路 |
| :--- | :--- |
| OriginOS 与 AOSP 行为不同（SELinux、`execmem`、后台查杀） | Step 0/2 最先在真机打穿；失败时只损失加载器原型 |
| 镜像自带 `servicemanager` 依赖 selinuxfs | 同一问题连修 3 次仍 abort，切换自研 `pc_servicemanager.c`（同一 AIDL 接口），并通知项目经理 |
| GSI 下载链接下架 / 条款变化 | 改用 SDK `system-images;android-34;default;arm64-v8a` r04（见第 5 节） |

与 SKILL 目标架构的差异（仅限 Phase 1）：宿主 UI 用原生 View 不用 Compose（零第三方运行时依赖）；无 C++20/Rust 图形后端；不做 libc Fastpath（需要自编 AOSP），只用 BPF + SIGSYS 两层。

### 1.1 版本锁定

| 组件 | 版本 | 许可证 |
| :--- | :--- | :--- |
| Android NDK | `30.0.16248370`（r30 LTS，linux zip SHA-1 `5107f898313790e449e87eee2183d9a20602dee9`） | Apache-2.0 等 |
| CMake | `3.31.6`（SDK 包） | BSD-3 |
| AGP / Gradle / JDK | `9.3.3` / `9.5.0` / `17` | Apache-2.0 / Apache-2.0 / GPLv2+CE |
| Kotlin | AGP 内置（POM 依赖 KGP `2.2.10`），不单独声明插件 | Apache-2.0 |
| SDK Build-Tools | `36.0.0` | Android SDK License |
| compileSdk / targetSdk / minSdk | `36` / `34` / `34`；`abiFilters=arm64-v8a` | — |
| 语言 | `CMAKE_C_STANDARD 17`；Phase 1 无 C++ | — |
| Linux UAPI 头 | NDK sysroot 自带（`linux/android/binder.h`） | GPL-2.0 WITH Linux-syscall-note |
| 运行时第三方库 | 无 | — |
| 镜像工具（仅开发机） | `e2fsprogs/debugfs`（独立进程调用）、`unzip`、`zstd` | GPL-2.0 / Info-ZIP / BSD |
| 本项目代码 | Apache-2.0 | — |

编译参数：
```
公共: -std=c17 -O3 -fvisibility=hidden -fno-plt -Wall -Wextra -Werror
链接: -Wl,-z,max-page-size=16384        （所有目标，无例外）
Guest 内引擎(pc_engine + libphantom_ulx.so) 追加:
      -ffreestanding -fno-stack-protector -ffixed-x18 -mgeneral-regs-only
      -static -nostdlib -Wl,--image-base=0x2000000000
```
Guest 进程里的 TLS 归 Guest bionic 所有，引擎代码**不得调用任何 libc 函数、不得使用 `__thread`**，因此必须 freestanding。

已验证：第 3 节的头文件、过滤器、SIGSYS 核心用上述 NDK 编译链接通过（`-Werror`），产物为 `EXEC`、基址 `0x2000000000`、全部 `LOAD Align 0x4000`、无未定义符号；过滤器在宿主机 cBPF 解释器单测 29/29 通过。**未验证：AGP/Gradle 组合整包构建、任何真机行为。**

`app/build.gradle.kts` 必须项：
```kotlin
android {
    namespace = "io.github.shtouq.phantomcore"
    compileSdk = 36
    ndkVersion = "30.0.16248370"
    defaultConfig { applicationId = "io.github.shtouq.phantomcore"; minSdk = 34; targetSdk = 34
        ndk { abiFilters += "arm64-v8a" } }
    packaging { jniLibs { useLegacyPackaging = true } }   // 可执行 lib*.so 必须解压到 nativeLibraryDir
    externalNativeBuild { cmake { path = file("../native/CMakeLists.txt"); version = "3.31.6" } }
    buildTypes {
        getByName("debug") { isDebuggable = true }
        create("qa") { initWith(getByName("release")); isDebuggable = true   // 验收唯一使用的变体
            signingConfig = signingConfigs.getByName("debug"); matchingFallbacks += "release" }
    }
}
```
`debuggable` 由 buildType 生成，不在 Manifest 手写。**所有 AC 用 `qa` 包验收**，进程与文件一律经 `adb shell run-as io.github.shtouq.phantomcore` 读取。`release` 变体不可调试且不用于验收。

---

## 2. 目录结构、模块与开工顺序

### 2.1 目录（全部新建）

```text
settings.gradle.kts                  仓库与 :app 模块声明
build.gradle.kts                     AGP 9.3.3
gradle.properties                    AndroidX 关闭、JVM 参数
gradle/wrapper/                      Gradle 9.5.0
app/
  build.gradle.kts                   见 1.1
  src/main/AndroidManifest.xml       Activity + 前台服务(specialUse)
  src/main/java/io/github/shtouq/phantomcore/
    MainActivity.kt                  启动/停止、终端输入输出、PPK 横幅
    GuestService.kt                  前台服务；ProcessBuilder 启动 libphantom_init.so
    RootfsInstaller.kt               校验 files/guest/rootfs 清单；部署 assets 内 Guest 程序
    PpkDetector.kt                   PPK 双态判定
    CtlClient.kt                     调 libphantom_jni 访问 ctl.sock
    GuestSurfaceView.kt              SurfaceHolder 回调，交给 native 渲染线程
native/
  CMakeLists.txt                     汇总；统一链接参数
  cmake/exe_as_lib.cmake             add_executable 产出 lib*.so 到 CMAKE_LIBRARY_OUTPUT_DIRECTORY
  include/pc/
    pc_base.h                        页对齐宏、错误码
    pc_sc.h                          系统调用号、过滤器接口
    pc_vpid.h                        虚拟 PID 共享表
    pc_binder_wire.h                 binderd 帧与内部结构
    pc_gfx.h                         共享帧缓冲协议
    pc_ctl.h                         控制与诊断接口
    pc_ulx.h                         ELF 加载器接口
  common/
    CMakeLists.txt                   pc_common 静态库(bionic)
    page.c                           g_pc_host_page_size 定义
    log.c                            logcat + files/logs 双写
    ctl_proto.c                      控制帧收发、SCM_RIGHTS
  boot/                              -> libphantom_init.so（监督进程）
    CMakeLists.txt
    init_main.c                      入口、子进程收割、PR_SET_CHILD_SUBREAPER
    probe.c                          M1 探针 -> probe.json
    rlimit.c                         NOFILE 软限提到硬限
    ctl_server.c                     ctl.sock、终端转发、诊断命令
    props.c                          生成单文件 prop_area、property_service 应答 socket
    logsink.c                        /dev/socket/logdw 接收 -> guest.log（代替 logd）
    diag.c                           SIGUSR1 -> vpid.json / binderd.json / pids.json
  engine/                            pc_engine 静态库（freestanding）
    CMakeLists.txt
    raw.h                            trampoline 原型、raw syscall 内联封装
    libc_min.c                       memcpy/memset/strlen/strcmp/格式化最小实现
    seccomp_filter.c                 3.2 过滤器
    sigsys.c                         3.3 信号处理
    dispatch.c                       nr -> 子系统分发
    path.c                           虚拟路径解析（逐级解析符号链接）
    procfs.c                         /proc 合成与 getdents64 改写
    selinuxfs.c                      /sys/fs/selinux 最小虚拟文件
    cred.c                           虚拟 uid/gid
    vpid.c                           vpid 分配/翻译/释放
    proc.c                           clone/wait4/kill/execve
    binder_client.c                  ioctl/mmap -> binderd 帧
    fdcloak.c                        引擎 fd 高槽位管理
  ulx/                               -> libphantom_ulx.so
    CMakeLists.txt
    start.S                          _start，取 argc/argv/auxv
    ulx_main.c                       解析参数、装过滤器与 handler、调 map/stack
    elf_map.c                        PT_LOAD 匿名映射
    stack.c                          argv/envp/auxv 构造
    shebang.c                        #! 解析
    enter.S                          切栈跳转
  binderd/                           -> libphantom_binderd.so
    CMakeLists.txt
    main.c                           监听、epoll
    proc.c                           进程/线程连接、map memfd 分配
    node.c                           node/ref、对象翻译
    txn.c                            事务、事务栈、oneway 队列
    death.c                          死亡通知
    freeze.c                         BINDER_FREEZE/FROZEN_INFO
    stats.c                          只读计数
  jni/                               -> libphantom_jni.so（宿主 App 进程）
    CMakeLists.txt
    jni_ctl.c                        ctl.sock 客户端、收 memfd
    jni_gfx.c                        EGL/GLES2 上传线程、frames.csv
  guest/                             NDK 构建的 Guest 程序（打进 assets，部署到 rootfs/data/local/tmp）
    CMakeLists.txt
    guest_init.c                     vpid 1：linkerconfig -> servicemanager -> pc_testservice -> sh
    pc_gfxdemo.c                     动态画面
    pc_testservice.c                 dlopen libbinder_ndk.so 注册 "pc.test"
    pc_bindertest.c                  AC-04 压测
    t_exec.c                         AC-02
    t_syscall.c                      AC-03
    t_vpid.c                         AC-05
  host_tests/
    CMakeLists.txt
    filter_test.c                    BPF 解释器单测
    binderd_test.c                   两个假客户端跑事务/死亡/oneway
    vpid_test.c                      并发分配释放
    fb_test.c                        三缓冲无撕裂
tools/
  prepare_image.sh  closure.py       镜像裁剪与依赖闭包检查
  push_image.sh  ppk_check.sh        部署、PPK 状态回写
  redline_scan.sh  check_align.sh    静态扫描
  ac/ac01.sh … ac08.sh               每条验收一个脚本，输出进 evidence/<AC>/
```
`.gitignore` 已有内容不动；镜像与 rootfs 不入库（放仓库外 `image-work/`）。

打包要点（Step 1 必须先验证）：AGP 默认只打包 `.so` 库目标。`exe_as_lib.cmake` 设置 `PREFIX "lib"`、`SUFFIX ".so"`、`RUNTIME_OUTPUT_DIRECTORY ${CMAKE_LIBRARY_OUTPUT_DIRECTORY}`；判据 `unzip -l app-qa.apk | grep lib/arm64-v8a` 能看到 4 个 `libphantom_*.so`。若缺失，退路是 Gradle 任务把可执行文件复制进 `jniLibs`。

### 2.2 进程与线程模型

```text
App 进程(UI + 渲染线程) ──fork/exec──> libphantom_init.so (监督, 单线程 epoll)
        │                                ├─> libphantom_binderd.so (单线程 epoll)
        │  ctl.sock + fb memfd           └─> libphantom_ulx.so → guest_init (vpid 1)
        └────────────────────────────────        ├─> servicemanager (vuid 1000)
                                                 ├─> pc_testservice (vuid 2000, binder 线程池)
                                                 ├─> pc_gfxdemo
                                                 └─> sh → toybox / service / dumpsys
```
Guest 进程内**没有引擎后台线程**。命令行基线常驻进程 < 10 个；压测时可超过 32，所以仍要求解除 PPK。

### 2.3 M1–M7 定义

| 模块 | 职责边界 | 输入 → 输出 | 落盘(相对 `files/`) | 线程/进程 | 上下游 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| M1 boot | 引导、探针、rlimit、PPK 提示、监督 | App 启动参数(rootfs, nativeLibraryDir) → probe.json、ctl.sock | `diag/probe.json` `diag/ppk.json` `run/pids.json` | 监督进程单线程 | 上游 App；拉起 M4、M2 |
| M2 ulx | 把 Guest ELF 装入匿名内存并跳转 | `pc_ulx_req_t` → 进入 entry 或 -errno | 无 | 被执行进程自身 | 被 M1 首次启动、被 M3 execve 再入 |
| M3 engine | 过滤、SIGSYS、路径/proc/cred | 陷入的 nr+args → x0 | 读 rootfs | 触发线程同步执行 | 调 M2、M4、M5 |
| M4 binderd | Binder 语义 | `pc_bw_hdr_t` 帧 → BR 流 | `run/binderd.sock` `diag/binderd.json` | 独立进程单线程，任何操作不阻塞 | 客户端=M3 binder_client |
| M5 vpid | PID 翻译与回收 | host_pid ↔ vpid | 共享 memfd；`diag/vpid.json` | 无线程，原子操作 | M3、M4、监督进程 |
| M6 gfx | 帧协议与上屏 | fb memfd → Surface | `diag/frames.csv` | App 内 1 个渲染线程(Choreographer) | 生产者 pc_gfxdemo |
| M7 cli | 镜像、guest_init、终端 | ctl 的 SH_STDIN → SH_STDOUT | `guest/rootfs/` `logs/guest.log` `diag/boot.csv` | Guest 进程组；管道(无 pty) | 依赖 M1–M5 |

M1 补充：
- 引导文件名固定：`libphantom_init.so`、`libphantom_ulx.so`、`libphantom_binderd.so`、`libphantom_jni.so`。前三个是可执行文件，只从 `applicationInfo.nativeLibraryDir` 执行。
- `probe.json` 字段：`page_size, kernel, android_release, sdk, soc_model, memfd(ok|fallback_tmpfile|fallback_unlinked), seccomp, tracer_pid, nofile_soft, nofile_hard, self_exe, ppk_state, ppk_source, ts`。页大小用 `sysconf(_SC_PAGESIZE)`；freestanding 的 ulx 读 auxv `AT_PAGESZ`。
- **PPK 双态**：`ppk_state ∈ {NOT_LIFTED, LIFTED}`，证明不了就是 `NOT_LIFTED`。判 `LIFTED` 的条件：(a) `tools/ppk_check.sh` 经 adb 读到 `settings_enable_monitor_phantom_procs=false` 且 `max_phantom_processes=2147483647` 并回写 `ppk.json`；或 (b) App 读到前者为 `false`（读取抛 `SecurityException` 视为未知）且主动探测 40 个 sleep 子进程 90 秒无一死亡。开机后、每次启动 Guest 前重判。`NOT_LIFTED`：UI 红色横幅显示 D-02 三条命令，日志 `PC_PPK state=NOT_LIFTED source=…`；`LIFTED`：绿色状态行，日志同格式。

M2 补充（加载与 execve 语义，**本方案的关键设计决定**）：
- Guest `execve` 陷入后，handler 经 trampoline 对 `nativeLibraryDir/libphantom_ulx.so` 做**真实 execve**（合法可执行位置，PID 不变），参数携带目标 Guest 路径、原 argv/envp、vpid_fd、cloak_base。内核负责结束其他线程、处理 vfork、关闭 `FD_CLOEXEC`，新地址空间里由 ULX 复刻 binfmt_elf。可写目录里的文件**从不**被 execve。PRD M2 写的"在当前进程地址空间内"按"同一进程、ULX 加载"实现，不做自我搬迁。
- execve 前：先校验目标存在、ELF64/AArch64、解释器存在，失败返回 -errno 给调用者；把信号掩码设为 `uc_sigmask` 去掉 SIGSYS。新 stub 第一批 syscall 全在 trampoline 内，先装 handler 再解除 SIGSYS 阻塞。过滤器已继承，带 `--inherited` 不重复安装。
- ELF：支持 `ET_DYN`/`ET_EXEC`，按 `max(p_align)` 对齐基址；先 RW 映射拷贝再 `mprotect` 到最终权限；不出现 W+X。仅当 `AT_HWCAP2` 含 BTI 且 ELF 声明 BTI 时加 `PROT_BTI`（778G 不支持）。
- auxv 按 PRD M2 清单填全；`AT_UID/EUID/GID/EGID` 填虚拟值，`AT_SECURE=0`。
- Cloaked FD：引擎 fd（vpid memfd、binder 线程 socket 除外见下、ctl 诊断）迁到 `[cloak_base, nofile_hard)`，`cloak_base = nofile_hard - 64`。跨 execve 需要存活的不设 CLOEXEC；binder 线程 socket/arena 同样放高槽位但设 CLOEXEC。Guest 的 `close/dup3` 命中区间返回 -EBADF，`/proc/self/fd` 列表与 `readlink` 隐藏它们。
- `#!`：最多递归 4 层，超出 -ELOOP。

M3 路径规则（按序匹配，匹配前先把 dirfd+相对路径归一成 Guest 绝对路径，符号链接在 Guest 根内逐级解析，`..` 不得越过根）：

| Guest 路径 | 处理 |
| :--- | :--- |
| `/dev/binder` | 虚拟（见 3.4） |
| `/dev/{null,zero,urandom,random}` | 直通宿主 |
| `/dev/pc_fb0` | 向监督进程要 fb memfd |
| `/dev/__properties__` | 单个 prop_area 文件（bionic 走 `ContextsPreSplit`；其要求 `st_uid=0,st_gid=0`，由 fstat 虚拟化满足） |
| `/dev/socket/*` | `files/run/gs/*`（connect/bind 改写） |
| `/sys/fs/selinux/*` | `selinuxfs.c` 虚拟 status/enforce/access/class（宽容模式） |
| `/proc/<vpid>/{stat,status,cmdline,exe,maps,fd}`、`/proc/self/*` | vpid 翻译；stat/status/cmdline 合成到 memfd；`exe` 返回 Guest 路径；`status` 保留真实 `Seccomp: 2`、`TracerPid` |
| `/proc` 目录 | getdents64 过滤，只留本 Guest 的进程并换成 vpid |
| `/proc/{filesystems,meminfo,cpuinfo,uptime}` | 直通 |
| 其余 `/**` | `files/guest/rootfs/**`；`stat/fstat` 报 uid=gid=0 |

出参（`getcwd`、`readlinkat`、`maps`）去掉宿主前缀。这只做功能需要的翻译，反检测净化属 N-07，不做。

M5 规则：
- bionic 主线程启动时用 `__getpid` 系统调用初始化缓存，陷入后返回 vpid 即可生效。**fork 是坑**：bionic 依赖 `CLONE_CHILD_SETTID` 写入的值，内核写的是宿主 tid；handler 必须去掉 SETTID 标志，自己在子进程把 vtid 写入 `ctid`。
- 只虚拟化进程主线程 id（tid==pid）；其他线程保留宿主 tid（PI futex 需要真实值），`tgkill` 翻译 tgid。
- `clone` 不带 `CLONE_THREAD` 一律按 fork 处理：剥掉 `CLONE_VM|CLONE_VFORK`；传了新栈时在子进程改 `uc` 的 sp；fork 前预留槽位。子进程清空 binder 状态、关闭继承的 binder socket。
- `wait4/waitid` 回收时释放条目；孤儿由监督进程(subreaper)回收释放。`kill(vpid)` 查不到返回 -ESRCH；`kill(-1)`、进程组只作用于表内进程。
- 释放前比对 `host_starttime`，防宿主 PID 复用误杀。

M6/M7 启动链：`guest_init` → `/apex/com.android.runtime/bin/linkerconfig --target /linkerconfig` → `servicemanager` → `pc_testservice` → `sh`（打印带本次随机 nonce 的就绪行）→ 按需 `pc_gfxdemo`。属性、日志 socket 由监督进程在此之前备好。

### 2.4 开工顺序（最小闭环先行，前一步不过不进下一步）

| Step | 内容 | 本地自测判据 |
| :--- | :--- | :--- |
| 0 | 真机核对：`adb shell getprop ro.product.model; getprop ro.soc.model; getprop ro.build.version.release; getconf PAGE_SIZE; uname -r`；执行 D-02 | Android 14、4096、SoC 为 778G 系列。**若是骁龙 695（印度版 Z6 的配置）立即停下找 Owner** |
| 1 | 工程骨架 + 4 个 lib*.so 打包 + M1 探针 | APK 列表正确；`probe.json` 页大小=getconf；`/proc/<pid>/exe` 指向 nativeLibraryDir |
| 2 | ULX 加载静态测试程序（无过滤器） | 从 `files/` 加载，输出正确，logcat 无 `avc: denied`。**若匿名 RX 被拒，停下上报** |
| 3 | 跑 `tools/prepare_image.sh`、部署 rootfs；ULX + Guest linker64 跑 `/system/bin/sh -c 'echo ok'`（引擎装最小 openat/readlinkat/fstat 路径改写） | 输出 `ok` |
| 4 | 完整过滤器 + SIGSYS + 路径路由 | `filter_test` 全过；`t_syscall` libc 与内联 svc 结果一致；`Seccomp: 2` |
| 5 | vpid + fork/exec/wait | `echo $$`、`ps -A` 正确；`sh -c` 嵌套 100 次 |
| 6 | binderd + binder_client + selinuxfs + servicemanager | `service list` 含 `manager`；先过 `binderd_test` |
| 7 | pc_testservice + 协议套件 + props 补齐 | AC-04 脚本小规模(1000 次)通过；`getprop ro.build.version.sdk`=34 |
| 8 | 终端 UI + guest_init 全链 | AC-07 连续 20 次 |
| 9 | 帧协议 + EGL 上屏 | AC-06 |
| 10 | 全部 ac 脚本、扫描、30 分钟稳定性 | AC-01～08 证据齐 |

Step 2 与 Step 9 互不依赖，可并行。

---

## 3. 核心数据结构、拦截清单、binderd、上屏

### 3.1 头文件（直接按路径落盘；`g_pc_host_page_size` 在 `common/page.c` 与 ulx 各定义一次）

#### `native/include/pc/pc_base.h`

```c
#ifndef PC_BASE_H
#define PC_BASE_H
#include <stddef.h>
#include <stdint.h>
#include <linux/limits.h>

/* 页大小：进程启动时写一次。bionic 进程: (size_t)sysconf(_SC_PAGESIZE)；
 * freestanding 的 ulx stub: 读自身 auxv AT_PAGESZ（与 bionic sysconf 同源）。 */
extern size_t g_pc_host_page_size;

#define PC_PAGE_ALIGN_DOWN(v) ((uintptr_t)(v) & ~((uintptr_t)g_pc_host_page_size - 1u))
#define PC_PAGE_ALIGN_UP(v)   PC_PAGE_ALIGN_DOWN((uintptr_t)(v) + g_pc_host_page_size - 1u)
#define PC_PATH_MAX PATH_MAX
#define PC_PROTO_VERSION 1u

typedef enum pc_err {
    PC_OK = 0,
    PC_E_SYS = -1,        /* 系统调用失败，附带 -errno */
    PC_E_NOMEM = -2,
    PC_E_ELF = -3,        /* 非法/不支持的 ELF */
    PC_E_INTERP = -4,     /* linker64 缺失 */
    PC_E_PROTO = -5,      /* IPC 帧版本/长度错误 */
    PC_E_NOSLOT = -6,     /* 定长表已满 */
    PC_E_NOENT = -7,
    PC_E_PERM = -8,
    PC_E_DEAD = -9,       /* 对端进程已退出 */
    PC_E_TIMEOUT = -10
} pc_err_t;

#if !__STDC_HOSTED__
#else
#include <unistd.h>
static inline void pc_page_init(void) { g_pc_host_page_size = (size_t)sysconf(_SC_PAGESIZE); }
#endif
#endif
```

#### `native/include/pc/pc_vpid.h`

```c
#ifndef PC_VPID_H
#define PC_VPID_H
#include <stdatomic.h>
#include <stdint.h>

#define PC_VPID_SLOTS 1024u
#define PC_VPID_MAGIC 0x44495056u /* "VPID" */

enum pc_vpid_state { PC_VP_FREE = 0, PC_VP_RESERVED = 1, PC_VP_LIVE = 2, PC_VP_ZOMBIE = 3 };

typedef struct pc_vpid_entry {
    _Atomic uint32_t state;      /* enum pc_vpid_state，写字段后 release 置 LIVE */
    int32_t  vpid;               /* 单调递增，Guest init = 1，不复用 */
    int32_t  host_pid;           /* 主线程 tid == pid */
    int32_t  vppid;
    int32_t  vpgid, vsid;
    uint32_t vuid, vgid;         /* 默认 2000(shell)；servicemanager 1000 */
    uint64_t host_starttime;     /* /proc/<pid>/stat 第 22 字段，识别宿主 PID 复用 */
    int32_t  exit_status;
    uint32_t reserved;
    char     guest_exe[192];     /* 供 /proc/<vpid>/exe、cmdline 合成；超长截断 */
} pc_vpid_entry_t;

typedef struct pc_vpid_table {   /* memfd，MAP_SHARED，所有 Guest 进程 + 监督进程 */
    uint32_t magic, version;
    _Atomic int32_t  next_vpid;
    _Atomic uint32_t live_count;
    _Atomic uint64_t total_alloc, total_release;
    pc_vpid_entry_t e[PC_VPID_SLOTS];
} pc_vpid_table_t;
#endif
```

#### `native/include/pc/pc_ulx.h`

```c
#ifndef PC_ULX_H
#define PC_ULX_H
#include <elf.h>
#include <stdint.h>
#include "pc_base.h"

typedef struct pc_ulx_image {
    uintptr_t load_bias, map_lo, map_hi;
    uintptr_t entry, phdr;
    uint16_t  phnum, phent, e_type;
    uint64_t  max_align;            /* max(p_align, 页)；GSI Android 14 实测 0x10000 */
    char      interp[256];          /* PT_INTERP，空串 = 静态 */
} pc_ulx_image_t;

typedef struct pc_ulx_req {
    const char *guest_root, *guest_path;
    const char *const *argv, *const *envp;
    uint32_t shebang_depth;         /* 上限 4，超出 -ELOOP */
    int vpid_fd, cloak_base;
    uint32_t flags;                 /* bit0: seccomp 过滤器已继承，禁止重复安装 */
} pc_ulx_req_t;

pc_err_t pc_ulx_map(int fd, pc_ulx_image_t *out);          /* 匿名映射 + 拷贝 + mprotect */
void *pc_ulx_build_stack(const pc_ulx_req_t *, const pc_ulx_image_t *exe,
                         const pc_ulx_image_t *interp);    /* 返回 16B 对齐 sp */
_Noreturn void pc_ulx_enter(void *sp, uintptr_t entry);    /* asm: mov sp; 清 x0..x7; br */
#endif
```

#### `native/include/pc/pc_binder_wire.h`

```c
#ifndef PC_BINDER_WIRE_H
#define PC_BINDER_WIRE_H
#include <stdint.h>
#include <linux/android/binder.h>   /* BC_* / BR_* / flat_binder_object 一律用 UAPI，不自定义 */
#include "pc_base.h"

/* 传输：AF_UNIX SOCK_SEQPACKET，一帧一个 sendmsg；大载荷放 per-thread arena memfd。 */
#define PC_BW_MAGIC       0x52444250u  /* "PBDR" */
#define PC_BW_ARENA_SIZE  (2u << 20)
#define PC_BW_MAP_SIZE    (1u << 20)   /* 每进程事务区 memfd；/dev/binder 返回的 fd 是进程控制 socket(可 epoll) */
#define PC_BW_MAX_FDS     64u

enum pc_bw_type {
    PC_BW_OPEN = 1,      /* c->s 进程首次打开 binder；s->c OPEN_OK + SCM_RIGHTS(map memfd) */
    PC_BW_OPEN_OK,
    PC_BW_WORK,          /* s->c 进程 socket 上的就绪通知(servicemanager 走 epoll 轮询) */
    PC_BW_ATTACH,        /* c->s 线程连接：proc_id + SCM_RIGHTS(arena memfd) */
    PC_BW_MMAP,          /* c->s Guest 映射基址 guest_base/len */
    PC_BW_SET_CTX_MGR,   /* BINDER_SET_CONTEXT_MGR[_EXT] */
    PC_BW_SET_MAX_THREADS,
    PC_BW_WRITE_READ,    /* c->s BC 流在 arena[0..write_len)；事务数据紧随其后 */
    PC_BW_READ_DONE,     /* s->c BR 流在 arena[read_off..]；SCM_RIGHTS = 本次投递的 fd */
    PC_BW_FREEZE,        /* BINDER_FREEZE */
    PC_BW_FROZEN_INFO,   /* BINDER_GET_FROZEN_INFO */
    PC_BW_THREAD_EXIT,
    PC_BW_STATS,         /* 只读诊断 */
    PC_BW_ERROR
};

typedef struct pc_bw_hdr {
    uint32_t magic;
    uint16_t version;    /* PC_PROTO_VERSION */
    uint16_t type;       /* enum pc_bw_type */
    uint32_t seq;
    int32_t  status;     /* 应答：0 或 -errno */
    uint32_t proc_id;
    uint32_t tid;        /* Guest 线程 tid */
    uint32_t n_fds;      /* 必须等于 SCM_RIGHTS 实收数，否则整帧丢弃并全部 close */
    uint32_t write_len;
    uint32_t read_off;
    uint32_t read_cap;
    uint32_t read_len;
    uint32_t flags;      /* bit0: O_NONBLOCK */
    uint64_t arg0, arg1; /* MMAP: guest_base,len */
} pc_bw_hdr_t;
_Static_assert(sizeof(pc_bw_hdr_t) == 64, "wire header is 64 bytes");

/* binderd 内部 */
typedef struct pc_binder_proc pc_binder_proc_t;
typedef struct pc_binder_death {
    uint64_t cookie; pc_binder_proc_t *watcher; struct pc_binder_death *next; uint8_t sent;
} pc_binder_death_t;
typedef struct pc_binder_txn pc_binder_txn_t;
typedef struct pc_binder_node {
    pc_binder_proc_t *owner;          /* NULL = owner 已死 */
    uint64_t ptr, cookie;
    uint32_t flags;                   /* FLAT_BINDER_FLAG_*，含 TXN_SECURITY_CTX */
    uint32_t strong, weak;
    uint8_t  has_async_in_flight;     /* oneway 串行：BC_FREE_BUFFER 后放下一条 */
    pc_binder_txn_t *async_head, *async_tail;
    pc_binder_death_t *deaths;
    struct pc_binder_node *next;      /* 属主链表，Phase 1 节点量级仅数千 */
} pc_binder_node_t;
typedef struct pc_binder_ref { uint32_t desc, strong, weak; pc_binder_node_t *node; } pc_binder_ref_t;
struct pc_binder_txn {
    pc_binder_node_t *target;
    pc_binder_proc_t *from_proc, *to_proc;
    int32_t from_tid, to_tid;
    pc_binder_txn_t *from_parent, *to_parent; /* 事务栈：嵌套回调投递回等待线程 */
    uint32_t code, flags, sender_vpid, sender_vuid;
    uint32_t buf_off, data_size, offs_size;   /* 在接收方 map memfd 内 */
    pc_binder_txn_t *qnext;
};
#define PC_BINDER_REFS_MAX 4096u
struct pc_binder_proc {
    uint32_t id; int32_t host_pid, vpid; uint32_t vuid;
    uint64_t guest_map_base; uint32_t map_len; int map_fd; void *srv_map;
    uint32_t max_threads; uint8_t frozen;
    pc_binder_ref_t refs[PC_BINDER_REFS_MAX];  /* 下标即 handle；0 = context manager */
    pc_binder_node_t *nodes;
    pc_binder_txn_t *todo_head, *todo_tail;
};
#endif
```

#### `native/include/pc/pc_gfx.h`

```c
#ifndef PC_GFX_H
#define PC_GFX_H
#include <stdatomic.h>
#include <stdint.h>

#define PC_FB_MAGIC 0x31424650u /* "PFB1" */
#define PC_FB_SLOTS 3u
#define PC_FB_NONE  0xFFFFFFFFu

typedef struct pc_fb_slot { uint64_t frame_seq; uint64_t mono_ns; uint32_t crc32; uint32_t pad; } pc_fb_slot_t;
typedef struct pc_fb_header {         /* memfd 首页；像素区从 data_off 起 */
    uint32_t magic, version;
    uint32_t width, height;           /* 默认 720x1280 */
    uint32_t stride_bytes;            /* width*4, RGBA8888 */
    uint32_t data_off;                /* = PC_PAGE_ALIGN_UP(sizeof(hdr)) */
    uint32_t slot_bytes;              /* = PC_PAGE_ALIGN_UP(stride*height) */
    _Atomic uint32_t latest;          /* 最新完整帧槽位，初始 PC_FB_NONE */
    _Atomic uint32_t reading;         /* 宿主正在读的槽位 */
    _Atomic uint64_t produced, consumed, dropped;
    pc_fb_slot_t slot[PC_FB_SLOTS];
} pc_fb_header_t;

/* 生产者：选一个既非 latest 也非 reading 的槽 */
static inline uint32_t pc_fb_acquire_write(pc_fb_header_t *h) {
    uint32_t l = atomic_load(&h->latest), r = atomic_load(&h->reading);
    for (uint32_t i = 0; i < PC_FB_SLOTS; i++) if (i != l && i != r) return i;
    return 0; /* 3 槽下不可达 */
}
static inline void pc_fb_publish(pc_fb_header_t *h, uint32_t i) {
    atomic_store(&h->latest, i); atomic_fetch_add(&h->produced, 1);
}
/* 消费者：占位后复查，保证生产者不会覆写正在上传的槽 */
static inline uint32_t pc_fb_acquire_read(pc_fb_header_t *h) {
    uint32_t l;
    do { l = atomic_load(&h->latest); if (l == PC_FB_NONE) return l; atomic_store(&h->reading, l); }
    while (atomic_load(&h->latest) != l);
    return l;
}
static inline void pc_fb_release_read(pc_fb_header_t *h) { atomic_store(&h->reading, PC_FB_NONE); }
#endif
```

#### `native/include/pc/pc_ctl.h`

```c
#ifndef PC_CTL_H
#define PC_CTL_H
#include <stdint.h>
/* 监督进程控制 socket: files/run/ctl.sock (SOCK_SEQPACKET, 0600, 校验 SO_PEERCRED uid==自身) */
enum pc_ctl_cmd {
    PC_CTL_START = 1, PC_CTL_STOP, PC_CTL_STATUS,
    PC_CTL_GET_FB,          /* 应答附 SCM_RIGHTS(fb memfd) */
    PC_CTL_SH_STDIN, PC_CTL_SH_STDOUT,
    PC_CTL_VPID_DUMP,       /* 只读：live/zombie/total_alloc/total_release + 条目 JSON */
    PC_CTL_BINDERD_STATS,   /* 只读：procs/nodes/refs/fd_count/txn_total/txn_failed/fd_passed */
    PC_CTL_FDMAP_DUMP       /* 只读：cloaked fd 区间与引擎 fd 清单 */
};
typedef struct pc_ctl_hdr { uint32_t magic; uint16_t version, cmd; uint32_t len; int32_t status; } pc_ctl_hdr_t;
#define PC_CTL_MAGIC 0x4C544350u /* "PCTL" */
#endif
```


### 3.2 最小 Seccomp-BPF 拦截清单

默认 `ALLOW`。动作只用 `ALLOW` / `TRAP` / `ERRNO(ENOSYS)` / 架构不符 `KILL_PROCESS`。安装前 `prctl(PR_SET_NO_NEW_PRIVS,1)`，`cloak_base` 取 `nofile_hard-64`。

| ARM64 号 | 系统调用 | 条件 | 用途 |
| :--- | :--- | :--- | :--- |
| 29 | ioctl | `cmd` type 字节 = `'b'` | binder |
| 222 | mmap | flags = `MAP_PRIVATE\|MAP_NORESERVE` | libbinder 事务区 |
| 220 | clone | 无 `CLONE_THREAD` | fork/vfork 虚拟化 |
| 57 / 24 | close / dup3 | fd ≥ cloak_base | 保护引擎 fd |
| 435/437/436/281 | clone3/openat2/close_range/execveat | 无条件 ENOSYS | 迫使走已接管的老接口 |
| 56,79,80,291,48,439,78,61,17,49 | openat,newfstatat,fstat,statx,faccessat,faccessat2,readlinkat,getdents64,getcwd,chdir | 全部 | 路径虚拟化 |
| 5–16,27,33–38,43,45,53,54,88,276 | xattr 族,inotify_add_watch,mknodat,mkdirat,unlinkat,symlinkat,linkat,renameat,statfs,truncate,fchmodat,fchownat,utimensat,renameat2 | 全部 | 路径虚拟化 |
| 200,203 | bind,connect | 全部 | AF_UNIX 路径改写 |
| 221 | execve | 全部 | ULX |
| 172–178 | getpid,getppid,getuid,geteuid,getgid,getegid,gettid | 全部 | 虚拟 PID/UID |
| 95,129,130,131,138,240,260 | waitid,kill,tkill,tgkill,rt_sigqueueinfo,rt_tgsigqueueinfo,wait4 | 全部 | vpid 翻译 |
| 143–152,154–159 | set*id/get*resid,pgrp/session/groups | 全部 | 虚拟凭据与进程组 |
| 134,135 | rt_sigaction,rt_sigprocmask | 全部 | 保护 SIGSYS |

注意：
- **Guest linker64 的 debuggerd 初始化会注册 SIGSYS 处理器**，不虚拟化 `rt_sigaction` 引擎会在第一条指令后失效。SIGSYS 被阻塞时触发 TRAP 会被强杀，所以 `rt_sigprocmask` 与其他信号的 `sa_mask` 都要剔除它。
- 宿主 zygote 自带过滤器也会发 SIGSYS；用 `si_errno != 0x5043` 识别，默认返回 -ENOSYS，`set*id` 返回虚拟成功。
- `ppoll/pselect6/epoll_pwait/rt_sigsuspend` 的临时掩码 Phase 1 不拦；若出现 SIGSYS 强杀再加。
- trampoline 放行使 Guest 跳入该段即可绕过。Phase 1 过滤器是兼容层，不是安全边界。
- 不改写任何可执行页。

#### `native/include/pc/pc_sc.h`

```c
#ifndef PC_SC_H
#define PC_SC_H
#include <stddef.h>
#include <stdint.h>
#include <linux/filter.h>

/* ARM64 (asm-generic) 系统调用号 */
#define PC_NR_setxattr_first 5   /* 5..16 *xattr 路径/fd 族 */
#define PC_NR_xattr_last 16
#define PC_NR_getcwd 17
#define PC_NR_dup3 24
#define PC_NR_inotify_add_watch 27
#define PC_NR_ioctl 29
#define PC_NR_mknodat 33
#define PC_NR_mkdirat 34
#define PC_NR_unlinkat 35
#define PC_NR_symlinkat 36
#define PC_NR_linkat 37
#define PC_NR_renameat 38
#define PC_NR_statfs 43
#define PC_NR_truncate 45
#define PC_NR_faccessat 48
#define PC_NR_chdir 49
#define PC_NR_fchmodat 53
#define PC_NR_fchownat 54
#define PC_NR_openat 56
#define PC_NR_close 57
#define PC_NR_getdents64 61
#define PC_NR_readlinkat 78
#define PC_NR_newfstatat 79
#define PC_NR_fstat 80
#define PC_NR_utimensat 88
#define PC_NR_waitid 95
#define PC_NR_kill 129
#define PC_NR_tkill 130
#define PC_NR_tgkill 131
#define PC_NR_rt_sigaction 134
#define PC_NR_rt_sigprocmask 135
#define PC_NR_rt_sigqueueinfo 138
#define PC_NR_setregid 143        /* 143..152 set*id/get*resid/setfs*id */
#define PC_NR_setfsgid 152
#define PC_NR_setpgid 154         /* 154..159 pgrp/sid/groups */
#define PC_NR_setgroups 159
#define PC_NR_getpid 172          /* 172..178 getpid..gettid */
#define PC_NR_gettid 178
#define PC_NR_bind 200
#define PC_NR_connect 203
#define PC_NR_clone 220
#define PC_NR_execve 221
#define PC_NR_mmap 222
#define PC_NR_rt_tgsigqueueinfo 240
#define PC_NR_wait4 260
#define PC_NR_renameat2 276
#define PC_NR_execveat 281
#define PC_NR_statx 291
#define PC_NR_clone3 435
#define PC_NR_close_range 436
#define PC_NR_openat2 437
#define PC_NR_faccessat2 439

#define PC_SECCOMP_COOKIE 0x5043u  /* SECCOMP_RET_DATA，区分宿主 zygote 过滤器的 SIGSYS */
#define PC_BPF_MAX 512u

/* 返回指令条数。tramp 区间不得跨 4GiB 边界。 */
size_t pc_build_filter(struct sock_filter *f, uintptr_t tramp_lo, uintptr_t tramp_hi, uint32_t cloak_base);
#endif
```

#### `native/engine/seccomp_filter.c`

```c
#include <errno.h>
#include <linux/audit.h>
#include <linux/sched.h>
#include <linux/seccomp.h>
#include <sys/mman.h>
#include "pc/pc_sc.h"

#define ARG_LO(i) (offsetof(struct seccomp_data, args) + 8u * (i)) /* 小端低 32 位 */
#define LD(off)        f[n++] = (struct sock_filter)BPF_STMT(BPF_LD|BPF_W|BPF_ABS, (uint32_t)(off))
#define RET(v)         f[n++] = (struct sock_filter)BPF_STMT(BPF_RET|BPF_K, (v))
#define JMP(op,k,t,e)  f[n++] = (struct sock_filter)BPF_JUMP(BPF_JMP|(op)|BPF_K, (k), (t), (e))
#define TRAP           (SECCOMP_RET_TRAP | PC_SECCOMP_COOKIE)
#define TRAP_NR(x)     do { JMP(BPF_JEQ, (x), 0, 1); RET(TRAP); } while (0)
#define TRAP_RANGE(a,b) do { JMP(BPF_JGE, (a), 0, 2); JMP(BPF_JGT, (b), 1, 0); RET(TRAP); } while (0)
#define ENOSYS_NR(x)   do { JMP(BPF_JEQ, (x), 0, 1); RET(SECCOMP_RET_ERRNO | ENOSYS); } while (0)

size_t pc_build_filter(struct sock_filter *f, uintptr_t lo, uintptr_t hi, uint32_t cloak_base) {
    size_t n = 0;
    LD(offsetof(struct seccomp_data, arch));
    JMP(BPF_JEQ, AUDIT_ARCH_AARCH64, 1, 0);
    RET(SECCOMP_RET_KILL_PROCESS);
    /* 1. trampoline 放行（防递归） */
    LD(offsetof(struct seccomp_data, instruction_pointer) + 4);
    JMP(BPF_JEQ, (uint32_t)((uint64_t)lo >> 32), 0, 4);
    LD(offsetof(struct seccomp_data, instruction_pointer));
    JMP(BPF_JGE, (uint32_t)lo, 0, 2);
    JMP(BPF_JGE, (uint32_t)hi, 1, 0);
    RET(SECCOMP_RET_ALLOW);
    LD(offsetof(struct seccomp_data, nr));
    /* 2. 带参数条件的规则；每段结束时重新装载 nr */
    JMP(BPF_JEQ, PC_NR_ioctl, 0, 5);            /* 仅 binder ioctl: type 'b' */
    LD(ARG_LO(1));
    f[n++] = (struct sock_filter)BPF_STMT(BPF_ALU|BPF_AND|BPF_K, 0xff00u);
    JMP(BPF_JEQ, (uint32_t)'b' << 8, 0, 1);
    RET(TRAP);
    RET(SECCOMP_RET_ALLOW);
    JMP(BPF_JEQ, PC_NR_mmap, 0, 4);             /* libbinder 事务区映射 */
    LD(ARG_LO(3));
    JMP(BPF_JEQ, MAP_PRIVATE | MAP_NORESERVE, 0, 1);
    RET(TRAP);
    RET(SECCOMP_RET_ALLOW);
    JMP(BPF_JEQ, PC_NR_clone, 0, 4);            /* 线程放行，进程创建接管 */
    LD(ARG_LO(0));
    JMP(BPF_JSET, CLONE_THREAD, 1, 0);
    RET(TRAP);
    RET(SECCOMP_RET_ALLOW);
    JMP(BPF_JEQ, PC_NR_close, 0, 4);            /* 保护 cloaked fd */
    LD(ARG_LO(0));
    JMP(BPF_JGE, cloak_base, 0, 1);
    RET(TRAP);
    RET(SECCOMP_RET_ALLOW);
    JMP(BPF_JEQ, PC_NR_dup3, 0, 4);
    LD(ARG_LO(1));
    JMP(BPF_JGE, cloak_base, 0, 1);
    RET(TRAP);
    RET(SECCOMP_RET_ALLOW);
    /* 3. 无条件规则 */
    ENOSYS_NR(PC_NR_clone3); ENOSYS_NR(PC_NR_openat2);
    ENOSYS_NR(PC_NR_close_range); ENOSYS_NR(PC_NR_execveat);
    TRAP_NR(PC_NR_openat); TRAP_NR(PC_NR_newfstatat); TRAP_NR(PC_NR_fstat); TRAP_NR(PC_NR_statx);
    TRAP_NR(PC_NR_faccessat); TRAP_NR(PC_NR_faccessat2); TRAP_NR(PC_NR_readlinkat);
    TRAP_NR(PC_NR_getdents64); TRAP_NR(PC_NR_getcwd); TRAP_NR(PC_NR_chdir);
    TRAP_RANGE(PC_NR_setxattr_first, PC_NR_xattr_last);
    TRAP_NR(PC_NR_inotify_add_watch); TRAP_NR(PC_NR_mknodat); TRAP_NR(PC_NR_mkdirat);
    TRAP_NR(PC_NR_unlinkat); TRAP_NR(PC_NR_symlinkat); TRAP_NR(PC_NR_linkat);
    TRAP_NR(PC_NR_renameat); TRAP_NR(PC_NR_renameat2); TRAP_NR(PC_NR_statfs);
    TRAP_NR(PC_NR_truncate); TRAP_NR(PC_NR_fchmodat); TRAP_NR(PC_NR_fchownat);
    TRAP_NR(PC_NR_utimensat); TRAP_NR(PC_NR_connect); TRAP_NR(PC_NR_bind);
    TRAP_NR(PC_NR_execve);
    TRAP_NR(PC_NR_wait4); TRAP_NR(PC_NR_waitid); TRAP_NR(PC_NR_kill); TRAP_NR(PC_NR_tkill);
    TRAP_NR(PC_NR_tgkill); TRAP_NR(PC_NR_rt_sigqueueinfo); TRAP_NR(PC_NR_rt_tgsigqueueinfo);
    TRAP_NR(PC_NR_rt_sigaction); TRAP_NR(PC_NR_rt_sigprocmask);
    TRAP_RANGE(PC_NR_setregid, PC_NR_setfsgid);
    TRAP_RANGE(PC_NR_setpgid, PC_NR_setgroups);
    TRAP_RANGE(PC_NR_getpid, PC_NR_gettid);
    RET(SECCOMP_RET_ALLOW);
    return n;
}
```


### 3.3 SIGSYS 处理机制

下面是可编译核心；`pc_dispatch` 在 `dispatch.c` 实现。约束：只改 `x0`；freestanding、`-ffixed-x18`；handler 栈用量 ≤ 4KB 量级（跑在 bionic 给线程分配的备用栈上），路径缓冲用按槽位 CAS 申请的静态池；不持锁等待；阻塞调用被信号打断返回 -EINTR。

#### `native/engine/sigsys.c`

```c
#include <stdint.h>
#include <signal.h>
#include <ucontext.h>
#include <linux/sched.h>
#include <linux/seccomp.h>
#include "pc/pc_sc.h"

/* 唯一允许发 svc 的地方；过滤器按 [__start_pc_tramp, __stop_pc_tramp) 放行 */
__asm__(".section pc_tramp,\"ax\",@progbits\n.balign 4\n"
        ".global pc_raw_syscall6\n.hidden pc_raw_syscall6\n.type pc_raw_syscall6,%function\n"
        "pc_raw_syscall6:\n mov x8,x0\n mov x0,x1\n mov x1,x2\n mov x2,x3\n mov x3,x4\n"
        " mov x4,x5\n mov x5,x6\n svc #0\n ret\n.previous\n");
long pc_raw_syscall6(long nr, long a, long b, long c, long d, long e, long f);

struct pc_ksigaction { void *handler; unsigned long flags; void *restorer; uint64_t mask; };
#define PC_SIGBIT(s) (1ull << ((s) - 1))
static struct pc_ksigaction g_guest_sigsys;  /* Guest 眼中的 SIGSYS 处理器 */

long pc_dispatch(long nr, const uint64_t a[6], ucontext_t *uc);      /* 本引擎拦下的，返回值或 -errno */
long pc_host_filtered(long nr, const uint64_t a[6]);                  /* 宿主 zygote 过滤器拦下的 */

static long pc_virt_sigaction(const uint64_t a[6]) {
    int sig = (int)a[0];
    const struct pc_ksigaction *in = (const void *)a[1];
    struct pc_ksigaction *old = (void *)a[2], tmp;
    if (a[3] != sizeof(uint64_t)) return -22;
    if (sig == SIGSYS) {                     /* 不下发内核，只记账 */
        struct pc_ksigaction prev = g_guest_sigsys;
        if (in) g_guest_sigsys = *in;
        if (old) *old = prev;
        return 0;
    }
    if (in) { tmp = *in; tmp.mask &= ~PC_SIGBIT(SIGSYS); }
    return pc_raw_syscall6(PC_NR_rt_sigaction, sig, in ? (long)&tmp : 0, (long)old, 8, 0, 0);
}

/* 必须改 uc_sigmask：在 handler 里直接调 sigprocmask 会被 sigreturn 覆盖 */
static long pc_virt_sigprocmask(const uint64_t a[6], ucontext_t *uc) {
    uint64_t *cur = (uint64_t *)&uc->uc_sigmask, set;
    if (a[3] != sizeof(uint64_t)) return -22;
    uint64_t before = *cur;
    if (a[1]) {
        set = *(const uint64_t *)a[1] & ~PC_SIGBIT(SIGSYS);
        switch ((int)a[0]) {
        case SIG_BLOCK:   *cur |= set; break;
        case SIG_UNBLOCK: *cur &= ~set; break;
        case SIG_SETMASK: *cur = set; break;
        default: return -22;
        }
    }
    if (a[2]) *(uint64_t *)a[2] = before;
    return 0;
}

static void pc_sigsys_handler(int sig, siginfo_t *si, void *ctx) {
    ucontext_t *uc = ctx;
    (void)sig;
    if (si->si_code != 1 /* SYS_SECCOMP */) return;   /* 用户 kill 来的 SIGSYS 转发 g_guest_sigsys */
    long nr = (long)uc->uc_mcontext.regs[8];
    uint64_t a[6];
    for (int i = 0; i < 6; i++) a[i] = uc->uc_mcontext.regs[i];
    long r;
    if (si->si_errno != (int)PC_SECCOMP_COOKIE) r = pc_host_filtered(nr, a);
    else if (nr == PC_NR_rt_sigaction) r = pc_virt_sigaction(a);
    else if (nr == PC_NR_rt_sigprocmask) r = pc_virt_sigprocmask(a, uc);
    else r = pc_dispatch(nr, a, uc);
    uc->uc_mcontext.regs[0] = (uint64_t)r;           /* 只改 x0；不碰 x18/sp */
}

int pc_sigsys_install(void) {
    struct pc_ksigaction sa = {0};
    sa.handler = (void *)pc_sigsys_handler;
    /* SA_NODEFER：handler 内若被 Guest 异步信号打断且其又触发 TRAP，可重入而不是被内核强杀 */
    sa.flags = SA_SIGINFO | SA_ONSTACK | SA_NODEFER;
    long r = pc_raw_syscall6(PC_NR_rt_sigaction, SIGSYS, (long)&sa, 0, 8, 0, 0);
    if (r) return (int)r;
    uint64_t unb = PC_SIGBIT(SIGSYS);
    return (int)pc_raw_syscall6(PC_NR_rt_sigprocmask, SIG_UNBLOCK, (long)&unb, 0, 8, 0, 0);
}
```


### 3.4 binderd 最小命令集

**传输**：`files/run/binderd.sock`（`AF_UNIX SOCK_SEQPACKET`，0600，校验 `SO_PEERCRED` uid）。帧头 `pc_bw_hdr_t`；BC/BR 流与事务数据走 per-thread arena memfd；fd 走 `SCM_RIGHTS`。

**客户端语义**：
1. `openat("/dev/binder")`：建进程控制 socket，发 `PC_BW_OPEN`，保存返回的 map memfd，**把 socket 作为 binder fd 返回给 Guest**（`servicemanager` 要对它 `epoll`，memfd/普通文件不能进 epoll）。
2. `mmap(binder_fd, 1MiB−2页, PROT_READ, MAP_PRIVATE|MAP_NORESERVE)`：handler 改为映射 map memfd，另建一份引擎用 RW 映射用于回填 fd 号，发 `PC_BW_MMAP` 上报基址。
3. 每个线程首次 ioctl 时建自己的连接和 arena（`PC_BW_ATTACH`）；`BINDER_WRITE_READ` = 一帧请求 + 阻塞收一帧应答。
4. 进程死亡 = 控制 socket EOF → 清理节点、发死亡通知、回 `BR_DEAD_REPLY`。

| 类别 | 必须支持 |
| :--- | :--- |
| ioctl | `BINDER_WRITE_READ`、`BINDER_VERSION`(返回 8)、`SET_MAX_THREADS`、`SET_CONTEXT_MGR`、`SET_CONTEXT_MGR_EXT`、`THREAD_EXIT`、`ENABLE_ONEWAY_SPAM_DETECTION`、`FREEZE`、`GET_FROZEN_INFO` |
| BC_* | TRANSACTION、REPLY、FREE_BUFFER、INCREFS、ACQUIRE、RELEASE、DECREFS、INCREFS_DONE、ACQUIRE_DONE、REGISTER_LOOPER、ENTER_LOOPER、EXIT_LOOPER、REQUEST_DEATH_NOTIFICATION、CLEAR_DEATH_NOTIFICATION、DEAD_BINDER_DONE |
| BR_* | NOOP、TRANSACTION、TRANSACTION_SEC_CTX、REPLY、TRANSACTION_COMPLETE、ERROR、DEAD_REPLY、FAILED_REPLY、FROZEN_REPLY、INCREFS、ACQUIRE、RELEASE、DECREFS、SPAWN_LOOPER、DEAD_BINDER、CLEAR_DEATH_NOTIFICATION_DONE、ONEWAY_SPAM_SUSPECT、TRANSACTION_PENDING_FROZEN |
| 对象 | BINDER、WEAK_BINDER、HANDLE、WEAK_HANDLE、FD |
| 明确不做 | `BC_*_SG`、`FDA`、`PTR`（HIDL 用；收到回 `BR_FAILED_REPLY` 并记日志）、hwbinder、vndbinder |

- 事务缓冲分配：map memfd 内首适配空闲链表，16B 对齐；oneway 累计不超过一半。
- 同步事务按 `from_parent/to_parent` 栈投递嵌套回调到等待线程。
- `FLAT_BINDER_FLAG_TXN_SECURITY_CTX` 节点发 `BR_TRANSACTION_SEC_CTX`，上下文串固定 `u:r:shell:s0`。
- FD：`n_fds` 与实收一致；无 `TF_ACCEPT_FDS` 的回复带 fd → `BR_FAILED_REPLY`；binderd 转发后立即 close 自己的副本；任何错误路径全部 close；接收端 engine 先回填新 fd 号再把 BR 交给 Guest。
- `BC_REQUEST_FREEZE_NOTIFICATION` **不实现**：`android14-release` 的 `IPCThreadState.cpp` 不含该命令，SKILL/references/04 把它列为 Android 14 要求与源码不符。

**ServiceManager 启动**：binderd 监听就绪 → guest_init 以 vuid 1000 启动 `/system/bin/servicemanager`（解释器 `/system/bin/bootstrap/linker64`）→ open/mmap → `SET_CONTEXT_MGR_EXT`（handle 0）→ `ENTER_LOOPER` + epoll → guest_init 轮询 binderd 直到 handle 0 就绪（5 秒超时）。它的 `getcon/selinux_check_access` 由 `selinuxfs.c` 应答，这是 Step 6 的最高不确定项。测试服务以 vuid 2000 注册（该版本拒绝 app 段 uid 注册服务）。

**只读诊断**：`PC_CTL_BINDERD_STATS` / SIGUSR1 → `binderd.json`：`procs,nodes,refs,open_fds,txn_total,txn_failed,oneway_total,fd_passed,death_sent`。

### 3.5 基础 GPU Surface 上屏

```text
pc_gfxdemo (Guest, CPU 画 RGBA8888 720x1280)
   │ openat("/dev/pc_fb0") → fb memfd → mmap(MAP_SHARED)
   │ acquire_write → 画帧 + 写 frame_seq/mono_ns/crc32 → publish(latest)
   ▼
fb memfd [header | slot0 | slot1 | slot2]      同步：原子 latest/reading 三缓冲，无锁无阻塞
   ▲ fd 经监督进程 ctl.sock SCM_RIGHTS 给 App
   │
libphantom_jni 渲染线程：AChoreographer 回调 → acquire_read → glTexSubImage2D → release_read
   → 全屏四边形(GLES2) → eglSwapBuffers → ANativeWindow(SurfaceView) → 宿主 SurfaceFlinger/Adreno
```
- 这是一次 CPU 到纹理的拷贝（约 3.7 MB/帧，30fps 约 110 MB/s），Phase 1 可接受；不用 AHardwareBuffer（Guest 侧无 gralloc），不转发 Guest GL 指令。
- 宿主端这里用 GLES 只是贴图，与 N-02 的"Guest GLES 兜底"无关。
- 防假帧内容：大号帧序号、单调时间毫秒、每帧移动的竖条。宿主每帧记 `seq,guest_mono_ns,host_mono_ns,crc_ok` 到 `frames.csv`（crc 每 30 帧抽一次，在 release_read 之前算）。Surface 销毁时停线程并释放 EGL。

---

## 4. 量化阈值（拍定 PRD 第 5 节全部"待架构确认"）

| AC | 拍定值 | 测量口径 | 依据 |
| :--- | :--- | :--- | :--- |
| AC-04 压测 | **100,000 次同步事务，失败 0**；其中 **10,000 次携带 `BINDER_TYPE_FD`**（4 个客户端线程）；另加 10,000 次 oneway、1,000 次嵌套回调、100 次死亡通知；单次超时 1s | 客户端成功数与 binderd `txn_total` 增量交叉核对；FD payload 带随机 token 回读校验；静默 2s 后前后 fd 数差 = 0；p50/p99 只记录 | PRD 下限 1 万；10 万次在 778G 上耗时仍短，能暴露泄漏与竞态 |
| AC-06 帧率 | **60s 平均 ≥ 30 fps；任一 1s 窗口 ≥ 24 fps；相邻帧间隔 ≤ 500ms**；720×1280 | `frames.csv` 按 host_mono_ns 统计；`guest seq` 严格递增 | 110 MB/s 拷贝对 778G 余量大；30 是"持续刷新"的可见底线 |
| AC-07 冷启动 | **连续 20 次成功 ≥ 19 次**；单次超时 **30 秒**；`ro.build.version.sdk` 必须 **= 34** | 冷启动 = `am force-stop` 后无任何残留进程再启动；计时从点启动到带 nonce 的就绪行且 4 条检查命令通过；记中位数/最大值 | 比"10 次 ≥9"样本更大、要求 95%；命令行链只有几个进程 |
| AC-08 时长 | **连续 30 分钟**带周期负载（见第 6 节），前台亮屏 | 1 分钟与 30 分钟两点对比 fd/PSS | 沿用 PRD 建议值；Phase 1 不承诺后台保活 |

AC-02（100/100）与 AC-05（≥1,000 次）沿用 PRD，不下调。

---

## 5. D-03：受控 AOSP 镜像（无重型编译机）

**唯一推荐**：Google 官方 GSI `aosp_arm64-exp-UP1A.231005.007-10754064-68dd726a.zip`
- 页面：https://developer.android.com/topic/generic-system-image/releases （下载需接受其条款；仅本机开发使用，不入库、不再分发）
- 直链：https://dl.google.com/developers/android/udc/images/gsi/aosp_arm64-exp-UP1A.231005.007-10754064-68dd726a.zip
- 大小 933,248,486 字节；SHA-256 `68dd726a861678bb5abb251719e7b95632d9d05d4f097e63e094188a81346c29`

**本机实测（2026-12-24）**：下载后 SHA-256 一致；`system.img` 为 raw ext4；`ro.build.version.sdk=34`，`build.type=user`；下面脚本跑通，rootfs 400 MB，`rootfs.tar.zst` 120 MB；对 sh/toybox/toolbox/servicemanager/service/dumpsys/cmd/logd/linker/linkerconfig/libbinder_ndk 做 `DT_NEEDED` 闭包共 37 个文件、缺失 0。静态闭包不覆盖 `dlopen`，**能否在真机跑起来未验证**。

| 保留 | 剔除 |
| :--- | :--- |
| `/system/{bin,lib64,etc,usr}`、`build.prop` | `/system/{app,priv-app,framework,fonts,media,product,system_ext}`、32 位 `lib` |
| APEX `runtime`（bionic、linker64、linkerconfig）、`i18n`（ICU）、`art`（native 库，去掉 javalib） | 其余 APEX（vndk、conscrypt、tzdata、statsd 等） |
| 空目录 `dev/socket proc sys data/local/tmp linkerconfig` | vbmeta.img、GMS（本来就用无 GMS 版） |

Step 7 若发现 `dlopen` 缺库，只向保留清单追加具体目录，不整包保留。

落盘：开发机 `image-work/{gsi.zip,rootfs/,rootfs.files.sha256,rootfs.tar.zst,*.sha256}`；手机 `files/guest/rootfs/` + `files/guest/rootfs.files.sha256`。

`tools/prepare_image.sh`（已在本机原样跑通）：

```bash
#!/usr/bin/env bash
# 在 Linux x86_64/arm64 电脑或 CI 上运行（不在手机上跑）。依赖: e2fsprogs(debugfs) unzip curl sha256sum zstd tar
set -euo pipefail
URL=https://dl.google.com/developers/android/udc/images/gsi/aosp_arm64-exp-UP1A.231005.007-10754064-68dd726a.zip
SHA=68dd726a861678bb5abb251719e7b95632d9d05d4f097e63e094188a81346c29
W=${1:-image-work}; mkdir -p "$W"; cd "$W"
[ -f gsi.zip ] || curl -fL --retry 3 -o gsi.zip "$URL"
echo "$SHA  gsi.zip" | sha256sum -c -
unzip -o -q gsi.zip system.img
DBG=$(command -v debugfs || echo /usr/sbin/debugfs)
rm -rf rootfs apex_tmp; mkdir -p rootfs/system rootfs/apex apex_tmp
rd() { "$DBG" -R "rdump \"$1\" \"$2\"" "$3" >/dev/null 2>>rdump.log; }
for d in bin lib64 etc usr apex; do rd "/system/$d" rootfs/system system.img; done
"$DBG" -R "dump /system/build.prop rootfs/system/build.prop" system.img 2>>rdump.log
# APEX：.apex 直接解；.capex 先取 original_apex
for n in runtime i18n art; do
  f=$(ls rootfs/system/apex/com.android.$n.*apex | head -1); t=apex_tmp/$n; mkdir -p "$t"
  if unzip -l "$f" | grep -q ' original_apex$'; then unzip -o -q "$f" original_apex -d "$t"; f="$t/original_apex"; fi
  unzip -o -q "$f" apex_payload.img -d "$t"
  magic=$(od -A n -t x1 -j 1080 -N 2 "$t/apex_payload.img" | tr -d ' ')
  [ "$magic" = 53ef ] || { echo "apex $n payload 不是 ext4，停止"; exit 1; }
  mkdir -p rootfs/apex/com.android.$n; rd / rootfs/apex/com.android.$n "$t/apex_payload.img"
done
# 裁剪
rm -rf rootfs/system/apex rootfs/apex/*/lost+found rootfs/apex/com.android.art/javalib
mkdir -p rootfs/{dev/socket,proc,sys,data/local/tmp,linkerconfig}
ln -s system/bin rootfs/bin; ln -s system/etc rootfs/etc
test "$(grep -c '^ro.build.version.sdk=34$' rootfs/system/build.prop)" = 1
(cd rootfs && find . -type f -print0 | LC_ALL=C sort -z | xargs -0 sha256sum) > rootfs.files.sha256
tar --sort=name --owner=0 --group=0 --numeric-owner -C rootfs -cf - . | zstd -q -T0 -f -o rootfs.tar.zst
sha256sum rootfs.tar.zst | tee rootfs.tar.zst.sha256
du -sh rootfs rootfs.tar.zst
```

`tools/push_image.sh`（真机未验证；手机端 tar 不需要 zstd）：

```bash
#!/usr/bin/env bash
set -euo pipefail
W=${1:-image-work}; P=io.github.shtouq.phantomcore
(cd "$W" && sha256sum -c rootfs.tar.zst.sha256)
adb shell "run-as $P sh -c 'rm -rf files/guest && mkdir -p files/guest/rootfs'"
zstd -dc "$W/rootfs.tar.zst" | adb exec-in run-as $P tar -xf - -C files/guest/rootfs
adb exec-in run-as $P sh -c 'cat > files/guest/rootfs.files.sha256' < "$W/rootfs.files.sha256"
adb shell "run-as $P sh -c 'cd files/guest/rootfs && sha256sum -c ../rootfs.files.sha256 | grep -v \": OK\$\" | head'"
```
最后一行无任何输出才算通过。

退路（按序）：
1. SDK 镜像 `system-images;android-34;default;arm64-v8a` r04：https://dl.google.com/android/repository/sys-img/android/arm64-v8a-34_r04.zip ，705,115,396 字节，SHA-1 `d9f2011131919abe952814e041f16f317242c3fa`（清单 https://dl.google.com/android/repository/sys-img/android/sys-img2-3.xml ）。需多一步拆动态分区；链接本机 HEAD 200，内容未拆验。
2. 本地无 Linux 环境时，用 GitHub Actions 公开仓库 Runner 跑同一脚本（rootfs 仅作私有使用；不要把产物公开发布）。
换源只改脚本的 URL/SHA/解包段，引擎不受影响。

---

## 6. 风险矩阵与验收对照

### 6.1 风险

| 级别 | 风险 | 触发信号 | 规避 / 降级 |
| :--- | :--- | :--- | :--- |
| 高 | OriginOS 拒绝匿名 RX 或 App 数据目录内库的 mmap 执行 | `avc: denied { execmem / execute }` | Step 2/3 提前暴露；库映射被拒则追加拦截带 `PROT_EXEC` 的文件 mmap 改匿名拷贝；匿名 RX 被拒则停工报 Owner |
| 高 | SIGSYS 被覆盖/阻塞 | 进程无 tombstone 直接 SIGSYS 死亡 | 3.2/3.3 规则；`t_syscall` 覆盖 sigaction/mask |
| 高 | servicemanager + 虚拟 selinuxfs 不通 | 启动 abort、CHECK 失败 | 连修 3 次切 `pc_servicemanager.c` |
| 高 | bionic/linker 隐含路径与缓存（properties、linkerconfig、pid/tid 缓存） | linker 报找不到库；`$$` 是宿主 PID | Step 3/5 单独判据 |
| 中 | PPK / 厂商查杀 | `PhantomProcessRecord` / `am_kill` | D-02、前台服务、后台白名单 |
| 中 | handler 重入、备用栈溢出 | SIGSEGV 落在 handler | SA_NODEFER 可重入、静态缓冲池 |
| 中 | 全量 openat 陷入导致启动慢 | 冷启动 > 30s | 记录陷入计数；优化路径缓存，Fastpath 不在 Phase 1 |
| 中 | binder 引用计数/事务栈错误 | 泄漏、死锁 | 先过 `binderd_test`；超时 1s 打印事务栈 |
| 低 | 机型 SoC 不符 | Step 0 | 停下找 Owner |
| 低 | 镜像链接失效 | 404 | 第 5 节退路 |

### 6.2 验收对照表

公共前置：`qa` 包；`P=io.github.shtouq.phantomcore`；PID 从 `adb shell run-as $P cat files/run/pids.json` 取。每份证据含 `meta.txt`（`getprop ro.product.model/ro.soc.model/ro.build.fingerprint`、APK SHA-256、git HEAD、`date '+%F %T %z'`）。证据目录 `evidence/AC-0x/`。`tools/ac/*.sh` 按下表实现。guest 命令经 `tools/ac/gsh.sh "<cmd>"`（走 `run-as` 写 ctl，返回带 nonce 的输出）。

| 验收项 | 量化通过标准 | 实测命令 / 步骤 | 必交证据 |
| :--- | :--- | :--- | :--- |
| **AC-01** 引导与探针 | `exe` 落在 `/data/app/…/lib/arm64/libphantom_{init,binderd}.so`；探针页大小=getconf=4096；memfd ok 或回落字段有值；两进程 NOFILE 软=硬；PPK 两态各正确显示一次 | 先在未解除状态启动（`adb shell settings delete global settings_enable_monitor_phantom_procs`，`adb shell /system/bin/device_config delete activity_manager max_phantom_processes` 后重启 App），记录 NOT_LIFTED；执行 D-02、`tools/ppk_check.sh`，记录 LIFTED。`adb shell getconf PAGE_SIZE`；`adb shell uname -r`；`adb shell run-as $P readlink /proc/<pid>/exe`；`… cat /proc/<pid>/limits`；`… cat files/diag/probe.json`；`adb logcat -d -s PC_PPK` | 命令原文输出、probe.json、两张 PPK 界面截图、两条日志 |
| **AC-02** ULX | 100/100 退出码与输出正确；动态、静态、`#!`(2 层)、嵌套 execve 3 层都过；`AT_PAGESZ`=4096；无针对目标的 `execute/execmod` 拒绝；**fd 存活**：带 CLOEXEC 的 fd execve 后 EBADF，不带的仍可读出原 token；cloaked fd 在新镜像内仍有效（`FDMAP_DUMP`）、Guest `ls /proc/self/fd` 看不到、`close` 返回 EBADF | `adb logcat -c`；`gsh.sh "/data/local/tmp/t_exec --loop 100 --fdcheck"`；`adb logcat -d \| grep -E 'avc.*(execute\|execmod)'`；`adb shell run-as $P ls -l /proc/<guest_pid>/fd`（宿主视角应看到高槽位 fd） | t_exec 汇总行、fd 清单两视角、logcat 过滤结果（应为空） |
| **AC-03** 拦截 | 清单内可测调用经 libc 与内联 svc 结果一致，绕过 0；Guest 改写/阻塞 SIGSYS 后仍被接管；`Seccomp: 2`、`TracerPid: 0`；8 线程各 10 万次无 SIGSEGV/SIGBUS | `gsh.sh "/data/local/tmp/t_syscall --all --sigsys-abuse --threads 8"`；运行中 `adb shell run-as $P cat /proc/<guest_pid>/status` | 逐调用对照表、status 原文、logcat 无 fatal signal |
| **AC-04** binder | 见第 4 节；`service list` 含 `manager`、`pc.test`；`service check pc.test` found；`dumpsys pc.test` 返回带 nonce 内容（经 pipe fd）；失败 0；fd 差 0；无 libbinder abort | `gsh.sh "service list; service check pc.test; dumpsys pc.test"`；`gsh.sh "/data/local/tmp/pc_bindertest --iters 100000 --threads 4 --fd-every 10 --oneway 10000 --reentry 1000 --death 100"`；压测前后 `adb shell run-as $P ls /proc/<binderd_pid>/fd \| wc -l`（客户端、服务端同样） | 压测 JSON、前后 binderd.json、fd 计数、logcat |
| **AC-05** vpid | guest_init=1；`$$`、`ps -A` 均 vpid；kill/wait 命中正确；1,000 次 fork/exit（含 exec 500、posix_spawn 100、孤儿 50）后 `live`=基线、`zombie`=0、`total_alloc−total_release=live` | `gsh.sh "echo \$\$; ps -A"`；`adb shell run-as $P ps -A`；压测前 `run-as $P kill -USR1 <init_pid>` 并存 `files/diag/vpid.json`；`gsh.sh "/data/local/tmp/t_vpid --n 1000"`；再导一次 | 前后 vpid.json、t_vpid 输出、宿主/Guest ps 对照 |
| **AC-06** 上屏 | ≥60s；阈值见第 4 节；两张相隔 10s 截图帧号与时间递增且竖条位置不同；无黑屏花屏崩溃 | 启动画面；`adb exec-out screencap -p > t0.png`，10s 后 `t10.png`；`adb shell screenrecord --time-limit 60 /sdcard/ac06.mp4`；`run-as $P cat files/diag/frames.csv`；`adb shell dumpsys SurfaceFlinger --list` | 两张图、录屏、frames.csv、统计脚本输出 |
| **AC-07** 冷启动 | 20 次 ≥19，单次 ≤30s；`id` 含 `uid=2000(shell)`；`ps -A` 有 PID 1 与 servicemanager；`getprop ro.build.version.sdk`=34；就绪 nonce 每次不同 | `tools/ac/ac07.sh`：循环 `adb shell am force-stop $P` → 确认 `run-as $P ps -A` 无残留 → `am start -n $P/.MainActivity --ez autostart true` → 等 nonce → 跑检查 | boot.csv（序号/耗时/结果/nonce）、每次输出、1 张终端截图 |
| **AC-08** 页对齐与稳定 | (a) 扫描 0 命中（白名单须带 `PC_ALLOW:原因`）；(b) 本项目全部原生产物含 Guest 测试程序 `LOAD Align=0x4000`；(c) 30 分钟：无 tombstone、无 EMFILE、无 PPK/LMKD kill、txn_failed=0、binderd 与监督进程 fd 不增、PSS 增长 ≤20%、停止后 vpid 残留 0 | `tools/redline_scan.sh`；`tools/check_align.sh app-qa.apk`；`tools/ac/ac08.sh 1800`，负载：每 1s 100 次事务(其中 5 次传 fd)、gfxdemo 持续绘制、每 10s spawn/exit 10 个子进程、每 60s `service list; dumpsys pc.test`；每 60s 采 `dumpsys meminfo`、fd 数 | 扫描与 readelf 输出、时间序列 CSV、完整 logcat、前后 json |

`tools/redline_scan.sh`：
```bash
#!/usr/bin/env bash
set -u
cd "$(dirname "$0")/.."
RE='\b4096\b|0x1000\b|PAGE_SIZE|io_uring|SECCOMP_RET_USER_NOTIF|SECCOMP_FILTER_FLAG_NEW_LISTENER|execmod|\bmount[[:space:]]*\(|\bunshare\b|CLONE_NEW|\bsetns\b|init_module|/dev/kvm|/dev/gunyah'
OUT=$(grep -rnE "$RE" app/src native tools --include='*.[chS]' --include='*.kt' --include='*.xml' --include='*.cmake' --include='*.txt' --include='*.sh' \
      --exclude=redline_scan.sh --exclude-dir=ac | grep -v 'PC_ALLOW:' || true)
[ -z "$OUT" ] && echo "REDLINE PASS" || { echo "$OUT"; exit 1; }
```
`tools/ac/` 排除在扫描外：这些脚本要在 logcat 里匹配红线关键词。

`check_align.sh`：解压 APK 的 `lib/` 与 assets 内 Guest 程序，`llvm-readelf -lW` 每个 `LOAD` 末列必须为 `0x4000`。

### 6.3 红线反向检查

| 项 | 判据 | 证据 |
| :--- | :--- | :--- |
| Root | `adb shell run-as $P id` 非 uid 0；代码无 `su` 调用；`pm list permissions` 无新增特权 | id 输出、扫描 |
| mount / namespace / KVM / ko | 扫描 0 命中；`run-as $P readlink /proc/<pid>/ns/mnt` 与 App 进程相同 | 扫描、两条 readlink |
| io_uring / USER_NOTIF / execmod | 扫描 0 命中；logcat 无 `execmod` | 扫描、logcat |
| N-01～N-09 | 目录与 2.1 一致，无 ksu/zygisk/overlay/fastboot/recovery/coherence/hal/gpu_probe 目录或符号 | `git ls-files`、`grep -rniE 'ksu\|zygisk\|overlayfs\|fastboot\|coherence\|gfxstream\|gpu_probe' app native` 为空 |

---

## 7. 开发需知的未决项

1. 第 0 节表格中的三处 PRD 口径调整需 Owner 拍板；未拍板前按本方案开工，Step 0–5 不受影响。
2. 无真机 ADB（D-01）则 Step 1 之后的判据都无法完成。
3. 本方案未在任何真机运行过；标注"本机实测/已验证"的仅限：NDK 编译链接、BPF 单测、GSI 下载校验与裁剪。
