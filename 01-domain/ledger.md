---
status: draft
owner: TBD
updated: 2026-12-31
---

# 账本、冻结与结算（Ledger）

> **V2 架构（2026-12-31 同步；V2 已冻结，ADR-0020）**：Ledger 实时状态机是唯一交易状态权威；
> MySQL 定位为历史记录/查询投影；Redis 只做可重建缓存。V1.1 的「MySQL 是资金权威」模型
> 已被 V2 取代，见 ADR-0010、ADR-0011。V2 已由 ADR-0020 冻结；本页因复式记账、舍入等
> 未确认项仍为 draft，开放项见 [09-open-questions](../09-open-questions/README.md)。

## 1. 目标与权威边界

V2 §1.3、§3：

- Ledger 管理资金余额、冻结/占用、Reservation、订单状态、仓位、保证金占用、资金费结算和
  账本流水；
- MySQL、Redis、TDengine、NATS 都不能成为第二套权威；
- MySQL 保存可查询、可审计的历史记录与投影；Projector 只消费 Ledger/Matching 事实，不得
  反向覆盖 Ledger 当前状态；
- Matching 只决定成交事实，不直接改用户资金/仓位；
- 成交后由 Ledger Apply 决定账户、仓位和订单变化；
- 事件至少一次 + 幂等，不承诺跨 Kafka、Raft、Ledger、MySQL、NATS 的端到端 exactly-once。

数据分层（V2 §3.1）见 [data-architecture.md](../02-architecture/data-architecture.md)。

## 2. Ledger 状态机对象

V2 §3.2：

- Account：合约账户、可用余额、各类冻结/占用；
- Reservation：订单保证金、手续费、提现/划转、强平等预留；
- Order：订单业务状态、累计成交、剩余数量、撤单状态、关联 Reservation；
- Position：LONG/SHORT 数量、开仓均价、已实现盈亏、逐仓保证金等；**按 positionId 多独立仓位**
  （ADR-0012）；
- Cross Margin Pool：用户级共享全仓资金池和风险聚合输入；
- Ledger Entry：不可变的复式/平衡账本分录；
- Funding State：资金费累计、结算水位和已处理周期；
- Liquidation State：Case 锁、fencing epoch、强平指令和执行状态；
- Idempotency：eventId、tradeId、orderId、settlementId、source offset 去重；
- Outbox：Apply 后待发布的业务事件。

Ledger 内存状态可作为实时执行模型，但必须能从 Raft 日志 + Snapshot 完整恢复；不能只依赖进程
内存，也不能把 MySQL 历史投影当成恢复时唯一来源。

## 3. 账户与占用模型

V2 §14.1 建议 Ledger 内部以账本账户表达：

- `wallet_available`（合约可用余额）；
- `order_margin_hold`；
- `order_fee_hold`；
- `isolated_position_margin`；
- `cross_pool_balance` / `cross_order_im_hold`（按统一会计模型定义）；
- `insurance/fee/revenue` 等平台账户（平台级 Ledger 或独立保险基金 Ledger）。

源文档强调：不要只靠 available/frozen 两个数字掩盖冻结用途；对外可汇总展示 available/frozen，
内部必须区分 reservation type。

## 4. Reservation / Hold 模型

V2 §6.6 按用途拆分：

- `ORDER_INITIAL_MARGIN`：开仓订单初始保证金；
- `ORDER_FEE`：手续费预留；
- `CLOSE_QTY_LOCK`：平仓数量锁，不是资金冻结；
- `POSITION_ISOLATED_MARGIN`：逐仓持仓保证金；
- `CROSS_POOL_ORDER_IM`：全仓订单保证金占用；
- `LIQUIDATION_HOLD`：强平相关预留/锁定。

每条资金类 Reservation 满足：

```text
originalAmount = remainingAmount + consumedAmount + releasedAmount
```

对平仓数量锁，使用 quantity 维度的 invariant，不混用 USDT 金额。

## 5. 复式账本与审计（V2 部分回应评审 P0-7）

V2 §14.2 建议每笔业务生成平衡的 Ledger Entries：

- 订单冻结：Available Liability ↓，Order Hold Liability ↑；
- 订单撤销释放：Order Hold ↓，Available ↑；
- 开仓成交：订单保证金预留转 Position IM 占用；手续费从预留扣减并转 Fee Revenue；
- 平仓成交：释放对应保证金，确认 Realized PnL，扣手续费；
- Funding：付款用户资金账户减少、收款用户/平台资金账户增加；总额差异按费率/舍入规则处理；
- 保险基金：保险金账户与清算损失账户之间转账。

V2 §21.4 的 `account_ledger_history` 已包含 `account_code`、`debit_amount`、`credit_amount`、
`business_type`、`business_id` 等字段；要求每个 transaction 的借贷/净额平衡约束。

**仍待确认**：

- 完整会计科目表（账户代码、平台收入/支出/对手方/保险基金/资金费池/返佣/残差等）；
- 各业务借贷方向与科目映射；
- 日终/实时试算平衡与不平衡处置；
- 舍入规则与残差账户（见 Q14）；
- 评审 P0-7 要求的全局资金守恒证明、平台会计科目、舍入残差等是否完全闭合。

## 6. Ledger Apply 与命令

V2 §6.4 建议 V1 命令集合：

```text
DepositCredited
WithdrawHoldCreated
WithdrawCompleted
WithdrawReleased
OrderIntentAccepted
OrderIntentRejected
OrderCancelRequested
OrderCancelConfirmed
OrderCancelRejected
TradePostingApplied
FundingSettlementApplied
PositionMarginAdjusted
LeverageChanged
MarginModeChanged
LiquidationCaseStarted
LiquidationOrderAccepted
LiquidationExecutionApplied
InsuranceTransferApplied
AdlExecutionApplied
ConfigVersionActivated
```

