# PhantomCore

**PhantomCore** 是一个免 Root、开源的安卓虚拟机项目：Guest 进程直接运行在宿主机 Android 内核上，通过纯 C17 用户态「内核穿透」拦截层（interposer）完成系统调用拦截、用户态 Binder（`binderd`）、虚拟 PID、用户态 ELF 加载（ULX）、VFS 覆盖等能力，不依赖宿主 Root、KVM / Gunyah、`mount()` 或命名空间。

本仓库当前收录：

- 供 AI 编程 Agent 使用的架构 Skill（主控红线 + 9 份按需加载的深度参考手册）；
- Phase 1（Seed MVP）需求清单与验收基准。

> 当前状态：**立项阶段，代码尚未开始**。当前唯一有效范围是 **Phase 1（Seed MVP）**，见 [docs/PHASE1_PRD.md](docs/PHASE1_PRD.md)。

## 仓库结构

```text
PhantomCore/
├── AGENTS.md                                  # Agent 入口：先读 SKILL.md，按需读 references，只做 Phase 1
├── README.md                                  # 本文件
├── docs/
│   └── PHASE1_PRD.md                          # Phase 1（Seed MVP）需求清单 / 验收基准
└── skills/
    └── android-userspace-vm-architect/
        ├── SKILL.md                           # 主控 Skill：硬件矩阵、红线、架构、分阶段顺序、编码规则 + 第 10 节手册索引
        └── references/
            ├── 01_arm64_abi_paging_kernel.md  # 模块 1：ARM64 ABI、内核代际、4KB/16KB 页
            ├── 02_bionic_linker64_apex_ulx.md # 模块 2：Bionic / linker64 / APEX / ULX
            ├── 03_boot_init_properties_storage.md # 模块 3：启动链、init、属性共享内存、分区存储
            ├── 04_binder_ipc_protocol.md      # 模块 4：Binder IPC 全协议栈（Android 13–17）
            ├── 05_art_zygote_system_services.md # 模块 5：ART / Zygote / AMS / WMS / DMS / PMS
            ├── 06_graphics_ahb_codec2_audio.md # 模块 6：图形、AHB 零拷贝、Codec2、音频
            ├── 07_security_selinux_seccomp_net.md # 模块 7：SELinux / Seccomp / 网络 / 硬件安全边界
            ├── 08_root_ksu_zygisk_overlayfs.md # 模块 8：KernelSU / Zygisk / 用户态 OverlayFS
            └── 09_consistency_oss_governance.md # 模块 9：环境一致性清单与开源治理
```

## 如何挂载 Skill

Skill 遵循通用 Agent Skill（`SKILL.md`）规范，目录为 `android-userspace-vm-architect/`，内含 `SKILL.md` 与 `references/`。

| 工具 | 挂载方式 |
| :--- | :--- |
| **Claude Code** | 复制到项目级 `.claude/skills/android-userspace-vm-architect/`，或用户级 `~/.claude/skills/android-userspace-vm-architect/`。 |
| **Codex** | 复制到项目级 `.agents/skills/android-userspace-vm-architect/`，或用户级 `~/.agents/skills/android-userspace-vm-architect/`；同时保留仓库根目录的 `AGENTS.md`。 |
| **Cursor** | 复制到项目级 `.cursor/skills/android-userspace-vm-architect/`；也可以在 `.cursor/rules/` 中引用 `skills/android-userspace-vm-architect/SKILL.md`，并加一句：「严格遵守这份 Skill 里的红线和分阶段顺序，当前只做 Phase 1 Seed MVP（iQOO Z6 4KB 目标）」。 |
| **其他 Agent / 对话模型** | 把 `SKILL.md` 作为 `AGENTS.md` / `CLAUDE.md` 内容引用，需要写具体模块时再附上对应的 `references/0X_*.md`。 |

各工具的 Skill 目录约定可能随版本变化，以对应工具当前文档为准。无论哪种方式，都建议**只按需加载**用到的 `references/*.md`，避免单文件过长占满上下文。


## 参考机型

| 档位 | 机型 | 系统 / SoC / GPU | 页大小 | 阶段 |
| :--- | :--- | :--- | :--- | :--- |
| 基准（Seed MVP） | iQOO Z6 | Android 14 / Snapdragon 778G / Adreno 642L | 4 KB | **Phase 1 唯一目标机** |
| 旗舰 | 荣耀 Magic7 Pro | Android 17 / Snapdragon 8 Elite / Adreno 830 | 16 KB | Phase 2 |
| 老机下限 | OPPO R11 | PixelOS 17 / Snapdragon 660 / Adreno 512 | 4 KB | Phase 2 |

## 五阶段路线图

| 阶段 | 内容 | 状态 |
| :--- | :--- | :--- |
| **Phase 1 — 种子验证（Seed MVP）** | 盯死一台 4KB 基准机（iQOO Z6 Android 14）：ULX 加载器 + 最小 Seccomp-BPF + 纯 C17 `binderd` + 虚拟 PID 表 + 基础 GPU 上屏 + 点亮受控 AOSP 命令行/桌面。不验证通过绝不提前堆砌融合模式与虚拟 Recovery。 | **当前进行中（需求已立项）** |
| Phase 2 — 多机硬件对齐 | 全面 16KB 动态页对齐（荣耀 Magic7 Pro）、`:gpu_probe` + gfxstream Vulkan AHB + GLES 兜底（OPPO R11）、Codec2 代理与外设 HAL。 | 未开始 |
| Phase 3 — 夹层 KSU & 虚拟工作台 | 双协议 Supercall、宿主机控制台、用户态 OverlayFS + Whiteout + Zygisk 夹层、双态分区与虚拟 Fastboot/Recovery。 | 未开始 |
| Phase 4 — 双模式与隐身真后台 | 受控 DMS DisplayId 0 欺骗、多任务卡片与桌面快捷方式、OffscreenSink 热切换、空闲 SIGSTOP 冻结、宿主中文输入法（ComposingText）与通知/Intent 桥接。 | 未开始 |
| Phase 5 — 全栈一致性与社区化 | `/proc` & `NETLINK_ROUTE` 完整净化、编译期多态、GitHub Actions 自动化编译 16KB 对齐基础 AOSP 镜像与三机回归测试。 | 未开始 |

## 协作流程

1. 立项 / 需求：项目经理（PM） —— 产出 [docs/PHASE1_PRD.md](docs/PHASE1_PRD.md)。
2. 技术方案设计：架构设计（Architect） —— 以需求清单为输入。
3. 独立验收：独立测试（QA） —— 以需求清单第 5 节 AC-01 ~ AC-08 为基准。
4. 跨阶段 / 停工交接：文档维护（Docs）。

## 开源合规

- 核心引擎与宿主机 App 采用宽松协议（Apache 2.0 / MIT）。
- GPLv2 工具（如处理 ext4 镜像的 e2fsprogs）必须编译为独立 CLI 子进程，经进程边界调用。
- 仓库内严禁提交任何厂商提取的闭源 `.so`、固件或 GMS 资产。
