---
status: approved
owner: TBD
updated: 2026-12-31
---

# 系统总览与端到端数据流（V2）

> **V2 + 2026-12-31 决议（V2 已冻结，ADR-0020）**：目标 256 币对/256 Partition 一币对一分区；Ledger 实时
> 状态机是唯一交易状态权威；OMS 只发 `ledger.user-command`，Ledger 校验并冻结后发
> `ledger.matching-command`，Matching Gateway 路由；成交可靠进入 Ledger 结算；MySQL 是历史/
> 查询投影；TDengine 是行情时序存储；NATS 是实时分发；Kafka 是可重放业务事件总线。
> 总体见 ADR-0010；已确认子项见 ADR-0011/0012/0013；2026-12-31 决议见 ADR-0014 至 ADR-0018。
> V2 已由 ADR-0020 冻结；V2 §29 的未决项仍 open，不能把未确认内容当作已批准参数。

## 1. V2 逻辑架构

V2 §2.1 的简化架构：

```text
Client / REST / WS
  -> API Gateway / Auth
  -> Order Service（发 ledger.user-command）
  -> Kafka: ledger.user-command
  -> Ledger Cluster（funds / holds / orders / positions / risk / WAL+Snapshot+Raft）
       ├── ledger.matching-command -> Kafka -> Matching Gateway -> JRaft Matching
       │        -> Trade / Depth / OrderLifecycle
       │             ├── Trade -> Ledger Trade Ingest / Apply
       │             └── Depth -> Market Data -> NATS
       ├── Ledger Events -> MySQL History Projector
       ├── Ledger Events -> Risk Monitor / Liquidation
       └── Ledger Events -> NATS private events（可选）
  -> NATS market/private -> WebSocket Push Nodes -> Clients

External Venue Adapters -> Index Engine -> Mark Engine -> NATS + TDengine + Risk
Matching Trade -> Market Trade Engine -> Kline Aggregator -> TDengine + NATS
Funding Engine -> FundingRate NATS + FundingSettlement Command -> Ledger
Risk Monitor -> Liquidation Engine -> Ledger Case/Lock -> Matching -> Trade -> Ledger
```

## 2. 关键主链路（V2 §2.2、§5.1）

```text
Client
  -> API Gateway
  -> Order Service（发 ledger.user-command）
  -> Kafka: ledger.user-command（Key=userId）
  -> Ledger: Validate + Reserve/Frozen + Create Ledger Order
  -> Ledger Apply Success
  -> Kafka: ledger.matching-command（Key=symbol）
  -> Matching Gateway
  -> JRaft Matching Group（每 symbol 一个 Group）
  -> Kafka: matching.execution-event（Trade/OrderLifecycle；Q30 建议，ADR-0018 draft）
             + matching.depth（仅行情）
  -> Ledger Fanout / Ingest Trade Event
  -> Ledger Apply Settlement
  -> Ledger Event Outbox
  -> Kafka: ledger.user-event（Key=userId）
  -> MySQL History Projector / Risk Monitor / Private Push
```

> 2026-12-31 决议更新：目标 256 币对、256 Partition、一币对一分区；OMS→Ledger 统一
> `ledger.user-command`，Ledger→Matching 统一 `ledger.matching-command`，Matching Gateway
> 路由到 symbol JRaft Group；Q30 `matching.execution-event` 仍为建议方案。

- OMS 发送的是**下单意图**，不是已授权撮合的订单；
- Ledger 做可用资金、订单参数、仓位方向、保证金、手续费预留和风险的最终校验；
- Ledger 成功 Apply 冻结后发 `ledger.matching-command`；
- Matching 只消费 Ledger 通过 `ledger.matching-command` 发来的已冻结命令；OMS 不直接向
  Matching 发送订单；
- Ledger 拒绝时发 `ORDER_REJECTED`，订单不会进入撮合。

## 3. 五条关键约束（V2 §30）

1. Ledger Apply 冻结成功之前，订单绝不能进入撮合；
2. Matching 只产生撮合事实，不直接修改用户资金和仓位；
3. Trade 必须可靠进入 Ledger；Ledger 才能决定成交后的账户和仓位变化；
4. MySQL 是历史/查询投影，TDengine 是行情时序存储，NATS 是实时分发；三者都不能替代 Ledger
   权威状态；
