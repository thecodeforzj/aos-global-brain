# 💠 AOS Module: Workflow_FREEZE
## 指令：[FREEZE]
## 作用：将脑暴结论固化为可执行规范

### [INPUT]
- `Consensus`: 发起指令前在 `flow/01` 中达成的最新业务逻辑。

### [PROCESS]
1. **Crystallization**: 提取 01 中的核心定义，生成 `flow/02_Crystallized_Specs/` 下的规格书（包含 YAML 属性）。
2. **AC Definition**: 自动为该规范生成 **Acceptance Criteria (验收标准)**。
3. **Task Sync**: 调用 ClickUp API 在指定 List 创建任务单。

### [OUTPUT]
- **Specs**: 02 目录下的规格书。
- **ClickUp**: 获取并记录 Task URL。
