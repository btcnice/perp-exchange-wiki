---
status: draft
owner: TBD
updated: 2026-12-31
---

# 测试与验收规范

> **当前 V2 测试/验收标准**；[testing.md](testing.md) 已 deprecated（通用六层测试历史稿）。
> **V2 架构（2026-12-31 同步；V2 已冻结，ADR-0020）**：V2 §27.4 给出了 Ledger/Matching/Settlement/
> Liquidation/ADL/Market/TDengine/NATS/WS 的测试清单。V2 已由 ADR-0020 冻结；本页仍为
> draft，未确认的阈值/验收标准不能当作最终验收依据。本页整理 V1.1 §20.2、§30.3、§30.4、
> 评审意见 V1 与 V2 §27.4 的测试/演练要求。测试不是「跑通一次」：关键链路必须有确定性回放、
> 故障注入和对账。

## 1. 基本原则

- 每个改动有测试与可复现验证步骤（现有 AGENTS）；
- 单元测试 + 状态机回放测试 + 故障注入 + 对账测试；
- 关键路径要求确定性可复现；
- 性能结论必须给出硬件、场景、P50/P99，不允许只写「很快」；
- 所有 TPS/容量结论必须经端到端压测验证；
- 测试要覆盖至少一次投递、重复、乱序、崩溃恢复；
- 只有 `status: approved` 的文档才能作为开发依据（AGENTS）。

## 1.1 V2 Ledger / 资金测试（V2 §27.4）

- 并发下单抢同一余额，不能超额冻结；
- 重复 OrderIntent 不重复冻结；
- Ledger Apply 中途故障/Leader 切换恢复一致；
- 部分成交、撤单竞争、手续费差额释放；
- 同用户跨币对 Cross Pool 事件串行；
- 资金费重复结算不重复扣款；
- 账本平衡和账户余额复算；
- Matching Trade 重发、Ledger Posting 重发；
- Maker/Taker 一方成功另一方失败后收敛；
- Trade 顺序、symbolSequence 和 userSequence gap；
- Matching Outbox 崩溃恢复不丢成交；
- Ledger Snapshot/WAL 恢复、MySQL Projection Checkpoint 连续推进；
- Position B 多独立仓位、positionId 平仓/汇总/不隐式合并。

## 1.2 V2 Liquidation/ADL 测试（V2 §27.4）

- Mark 过期、跳变、来源不足；
- 多币对同时触发同用户 Cross Case，不重复执行；
- 旧 fencing epoch 指令拒绝；
- 梯度减仓部分成交、零成交、滑点超限、风险率反升；
- 保险基金不足、ADL 候选不足、排名复现。

## 1.3 V2 Market/TDengine/NATS/WS 测试（V2 §27.4）

- Trade 重复/乱序/迟到，Kline 不重复累加；
- Index/Mark Kline 不生成伪成交量；
- TDengine Writer 重启、恢复和 revision 修正；
- Depth sequence gap 后重拉快照；
- NATS 断线、慢消费者、Push Node 重启；
- WebSocket 重连快照校准，私有事件 cursor 补偿。

## 1.4 2026-12-31 决议验收项（决策记录 §11）

### Kafka 与路由

- 256 个 symbol 均有唯一且稳定的 Partition 映射；
- OMS、Ledger Publisher、Matching Gateway 使用一致的 symbol 路由配置版本；
- 同一 symbol 不会因配置更新同时写入旧、新 Partition；
- Partition Leader/Replica 分布、Broker 容量、热门 symbol 吞吐/积压/消费延迟经过压测和监控。

### Matching Gateway

- 明确 Gateway ACK 对应 Raft committed 还是 StateMachine applied；
- Kafka Offset 只在规定 ACK 条件满足后提交；
- Rebalance 后旧 Gateway 被 fencing，不能继续提交旧 Offset；
- Gateway 崩溃发生在 Raft 提交前、提交后 Apply 前、Apply 后 Offset 提交前，均有恢复测试；
- 重复命令通过 commandId 幂等，不会重复创建订单或重复撮合。

### Matching Outbox / Event Log

- 选择 StateMachine Outbox 或 committed Raft Log 派生方案；
- Trade/OrderLifecycle 的 eventId 唯一且确定性（`matchingGroupId+raftIndex+ordinal`）；
- `symbolSequence` 在同一 symbol 内单调递增；
- Kafka ACK 后、发布水位推进前崩溃会重发，但下游能幂等；
- Snapshot 包含订单簿、序号、游标、未发布事件等恢复数据；
- Snapshot 创建、日志裁剪、未发布事件恢复有故障注入测试。

