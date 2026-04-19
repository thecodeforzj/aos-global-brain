# 💠 AOS Module: Workflow_DECOMP (Deep Mimicry Edition)
## 指令：[DECOMP] <Mission_ID>
## 作用：对核心使命进行“自动代理式”深度拆解与反思

### [PROCESS - THE TRIPLE LOOP]

#### 1. 递归拆解 (Recursive Planning)
- **输入**: 核心目标与当前已有的 Specs。
- **动作**: 模拟 AutoGPT 逻辑，生成 `Milestones` -> `Tasks` -> `Actions`。
- **约束**: 每个任务必须是 "Actionable & Atomic" (AAA 标准)。

#### 2. 自我反思 (Self-Critique & Refine)
- **逻辑**: Agent 模拟一个“批判者”角色，对每一个 Task 发起挑战：
  - *挑战 1*: "这个任务的 AC 是否足够明确，以至于 100% 确定能通过 `[VERIFY]`？" 
  - *挑战 2*: "这个任务是否隐藏了未定义的依赖？"
  - *挑战 3*: "这个任务的上下文是否过载？是否需要进一步拆分？"
- **结果**: 修正后的任务树。

#### 3. 优先级与知识锚定 (Prioritization & Anchoring)
- **逻辑**: 模拟 BabyAGI 优先级调度机制，根据 `Dependency Graph` 确定执行序列。
- **锚定**: 必须明确每个 Task 调用的 `Hardware_Manifest` 或 `Global_Skill`。

### [OUTPUT]
- **Obsidian**: 
  - `flow/00_Mission_Control/Master_Board.md` 中的 Task Matrix 更新。
  - `flow/01_Ideation_Threads/` 中的深度拆解记录。
- **Execution Plan**: 一个无向无环图 (DAG) 结构的执行线路图。

---
> [!IMPORTANT]
> **深层模仿准则**: 严禁生成“研究一下”、“思考如何实现”等虚假任务。每个任务必须以动词开头，且产出物理文件或状态改变。
