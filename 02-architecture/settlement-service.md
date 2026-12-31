---
status: draft
owner: TBD
updated: 2026-12-31
---

# 结算职责（V2：收敛到 Ledger）

> **V2 架构（2026-12-31 同步，待冻结）**：V2 不再有独立的 Settlement Service 直接写用户
> MySQL 仓位。结算收敛为 Trade Fanout/Router、Ledger Trade Ingestor、Settlement Coordinator、
> MySQL Projector 四个逻辑职责；最终结算边界是 Ledger Apply（V2 §15）。V1.1 的独立
> Settlement Service 设计对应 ADR-0004，已 deprecated。

## 1. V2 角色（§15.1）

- **Trade Fanout / Router**：消费 `matching.execution-event`（Q30 建议，ADR-0018 draft）中的
  Trade/OrderLifecycle，将一笔 Trade 拆成 Maker/Taker 两个 Posting，路由到对应 Ledger Shard；`matching.depth` 不进入结算；
- **Ledger Trade Ingestor**：将 Posting 变成 Ledger Command；
- **Settlement Coordinator**：跟踪双方完成、重试、对账；
- **MySQL Projector**：消费 Ledger Settlement Event 写历史记录。

这些模块可以部署在 Ledger 服务内部，但逻辑职责仍需分开。

## 2. 成交拆分与双方最终一致（§5.2、§15）

```text
Trade Fact
  └── Trade Fanout
        ├── tradeId:makerUserId  Posting
        └── tradeId:takerUserId  Posting
```

- 每个 Ledger Shard 独立 Apply、幂等、可重试；
- Settlement Coordinator 跟踪 `PENDING → MAKER_DONE / TAKER_DONE → BOTH_DONE`；
- 一方失败时重试失败方，不重复结算成功方；
- 不是跨用户强原子事务，而是两个用户本地状态机的最终一致；
- 对账任务发现长期单边未完成 Trade；
- V2 §29.3 第 14 条仍询问是否接受短暂一边完成、一边重试。

## 3. Posting 与结算内容（§15.2）

每个用户侧 Posting 至少包含：

- tradeId、postingId、userId、symbol；
- orderId、side、positionSide、positionAction；
- fillPrice、fillQty、quoteQty；
- maker/taker、feeRate、feeAmount、feeAsset；
- matching group、raftTerm、raftIndex、symbolSequence；
- orderVersion、reservationId、configVersion。

Ledger 结算前校验：订单存在、用户匹配、累计成交量不超订单数量、tradeId 未处理、
positionSide/action 合法、Reservation 余额充足、positionVersion 合法。

部分成交（§15.3）：已成交部分按实际 fillQty 结算；对应保证金预留转持仓保证金/占用；
实际手续费按成交身份计算；未成交 leavesQty 的 reservation 继续存在；收到撮合撤单/IOC 终态
后释放剩余 reservation。

## 4. 用户内串行、用户间并行

- 同一 userId 的所有写命令路由到同一 Ledger 分片，并按用户序列/分片日志顺序 Apply；
- 不同用户可分布到不同 Shard/Group 并行；
- 同一 Group 内若状态机单线程 Apply，不同用户也可能共享 Group Apply 瓶颈；分片数量和批量
  策略需压测；
- 单热点用户不能靠多线程并发写突破用户内顺序；
- Q12 已由 ADR-0009 决议：按用户串行、用户间并行，不额外引入跨币对全局排序；
- V2 §29.1 第 5 条仍询问订单/成交/资金费/强平事件是否全部全局串行、跨 Topic 合流机制。

## 5. MySQL Projection

- Ledger 结算成功后产生 Ledger Event Outbox；
- Projector 消费 Ledger 已提交事件，按 eventId 和 `(ledgerGroupId, ledgerIndex, eventOrdinal)`
  幂等写入 MySQL；
- MySQL 事务提交成功后才推进 `AdvanceMysqlProjectionCheckpoint`；
- MySQL 投影不反向写 Ledger；
- 强一致查询走 Ledger Query API 或带 `ledgerVersion` 的投影并判断追平；
- 详见 [data-architecture.md](data-architecture.md)、[ledger-cluster.md](ledger-cluster.md)。

## 6. 故障恢复（§25.3）

- Trade 只结算一方：Coordinator 重试另一方，对账告警；
- Ledger Leader 切换：从 committed log/Snapshot 恢复，旧 Leader fencing；
- Ledger 已 Apply、Kafka ack 前宕机：Outbox 重发，下游按 eventId 幂等；
- MySQL 不可用：Ledger 继续按自身持久化运行，Projector backlog 增长，恢复后补投影；
- 不能只在 JVM 内存中保存结算完成状态；
- 详见 [../06-runbooks/settlement-crash-recovery.md](../06-runbooks/settlement-crash-recovery.md)。

## 7. 评审缺口进展

- Q21 用户库多写者：V2 中 OMS/风控/强平不再直接写用户 MySQL；Ledger 唯一写状态，MySQL
  Projector 只写投影，该问题由 V2 架构解决（仍需确认 Ledger 命令边界与投影只读）；
- P0-5 跨币对全局排序：顺序部分已由 ADR-0009 决议；V2 仍保留 `userSequence`/跨 Topic 合流
  的开放项（V2 §29.1 第 5 条）；
- P0-7 复式记账：V2 有 Ledger Entry/debit-credit，但完整科目表仍待确认；
- P0-8 舍入：仍未决；
- P0-10 MySQL 容量/主从：V2 将 MySQL 定位为历史投影，但物理分片/容量/主从 RPO 仍待设计；
- V2 §29.3 第 15 条：结算是否由 Ledger 本身完成？建议 Ledger Apply 是最终边界。

## 8. 待决策

- V2 是否冻结（Q33）；
- Trade 双边最终一致是否可接受（V2 §29.3 第 14 条）；
- Ledger 是否作为最终结算边界（建议是）；
- userSequence 分配与跨 Kafka Topic 合流（V2 §29.1 第 5 条）；
- 复式记账科目、舍入、资金费结算（Q13/Q14/Q4）；
- MySQL Projection 强一致要求（V2 §29.2 第 11 条）；
- Settlement Coordinator 的持久化、重试、fencing 与对账；
- 热点用户/热点 Ledger Group 的吞吐。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0–§10、§12、§14。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §5.1–§5.2、§6.4、§14.3、§15、§25、§29。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-5、P0-7、P0-8、P0-10、P1、§四。
- 用户决议：2026-12-27（Q12，ADR-0009）；2026-12-31（ADR-0014/0015/0016/0017/0018）。
- 相关：ADR-0004（deprecated）、ADR-0009、ADR-0010。
