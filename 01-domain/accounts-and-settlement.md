---
status: draft
owner: TBD
updated: 2026-12-31
---

# 账户、仓位与用户结算（Accounts, Positions & Settlement）

> **V2 架构（2026-12-31 同步，待冻结）**：Ledger 是唯一交易状态权威；账户、订单、仓位、
> Reservation、Ledger Entry、Funding State、Liquidation Case 属于同一用户 Ledger Group。
> MySQL 是历史/查询投影，不再是资金权威。V1.1 的独立 Settlement Service 直写 MySQL 设计已
> 被 V2 取代（ADR-0004 deprecated）。总体见 ADR-0010；Position B 见 ADR-0012。

## 1. 目标

- 同一用户的所有资金、订单、仓位、Reservation、Ledger Entry、风险输入在同一个 Ledger Group
  内串行；
- 不同用户可分布到不同 virtual user shard/Group 并行；
- 交易双方不做跨用户强原子事务，采用 Maker/Taker Posting + Settlement Coordinator + 对账最终
  收敛；
- MySQL 只做历史/投影，不能写回 Ledger；
- 钱包资产与合约账户分离：Wallet Service 管钱包，Ledger 管已划入合约账户的 USDT。

## 2. 账户与占用

V2 §14.1：

- Ledger 管理用户已划入合约账户的 USDT；
- 内部以账本账户表达：`wallet_available`、`order_margin_hold`、`order_fee_hold`、
  `isolated_position_margin`、`cross_pool_balance`、`cross_order_im_hold` 等；
- 平台账户可包括 `insurance/fee/revenue`，平台级保险基金可独立 Ledger/分片；
- 对外可汇总展示 available/frozen，内部必须区分 reservation type，不能只靠两个数字掩盖冻结
  用途。

钱包/合约账户边界与划转状态机仍保留 V1.1 的原则：钱包由独立 Wallet Service 管理，
Ledger 只维护合约账户；但 V2 §29.2 第 10 条把「充值/提现/钱包划转是否由独立 Wallet Service
提供、Ledger 如何确认外部转账」列为待确认项。

## 3. 用户主索引与分片

V2 §14.5、§6.2：

```text
userId -> hash(userId) -> virtualUserShard -> ledgerGroupId
```

- Ledger 第一层路由/聚合主索引是 `userId`，不是 `symbol`；
- 同一用户的 Account、Equity/Risk State、Order、Position、Reservation、Ledger Entry、Funding
  State 和 Liquidation Case 必须属于同一 Ledger Group；
- 订单业务定位为 `(userId, symbol, orderId)`；`orderId` 全局唯一时仍保留 userId/symbol 作为
  校验与查询维度；
- 仓位定位为 `(userId, symbol, positionSide, positionId)`；`symbol` 是订单/仓位的业务维度
  和撮合路由维度，不是 Ledger 的用户状态分片主键；
- Group 数量、virtual shard 数量、节点分布、迁移策略由压测确定（ADR-0011、V2 §29.1）；
- 不把 1 亿用户映射为 1 亿 Ledger Group。

## 4. Position 模型 A/B：V2 采用 B

V2 §14.3、§29.1：**Position 多独立仓位模型（用户已确认 B）**，见 ADR-0012。

- `(userId, symbol, positionSide)` 是仓位分组维度，不再是 Position 唯一键；
- 每个独立仓位由 `positionId` 唯一标识，逻辑键
  `(userId, symbol, positionSide, positionId)`；
- 每个 positionId 独立维护：positionQty、entryPrice、marginMode、leverage、isolatedMargin、
  realizedPnl、accruedFunding、accruedFee、positionVersion、lastTradeId、lastLedgerIndex、
  liquidationState、reduceOnlyReservedQty；
- 新开仓必须明确创建新 positionId 或显式追加到已有 positionId，不得在 Ledger 内隐式合并；
- 平仓订单必须绑定目标 positionId，Ledger 按该仓位剩余可平数量做 reduce-only 校验；
- 汇总数量/加权均价/总 UPnL/总 IM/MM 只用于展示和风险聚合，不替代各独立仓位账务明细，
  汇总均价不得回写覆盖单仓 entryPrice；
- Cross 下各 Position 独立记录数量与成本，风险使用用户级共享 Cross Pool；
  Isolated 下每个 positionId 独立隔离保证金；
