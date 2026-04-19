# 💠 AOS Module: Workflow_AUDIT
## 指令：[AUDIT] <Spec_ID>
## 作用：对规格书进行自动化一致性检查（防止丢项）

### [PROCESS]
1. **Schema Check**: 
   - 检查 `Hardware_Manifest.json` 是否包含 `units`, `ports`, `latency`, `count` 等必填字段。
   - 检查 `input_ports` 与 `output_ports` 是否为空。
2. **Logic Check**:
   - 验证 Spec 中的 AC 指标是否能覆盖 `Mission_Control` 中的原始需求。
3. **Audit Tooling**:
   - 调用 `scripts/spec_sanity_check.py` 生成物理审计报告。

### [OUTPUT]
- **Audit Report**: 物理审计 PASS/FAIL 结论。
- **Action**: 若审计失败，强制回退至 `Workflow_ITER`。
