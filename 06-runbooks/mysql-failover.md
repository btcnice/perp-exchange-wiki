---
status: draft
owner: TBD
updated: 2026-12-27
---

# Runbook: MySQL 主从切换

> 本页按 `templates/runbook.md` 编写。源文档只给出原则，未给出具体命令和阈值。
> 注意：半同步复制不等于严格 RPO=0。

## 症状

- MySQL 主库不可用/复制中断；
- 半同步退化、从库延迟/不一致；
- 旧主仍可写、双主风险；
- 应用连接池报错、事务失败；
- Outbox/Ledger/SettlementRecord 对账异常。

## 影响

- 资金权威库不可用会导致下单/结算/查询失败；
- 主从切换可能丢失未同步事务（半同步不是 RPO=0）；
- 旧主继续写入会造成双主/数据分叉；
- Outbox/账户/流水/SettlementRecord 可能出现不一致。

## 止血

1. 隔离旧主，防止双主写入；
2. 使用 Epoch/Fencing 或等效机制阻止旧主继续接收写入；
3. 核对 GTID 集合，确认候选新主包含应保留事务；
4. 暂停相关写入/消费（视影响范围），避免不一致扩大；
5. 保留故障时点、GTID、事务日志、Outbox/Ledger 对账证据。

## 根因定位

- 检查主从复制状态、半同步退化原因、GTID 差异；
- 检查磁盘/网络/连接池/慢查询/锁等待；
- 检查旧主是否仍有写入；
- 检查应用连接池切换是否完成；
- 检查事务提交/Offset 提交边界。

## 恢复步骤

1. 确认应保留事务与 GTID 集合；
2. 确认新主包含应保留事务；
3. 旧主隔离与 fencing；
4. 应用连接切换到新主，连接池恢复；
5. 对 Outbox、Ledger、SettlementRecord 和账户余额做一致性检查；
6. 视丢失/不一致情况按差错处理流程补偿（政策待定）；
7. 恢复写入与消费，逐步放量。

## 验证

- 新主可写、复制正常；
- 旧主不能写入；
- 应用连接池恢复；
- Outbox/Ledger/SettlementRecord/账户余额对账一致；
- 结算/订单链路恢复；
- 记录实际 RTO/RPO 与数据丢失量。

## 事后改进

- 明确半同步 RPO 的诚实说明与业务影响；
- 补齐 GTID、旧主隔离、连接池、主从切换演练；
- 评估多 AZ/DR、备份恢复；
- 检查虚拟分片迁移/扩容方案；
- 更新 runbook 与 SLO。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §15.5、§30.2、§30.3。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-10、P1、§五。
