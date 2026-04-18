# 💠 AOS Module: Workflow_INIT
## 指令：[INIT] <User_Target>
## 作用：从模糊目标启动跨项目“构思流”

### [INPUT]
- `User_Target`: 用户输入的原始意图（文字或灵感）。

### [PROCESS]
1. **Target Ingestion**: 在 `flow/00_Mission_Control/Current_Mission.md` 记录核心愿景。
2. **Thread Creation**: 在 `flow/01_Ideation_Threads/` 创建以日期命名的讨论文件（如 `2026-04-18_Discussion.md`）。
3. **Initial Brainstorm**: Agent 基于 ADR-0001 提出首轮实现路径建议。

### [OUTPUT]
- **Obsidian**: 初始化完成的 00 和 01 目录。
- **Response**: 向用户汇报任务 ID 及初始脑暴结论。
