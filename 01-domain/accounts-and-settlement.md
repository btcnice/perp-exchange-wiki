---
status: draft
owner: TBD
updated: 2026-12-27
---

# 账户、用户分片与结算（Accounts & Settlement）

> 本页整理钱包/合约账户边界、账户与仓位模型、userId 分片、成交拆分和用户级本地事务。
> 复式记账、全局资金守恒、舍入规则的缺口见 [ledger.md](ledger.md)；
> 强平/ADL/保险基金见 [margin-and-liquidation.md](margin-and-liquidation.md)。

## 1. 目标

- 钱包余额由独立 Wallet Service 管理，Contract Service 只管理合约账户；
- 同一用户的账户、仓位、全仓池、Reservation、Ledger、结算记录位于同一 DB 分片，用户内串行；
- 不同用户可并行结算；买卖双方不使用跨用户分布式事务；
- 以至少一次投递 + 业务幂等，最终收敛。

## 2. 账户边界与钱包划转

架构基线 §10.1：

- 钱包余额由独立 Wallet Service 管理；
- Contract Service 只维护合约账户的 `available_balance`、`frozen_balance`；
- 不在合约账户表中重复维护 `wallet_balance`。

资金转入：

1. Wallet Service 执行钱包侧扣款/划转；
2. 发出带 `transferId` 的事件；
3. Contract Service 幂等增加合约 `available_balance`。

资金转出：

1. Contract Service 先把 available 转为 frozen，并创建转出请求/outbox；
2. Wallet Service 执行划转；
3. 成功后 Contract Service 结束冻结并标记成功；
4. 失败后释放冻结回 available；
5. 不能把一次 HTTP 请求成功直接视为跨服务划转完成。

`transfer_record` 建议状态（源文档 §13.3）：

```text
INIT -> FROZEN -> PROCESSING -> SUCCESS
                         \-> FAILED -> RELEASED
```

## 3. 合约账户与全仓池

### 3.1 合约账户（源文档字段）

`contract_account`：

- `user_id`、`margin_asset`；
- `available_balance`、`frozen_balance`；
- `version`；
- 唯一键建议 `(user_id, margin_asset)`。

源文档说明：`available_balance + frozen_balance` 是合约账户账面余额口径，不等于全仓权益。
权益还需要计入未实现盈亏等项目，并排除不属于 Cross Pool 的冻结用途。

### 3.2 全仓池（Cross Margin Account）

`cross_margin_account` 按 `(user_id, margin_asset)` 一条共享池记录，源文档字段：

- `cross_balance`；
- `order_margin_used`；
- `position_im_used`；
- `version`。

源文档明确：这是全仓资金池的**业务汇总/占用视图**，必须与总账户及 Reservation/Ledger
保持一致，**不允许它成为一份独立的第二权威账本**。

评审意见 V1 P1 进一步指出：`cross_balance` / `order_margin_used` / `position_im_used`
若与 `contract_account` / `reservation` 同时维护，必须有强不变量和事务保证；能推导的字段
尽量由 ledger 汇总或定期校验，避免变成第二份资金真相。

## 4. 仓位模型

架构基线 §10.3 的 Hedge Mode 唯一键：

```text
(user_id, symbol, position_side)
```

`contract_position` 关键字段：

- `user_id`、`symbol`、`position_side`（LONG / SHORT）、`margin_mode`（CROSS / ISOLATED）；
- `position_qty`、`entry_price`、`isolated_margin`、`leverage`；
- `realized_pnl`、`version`。

源文档说明：

- `isolated_margin` 只用于逐仓；
- Cross 仓位不应把共享池拆成每个 Position 独立保证金余额；
- `unrealized_pnl`、`liquidation_price` 可以作为缓存/派生数据，不是不可变成交事实；
- 全仓共享池由 `cross_margin_account` 管理。

评审意见 V1 P1 指出：当前唯一键是 `(user_id, symbol, position_side)`，但表中有
`margin_mode`；需明确同一用户同一 symbol/side 能否同时存在 Cross 和 Isolated。若不允许，
必须在业务规则和状态机里禁止切换冲突，而不是只靠唯一键。该点未决。

## 5. 逐仓与全仓资金归属

架构基线 §10.5：

- 逐仓：每个 Position 独立保证金；逐仓开仓时冻结/分配保证金到对应 Position；
  亏损、资金费、追加保证金、部分平仓都影响该 Position 的 isolated margin；
