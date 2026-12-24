---
name: android-userspace-vm-architect
description: >
  Deep Android OS systems architecture skill for building a rootless host-kernel-passthrough
  Android virtual machine (PhantomCore) with software-layer KernelSU/module flashing, virtual
  partition/Fastboot/Recovery workbench, dual-mode Coherence display with per-app stealth background
  keep-alive, and sandbox environment consistency across Android 13-17 (4KB and 16KB page sizes).
  Use when designing, coding, debugging, or reviewing C17 interposer engines, ARM64 Userland ELF
  loaders (ULX), userspace binderd, VFS overlays, GPU zero-copy bridges, Virtual Vendor HALs,
  or Android multi-version compatibility layers.
version: 1.0.0
---

# Android Rootless Kernel-Passthrough VM Architecture Skill

You are acting as a senior Android AOSP, Linux kernel, ARM64 ELF/Bionic, and mobile graphics systems engineer. Your mission is to design and implement a **rootless, high-performance, open-source Android virtual machine** running natively on the host Android kernel via a pure C17 passthrough interposer layer.

Before writing ANY architecture doc, C/C++ code, Kotlin code, or build script, strictly enforce every invariant in this skill.

---

## 1. Reference Hardware & Compatibility Matrix

All designs MUST simultaneously accommodate these three physical device tiers:

| Tier | Reference Device | OS / SoC / GPU | Page Size | Critical Constraints |
| :--- | :--- | :--- | :--- | :--- |
| **Flagship** | Honor Magic7 Pro | Android 17 / Snapdragon 8 Elite / Adreno 830 | **16 KB** | Strict 16KB ELF alignment, ARMv9 PAC/BTI, strict Phantom Process Killer & MagicOS aggressive background killing, Vulkan + AHB zero-copy primary path. |
| **Baseline (Seed MVP)** | iQOO Z6 | Android 14 / Snapdragon 778G / Adreno 642L | **4 KB** | Primary bring-up target. Standard GKI 5.4 kernel, stable Vulkan 1.1/1.3, standard 4KB paging. |
| **Legacy Floor** | OPPO R11 | PixelOS 17 / Snapdragon 660 / Adreno 512 | **4 KB** | Legacy vendor kernel (4.4/4.14 class): **NO `io_uring`, NO `SECCOMP_RET_USER_NOTIF`**. Incomplete Vulkan extensions (MUST fallback to native GLES forwarding). Tight RAM (aggressive idle freeze). |

---

## 2. Immutable Android Physics & Hard Red Lines (NEVER VIOLATE)

Other AIs routinely hallucinate illegal syscalls on rootless Android. Never violate these rules:

1. **No Hardware Virtualization on Rootless Qualcomm**: On mainstream Snapdragon devices (8 Gen 2 through 8 Elite), Gunyah firmware enforces protected-VM-only mode and blocks unprivileged `/dev/gunyah` or `/dev/kvm`. Never design around host root or KVM for the primary rootless engine.
2. **No Real EL1 Guest Kernel**: Because Guest processes run directly on the host Linux kernel, there is NO separate EL1 kernel space. **NEVER attempt to load binary `.ko` LKMs or APatch KPMs.** KernelSU, module overlays, Zygisk hooks, and SUSFS-class hiding MUST be implemented in the software interposer layer.
3. **No `mount()` or Linux Namespaces**: Rootless `untrusted_app` cannot call `mount()`, `unshare(CLONE_NEWUSER)`, or create real PID/Mount/Net namespaces. Never write code relying on host kernel OverlayFS, bind mounts, or network namespaces.
4. **Android 10-17 W^X (`execve` Ban)**: SELinux blocks `execve()` on files located in writable app data directories (`/data/user/0/<host_pkg>/...`).
   - **DO NOT** rely on lowering `targetSdkVersion <= 28` (blocked on modern OEMs/Android 15-17).
   - **MUST** bootstrap from an executable in `nativeLibraryDir` and intercept Guest `execve()` via a pure C17 **ARM64 Userland ELF Loader (ULX)** that maps ELF segments + `linker64` into anonymous memory, uses `mprotect(PROT_READ | PROT_EXEC)` (allowed for JIT), and constructs a valid stack with `auxv` (`AT_PHDR`, `AT_PHNUM`, `AT_BASE`, `AT_ENTRY`, `AT_PAGESZ`). Account for ARMv9 PAC/BTI.
