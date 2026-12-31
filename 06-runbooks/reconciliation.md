---
status: draft
owner: TBD
updated: 2026-12-31
---

# Runbook: 资金对账与差异处理（V2）

> 本页按 `templates/runbook.md` 编写。V2 中 Ledger 是资金/仓位权威，MySQL 是历史/投影；
> 对账至少包括 Ledger 内部、Ledger vs MySQL Projection、Matching vs Ledger、Ledger vs
> Wallet。源文档只给出对账项与原则，未给出阈值、差错补偿政策和停写范围。

## 症状

- Account balance 与 Ledger 累计变更不一致；
- Reservation 原始金额与剩余/消耗/释放金额不一致；
- Position 与 Position Ledger 不一致；
- Trade 与双方 SettlementRecord 不一致；
- 用户活动订单计数与实际活动订单数不一致；
- Cross Pool 占用与 Reservation/Position 汇总不一致；
- 撮合事件发布状态、Outbox 状态或 Kafka 水位异常。

## 影响

- 可能意味着多扣/少扣、重复成交/重复结算、仓位/保证金计算错误；
- 全仓用户可能共享错误权益，导致风险/强平误判；
- 评审 P0-7：缺少平台科目/复式记账，无法证明全局守恒，也无法快速定位差异；
- 若不暂停相关业务，差异可能扩大并影响更多账户。

## 止血

1. 确认差异范围、币种、用户、业务类型、时间窗口；
2. 暂停受影响账户/分片/业务的新写入或新命令（范围按差错处理政策决定）；
3. 保留相关事件、Ledger、Reservation、SettlementRecord、Outbox、Raft 日志证据；
4. 若涉及强平/ADL/保险基金，暂停相关自动动作并通知风险负责人；
5. 若涉及重复成交/重复结算，暂停下游发布/消费并核对幂等状态。

## 根因定位

- V2 §22.4 四类对账：Ledger 内部账务平衡；Ledger vs MySQL Projection；Matching vs Ledger；
  Ledger vs Wallet；
- 逐项核对 V1.1 §18.5 的六类对账（余额/Ledger、Reservation、Position、Trade/Settlement、
  OMS 订单计数、Cross Pool）；
- 检查幂等键/唯一键是否缺失或冲突；
- 检查账户/仓位/Ledger/Outbox 是否同事务；
- 检查 Trade Fan-out、买卖双方事务、用户水位/失败阻塞；
- 检查强平/ADL/保险基金跨分片资金流与会计；
- 检查舍入规则/残差账户是否存在；
- 检查 Kafka 重放、Outbox 重复发布、旧 Leader 发布等。

## 恢复步骤

1. 按业务事件回溯，定位差异起点和影响范围；
2. 依据权威数据（MySQL 资金事实、撮合已提交日志、Ledger）确定正确处理结果；
3. 按差错处理流程补偿/冲正（政策待定；不得绕过 Account/Settlement 服务）；
4. 若设计缺陷，先修复设计/文档，再补数据；
5. 恢复被暂停的业务，逐步放量；
6. 记录差异、原因、处理、是否需用户通知。

## 验证

- 六类对账全部恢复一致；
- 复算关键用户余额/仓位/保证金；
- 重复消费/重放后仍一致；
- 无新增差异；
- 审计记录完整、可追溯到事件/版本；
- 若涉及穿仓/保险基金/ADL，资金流有凭证。

## 事后改进

- 明确对账频率、阈值、告警、自动停写范围；
- 补复式记账平台科目、试算平衡、舍入残差账户（评审 P0-7/P0-8）；
- 补对账测试、故障注入和差异复盘；
- 对账差异纳入 SLO/值班流程；
- 更新 runbook 与 `09-open-questions`。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §3.4、§6.3、§14、§15、§18、§22.4、§25、§29。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §13.3、§14.3、§18.5、§22、§23、§24、§29.4、§30.3。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-7、P0-8、P0-9、P1、§五。
