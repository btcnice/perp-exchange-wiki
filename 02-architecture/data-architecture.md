---
status: approved
owner: TBD
updated: 2026-12-31
---

# 数据架构、历史投影与存储（V2）

> **V2 架构（2026-12-31 同步；V2 已冻结，ADR-0020）**：Ledger 是唯一交易状态权威；MySQL 是历史记录/
> 查询投影；TDengine 保存行情 tick/K 线/资金费历史；Redis 只做可重建缓存。MySQL 投影不能
> 写回 Ledger。V1.1 的「MySQL 资金权威/当前状态与历史混用」模型已被取代。
> 详细 Ledger WAL/Snapshot/投影协议见 [ledger-cluster.md](ledger-cluster.md)。

## 1. 权威边界（V2 §3.1）

| 数据 | 权威位置 | 持久化 | MySQL 是否可写回 |
|---|---|---|---|
| 用户合约资金、冻结、账本 | Ledger 状态机 | Ledger WAL/Raft Log + Snapshot | 否，只做投影/历史 |
| 当前订单状态 | Ledger | Ledger WAL/Raft Log + Snapshot | 否，只做查询投影 |
| 当前仓位/保证金 | Ledger | Ledger WAL/Raft Log + Snapshot | 否，只做查询投影 |
| 撮合订单簿 | Matching 状态机 | Matching Raft Log + Snapshot | 否 |
| 成交事实 | Matching committed event | Matching durable outbox/log | MySQL 归档副本，不反向决定成交 |
| 历史订单/成交/账本 | MySQL History DB | MySQL | 可重建投影，不是实时权威 |
| K 线、价格 tick、资金费历史 | TDengine | TDengine WAL/replica/backup | 不适用 |
| 实时行情广播 | NATS | Core NATS，不启用 JetStream（ADR-0019）；不持久 | 不作为历史真相 |
| 低延迟缓存 | Redis | 可重建 | 否 |

## 2. MySQL 的分域（V2 §21.1）

1. `ledger_history`：账户流水、订单历史、成交、仓位变更、资金费和审计；
2. `order_query`：订单查询投影（可与 ledger_history 合并部署）；
3. `risk_history`：触发风险快照、强平 Case、执行审计；
4. `insurance_history`：保险基金账本和 ADL 记录；
5. `config_db`：symbol、fee、risk、index/mark 算法配置。

账户/仓位当前状态如需要 MySQL 查询，可建立投影表，但必须标注 `projectionVersion`、
`ledgerIndex`、`updatedAt`，并明确可能落后；真正强一致读从 Ledger 获取。

## 3. MySQL 表清单（V2 §21.2）

| 表 | 用途 | 主分片维度 |
|---|---|---|
| `ledger_event_archive` | Ledger 原始事件归档/审计 | ledgerShard + time |
| `account_ledger_history` | 资金分录历史 | userId |
| `account_snapshot_projection` | 账户只读投影 | userId |
| `position_snapshot_projection` | 仓位只读投影（每个 positionId 一行） | userId + symbol + positionId |
| `position_history` | 完成仓位/历史仓位归档（每个 positionId 独立） | userId + symbol + positionId + time |
| `order_active_projection` | 未成交/部分成交活动订单投影 | userId + symbol |
| `position_active_projection` | 尚未完全平仓的活动仓位投影（每个 positionId 一行） | userId + symbol + positionId |
| `position_change_history` | 仓位变更历史 | userId + time |
| `order_history` | 全量订单历史及终态 | userId + symbol + time |
| `order_status_history` | 订单状态迁移 | userId + time |
| `trade_history` | 成交归档 | symbol + time / tradeId |
| `user_trade_history` | 用户维度成交明细 | userId + time |
| `reservation_history` | 冻结/消耗/释放历史 | userId + time |
| `funding_settlement_history` | 资金费结算历史 | userId + time |
| `liquidation_case_history` | 爆仓 Case | userId + time |
| `liquidation_execution_history` | 强平成交记录 | userId + time |
| `insurance_fund_ledger_history` | 保险基金账本 | fundId + time |
| `adl_case_history` | ADL Case/排名/执行 | caseId + time |
| `projector_checkpoint` | MySQL 投影消费水位 | projector + shard/partition |

