# 📜 AI Native 全球开发者操作规范 (Global SOP) v2.1

## 第一章：核心操作指令集 (Enhanced)
1. **[INIT]**: 初始化架构对齐 (必须包含 [SIGN-OFF: ARCH_OK])。
2. **[FREEZE]**: 锁死规格书 (必须包含 [SIGN-OFF: SPEC_OK])。
3. **[EXEC]**: 代码生产 (前置条件：验证 02 规格书的物理审计 PASS)。
4. **[VERIFY]**: 对照 [02] 验收标准 (AC) 审计实现。
5. **[SYNC]**: 物理同步看板状态 (最高优先级)。
6. **[RETRO]**: 流程复盘与 Skill 提取。

## 第二章：质量防线
- **AC 补全原则**：没有明确验收标准的任务，Agent 有权拒绝执行 [EXEC]。
- **评审闸门原则**：非经用户物理 [SIGN-OFF] 的流程步骤，严禁 Agent 自动越位。
- **中枢优先原则**：能用全局 Skill 解决的问题，绝不在项目本地手写代码。

## 第三章：全局看板 (Dashboard)
- 每次 `[DISTILL]` 后，Agent 必须提示用户是否需要更新 `Global_Brain` 的项目状态概览。
