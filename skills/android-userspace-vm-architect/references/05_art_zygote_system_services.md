<!--
  Source: android-internals-complete-mastery (v2.0.0), 模块 5：ART、Zygote 与核心系统服务（AMS / ATMS / WMS / DMS / PMS）
  Deep reference manual of the android-userspace-vm-architect skill. Load on demand; the master rules in ../SKILL.md always apply.
-->

# 模块 5：ART、Zygote 与核心系统服务（AMS / ATMS / WMS / DMS / PMS）

## 5.1 Zygote 孵化链路与进程特化

- init 拉起 /system/bin/app_process64 --zygote --start-system-server。
- Zygote 监听 /dev/socket/zygote（以及 Android 10+ 预孵化池 usap_pool_primary）。
- 每当 AMS 启动一个新 App，发送参数给 Zygote，fork() 完成后在子进程执行 specializeAppProcess()：
  1. 切换虚拟 uid/gid/gids（来自 AMS 分配的 10000+ 应用 UID）。
  2. 设置资源限制（setrlimit）与调度策略。
  3. 切换 SELinux 域上下文（setcon）并装载 Android 系统级 Seccomp-BPF 过滤器（所以正常 App 进程天生处于 Seccomp: 2）。
  4. 夹层 Zygisk 最佳切入点：由于受控 app_process64 或拦截器掌控了 specializeAppProcess 前后时机，可直接在不依赖 ptrace 的情况下按白名单 dlopen 模块 .so，执行 preAppSpecialize/postAppSpecialize 回调，并在返回后按需 dlclose 及清洗 maps。

## 5.2 AMS / ATMS、OOM 评分与 Phantom Process Killer

- oom_score_adj 阶梯：-1000 (Native 守护) → -900 (system_server) → -800 (Persistent) → 0 (前台活跃) → 100 (可见) → 200 (可感知/前台服务) → 500 (普通后台服务) → 900~999 (缓存可杀进程)。
- 宿主机 LMKD 风险：在免 Root 架构下，所有 Guest 进程都是宿主机 App 的子进程，宿主机 lmkd 会统计整个进程树（RSS + Swap）并可能整锅端掉。必须配置高优先级宿主机 ForegroundService（合理声明 specialUse/dataSync/mediaPlayback 类型），并在低内存设备（如 ≤6GB 的 OPPO R11）上通过引擎侧限制 Guest ART 堆上限（dalvik.vm.heapgrowthlimit / dalvik.vm.heapsize）与及时 SIGSTOP 冻结后台进程。
- Phantom Process Killer（Android 12–17）：宿主机 ActivityManagerService 中的 PhantomProcessList 限制全系统所有非托管派生子进程总数默认不超过 32 个（MAX_PHANTOM_PROCESSES = 32）。超过即触发 SIGKILL。
  - 解除命令（经无线调试或 Shizuku 执行一次持久生效）：
    ```bash
    adb shell "/system/bin/device_config set_sync_disabled_for_tests persistent"
    adb shell "/system/bin/device_config put activity_manager max_phantom_processes 2147483647"
    adb shell "settings put global settings_enable_monitor_phantom_procs false"
    ```

## 5.3 WMS / DMS 多屏渲染、融合模式与「隐身真后台」原理

- Android 多屏与 Multi-Resume：
  - 从 Android 10 起支持 Multi-Resume：每个可见的 DisplayContent 顶部 Activity 可以同时处于 RESUMED 活跃态。
  - 为什么原生 VirtualDisplay 会触发投屏检测：第三方 SDK 调用 DisplayManager.getDisplays() 时，若发现 displays.length 大于 1、或者当前窗口的 display.getDisplayId() != 0、或者 display.getType() == Display.TYPE_VIRTUAL，或监听到 DisplayListener.onDisplayAdded()，立刻判定为投屏/虚拟环境。
- 受控 AOSP 融合模式「虚拟主屏欺骗」架构：
  - 底层 SurfaceFlinger / hwcomposer 按融合 App 维度维护多个独立的逻辑渲染管线（internal_surface_id），每个管线绑定独立的 3 缓冲 AHardwareBuffer 队列，分别投射到宿主机不同的 CoherenceTaskActivity（通过 FLAG_ACTIVITY_NEW_DOCUMENT | FLAG_ACTIVITY_MULTIPLE_TASK 生成宿主机系统独立多任务卡片，并通过 ShortcutManager 在宿主机桌面创建独立图标）。
  - 在受控 Guest 的 DisplayManagerService（Binder 返回前按 Binder.getCallingUid() 过滤）与 WindowManager 层，对普通非系统 App 永远只暴露一块 displayId == 0、type == TYPE_INTERNAL、尺寸动态等于其当前宿主窗口尺寸的唯一物理主屏，隐藏所有其他融合窗口的逻辑屏。
- 按应用开关「隐身真后台」的 6 维保活机制：
  App 检测自己切后台依赖 6 个信号：① onPause/onStop；② onWindowFocusChanged(false)；③ PowerManager.isInteractive() == false；④ Choreographer VSync 停止；⑤ RunningAppProcessInfo.importance 降级；⑥ 音视频/传感器断流。
  - 开启开关后，宿主机卡片 onStop() 时绝不向 Guest 派发 onPause/onStop，而是在 1ms 内将 hwcomposer 目标从宿主机 SurfaceView 热切换至黑洞 OffscreenSink，同时继续按配置频率（15/30/60Hz）发送虚拟 VSync、锁定该应用窗口焦点 hasWindowFocus = true、保持虚拟电源 Screen ON；配合子开关 headless_skip_raster 跳过宿主 GPU 像素光栅化以削减 50%+ 功耗。

## 5.4 PMS 与存储路径结构

- 现代多用户路径规范：
  - 凭据加密数据（CE）：/data/user/0/<pkg>/（/data/data/<pkg>/ 指向此处的软链接）。
  - 设备加密数据（DE）：/data/user_de/0/<pkg>/。
  - APK 安装目录：Android 11+ 引入随机化混淆目录 /data/app/~~<rand1>==/<pkg>-<rand2>==/base.apk（不再是老版本的 /data/app/<pkg>-1/）。
- Android 14+ artd：取代 installd 负责 ART dexopt 编译，需确保 Guest 内 artd 服务正常注册到 servicemanager，否则安装 APK 会卡死或退回极慢的纯解释执行模式。
