---
status: draft
owner: TBD
updated: 2026-12-31
---

# Kafka Topic 与事件总线（V2）

> **V2 架构（2026-12-31 同步，待冻结）**：Kafka 继续作为可持久化、可重放的业务事件总线；
> NATS 不取代 Kafka，也不成为资金权威。V2 §19 给出了新的 Topic 列表。
> **注意**：V2 的 `order.intent` / `order.cancel-intent` 分 Topic 与 Q8 决议（合并命令流）冲突，
> 且 Ledger→Matching 的 `ledger.order-ready` / `ledger.cancel-ready` 也分属不同 Topic，
> 同 symbol 顺序如何保证仍需拍板。见 Q31/Q32。

## 1. Kafka 基础

V1.1 的生产建议继续适用（V2 未否定）：

- 至少 3 个 Broker，副本因子建议 3；
- `min.insync.replicas=2`，生产者 `acks=all`；
- 生产者启用幂等；若使用事务，明确事务语义边界；
- Consumer 关闭自动提交；
- 保留时间按重放、审计和容量规划确定；
- 监控 ISR、UnderReplicatedPartitions、请求延迟、磁盘、网络和 Consumer Lag；
- Kafka 不是撮合/资金状态的权威存储；Ledger 状态机与 Matching 状态机才是业务权威；
- 是否启用 Kafka 事务按链路定义；不能把 Kafka EOS 当成跨 Kafka/JRaft/Ledger/MySQL/NATS
  的端到端 exactly-once。

## 2. V2 Topic 规划（§19）

| Topic | Key | Producer | Consumer | 语义 |
|---|---|---|---|---|
| `order.intent` | userId | OMS | Ledger | 下单意图 |
| `order.cancel-intent` | userId | OMS | Ledger | 撤单意图 |
| `ledger.order-ready` | symbol | Ledger | Matching Gateway | 冻结完成，可撮合 |
| `ledger.order-rejected` | userId | Ledger | OMS/Push/Projector | Ledger 拒绝 |
| `ledger.cancel-ready` | symbol | Ledger | Matching | 撤单请求已登记 |
| `matching.trade` | symbol | Matching | Ledger Ingestor、Market | 成交事实 |
| `matching.order-lifecycle` | symbol | Matching | Ledger | 撮合订单终态/累计成交 |
| `matching.depth` | symbol | Matching | Market Data | 深度快照/增量 |
| `ledger.account-event` | userId | Ledger | Projector/Risk/Push | 账户变化 |
| `ledger.position-event` | userId | Ledger | Projector/Risk/Push | 仓位变化 |
| `ledger.order-event` | userId | Ledger | Projector/Push | 订单变化 |
| `ledger.settlement-event` | userId | Ledger | Projector/Coordinator | 结算完成 |
| `funding.settlement-due` | fundingPeriod/userId | Funding Engine | Ledger | 资金费结算指令 |
| `risk.liquidation-command` | userId | Liquidation | Ledger | 强平决策命令 |
| `ledger.liquidation-order-ready` | symbol | Ledger | Matching | 强平订单已批准 |
| `insurance.transfer` | caseId | Insurance/Ledger | Ledger | 保险资金转移 |
| `adl.execution-command` | userId | ADL | Ledger | ADL 指令 |

> 与 V1 的差异：V1 的 `contract-order` / `contract-order-cancel` / `contract-trade` /
> `contract-settlement` 等 Topic 名称在 V2 中调整为 `order.intent` / `order.cancel-intent` /
> `matching.trade` / `ledger.*`。最终命名需在契约中冻结。

## 3. 顺序约束（V2 §19.1）

- `order.intent` 按 userId 保证同用户顺序；Ledger 还需按用户序列检查；
- `ledger.order-ready` 按 symbol 路由，Matching 的同 symbol 顺序由固定分区映射和 Raft Group
  保证；
