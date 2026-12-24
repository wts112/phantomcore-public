<!--
  Source: android-internals-complete-mastery (v2.0.0), 模块 4：Binder IPC 全协议栈与 Android 13–17 细节演进
  Deep reference manual of the android-userspace-vm-architect skill. Load on demand; the master rules in ../SKILL.md always apply.
-->

# 模块 4：Binder IPC 全协议栈与 Android 13–17 细节演进

Binder 是 Android 的中枢神经。不吃透内核 drivers/android/binder.c 的精确语义，自研用户态 binderd 必在 system_server 启动阶段死锁或崩溃。

## 4.1 三总线隔离与节点/引用模型

- 三个设备节点：/dev/binder（Framework 与 App）、/dev/hwbinder（老旧 HIDL HAL，Android 14+ 全面向 AIDL 迁移，AIDL HAL 复用 /dev/binder 或 /dev/vndbinder）、/dev/vndbinder（Vendor 内部通信）。
- 核心映射关系：
  - 服务端进程持有一个实体对象（本地内存指针 binder_uintptr_t ptr + cookie），在 binderd 中表现为 binder_node。
  - 客户端进程只能持有该实体的整数句柄 uint32_t handle（0 永远保留给 servicemanager），在 binderd 中表现为进程私有的 binder_ref（红黑树同时按 desc/handle 和 node 双索引）。
  - 当进程 A 把一个本地 BINDER_TYPE_BINDER 通过事务发给进程 B 时，binderd 必须遍历事务的 offsets_buffer，将对象原地改写为进程 B 视角的 BINDER_TYPE_HANDLE（若之前无引用则分配新 handle 并增加强引用计数）。

## 4.2 关键数据结构、命令码与零拷贝事务模型

```c
/* 核心通信结构（严格对齐 64 位 Android BINDER_IPC_64BIT ABI） */
struct binder_write_read {
    uint64_t write_size;      /* 待发给驱动的 BC_* 命令缓冲区字节数 */
    uint64_t write_consumed;  /* 驱动已消费字节数 */
    uint64_t write_buffer;
    uint64_t read_size;       /* 接收驱动返回 BR_* 事件的缓冲区字节数 */
    uint64_t read_consumed;
    uint64_t read_buffer;
};

/* 必须完整支持的 Flat Object 类型（决定跨进程对象与 FD 传递） */
// BINDER_TYPE_BINDER      : 本地强引用实体 -> 接收端翻译为 BINDER_TYPE_HANDLE
// BINDER_TYPE_WEAK_BINDER : 本地弱引用实体 -> 接收端翻译为 BINDER_TYPE_WEAK_HANDLE
// BINDER_TYPE_HANDLE      : 已有句柄转发   -> 若发回原拥有者翻译回 BINDER_TYPE_BINDER，否则分配目标新 handle
// BINDER_TYPE_FD          : 文件描述符     -> 经 Unix Socket SCM_RIGHTS 跨进程 dup 并回填新 fd 号
// BINDER_TYPE_FDA         : FD 数组（含 parent 与 parent_offset，用于批量传递 GraphicBuffer/Fence）
// BINDER_TYPE_PTR         : Scatter-Gather 嵌套缓冲指针（BC_TRANSACTION_SG，HIDL 结构体深拷贝必需）
```

## 4.3 Android 13–17 libbinder 协议必须实现的现代特性

如果只按老教程实现 Android 8–10 的基础 BC_TRANSACTION/BC_REPLY，在 Android 14–17 上启动 system_server 会立刻 abort()：

1. 同步事务栈防死锁（Transaction Stack）：如果线程 A 同步调用进程 B 的服务，B 在处理期间又回调进程 A，binderd 必须顺着 transaction_stack 把回调精准投递回正在等待的线程 A，而不是随便扔给进程 A 的空闲线程池，否则触发经典跨进程重入死锁。
2. SELinux 安全上下文传递（BINDER_SET_CONTEXT_MGR_EXT & binder_transaction_data_secctx）：当节点声明 FLAT_BINDER_FLAG_TXN_SECURITY_CTX 时，驱动必须返回 BR_TRANSACTION_SEC_CTX 并在载荷后紧跟发送方的 SELinux 上下文字符串（如 u:r:untrusted_app:s0:...），servicemanager 和 keystore2 强依赖此项鉴权。
3. App Freezer 冻结通知（Android 14–17 关键新增）：
  - system_server 会通过 BINDER_FREEZE ioctl 冻结后台 App 的 Binder 队列，并通过 BC_REQUEST_FREEZE_NOTIFICATION / BC_CLEAR_FREEZE_NOTIFICATION 订阅状态。
  - 驱动需正确回复 BR_FROZEN_BINDER、BR_CLEAR_FREEZE_NOTIFICATION_DONE，并处理 BC_FREEZE_NOTIFICATION_DONE 与 BR_FROZEN_REPLY（向已冻结进程发同步事务时返回错误码而非无限阻塞）。
4. 异步事务（TF_ONE_WAY）串行化与水位保护：同一个 binder_node 收到的多个 TF_ONE_WAY 异步事务必须严格按入队顺序串行派发（一次只派发一条，等对方 BC_FREE_BUFFER 后再派下一条），否则破坏异步消息顺序；同时限制单目标异步缓冲不超过总缓冲一半，防洪泛饿死同步调用。
5. 死亡通知（DeathRecipient）：进程意外退出（Socket EOF/EPOLLHUP）时，binderd 必须遍历该进程拥有的所有 binder_node，向所有注册了 BC_REQUEST_DEATH_NOTIFICATION 的客户端精准派发 BR_DEAD_BINDER 并等待 BC_DEAD_BINDER_DONE。
6. 高并发免拷贝实现：客户端 mmap("/dev/binder") 映射一块由 binderd 分配的 memfd（例如每进程 1MB–4MB，由 binderd 内部空闲块分配器管理偏移）；发事务时直接写入共享内存并把偏移通过轻量 Unix Socket 通知 binderd，避免把大 Parcel 通过 socket read/write 反复拷贝。
