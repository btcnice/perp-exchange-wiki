---
status: draft
owner: TBD
updated: 2026-12-31
---

# 评审意见 V1 · 修正路线

> 来源：评审意见 V1 §六「建议的修正路线」。
> **V2 更新**：V2 重构稿部分回应了 P0（Ledger 权威、复式 Ledger Entry、Position B、资金费
> Engine 等），但 V2 自身仍待冻结；本路线保留为 P0 检查表，具体 V2 实施顺序见
> [v2-implementation.md](v2-implementation.md)。
> 评审的结论是：逻辑架构方向正确，但在补齐 P0 之前，不能据此判断能扛住
> 1 亿用户 / 500 币对的高并发高可用。详细问题见
> [../09-open-questions/review-p0.md](../09-open-questions/review-p0.md)。

## 阶段 0（开发前必须做）

1. 下单/撤单已合并（ADR-0008）；确定 `commandType`、symbol 命令顺序与命令全集；
2. 明确 Matching Consumer 与 Raft Leader 的关系；
3. 设计撮合事件的可恢复发布机制和 fencing；
4. 确定用户库单一写者（用户串行/用户间并行已由 ADR-0009 决议）；
5. 补资金费率、复式记账、舍入规则；
6. 定正式 Risk Tier、强平、ADL、保险基金参数；
7. 定 NFR/SLO/容量输入，补 500 Group 部署核算。

## 阶段 1（核心上线前）

- 256 分区下的多 symbol 路由/热点隔离（评审原建议 512/1024；2026-12-27 已决定 256，见
  ADR-0008）；
- 强平/ADL/保险基金全链路测试；
- 用户热点、跨币对、对账、故障注入；
- MySQL/Kafka/JRaft 多 AZ/DR 设计；
- 安全/合规/KYC/API/私有行情频道。

## 阶段 2（规模验证）

- 500 Group 压测；
- 1 亿注册用户容量模型，按 DAU / 峰值在线 / 交易活跃度；
- 灰度上线、限流、降级、混沌演练。

## 一句话结论

评审原文：

> 这套架构的**一致性思考是过硬的**，但「能抗高并发高可用」目前是**设计意图**，
> 不是**可证明结论**；在上线前必须补 P0 的顺序/事件/记账/资金费率/容量验证，
> 并明确功能边界与合规范围。

## 来源

- 评审意见 V1：`contract_architecture_review_v1.md` §六、§五。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §27–§30。
