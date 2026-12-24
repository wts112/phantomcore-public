<!--
  Source: android-internals-complete-mastery (v2.0.0), 模块 7：安全模型、SELinux、Seccomp、网络栈与硬件边界
  Deep reference manual of the android-userspace-vm-architect skill. Load on demand; the master rules in ../SKILL.md always apply.
-->

# 模块 7：安全模型、SELinux、Seccomp、网络栈与硬件边界

## 7.1 Android 权限、UID 公式与多用户隔离

- 标准 UID 段：0 (root), 1000 (system), 1001 (radio), 1002 (bluetooth), 1013 (media), 1046 (mediacodec), 1047 (cameraserver), 2000 (shell/adb), 10000 ~ 19999 (普通应用 AID_APP_START), 99000 ~ 99999 (隔离沙箱进程如 Chrome Renderer AID_ISOLATED_START)。
- 多用户 UID 计算：uid = userId * 100000 + appId（主用户 userId = 0）。
- 跨应用权限墙模拟（防多开检测核心）：在免 Root 穿透架构中，所有 Guest App 在宿主机内核眼里拥有相同的宿主机 UID，如果不加拦截，App A 可以直接 stat() 或 open() /data/user/0/App_B/ 并成功返回——这会瞬间触发多开/沙箱检测。VFS 路由层必须强制维护虚拟 UID ACL 校验：凡目标路径归属其他 App 私有目录且调用者虚拟 UID 不等于目标 UID 且非虚拟 root，一律立刻返回 -EACCES。

## 7.2 SELinux 与 Android 原生 Seccomp 状态铁律

- SELinux 常见限制：现代真机上，普通 untrusted_app 读 /proc/net/arp、大部分 /proc/net/unix、/sys/class/net/*/address、/proc/iomem、getenforce 往往受限或只读固定结果。虚拟 /proc 合成器应忠实还原真机 Enforcing 下的 EACCES 拒绝行为，不要过度宽松地什么都返回成功。
- Seccomp 状态大坑：
  - 自 Android 8 起，Zygote 孵化每一个普通 App 时都会主动加载系统级 SECCOMP_MODE_FILTER。
  - 因此在真机上读取 /proc/self/status，普通 App 看到的是 Seccomp: 2（绝不是 0）和 TracerPid: 0。
  - 如果穿透引擎自作聪明把 Seccomp: 伪造成 0，反而会立刻暴露异常！正确做法是保持 Seccomp: 2，锁死 TracerPid: 0。

## 7.3 网络栈、netd、AF_NETLINK 与 VPN 隐藏

- 真机网络控制流：ConnectivityService 指挥 netd 配置内核 nftables/iptables、策略路由（ip rule + Socket SO_MARK / fwmark）和 DnsResolver。
- 免 Root 无 Net Namespace 的三大网络坑：
  1. AF_NETLINK (NETLINK_ROUTE) 泄密：现代风控 SDK、Chromium/Cronet 和 Go/Rust 运行时会直接创建 socket(AF_NETLINK, SOCK_RAW, NETLINK_ROUTE) 发送 RTM_GETLINK / RTM_GETADDR / RTM_GETROUTE 向宿主机内核查询网卡和路由表，宿主机内核会把真实的 tun0（宿主机 VPN 网卡）和真实内网拓扑直接吐出来。穿透引擎必须在 recvmsg/recvfrom 拦截点解析二进制 struct nlmsghdr / struct ifinfomsg / struct rtattr 链，按策略剥离 tun0/ppp0 等虚拟网卡条目并重新修正消息总长。
  2. SO_PEERCRED 身份暴露：Unix Domain Socket 的 getsockopt(fd, SOL_SOCKET, SO_PEERCRED, &ucred, ...) 由宿主机内核填写连接对端的真实 pid/uid/gid。引擎必须拦截 SOL_SOCKET + SO_PEERCRED，将真实宿主机凭据翻译回虚拟 vpid/vuid/vgid。
  3. 本地环回端口冲突与调试端口禁令：宿主机与 Guest 共享 127.0.0.1 端口空间，可对非标准业务端口做偏移映射；同时 Guest 内严禁开启 adbd 监听 5037 或 5555（强制 adb_enabled=0），所有开发调试走宿主机引擎私有管理通道。

## 7.4 物理不可软件伪造的安全边界（严禁对其他 AI 隐瞒）

- Play Integrity Strong Integrity & TEE 硬件密钥认证：依赖 SoC TrustZone / StrongBox 出厂熔断的硬件根私钥签发证书链，纯软件无法凭空生成合法的 Google 硬件背书签名；虚拟 KeyMint HAL 仅能实现标准软件级密钥库，并预留用户自行导入外部 Keybox 证书链的接口。
- Widevine DRM L1：需硬件安全视频路径（Secure Video Path / TEE 解密），虚拟机内仅能运行软件级 Widevine L3。
- Android 14–17 宿主机隐私指示点与后台采集禁令：宿主机系统在 App 退至后台后会收紧麦克风/相机权限并在状态栏强制显示绿色隐私指示点，这是宿主机系统内核/SystemUI 强约束，融合模式「隐身真后台」必须优雅处理采集被宿主机静音/黑帧的降级情况。