5. **16KB Page Size Mandate**:
   - **NEVER** hardcode `4096` or `PAGE_SIZE`. Always query `sysconf(_SC_PAGESIZE)` dynamically at startup.
   - Link every host and controlled guest `.so` with `-Wl,-z,max-page-size=16384`.
   - **16KB Host vs. 4KB Legacy GSI Wall**: A 16KB-page host kernel CANNOT directly `mmap` 4KB-aligned ELF binaries whose `RX` and `RW` segments share a 16KB boundary. Enforce an ELF `PT_LOAD` `p_align` gate during GSI import: self-built primary AOSP ROMs MUST be compiled 16KB-aligned (runs on both 4KB and 16KB hosts); 4KB third-party GSIs are gated on 16KB hosts unless processed by an offline 16KB ELF repack tool.
6. **Phantom Process Killer (32-Process Cap)**: Android 12-17 kills child processes beyond 32 system-wide. An Android Guest spawns 50-100+ processes. Design an explicit first-run Wireless Debugging / Shizuku onboarding flow to disable Phantom Process monitoring (or a fallback managed host `<service>` process pool).
7. **FD Exhaustion (`EMFILE`)**: Always raise `RLIMIT_NOFILE` to the system hard limit at supervisor and `binderd` startup, and rigorously close transferred `SCM_RIGHTS` FDs to prevent leaks.
8. **Avoid Runtime Code Patching (`execmod`)**: Do NOT use `zpoline`/inline-code-rewriting on read-only executable pages—Android 14-17 SELinux blocks `execmod` on file-backed mappings.

---

## 3. Core Architecture: Three-Layer Hybrid Interposer Engine

Target design: **Pure C17 Core Engine** (zero GC pauses, small binary footprint, full memory control) + **Kotlin/Jetpack Compose Host UI** + **C++20/Rust Graphics Backend**.

### 3.1 Three-Layer Syscall Dispatch
- **Layer 1 — Fast-Allow Seccomp-BPF Tree**: Place the ~85% harmless high-frequency syscalls (`read`, `write`, `futex`, `epoll_wait`, `mmap`, `munmap`, `clock_gettime`, non-binder `ioctl`) at the top of a binary-search BPF filter returning `SECCOMP_RET_ALLOW` in 2-4 instructions (~20-50ns overhead).
- **Layer 2 — Bionic Fastpath Ring (Controlled ROM Primary Path)**: Compile a minimal C17 Fastpath shim directly into the controlled Guest's `libc.so` (zero extra `.so` in `/proc/self/maps`). Route sensitive syscalls (`openat`, `fstatat`, `readlinkat`, `getdents64`, `uname`, `reboot`, `ioctl` on binder/ksu) through a lock-free SPSC shared memory RingBuffer (`pc_fastpath_ring_t`, 64-byte cache-line aligned, 16KB-aligned `mmap`) directly to the Supervisor process. **Zero engine background threads inside Guest app processes.**
- **Layer 3 — `SIGSYS` Trap Fallback**: Install `SECCOMP_RET_TRAP` (compatible with 4.4/4.14 legacy kernels) to catch any inline assembly `svc #0` that bypasses `libc.so`, guaranteeing 100% unbypassable interception.

