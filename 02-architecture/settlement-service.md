---
status: draft
owner: TBD
updated: 2026-12-27
---

# 用户分片结算服务（Settlement Service）

> 本页整理架构基线 V1.1 的结算服务扩展、Trade Fan-out、用户内串行、MySQL 分片与故障恢复。
> 账户/仓位字段和用户级事务规则见
> [`../01-domain/accounts-and-settlement.md`](../01-domain/accounts-and-settlement.md)。
> MySQL 物理分层与虚拟分片见 [data-architecture.md](data-architecture.md)。

## 1. 已确认的扩展方式（§9.1）

- Settlement Service 部署多个实例；
- Kafka `contract-settlement` 按 `userId` 作为 message key；
- 同一用户所有币对的结算事件进入同一个 Partition；
- 同一用户串行处理，不同用户并行；
- 用户账户、Position、全仓保证金池必须位于同一个 DB Shard；
- 用户级本地 MySQL 事务，不做买卖双方跨分片分布式事务。

## 2. 为什么按 userId（§9.2）

全仓模式下，同一用户的 BTC、ETH 等不同币对仓位共享一个 Cross Margin Pool。如果按 symbol
分片：BTC 结算线程和 ETH 结算线程可能同时更新同一用户账户，并发争抢可用余额、更新共享
全仓权益，可能产生账户覆盖、保证金超用或风险快照不一致。

按 userId 分片可把该用户的账户、仓位和全仓池放到同一个 DB shard，并在用户内串行更新。

## 3. Trade Fan-out（§9.3）

```text
Trade T
  |
  +--> UserSettlementEvent (makerUserId)
  |
  +--> UserSettlementEvent (takerUserId)
```

一笔 Trade 拆成两条 UserSettlementEvent：

```text
tradeId=T100
  |
  +-- settlementId=T100:USER_A
  |
  +-- settlementId=T100:USER_B
```

幂等键建议：`tradeId + userId + settlementType`，或全局唯一 `settlementEventId`。
同一 Trade 的买卖双方各自事务独立，可能出现 User A DONE、User B PROCESSING/FAILED_RETRY；
通过 Kafka 重试、DB 幂等和对账最终完成，不使用跨用户分布式事务。

## 4. 用户内顺序与失败阻塞（§9.4）

- 按 userId 做 Kafka key 只能保证同一 Partition 中的消息顺序，不能自动解决多个撮合 Group
  的跨币对全局顺序；
- 币对内顺序使用 `symbolSequence`；
- 用户结算顺序由用户级结算入口分配 `userSettlementSeq` 或由统一 fan-out 服务按约定顺序排队；
- 不得把 `userSettlementSeq` 误认为撮合真实的跨币对全局时间顺序；
- 不能跳过用户前一条未完成事件推进用户水位；
- V1 可先采用用户级串行队列 + DB 行锁/乐观版本 + 幂等保证正确性；热点用户吞吐后续优化，
  不要先拆散同一用户并发写共享账户。

> **2026-12-27 用户决议 Q12**（[ADR-0009](../03-decisions/ADR-0009-user-settlement-order.md)）：
> 按用户串行、用户间并行，不额外引入跨币对全局 Sequencer/全局排序。同一 userId 的所有币对
> 资金事件进入同一 userId Partition/用户级队列，按进入用户结算入口的顺序串行；用户之间并行。
> V1 继续采用用户级串行队列 + DB 行锁/乐观版本 + 幂等。`userSettlementSeq` 不再是必须的
> 全局排序字段；如实现需要用于幂等/水位，可另行设计。
>
> 评审 P0-5 的顺序部分关闭；用户库写权限（OMS/订单结果/风控/强平谁写，Q21）仍 open。

## 5. 用户 DB 分片路由（§9.5、§21.2）