5. 爆仓订单也必须经过 Ledger 校验、Matching 成交和 Ledger 结算，不能由 Liquidation Service
   直接扣余额或改仓位。

## 4. 服务职责（V2 §4）

| 服务 | 核心职责 | 不负责 |
|---|---|---|
| API Gateway | 鉴权、限流、协议转换、请求 ID | 资金和仓位写入 |
| Order Service / OMS | 接收下单/撤单请求、基础参数校验、生成 `ledger.user-command`、幂等响应 | 最终资金冻结、仓位修改、直接撮合 |
| Ledger Service | 唯一交易状态权威；资金、冻结、订单、仓位、账本、结算、强平执行校验 | 订单簿撮合、行情 K 线 |
| Ledger Router | userId → virtual shard → Ledger group 路由 | 业务决策 |
| Ledger Projector | Ledger Event → MySQL 历史/查询投影 | 回写 Ledger |
| Matching Gateway | 消费 `ledger.matching-command`，按 symbol 路由 Raft Group | 资金冻结 |
| Matching Engine | 订单簿、价格时间优先撮合、订单生命周期、深度事件 | 资金/仓位结算 |
| Matching Event Publisher | 从可恢复事件日志发布 Trade/Depth/Lifecycle | 在状态机回调里调用外部服务 |
| Market Data Service | Trade/Depth 消费、Last、Ticker、深度组装、Kline 聚合 | 用户资金结算 |
| Index Price Engine | 多源指数采集、清洗、加权、健康状态 | 直接写仓位 |
| Mark Price Engine | Index + Fair Basis 计算 Mark | 直接触发无校验的强平 |
| Funding Engine | 资金费率计算、周期快照、资金费结算指令 | 自己直接改用户余额 |
| Risk Monitor | 风险快照、增量计算、全量校验、风险预警 | 直接改 Ledger 状态 |
| Liquidation Engine | Case、梯度减仓计划、强平命令生成 | 直接改仓位 |
| Insurance Fund | 平台保险基金账本和穿仓处理 | 用户账户普通结算 |
| ADL Engine | 候选人排名、版本校验、ADL 指令 | 直接改候选人仓位 |
| NATS | 行情/推送事件分发 | 资金事实持久化权威 |
| WebSocket Push | 连接、订阅、fan-out、背压、鉴权 | 直接访问撮合或 Ledger 内存 |
| TDengine | Tick、Kline、价格和资金费历史 | 交易账户权威 |
| MySQL | 历史、审计、查询投影、Case 记录 | 实时交易状态权威 |
| Redis | 可重建缓存、深度快照、推送控制面 | 资金/仓位权威 |

## 5. 数据权威边界（V2 §3）

| 数据 | 权威位置 | 持久化 | MySQL 是否可写回 |
|---|---|---|---|
| 用户合约资金、冻结、账本 | Ledger 状态机 | Ledger WAL/Raft Log + Snapshot | 否，只做投影/历史 |
| 当前订单状态 | Ledger | Ledger WAL/Raft Log + Snapshot | 否，只做查询投影 |
| 当前仓位/保证金 | Ledger | Ledger WAL/Raft Log + Snapshot | 否，只做查询投影 |
| 撮合订单簿 | Matching 状态机 | Matching Raft Log + Snapshot | 否 |
| 成交事实 | Matching committed event | Matching durable event outbox/log | MySQL 归档副本，不反向决定成交 |
| 历史订单/成交/账本 | MySQL History DB | MySQL | 可重建投影，不是实时权威 |
| K 线、价格 tick、资金费历史 | TDengine | TDengine WAL/replica/backup | 不适用 |
| 实时行情广播 | NATS | Core NATS，不启用 JetStream（ADR-0019）；不持久 | 不作为历史真相 |
| 低延迟缓存 | Redis | 可重建 | 否 |

MySQL 投影与 checkpoint 的详细协议见 [ledger-cluster.md](ledger-cluster.md) 与
[data-architecture.md](data-architecture.md)。

## 6. 部署域（V2 §26、§2.1）