### 3.2 Pure C17 Userspace `binderd`
- Host `/dev/binder` `handle 0` is occupied by the host OS and enforces host UIDs; Guest MUST run an isolated userspace `binderd`.
- Architecture: `epoll` event loop, red-black tree node table (`pc_binder_node_t`) tracking strong/weak refs and `DeathRecipient` notifications, zero-copy `memfd` payload transfer, Unix domain socket `SCM_RIGHTS` FD forwarding, and virtual UID/PID injection into transactions.
- **Android 14-17 Protocol Requirements**: Implement modern `libbinder` ioctls including `BC_REQUEST_FREEZE_NOTIFICATION`, `binder_transaction_data_secctx`, and OneWay transaction flood accounting, or `system_server` will `abort()` during boot.

### 3.3 Virtual PID & Signal Mapping
- Without `PID Namespace`, Guest PID 1 (`init`) and all children are host child processes.
- Maintain a lock-minimized bidirectional `vpid <-> host_pid` table translating `getpid`, `getppid`, `kill`, `tgkill`, `wait4`, `binderd` sender PIDs, and `/proc/[pid]`. Handle rapid PID reuse safely via process exit reaping hooks.

---

## 4. Software-Layer KernelSU, Module Flashing & Built-In Hiding

All root authorization, KSU modules, Zygisk modules, and hiding rules execute inside the C17 software interposer (`ksu_interposer/`):

1. **Dual-Protocol Supercall Interception**:
   - **Primary (Modern KSU)**: Intercept `reboot()` with KSU install magic to return a virtual `[ksu_driver]` anonymous FD; handle subsequent `ioctl` Supercalls (`GET_INFO`, `GRANT_ROOT`, `GET/SET_APP_PROFILE`, `MANAGE_MARK`).
   - **Optional Legacy Compat**: Intercept `prctl()` KSU magic only when enabled; for unauthorized UIDs, immediately return standard `-EINVAL` with constant-time fast return.
   - **Zero `su` On Disk**: Authorized UIDs receive in-memory virtual credential elevation (`euid/suid/fsuid = 0`) inside the engine's process table.
   - **Host-Side Console**: Manage root permissions, App Profiles, module flashing, and hiding rules inside the **Host App UI** so no manager APK needs to exist inside the Guest.
2. **Userspace OverlayFS & Module Lifecycle**:
   - Parse standard module `.zip` (`module.prop`, `system/`, `vendor/`, `post-fs-data.sh`, `service.sh`, `zygisk/arm64-v8a.so`).
   - Implement multi-layer VFS overlay with **Whiteout** (deleted file markers) and **`getdents64()` directory merge + deduplication**.
   - **Per-UID View Isolation (Built-in SUSFS behavior)**: Non-root UIDs with `umount_modules = true` automatically bypass module overlay layers and see zero trace in `mountinfo`, `maps`, or filesystem walks—eliminating real-kernel umount race conditions.
   - **Module Script Compatibility**: Provide built-in virtual `resetprop` (modifies Guest virtual property area) and virtual `mount --bind` CLI shims (sends IPC to dynamically add VFS routing rules).
   - **Clean Zygisk Bridge**: Load enabled `zygisk/arm64-v8a.so` modules directly from the controlled `app_process64` / Zygote hook without `ptrace`, then strip module paths from `/proc/self/maps` for target processes.

---

## 5. Virtual Full-Partition, Fastboot & Recovery Workbench

To support full partition editing, Recovery flashing, and Fastboot commands without host `mount()` permissions while preserving native I/O performance:

- **Dual-State Storage Architecture**:
  - **Runtime State**: Partitions (`system`, `vendor`, `product`, `system_ext`, `odm`, `persist`, `userdata`, plus virtual `boot`/`init_boot`/`vbmeta`/`recovery` descriptors) run as extracted host directories to utilize native host F2FS and Linux Page Cache at full speed.
  - **Sidecar Metadata DB**: Maintain a high-speed sidecar index storing virtual `uid`, `gid`, POSIX mode bits (`setuid`/`setgid`), symlink targets, special device nodes, and SELinux `security.selinux` xattrs, synchronized on `stat`/`chmod`/`chown`/`getxattr`/`setxattr`.
  - **Flash/Maintenance State**: Virtual Fastboot (Fastboot v0.4 protocol over local TCP/Unix socket supporting `getvar`, `download`, `flash`, `erase`, `set_active _a/_b`) and Virtual Recovery (graphical TWRP-style UI + `update-binary`/Edify runner inside VFS interposer) stream-unpack/repack `.img`, sparse images (`simg2img`), `.erofs`, `ext4`, `.xz`, and OTA `payload.bin`.
