---
status: draft
owner: TBD
updated: 2026-12-27
---

# 系统总览与端到端数据流

> 本页整理架构基线 V1.1 的总链路、服务边界、核心原则与部署域。
> 组件细节分别见同目录的 [matching-cluster.md](matching-cluster.md)、
> [kafka-topics.md](kafka-topics.md)、[settlement-service.md](settlement-service.md)、
> [data-architecture.md](data-architecture.md)、
> [market-data-and-push.md](market-data-and-push.md)、
> [deployment-and-ha.md](deployment-and-ha.md)。

## 1. 总体链路（源文档）

架构基线 §1.2：

```text
Client
  |
  v
API Gateway / Auth
  |
  v
Contract Order Service (OMS)
  |  1. 参数/规则/仓位/风险/保证金校验
  |  2. MySQL 本地事务：冻结资金 + Reservation + Order + Outbox
  v
Outbox Publisher
  |
  | Kafka: contract-order
  v
Matching Gateway / Kafka Consumer
  |
  v
JRaft Multi-Raft Matching Cluster
  |  每个 symbol 对应一个 Raft Group（V1 推荐）
  |  Leader 执行确定性撮合，Follower 复制日志并 Apply
  v
Matching Event Outbox / Event Publisher
  |
  | Kafka: contract-trade / contract-order-result
  v
Contract Settlement Service
  |  按 userId 分区消费
  |  将一笔 Trade 拆成买方、卖方用户结算事件
  |  同一用户串行；不同用户并行
  v
User DB Shard (MySQL)
  |  本地事务：账户、仓位、Ledger、SettlementRecord、Outbox
  v
Risk Service / Position Query / Notification / Data Platform
```

### 1.1 关键语义（§1.2）

- OMS 数据库事务提交成功，才允许订单事件进入 Kafka；
- Kafka ACK 只表示 Broker 已确认消息，不代表撮合成功；
- 撮合成功以 JRaft 状态机成功 Apply 为准；
- 成交事件必须由撮合状态机确定后产生，并可靠发布；
- 结算成功以用户所在 DB 分片的本地事务提交为准；
- Kafka Offset 只能在对应业务事件连续、成功 Apply/结算后提交；
- 系统采用至少一次投递 + 业务幂等，不宣称端到端 exactly-once。

### 1.2 最终主链路（§最终架构结论）

```text
OMS
  -> MySQL Transaction（冻结 + Order + Reservation + Outbox）
  -> Kafka contract-order（key=symbol）
  -> Matching Consumer
  -> JRaft Group（每 symbol 一个 Group）
  -> StateMachine Apply（OrderBook + 幂等 + Business Apply Offset）
  -> Matching Event Outbox
  -> Kafka trade fact
  -> Trade Fan-out
  -> Kafka contract-settlement（key=userId）
  -> Settlement Worker（用户内串行）
  -> User DB Shard Transaction（Account + Position + Ledger + SettlementRecord）
```

三个顺序边界：

1. 订单撮合顺序：按 symbol 分区，进入对应 JRaft Group；
2. 用户资金结算顺序：按 userId 分区，同一用户串行；
3. 资金事实顺序：由用户 DB 分片内的 MySQL 事务、Ledger、幂等记录和业务水位保证。

## 2. 核心原则（§1.3）

1. **单一权威**：MySQL 是合约账户资金权威；不能同时让 Redis、撮合内存或 WAL 成为第二套资金权威。
2. **撮合确定性**：同一个 Raft Group 的所有副本，对同一日志必须得到相同状态。
3. **币对内有序**：同一 symbol 的订单进入固定 Kafka Partition，再进入对应 Raft Group。
4. **用户内串行**：共享账户、全仓保证金池和多个币对仓位由同一用户结算顺序保护。
5. **跨用户并行**：不同 userId 可以由不同 Settlement Worker/DB Shard 并行处理。
6. **业务事件可重放**：订单事件、成交事件、结算事件具备稳定 eventId、业务幂等键和来源位点。
7. **配置版本化**：订单和成交记录规则版本，防止规则修改后历史订单无法解释。
8. **性能数字必须压测**：设计目标、理论值和实际压测结果分开记录。

