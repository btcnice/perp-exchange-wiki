---
status: approved
owner: lead
updated: 2026-12-31
adr: ADR-0014
---

# ADR-0014: Q8/Q9/Q31 用户命令流、256 币对与 256 分区一一映射

## Context

V1.1 的目标是 500 个币对，Q8 曾决定「下单/撤单合并同一命令流、订单入口 256 分区」；
V2 §19 又使用 `order.intent` / `order.cancel-intent` 两个 Topic，与 Q8 冲突（Q31）。

2026-12-31 的架构决策记录（Q8/Q9/Q10/Q11/Q12/Q30/Q31/Q32）明确：

- 当前目标调整为 **256 个币对**，500 币对目标已过时；
- 采用 256 个 Partition，每个币对固定映射一个独占 Partition；
- Q8/Q31 合并 OMS 发往 Ledger 的下单与撤单命令，统一为 `ledger.user-command`（Key=userId）；
- Q9 状态：已确定 256 个币对、256 个 Partition、一币对一分区。

## Options

- **方案 A（采用）**：OMS → Ledger 使用统一 `ledger.user-command`（Key=userId，NEW_ORDER/
  CANCEL_ORDER）；256 币对与 256 个 Matching 命令/事件 Partition 一一对应，Key=symbol。
- **方案 B（不采用）**：下单/撤单分 Topic；多 symbol 共用 Partition 或依赖默认 hash。
- **方案 C（过时）**：500 币对目标。

## Decision

1. 目标规模改为 **256 个币对**；此前 500 币对目标不再作为本版本设计输入；
2. OMS 发往 Ledger 的下单/撤单合并为 `ledger.user-command`，Key=`userId`，
   事件类型 `NEW_ORDER` / `CANCEL_ORDER`，建议携带 `commandId`、`commandType`、`userId`、
   `symbol`、`clientOrderId`、`orderId`、`commandSequence`、`payload`；
3. 订单入口/撮合命令主链路规划 **256 个 Partition**；
4. 每个币对固定映射一个独占 Partition；Kafka 消息 Key=`symbol`，路由由显式
   `symbol -> partitionId` 配置保证，不依赖普通 hash 后碰巧分布；
5. OMS、Ledger Outbox Publisher、Matching Gateway、事件消费者必须使用一致的 symbol 路由
   配置/路由版本；
6. 新增/下线币对、Partition 扩容或迁移必须使用迁移屏障（停旧路由写入、排空旧 Partition、
   记录最后序号/Offset、切路由版本、从新路由继续），不能直接改 hash/分区数让消息自然迁移；
7. 重复命令通过 `commandId` 或业务幂等键去重；Ledger 的权威 `userSequence` 在 Apply 时生成
   （ADR-0017）；`commandSequence` 若由 OMS 产生，只作入口顺序/重复检测依据之一；
8. 撤单到达时订单可能尚未创建、已成交、已撤销或正在撮合，Ledger 必须按订单状态机返回明确
   结果，不能只依赖 Kafka 顺序推断最终状态。

**未冻结**：多 OMS 实例并发时的用户入口排序责任/并发协议（例如 OMS 用户级串行化，或用户
命令序号配合 Ledger 校验）需要在接口协议中补齐（Q8 剩余项）。

## Consequences

- 256 币对 = 256 个 Matching Group（每 symbol 一个 Group）与 256 个固定 Partition；容量模型
  从 500 币对更新为 256，具体 Broker/副本/Leader 布局仍待压测；
- 需要维护 symbol → partition 路由清单、路由版本、迁移屏障和一致性校验；
- Q8/Q31 的方向关闭；Q9 关闭；多 OMS 并发入口排序仍 open；
- 需要更新所有原先写 500 币对/500 Group 的文档与容量数字；
- 需要更新 Topic 名称与事件 Schema（`ledger.user-command` 等）。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0、§2、§3、§9、§12、§14。
- 用户更新：2026-12-31（"这是这些 Open questions 回答"）。
- 相关：ADR-0008（deprecated）、ADR-0015、ADR-0017。
