<!--
  Source: android-internals-complete-mastery (v2.0.0), 模块 9：全维度环境一致性清单与开源工程治理法则
  Deep reference manual of the android-userspace-vm-architect skill. Load on demand; the master rules in ../SKILL.md always apply.
-->

# 模块 9：全维度环境一致性清单与开源工程治理法则

## 9.1 容易被忽略的底层一致性自检表

任何模块开发完毕后，AI 必须对照以下清单做全栈一致性审查：

| 检测维度 | 典型露馅点 | 架构级标准解法 |
| --- | --- | --- |
| /proc/self/mountinfo & mounts | 暴露宿主机私有目录路径、出现 rw 的 /system 或 /vendor、st_dev 与 stat() 对不上 | 100% memfd 内存合成只读 erofs/dm-* 挂载表，强制 stat() 返回的 st_dev 与虚拟挂载表一致 |
| /proc/self/maps & fd & task | 出现外挂拦截 .so、泄露 /data/user/0/<host_pkg> 路径、多出引擎后台线程、暴露引擎通信 Socket FD | Fastpath 静态编进受控 libc.so；Guest 进程内零引擎后台线程；引擎 FD 迁移至构建期随机化的高号保留区间并在 getdents64/readlinkat 中隐藏；出参全做双向路径反翻译 |
| /proc/self/net/unix & /proc/net/arp | 暴露 binderd.sock/gpu.sock 或宿主敏感工具套接字 | 模拟 Android 10+ SELinux EACCES 拒绝，或仅输出极简标准系统套接字 |
| 内核与启动参数 | uname() 暴露 test-keys/宿主机异常内核字符串；cmdline 缺失解锁/校验状态或含 qemu/ranchu/goldfish/virtio | 拦截 uname()、/proc/version、/proc/cmdline，全可自定义并默认强制 verifiedbootstate=green、vbmeta.device_state=locked |
| 属性与硬件联动 | 改了机型但 first_api_level 大于 SDK_INT；RIL 运营商返回 "Android"；电池容量与 PowerProfile 不符或电量/温度死值；陀螺仪恒 0.000 | 启动前执行模板一致性校验器；RIL 严禁输出 "Android"；同步宿主机真实电量/温度微波动；传感器静止时注入 xorshift 微抖动噪声 |
| 显示与调试状态 | 融合模式暴露多块 VirtualDisplay；开启 adb_enabled=1 或监听 127.0.0.1:5037 | 受控 DMS 按进程永远返回唯一 DisplayId 0 (TYPE_INTERNAL)；Guest 恒关 ADB，调试走宿主私有控制通道 |

## 9.2 开源架构防查杀与社区协作铁律

1. 核心与适配彻底解耦：
  - 纯 C17 核心层（engine/、binderd/、ksu_interposer/、workbench/）严禁出现版本和机型硬编码。
  - 拆出独立插件目录：compat/api33..37/（按安卓版本拆 libbinder 增量、Framework 补丁与 Virtual HAL）、profiles/mem_tier/（≤6GB 低内存激进冻结 / 8GB 均衡 / ≥12GB 旗舰高刷多缓冲）、profiles/gpu_quirks/（各型号 Adreno/Mali 扩展缺失声明表）、recipes/（第三方 GSI 兼容性与 16KB 门禁清单）。
2. 编译期多态化（抗开源源码静态特征查杀）：
  - 绝不在源码中写死固定 Socket 路径、IPC 魔数、Cloaked FD 区间偏移或内部环境变量名；统一由 CMake/Gradle 在构建期基于随机种子生成 pc_build_poly.h。
3. 开源许可证隔离与合规：
  - 核心引擎与宿主机 App 采用宽松协议（Apache 2.0 / MIT）。
  - 若使用 GPLv2 工具（如 e2fsprogs 处理 ext4 镜像），必须将其编译为独立 CLI 子进程并通过进程边界调用，防止许可证传染。
  - 仓库内严禁提交任何厂商提取的闭源 .so、固件或 GMS 资产。
4. 严格分阶段推进（Seed MVP 铁律）：
  - Phase 1（种子验证，先盯死一台 4KB 基准机如 iQOO Z6 Android 14）：ULX 加载器 + 最小 Seccomp-BPF + 纯 C17 binderd + 虚拟 PID 表 + 基础 GPU 上屏 + 点亮受控 AOSP 命令行/桌面。不验证通过绝不提前堆砌融合模式与虚拟 Recovery。
  - Phase 2（多机硬件对齐）：全面 16KB 动态页对齐（荣耀 Magic7 Pro）、:gpu_probe + gfxstream Vulkan AHB + GLES 兜底（OPPO R11）、Codec2 代理与外设 HAL。
  - Phase 3（夹层 KSU & 虚拟工作台）：双协议 Supercall、宿主机控制台、用户态 OverlayFS + Whiteout + Zygisk 夹层、双态分区与虚拟 Fastboot/Recovery。
  - Phase 4（双模式与隐身真后台）：受控 DMS DisplayId 0 欺骗、多任务卡片与桌面快捷方式、OffscreenSink 热切换、空闲 SIGSTOP 冻结、宿主中文输入法（ComposingText）与通知/Intent 桥接。
  - Phase 5（全栈一致性与社区化）：/proc & NETLINK_ROUTE 完整净化、编译期多态、GitHub Actions 自动化编译 16KB 对齐基础 AOSP 镜像与三机回归测试。