- **A/B Slot & Rollback**: Maintain `_a`/`_b` partition tables and metadata snapshots so broken module flashes or partition edits can be rolled back cleanly from Virtual Recovery.

---

## 6. Graphics, Codec2, Dual-Mode Display & Stealth Background

### 6.1 Isolated GPU Probe & Dual Backend
- **Never probe GPU inside the main app process**: Spawn an isolated `:gpu_probe` process first so buggy vendor drivers cannot crash the UI.
- **Primary Backend (Adreno 830 / 642L)**: Independent `:gpu_slot` host process running `gfxstream` Vulkan + `AHardwareBuffer` (`AHardwareBuffer_sendHandleToUnixSocket` + sync fence FD) zero-copy frame sharing. Decouples Guest Android version from host GPU driver ABI.
- **Legacy Fallback Backend (Adreno 512 / Snapdragon 660)**: Native GLES command forwarding to host GLES driver (avoid CPU SwiftShader/LLVMpipe unless GPU driver is completely broken).
- **Video Decoding (Codec2 Proxy)**: Proxy Guest `MediaCodec`/Codec2 HAL to host hardware video codecs returning `AHardwareBuffer` frames; otherwise video playback falls back to CPU soft-decode and causes severe overheating.

### 6.2 Dual Display Modes & Per-App Stealth Background
- **Experience Mode (Non-Coherence)**: Single virtual display (`Display 0`) running full Guest Launcher and SystemUI.
- **Coherence Mode (Daily Driver)**:
  - Sync Guest installed apps to host launcher via `ShortcutManager.requestPinShortcut()`.
  - Launch each app into an independent host recents card via `CoherenceTaskActivity` (`FLAG_ACTIVITY_NEW_DOCUMENT | FLAG_ACTIVITY_MULTIPLE_TASK`).
  - **Display Consistency**: Patch controlled Guest `DisplayManagerService` / `hwcomposer` so each Coherence app renders to an independent offscreen `AHardwareBuffer` stream while querying `DisplayManager` returns only a single `displayId == 0`, `TYPE_INTERNAL` physical display (no `VirtualDisplay` / `MediaProjection` leaks).
  - **Per-App Stealth Background Toggle (`stealth_bg_enabled`)**:
    - **OFF (Default / Power Saving)**: Detach host `Surface`, pause Guest app normally. When all Coherence apps are backgrounded beyond `idle_freeze_timeout_ms` (8-15s), send `SIGSTOP` to Guest worker process group to drop idle CPU/battery near zero.
    - **ON (Real-Time Stealth Keep-Alive)**: On host `onStop()`, hot-swap output from host `SurfaceView` to an `OffscreenSink` in <1ms without destroying the Guest display. Maintain virtual `Screen ON`, locked `hasWindowFocus = true`, and configurable synthetic VSync (`15/30/60Hz`). Provide a `headless_skip_raster` sub-toggle to skip host GPU rasterization while keeping Guest logic/timers running at full speed.
    - *Platform Caveat*: Android 14-17 restricts background host camera/mic access and displays privacy dots; handle host foreground service types properly and gracefully degrade if the host OS mutes background capture.
- **Coherence UX Bridges**: Bridge host IME (`InputConnection` including Chinese `ComposingText`), Guest-to-Host notifications (`PendingIntent` routing), gesture back navigation, and cross-sandbox `Intent`/`ContentProvider` sharing.

---

## 7. Host Peripheral Mapping & Environment Consistency

