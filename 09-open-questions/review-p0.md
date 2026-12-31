---
status: draft
owner: TBD
updated: 2026-12-27
---

# 评审意见 V1 · P0 问题清单

> 评审结论（评审时目标为 500 币对；2026-12-31 目标已改为 256 币对，ADR-0014）：作为工程基线
> 很扎实，但还不能据此判断「能扛住 1 亿用户、500 币对的高并发高可用」；以下 P0 必须先补，
> 之后才能谈容量。**本页不裁决**，只整理问题、影响和评审建议。

## P0-1 下单和撤单分成两个 Kafka Topic，破坏同币对顺序

**状态：已关闭（2026-12-27 ADR-0008 合并方向；2026-12-31 由 ADR-0014 细化为
`ledger.user-command`）。**

- 源文档：§5.2 把 `contract-order` 与 `contract-order-cancel` 分开，只说明「需协调顺序」。
- 问题：Kafka 只能保证分区内有序，跨 Topic 无顺序；同一币对的下单/撤单可能被不同消费者以
  不同顺序处理；Raft 日志提案顺序取决于消费者调度。
- 影响：撤单先于下单可能找不到订单，随后下单成功；用户以为已撤。
- 评审建议：把 NEW / CANCEL / CANCEL_ALL / AMEND 合并到同一 `contract-order-command` 的
  同一 symbol 分区，用 `commandType` 区分；若分开，必须上游全局 sequencer。
- 相关：Q8；[conflicts.md](conflicts.md)。

## P0-2 Kafka Consumer 和 Raft Leader 的关系没定义

- 源文档：§5.4 定义 `matching-order-cg`，§6.6 说只有 Leader 确认。
- 问题：消费组把 partition 分给某台机器，但该机器的 Group 可能不是 Leader；Follower 消费
  会变成向 Follower 提议；三个副本都消费会重复提议；Leader 切换时 Kafka 分区分配不跟随。
- 评审建议：A. Leader-only 消费（onLeaderStart/onLeaderStop 与 Raft 生命周期绑定）；
  B. 统一 Matching Gateway 消费后转发给 Leader。推荐 A，但需补 offset 从 Business Apply Offset
  恢复、Apply 后提交、旧 Leader fencing、分区重分配不重复 apply。
- 相关：Q10；[matching-cluster.md](../02-architecture/matching-cluster.md)。

## P0-3 128 个 Partition 和 500 个 symbol 对不上

**状态：已关闭方向（2026-12-31，ADR-0014/ADR-0015）：目标改为 256 币对、256 Partition、
一币对一分区；采用 Matching Gateway。** 评审原 128 vs 500 的问题为历史；Gateway ACK/Offset/
fencing 仍待冻结（Q10 剩余）。

- 源文档：§5.3 建议订单入口 128 个 Partition；§21 目标 500 币对。
- 问题：一个 partition 会有多个 symbol；不同 symbol 可能属于不同 Raft Group/Leader；
  「只有 Leader 消费」在 partition 级别无法满足多个 symbol 的 Leader；Business Apply Offset 按
  `(topic, partition)` 维护，混合多个 Group 后恢复/提交归属变复杂。
- 评审建议：至少按 512/1024 分区规划，保证每个 symbol 可独占稳定分区；或一个 symbol 一个
  Topic；或明确一个 partition 只由一个 Matching Gateway 消费，再路由到各 symbol Leader。
- 相关：Q9；[conflicts.md](conflicts.md)。

## P0-4 撮合事件 Outbox 没有定义「与 Raft 状态原子绑定」

- 源文档：§6.3、§13.2 说不能只放 Leader 内存、需要可恢复发布机制，但没给方案。
- 问题：Apply 成功、事件未发布时 Leader 崩溃会丢事件；发布后水位没落盘，旧/新 Leader 各发一次
  会重复；Follower Apply 后也发会三份重复。
- 评审建议：事件作为状态机确定性输出，发布水位 `publishedRaftIndex` 进入 Snapshot，仅 Leader
  发布；或写入与 Raft 日志/Snapshot 可恢复关联的事件日志；下游用 tradeId/eventId 幂等；
  旧 Leader 发布带 epoch；补故障注入测试。
- 相关：Q11；[matching-cluster.md](../02-architecture/matching-cluster.md)。

## P0-5 跨币对用户结算顺序没有真正的「全局排序机制」

**状态：顺序部分已关闭（2026-12-27，ADR-0009：按用户串行、用户间并行，不额外引入跨币对
全局排序）。** 用户库写权限（Q21）仍未决。

- 源文档：§9.4 承认 `userSettlementSeq` 生成位置未定。
- 问题：多个 symbol Group 并发产生成交、Trade Fan-out 多实例时，同一用户不同币对的成交
  谁先到、谁先结算没有保证；全仓先后顺序会影响保证金占用、可用余额、风险判定；仅靠
  userId key 只能保证同一 partition 内顺序。
- 评审建议：引入用户级统一 Settlement Fan-out / Sequencer，按用户维度分配单调
  `userSettlementSeq`；同一用户所有资金事件同一 worker/shard 串行；明确「先到先处理」是否
  足够；明确 OMS、订单结果、风控、强平谁拥有用户库写权限。
- 相关：Q12、Q21；[accounts-and-settlement.md](../01-domain/accounts-and-settlement.md)。

## P0-6 资金费率引擎缺失

