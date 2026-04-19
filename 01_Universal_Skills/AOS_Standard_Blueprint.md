# 🏛️ AOS Standard Blueprint V1.0 (Enterprise)
## 作用：所有新项目的初始化母本

### 1. 物理目录契约 (The Layout)
- `app/`: 存放源代码，生产环境。
- `flow/`: 存放 SDLC 五阶段生命周期文件。
- `.antigravity_rules`: AI 操作系统底层固件。

### 2. 执行流水线 (The Pipeline)
- **00_Mission_Control**: 确定唯一目标。
- **01_Ideation_Threads**: 记录讨论，防止逻辑漂移。
- **02_Crystallized_Specs**: 固化规格，强制 YAML 属性，ADR 驱动。
- **03_Active_Sprints**: 联动 ClickUp 与 GitHub。
- **04_Engineering_Log**: 复盘与日志。

### 3. 操作指令 (AOS Commands)
- `[SYNC]`: 冷启动。
- `[INIT]`: 构思。
- `[FREEZE]`: 固话。
- `[EXEC]`: 写码。
- `[DISTILL]`: 提纯。

### 4. 冲突治理 (Governance)
- 任何全局逻辑变更必须伴随 ADR。
- 严禁空降指令，必须有 P1 到 P2 的推导链条。