- `matching.trade` 原始顺序天然是 symbol 内顺序；Trade Fanout 再拆 user posting；
- 同一用户跨 symbol 的 Ledger 写入顺序由 Ledger Shard/userSequence 决定，不能依赖各 Matching
  Group 的先后时间；
- Consumer Offset 只能在对应 Apply/DB 事务成功后推进。

## 4. 与 Q8/Q9 决议的冲突

- **Q8（ADR-0008）**：用户要求下单/撤单合并为同一命令流。V2 §19 却使用 `order.intent` 与
  `order.cancel-intent` 两个 Topic；Ledger→Matching 也使用 `ledger.order-ready` 与
  `ledger.cancel-ready` 两个 Topic。该冲突登记为 **Q31**。
- **Q32**：如果 Ledger→Matching 保持两个 Topic，同一 symbol 的 OrderReady/CancelReady 跨 Topic
  顺序如何保证（上游 sequencer 或统一 Topic）需明确。
- **Q9**：2026-12-27 已决定订单入口 256 个 Partition。V2 的 `order.intent` key 是 userId，
  `ledger.order-ready` key 是 symbol；V2 没有重新给出 Partition 数。256 分区/多 symbol 共用
  分区的映射仍需与 Matching Gateway 方案一起确认（Q10/Q31/Q32）。
- 在 Q31/Q32 拍板前，本页不把 V2 Topic 划分当作最终契约。

## 5. Consumer Group 与 Offset

V2 未给出最终 Consumer Group 名称；按 V2 §4 的职责，至少需要：

- OMS → Ledger 的 `order.intent` / `order.cancel-intent` 消费；
- Ledger → Matching 的命令消费（Matching Gateway）；
- Matching → Ledger Trade Ingest；
- Matching OrderLifecycle → Ledger；
- Matching Depth → Market Data；
- Ledger Event → MySQL Projector / Risk / Push；
- Funding/Liquidation/ADL/Insurance 命令 → Ledger。

Consumer 必须关闭自动提交；Offset 只能在对应 Ledger Apply 或 MySQL 事务提交后推进。
V2 §25.2 强调：Kafka Offset、Raft Commit/Applied Index、Business Apply Offset、Ledger
userSequence、MySQL Projection Checkpoint 不是同一命名空间，不能互相赋值。

## 6. 水位与投影

Ledger 相关水位与 MySQL Projection Checkpoint 协议见
[ledger-cluster.md](ledger-cluster.md) 第 5、8 节。Matching 四水位见第 7 节。

## 7. 不变量

- 同一 symbol 的订单命令进入固定 Partition，再进入对应 Matching Raft Group；
- 同一 userId 的 Ledger 命令/资金事件按用户序列串行；
- Kafka 不是资金/撮合状态权威；
- Consumer 关闭自动提交，Offset 在 Apply/MySQL 事务提交后提交；
- 不跳过未完成 Offset 推进业务水位；
- Kafka 业务事实 Topic 的保留要覆盖 Ledger/MySQL/TDengine 的恢复窗口；
- 至少一次投递 + 业务幂等，不宣称端到端 exactly-once。

## 8. 待决策

- Q31：V2 是否撤销 Q8 合并命令流决定；
- Q32：Ledger→Matching 的 OrderReady/CancelReady 同 symbol 顺序；
- Q33：V2 是否冻结；
- Q10：Matching Gateway 消费/Offset/Fencing 细节（V2 采用方向）；
- Partition 数、Broker 规格、Retention、压测目标；
- Consumer Group 命名与分区映射；
- `matching.trade` 的 key 与 Trade Fanout；
- 头部币对隔离/独立 Topic/Partition 池；
- 幂等表留存与清理；
- Kafka 多 AZ/DR/容量。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §2、§5、§8.3、§15、§19、§25、§26、§29。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §5、§21.4（历史背景）。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1、P0-2、P0-3、P1、§四。
- 用户决议：2026-12-27（Q8/Q9，ADR-0008）。