- positionId 生命周期内唯一且不可复用；完全平仓后归档，后续新开仓创建新 ID；
- 部分平仓后剩余数量仍是同一 positionId 的活动仓位，不得被隐式合并或覆盖。

V2 §14.6：活动集合与历史集合必须区分。部分成交订单仍是活动订单；部分平仓仓位仍是同一
positionId 的活动仓位；只有订单终态或仓位数量归零并完成结算后才移出活动集合。

## 5. Cross Margin Pool

V2 §14.4：

- Cross 是用户级共享池，不是每个 Position 各自拥有互不相关的保证金；
- 所有 Cross 仓位、Cross 订单预留、费用和资金费必须由同一 userId Ledger 状态机保护；
- V1 不默认 LONG/SHORT 完全抵消；Risk Tier 名义价值口径需配置明确；
- 同一用户跨币对共享 Cross Pool，必须由同一 Ledger 分片/用户序列串行（V2 原则 #7）。

## 6. 成交拆分与 Ledger Posting

V2 §5.2、§15：

- Matching 输出不可变 Trade Fact（交易事实）；
- Trade Fanout/Router 消费 `matching.execution-event`（Q30 建议，ADR-0018 draft）中的
  Trade/OrderLifecycle，拆分 `tradeId:makerUserId`、`tradeId:takerUserId` 两个 Posting；
- 每个 Ledger Shard 独立 Apply、幂等、可重试；
- Settlement Coordinator 跟踪整体状态：
  `PENDING → MAKER_DONE / TAKER_DONE → BOTH_DONE`；
- 一方失败时重试失败方，不重复结算成功方；
- 对账任务发现长期单边未完成 Trade；
- 这不是跨用户强原子事务，而是两个用户本地状态机的最终一致。V2 §29.3 第 14 条仍询问是否
  接受短暂一边完成、一边重试。

Posting 至少包含（V2 §15.2）：

- tradeId、postingId、userId、symbol；
- orderId、side、positionSide、positionAction；
- fillPrice、fillQty、quoteQty；
- maker/taker、feeRate、feeAmount、feeAsset；
- matching group、raftTerm、raftIndex、symbolSequence；
- orderVersion、reservationId、configVersion。

Ledger 结算前校验：订单存在、用户匹配、累计成交量不超订单数量、tradeId 未处理、
positionSide/action 合法、Reservation 余额充足、positionVersion 合法。部分成交按实际
fillQty 结算，对应保证金预留转为持仓保证金/占用；未成交 leavesQty 的 reservation 继续
存在；收到撮合撤单/IOC 终态后释放剩余 reservation（V2 §15.3）。

## 7. 结算职责收敛到 Ledger

V2 §15.1：V2 中 Settlement 不再是一个独立的 MySQL 仓位写服务，收敛为：

- Trade Fanout / Router：Trade → 双方 Posting，路由到 Ledger Shard；
- Ledger Trade Ingestor：Posting → Ledger Command；
- Settlement Coordinator：跟踪双方完成、重试和对账；
- MySQL Projector：消费 Ledger Settlement Event 写历史记录。

这些模块可以部署在 Ledger 服务内部，但逻辑职责仍需分开。V2 §29.3 第 15 条建议 Ledger Apply
是最终结算边界。

## 8. 用户内顺序与用户间并行

V2 §6.4、原则 #7、ADR-0009 与 ADR-0017 一致：

- 同一 userId 的所有写命令路由到同一 Ledger 分片，并按用户序列/分片日志顺序 Apply；
- 不同用户可以分配到不同 Shard/Group 并行；
- `userSequence` 只由 Ledger StateMachine 在 Apply 时生成（ADR-0017）；OMS/Matching/MySQL
  Projector 不得各自生成或比较；
- 同一 Group 内若状态机单线程 Apply，不同用户也可能共享 Group 的 Apply 瓶颈；分片数量和
  批量策略需压测；
- 单热点用户不能靠多线程并发写突破用户内顺序，需优化命令批处理/状态结构/读写路径，或
  作为独立热点分片迁移；
