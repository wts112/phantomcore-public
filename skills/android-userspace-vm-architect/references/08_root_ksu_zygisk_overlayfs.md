<!--
  Source: android-internals-complete-mastery (v2.0.0), 模块 8：Root 生态（Magisk / KernelSU / Zygisk / SUSFS）与软件夹层实现规范
  Deep reference manual of the android-userspace-vm-architect skill. Load on demand; the master rules in ../SKILL.md always apply.
-->

# 模块 8：Root 生态（Magisk / KernelSU / Zygisk / SUSFS）与软件夹层实现规范

## 8.1 KernelSU 协议代际演进（2024–2026）

- 旧版协议（已逐步淘汰，易被侧信道测速）：通过 prctl(0xDEADBEEF, cmd, arg2, arg3, &result) 通信。风险在于外部程序反复调用该 prctl 测试返回耗时差异。
- 现代新版协议（Supercall over Anonymous FD）：
  1. 客户端发起带特定魔数的 reboot(MAGIC1, MAGIC2, cmd, &fd_out) 系统调用；
  2. 夹层校验调用者资格（仅放行受信任管理端或已授权 UID），返回一个虚拟匿名文件描述符（名义为 [ksu_driver]）；
  3. 后续所有管理命令（GET_INFO, GRANT_ROOT, GET_APP_PROFILE, SET_APP_PROFILE, MANAGE_MARK）全部走该 FD 的 ioctl()。
- 免 su 提权机制：授权 App 请求提权时，夹层直接在引擎的进程凭据表里将其虚拟 uid/euid/suid/fsuid 置为 0 并赋予 capabilities_mask，磁盘任何路径均不存放 su 二进制文件。同时将 KSU 管理器界面直接做到宿主机 App 控制台里，Guest 内彻底不安装管理器 APK，消除包名特征。

## 8.2 纯用户态 OverlayFS 与模块刷写引擎规范

标准 KSU 模块 .zip 包含 module.prop、system/、vendor/、post-fs-data.sh、service.sh、sepolicy.rule、zygisk/arm64-v8a.so。在免 Root 夹层实现完整兼容，必须严格处理以下 VFS 细节：

1. 多层优先级栈：[Top: 模块 N ... 模块 1] → [中层: 用户分区可写 Overlay] → [底层: 基础系统目录]。
2. 按 UID 动态切视图（无竞争条件的原生 SUSFS 卸载）：
  - 若调用者 UID 的 App Profile 中 umount_modules == true 且非系统核心进程，VFS 路由器直接跳过整个模块层栈，仅访问纯净底层。连真机内核里常见的 umount 竞态窗口都不存在。
3. Whiteout（删除覆盖）与目录合并去重：
  - 模块中通过字符设备 0:0 或 .wh.<filename> 标记删除底层系统文件时，路由器遇到 Whiteout 立即停止向下穿透并返回 -ENOENT。
  - 拦截 getdents64() 时，不能简单逐层读取，必须在引擎内跨层合并同名目录项、剔除被 Whiteout 掩盖的条目、对同名文件按最高优先级去重，并正确维护 lseek/d_off 游标。
4. 相对路径 dirfd 解析：ARM64 几乎所有文件操作均为 *at(dirfd, pathname, flags)，路由器必须维护 fd -> canonical_guest_path 映射表，在拼接相对路径后执行完整词法规范化（消除 ..、.、多余 / 以及跨层软链接逃逸）。
5. 模块脚本兼容垫片：在夹层内置虚拟 resetprop（直写属性共享内存）和虚拟 mount 命令行工具（将 mount --bind A B 转为 IPC 注册到 VFS 动态绑定表），确保绝大多数 Shell 调优/挂载类模块直接跑通。

## 8.3 无 ptrace 干净 Zygisk 夹层规范

- 避免使用依赖内核 ptrace 劫持 init/zygote 的外部注入器（在用户态拦截架构下极易死锁或 Failed to inject init）。
- 在受控 app_process64 或 Zygote 钩子处实现标准 Zygisk API v4 结构体表（ApiTable）：
  - 启动阶段按配置加载模块的 zygisk/arm64-v8a.so，调用 zygisk_module_entry(api, env)。
  - 在 specializeAppProcess 前后精准回调 preAppSpecialize / postAppSpecialize（以及 system_server 对应的 pre/postServerSpecialize）。
  - 支持 ZYGISK_OPTION_DLCLOSE_MODULE_LIBRARY（未命中目标包时立即卸载 .so）和 ZYGISK_OPTION_FORCE_DENYLIST_UNMOUNT（通知 VFS 路由器强制开启纯净视图）。
  - 配合 /proc/self/maps 虚拟过滤，剔除已加载模块及桥接路径痕迹。
