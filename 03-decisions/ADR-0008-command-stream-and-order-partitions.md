---
status: approved
owner: lead
updated: 2026-12-31
adr: ADR-0008
---

# ADR-0008: 下单/撤单合并命令流与订单入口 256 分区

> **V2 冲突提示（2026-12-31）**：V2 §19 使用 `order.intent` 与 `order.cancel-intent` 两个 Topic，
> 且在 Ledger→Matching 侧又有 `ledger.order-ready` 与 `ledger.cancel-ready` 两个 Topic。
> 这与本 ADR 的「下单/撤单合并同一命令流」不一致；V2 是否撤销本决定、以及 Ledger→Matching
> 如何保证同币对顺序，见 Q31/Q32，需用户拍板。本 ADR 暂保持 approved。

## Context

评审意见 V1 P0-1 指出：架构基线 §5.2 把下单与撤单拆成 `contract-order` 和
`contract-order-cancel` 两个 Topic，Kafka 跨 Topic 没有顺序，同一币对的撤单可能先于下单被
处理，破坏同币对命令顺序。

评审 P0-3 指出：架构基线 §5.3 建议订单入口预留 128 个 Partition，而 §21 目标是 500 个币对，
128 与 500 对不上。

2026-12-27 用户决定（原话）：

- Q8：下单和测单合并成同一命令流；
- Q9：分区设置 256 个。

> 「测单」按 Q8 的上下文理解为「撤单」。

## Options

- **方案 A（采用）**：把依赖顺序的订单命令合并到同一命令流/同一 symbol 分区，用命令类型区分；
  订单入口使用 256 个分区。
- **方案 B（不采用）**：继续把下单/撤单拆成两个 Topic，并依赖上游 sequencer 协调顺序。
- 其他分区数（128、512、1024 或每 symbol 独立路由）作为容量/隔离方案讨论过，本次采用 256。

## Decision

1. 下单、撤单、批量撤单、改单等依赖顺序的订单命令合并到**同一命令流**，同一 symbol 的命令进入
   同一 Partition，使用 `commandType` 区分命令类型；
2. 订单入口采用 **256 个 Partition**；
3. symbol → partition 使用稳定的预留映射（`symbol_partition_mapping`），不随意扩分区后继续使用
   简单 hash 路由；
4. 命令流 Topic 名称暂按评审建议使用 `contract-order-command`，最终名称在接口契约中确认。

> 256 个 Partition 小于 500 个币对，必然存在多个 symbol 共用同一 Partition 的情况。
> 因此评审 P0-2/Q10「Matching Consumer 与 Raft Leader 的关系」仍需继续拍板：要么证明一个
> Partition 只对应同一 Raft Group/Leader，要么采用统一的 Matching Gateway 消费后按 symbol
> 路由到对应 Raft Leader。Q10 不在本 ADR 的批准范围内。

## Consequences

- 同一 symbol 的下单/撤单/改单顺序由同一命令流、同一 Partition、同一 Raft 日志顺序保护；
- 需要定义 `commandType` 枚举、命令字段、幂等键和状态机迁移；
- 256 个 Partition 限制了同一 Consumer Group 的最大并行消费单元，并需要多 symbol 共用分区的
  路由与消费方案；
- 需要更新 Topic 契约（原 `contract-order` / `contract-order-cancel` 合并）、Consumer Group 和
  压测/容量模型；
- Q10（Consumer/Leader）、Q11（撮合事件 Outbox 原子恢复）仍为 open；
- 后续若调整分区数，必须评估 symbol 映射、历史顺序和迁移方案，不能直接改 hash 模数。

## 来源

- 用户决议：2026-12-27（Q8、Q9）。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-1、P0-2、P0-3、§六。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §5.2–§5.4、§21.4。
