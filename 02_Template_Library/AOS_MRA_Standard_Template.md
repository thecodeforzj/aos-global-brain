# 💠 AOS V4.0: Machine-Ready Architecture (MRA) Standard Template

> [!IMPORTANT]
> 本文档旨在为 AI 提供“零熵”输入。编写时请遵循：**数据化、原子化、去描述化。**

---

## 1. Mission & Hard Constraints (使命与物理硬约束)
- **Primary Goal**: [一句话描述目标]
- **Physical Red-Lines**:
  1. [约束 1: 如内存/II/延迟]
  2. [约束 2: 如硬件单位限制]
  3. [约束 3: 必须兼容的遗留代码/Manifest]

## 2. Entity Matrix (实体与拓扑矩阵)
- **Entities**:
  - `Entity_ID`: [描述/职责]
- **Topology**:
  - `Source` -> `Target` [通过什么接口/信号]

## 3. Invariance Matrix (逻辑不变性/公理)
- **Axioms**:
  - `INV_01`: [永远为真的数学命题]
  - `INV_02`: [资源互斥规则]

## 4. Interface & Protocol (接口与传输协议)
- **Interface_01**:
  - **Input**: `{field: type}`
  - **Output**: `{field: type}`
  - **Protocol**: [调用顺序/握手逻辑]

## 5. State/Logic Flow (状态逻辑与算法流)
- **Control Flow**:
  1. [Step 1: 处理什么]
  2. [Step 2: 判定条件 -> 跳向何处]
- **Error Handling**:
  - [错误 A -> 对应动作]

## 6. Verification Oracle (验收先知/测例)
- **Total Coverage List**:
  - [ ] [验证点 1: 正常路径]
  - [ ] [验证点 2: 越界测试]
- **Golden Sample**:
  - Input: `[...]`
  - Expected Output: `[...]`

---
**Status: READY FOR COMPILATION**