- 全仓：多币对仓位共享 Cross Pool；风险计算聚合 Cross 账户余额、Cross 未实现盈亏和
  各仓位维持保证金；订单保证金仍需预占，避免多个并发订单重复使用同一可用资金；
  不能把全仓 Position Margin 当成互相隔离的资金池。

## 6. 成交拆分与用户结算

### 6.1 一笔 Trade 拆成两条用户结算事件

架构基线 §9.3：

```text
tradeId=T100
  |
  +-- settlementId=T100:USER_A
  |
  +-- settlementId=T100:USER_B
```

幂等键建议：

- `tradeId + userId + settlementType`；
- 或全局唯一 `settlementEventId`。

同一 Trade 的买卖双方各自事务独立，可能出现 User A DONE、User B PROCESSING/FAILED_RETRY；
通过 Kafka 重试、DB 幂等和对账最终完成，不使用跨用户分布式事务。

### 6.2 幂等键（源文档 §14.1）

| 场景 | 幂等键 |
|---|---|
| OMS 创建订单 | `userId + clientOrderId` |
| Outbox 发布 | `eventId` |
| 撮合接收订单 | `eventId + source topic/partition/offset` |
| 撮合成交 | `tradeId` |
| 用户结算 | `tradeId + userId + settlementType` |
| 钱包划转 | `transferId` |
| 资金流水 | `businessId + ledgerType` |

源文档 §14.2：Kafka、Outbox 和消费者通常是至少一次投递；不要用「Kafka exactly once」
替代业务幂等设计。

### 6.3 用户内顺序

架构基线 §9.4：

- 按 userId 做 Kafka key 只能保证同一 Partition 中的消息顺序，不能自动解决多个撮合 Group
  的跨币对全局顺序问题；
- 币对内顺序使用 `symbolSequence`；
- 用户结算顺序由用户级结算入口分配 `userSettlementSeq` 或由统一 fan-out 服务按约定顺序排队；
- 不得把 `userSettlementSeq` 误认为撮合真实的跨币对全局时间顺序；
- DB 账户行锁/版本号用于防止并发覆盖；
- 风控计算使用一致的账户/仓位快照；
- 不能跳过用户前一条未完成事件推进用户水位。

**2026-12-27 用户决议 Q12**（[ADR-0009](../03-decisions/ADR-0009-user-settlement-order.md)）：
按用户串行、用户间并行，**不额外引入跨币对全局 Sequencer/全局排序**。同一 userId 的所有
币对资金事件进入同一 userId Partition/用户级队列，按进入用户结算入口的顺序串行执行；
用户之间并行。V1 继续采用用户级串行队列 + DB 行锁/乐观版本 + 幂等保证正确性；热点用户
吞吐后续通过实测优化，不要先拆散同一用户并发写共享账户（§9.4）。`userSettlementSeq` 不再
作为必须的全局排序字段；如实现需要用于幂等/水位，可另行设计，但不得当作撮合跨币对全局
时间顺序。

评审 P0-5 的「跨币对全局排序」部分按上述决议关闭；其中「OMS、订单结果、风控、强平谁拥有
同一用户库写权限」的问题（Q21）仍未决。

## 7. 用户 DB 分片

### 7.1 路由

架构基线 §9.5 建议固定路由函数：

```text
shardId = hash(userId) % shardCount
```

如果未来需要扩容，建议采用逻辑虚拟分片/一致性路由表，不要直接修改取模数量后让用户
无迁移地落到新库。

每个用户的以下数据必须同分片：

- `contract_account`；
- `contract_position`；
- `cross_margin_account`；
- `margin_reservation`；
- `account_ledger`；
- `position_ledger`；
- `trade_settlement_record`；
- `user_order_counter`（如该表与订单资金事务在同一用户库）。

### 7.2 逻辑虚拟分片（源文档建议）

架构基线 §21.2 建议把用户数据路由到固定数量的逻辑虚拟分片，再把虚拟分片映射到物理
MySQL 集群/库表；不要把 `hash(userId) % 当前物理库数量` 写死在业务代码里。示例：

