# 💠 AOS Protocol: Large-Project Iteration & Re-Boundary (V1.0)

## 1. 边界定义 (P1 Boundary Setting)
在 `flow/01` 执行 [DECOMP] 时，必须明确定义 **"Assumption & Constraints" (假设与约束)**。
- 凡是未明确定义的逻辑均为“不稳定区域”。
- 凡是超出约束范围的开发变更均为“越界变更”。

## 2. 边界违约感知 (P3 Sensing & Interrupt)
当开发（P3）过程中出现以下情况时，必须立即熔断（Stop-Loss）：
1. **拓扑溢出**：现有算法无法满足硬件物理布局（如 SMT Bank 冲突无法解）。
2. **复杂度炸弹**：单体函数 AC 项超过 7 项，或代码行数/逻辑嵌套过深。
3. **依赖循环**：发现 P1 拆解时未预见的模块间循环引用。

**动作**：在 `flow/01_Ideation_Threads/` 生成 `DEBUG_Arch_Feedback_[ID].md`，详细说明越界原因。

## 3. 架构级降落流 (The Descent Workflow)
当收到 `[ITER]` 指令且涉及越界变更时，执行以下步骤：
1. **Jump to P1 (Ideate)**: 挂起所有 P3 活跃任务。
2. **Re-Architecture**: 更新 `flow/01` 中的逻辑拓扑图。
3. **Task Atomic Update**: 
   - 标记旧任务为 `ABANDONED`（保留历史）。
   - 新增任务必须包含 `REF-ID` 指向造成此次重构的反馈文件。
4. **Resync P2 (Specs)**: 重新执行 `[FREEZE]`，更新受影响的 AC 标准。

## 4. 稳态标准 (Stabilization Criteria)
- 只有当 `01/Decomp`, `02/Spec` 和当前 `app/` 的代码结构匹配时，项目才被视为回到“稳态”。
