---
status: deprecated
owner: TBD
updated: 2026-12-31
adr: ADR-0004
---

# ADR-0004: userId 分片结算与用户内串行

> **V2 状态：deprecated（2026-12-31）。** V2 将结算收敛到 Ledger：Trade Fanout/Router 将
> Posting 路由到用户 Ledger 分片，Ledger Apply 完成结算；用户内串行/用户间并行与同用户同
> Ledger Group 的原则保留（ADR-0009、ADR-0011）。本 ADR 的独立 Settlement Service 直写
> 用户 MySQL 的设计由 V2 取代，见 ADR-0010。

## Context

全仓模式下，同一用户的 BTC、ETH 等不同币对仓位共享 Cross Margin Pool。架构基线 §9.2
比较了按 symbol 分片与按 userId 分片：按 symbol 分片会出现两个币对结算线程同时更新同一用户
账户、争抢可用余额、更新共享全仓权益，可能产生账户覆盖、保证金超用或风险快照不一致。

## Options

- **方案 A（已确认）**：按 userId 分片；同一用户串行、不同用户并行；用户账户/仓位/全仓池
  在同一 DB Shard；买卖双方不做跨用户分布式事务。
- **方案 B（源文档否定）**：按 symbol 分片，同一用户跨币对并发写共享账户。

## Decision

采用方案 A：

1. Settlement Service 多实例；Kafka `contract-settlement` 以 userId 为 key；
2. 同一用户所有币对结算事件进入同一 Partition；同一用户串行、不同用户并行；
3. 一笔 Trade 拆成买卖双方两条 UserSettlementEvent，各自在所属用户 DB Shard 独立事务；
4. 幂等键使用 `tradeId + userId + settlementType` 或全局唯一 settlementEventId；
5. 用户账户、Position、Cross Pool、Reservation、Ledger、SettlementRecord 同分片；
6. 不使用跨用户分布式事务，允许一边已结算、另一边待重试，最终通过幂等重试和对账收敛。

**后续决议**：2026-12-27 已由 [ADR-0009](ADR-0009-user-settlement-order.md) 决定按用户串行、
用户间并行，不额外引入跨币对全局 Sequencer，Q12 关闭。用户库的单一写者/写权限（Q21）仍未决，
仍需明确 OMS/订单结果/风控/强平谁拥有写权限。

## Consequences

- 热点用户的吞吐可能受用户内串行限制，需通过实测优化，不能先拆散同一用户并发写共享账户；
- 用户级连续水位不能跳过失败/未完成事件；
- 需要设计用户级串行队列与用户库单一写者，避免 OMS、订单结果、结算、风控、强平并发写同一
  用户库；是否需要显式 `userSettlementSeq` 由实现决定（见 ADR-0009）；
- 需要定义逻辑虚拟分片与物理 DB 映射、迁移方案；
- 评审 P0-7/P0-8 的复式记账与舍入规则仍需补齐；
- 需要实现买卖双方不一致时的重试、幂等和对账。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §9、§14、§21.2、§19.1、「最终架构基线」已确认第 6–7 条。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-5、P0-7、P0-8、P1、§四。
