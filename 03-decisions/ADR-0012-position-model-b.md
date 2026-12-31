---
status: approved
owner: lead
updated: 2026-12-31
adr: ADR-0012
---

# ADR-0012: Position 多独立仓位模型（V2 已确认 B）

## Context

V1.1 的 `contract_position` 唯一键为 `(user_id, symbol, position_side)`，评审 P1 曾指出该键与
`margin_mode` 的关系不清，且同一用户同一 symbol/side 是否允许 Cross 与 Isolated 并存未定义。

V2 §14.3、§29.1 明确：**本版本采用多独立仓位模型（用户已确认 B）**。同一
`userId + symbol + positionSide` 下允许多条独立 Position，每条有独立 `positionId`；
`(userId, symbol, positionSide)` 仅作为分组/汇总维度，不是唯一键。

## Options

- **方案 A（V1.1）**：每个 `(userId, symbol, positionSide)` 至多一个 Position。
- **方案 B（已确认）**：同一分组维度下允许多条独立 Position，以 `positionId` 唯一标识。

## Decision

采用方案 B：

1. Position 定位键为 `(userId, symbol, positionSide, positionId)`；
   `(userId, symbol, positionSide)` 只用于分组查询/风险汇总；
2. 每个 positionId 独立维护数量、开仓均价、保证金、杠杆、已实现盈亏、资金费、费用、版本、
   流动性和风险状态；
3. 新开仓必须明确仓位创建策略：创建新 positionId，或显式指定追加到已有 positionId；
   不得在 Ledger 内隐式合并；
4. 平仓订单必须绑定目标 positionId，Ledger 按该仓位剩余可平数量做 reduce-only 校验；
   不能只凭 symbol/side 在多个仓位间猜测扣减；
5. `(userId, symbol, positionSide)` 的汇总数量、加权均价、总 UPnL、总 IM/MM 只用于展示和风险
   聚合，不替代各独立仓位的账务明细，汇总均价不得回写覆盖单仓 entryPrice；
6. Cross 下各 Position 仍独立记录数量与成本，风险计算使用用户级共享 Cross Pool；
   Isolated 下每个 positionId 独立隔离保证金；
7. positionId 生命周期内唯一且不可复用；完全平仓后归档历史，后续新开仓创建新 ID；
8. 部分平仓后剩余数量仍是同一 positionId 的活动仓位，不得被隐式合并或覆盖。

## Consequences

- MySQL 投影需区分活动/历史：`position_active_projection`、`position_history` 等；
- 强平 Case 必须绑定 positionId（逐仓）并按用户级 Cross 聚合（全仓）；
- 成交、订单、Reservation、风控、强平/ADL 指令都需携带 positionId；
- 需要定义新开仓默认策略、追加仓位的 API/事件字段、positionId 生成规则；
- ADR-0009 的用户串行、Cross Pool 同 Ledger Group 约束不变；
- 修复 V1.1 `contract_position` 唯一键与 margin_mode 的冲突（Q17）。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §14.3、§14.5、§14.6、§17、§29.1 第 3 条、§29.5 第 22 条。
- 相关：评审意见 V1 P1；ADR-0010、ADR-0011。
