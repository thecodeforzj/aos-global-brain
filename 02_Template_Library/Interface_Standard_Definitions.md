# 💠 AOS Interface Standard: Contractual Engineering

## 1. 阶段对象契约 (Stage Object Contracts)

每个阶段产生的 `.md` 文件必须包含以下标准的 YAML 头部：

```yaml
---
aos_stage: "P1|P2|P3|P4"  # 必须
mission_id: "STR"         # 关联的 Mission ID
status: "DRAFT|FROZEN|STABLE"
inputs_referenced: []     # 显式引用的输入文件
outputs_produced: []      # 显式产出的下一阶段文件
---
```

## 2. 模块 I/O 标准
- **[INIT]**: 
  - Input: `USER_PROMPT`
  - Output: `Mission_Control.md` (Stage P0)
- **[FREEZE]**:
  - Input: `*_Decomp.md` (Stage P1)
  - Output: `*_Spec.md` (Stage P2) + `Acceptance_Criteria`
- **[EXEC]**:
  - Input: `*_Spec.md` (Stage P2)
  - Output: `app/*.py` (Stage P3) + `Unit_Tests`
- **[ITER]**:
  - Input: `DEBUG_Feedback.md` (From P3)
  - Output: `Re-Architecture_Decomp.md` (Back to P1)