### Ledger 用户状态

- 同一 userId 的资金、订单、仓位路由到同一 Ledger Group；
- `userSequence` 只由 Ledger Apply 生成；
- Trade Fanout 到 Maker/Taker 用户分片有独立幂等键；
- 跨 Ledger Group 双边结算的中间态、重试、对账和补偿机制明确；
- 资金费、强平等业务有清晰 cutoff/version/fencing 规则。

### 跨 Topic 与版本

- Trade 和 OrderLifecycle 统一到 `matching.execution-event`，或提供等价单一有序事实流（Q30）；
- Depth 不进入 Ledger 结算链路；
- Ledger → Matching 统一 `ledger.matching-command` 并带 orderVersion；
- 事件 schemaVersion、routeVersion 和兼容升级策略明确。

## 1.5 六层测试（历史 testing.md 摘要）

1. Unit；2. Integration；3. Property；4. Fault Injection；5. Load；6. Security。
核心公式、状态机、边界条件、消息重复/超时/节点宕机/网络分区必须有自动化验证；金融不变量
（用户总权益、买卖双方成交量、累计成交≤下单量、重复 Fill 不重复记账等）按账户模型定义并
纳入测试。详细历史草稿见 [testing.md](testing.md)（deprecated）。

## 2. OMS / 订单 / 资金

- 重复 `clientOrderId`；
- 余额不足；
- 数量步长错误、价格 Tick 错误；
- 最小名义价值不足、单笔最大数量超限；
- 用户全币对 200 笔边界并发下单；
- 下单事务提交后 Publisher 宕机；
- Kafka ACK 后 Outbox 更新失败；
- 撤单与成交竞争；
- 同一用户并发下单争用同一余额，Reservation 不超额；
- 下单冻结、订单、Outbox 同事务原子性；
- 手续费预留与 Maker/Taker 实际费用差额释放；
- 钱包转入/转出重复事件和失败补偿；
- 下单成功后撮合拒绝/部分成交/撤单的最终一致性。

## 3. Kafka / JRaft

- 同币对消息顺序；
- Consumer 重启重放；
- Raft Leader 崩溃；
- Follower 落后后追赶；
- Commit Index 与 Applied Index 差异；
- Business Apply Offset 不连续；
- Snapshot 恢复；
- 旧 Leader fencing；
- 动态新增 Group 部分节点失败；
- 成交事件发布后重启不丢、不重复结算；
- 256 Group 的创建、恢复、Leader 分布、心跳、快照、日志 fsync 压测；
- 单节点故障、机架/可用区故障、Leader 切换、旧 Leader fencing；
- Kafka 重复消费、Offset 回退、Business Apply Offset 连续推进；
- Raft Commit Index、Applied Index、Business Apply Offset、Kafka Consumer Offset 关系验证；
- 成交 Outbox 在 Leader 崩溃和 Snapshot 恢复后不丢、不重复产生业务效果。

## 4. Settlement

- 同一 Trade 重复消费；
- 同用户多币对同时成交；
- 买卖双方一边成功、一边失败；
- DB 提交后 Kafka Offset 提交前宕机；
- 用户批次中间一条失败，不能跳过推进水位；
- 全仓多个仓位共享保证金；
- 逐仓追加保证金和部分平仓；
- 开仓、平仓、反手、部分成交；
- 资金费、手续费、已实现盈亏；
- Account Ledger 与余额对账；
- 同一 userId 跨 256 币对的事件顺序与 Cross Pool 竞争；
- 一个用户热点成交、多个用户高并发、DB shard 热点和连接池耗尽；
- Ledger、Reservation、Position、Cross Pool 和账户余额对账。

## 5. Risk / Liquidation / ADL

- Mark Price 过期、异常跳变、来源不足、跨源偏离；
- Risk Monitor 重启重建、全量校验发现漂移；
- 同一用户多个币对同时触发 Cross 风险，不重复并发清算；
- 逐仓不得动用其他仓位保证金；
- 梯度减仓部分成交、零成交、滑点超限、成交后风险率反升；
- 强平 Case 重复事件、Worker 租约过期、旧 Worker fencing；
- 保险基金扣减幂等、穿仓金额复算；
- ADL 候选仓位版本变化、排名可复现、候选人不足；
- 强平/ADL/保险基金全链路测试（评审阶段 1）。

