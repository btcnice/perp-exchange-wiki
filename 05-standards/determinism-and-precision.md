---
status: draft
owner: TBD
updated: 2026-12-27
---

# 确定性与数值精度规范

> 本页整理架构基线 V1.1 对撮合/状态机确定性、事件 ID、BigDecimal 和排序的要求，
> 以及评审意见 V1 指出的缺口。数值/ID 的最终规则仍待拍板。

## 1. 确定性状态机

架构基线 §6.4 要求：

- `StateMachine.onApply(Iterator)` 执行确定性业务逻辑；
- 所有副本对同一日志、同一初始状态必须得到相同状态；
- 禁止在状态机内依赖本机时间、外部行情服务、随机数、非确定性迭代顺序或本地机器状态；
- 禁止在 `onApply` 中直接发送 Kafka、WebSocket 或调用外部 API；
- 外部副作用由可靠事件发布器执行，并使用幂等键。

Follower 也会 Apply，因此确定性不是 Leader 的实现细节，而是所有副本的行为约束。

## 2. 事件 ID / tradeId

- 订单事件、成交事件、结算事件需要稳定 eventId / 业务幂等键和来源位点（§1.3）；
- 架构基线订单事件示例里的 `eventId` 为 `"uuid"`，成交事件为 `"trade-event-id"`；
- 评审意见 V1 P1 指出：`tradeId` / `eventId` 若在 `onApply` 中用 UUID/当前时间生成，主备会
  不一致；应由 `symbol + raftIndex + 子序号` 确定性生成，或由上游确定性分配；
- 最终生成规则未定。**在拍板前，不应把 UUID/当前时间写入状态机输出。**

## 3. 数值与精度

- 使用 BigDecimal，不用 double 做资金/价格校验（§12.1）；
- 价格校验：`price.remainder(tickSize).compareTo(BigDecimal.ZERO) == 0`；
- 数量校验：`quantity.remainder(qtyStep).compareTo(BigDecimal.ZERO) == 0`；
- 数据库使用 `DECIMAL(36,18)`；
- 事件/JSON 数值以字符串传输，避免 JSON Number 浮点精度损失（§8.2、§26.3）；
- 合约乘数使用 symbol 配置中的 `contract_multiplier`，不能假设全部为 1（§22.3）；
- 舍入规则（手续费、未实现/已实现盈亏、资金费、强平费、ADL 价格等）**尚未定义**，
  评审 P0-8 要求按业务类型确定 ROUND_UP / ROUND_DOWN / HALF_UP 并设残差账户；
- 中间精度、舍入方向、舍入差额归属均待拍板。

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

- eventId/tradeId 确定性生成规则；
- 各业务舍入方向与舍入残差账户；
- 中间精度与合约乘数；
- 幂等状态清理/快照裁剪；
- 稳定排序的最终字段与作用域。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §1.3、§6.4、§7.4、§8.2–§8.3、§12.1、§14.1、§21.5、§22.3、§26.3–§26.4。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-8、P1、§四。
- 现有 Wiki：`05-standards/README.md` 历史草案。
