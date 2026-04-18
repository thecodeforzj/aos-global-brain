# 💠 AOS Module: Harness_Base
## 作用：定义指令执行的物理环境与前提条件

### [PREREQUISITES]
1. **Connectivity**: GitHub Token & ClickUp Token 必须处于活动状态。
2. **Structure**: 根目录必须存在 `app/` 和 `flow/` 文件夹。
3. **Governance**: 必须存在 `flow/02/ADRs/0001` 以确立架构基准。

### [RESOURCES]
- **Storage**: 基于本地文件的索引。
- **Tools**: 使用 `run_command`, `write_to_file`, `replace_file_content`。
