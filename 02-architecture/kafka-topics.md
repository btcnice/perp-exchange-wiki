---
status: approved
owner: TBD
updated: 2026-12-31
---

# Kafka Topic 与事件总线（V2 + 2026-12-31 决议）

> **2026-12-31 决议**：目标 **256 个币对**；256 个 Partition，一币对一分区（ADR-0014）。
> OMS→Ledger 统一 `ledger.user-command`（Key=userId）；Ledger→Matching 统一
> `ledger.matching-command`（Key=symbol）；Matching Gateway 路由到 symbol JRaft Group
> （ADR-0015）。Matching eventId/Outbox 原则见 ADR-0016；Q30 建议统一
> `matching.execution-event`，仍为建议（ADR-0018 draft）。Kafka 继续作为可重放业务事件总线；
> NATS 不取代 Kafka，也不成为资金权威。

## 1. Kafka 基础与路由

- 至少 3 个 Broker，副本因子建议 3，`min.insync.replicas=2`，生产者 `acks=all`；
- Consumer 关闭自动提交；Offset 只在对应 Raft/DB 条件满足后推进；
- 每个 symbol 固定映射一个独占 Partition（256 对 256），Key=`symbol`；
- 显式维护 `symbol -> partitionId` 路由配置与路由版本；OMS、Ledger Producer、Matching
  Gateway、消费者使用一致的映射；
- 新增/下线币对、Partition 扩容或迁移必须使用迁移屏障（停旧路由写入、排空旧 Partition、
  记录最后序号/Offset、切路由版本、从新路由继续），不能直接改 hash/分区数；
- Kafka 只保证单 Partition 内顺序，不保证跨 Topic 顺序；同一 symbol 的 Kafka 顺序不等于跨
  symbol 顺序；同一 user 的 Ledger 顺序不等于全系统全局顺序；
- 256 Partition 不是吞吐承诺；Broker/副本/Leader 布局与容量需压测。

## 2. Topic 逻辑清单（2026-12-31 建议）

| Topic | Producer → Consumer | Key | 主要内容 |
|---|---|---|---|
| `ledger.user-command` | OMS → Ledger | `userId` | 用户下单、撤单等入口命令；`NEW_ORDER`/`CANCEL_ORDER` |
| `ledger.user-result` | Ledger → OMS/Push | `userId` | 接受、拒绝、冻结结果、订单命令结果 |
| `ledger.matching-command` | Ledger → Matching Gateway | `symbol` | 下单、撤单、强平等撮合命令；`PLACE_ORDER`/`CANCEL_ORDER`/`LIQUIDATION_ORDER`/`REDUCE_ONLY_ORDER` |
| `matching.execution-event` | Matching → Ledger Fanout/Market | `symbol` | Trade、OrderLifecycle 统一有序事件（Q30 建议，ADR-0018 draft） |
| `matching.depth` | Matching → Market Data | `symbol` | 深度快照/增量；不进入 Ledger 结算 |
| `ledger.user-event` | Ledger → Projector/Risk/Push | `userId` | 账务、订单、仓位等用户状态事件 |
| `funding.settlement-command` | Funding → Ledger | `userId` | 资金费结算指令 |
| `liquidation.user-command` | Liquidator → Ledger | `userId` | 用户风险检查/强平流程命令 |
| `insurance.user-command` | Insurance/ADL Coordinator → Ledger | `userId` | 保险基金、ADL 等账务相关命令 |

说明：

1. `ledger.user-command` 是 OMS 进入 Ledger 的统一用户命令流，下单与撤单不再分 Topic；
2. `ledger.matching-command` 是 Ledger 发往 Matching 的统一撮合命令流，下单/撤单/强平不再分
   Topic；
3. `matching.execution-event` 是 Matching 发往下游的统一执行事实流（Q30 建议；最终 Topic
   决议待定）；Trade 与 OrderLifecycle 不应依赖跨 Topic 顺序；
4. `matching.depth` 只服务行情链路，不参与 Ledger 结算；
5. 资金费、强平、保险基金等 Topic 的具体合并方式可进一步评估，但所有会修改用户权威状态的
   指令最终必须按 userId 路由到对应 Ledger Group。

> V2 §19 的 `order.intent`/`order.cancel-intent`、`ledger.order-ready`/`ledger.cancel-ready`、
> `matching.trade`/`matching.order-lifecycle` 等名称/拆分已由本决议更新或建议合并，旧名称仅
> 作为历史参考。

## 3. 顺序约束（决议 §10）

