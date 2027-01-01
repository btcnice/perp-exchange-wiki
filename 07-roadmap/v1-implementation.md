---
status: draft
owner: TBD
updated: 2027-01-01
---

# 架构基线 V1.1 · V1 实施顺序（历史）

> **V2 已取代本页的 MySQL 权威/OMS 冻结/独立 Settlement/Flink Kline 实施顺序**；保留为历史。
> 当前实施顺序见 [v2-implementation.md](v2-implementation.md)。
> V1 冻结需求基线（2027-01-01）另见 [01-domain/v1/README.md](../01-domain/v1/README.md)；
> 两者关系与差异需后续确认，本页不自动覆盖/被覆盖。
> 来源：架构基线 §20.1「推荐实施顺序」、§30.5「研发交付拆分建议」。
> 本页是源文档给出的实施顺序，不代表已经排期或承诺。里程碑草案见
> [README.md](README.md)。

## 1. 推荐实施顺序（源文档）

### 第一阶段：配置与账户基础

- Symbol Config；
- Risk Tier Config；
- Fee Config；
- User Symbol Config；
- Contract Account；
- Reservation；
- Account Ledger；
- Wallet Transfer 状态机。

### 第二阶段：OMS

- 下单 API 和订单模型；
- 参数、价格、数量、名义价值校验；
- Hedge Mode 开平仓语义；
- 全用户 200 笔订单计数；
- 保证金和手续费预留；
- MySQL Transactional Outbox；
- 撤单请求与撤单确认。

### 第三阶段：Kafka

- Broker 部署；
- Topic/Partition 规划；
- 稳定 symbol 路由；
- Producer 幂等与 ACK；
- Consumer 手动提交 Offset；
- Outbox Publisher 和重试机制。

### 第四阶段：JRaft 撮合

- Group Manager；
- 每币对独立 Group；
- Leader/Follower；
- 确定性 OrderBook StateMachine；
- eventId/source offset 幂等；
- Commit/Applied/Business Apply 水位；
- Snapshot 和恢复；
- 成交事件可靠发布。

### 第五阶段：用户分片结算

- userId 分片路由；
- Kafka userId key；
- Trade Fan-out；
- 用户内串行执行；
- 账户、Position、Cross Pool 本地事务；
- Account Ledger、Position Ledger；
- 幂等与连续水位；
- 买卖双方独立结算与对账。

### 第六阶段：风险与生产验证

- Mark Price；
- 风险档位；
- Cross/Isolated 风险计算；
- 强平决策与正常撮合链路；
- 故障切换、重放、对账；
- 端到端压测。

> 注意：评审意见 V1 要求在正式开发前先完成 P0 修正（下单/撤单命令流、Matching Consumer
> 与 Raft Leader 关系、撮合事件恢复发布、用户级结算排序、资金费率、复式记账、舍入规则、
> 正式风控参数、NFR/SLO/容量输入）。上面的实施顺序不能跳过这些前置项；见
> [review-remediation.md](review-remediation.md)。

## 2. 研发交付拆分建议（源文档）

按领域建立独立代码模块和清晰接口，**不要求一开始全部拆成独立微服务**：

```text
contract-platform/
  contract-api-gateway/
  contract-order-service/
  contract-account-service/
  contract-settlement-service/
  matching-gateway/
  matching-engine-jraft/
  matching-group-manager/
  market-data-adapter/
  market-price-engine/
  market-kline-flink/
  market-history-service/
  market-push-service/
  risk-monitor-service/
  liquidation-engine/
  insurance-fund-service/
  adl-engine/
  contract-config-service/
  common-event-schema/
  common-idempotency/
  common-observability/
```

源文档建议：先冻结事件 Schema、数据库归属、幂等键、版本字段、状态机和故障语义，再并行开发。
每个模块必须提供：接口契约、DDL migration、事件 Schema、单元测试、集成测试、故障注入测试、
监控指标和运维手册。

## 3. 测试与验收

测试清单见：
- [../05-standards/testing-and-acceptance.md](../05-standards/testing-and-acceptance.md)
- [../06-runbooks/fault-injection-drills.md](../06-runbooks/fault-injection-drills.md)

## 4. 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §20.1、§20.2、§30.5。
- 评审意见 V1：`contract_architecture_review_v1.md` §六。
