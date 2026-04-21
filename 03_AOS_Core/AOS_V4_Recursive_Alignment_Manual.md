# 🏛️ AOS V4.0 递归对齐执行手册 (Recursive Alignment Manual)

## 0. 核心愿景 (The Vision)
本手册确立了“分形同构”的研发逻辑，通过**双模型对抗**与**物理证据链**，彻底消灭 AI 在大型项目研发中的认知臆想与逻辑坏死。

---

## 1. [P1] 对抗性拆解协议 (Adversarial Decomposition)
在从架构（Arch）向详细设计（SDD）或任务（Task）转化时，必须执行“对齐审计”：
1.  **AI-A (Construct)**: 负责递归拆解目标，生成 `Task_Tree`。
2.  **AI-B (Adversary)**: 负责审查 `Task_Tree`。
    - **漏洞检测**: 检查子任务是否包含架构中未描述的“脑补”逻辑。
    - **完备性检测**: 检查子任务集合是否能完整覆盖父目标的物理约束。
3.  **对齐终态**: 只有当 AI-B 确认“无臆想”且“全覆盖”时，任务方可下发至 P2。

---

## 2. [P2] 测试先知同步 (Test-Oracle Sync)
**禁止在没有“真实答案”的情况下开始编程。**
- **Golden Sample**: 每一个原子任务在 P2 阶段必须同步定义其“成功时的物理指纹”（如 Json Schema、寄存器 Trace 期望、或确定的 CLI 输出）。
- **Oracle-Lock**: P3 阶段的唯一目标是与 P2 的 Golden Sample 进行**物理比对**。

---

## 3. [P3] 原子任务熔断与向上反馈 (Circuit Breaker & Ascent)
为了防止 AI 在执行中强行硬磕错误路径，建立以下熔断机制：
- **复杂度熔断**: 
    - 单个任务 AC (Acceptance Criteria) > 5 条。
    - 任务执行需要修改 3 个以上不相关的模块。
- **歧义熔断**:
    - 发现输入文档中存在矛盾或未定义的外部依赖。
- **动作 (Ascent)**: 触发熔断后，AI 必须生成 `[FEEDBACK]` 提交至 P1 架构层，进行“架构重塑”而非“局部修补”。

---

## 4. [P4] 物理证据闭环 (Physical Evidence)
- **非口头准则**: 严禁在回复中仅使用“已完成”、“已修复”等词汇。
- **证据形态**: 必须包含以下至少一种：
    - `git diff` 原生输出。
    - `python scripts/xxx_check.py` 的执行日志。
    - 与 Golden Sample 的比对差异报告。

---

## 5. 执行红线 (The Engineering Red Lines)
1.  **禁止无审计的代码提交**: 必须运行 `aos_boundary_guard.py`。
2.  **禁止单向拆解**: 复杂任务必须有“反向验证”过程。
3.  **禁止带病作业**: 只要任务 AC 存在歧义，必须立即执行 `[ITER]`。

---
**Status: ENACTED (2026-04-21)**
**Authority: AOS Root Registry**
