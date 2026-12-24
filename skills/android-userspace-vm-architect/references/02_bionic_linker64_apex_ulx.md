<!--
  Source: android-internals-complete-mastery (v2.0.0), 模块 2：Bionic、动态链接器（linker64）、APEX 与用户态 ELF 加载（ULX）
  Deep reference manual of the android-userspace-vm-architect skill. Load on demand; the master rules in ../SKILL.md always apply.
-->

# 模块 2：Bionic、动态链接器（linker64）、APEX 与用户态 ELF 加载（ULX）

## 2.1 Android W^X 禁令与合法执行边界

从 Android 10（API 29）起，SELinux 对 untrusted_app 施加严格 W^X 策略：

- /data/user/0/<pkg>/...（SELinux 标签 app_data_file）：完全禁止 execute 与 execute_no_trans，对该目录下任意文件调用 execve() 直接返回 EACCES。
- APK 解压的 nativeLibraryDir（/data/app/~~.../lib/arm64/，标签 apk_data_file）：允许 execve() 和 mmap(PROT_READ|PROT_EXEC)（需 android:extractNativeLibs="true"，可执行文件必须命名为 lib*.so 才能被包管理器解压至此目录）。
- 匿名私有内存（mmap(NULL, len, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) 后 mprotect 为 PROT_READ|PROT_EXEC）：Android 为 ART 虚拟机 JIT 编译和浏览器 V8 引擎保留了 execmem 权限，这是纯用户态 ELF 加载器（ULX）在免 Root Android 14–17 上运行可写目录内二进制的唯一合法通道。
- 绝对红线：禁止使用 zpoline 等运行时修改只读文件映射代码页的技术（触发 execmod，Android 14–17 SELinux 严禁）。

## 2.2 Bionic linker64 命名空间与 APEX 体系

Android 10+ 引入 APEX（Android Pony EXpress） 和 Linker Namespace，这是跨版本跑第三方 GSI 时 90% 崩溃的根源：

- 关键 APEX 位置：
  - /apex/com.android.runtime/lib64/bionic/：真正存放 libc.so、libm.so、libdl.so，以及 /apex/com.android.runtime/bin/linker64。（/system/lib64/libc.so 与 /system/bin/linker64 只是指向 /apex/... 的软链接！）
  - /apex/com.android.art/lib64/：存放 libart.so、libdexfile.so、编译工具 dex2oat64。
  - /apex/com.android.vndk.vXX/：Android 10–14 的厂商 NDK 库（Android 15 起逐步废弃 VNDK，转向厂商自打包依赖）。
- Linker Namespace 机制：
  - 开机时 linkerconfig 生成 /linkerconfig/ld.config.txt，将进程划分到隔离命名空间：default（系统/App）、sphal（Same-Process HAL，如 Gralloc/Vulkan/GLES 驱动）、vndk、runtime、classloader-namespace。
  - 跨命名空间只能调用 link.<ns>.shared_libs 白名单中声明的 LL-NDK（如 libc.so, liblog.so, libnativewindow.so, libvulkan.so）。
  - 虚拟机关键推论：宿主机 Adreno 驱动（/vendor/lib64/egl/libGLESv2_adreno.so）编译链接于宿主机安卓版本的 Bionic 与 vndk/sphal 私有符号，绝不可直接 dlopen 进不同安卓版本的 Guest 进程，必须用独立宿主进程隔离并通过 IPC/AHB 桥接。

## 2.3 ARM64 用户态 ELF 加载器（ULX）完整构造规范

当 Guest 进程调用 execve(path, argv, envp) 且目标位于可写虚拟分区时，ULX 必须在当前进程地址空间内完整复刻 Linux 内核 fs/binfmt_elf.c 的行为：

```c
/* ULX 必须为 linker64 在 16 字节对齐的新栈顶精确构造如下布局（低地址 -> 高地址）：
 * [sp + 0]    : argc (uint64_t)
 * [sp + 8]    : argv[0] .. argv[argc-1], NULL
 * [...]       : envp[0] .. envp[envc-1], NULL
 * [...]       : Elf64_auxv_t 数组 (每项 { uint64_t a_type; uint64_t a_val; })，以 { AT_NULL, 0 } 结尾
 * [...]       : 16 字节真随机字节 (AT_RANDOM 指向此处，用于 Bionic 栈金丝雀 __stack_chk_guard)
 * [...]       : argv / envp / execfn 原始字符串区
 */
```

### 必须准确填充的 auxv 条目（缺一项 linker64 或 ART 就会段错误）：

- AT_PHDR (3)：主可执行文件 Program Header Table 在内存中的加载后虚拟地址（main_load_bias + ehdr->e_phoff）。
- AT_PHENT (4)：sizeof(Elf64_Phdr)（固定 56）。
- AT_PHNUM (5)：ehdr->e_phnum。
- AT_PAGESZ (6)：运行时真实 g_host_page_size（4096 或 16384）。
- AT_BASE (7)：linker64（PT_INTERP）在内存中的加载基址（interp_load_bias）。
- AT_ENTRY (9)：主可执行文件的入口虚拟地址（main_load_bias + ehdr->e_entry）。
- AT_UID (11) / AT_EUID (12) / AT_GID (13) / AT_EGID (14)：填入 Guest 虚拟身份。
- AT_HWCAP (16) / AT_HWCAP2 (26)：从宿主机 getauxval() 透传（若需屏蔽 PAC/BTI/MTE 冲突可按需掩码过滤，注意需与硬件实际开启状态一致）。
- AT_SECURE (23)：0（非 setuid 提权态，否则 linker64 禁用 LD_LIBRARY_PATH 等）。
- AT_RANDOM (25)：指向栈上 16 字节随机数的指针。
- AT_EXECFN (31)：指向原始 Guest 可执行路径字符串的指针。

### ULX 致命避坑点：

1. 地址空间自踩踏：加载器自身代码不能占在目标 PIE/ET_EXEC 偏好的地址上；应把 ULX 自身通过高位地址 trampoline 搬迁到安全高区，再清理旧映射，随后映射目标 ELF 与 linker64（对于动态 PIE，均采用随机化匿名映射），逐段复制文件内容、清零 .bss（p_memsz 大于 p_filesz 的尾部），最后按 PF_R/W/X 调用 mprotect()（必要时带 PROT_BTI），设置 sp 并清零通用寄存器后 br 跳至 interp_entry。
2. 文件描述符保留：execve 语义要求关闭所有带 FD_CLOEXEC 标志的 FD，保留其余 FD，但引擎自身的隐身保留 FD（Cloaked FDs）必须在 ULX 跳转前继续保持有效。
3. #! Shebang 解释器递归：若文件头为 #!，ULX 必须按内核规则解析解释器路径与单个可选参数（如 #!/system/bin/sh），递归加载解释器。
