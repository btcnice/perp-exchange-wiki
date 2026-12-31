---
status: draft
owner: TBD
updated: 2026-12-31
---

# 幂等与重试规范（P0-3）

> 来源：开发规范与约束汇总 §8A P0-3（工程规范升级建议，2026-12-31，待评审）。
> 现有幂等键与 Outbox/Outbox 规则见 `04-contracts/event-schema.md`、
> `01-domain/accounts-and-settlement.md`。

## 1. 幂等依据

必须为业务操作定义幂等键：

| 操作 | 幂等依据（建议/现有） |
|---|---|
| 下单 | `clientOrderId` / `commandId` |
| 撤单 | `cancelCommandId` / `commandId` |
| 成交结算 | `fillId` / `eventId` / `tradeId + userId + postingRole` |
| 资金划转 | `transferId` |
| 资金费结算 | `fundingSettlementId`（+ userId + position） |
| 强平 | `liquidationCaseId + decisionId` / `caseId + sequenceNo` |
| 提币 | `withdrawalId` |
| Outbox 发布 | `eventId` |

## 2. 超时 ≠ 业务失败

- OMS 调用 Ledger 超时后，必须先通过原幂等键查询或安全重试，不能生成新 `commandId` 再提交；
- 未知结果必须可查询、可重试、可对账；
- 不能把超时当失败后盲目补偿。

## 3. 重试

- 最大次数/时间预算；
- 指数退避 + 随机抖动；
- 可重试/不可重试错误分类；
- 并发控制/去重；
- 超阈值告警与人工恢复；
- 死信/人工恢复流程；
- 重试不得突破业务顺序/幂等。

## 4. 验收

- 重复请求不重复冻结/扣款/成交/结算；
- 超时后查询/重试结果一致；
- 重试次数/预算/告警有效；
- 幂等记录持久化/清理；
- 与 Ledger/Projection/Outbox 幂等一致。

## 5. 待决策

- 各业务最终幂等键；
- 重试策略、预算、死信、人工恢复；
- 幂等记录持久化/保留/清理；
- 与 `eventId`/`commandId`/`userSequence` 的关系。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §8A P0-3、§10 第 20 条。
- 现有 Wiki：`04-contracts/event-schema.md`、`01-domain/accounts-and-settlement.md`。
