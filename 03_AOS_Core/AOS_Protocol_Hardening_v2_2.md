# ?? AOS 2.3: Industrial Integrity Protocol (稳定版)

## 一、 审计器有效性 (Negative Testing)
- **强制要求**：所有交付必须附带 [SABOTAGE] 测试记录。
- **目标**：证明审计系统具备对 1-cycle 偏移的捕捉能力。

## 二、 物理真理绝对独立性 (The Independence Wall)
- **哈希指纹绑定 (AOS 2.3+)**：
  - 生成结果（JSON）必须包含 manifest_hash 和 dsl_hash。
  - 审计器 **必须** 首先校验指纹，若与磁盘当前文件不符，审计自动失效。

## 三、 依赖链路前置审计 (Deep Payload Sanity)
- **逻辑熔断**：解析器（Parser）在求解前必须执行 DFS 环路检测。
- **资源预审**：若 DSL 指令密度超过物理带宽上限，禁止启动求解器，避免无效资源开销。

## 四、 硬件仿真边界承诺 (Physical Fidelity)
- **No-FIFO 强约束**：执行 [Ready == Pulse] 的零等待对齐。
- **重读策略**：所有物理数据生存期仅限 1 拍周期，严禁在无 FIFO 硬件上跨拍重用寄存器。

---
*Crystallized from Session e0317214. The truth is in the Hash.*