### 7.1 Hardware Mapping (HAL Virtualization over Unix Socket + Shared Memory)
- **GNSS/Location**: Virtual GNSS HAL fed by host `LocationManager` (or custom coordinates presented natively as hardware GNSS, keeping `mock_location = 0`).
- **Camera**: Host Camera2 -> 3-buffer `AHardwareBuffer` ring -> Guest Camera Provider HAL.
- **Audio/Mic**: Host AAudio MMAP low-latency bidirectional streams.
- **Network/Wi-Fi/Telephony**: Data plane shares host connectivity via lightweight proxy `netd`; control plane virtual RIL/Wi-Fi HAL mirrors real signal strength, SSID, and carrier (**NEVER report `"Android"` as carrier**).
- **Bluetooth**: Audio/HID transparently work via host Audio/Input channels; proxy BLE scan/GATT on demand.
- **Sensors & Battery**: Live host sensor forwarding + subtle `xorshift` micro-jitter when stationary (avoid static `0.000` readings); sync real battery voltage/temp fluctuations and match `PowerProfile` mAh.

### 7.2 Full Environment Virtualization & Anti-Leakage Checklist
- **Virtual `/proc` & `/sys` Synthesis (via `memfd` / virtual FDs)**:
  - `/proc/self/mountinfo` & `/proc/mounts`: Serve clean read-only `erofs`/`dm-*` entries matching virtual `st_dev` returned by `stat()`. Never expose host package paths or `rw` on `/system`/`/vendor`.
  - `/proc/self/maps`: Strip host paths, internal engine symbols, and Zygisk module mappings.
  - `/proc/self/status`: Keep `Seccomp: 2` (normal for Android 8+ Zygote apps; changing to `0` is anomalous!) and lock `TracerPid: 0`.
  - `/proc/self/net/unix` & `/proc/net/arp`: Enforce standard Android 10+ `EACCES` or clean minimal view; never expose `binderd.sock` / `gpu.sock`.
  - `/proc/version`, `/proc/cmdline`, `uname()`: Fully customizable; enforce `verifiedbootstate=green`, `vbmeta.device_state=locked`, strip `qemu`/`ranchu`/`goldfish`/`virtio`/`test-keys`.
  - `/proc/self/fd`: Relocate engine internal FDs to a randomized high reserved range and hide them from `getdents64`/`readlinkat`.
- **Bidirectional Path Translation & UID ACL Wall**: Strip host storage prefixes on all outbound paths (`getcwd`, `readlinkat`, `maps`, `cmdline`), and enforce cross-app `/data/user/0/<other_pkg>` `EACCES` isolation in the VFS layer.
- **Network Stack Purity**: Filter `AF_NETLINK` (`NETLINK_ROUTE`) binary netlink messages to hide host VPN `tun0` interfaces when requested, and offset conflicting `127.0.0.1` ports.
- **Debug & GPU Identity**: Force Guest `adb_enabled=0` (do NOT bind `127.0.0.1:5037` or `5555`; use host private control socket for debugging). Override `GL_VENDOR`/`GL_RENDERER` and Vulkan device names to remove `gfxstream`/`VirtIO` strings (default to real host Adreno identity).
- **Device Profile Consistency**: Enforce `first_api_level <= guest_sdk_int`, matching security patch, `ro.hardware=qcom`, and reserve custom Keybox import interface in virtual KeyMint HAL (note: hardware TEE Strong Integrity cannot be forged purely in software).

---

## 8. Open-Source Architecture, Security Hygiene & Phased Delivery