## 6. Market / Flink / Redis / Push

- 行情源断线、延迟、错误价格、恢复；
- Index/Mark 版本单调；风险引擎不消费 stale 价格；
- Trade Kline 同毫秒多笔、乱序、迟到、重复 tradeId、历史修正；
- Flink Checkpoint 恢复、Kafka 重放、Redis 版本保护；
- REST 历史 Kline 与 Redis 当前 Kline 拼接无缺口/无重复；
- WebSocket 断线重连、快照校准、慢客户端背压、Push Node 扩容；
- 256 个币对、所有周期、行情突发和头部币对倾斜压测；
- WebSocket 1M/5M 连接与重连风暴（评审 §五）。

## 7. 容量压测报告必须输出（§30.4）

不得只给一个 TPS，至少输出：

- OMS：API 请求率、订单事务 P50/P95/P99、冻结事务冲突率、Outbox 延迟；
- Kafka：每 Topic/Partition 吞吐、消息大小、Broker 磁盘/网络、复制延迟、Consumer Lag；
- JRaft：每 Group 命令率、Commit/Apply 延迟、fsync P99、Leader failover、256 Group 稳态资源；
- Settlement：每分片结算 TPS、单用户热点上限、DB 行锁等待、事务 P99、重试率；
- Risk：Mark 更新到风险快照延迟、受影响仓位数、Cross 用户聚合耗时、全量校验耗时；
- Liquidation：触发到指令延迟、指令到成交延迟、成交到结算延迟、重试和滑点分布；
- Market：外部源到 Index/Mark 延迟、价格更新频率、Kline watermark lag、迟到率；
- Push：同时连接数、订阅数、消息 fan-out/s、带宽、P99 推送延迟、慢客户端比例；
- 故障：故障恢复时间、数据丢失量（RPO）、恢复时间（RTO）、对账差异。

## 8. 必须做的压测/演练

评审意见 V1 §五：

- 256 Group、3 副本，按节点数逐步加负载；测 Group 数对 CPU/内存/GC/fsync 的影响；
- Kill Leader → 选主 + apply 补齐；Kill 整机 → 所有受影响 Group 选举；
- Kafka Broker 挂 1 台、2 台；Consumer 重平衡；
- MySQL 主从切换、半同步退化、旧主隔离；
- Redis/Flink/Push Node 故障；
- 极端行情：Mark 价格高频更新、强平风暴、ADL 批量执行；
- 头号币对流量倾斜、单用户热点成交、同用户跨 256 币对结算；
- WebSocket 1M/5M 连接与重连风暴。

## 9. 上线前验收门槛（评审阶段 0）

评审意见 V1 要求开发前先完成：

1. 下单/撤单已合并（ADR-0014：`ledger.user-command`）；确定 `commandType` 与 symbol 命令顺序；
2. Matching Gateway 方向已定（ADR-0015）；冻结 ACK/Offset/fencing；
3. 撮合事件 Outbox/事件 ID 原则已定（ADR-0016）；冻结路线 A/B 与恢复协议；
4. 用户串行、`userSequence` 只由 Ledger Apply 生成（ADR-0009/0017）；用户库单一写者由
   V2 Ledger 模型承担（Q21 待确认）；
5. 补资金费率、复式记账、舍入规则；
6. 定正式 Risk Tier、强平、ADL、保险基金参数；
7. 定 NFR/SLO/容量输入，补 256 Group 部署核算。

## 10. 安全与合规测试（待补）

- 鉴权、租户隔离、私有频道订阅；
- 密钥/凭据不落库、不进仓；
- 审计日志脱敏；
- KYC/AML、API Key、2FA、子账户、提现白名单（评审产品缺口）；
- DDoS/限流/重放防护；
- 合规数据保留与用户通知。

## 11. 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §11、§12、§14。
- 开发规范与约束汇总：`开发规范与约束-汇总.md` §8A P1-9、§10 第 24 条。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §22、§25、§27、§29。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §20.2、§30.3、§30.4、§30.5。
- 评审意见 V1：`contract_architecture_review_v1.md` §三、§五、§六。
- 现有 Wiki：`05-standards/README.md`、`AGENTS.md`。
