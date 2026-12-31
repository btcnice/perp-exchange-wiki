---
status: draft
owner: TBD
updated: 2026-12-31
---

# Runbook: Redis 缓存与风险状态重建（V2）

> 本页按 `templates/runbook.md` 编写。V2 中 Ledger 是资金/仓位权威，Redis 只做可重建
> 缓存；Risk Monitor 从 Ledger 快照/事件 + 最新健康 Mark 重建风险索引。源文档只给出
> 原则，未给出具体命令和阈值。

## 症状

- Redis 不可用、数据丢失、旧版本覆盖新状态；
- 行情/查询缓存为空或版本倒退；
- Push 路由/订阅信息丢失；
- Risk Monitor 重启、内存风险状态丢失或与权威数据漂移；
- 全量校验发现版本缺口/漂移。

## 影响

- REST 行情/历史 Kline/当前 Kline 可能降级；
- Push 订阅/路由需要重建，客户端可能需要重连；
- 风险内存状态缺失可能导致漏判/延迟；
- 资金与仓位权威仍在 MySQL；Redis 丢失不直接改变余额/仓位。

## 止血

1. 确认资金/仓位权威未受影响；
2. 行情 REST 可降级到历史库/价格服务；
3. Push 客户端重连并重新订阅、REST 快照校准；
4. 停止依赖旧风险内存状态的自动动作，改用全量校验/重建；
5. 不使用 Redis 锁单独作为资金/清算 fencing。

## 根因定位

- 检查 Redis 集群故障/内存/淘汰/TTL；
- 检查缓存更新版本单调性（Lua 比较版本）；
- 检查行情事件流是否可重放；
- 检查 Risk Monitor 的输入版本（account/position/reservation/mark/risk config）；
- 检查全量校验差异范围与用户分片。

## 恢复步骤

1. 行情缓存从行情事件流/历史库重建；
2. 受影响的 Kline/Ticker/Depth 从对应事件/历史库补齐；
3. Push 路由/订阅元信息按节点重新注册，客户端重连+快照校准；
4. Risk Monitor 按 user shard 全量扫描账户、仓位、Reservation，重建用户风险状态；
5. 校验版本一致性，修复漂移；
6. 逐步恢复自动风险/推送功能。

## 验证

- 缓存版本单调，重放旧消息不覆盖新快照；
- REST 历史 Kline 与当前 Kline 拼接无缺口/无重复；
- Push 订阅恢复、快照校准正确；
- 风险快照版本一致、全量校验无漂移；
- 资金/仓位/账本未因缓存故障变化；
- 不消费 stale Mark/Index。

## 事后改进

- 明确 Redis Key owner/TTL/淘汰/重建来源；
- 补 Redis 故障、推送重连、Flink 重放演练；
- 定义风险全量校验频率与差异处置；
- 评估 Redis/Push 多 AZ/DR 与容量；
- 更新 runbook 与监控告警。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §16、§22.3、§23、§24、§25.3、§27.4。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §22.5、§27、§28.3–§28.4、§30.2、§30.3。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-9、P0-10、P1、§五。