| 顺序范围 | 保证机制 | 不应误认为 |
|---|---|---|
| OMS → Ledger，同一用户命令 | `ledger.user-command` 同 userId Partition；入口并发排序协议；Ledger 幂等/状态机校验 | 多生产者请求自然等于真实到达顺序 |
| Ledger 内，同一用户状态变更 | 同一 Ledger Raft Group Apply 顺序；Ledger 生成 `userSequence` | 不同用户之间存在全局顺序 |
| Ledger → Matching，同一 symbol | `ledger.matching-command` 同 symbol Partition；Outbox 有序 Publisher；Matching 幂等 | 不同 Ledger Group 的 userSequence 可直接比较 |
| Matching 内，同一 symbol 撮合 | 对应 symbol JRaft Group 的 Raft Log 顺序 | Kafka Offset 等于 Raft Applied Index |
| Matching → 下游，同一 symbol 执行事实 | `matching.execution-event` 同 symbol Partition + `symbolSequence`（Q30 建议） | 不同 Topic 之间有顺序 |
| Matching → Market 深度 | `matching.depth` 同 symbol Partition | Depth 是成交事实或账务事实 |
| Kafka → Raft | Gateway ACK 协议、Offset 提交时机、幂等重投 | Kafka Offset 提交即代表所有下游投影完成 |
| Raft → Kafka Outbox | 已提交日志可恢复、持久化 Outbox/游标、至少一次发布、eventId 去重 | Kafka Producer ACK 本身就完成了 Raft 侧持久化 |

## 4. Matching Gateway 与 ACK（Q10，ADR-0015）

- Kafka Consumer 不直接承担 JRaft Leader 角色；Matching Gateway 消费
  `ledger.matching-command`，按 symbol 路由到目标 JRaft Group，管理提交、确认、Offset；
- JRaft Leader 负责 Raft 提交和状态机 Apply；Follower 复制并 Apply；
- Rebalance/切换：Consumer generation/assignment epoch、处理租约或等价 fencing token；
  旧 Consumer 失去分区后不得继续推进 Offset；命令带 `commandId`，状态机幂等；
- **待冻结**：ACK 精确语义（Gateway 接收/Leader 接收/Raft committed/Apply/结果进入 Outbox
  哪一个阶段）、Offset 提交时机、租约/fencing 协议；不能笼统说「Raft 返回成功就提交 Offset」。

## 5. Matching Outbox 与 eventId（Q11，ADR-0016）

- Raft 已提交的撮合日志是撮合事实权威来源；Kafka 发布失败不能丢已提交成交；
- Matching 事件 `eventId = matchingGroupId + raftIndex + ordinal`；包含 symbol、
  symbolSequence、eventType、commandId、orderId/tradeId、raftTerm/raftIndex、schemaVersion；
- StateMachine Apply 确定性生成事件并写入可恢复 Outbox/事件日志，或可从 committed Raft Log
  确定性重建；
- Publisher 按 `raftIndex + ordinal` 发布，Kafka ACK 后推进持久化发布水位；崩溃恢复从水位继续；
- 至少一次 + eventId 幂等；不假设 exactly-once；
- **待冻结**：路线 A（StateMachine Outbox）还是 B（从 committed log 派生）、Snapshot 内容/
  日志裁剪/发布水位/故障注入协议。

## 6. Q30：`matching.execution-event`（建议，ADR-0018 draft）

建议将 Trade 与 OrderLifecycle 合并到 `matching.execution-event`（Key=symbol），使同一撮合
顺序的成交与订单生命周期处于同一有序流；`matching.depth` 独立。该建议尚未作为最终 Topic
决议，需在 Topic 设计评审中确认。

## 7. 256 分区与迁移

- 256 币对 = 256 Partition = 256 Matching Group（每 symbol 一个 Group）；不是吞吐承诺；
- 新增/下线币对、Partition 扩容/迁移必须有迁移屏障；旧/新路由不能同时写同一 symbol；
- 同一 symbol 的命令/事件进入固定 Partition，再进入对应 Raft Group；
- 同一 userId 的 Ledger 命令/资金事件按用户序列串行；
- Kafka 不是资金/撮合状态权威；
- 至少一次 + 业务幂等，不宣称端到端 exactly-once。

## 8. 待决策（仍 open；V2 冻结不自动关闭）

- 多 OMS 实例并发时的用户入口排序/序号协议（Q8 剩余）；
- Matching Gateway ACK 精确语义、Offset 提交、租约/fencing（Q10 剩余）；
- Outbox 路线 A/B、Snapshot/发布水位/恢复测试（Q11 剩余）；
- 多 Ledger Group 向同一 symbol 汇聚的发布顺序/重试/幂等（Q32 剩余）；
- Q30 `matching.execution-event` 最终 Topic 决议；
- `funding.settlement-command`、`liquidation.user-command`、`insurance.user-command` 等是否
  进一步合并/拆分；
- Broker/副本/Leader 布局、容量/retention、迁移屏障细节；


## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§10、§12、§14。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §2、§5、§8.3、§15、§19、§25、§26、§29。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1、P0-2、P0-3、P1、§四。