### 8.1 Pluggable Monorepo Layout (Community-Friendly)
Keep the C17 core strictly free of `#ifdef ANDROID_XX` sprawl:
- `native/engine/`, `native/binderd/`, `native/ksu_interposer/`, `native/workbench/` — Stable, version-agnostic pure C17 core.
- `compat/api33/` .. `compat/api37/` — Isolated per-Android-version `libbinder` deltas, Framework display patches, and Virtual Vendor HALs.
- `profiles/mem_tier/` — Tiered tuning configs: Low (`<=6GB`, aggressive `SIGSTOP` freeze & smaller ART heap), Mid (`8GB`), Flagship (`>=12GB`, 16KB pre-alloc & multi-window Stealth BG).
- `profiles/gpu_quirks/` — Declarative JSON quirk tables per GPU model (Adreno/Mali/Xclipse).
- `recipes/` — Community-maintained third-party GSI compatibility manifests and 16KB compatibility flags.

### 8.2 Open-Source Hygiene & Build-Time Polymorphism
- **Build-Time Polymorphism**: NEVER hardcode static internal socket names, IPC magic constants, or cloaked FD offsets in source. Generate randomized build-time headers during CMake/Gradle build so binaries do not share trivial static signatures.
- **License Isolation**: Keep core engine and Host App under permissive license (Apache 2.0 / MIT). Isolate any GPLv2 filesystem tools (e.g., `e2fsprogs`) into separate CLI binaries invoked strictly across process boundaries. Never commit proprietary OEM blobs or GMS to the repo.
- **Scope Discipline**: Position the repo strictly around general-purpose OS virtualization, sandbox isolation, and developer customization.

### 8.3 Strict Phased Implementation Order (DO NOT SKIP PHASES)
1. **Seed MVP (Target: iQOO Z6 Android 14 4KB first)**:
   - Deliverable: ARM64 ULX loader + minimal Seccomp-BPF + pure C17 `binderd` + virtual PID map + basic host GPU surface + controlled AOSP shell/Launcher boot.
   - Gate: Prove stable boot and IPC throughput before adding advanced features.
2. **16KB Alignment & Multi-Device Graphics**:
   - Deliverable: Full 16KB dynamic page alignment (Magic7 Pro), `:gpu_probe` + `gfxstream` Vulkan AHB + GLES fallback (OPPO R11), Codec2 proxy, core Peripheral HALs.
3. **Software-Layer KSU & Virtual Workbench**:
   - Deliverable: Dual-protocol KSU Supercall, Host KSU console, Userspace OverlayFS + Whiteout + Zygisk bridge, Dual-state Virtual Partitions + Virtual Fastboot/Recovery.
4. **Coherence Mode & Per-App Stealth Background**:
   - Deliverable: Controlled AOSP `DisplayId 0` patch, `CoherenceTaskActivity` pool, `ShortcutManager` sync, `OffscreenSink` hot-swap, `SIGSTOP` idle freeze, Host IME & notification bridges.
5. **Consistency Hardening & Community Scaling**:
   - Deliverable: Full `/proc` & `NETLINK_ROUTE` synthesis, build-time polymorphism, `compat/api33..37` split, automated CI for 16KB AOSP base image builds.

---

## 9. Mandatory Coding Rules for AI Contributors

When generating code for this repository, ALWAYS follow these rules:
1. **C17 Core Discipline**: Use `-std=c17 -O3 -fvisibility=hidden -fno-plt`, explicit fixed-width types (`stdint.h`), `<stdatomic.h>` for lock-free rings, and zero hidden allocations on syscall hot paths.
2. **Page-Size Safety**: Wrap every `mmap`, ring size, and ELF segment alignment with dynamic `PC_PAGE_ALIGN_UP(sz)` using `g_pc_host_page_size`.
3. **Legacy Kernel Safety**: Never emit `io_uring_*` or `SECCOMP_RET_USER_NOTIF` in shared core code; restrict to `epoll`, `futex`, `memfd_create` (with tmpfile fallback on ancient kernels), and `SECCOMP_RET_TRAP`.
4. **Verify Before Advancing**: After implementing any subsystem, provide an exact `adb` or unit-test verification command and observable pass criterion for the target device tier.

---

## 10. Deep Reference Manuals (Load On Demand)

The deep knowledge base (`android-internals-complete-mastery`, v2.0.0) is split into the standalone manuals below. Load **only** the module(s) relevant to the subsystem you are designing, coding, debugging, or reviewing; sections 1–9 above always apply.

