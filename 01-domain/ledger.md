---
status: draft
owner: TBD
updated: 2026-12-27
---

# 账本、冻结与结算（Ledger）

> 本页整理架构基线 V1.1 的账本模型。**MySQL 是资金权威，Redis 只做缓存**。
> 源文档明确把复式记账、平台会计科目、舍入规则列为缺失项，评审意见 V1 将其列为 P0；
> 本页保留现状并列出缺口，不编造科目表或公式。

## 1. 目标

用不可变流水、幂等和本地事务保证资金事实可审计、可重试、可对账；
最终目标是用复式记账做到全局资金守恒（该目标尚未完成设计）。

## 2. 权威与边界（已确认）

架构基线 §1.3、§10.1、§14.4、「最终架构基线」：

- MySQL 是合约账户资金权威；不能同时让 Redis、撮合内存或 WAL 成为第二套资金权威；
- 钱包余额由独立 Wallet Service 管理；合约账户只维护
  `available_balance` / `frozen_balance`；
- 账户余额是当前状态；Ledger 是资金变化事实；
- 余额变更、Reservation、流水和 Outbox 应在同一 MySQL 本地事务中完成；
- 禁止业务服务直接通过 Mapper 绕过 Account/Settlement 服务修改余额。

> 旧 Wiki 草案中「DB 只做投影/查询」的表述与源文档的 MySQL 资金权威定位不一致，
> 本页按已确认的源文档更新；若未来要改为事件日志权威，需要新 ADR。

## 3. 现有账本/流水对象（源文档字段）

### 3.1 账户与仓位流水

`contract_account_ledger`（不可变资金流水）：

- `ledger_id`、`user_id`、`asset`、`business_type`、`business_id`；
- `delta_available`、`delta_frozen`；
- `balance_after_available`、`balance_after_frozen`；
- `event_id`、`created_at`。

`contract_position_ledger`（不可变仓位流水）：

- `ledger_id`、`user_id`、`symbol`、`position_side`、`trade_id`；
- `qty_delta`、`entry_price_before/after`、`realized_pnl`、`fee`、`funding_fee`；
- `event_id`、`created_at`。

### 3.2 Reservation

`contract_margin_reservation`：

- `reservation_id`、`user_id`、`symbol`、`position_side`、`margin_mode`、`order_id`；
- `reservation_type`：ORDER_MARGIN / POSITION_MARGIN / ORDER_FEE / WITHDRAWAL；
- `original_amount`、`remaining_amount`、`consumed_amount`、`released_amount`；
- `status`。

核心不变量：

```text
original_amount
= remaining_amount + consumed_amount + released_amount
```

### 3.3 结算记录

`trade_settlement_record`：

- `settlement_id`、`trade_id`、`user_id`、`symbol`、`settlement_type`；
- `status`、`source_event_id`、`config_version`；
- `created_at` / `completed_at`。

幂等唯一键建议：`(trade_id, user_id, settlement_type)`。

## 4. 结算本地事务与幂等

架构基线 §14.3 的用户级结算事务（摘要）：插入 `trade_settlement_record` 防重 → 锁定
`contract_account` → 锁定 `contract_position` → 锁定 `cross_margin_account`（如 Cross）→
计算仓位变化/已实现盈亏/手续费 → 更新账户 → 更新 Position → 写 `account_ledger` →
写 `position_ledger` → 写 settlement outbox → 推进用户业务连续水位 → COMMIT。

幂等键见 [accounts-and-settlement.md](accounts-and-settlement.md) 第 6.2 节。
至少一次语义：Kafka、Outbox 和消费者通常是至少一次投递；不要用「Kafka exactly once」
替代业务幂等设计（§14.2）。

## 5. 对账

架构基线 §18.5 要求至少建立：

- Account balance 与 Ledger 累计变更对账；
- Reservation 原始金额与剩余/消耗/释放金额对账；
- Position 与 Position Ledger 对账；
- Trade 与双方 SettlementRecord 对账；
- OMS 活动订单计数器与实际活动订单数对账；
- Cross Pool 占用与 Reservation/Position 汇总对账。

