---
status: draft
owner: TBD
updated: 2026-12-31
---

# 05 · 工程规范

> **V2 架构（2026-12-31 同步，待冻结）**：Ledger/Matching 确定性、MySQL Projector、TDengine、
> NATS、WebSocket 的测试与可观测性要求已并入本目录。

## 文档索引

| 文档 | 内容 | 状态 |
|---|---|---|
| [determinism-and-precision.md](determinism-and-precision.md) | 确定性状态机、事件 ID、BigDecimal、舍入、稳定排序 | draft |
| [testing-and-acceptance.md](testing-and-acceptance.md) | 单元/回放/故障注入/对账/压测与验收门槛 | draft |
| [observability.md](observability.md) | 监控指标、资金对账、全链路追踪、告警 | draft |

## 通用规范

- **代码风格 / 静态检查**：TBD；
- **测试**：单元测试 + 状态机回放测试 + 故障注入 + 对账测试；关键路径要求确定性可复现；
  详见 [testing-and-acceptance.md](testing-and-acceptance.md)；
- **性能**：所有性能结论必须给出硬件、场景、P50/P99，不允许只写「很快」；所有 TPS 必须经
  端到端压测验证；
- **安全**：密钥不落库不进仓；最小权限；输入校验；审计日志脱敏；私有频道必须鉴权/租户隔离；
- **文档**：每篇状态、owner、更新日期；变更同步 ADR；只有 approved 文档可用于开发；
- **发布**：灰度、回滚、变更分级（TBD）；
- **数值/事件**：BigDecimal、字符串序列化、配置版本、事件 ID 确定性；见
  [determinism-and-precision.md](determinism-and-precision.md)；
- **可观测性**：监控水位、lag、fsync、快照、leader 变更、资金不平、风险延迟；见
  [observability.md](observability.md)。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §6、§10、§14、§22、§25、§27、§29。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §6.4、§12.1、§18、§20.2、§26.3、§30.3、§30.4。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-8、P0-10、P1、§四、§五。
- 现有 Wiki：`05-standards/README.md` 历史草案。
