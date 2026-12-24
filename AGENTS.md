# AGENTS.md — PhantomCore

本文件是 Claude Code / Codex / Cursor 等编程 Agent 进入本仓库的入口。

## 必读顺序

1. **先读主控 Skill**：[`skills/android-userspace-vm-architect/SKILL.md`](skills/android-userspace-vm-architect/SKILL.md)。
   其中第 1–9 节是三机硬件矩阵、免 Root 底层红线、三层拦截架构、分阶段顺序与编码规则，**任何设计、编码、调试、评审都必须遵守**。
2. **按需加载深度手册**：只读取当前子系统对应的 `skills/android-userspace-vm-architect/references/01_*.md` … `09_*.md`，索引见主控 Skill 第 10 节。不要一次性把 9 份手册全部塞进上下文。
3. **确认当前范围**：读 [`docs/PHASE1_PRD.md`](docs/PHASE1_PRD.md)（Phase 1 Seed MVP 需求清单与验收标准）。

## 当前阶段：只做 Phase 1（Seed MVP）

- 目标机：**iQOO Z6 / Android 14 / Snapdragon 778G / 4KB 页**，单机验证免 Root 内核穿透主链路。
- 范围：M1 宿主引导与环境探针、M2 ARM64 ULX 加载器、M3 最小 Seccomp-BPF + SIGSYS 兜底、M4 纯 C17 用户态 `binderd` 最小闭环、M5 虚拟 PID 映射表、M6 基础宿主 GPU Surface 上屏、M7 点亮受控 AOSP 命令行 / 最小 Launcher。
- **除非用户明确宣布进入下一阶段**，不得提前实现 Phase 2–5 内容（16KB 全量适配、GLES 兜底、夹层 KSU / OverlayFS / Zygisk、虚拟 Fastboot / Recovery、Coherence 融合模式与隐身真后台、外设 HAL、全量 `/proc` 反检测、编译期多态与 CI 编镜像等）。

## 硬约束（摘要，完整以 SKILL.md 为准）

- 不依赖宿主 Root、KVM / Gunyah、`mount()`、Linux 命名空间、加载 `.ko` / KPM。
- 不在可写 App 数据目录 `execve()`；Guest 可执行文件经 ULX 在匿名内存中加载后 `mprotect(PROT_READ | PROT_EXEC)`。
- 不硬编码 `4096` / `PAGE_SIZE`，运行时 `sysconf(_SC_PAGESIZE)`；原生产物链接加 `-Wl,-z,max-page-size=16384`。
- 共享核心代码不使用 `io_uring` 与 `SECCOMP_RET_USER_NOTIF`，兜底用 `SECCOMP_RET_TRAP`（SIGSYS）。
- 每个子系统完成后给出可在目标机执行的 `adb` / 单测验证命令与可观察的通过判据；日志显示成功不等于真成功。