V2 §14.6 要求显式区分活动对象与终态历史：`order_active_projection`、`order_history`、
`position_active_projection`、`position_history`、`account_snapshot_projection`、
`account_ledger_history`。若复用一张表，也必须用状态字段区分活动/终态并保证投影幂等、版本
单调递增；历史流水不能因归档/清理活动状态而删除。

## 4. MySQL Projector 协议（V2 §3.3–§3.4、§6.3）

每个 Ledger 事件携带：eventId、ledgerShardId/ledgerGroupId、ledgerIndex/ledgerSequence、
userId、aggregateId、aggregateVersion、eventType、eventTime、schemaVersion、业务 payload、
规则版本。

Projector 必须：

1. 按分片顺序消费，或按用户聚合序列保证用户内顺序；
2. 对 `eventId` 建唯一约束；
3. 只允许版本递增的投影更新；旧事件不得覆盖新版本；
4. DB 事务提交成功后才提交 Kafka Offset；
5. 发现 sequence gap 暂停该分片/用户后续投影，不越过缺口；
6. 支持从指定 Ledger Snapshot/Index 重建投影；
7. MySQL 投影成功提交后，才向对应 Ledger Group 提交
   `AdvanceMysqlProjectionCheckpoint(groupId, lastContiguousLedgerIndex, lastEventOrdinal)`；
   该命令经 Raft Commit/Apply 后才算正式记录落库水位；
8. 水位必须是连续完成水位；建议按 Group + ledgerIndex + eventOrdinal 记录；
9. MySQL 事务内同时写业务行和幂等记录；不要把 MySQL binlog position、Kafka partition
   offset、Ledger Raft index 混为同一个 Offset。

**提交顺序**：先提交 MySQL 业务数据和幂等记录，再通过 Ledger Raft 命令推进 Projector 水位；
严禁先推进 Ledger 水位、后写 MySQL。MySQL 已提交而 Ledger 水位未提交时允许重复投递，依靠
MySQL 唯一键/幂等表安全重放。

## 5. DDL 示例（V2 §21.3–§21.7）

- `ledger_event_archive`：event_id、ledger_shard_id、ledger_index、user_id、
  aggregate_type/id/version、event_type、schema_version、payload、event_time；唯一键
  `event_id`、`(ledger_shard_id, ledger_index)`；
- `account_ledger_history`：ledger_id、event_id、ledger_shard_id、ledger_index、user_id、
  asset、account_code、business_type、business_id、debit_amount、credit_amount、
  balance_after、created_at；唯一键 `ledger_id`、`(event_id, account_code)`；
- `order_history`：order_id、user_id、symbol、side、position_side、position_action、
  margin_mode、order_type、time_in_force、price、orig_qty、executed_qty、leaves_qty、status、
  order_version、ledger_shard_id、ledger_index 等；
- `trade_history`：trade_id、symbol、symbol_sequence、maker/taker order/user、price、quantity、
  quote_quantity、maker_fee、taker_fee、event_time、raft_group_id/term/index 等；
- `projector_checkpoint`：projector_name、source_name、source_partition、next_offset、
  last_event_id、updated_at。

生产环境需按 MySQL 分区约束调整主键/唯一键；超大历史表按时间分区/分桶、冷热分层。

## 6. TDengine（V2 §10.2、§10.3）

V2 建议保存：

- `trade_tick`：成交时间、symbol、price、qty、quoteQty、takerSide、tradeId、symbolSequence；
- `index_tick`：indexPrice、sourceHealth、sourceCount、algorithmVersion、priceVersion；
- `mark_tick`：markPrice、indexPrice、fairBasis、priceVersion、algorithmVersion、sourceHealth；
- `funding_rate_tick`：预测/当前资金费率、下一结算时间、计算版本；
- `kline_trade_{interval}`、`kline_index_{interval}`、`kline_mark_{interval}`；
- 可选 `depth_snapshot`：不建议默认长期保存每条深度增量，可按采样/审计需求保存快照。

