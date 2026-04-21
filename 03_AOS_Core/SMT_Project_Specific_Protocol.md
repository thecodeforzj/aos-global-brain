# 💠 SMT 项目专项开发协议 (SMT Specific Protocol V1.0)

## 0. 属性继承 (Inheritance)
- 本协议继承自 `AOS_V4_Recursive_Alignment_Manual.md`。
- 专门用于处理**硬件受限下的 SMT 约束求解任务**。

## 1. 物理真相锚点 (Physical Truth Anchors)
在 SMT 项目中，以下数据被视为“第一真理（Ground Truth）”：
- **II (Initiation Interval)**: 所有的调度逻辑必须以 II 为模。
- **Physical Uniqueness**: 同一时隙（Time-step）、同一单元（Unit-ID）禁止有两个指令占用。
- **Register Lifetime**: 寄存器生命周期禁止重叠（除非实现特殊的寄存器重命名逻辑）。
- **AX_07 (Complexity Scaling)**: 对于 20+ 输入的大规模算子，强制执行分区对齐（Partitioned Alignment），严禁 100+ 指令单平面搜索。

## 2. 定向执行流 (Directed Workflow)

### [P1] 约束建模 (Constraint Ideation)
- **输入**: `Hardware_Manifest.json`。
- **动作**: 建立任务时，必须显式列出所需的 **Z3 约束公式 (Axioms)**。
- **对抗审计**: AI-B 必须检查公式是否能覆盖硬件手册中的物理冲突。

### [P2] 预期证明 (Expected Proofs)
- **Golden Sample**: 必须提供一个已知的调度成功样本和一组预定义的 SAT/UNSAT 边界条件。

### [P3] 执行与自检 (Develop & Self-Audit)
- **逻辑验证**: 代码必须能通过 `Z3_Solver.check()` 反馈。
- **II 验证**: 必须自动运行 `scripts/aos_check.py` 验证生成的调度表在物理上是可喷发的。

### [P4] 工业化沉淀 (Refining)
- 提取成功的约束模型，存入 `global_brain/01_Universal_Skills/SMT_Library`。

---
**Status: DIRECTED**
**Domain: SMT Modulo Scheduling**
