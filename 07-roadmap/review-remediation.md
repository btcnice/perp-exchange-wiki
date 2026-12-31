---
status: draft
owner: TBD
updated: 2026-12-31
---

# 评审意见 V1 · 修正路线

> 来源：评审意见 V1 §六「建议的修正路线」。
> **V2 更新**：V2 重构稿部分回应了 P0（Ledger 权威、复式 Ledger Entry、Position B、资金费
> Engine 等）；V2 已由 ADR-0020 冻结，本路线保留为 P0 检查表，具体 V2 实施顺序见
> [v2-implementation.md](v2-implementation.md)。
> 评审的结论是：逻辑架构方向正确，但在补齐 P0 之前，不能据此判断能扛住
> 1 亿用户 / 500 币对的高并发高可用（评审时目标；2026-12-31 已改为 256 币对，ADR-0014）。
> 详细问题见
> [../09-open-questions/review-p0.md](../09-open-questions/review-p0.md)。

## 阶段 0（开发前必须做）

1. 下单/撤单已合并（ADR-0014：`ledger.user-command`）；确定 `commandType`、symbol 命令顺序与命令全集；
2. Matching Gateway 方向已定（ADR-0015）；冻结 ACK/Offset/fencing；
3. 撮合事件 Outbox/事件 ID 原则已定（ADR-0016）；冻结路线 A/B 与恢复协议；
4. 用户串行、`userSequence` 由 Ledger Apply 生成（ADR-0009/0017）；用户库单一写者由 V2
   Ledger 模型承担（待确认）；
5. 补资金费率、复式记账、舍入规则；
6. 定正式 Risk Tier、强平、ADL、保险基金参数；
7. 定 NFR/SLO/容量输入，补 256 Group 部署核算。

## 阶段 1（核心上线前）

- 256 币对/256 分区一币对一分区下的路由/热点隔离（评审原建议 512/1024；2026-12-31 已决定，
  见 ADR-0014）；
- 强平/ADL/保险基金全链路测试；
- 用户热点、跨币对、对账、故障注入；
- MySQL/Kafka/JRaft 多 AZ/DR 设计；
- 安全/合规/KYC/API/私有行情频道。

## 阶段 2（规模验证）

- 256 Group 压测；
- 1 亿注册用户容量模型，按 DAU / 峰值在线 / 交易活跃度；
- 灰度上线、限流、降级、混沌演练。

## 一句话结论

评审原文：

> 这套架构的**一致性思考是过硬的**，但「能抗高并发高可用」目前是**设计意图**，
> 不是**可证明结论**；在上线前必须补 P0 的顺序/事件/记账/资金费率/容量验证，
> 并明确功能边界与合规范围。

## 来源

- 评审意见 V1：`contract_architecture_review_v1.md` §六、§五。
- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0、§10–§14。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §27–§30。