## 3. 服务职责与边界（§3）

| 服务 | 核心职责 | 不应该做的事 |
|---|---|---|
| API Gateway | 鉴权、限流、协议入口 | 修改账户资金 |
| Contract Order Service / OMS | 订单校验、冻结、订单记录、Outbox | 直接撮合、直接改仓位 |
| Config Service | Symbol/Risk/Fee 配置版本管理 | 在撮合中临时猜测规则 |
| Outbox Publisher | 可靠发布事务事件 | 把 Kafka ACK 当业务完成 |
| Matching Gateway | Kafka 消费、symbol 路由、Raft 提交 | 成为订单簿权威 |
| JRaft Matching Group | 确定性撮合、订单簿状态、撮合日志 | 直接改用户资金 MySQL |
| Matching Event Publisher | 发布撮合结果、成交事件 | 未经 Apply 就发布成交 |
| Contract Settlement Service | 按用户更新账户、仓位、Ledger | 直接决定强平、绕过撮合 |
| Risk Service | Mark Price 风险计算、预警、强平决策 | 直接修改 Position/Balance |
| Wallet Service | 钱包余额与链上资产管理 | 由合约服务维护钱包余额 |
| Query / Market Data | 查询、行情、WebSocket 推送 | 成为资金权威 |

## 4. 部署域（§30.1、§17.1）

源文档给出的逻辑部署域：

```text
[API / OMS]
  API Gateway -> Order Service -> User MySQL Shards -> OMS Outbox Publisher

[Kafka Platform]
  Order / Cancel / Trade Fact / Settlement / Market / Risk / Liquidation / ADL Topics

[Matching Platform]
  Matching Gateway -> JRaft Multi-Raft Nodes (500 Groups, 3 replicas/group)
  Per Group: WAL/Log + Snapshot + OrderBook StateMachine + Recoverable Event Outbox

[Settlement Platform]
  Trade Fanout -> UserId Settlement Router -> Settlement Workers -> User DB Shards

[Market Platform]
  External Adapters -> Index Engine -> Mark Engine
  Matching Trade Events -> Last Price / Orderbook Market Data
  Kafka -> Flink Kline Jobs -> Redis Cache + History Store + Push Events

[Risk & Liquidation Platform]
  Risk Monitor (incremental + periodic reconciliation)
  -> Liquidation Engine -> OMS/Matching -> Settlement
  -> Insurance Fund -> ADL Engine (if policy triggers)

[Push Platform]
  Kafka Market Events -> WebSocket Push Nodes -> Web/App Clients
```

> 评审意见 V1 P0-10 指出：目前只有逻辑架构，缺少 500 Group × 3 副本的部署容量核算、
> 多 AZ/DR、RTO/RPO 和压测/演练结果；不能据此声称已经满足 1 亿用户 / 500 币对容量。

## 5. 评审结论

评审意见 V1 §0：

- 逻辑架构方向正确，但有几个正确性缺口；
- 并发扩展有扩展思路，缺容量模型和压测证明；
- 高可用有 Raft/半同步思路，缺多 AZ/DR/SLO/演练落地；
- 金融正确性不完整：资金费率、复式记账、清算会计、舍入规则缺失；
- 产品完整度缺交易/合规/账户/API 功能。

> 「能抗高并发高可用」目前是设计意图，不是可证明结论。

## 6. 待决策

- 具体技术选型、部署形态、容量模型、多活方案；
- 服务拆分/合并部署边界；
- OMS、撮合、结算、风控对同一用户库的写权限与命令顺序；
- 多 AZ/DR、RTO/RPO；
- 哪些模块先做、哪些延后。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §1.2–§1.3、§2、§3、§17.1、§30.1、「最终架构结论」、「最终架构基线」。
- 评审意见 V1：`contract_architecture_review_v1.md` §0、§五。
