<!--
  Source: android-internals-complete-mastery (v2.0.0), 模块 6：图形渲染栈、零拷贝共享内存、Codec2 与音频架构
  Deep reference manual of the android-userspace-vm-architect skill. Load on demand; the master rules in ../SKILL.md always apply.
-->

# 模块 6：图形渲染栈、零拷贝共享内存、Codec2 与音频架构

## 6.1 AHardwareBuffer 与显式同步（Explicit Sync）零拷贝机制

跨进程/跨沙箱图形传输严禁把 RGBA 像素 readPixels 到 CPU 再拷贝（1080p@60Hz 每秒需搬运 500MB 内存，必然发热掉帧）。正确链路全靠标准 NDK 机制：

- 创建与传递：
  - 使用 AHardwareBuffer_allocate() 分配带 AHARDWAREBUFFER_USAGE_GPU_SAMPLED_IMAGE | AHARDWAREBUFFER_USAGE_GPU_FRAMEBUFFER | AHARDWAREBUFFER_USAGE_COMPOSER_OVERLAY 标志的显存块。
  - 调用 AHardwareBuffer_sendHandleToUnixSocket(buffer, sock_fd) 与 AHardwareBuffer_recvHandleFromUnixSocket(sock_fd, &out_buffer)（底层利用 SCM_RIGHTS 传递 DMA-BUF FD 与 Gralloc 元数据），实现零像素拷贝的跨进程显存共享。
- 导入 Vulkan / OpenGL ES：
  - Vulkan：VK_ANDROID_external_memory_android_hardware_buffer 扩展直接将接收到的 AHardwareBuffer 绑定为 VkImage。
  - OpenGL ES：eglGetNativeClientBufferANDROID() + eglCreateImageKHR(EGL_NATIVE_BUFFER_ANDROID) + glEGLImageTargetTexture2DOES() 直接绑定为纹理贴到宿主机 SurfaceView / TextureView。
- 显式同步防撕裂（Sync Fence）：
  - 生产者渲染完毕提交前，通过 eglDupNativeFenceFDANDROID 或 Vulkan vkGetSemaphoreFdKHR 拿到 acquire_fence_fd 随包发给宿主机；宿主机消费前导入该 fence 让 GPU 硬件自己排队等待，彻底消灭 glFinish() 导致的 CPU/GPU 管线停顿。

## 6.2 双后端 GPU 代理架构（适配骁龙 8 至尊 / 778G / 660）

- 独立 :gpu_probe 探测进程原则：永远不要在主 App 进程里初始化 Vulkan/EGL 探测显卡能力——部分厂商老旧或魔改 GPU 驱动在查询扩展时直接触发驱动层 SIGSEGV，独立进程探测可保证主 UI 永不崩溃。
- 主线后端（骁龙 8 至尊 Adreno 830 / 骁龙 778G Adreno 642L）：
  - 宿主机独立 :gpu_slot 进程运行 gfxstream（基于宿主机原生 Vulkan + VK_ANDROID_external_memory_android_hardware_buffer）。
  - Guest 侧提供虚拟 Gralloc + Mesa gfxstream Vulkan 驱动 + ANGLE（将 Guest GLES 转为 Vulkan 指令），所有绘图指令通过共享内存 Ring 批量流式提交，最终在宿主机真实 Adreno GPU 上光栅化，再将输出 AHardwareBuffer 零拷贝上屏。
- 老卡硬解兜底后端（骁龙 660 Adreno 512）：
  - Adreno 512 的 Vulkan 驱动年代久远，常缺失 VK_KHR_timeline_semaphore、VK_KHR_dynamic_rendering 或完整 AHB 外部内存导入。
  - :gpu_probe 检测到缺失关键扩展时，自动切换至 原生 GLES 指令流转发后端（将 Guest GLES 3.x API 序列化到宿主机 :gpu_slot 进程，直接由宿主 Adreno 512 的原生 GLES 驱动执行并渲染到 EGLImage/AHB），不到极端驱动损坏绝不回落至 CPU SwiftShader。
- 显卡身份净化：
  - 在 Guest 侧虚拟驱动层覆写 glGetString(GL_VENDOR / GL_RENDERER / GL_VERSION)、vkGetPhysicalDeviceProperties() 的 vendorID / deviceID / deviceName 以及 EGL 扩展列表，彻底剔除 gfxstream、VirtIO、Google、SwiftShader、Emulated 字样，默认透传或自定义为真实高通 Adreno 参数（如 Qualcomm / Adreno (TM) 830 / vendorID = 0x5143）。

## 6.3 媒体硬件编解码（Codec2）、相机与低延迟音频

- Codec2 硬解零拷贝代理（日用续航生命线）：
  - Android 10+ 媒体编解码框架已全面转向 Codec2（android.hardware.media.c2）。
  - Guest 内注册伪装为标准名称（如 c2.qti.avc.decoder / c2.qti.hevc.decoder）的代理 Codec2 组件：将编码后的 H.264/HEVC/AV1 码流通过共享内存传给宿主机 :hw_bridge 进程，调用宿主机 MediaCodec 硬件解码到 ImageReader（输出 AHardwareBuffer YUV420），再经 AHardwareBuffer_sendHandleToUnixSocket 零拷贝传回 Guest 渲染。若跳过此代理，刷短视频和视频通话会退回 CPU 软解，几分钟内即严重发烫。
- Camera2 HAL3 零拷贝：
  - 宿主机使用 Camera2 API 配置 ImageReader.newInstance(w, h, ImageFormat.YUV_420_888, 3, HardwareBuffer.USAGE_GPU_SAMPLED_IMAGE)，维护 3 缓冲 AHB 环，将帧句柄与同步栅栏传给 Guest 虚拟 ICameraProvider HAL，同时透传镜头焦距、传感器朝向和静态 CameraCharacteristics 元数据。
- AAudio MMAP 低延迟双向音频：
  - 宿主机端用 NDK AAudio 开启 AAUDIO_PERFORMANCE_MODE_LOW_LATENCY（若硬件支持自动走 MMAP 独占/共享环形缓冲），通过无锁 SPSC 共享内存环与 Guest 虚拟 Audio HAL 交换 PCM 帧，支持通话级双向低延迟同步。
