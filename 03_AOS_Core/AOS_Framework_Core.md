# 🏛️ AOS Modern Engineering Framework Core (V3.5)

## 0. 宗旨 (The Manifesto)
本框架旨在解决 AI 驱动开发中的“认知漂移”与“臆想验证”问题。它建立了一套从全局约束到物理执行的递归治理体系，确保 AI 在处理任何复杂任务时都能维持工程理性。

---

## 1. 全局工程基座 (Layer 1: Global Baseline)
所有 AOS 兼容项目必须强制执行以下原子律：

### 1.1 AAA 任务标准 (Actionable, Atomic, Aligned)
- **Actionable**: 任务必须产生物理文件变动或状态更新。
- **Atomic**: 任务必须仅包含**单个逻辑验证点**。若需验证两个功能，必须拆分为两个任务。
- **Aligned**: 任务启动前必须具备对应的 `flow/02` 规约支持。

### 1.2 证据至上原则 (Evidence-Based Logic)
- **非口头验证**: AI 禁止使用“我已检查”等语义描述作为验证结论。
- **物理证据**: 验证必须输出日志、Diff、Trace 或截图，并将其与“预期值（Golden Sample）”进行对比。

---

## 2. 意图蒸馏引擎 (Layer 2: Intent Distillation)
将非结构化口语输入转化为高保真工程指令的协议：

### 2.1 递归拆解协议 (Recursive Decomposition)
- **自动下钻**: 当识别到复杂意图时，执行 `[DECOMP]` 直至所有子任务均满足 AAA 标准。
- **依赖映射**: 自动构建任务间的 DAG（有向无环图），明确物理执行顺序。

### 2.2 知识注水 (Context Hydration)
- **DNA 溯源**: 每一层拆解必须自动关联对应的 `Hardware_Manifest` 或 `Global_Brain` 中的 Skill。
- **防遗忘机制**: 拆解过程中必须自检是否破坏了已有的“真理指纹（Fingerprints）”。

---

## 3. 物理原子执行 (Layer 3: Physical Leaf Execution)
叶子节点的执行守则：

### 3.1 对齐门哨 (Alignment Gate)
- **Pre-Exec Handshake**: 在编写代码前，向用户提交《预期行为矩阵》。
- **Post-Exec Evidence**: 执行后立即输出物理证据，并请求用户对齐。

### 3.2 熔断机制 (Failsafe)
- **臆想自检**: 若 AI 无法找到物理验证手段，必须主动报告“路径不可达”，禁止模拟结果。
- **三失败原则**: 连续 3 次无法在原子层达成预期，必须强制回退至架构反思阶段（Workflow_ITER）。

---

## 4. 演进与审计 (Evolution)
- **宪法地位**: `.antigravity_rules` 必须引用本框架。
- **审计痕迹**: 所有执行记录均需存储于 `flow/04_Engineering_Log`，确立完整的因果审计链。
