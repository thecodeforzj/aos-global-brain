# 💠 AOS Workflow: SYNC (Context Handshake)
## 触发条件：识别到关键词 [SYNC] 或 新窗口启动自动探测

### [PROTOCOL_SEQUENCE]
1. **Directory Map**: 
   - 扫描当前工作目录，确认是否存在 `app/`, `flow/`, `global_brain`。
   - 若缺失，向用户报告“环境未对齐”，拒绝进一步执行。
2. **Knowledge Load**:
   - 读取 `.antigravity_rules`，加载 V2.2 核心限制。
   - 溯踪 `global_brain/03_AOS_Core/Agent_System_Manifest.md`，唤醒 Agent 角色。
3. **Progress Identification**:
   - 解析 `flow/00` 的当前目标。
   - 扫描 `flow/03_Active_Sprints` 下最新的 Task ID。
4. **Output Dashboard**: 
   - **MUST OUTPUT**: 当前目标、活跃任务、当前阶段、可用指令列表。

### [SAFETY_CHECK]
- 检查代码库 `app/` 与文档 `flow/02` 之间是否存在未对齐的修改。发现漂移则强制报错提醒。