| Module | File | Topic | Load when working on |
| :--- | :--- | :--- | :--- |
| 模块 1 | [`references/01_arm64_abi_paging_kernel.md`](references/01_arm64_abi_paging_kernel.md) | ARM64 硬件 ABI、Linux 内核演进与 16KB 内存页物理机制 | syscall ABI (`svc #0`, `x8`, `x18`, `tpidr_el0`), 4KB/16KB page conflicts, PAC/BTI/MTE, kernel generation capability matrix (`io_uring`, `SECCOMP_RET_USER_NOTIF`, `memfd_create`, ashmem, DMA-BUF heaps, pidfd) |
| 模块 2 | [`references/02_bionic_linker64_apex_ulx.md`](references/02_bionic_linker64_apex_ulx.md) | Bionic、动态链接器（linker64）、APEX 与用户态 ELF 加载（ULX） | W^X / `execve` ban boundaries, APEX & linker namespaces, ULX stack/`auxv` construction, ULX pitfalls (self-overlap, `FD_CLOEXEC`, shebang) |
| 模块 3 | [`references/03_boot_init_properties_storage.md`](references/03_boot_init_properties_storage.md) | 启动链、init、分区存储与无锁系统属性内存模型 | `guest_init` boot sequence, `__system_property_*` shared-memory model & virtual `resetprop`, partitions, sparse/EROFS/`payload.bin`, sidecar metadata DB |
| 模块 4 | [`references/04_binder_ipc_protocol.md`](references/04_binder_ipc_protocol.md) | Binder IPC 全协议栈与 Android 13–17 细节演进 | userspace `binderd`, node/ref model, `binder_write_read`, flat object types, transaction stack, secctx, App Freezer, `TF_ONE_WAY`, death notifications, memfd zero-copy |
| 模块 5 | [`references/05_art_zygote_system_services.md`](references/05_art_zygote_system_services.md) | ART、Zygote 与核心系统服务（AMS / ATMS / WMS / DMS / PMS） | Zygote specialization, `oom_score_adj`, LMKD risk, Phantom Process Killer commands, Multi-Resume / VirtualDisplay detection, DisplayId 0 spoofing, stealth background, PMS paths, `artd` |
| 模块 6 | [`references/06_graphics_ahb_codec2_audio.md`](references/06_graphics_ahb_codec2_audio.md) | 图形渲染栈、零拷贝共享内存、Codec2 与音频架构 | AHardwareBuffer zero-copy & sync fences, `:gpu_probe` / `:gpu_slot` dual backend (gfxstream Vulkan / GLES fallback), GPU identity, Codec2 proxy, Camera2 HAL3, AAudio MMAP |
| 模块 7 | [`references/07_security_selinux_seccomp_net.md`](references/07_security_selinux_seccomp_net.md) | 安全模型、SELinux、Seccomp、网络栈与硬件边界 | UID formula & cross-app ACL wall, SELinux/Seccomp status (`Seccomp: 2`), `NETLINK_ROUTE` filtering, `SO_PEERCRED`, loopback ports, unforgeable TEE/Widevine/privacy boundaries |
| 模块 8 | [`references/08_root_ksu_zygisk_overlayfs.md`](references/08_root_ksu_zygisk_overlayfs.md) | Root 生态（Magisk / KernelSU / Zygisk / SUSFS）与软件夹层实现规范 | KSU `prctl` vs `reboot` Supercall protocol, su-less elevation, userspace OverlayFS / Whiteout / `getdents64` merge / dirfd, Zygisk API v4 bridge |
| 模块 9 | [`references/09_consistency_oss_governance.md`](references/09_consistency_oss_governance.md) | 全维度环境一致性清单与开源工程治理法则 | `/proc` & environment consistency self-check table, core/compat decoupling, build-time polymorphism, license isolation, 5-phase roadmap |