```text
[API / OMS]
  API Gateway -> Order Service -> Kafka Order Bus
[Kafka Platform]
  ledger.user-command / ledger.matching-command / matching.execution-event(Q30 建议) /
  Settlement / Funding / Risk / Liquidation / ADL Topics
[Ledger Platform]
  Ledger Router -> Fixed Ledger JRaft Groups（Multi-Raft, WAL + Snapshot + Projection Checkpoint）
  Ledger Event Outbox -> Kafka / NATS private events
  Ledger Projector -> MySQL History
[Matching Platform]
  Matching Gateway -> JRaft Matching Nodes（每 symbol 一个 Group，3 副本）
  Matching durable event outbox -> Kafka
[Settlement / History]
  Trade Fanout/Router -> Ledger Trade Ingest -> Ledger Apply -> MySQL Projector
  Settlement Coordinator（双方完成/重试/对账）
[Market Platform]
  External Adapters -> Index Engine -> Mark Engine -> NATS + TDengine
  Matching Trade -> Market Trade Engine -> Kline Aggregator -> TDengine + NATS
  Market Data -> NATS -> WebSocket Push Nodes -> Clients
[Risk & Liquidation]
  Risk Monitor -> Liquidation Engine -> Ledger Case/Lock -> Matching -> Trade -> Ledger
  Insurance Fund / ADL Engine
[Storage]
  MySQL History/Query Projection; TDengine Market Time Series; Redis Cache; Kafka durable bus
```

## 7. V1.1 → V2 的主要变化

| 领域 | V1.1 | V2 |
|---|---|---|
| 资金/仓位权威 | MySQL 事务表 | Ledger 实时状态机 |
| 下单冻结 | OMS 本地 MySQL 事务冻结后发撮合 | OMS 发 `ledger.user-command`；Ledger 校验/冻结后发 `ledger.matching-command` |
| 订单管理 | OMS/Settlement/MySQL 分担 | Ledger 管理交易订单状态；OMS 管接入/请求/查询编排 |
| 成交处理 | Settlement 直接更新用户 DB | Matching Trade → Ledger Apply/Settlement |
| 历史数据 | MySQL 兼顾当前状态和历史 | MySQL 主要历史/投影 |
| K 线 | Flink → Redis + History Store | Market Data 聚合 → TDengine |
| 实时分发 | Kafka Consumer / WebSocket | NATS → WebSocket Push Nodes |
| 深度行情 | Matching → Kafka → Market/Push | Matching Depth Event → Market + NATS |
| 爆仓 | Risk/Liquidation + OMS/Matching/Settlement | 保留风险策略，执行统一进入 Ledger + Matching |

## 8. 当前状态

- V2 总体：**approved / 已冻结为下一阶段开发基线**（ADR-0010、ADR-0020）；
- 已明确确认：Ledger Multi-Raft 路线 A、MySQL Projection Checkpoint 进状态机/Snapshot、
  Position B、继续支持 Hedge + Cross/Isolated（ADR-0011/0012/0013）；
- 2026-12-31 决议：目标 256 币对/256 Partition 一币对一分区；`ledger.user-command`、
  `ledger.matching-command`、Matching Gateway、userSequence 由 Ledger 生成；Q30
  `matching.execution-event` 仍为建议（ADR-0014 至 ADR-0018）；
- V2 §29 的开放项见
  [../09-open-questions/v2-open-items.md](../09-open-questions/v2-open-items.md)；
- V1.1 的 ADR-0002/0003/0004/0006 已 deprecated；
- 评审意见 V1 的 P0：部分被 V2 回应，部分仍待拍板（资金费率、舍入、清算参数、容量验证等）。

## 9. 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§10、§12、§14。
- 开发规范与约束汇总：`开发规范与约束-汇总.md` §1.7、§10 第 28 条。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §1–§5、§9–§13、§19–§23、§25–§30。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §1–§3、§17、§30（历史背景）。
- 评审意见 V1：`contract_architecture_review_v1.md` §0、§一、§五、§六。
- 相关 ADR：ADR-0010、ADR-0011、ADR-0012、ADR-0013、ADR-0014、ADR-0015、ADR-0016、ADR-0017、ADR-0018、ADR-0019、ADR-0020。