- 不额外引入跨币对全局 Sequencer/全局排序；用户内按 Ledger Apply 顺序串行；
- 不同 Kafka Topic 的事件不能仅凭 Offset 推导全局业务先后；资金费/强平/成交等跨 Topic 的
  业务优先级、屏障/cutoff 规则仍需逐项定义（Q12 剩余）。

**V2 解决 Q21**：OMS/订单结果/风控/强平不再直接写用户 MySQL；它们发送命令/事件，由 Ledger
统一 Apply。MySQL 只由 Projector 写历史/投影。因此「谁写同一用户库」的单一写者问题在 V2
设计中由 Ledger 承担；仍需确认 Ledger 的命令边界和投影只读。

## 9. 本地 Apply 与投影

Ledger Apply 的原子性见 [ledger.md](ledger.md) 第 6 节；MySQL 投影与 checkpoint 见
[data-architecture.md](../02-architecture/data-architecture.md) 与 ADR-0011。

- MySQL 保存订单/成交/账本/仓位/资金费历史及活动对象只读投影；
- 强一致读走 Ledger Query API 或带 `ledgerVersion` 的投影并判断追平；
- 不能把 MySQL 投影当成恢复时唯一来源；
- V2 §29.2 第 11 条仍询问订单状态查询需要强一致还是允许投影延迟，以及允许的最大延迟。

## 10. 失败恢复

- Ledger Leader 切换：从 committed log/Snapshot 恢复，旧 Leader fencing；
- Trade 只结算一方：Coordinator 重试另一方，对账告警；
- MySQL 不可用：Ledger 继续按自身持久化机制运行，Projector backlog 增长，恢复后补投影；
- OMS 已发送但未收到 Ledger 回复：按 requestId 查询 Ledger，不盲目重建订单；
- 详见 [ledger-cluster.md](../02-architecture/ledger-cluster.md) 与 `06-runbooks/`。

## 11. 不变量

- Ledger 是唯一交易状态权威；MySQL/Redis/TDengine/NATS 不成为第二权威；
- 同一用户所有资金相关状态同 Ledger Group，用户内串行、用户间并行；
- 同一用户跨币对 Cross Pool 由同一 Ledger 状态机保护；
- 每个 positionId 独立，不隐式合并/覆盖；
- 订单/仓位活动集合与历史集合区分；
- Trade 双方不做跨用户强原子事务，但必须可幂等重试、可对账收敛；
- 不跳过失败/未完成事件推进用户连续水位；
- MySQL 投影不回写 Ledger。

## 12. 验收（V2 §27.4 摘录）

- 并发下单抢同一余额，不能超额冻结；
- 重复 `ledger.user-command` 不重复冻结；
- Ledger Apply 中途故障/Leader 切换恢复一致；
- 部分成交、撤单竞争、手续费差额释放；
- 同用户跨币对 Cross Pool 事件串行；
- 资金费重复结算不重复扣款；
- 账本平衡和账户余额复算；
- Matching Trade 重发、Ledger Posting 重发；
- Maker/Taker 一方成功另一方失败后收敛；
- Trade 顺序、symbolSequence 和 userSequence gap；
- 多独立仓位并行存在、按 positionId 平仓、部分平仓、强平 Case 绑定 positionId。

## 13. 待决策

- V2 是否冻结（Q33）；
- Ledger Group 数量/virtual shard 数量（ADR-0011、V2 §29.1）；
- 同一用户订单/成交/资金费/强平是否必须全部全局串行、跨 Topic 合流（V2 §29.1 第 5 条）；
- 订单冻结模型：每订单独立保证金+手续费预留，还是 Cross Pool 统一预占（V2 §29.2 第 7 条）；
- 平仓数量锁、多个 reduce-only 并存（V2 §29.2 第 8 条）；
- 手续费预留按 Taker 最大费率还是费率区间（V2 §29.2 第 9 条）；
- 钱包划转与 Ledger 确认（V2 §29.2 第 10 条）；
- 订单查询强一致/投影延迟（V2 §29.2 第 11 条）；
- Trade 双边最终一致是否可接受（V2 §29.3 第 14 条）；
- 复式记账科目、舍入、强平/ADL/保险基金账务（Q13/Q14/Q15）。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§10、§12、§14。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §5、§6.2、§6.4、§6.6、§14、§15、§25、§29。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-5、P0-7、P0-8、P1。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §9、§10、§14（历史背景）。
