<!--
  Source: android-internals-complete-mastery (v2.0.0), 模块 3：启动链、init、分区存储与无锁系统属性内存模型
  Deep reference manual of the android-userspace-vm-architect skill. Load on demand; the master rules in ../SKILL.md always apply.
-->

# 模块 3：启动链、init、分区存储与无锁系统属性内存模型

## 3.1 完整 Android 用户态启动时序

在穿透架构中，没有 Bootloader 和内核挂载阶段，由自研 guest_init（虚拟 PID 1）接管以下精确时序：

1. 早期环境初始化：挂载/虚拟化 /dev、/proc、/sys、/apex 视图，初始化 property_service 共享内存区，装载 ro.* 与设备指纹属性。
2. KSU 夹层 Early-Init 钩子：在 zygote64 启动前，合并所有已启用模块的 VFS Overlay 层，并以沙箱特权执行各模块的 post-fs-data.sh。
3. 核心守护进程拉起：
  - servicemanager（注册为 binderd 的 handle 0，必须最早就绪）
  - logd（/dev/socket/logdw, logdr, logd，否则大量原生服务初始化卡死）
  - lmkd（轻量虚拟化或直连宿主机内存压力事件）
  - 精简 Virtual HAL 服务群（Gralloc/HWC/Audio/Camera/GNSS/RIL/Wi-Fi/Sensors/Health/KeyMint/Codec2）
  - surfaceflinger（连接宿主 :gpu_slot 零拷贝通道）
  - netd（轻量代理版）与 installd / artd
4. Java 世界拉起：启动 zygote64（64 位纯享，Android 14–17 旗舰及 ARMv9 已全面放弃 32 位 zygote）→ 派生 system_server → 启动 ActivityManagerService / PackageManagerService / WindowManagerService / DisplayManagerService → BOOT_COMPLETED → 执行模块 service.sh。

## 3.2 Android 系统属性（__system_property_*）底层内存结构

Android 系统属性不是普通配置文件，而是高度优化的只读共享内存 Trie + 原子无锁读架构：

- 目录结构：/dev/__properties__/ 下包含：
  - property_info：由 property_contexts 编译成的序列化 Trie 树，将属性名前缀映射到具体的上下文文件名（例如 ro.boot. → u:object_r:bootloader_prop:s0）。
  - 若干个大小为 128KB（或按页对齐扩展）的 prop_area 共享内存文件，权限 0444，每个进程初始化 Bionic 时直接只读 mmap 进内存。
- 无锁读取原理：
  - 每个属性节点 prop_info 头部有一个 32 位 _Atomic uint32_t serial（高 8 位存值长度，最低位 dirty 标志位表示正在写入）。
  - 读进程先原子读取 serial，若 dirty == 1 则 futex 等待；否则拷贝 value[92]（超长属性存指针 long_offset），再次读取 serial 确认未变化即完成零系统调用读取。
- 写入与 resetprop 原理：
  - 正常进程调用 __system_property_set() 会通过 /dev/socket/property_service 发消息给 init，init 检查 SO_PEERCRED 与 SELinux 权限，且拒绝修改已存在的 ro.* 属性。
  - 虚拟 resetprop 实现：在我们的穿透引擎里，/dev/__properties__/ 下的文件完全归 guest_init 可写映射，因此夹层内建的 resetprop 直接向 guest_init 私有通道发指令，按原子 serial 规则原地覆写/删除 prop_area 中的 ro.* 节点，即可让所有已运行和未来启动的进程瞬间无感知看到新属性值。

## 3.3 分区体系、Treble 边界与双态存储

- 标准现代安卓动态分区布局：super 逻辑分区内包含 system、vendor、product、system_ext、odm（带 _a/_b 后缀）；外加独立分区 boot、init_boot（Android 13+ 将通用 ramdisk 从 boot 拆到 init_boot）、vendor_boot、vbmeta、metadata、persist、userdata。
- 镜像格式工具链细节：
  - Android Sparse Image（魔数 0xED26FF3A）：含 RAW、FILL、DONT_CARE、CRC32 四类 chunk，需流式展开为 raw 镜像。
  - EROFS（魔数 0xE0F5E1E2，位于偏移 1024）：现代 Android 13–17 主流只读分区格式（压缩率高、随机读快、防碎片），支持 LZ4/LZMA 压缩。
  - OTA payload.bin（魔数 CrAU）：头部含版本号、Protobuf Manifest 长度与元数据签名，内含各分区的压缩块操作列表（完整包主要为 REPLACE/REPLACE_XZ/REPLACE_BZ/REPLACE_ZSTD/ZERO）。
- 免 Root 双态存储与伴随元数据 DB（Sidecar Metadata DB）：
  - 免 Root 不能挂载 .img，运行时必须解压到宿主机 F2FS 目录吃满原生内核 Page Cache。
  - 宿主机目录丢失了虚拟 uid/gid、特殊权限位（04755）、设备号（rdev）和 security.selinux 扩展属性。必须以 inode 或规范化相对路径为键，在内存哈希表 + WAL 持久化 DB 中维护完整 pc_meta_entry_t，在所有 stat/chmod/chown/lgetxattr/mknod 拦截点实时合入。