命令是请求/意图；Event 是状态机 Apply 后确定的结果，命令不可直接当成成功事实。
**2026-12-31 决议（ADR-0017）**：`userSequence` 只由 Ledger StateMachine 在 Apply 时生成；
同一用户的可用余额、冻结、订单、仓位、保证金、Cross 风险、幂等记录与 userSequence 由同一
Ledger Raft Group 串行 Apply；跨 Topic 业务先后需业务屏障/cutoff，不能仅凭 Kafka Offset
推导。

`OrderIntentAccepted` 在单次 Apply 中必须同时完成（V2 §6.5）：

1. 幂等键检查；
2. 用户资金可用性检查；
3. Reservation 创建；
4. Account 可用/冻结/占用变化；
5. Order 创建和状态版本更新；
6. Ledger Entry 追加；
7. Ledger Event Outbox 追加；
8. Ledger shard/user sequence 推进。

任一步失败，整个 Apply 不得留下部分状态。

## 7. MySQL 历史/查询投影

V2 §3.3、§3.4、§6.3、§21：

- MySQL 保存订单历史、成交流水、账本分录、冻结/释放记录、仓位变更、资金费、爆仓/ADL/保险
  基金记录、当前账户/仓位只读查询投影；
- Projector 按 Ledger Group/Shard 顺序消费已提交事件，按 `eventId` 和
  `(ledgerGroupId, ledgerIndex, eventOrdinal)` 幂等；
- MySQL 投影表保留 `ledger_shard_id + ledger_index`、`projectionVersion`；
- 每个 Group 维护独立的 MySQL 投影水位，并把该水位作为 Ledger 状态机中的持久化元数据；
- 强一致查询走 Ledger Query API，或读取带 `ledgerVersion` 的投影并判断是否追平；
- **先提交 MySQL 业务数据和幂等记录，再提交 `AdvanceMysqlProjectionCheckpoint` 到 Ledger**；
  禁止先推进 Ledger 水位再写 MySQL；
- MySQL 已提交、Ledger 水位未提交时允许重放，依靠 MySQL 唯一键/幂等去重；
- Projector 发现 sequence gap 暂停该分片/用户后续投影，不能越过缺口。

Projection Checkpoint 的确认与 Snapshot 约束见 ADR-0011 与
[ledger-cluster.md](../02-architecture/ledger-cluster.md)。

## 8. WAL / Snapshot / 恢复与对账

V2 §22：

- Ledger 每条命令必须有确定性序列；Raft Commit 后状态机 Apply，所有状态变更可由 committed
  log 重放得到同样结果；
- WAL/Raft Log 记录 shardId、groupId、term、index、commandId、eventId、userId、commandType、
  schemaVersion/configVersion、payload、checksum、apply result/emitted event IDs；
- Snapshot 至少包含 Account/各类账户余额和占用、Reservation/hold、Order、Position/Cross
  Pool/风险锁/版本、Funding 结算游标、Liquidation Case/fencing、幂等状态与连续业务水位、
  MySQL Projection Checkpoint、Outbox 未发布事件/发布游标、Snapshot format/schema version、
  lastIncludedIndex/Term、checksum；
- Snapshot 不能替代 WAL；恢复时先校验 Snapshot，再重放其后的 committed log；
- Snapshot 成功、校验通过并按 JRaft 安装/复制机制安全使用后，才能按规则清理旧日志；
- 必须定期做 Snapshot 恢复演练，并将 Snapshot 与必要 Raft Log 备份到独立故障域；
- 对账至少四类：Ledger 内部账务平衡；Ledger vs MySQL Projection；Matching vs Ledger；
  Ledger vs Wallet。

## 9. 幂等、顺序与水位

V2 §25：

| 场景 | 幂等键 |
|---|---|
| OMS 请求 | `userId + clientOrderId` |
| Ledger OrderIntent | `eventId` / `userId + clientOrderId` |
| Matching 入单 | `orderId + orderVersion` |
| Matching 撤单 | `cancelRequestId` |
| Matching Trade | `tradeId` |
| Ledger 用户成交 Posting | `tradeId + userId + postingRole` |
| Funding | `fundingSettlementId + userId + positionKey` |
| Liquidation Case | `caseId` |
| 强平指令 | `caseId + sequenceNo` |
| ADL | `adlCaseId + userId + instructionId` |
| MySQL 投影 | `eventId` / `ledgerShardId + ledgerIndex` |
| Kline | `symbol + type + interval + openTime + revision` |

Ledger 相关水位包括：Ledger Raft Commit Index、Ledger Applied Index、Ledger Event
Sequence/userSequence、持久化的 MySQL Projection Checkpoint，以及 Projector 的 Kafka Consumer
Offset（若投影事件通过 Kafka）。这些水位不是同一命名空间，不能直接比较或互相赋值。

## 10. 开放项

- 复式记账科目表、借贷方向、试算平衡与残差账户（Q13/Q14）；
- 舍入规则（Q14）；
- 幂等去重状态、Outbox、SettlementRecord 的清理与保留（Q19）；
- Ledger Group 数量/拓扑、WAL fsync/group commit、Snapshot 周期与备份目标（ADR-0011、V2 §29.1）；
- MySQL Projection 强一致要求、Projector 重放/切换（ADR-0010/0011）；
- 资金费公式与结算参数（Q4、[funding.md](funding.md)）；
- 强平/ADL/保险基金的精确账务口径（Q15）。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§10、§12、§14。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §1.3、§3、§6、§14、§21、§22、§25、§29、§30。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-7、P0-8、P1。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §13、§14（历史背景）。
