---
status: draft
owner: lead
updated: 2026-12-31
---

# 开发规范与约束 · 待拍板项

> 来源：开发规范与约束汇总 §10（29 项）。原汇总明确「原文为历史规范，部分已过时或互相
> 冲突」；本页只登记，不擅自裁决。部分已由后续 ADR/决议解决，见状态列。
> 与现有 Q1–Q33 编号分开，本节用 **S1–S29**。

| # | 事项 | 状态/说明 |
|---|---|---|
| S1 | 技术版本：JDK 1.8/MySQL 5/Redis 4/Spring 旧版本 vs JDK 25 LTS/JDK 21 LTS；框架版本 | open；新项目建议 JDK 25 LTS（可评估 JDK 21 LTS），技术版本 ADR 待定 |
| S2 | 分支模型：历史 master+test vs 当前 main/PR | open；见 [05-standards/branching.md](../05-standards/branching.md) |
| S3 | 应用前缀/命名 cryptoex vs kubiex/newex/coinmex | 方向：新项目 cryptoex；需 ADR/评审 |
| S4 | API 版本：URL 版本前缀 vs 资源版本进 URI | open；建议 API 版本放路径、资源版本用 ETag |
| S5 | 错误码各域都 1000–9999 会冲突 | open；需域唯一区间或分类方案 |
| S6 | H5/outer 前缀相同是否冲突 | open |
| S7 | 安全基线升级：6–8 位密码/SHA-512/RSA | open；建议现代密码哈希与 MFA |
| S8 | 原配置安全风险（明文密码/过宽 CSRF/鉴权白名单） | 禁止继承；需重新设计安全配置 |
| S9 | 环境隔离：dev/daily/stag/prod 共享资源 | open；建议强制隔离，staging 独立资源/脱敏数据/密钥 |
| S10 | BOSS 分页/旧 DataGridPager 类型 | open；建议只保留分页语义、新 DTO |
| S11 | 原规范内部仓库/地址/示例凭据 | 禁止复制到公开 Wiki；由运维提供安全配置 |
| S12 | 业务术语需永续化、去游戏语境 | 已建 [01-domain/glossary.md](../01-domain/glossary.md)，待评审 |
| S13 | 安全架构升级（五域/六防线/Security Control Plane/P0–P2） | open；待安全/架构评审 |
| S14 | 服务权限模型（mTLS/Service Account/DB/K8s RBAC/Secret Manager/HSM） | open；需权限矩阵 |
| S15 | 提币与钱包密钥（MPC/HSM/限额/多方审批/冷静期/白名单/应急冻结） | open；需产品/架构/合规拍板 |
| S16 | 安全 Agent 边界（分析/发现 vs 自动动作） | open；高风险动作人工审批；P2 起步 |
| S17 | 安全验收指标与三类演练 | open；需阈值/演练计划/授权测试范围 |
| S18 | 金融计算统一精度/舍入/口径 | open；见 [05-standards/financial-computing.md](../05-standards/financial-computing.md)、Q14 |
| S19 | 事件 Envelope/Schema 版本管理 | open；见 [05-standards/event-messaging.md](../05-standards/event-messaging.md) |
| S20 | 各业务命令幂等键规则 | open；见 [05-standards/idempotency-and-retry.md](../05-standards/idempotency-and-retry.md) |
| S21 | 订单/仓位/提币状态机 | open；见 [01-domain/trading-state-machines.md](../01-domain/trading-state-machines.md) |
| S22 | Ledger/MySQL/Redis 数据权威边界 | 方向已由 V2/ADR-0010/0011 确定；细则待冻结；见 [05-standards/data-consistency.md](../05-standards/data-consistency.md) |
| S23 | 分布式服务并发/背压规范 | open；见 [05-standards/concurrency.md](../05-standards/concurrency.md) |
| S24 | 测试覆盖与性能验收标准 | open；见 [05-standards/testing.md](../05-standards/testing.md) |
| S25 | CI/CD 与软件供应链安全 | open；见 [05-standards/ci-cd-security.md](../05-standards/ci-cd-security.md) |
| S26 | 256 币对/256 Partition 基线 | **已由 ADR-0014 确认（256 币对/256 分区/一币对一分区）**；原汇总称未确认 |
| S27 | 安全专题审批责任（钱包/密钥/提币） | open；需产品/安全/合规共同审批 |
| S28 | 中间件角色边界（Kafka/JRaft/TDengine/NATS）；NATS 不启用 JetStream | NATS 不启用 JetStream：**ADR-0019**；其余边界需 ADR |
| S29 | JDK 25 LTS 迁移验证 | open；依赖/构建/运行时/升级路径需验证 |

## 说明

- 原汇总 §10 的第 18–25 项（源文档内称 Q18–Q25）与本 Wiki 既有 Q18–Q25 编号冲突；本页改用
  S18–S25，避免混淆。
- 本篇只登记规范建议稿中的开放项；V2 §29 的开放项仍见
  [v2-open-items.md](v2-open-items.md)。
- 安全建议稿、工程规范升级建议稿均为 2026-12-31 建议稿，尚未评审；本页相关文件均 draft。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §9、§10、§11。
- 相关 ADR：ADR-0014、ADR-0019；其他待补。
