---
status: approved
owner: lead
updated: 2026-12-31
adr: ADR-0017
---

# ADR-0017: Q12 `userSequence` 由 Ledger Apply 生成

## Context

ADR-0009 已确认用户串行、用户间并行、不额外引入跨币对全局 Sequencer。Q12 进一步问同一用户
跨币对事件的全局顺序与 `userSequence` 生成位置。2026-12-31 架构决策记录明确：

- 同一用户的资金、订单、仓位和风险状态由所属 Ledger Raft Group 串行 Apply；
- `userSequence` 由 Ledger StateMachine 在 Apply 时生成；
- Ledger 能保证同一用户进入同一 Ledger Group 后的 Apply 顺序，但不等于多个 Kafka Topic 的
  上游事件天然具有全局发生顺序。

## Options

- **方案 A（采用）**：`userSequence` 只由 Ledger Apply 生成；同一用户状态同 Ledger Group；
  跨 Topic 业务先后用业务屏障/批次/cutoff 定义。
- **方案 B（不采用）**：由 OMS/Matching/MySQL Projector 各自生成或比较顺序。

## Decision

1. 同一用户的可用余额、冻结、订单生命周期、仓位/版本、保证金预留/释放、Cross 风险状态、
   用户级幂等记录和 `userSequence` 由同一 Ledger Raft Group 串行 Apply；
2. `userSequence` 只由 Ledger StateMachine 在 Apply 时生成；不由 OMS、Matching 或 MySQL
   Projector 各自生成；它代表 Ledger 对该用户状态变更的权威应用顺序；
3. 所有会修改用户权威状态的事件最终路由到用户对应 Ledger Group；用 eventId、tradeId、
   orderVersion、positionVersion、symbolSequence 等做幂等/版本校验/过期事件识别；
4. 不同 Topic/Partition 的事件不能仅凭 Kafka Offset 推导全局业务先后；若业务要求严格先于/
   后于（如资金费结算截止点与成交的边界），必须设计业务屏障、结算批次或明确 cutoff；
5. 跨 Ledger Group 的业务不得假设天然全局原子顺序；使用 Saga/协调状态/幂等补偿；
6. 与 ADR-0014 的 `ledger.user-command` 入口命令流、ADR-0015 的 Matching Gateway 输入顺序
   分开：`userSequence` 只用于 Ledger 用户状态，不用于跨用户/跨 symbol 比较。

**未冻结**：跨 Topic 事件（资金费/强平/成交等）的业务优先级、屏障和版本校验协议需逐项定义
（Q12 剩余项）。

## Consequences

- Ledger 是 userSequence 唯一生成方；Matching/OMS 不得自行生成可比较的用户序号；
- 需要定义不同业务事件进入 Ledger 的屏障/cutoff/批次规则；
- 需要监控用户级连续水位/事件 gap；
- 与 ADR-0009 一致：用户串行、用户间并行，不额外引入跨币对全局 Sequencer；
- 需要更新 accounts/settlement、ledger、risk、open questions 与测试。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §1、§6、§11.4、§12、§14。
- 用户更新：2026-12-31。
- 相关：ADR-0009、ADR-0014、ADR-0015。
