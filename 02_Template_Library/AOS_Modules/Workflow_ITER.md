# 💠 AOS Module: Workflow_ITER
## 指令：[ITER] <Error_Log>
## 作用：处理开发中的中断、Bug 与规格变更

### [PROCESS]
1. **Root Cause Analysis (RCA)**: 在 `Ideation_Threads` 中定义 Bug 原因。
2. **Backward Sync**: 
   - 必须先更新 `02_Crystallized_Specs` 中的错误表述。
   - 必须更新 `Mission_Control/Master_Board.md` 中的任务版本号。
3. **Task Reprioritization**: 评估 Bug 是否触发了新的重构任务（Refactor Task）。
4. **Re-Execute**: 在文档流完全同步后，重新发起 `[EXEC]`。

### [RULE]
- 严禁在不更新文档的情况下直接修改 `app/` 代码。
- 所有的“任务更新”必须伴随文档的一次原子提交。
