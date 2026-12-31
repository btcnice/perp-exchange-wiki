---
status: draft
owner: TBD
updated: 2026-12-31
---

# Runbook: Mark Price 不健康与强平暂停（V2）

> 本页按 `templates/runbook.md` 编写。V2 中 Risk Monitor 消费 Ledger 事件 + Mark Price，
> Liquidation Engine 的强平指令必须经 Ledger 校验/Apply；Mark 不健康时是否暂停自动强平或
> 使用备用源/保护价格仍需风险规则明确。具体健康阈值、熔断规则和紧急保护策略
> 必须由风险委员会/业务规则定义；源文档只给出原则。

## 症状

- Index/Mark 来源心跳超时、时间戳过期、有效来源不足；
- 跨源偏离、价格跳变、`sourceHealth=DEGRADED/UNAVAILABLE`；
- Mark Price 长时间不更新；
- 风险快照延迟、基于 Mark 的强平判断可能误触发。

## 影响

- 基于过期/异常 Mark Price 的强平可能错误；
- 风险快照、未实现盈亏、保证金/强平判断不一致；
- 自动清算可能在不健康行情下扩大损失；
- 对用户风控/资金安全造成直接影响。

## 止血

1. 停止基于过期/异常 Mark Price 的新自动清算判断；
2. 相关 Liquidation Case 进入 `PAUSED_MARKET_UNHEALTHY`，保持可审计；
3. 限制新增风险（是否全局/按 symbol/按用户由规则决定）；
4. 告警并联系风险/业务负责人；
5. 不使用 stale 价格继续触发强平；不把 Last Price 当作 Mark Price 替代。

## 根因定位

- 检查外部源心跳、时间戳新鲜度、最低有效源数、权重/偏离过滤；
- 检查 Index Engine/Mark Engine 算法版本、最大偏离保护；
- 检查 Kafka `index-price`/`mark-price` 消费、版本单调；
- 检查 Risk Monitor 是否消费 stale 价格、风险快照延迟；
- 检查配置变更/行情源恢复策略。

## 恢复步骤

1. 确认行情源恢复、有效来源数达标、价格版本恢复正常；
2. 重新评估被暂停的 Liquidation Case；
3. 由业务规则决定是否恢复自动清算、恢复节奏；
4. 恢复后重新计算风险快照并校验；
5. 记录恢复时点、价格版本、受影响用户/Case。

## 验证

- Index/Mark 来源健康、版本单调、延迟正常；
- 风险引擎不消费 stale 价格；
- 被暂停 Case 状态与审计记录完整；
- 恢复后强平判断与回放一致；
- 无因 stale Mark 触发的错误强平。

## 事后改进

- 明确 Mark Price 健康判定、熔断、紧急保护策略；
- 定义 Risk Monitor 的 SLA 与告警；
- 演练行情源断线、延迟、异常价格、跨源偏离；
- 评审 P0-9 要求的 Mark 到风险快照延迟 SLA；
- 更新 runbook 与参数配置。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §11.1–§11.2、§16、§17、§25.3、§29.5。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §25.2–§25.3、§29.3、§30.2、§30.3。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-9、P0-10、§五。
