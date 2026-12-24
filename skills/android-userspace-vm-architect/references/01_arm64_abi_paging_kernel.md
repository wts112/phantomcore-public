<!--
  Source: android-internals-complete-mastery (v2.0.0), 模块 1：ARM64 硬件 ABI、Linux 内核演进与 16KB 内存页物理机制
  Deep reference manual of the android-userspace-vm-architect skill. Load on demand; the master rules in ../SKILL.md always apply.
-->

# 模块 1：ARM64 硬件 ABI、Linux 内核演进与 16KB 内存页物理机制

## 1.1 ARM64 Linux 系统调用与线程局部存储（TLS）ABI

在 Android ARM64（AArch64）平台上，所有用户态与内核态交互遵循严格寄存器约定：

- 触发指令：svc #0
- 寄存器映射：
  - x8：系统调用号（遵循 asm-generic/unistd.h，例如 __NR_openat = 56, __NR_close = 57, __NR_getdents64 = 61, __NR_read = 63, __NR_write = 64, __NR_readlinkat = 78, __NR_newfstatat = 79, __NR_reboot = 142, __NR_prctl = 167, __NR_getpid = 172, __NR_execve = 221, __NR_mmap = 222, __NR_mprotect = 226, __NR_ioctl = 29）。注意：ARM64 没有传统 x86 的 open、stat、unlink、fork 等老接口，全部统一为 *at 系列（openat、newfstatat、unlinkat、clone）。
  - x0 ~ x5：最多 6 个入参。
  - x0：返回值。若值落在 -4095 到 -1 之间，表示 -errno，Bionic 包装函数会将其取反写入线程本地 errno 并返回 -1。
  - x18：在 Android 上被保留为 Shadow Call Stack (SCS) 指针，手写汇编或拦截器绝不可破坏 x18。
  - tpidr_el0：指向当前线程的 Bionic TLS 槽位基址（pthread_internal_t 所在位置，TLS_SLOT_SELF、TLS_SLOT_BIONIC_TLS、TLS_SLOT_STACK_GUARD 等）。
  - sp：在任意函数调用与信号跳转边界必须严格保持 16 字节对齐，否则直接触发硬件 SIGBUS（Alignment Fault）。

## 1.2 4KB 与 16KB 内存页的底层物理冲突（Android 15–17 核心硬壁垒）

Android 15 起引入 16KB Page Size（骁龙 8 至尊等 Android 16/17 旗舰普遍启用），而老设备为 4KB Page Size：

- ELF 加载物理约束：Linux 内核与 linker64 在 mmap ELF 文件的 PT_LOAD 段时，强制要求满足 p_vaddr % host_page_size == p_offset % host_page_size。
- 为什么 4KB 编译的二进制在 16KB 内核上直接崩溃：
  - 4KB 对齐编译的 .so 或可执行文件，其 .text（PF_R | PF_X）结束于 0x3F00，紧接着 .data/.got（PF_R | PF_W）起始于 0x4000。
  - 在 4KB 内核中，0x3000 和 0x4000 分属不同物理页，可分别赋予 RX 和 RW。
  - 在 16KB 内核中，0x0000 ~ 0x3FFF 是同一页，若相邻段边界落在同一 16KB 页内，页表无法同时对该页赋予“不可写的可执行”和“不可执行的可读写”，导致加载失败或强制降级为 RWX 触发 SELinux execmem 拒杀。
- 工程硬律：
  1. 严禁代码中出现硬编码 4096 或编译期 PAGE_SIZE；所有缓冲区、RingBuffer、mmap 偏移必须运行时读取 sysconf(_SC_PAGESIZE) 动态对齐。
  2. 所有原生产物编译链接必须加 -Wl,-z,max-page-size=16384（16KB 对齐的 ELF 向下 100% 兼容 4KB 内核，因为 16384 是 4096 的整数倍）。
  3. 对第三方 4KB 老 GSI：16KB 宿主机穿透模式下无法原生直接 mmap，必须在导入期扫描 ELF PT_LOAD 的 p_align，要么门禁拦截，要么离线重排 ELF 段偏移并修正符号/重定位表。

## 1.3 ARMv9 硬件安全扩展（骁龙 8 至尊等旗舰必踩坑）

- PAC（Pointer Authentication）：硬件利用密钥对返回地址（LR）和函数指针的高位空闲比特签名（paciasp/autiasp）。在用户态劫持上下文（如 ucontext_t 修改 pc 或手写 trampoline）时，必须剥离指针签名位（xpaci）或避免篡改受签名的返回链，否则触发 SIGSEGV。
- BTI（Branch Target Identification）：当内存页映射带 PROT_BTI 标志且 ELF 含 GNU_PROPERTY_AARCH64_FEATURE_1_BTI 时，间接跳转（br/blr）目标地址的第一条指令必须是 bti c 或 bti j，否则直接触发 SIGILL。手写用户态 ELF 加载器映射页时必须检查该属性决定是否设置 PROT_BTI。
- MTE（Memory Tagging Extension）：Android 14+ 部分旗舰支持，指针高 4 位（56..59 bit）携带内存标签。原生 C 代码做指针位运算或指针比较前需注意 TBI（Top Byte Ignore）规则。

## 1.4 Android 内核代际能力断层矩阵

设计跨设备（从骁龙 660 魔改老核到骁龙 8 至尊 GKI 6.6+）的底层引擎，必须以最小公分母内核作为核心机制的基准：

| 内核特性 | 遗留内核 (4.4 / 4.14，如骁龙 660) | GKI 5.4 / 5.10 (如骁龙 778G) | GKI 6.1 / 6.6 / 6.12 (如骁龙 8 至尊) | 工程适配法则 |
| --- | --- | --- | --- | --- |
| io_uring | 不存在 | 部分禁用/高危禁用 | Android SELinux 普遍禁止 untrusted_app 调用 | 核心引擎禁止依赖 io_uring，统一用 epoll + 无锁共享内存 + futex。 |
| SECCOMP_RET_USER_NOTIF | 不存在（5.0 引入） | 存在，但部分内核配置关闭 | 存在 | 兜底拦截统一用 SECCOMP_RET_TRAP (SIGSYS)，全版本 100% 通用。 |
| memfd_create | 4.4 普遍缺失或被 Seccomp 拦截 | 完整支持 | 完整支持 | 启动时探测 memfd_create；失败自动回落到 O_TMPFILE 或已 unlink 的私有临时文件。 |
| ashmem (/dev/ashmem) | 主力共享内存 | 共存 | 已彻底移除（Android 14+ 强制 memfd） | 优先 memfd / AHardwareBuffer，仅在老核做兼容探测。 |
| DMA-BUF Heaps (/dev/dma_heap/) | 无（使用 /dev/ion） | 过渡期 | 全面取代 ION | 用户态图形零拷贝严禁直连 /dev/ion 或 /dev/dma_heap，一律经标准 NDK AHardwareBuffer。 |
| pidfd_open / process_mrelease | 不存在 | 5.4+ 逐步引入 | 完整支持 | 进程管理不强依赖 pidfd，基于 waitpid + 虚拟 PID 表。 |