- 固定路由函数示例：`shardId = hash(userId) % shardCount`；
- 扩容建议采用逻辑虚拟分片/一致性路由表，不要直接修改取模数量后让用户无迁移地落到新库；
- 同一用户的 `contract_account`、`contract_position`、`cross_margin_account`、
  `margin_reservation`、`account_ledger`、`position_ledger`、`trade_settlement_record`、
  `user_order_counter` 必须同分片；
- 物理扩容时迁移一部分虚拟分片，不改变用户逻辑 shard ID；
- 订单主表如需按 orderId 全局查询，可采用 user shard 主存 + 全局查询索引/检索服务，
  不应为了全局检索破坏资金事务边界。

## 6. 本地事务与至少一次

用户级事务序列见架构基线 §14.3，摘录于
[`../01-domain/accounts-and-settlement.md`](../01-domain/accounts-and-settlement.md) 第 8 节。

- 一笔 Trade 对用户 A、B 是两次独立事务；
- 同一用户的多条事件可在一个用户批次内逐笔计算、最后批量写入部分汇总状态，但每笔成交的
  Ledger、Position Ledger、SettlementRecord 和审计事实必须保留；
- 不允许跳过失败事件推进用户连续水位；
- 批处理必须维持用户内正确顺序；
- 更新账户/Position 必须使用行锁或版本控制，不能仅依赖 Kafka Partition 分配；
- DB 事务提交后才提交 Kafka Offset。

## 7. 故障恢复（§15.4、§30.2）

- DB 事务提交前崩溃：事务回滚，Kafka 重试；
- DB 事务提交后、Offset 提交前崩溃：Kafka 重投，唯一幂等记录识别已结算；
- 不能只在 JVM 内存中保存结算完成状态；
- 买卖双方一边成功、一边失败通过重试、幂等和对账最终收敛；
- 详细步骤见
  [`../06-runbooks/settlement-crash-recovery.md`](../06-runbooks/settlement-crash-recovery.md)。

## 8. MySQL 主从切换（§15.5）

用户已选择 MySQL 半同步复制方向。半同步不等于严格 RPO=0。故障切换需要：

- GTID 集合核对；
- 确认新主包含应保留事务；
- 旧主隔离，防止双主写入；
- 使用 Epoch/Fencing 或等效机制阻止旧主继续接收写入；
- 应用连接切换和连接池恢复；
- 对 Outbox、Ledger、SettlementRecord 和账户余额做一致性检查。

详见 [`../06-runbooks/mysql-failover.md`](../06-runbooks/mysql-failover.md)。

## 9. 评审的 P0/P1 缺口

- P0-5：顺序部分已由 ADR-0009 决议（用户串行、用户间并行，不额外全局排序）；用户库写权限
  仍 open；
- P0-7：缺少复式记账和全局资金守恒；
- P0-8：缺少舍入规则；
- P0-10：MySQL 逻辑分片、物理库数、连接池、主从切换 RPO、多 AZ/DR 未核算；
- P1：OMS 订单结果、结算、风控、强平可能并发写同一用户库；要么统一成单一写者（推荐
  按 userId 的用户事件流），要么严格定义锁顺序、版本校验和重试；
- P1：半同步复制 RPO 的诚实说明、GTID、旧主隔离；虚拟分片迁移、双写/停写/校验；
- P1：账户/仓位/ledger/outbox 事务大小、索引、归档；连接池预算、热点用户。

## 10. 待决策

- 用户级串行队列的实现与热点用户处理（顺序边界已由 ADR-0009 决议）；
- OMS、订单结果、结算、风控、强平对同一用户库的写权限与锁顺序（Q21）；
- MySQL 分片数量、物理库数、连接池预算、扩容迁移；
- 半同步复制的 RTO/RPO 与多 AZ/DR；
- 复式记账、舍入规则与用户级事务的集成；
- 热点用户/热点 DB shard 的处理。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §9、§14、§15.4–§15.5、§21.2–§21.3、§29.1、§30.2–§30.3。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-5、P0-7、P0-8、P0-10、P1、§四。
- 用户决议：2026-12-27（Q12，ADR-0009）。
