---
status: draft
owner: TBD
updated: 2026-12-31
---

# Runbook: 故障注入与演练清单（V2）

> 本页按 `templates/runbook.md` 编写，但它不是事故处置手册，而是**演练计划与验收清单**。
> V2 §27.4 新增 Ledger、Projection Checkpoint、TDengine、NATS、WebSocket 等场景；源文档
> 没有给出全部演练命令、阈值和排期，需在演练前补齐。

## 症状

本页对应的不是生产事故，而是受控演练中主动注入的异常：

- 杀 Raft Leader / 杀整机；
- Kafka Broker 挂 1/2 台、Consumer Rebalance；
- MySQL 主从切换、半同步退化、旧主隔离；
- Redis/Flink/Push Node 故障；
- Mark 高频更新、强平风暴、ADL 批量执行；
- 头部币对/单用户热点、WebSocket 重连风暴。

## 影响

预期影响必须被限制在演练环境/受控窗口；生产演练需按变更流程审批。演练旨在验证：

- 不丢已 commit 数据、不重复成交/结算；
- 故障恢复时间、RPO/RTO；
- 水位/幂等/fencing/对账是否有效；
- 容量余量与降级能力。

## 止血

- 演练前定义回滚/中止条件与止血开关（停止注入、隔离节点、暂停流量）；
- 演练中监控水位、lag、fsync、快照、Leader 变更、资金不平、风险延迟；
- 若出现非预期资金差异/重复成交/错误强平，立即中止演练并按生产事故流程处理。

## 根因定位

演练后定位：

- 哪个假设被证伪（顺序、水位、幂等、fencing、事件发布、对账）；
- 恢复时间与数据丢失是否符合预期；
- 是否出现测试清单未覆盖的路径；
- 容量瓶颈（CPU/内存/GC/fsync/Snapshot/网络）；
- 监控/告警是否及时。

## 恢复步骤

按源文档 §30.3 与评审 §五 分场景执行：

- **订单/资金**：同一用户并发下单争用余额、200 笔边界、冻结/订单/Outbox 原子性、撤单与成交
  竞争、手续费差额释放、钱包转入/转出重复与失败补偿；
- **Kafka/JRaft**：256 Group 创建/恢复/Leader 分布/心跳/快照/fsync 压测；单节点/机架/可用区
  故障、Leader 切换、旧 Leader fencing；Kafka 重复消费/Offset 回退/Business Apply Offset
  连续推进；四水位关系验证；成交 Outbox 在 Leader 崩溃和 Snapshot 恢复后不丢不重；
- **Settlement**：同 userId 跨 256 币对顺序与 Cross Pool 竞争；热点用户/高并发/DB shard
  热点/连接池耗尽；买卖双方一边成功一边失败；DB 提交后 Offset 提交前崩溃；Ledger/
  Reservation/Position/Cross Pool/账户余额对账；
- **Risk/Liquidation/ADL**：Mark 过期/异常跳变/来源不足/跨源偏离；Risk Monitor 重启重建、
  全量校验漂移；同用户多币对 Cross 触发不重复并发清算；逐仓不得动用其他仓位保证金；
  梯度减仓部分成交/零成交/滑点超限/风险率反升；强平重复事件/租约过期/旧 Worker fencing；
  保险基金扣减幂等/穿仓复算；ADL 版本变化/排名可复现/候选人不足；
- **Market/Flink/Redis/Push**：行情源断线/延迟/错误价格/恢复；Index/Mark 版本单调；
  风险引擎不消费 stale；Trade Kline 同毫秒/乱序/迟到/重复/history 修正；Flink Checkpoint
  恢复/重放/Redis 版本保护；REST 与 Redis Kline 拼接；WS 断线重连/快照校准/慢客户端/
  Node 扩容；256 币对/所有周期/行情突发/头部倾斜；
- **评审 §五 专项**：256 Group×3 副本、节点数逐步加负载；Kill Leader/Kill 整机；
  Kafka Broker 挂 1/2 台；MySQL 主从切换/半同步退化/旧主隔离；Redis/Flink/Push 故障；
  极端行情；头号币对/单用户热点/同用户跨 256 币对；WebSocket 1M/5M 连接与重连风暴。

## 验证

- 无已 commit 数据丢失、无重复成交/重复结算；
- 四水位关系正确、用户连续水位不跳跃；
- 旧 Leader/旧主被 fencing；
- 对账一致；
- 记录恢复时间、RPO、RTO、容量数据；
- 压测报告至少包含 §30.4 的维度（不得只给 TPS）。

## 事后改进

- 记录演练范围、注入场景、结果、问题、修复项；
- 更新容量/SLO、测试清单、runbook；
- 未通过的场景不得进入生产验收；
- 对设计缺口补 ADR/文档，再改实现。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0、§10、§11、§14。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §22、§25.3、§27.4、§29。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §20.2、§30.2、§30.3、§30.4。
- 评审意见 V1：`contract_architecture_review_v1.md` §五、§六。
- 现有 Wiki：`06-runbooks/README.md` 历史待办。