**V2 进展：V2 §11.3 增加 Funding Rate Engine 架构与 FundingRateUpdated/FundingSettlementDue/
Ledger Funding Settlement；公式、周期、上下限、账务口径仍待确认。**

- 源文档：只有 §19.4 第 8 条把资金费率、周期、上下限、结算时点列为未决，没有设计。
- 问题：永续合约没有资金费率结算就不完整。
- 评审要求补：溢价指数/基差、利率项、公式、上下限、结算时点、预测资金费率；按用户分片
  批量结算，每个持仓计算 `fundingFee`，账户/仓位/Ledger 同事务；正负费率收付方向；与强平/
  风险快照/未实现盈亏一致；历史、异常跳变保护、极端行情上下限；幂等键、重试、补偿。
- 相关：Q4；[funding.md](../01-domain/funding.md)。

## P0-7 缺少复式记账和全局资金守恒

**V2 进展：V2 Ledger Entry/Account/复式账本设计与 `account_ledger_history` 的 debit/credit
字段部分回应；完整会计科目表、借贷方向、全局试算平衡与平台账户仍待确认。**

- 源文档：§10/§13 只有单边账户字段与 ledger 的 delta/balance_after，没有平台对手方账户、
  手续费收入、保险基金、已实现盈亏、资金费率池、返佣账户等。
- 问题：无法证明「所有用户余额 + 平台收入 + 保险基金 + 未结算项 = 总额守恒」；无法定位
  多扣/少扣；强平、ADL、保险基金、手续费、返佣的会计会散落各服务。
- 评审建议：每条业务事件生成借贷分录，全局按币种试算平衡；定义 clearing/closing 账户、
  手续费收入、资金费率收付、保险基金、已实现盈亏、平台对手盘、舍入残差账户；增加日终/
  实时试算平衡与对账，不平衡即告警、暂停相关业务。
- 相关：Q13；[ledger.md](../01-domain/ledger.md)。

## P0-8 舍入规则缺失

**V2 进展：V2 继续要求 decimal/fixed-point、禁止 double，但未给出舍入方向或残差账户；仍 open。**

- 源文档：使用 BigDecimal / `DECIMAL(36,18)`，但没有定义手续费、未实现/已实现盈亏、资金费、
  强平费、ADL 价格的舍入方向；没有定义合约乘数、数量步长、价格步长的中间精度；没有定义
  舍入差额进哪个账户。
- 评审建议：按业务类型确定 ROUND_UP / ROUND_DOWN / HALF_UP，统一工具类，设舍入残差账户；
  对每个公式写单测和边界用例。
- 相关：Q14；[determinism-and-precision.md](../05-standards/determinism-and-precision.md)。

## P0-9 强平/ADL/保险基金跨分片编排与会计不完整

**V2 进展：V2 将强平/ADL 执行统一到 Ledger；逐仓绑定 positionId、全仓用户级 Case、保险基金
独立平台账本与 transferId；精确账务/排名/社会化损失/强平参数仍待确认。**

- 源文档：§23/§24 状态机细，但缺：
  - 全仓 Case 跨多个 symbol 撮合 Group 的统一锁、撤单、减仓、结算和 fencing；
  - ADL 候选人在不同用户 shard，如何全局排名、并发执行、避免同一仓位重复 ADL；
  - 保险基金平台级账本与用户分片账本之间的资金划转，如何不重复、不丢失；
  - 保险基金不足时的剩余穿仓损失、社会化分摊、平台兜底政策；
  - 强平/ADL 执行价格、破产价格、清算费率；
  - 风险监控基于异步 Kafka 事件，Mark 更新到风险快照的延迟是否有 SLA。
- 相关：Q15、Q23；[margin-and-liquidation.md](../01-domain/margin-and-liquidation.md)。

## P0-10 高并发/高可用的容量与部署结论还没形成

**V2 进展：V2 增加 Ledger/TDengine/NATS/Projector 部署域与更多故障场景，但容量/RPO/RTO/
多 AZ/DR 仍待压测与演练；仍 open。**

- 源文档：§21.5 说 3 台逻辑可行，但生产建议至少 5 台或更多；没有给出：
  - 256 Group × 3 副本 = 768 逻辑 Node 的 CPU、堆、线程、fsync、RocksDB 内存核算
    （目标已从 500 改为 256，ADR-0014）；
  - 单机 Group 数上限、每 Group 的 WAL fsync、aggregate batch、Snapshot；
  - 每台机器 Leader 分布、故障切换后剩余容量、leader 选举风暴保护；
  - Kafka 256 symbols vs 256 partitions 一币对一分区（ADR-0014）、Broker 容量、retention；
  - MySQL 逻辑分片、物理库数、连接池、主从切换半同步的 RPO；
  - 多 AZ/多机房、Redis/Push/Flink 的 HA、RTO/RPO、灾备。
- 评审结论：现在只能称为「逻辑架构」，不能称为「已验证的高并发高可用系统」；必须先补
  负载模型、SLO、压测报告和故障演练。
- 相关：Q7、Q16；[capacity-and-slo.md](../00-charter/capacity-and-slo.md)、
  [deployment-and-ha.md](../02-architecture/deployment-and-ha.md)。

## 来源

- 评审意见 V1：`contract_architecture_review_v1.md` §一（P0-1 至 P0-10）。
- 架构基线 V1.1：对应章节见各条。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §3、§5、§6、§11、§14–§22、§27、§29（V2 进展）。