运行手册见 [`../06-runbooks/reconciliation.md`](../06-runbooks/reconciliation.md)。

## 6. P0 缺口：复式记账与全局资金守恒

评审意见 V1 P0-7 指出：源文档 §10/§13 只定义了单边账户字段和 `ledger` 的
`delta`/`balance_after`，缺少：

- 平台对手方账户；
- 手续费收入账户；
- 保险基金；
- 已实现盈亏；
- 资金费率池；
- 推荐返佣账户；
- 舍入残差账户。

因此无法证明「所有用户余额 + 平台收入 + 保险基金 + 未结算项 = 总额守恒」，
也无法定位多扣/少扣；强平、ADL、保险基金、手续费、返佣的会计处理会散落在各服务。

评审建议（**待拍板，不是已确认设计**）：

- 每条业务事件生成借贷分录，全局按币种试算平衡；
- 定义 clearing/closing 账户、手续费收入、资金费率收付、保险基金、已实现盈亏、
  平台对手盘、舍入残差账户；
- 增加日终/实时试算平衡与对账，不平衡即告警、暂停相关业务。

## 7. P0 缺口：舍入规则

架构基线使用 BigDecimal / `DECIMAL(36,18)`，但没有定义：

- 手续费、未实现盈亏、已实现盈亏、资金费、强平费、ADL 价格的舍入方向；
- 合约乘数、数量步长、价格步长的中间精度；
- 舍入差额进哪个账户。

评审建议（待拍板）：按业务类型确定 ROUND_UP / ROUND_DOWN / HALF_UP，统一工具类，
设舍入残差账户；对每个公式写单测和边界用例。

## 8. P1 缺口

评审意见 V1 P1 还指出：

- 幂等/去重状态清理：状态机里的 eventId 去重集合、`trade_settlement_record`、outbox 表
  会无限增长；必须定义保留窗口、快照后裁剪、按业务水位清理的规则；
- `cross_margin_account` 的冗余字段若与 `contract_account` / `reservation` 同时维护，
  必须有强不变量和事务保证，否则会变成第二份资金真相。

## 9. 数据保留

架构基线 §29.4 的建议（时长需合规/审计确认）：

| 数据 | 保留建议 |
|---|---|
| 当前账户/仓位 | 生命周期，权威热数据，按用户分片备份 |
| Account/Position Ledger | 按法规和审计要求长期保留；不可变事实，归档不能丢 |
| 订单/成交明细 | 按业务/法规长期保留；热冷分层 |
| Risk Snapshot | 近期和审计抽样/触发快照；触发清算快照必须留证据 |
| Liquidation/ADL Case | 长期审计保留 |
| WebSocket Session | 短 TTL，可重建 |

## 10. 不变量

- Reservation 金额守恒；
- 账户余额变更、Ledger、Reservation、Outbox 同事务；
- 同一业务事件/流水幂等键唯一；
- Ledger 只追加、不可篡改；
- 不跳过失败事件推进用户连续水位；
- 余额不可为负（除明确保证金规则外）；
- **目标**：全局复式记账守恒（尚未实现，见第 6 节）。

## 11. 验收（源文档测试清单摘录）

- Account Ledger 与余额对账；
- Reservation、Position、Cross Pool 和账户余额对账；
- 买卖双方一边成功、一边失败；
- 资金费、手续费、已实现盈亏；
- 重复事件、崩溃恢复的账本一致性；
- 账本与外部流水/链上数据的对账（如适用）。

## 12. 待决策

- 复式记账科目表与平台账户定义；
- 手续费、资金费、强平、ADL、保险基金、返佣的会计处理；
- 舍入规则与舍入残差账户；
- 幂等状态/Outbox/SettlementRecord 的清理与保留；
- 全局试算平衡与不平衡处置（告警/暂停范围）；
- 资金费率结算的账务处理（资金费率本身尚未设计）。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §1.3、§10.1、§13.3、§14、§18.5、§29.4、§30.3、「最终架构基线」。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-7、P0-8、P1、§二。
- 现有 Wiki：`01-domain/ledger.md` 历史草案。
