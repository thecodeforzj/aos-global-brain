# 💠 Global_Brain 2.0: Modern Engineering Knowledge Standard

## 1. 定位 (Positioning)
Global_Brain 是 AOS 的**控制平面 (Control Plane)**。它不存储项目特定的业务数据，而是存储跨项目的**逻辑资产、工程契约与治理逻辑**。

## 2. 分层架构 (Tiered Architecture)
- **T1: Universal Skills (原子库)**: 跨平台、无状态的代码/逻辑片段。
- **T2: Template Library (契约库)**: SDLC 各阶段的标准化输入输出定义（JSON/YAML/MD）。
- **T3: AOS Core (主控逻辑)**: 系统的决策协议、回溯逻辑与角色定义。
- **T4: Insights (洞察层)**: 经过复盘提纯后的高级模式（Pattern）与防错指南（Post-Mortem）。

## 3. 演进准则
1. **语义版本化**: 对 Workflow 模板的所有重大修改必须进行版本记录。
2. **高聚合低耦合**: 技能（Skills）必须保持原子化，不应互相依赖。
3. **闭环更新**: 每次 `[DISTILL]` 操作必须由 Agent 自动发起，确保知识库的实时性。