- 建立 1,024 或 2,048 个逻辑 user shard ID；
- `virtualShard = hash(userId) % VIRTUAL_SHARD_COUNT`；
- 维护 `virtual_shard_mapping(virtual_shard_id -> db_cluster/db/schema/table_group, epoch)`；
- 物理扩容时迁移一部分虚拟分片，不改变用户逻辑 shard ID。

这是建议方案，不是已确认的最终分片数或迁移方案；§19.4 第 14 条和「必须在正式开发前确认」
第 11 条仍把分片数量、路由表、连接池预算和扩容迁移列为未决。

## 8. 用户级结算本地事务

架构基线 §14.3 示意：

```text
BEGIN
  1. INSERT trade_settlement_record（唯一键防重）
  2. 锁定 contract_account
  3. 锁定对应 contract_position
  4. 锁定 cross_margin_account（如 Cross）
  5. 按成交事件逐笔计算仓位变化、已实现盈亏、手续费
  6. 更新账户 available/frozen
  7. 更新 Position
  8. 写 account_ledger
  9. 写 position_ledger
 10. 写 settlement outbox
 11. 推进用户业务连续水位（若该事务负责该水位）
COMMIT
```

注意：

- 一笔 Trade 对用户 A、B 是两次独立事务；
- 同一用户的多条事件可在一个用户批次内逐笔计算、最后批量写入部分汇总状态，但每笔成交的
  Ledger、Position Ledger、SettlementRecord 和审计事实必须保留；
- 不允许跳过失败事件推进用户连续水位；
- 批处理必须维持用户内正确顺序；
- 更新账户/Position 必须使用行锁或版本控制，不能仅依赖 Kafka Partition 分配。

## 9. 失败恢复

- Settlement 崩溃：DB 事务提交前崩溃，事务回滚，Kafka 重试；DB 事务提交后、Offset 提交前
  崩溃，Kafka 重投，唯一幂等记录识别已结算；不能只在 JVM 内存中保存结算完成状态；
- 买卖双方一边成功、一边失败：通过重试、幂等和对账最终收敛；
- 更完整恢复步骤见
  [`../06-runbooks/settlement-crash-recovery.md`](../06-runbooks/settlement-crash-recovery.md)。

## 10. 不变量

- 合约账户只维护 `available_balance`、`frozen_balance`，不重复维护钱包余额；
- 全仓池是汇总/占用视图，不得成为第二资金权威；
- 同一用户串行、不同用户并行；
- 同一用户账户、仓位、全仓池、Reservation、Ledger、SettlementRecord 同分片；
- 不使用跨用户分布式事务；
- 幂等键唯一，重试不重复扣款/结算；
- 不跳过失败事件推进用户连续水位；
- 余额变更、Reservation、流水和 Outbox 在同一 MySQL 本地事务中完成。

## 11. 验收（源文档测试清单摘录）

- 同一 Trade 重复消费；
- 同用户多币对同时成交；
- 买卖双方一边成功、一边失败；
- DB 提交后 Kafka Offset 提交前宕机；
- 用户批次中间一条失败，不能跳过推进水位；
- 全仓多个仓位共享保证金；
- 逐仓追加保证金和部分平仓；
- 开仓、平仓、反手、部分成交；
- 资金费、手续费、已实现盈亏；
- Account Ledger 与余额对账；
- 同一 userId 跨 500 币对的事件顺序与 Cross Pool 竞争；
- 一个用户热点成交、多个用户高并发、DB shard 热点和连接池耗尽。

完整清单见 [`../05-standards/testing-and-acceptance.md`](../05-standards/testing-and-acceptance.md)。

## 12. 待决策

- 用户级串行队列的实现与热点用户处理（顺序边界已由 ADR-0009 决议）；
- OMS、订单结果、结算、风控、强平对同一用户库的写权限与单一写者方案；
- 同一用户同一 symbol/side 是否允许 Cross 与 Isolated 并存；
- 逻辑虚拟分片数量、物理映射、迁移方案；
- 复式记账、手续费/资金费/保险基金/返佣的账务处理；
- 舍入规则与残差账户；
- 用户 200 笔计数、幂等状态、Outbox 的清理与保留窗口。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §9、§10.1–§10.5、§13.3、§14、§15.4、§18.5、§21.2、§29.1、§30.3。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-5、P0-7、P0-8、P1、§四。
- 用户决议：2026-12-27（Q12，ADR-0009：用户串行、用户间并行，不额外引入全局排序）。
