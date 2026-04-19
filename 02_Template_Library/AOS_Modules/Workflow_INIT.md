# 💠 AOS Workflow: INIT (Bootstrapping Engine)
## 触发条件：识别到关键词 [INIT]

### [CONSTRAINTS]
- 严禁空降代码。
- 必须在执行前清空 `flow/01_Ideation_Threads/` 的冲突会话。

### [EXECUTION_STEPS]
1. **Define Objective**: 
   - 读取 `<User_Target>`。
   - 更新 `flow/00_Mission_Control/Current_Mission.md`，状态标记为 `IDEATION`。
2. **Setup Thread**: 
   - 在 `flow/01_Ideation_Threads/` 下新建 `Initial_Scope.md`。
   - **Output Format**: 必须包含目标分解、初始技术选型、潜在风险三部分。
3. **Register Task**: 
   - 调用 ClickUp API 创建一个类型为 `Project Initiation` 的任务。
   - 将 Task URL 返回给用户。

### [SUCCESS_CRITERIA]
- `flow/00` 已更新。
- `flow/01` 已创建。
- 对话框输出了明确的任务索引。
