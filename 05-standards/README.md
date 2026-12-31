---
status: draft
owner: TBD
updated: 2026-12-31
---

# 05 · 工程规范

> **2026-12-31**：同步《开发规范与约束汇总》的工程规范/安全建议稿。原文为 2018 年历史体系
> 与 2026-12-31 建议稿，**新增规范先为 draft**；历史/重复稿（security/testing）标 deprecated；
> 旧配置/凭据/过时要求不得直接沿用。
> 原文中的示例凭据、明文密码、内部地址/secret 未复制进 Wiki。

## 文档索引

### 金融/事件/一致性（P0）

| 文档 | 内容 | 状态 |
|---|---|---|
| [financial-computing.md](financial-computing.md) | 禁用 float/double、精度/舍入、跨服务一致性 | draft |
| [event-messaging.md](event-messaging.md) | 事件 Envelope、版本、顺序、水位 | draft |
| [idempotency-and-retry.md](idempotency-and-retry.md) | 幂等键、超时≠失败、重试/死信 | draft |
| [data-consistency.md](data-consistency.md) | Ledger/MySQL/Redis/TDengine/NATS 权威边界 | draft |
| [determinism-and-precision.md](determinism-and-precision.md) | 确定性状态机、事件 ID、数值、排序 | draft |

### 工程质量

| 文档 | 内容 | 状态 |
|---|---|---|
| [concurrency.md](concurrency.md) | 线程/背压/并发边界 | draft |
| [testing.md](testing.md) | 六层测试、金融不变量（历史，当前见 testing-and-acceptance） | deprecated |
| [testing-and-acceptance.md](testing-and-acceptance.md) | 现有 V1/V2 测试/验收清单 | draft |
| [observability.md](observability.md) | 监控、审计、对账、P1-8 指标 | draft |
| [ci-cd-security.md](ci-cd-security.md) | CI/CD 门禁、发布、供应链 | draft |

### 安全

| 文档 | 内容 | 状态 |
|---|---|---|
| [security.md](security.md) | 应用安全历史基线 + 修订（历史） | deprecated |
| [exchange-security.md](exchange-security.md) | 五域/六防线/安全平面/提币/演练 | draft |
| [rest-api-security.md](rest-api-security.md) | 认证/授权/API Key/签名/幂等/限流 | draft |

### 开发流程/背景

| 文档 | 内容 | 状态 |
|---|---|---|
| [java-standards.md](java-standards.md) | 历史技术栈、cryptoex 命名、Maven/模块/环境 | draft |
| [branching.md](branching.md) | 历史 master+test vs 当前 main/PR | draft |
| [bug-process.md](bug-process.md) | 优先级/严重性/状态/处理意见 | draft |

> 去重决定（2026-12-31）：`security.md`、`testing.md` 标 deprecated（保留历史）；当前分别以
> `exchange-security.md`/`rest-api-security.md`、`testing-and-acceptance.md` 为准。

## 通用规范

- **代码风格 / 静态检查**：Alibaba Java Coding Guidelines + Alibaba/Checkstyle/SpotBugs/
  ArchUnit/Semgrep 等，具体工具由 ADR 定；
- **测试**：六层（Unit/Integration/Property/Fault Injection/Load/Security）；关键路径要求确定性
  可复现；见 [testing-and-acceptance.md](testing-and-acceptance.md)；
- **性能**：所有性能结论必须给出硬件、场景、P50/P99，不允许只写「很快」；所有 TPS 必须经
  端到端压测验证；
- **安全**：密钥不落库不进仓；最小权限；输入校验；审计日志脱敏；私有频道必须鉴权/租户隔离；
  见 [exchange-security.md](exchange-security.md)、[rest-api-security.md](rest-api-security.md)；
- **文档**：每篇状态、owner、更新日期；变更同步 ADR；只有 approved 文档可用于开发；
- **发布**：灰度、回滚、变更分级；见 [ci-cd-security.md](ci-cd-security.md)；
- **数值/事件**：BigDecimal/定点、字符串序列化、配置版本、事件 ID 确定性；见
  [financial-computing.md](financial-computing.md)、[event-messaging.md](event-messaging.md)；
- **可观测性**：监控水位、lag、fsync、快照、leader 变更、资金不平、风险延迟；见
  [observability.md](observability.md)。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §0–§11。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §6、§10、§14、§22、§25、§27、§29。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §6.4、§12.1、§18、§20.2、§26.3、§30.3、§30.4。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-8、P0-10、P1、§四、§五。
- 现有 Wiki：`05-standards/README.md` 历史草案。
