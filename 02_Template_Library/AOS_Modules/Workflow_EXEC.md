# 💠 AOS Module: Workflow_EXEC
## 指令：[EXEC] <Task_ID>
## 作用：基于规范执行原子化代码开发

### [INPUT]
- `Spec_File`: `flow/02/` 下对应的规格说明书。

### [PROCESS]
1. **Context Check**: 读取 02 中的规格与 ADRs。
2. **Implementation**: 在 `app/` 目录下生成代码，禁止全量覆盖已有的关键逻辑。
3. **Commit**: 执行 Git Commit，格式为 `[Task-ID] message`。

### [OUTPUT]
- **Code**: `app/` 下产生/修改的代码。
- **Sync**: 更新 ClickUp 任务状态为 "In Progress"。