Kline 至少字段：ts/open_time、OHLC、base/quote volume、trade_count（仅 Trade Kline）、
taker_buy_base/quote（仅 Trade Kline）、is_closed、bar_version、source_sequence、
first/last_event_id、interval/kline_type（tag 或维度）。

数值必须使用 decimal/定点类型，不允许 double 作为资金/价格的精确权威表示；具体 TDengine
数据类型和版本能力需按部署版本验证。TDengine 不是资金/仓位库。

## 7. TDengine 写入与重放（V2 §10.4）

- 按 `(symbol, klineType, interval, openTime)` 幂等 upsert/版本更新；
- 迟到 Trade、历史重放或修正事件必须提升 revision，不得重复累加成交量；
- 可选 Kline state checkpoint（每 symbol/interval 最后处理序号）、原始 Trade spool/Kafka
  retention 重建输入、Bar revision 表/修正事件、Writer fencing；
- TDengine 写成功与 NATS 发布成功是两个独立结果：先可靠写入/持久化事件，再异步发布 NATS；
  NATS 断开不应阻止历史 Kline 落库。

## 8. Redis（V2 §23）

Redis 只做可重建缓存/索引。Key 示例：

```text
mkt:last:{symbol}
mkt:index:{symbol}
mkt:mark:{symbol}
mkt:funding:{symbol}
mkt:book:{symbol}:bids
mkt:book:{symbol}:asks
mkt:kline:current:{type}:{symbol}:{interval}
mkt:kline:recent:{type}:{symbol}:{interval}
mkt:ticker:{symbol}

ledger:account:projection:{userId}
ledger:position:projection:{userId}
ledger:order:projection:{userId}:{orderId}

push:node:{nodeId}
push:channel:nodes:{channel}
push:user:nodes:{userId}
```

Ledger 资金/仓位缓存必须带 ledgerIndex/userVersion，不能被旧事件覆盖；强一致交易校验不允许
只读 Redis。

## 9. 对账（V2 §22.4）

至少四类：

1. Ledger 内部账务平衡：每个交易事务借贷平衡；Account 汇总与 Ledger Entry 可复算；
2. Ledger vs MySQL Projection：按 shard/index 检查事件缺口、账户/订单/仓位版本差异；
3. Matching vs Ledger：成交量与 Ledger 已结算量对账；未结算 Trade 形成 backlog/告警；
4. Ledger vs Wallet：充值/提现/划转 transferId 对账；重复或单边失败必须补偿。

MySQL 丢失可重建投影；Ledger WAL/Snapshot 丢失是核心交易数据事故，必须有跨故障域备份和
恢复演练。

## 10. 数据保留（待定）

V2 §29.6 第 29 条：交易历史、账本、订单、成交、Kline 的保存年限和合规要求仍待确认。
V1.1 §29.4 的建议可作参考，但 V2 中 MySQL/TDengine/Ledger 的保留边界需重新定义。

## 11. 开放项

- MySQL 是否保存当前账户/仓位只读投影、用户资产查询是否强一致（V2 §29.1 第 4 条）；
- Projector 的 Kafka Offset / MySQL checkpoint / Ledger index 恢复优先级；
- Projector 重建、epoch/fencing、切换；
- TDengine 版本、部署形态、replica/备份、数据保留周期、写入规模（V2 §29.4）；
- 数据保留年限和合规要求（V2 §29.6）；
- 复式记账科目/舍入（Q13/Q14）；
- Ledger WAL/Snapshot 备份目标与 RPO/RTO（V2 §29.1）。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§10、§12、§14。
- 开发规范与约束汇总：`开发规范与约束-汇总.md` §1.7、§8A P0-5、§10 第 28 条。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §3、§6.3、§10、§12、§14.6、§21、§22、§23、§25、§29。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-7、P0-8、P1、§四。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §13、§21、§29（历史背景）。
