---
status: draft
owner: TBD
updated: 2026-12-31
---

# 确定性与数值精度规范

> **V2 架构（2026-12-31 同步；V2 已冻结，ADR-0020）**：Ledger 与 Matching 都是确定性状态机，必须能从
> Raft committed log + Snapshot 恢复；MySQL 是异步投影，不能作为实时状态权威。V2 继续要求
> decimal/fixed-point、字符串序列化、版本/位点字段；舍入规则仍未定义。
> 本页整理 V1.1 与 V2 对确定性、事件 ID、数值和排序的要求，以及评审指出的缺口。

## 0. V2 Ledger 确定性

- Ledger 每条命令有确定性序列；Raft Commit 后状态机 Apply；所有状态变更可由 committed log
  重放得到同样结果；
- Ledger Apply 原子性：幂等检查、资金检查、Reservation、Account、Order、Ledger Entry、Outbox、
  user sequence 必须在同一 Apply 中完成，任一步失败不得留下部分状态；
- Ledger 状态包括 Account/Reservation/Order/Position/Cross Pool/ Funding/Liquidation/幂等/
  Outbox，必须可 Snapshot；
- MySQL 投影可重复、可重建，不能反向写 Ledger；Projector 按 eventId 与
  `(ledgerGroupId, ledgerIndex, eventOrdinal)` 幂等；
- V2 Position B 下每个 positionId 独立，不隐式合并。

## 1. 确定性状态机

架构基线 §6.4 要求：

- `StateMachine.onApply(Iterator)` 执行确定性业务逻辑；
- 所有副本对同一日志、同一初始状态必须得到相同状态；
- 禁止在状态机内依赖本机时间、外部行情服务、随机数、非确定性迭代顺序或本地机器状态；
- 禁止在 `onApply` 中直接发送 Kafka、WebSocket 或调用外部 API；
- 外部副作用由可靠事件发布器执行，并使用幂等键。

Follower 也会 Apply，因此确定性不是 Leader 的实现细节，而是所有副本的行为约束。

## 2. 事件 ID / tradeId

- 订单事件、成交事件、结算事件需要稳定 eventId / 业务幂等键和来源位点（V1.1 §1.3）；
- **Matching 事件**：2026-12-31 决议确定
  `eventId = matchingGroupId + raftIndex + ordinal`（ADR-0016）；`ordinal` 是同一 Raft Apply
  中事件的确定性序号；
- V2 envelope 的 eventId 示例仍为 `"uuid"`；Ledger/其他事件 ID 的最终规则仍需确认；
- 评审意见 V1 P1 指出：`tradeId` / `eventId` 若在 `onApply` 中用 UUID/当前时间生成，主备会
  不一致；仍应避免把 UUID/当前时间写入状态机输出；
- V2 的 Ledger 事件还需要 ledgerShard/ledgerIndex/aggregateVersion、Matching 事件需要
  raftIndex/symbolSequence 等位点；`userSequence` 只由 Ledger Apply 生成（ADR-0017）；
- **在拍板前，不应把 UUID/当前时间写入状态机输出。**

## 3. 数值与精度

- 使用 BigDecimal，不用 double 做资金/价格校验（V1.1 §12.1）；
- V2 §10.3/§14.5：所有价格和金额使用 decimal/fixed-point，TDengine/MySQL 也不允许用 double
  作为资金/价格的精确权威表示；
- 价格校验：`price.remainder(tickSize).compareTo(BigDecimal.ZERO) == 0`；
- 数量校验：`quantity.remainder(qtyStep).compareTo(BigDecimal.ZERO) == 0`；
- 数据库使用 `DECIMAL(36,18)`（V1.1 示例）；V2 的 TDengine 类型需按部署版本验证；
- 事件/JSON 数值以字符串传输，避免 JSON Number 浮点精度损失（§8.2、§26.3）；
- 合约乘数使用 symbol 配置中的 `contract_multiplier`，不能假设全部为 1（§22.3）；
- 舍入规则（手续费、未实现/已实现盈亏、资金费、强平费、ADL 价格等）**尚未定义**，
  评审 P0-8 要求按业务类型确定 ROUND_UP / ROUND_DOWN / HALF_UP 并设残差账户；V2 §14.2 引入
  复式 Ledger Entry，仍未定义具体舍入/残差科目；
- 中间精度、舍入方向、舍入差额归属均待拍板；
- V2 Position B 多仓位下，每个 positionId 的 entryPrice/realizedPnl/funding 精度与汇总规则
  需单独定义（汇总均价不得回写覆盖单仓）。

## 4. 稳定排序

- 同一 symbol 的撮合输入由固定 Kafka Partition + JRaft 日志顺序保护；
- 单 symbol 内使用 `symbolSequence` 递增；
- Trade Kline 的 Open/Close 按 `(eventTime, symbolSequence)` 排序，不能按 Kafka 到达顺序；
- 同毫秒多笔成交用 `symbolSequence` 做稳定次序；
- 风险事件、行情事件、缓存更新携带版本号；
- 对同一符号的撮合使用价格优先/时间优先，FIFO 队列；
- 评审 P1 还要求禁止外部时间/随机数、稳定排序、BigDecimal 统一精度。

## 5. 回放与快照

- Business Apply Offset 必须进入 Snapshot；
- eventId 幂等状态、source offset 幂等状态必须可持久化/恢复；
- 状态机 Snapshot 后需要裁剪/清理幂等状态，避免无限增长（评审 P1）；
- 重放同一输入序列必须得到相同订单簿、成交和余额；
- 撮合性能优化（事件批处理、订单簿结构、撤单 O(1)、GC）不得破坏确定性。

## 6. 验收

- 状态机单元测试与回放测试；
- 主备 Apply 结果一致性检查；
- eventId/tradeId 确定性检查；
- 重复投递、乱序、乱序后重放；
- 数值边界、tick/step、最小名义价值、舍入边界；
- 模型/配置版本变化后的历史订单可解释。

## 7. 待决策

- Ledger/其他事件 eventId 的确定性生成规则（Matching 已确定
  `matchingGroupId+raftIndex+ordinal`）；
- 各业务舍入方向与舍入残差账户；
- 中间精度与合约乘数；
- 幂等状态清理/快照裁剪；
- 稳定排序的最终字段与作用域。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §5、§6、§8、§12。
- 开发规范与约束汇总：`开发规范与约束-汇总.md` §8A P0-1、P0-2。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §6.5、§10.3、§14.2、§14.3、§14.5、§22、§25、§26。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §1.3、§6.4、§7.4、§8.2–§8.3、§12.1、§14.1、§21.5、§22.3、§26.3–§26.4。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-8、P1、§四。
- 现有 Wiki：`05-standards/README.md` 历史草案。
