---
status: approved
owner: lead
updated: 2027-01-01
requirement_status: Frozen
requirement_source: V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md
module: V1 / Cross-module invariants
---

# V1 需求基线 · 关键实现不变量

> 需求状态：**Frozen**。V1 需求基线；Code Review Checklist。

## 12. 关键实现不变量（Code Review Checklist）

实现和 Code Review 时至少检查：

-   [ ] 资金、仓位只有 Ledger 能权威修改。
-   [ ] Matching 只产生撮合事实，不直接记用户账。
-   [ ] Risk Engine 只产生候选，不直接执行强平。
-   [ ] LS 不伪造 Ledger 业务状态，不自行解除强平保护。
-   [ ] 同一强平 scope 在 Ledger 中最多一个活动任务。
-   [ ] 同一候选事件重试使用同一个 requestId / commandId。
-   [ ] Ledger 创建任务、保护、幂等记录和 Outbox 同一次 Apply。
-   [ ] Result 与 Business Event 均由 Ledger Outbox 发布。
-   [ ] Raft Apply 不读取本地时钟、缓存或外部可变状态。
-   [ ] Mark Price 快照在命令提案 admission
    时校验；执行订单前再次取最新有效价格。
-   [ ] Cross 快照覆盖当前全部有效仓位，并绑定账户/仓位版本。
-   [ ] Matching Outbox 只确认连续已发布 sequence。
-   [ ] 下游按 eventId 幂等，不能依赖 at-most-once。
-   [ ] Kafka Offset、Raft Commit、Raft Applied、业务 Apply watermark
    不混淆。
-   [ ] 金额/价格/数量禁止 float/double。
-   [ ] 任何 FAILED / timeout 不得被误解释为强平义务解除。
-   [ ] 服务恢复完成前不对外宣称已恢复可服务。

## 来源

- V1 需求基线：`V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md`（2027-01-01）。
