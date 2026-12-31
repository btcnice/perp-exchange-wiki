---
status: approved
owner: TBD
updated: 2026-12-31
adr: ADR-0007
---

# ADR-0007: 动态新增币对与 Group 生命周期

> **V2 状态：继续有效并扩展。** V2 §26.3 在动态新增 Matching Group 之外，增加 Market Data /
> TDengine 子表、Index/Mark 算法配置、NATS ACL 等步骤；Ledger Group 由用户路由，不随 symbol
> 新增。配置版本化仍需另行确认（见本 ADR 的说明）。

## Context

架构基线 V1.1 §19.1「已确认的业务选择」明确：**新增币对动态创建 Group，不重启撮合机器**。
§16 给出了控制面创建 Group、独立存储、幂等创建、健康检查和切换 ACTIVE 的流程。

源文档 §1.3 的核心原则与 §11.3 还描述了规则版本化；但「配置版本化」没有出现在 §19.1 与
「最终架构基线」的已确认清单中。本 ADR 只固化「动态新增币对」的已确认部分，不把配置版本化
一并批准。

## Options

- **方案 A（已确认）**：控制面动态创建/启动 Group，不重启撮合机器；每个 Group 独立存储；
  Group 创建命令幂等；成员变更/扩容/迁移由控制面编排。
- **方案 B（源文档约束）**：每次新增币对重启撮合机器；生产手工修改 peer 配置。
  源文档明确不采用这些做法。

## Decision

采用方案 A：

1. 新增币对动态创建 JRaft Group，不要求重启三台撮合机器；
2. 动态流程：创建 symbol 配置及版本 → 分配固定 Kafka Partition → 生成 groupId/peer 与独立
   存储目录 → 三台机器启动 Group Node → 健康检查/Leader 选举 → 初始化空订单簿 → 检查
   Kafka 路由 → 各服务确认配置版本已加载 → 状态从 INITIALIZING 切为 ACTIVE；
3. 每个 Group 使用独立存储目录；三台机器的 Group Node 使用相同 groupId/peer 配置，但各自
   本地独立存储；
4. Group 创建命令必须幂等；控制面处理部分机器启动失败、重试、回滚和状态恢复；
5. Kafka Partition 采用预留映射，避免临时扩 Partition 造成 key 路由变化；
6. Leader 分布应均衡；同一 Group 不建议随意塞多个高流量币对，高流量币对独立 Group；
7. Group 成员变更、节点扩容、数据迁移、Group 创建和销毁必须由控制面编排，不能人工在生产
   机器上手工改 peer 配置。

## Consequences

- 动态新增币对依赖配置版本、稳定 Partition 映射、Group 元数据和健康检查；这些配套机制仍需
  按 `01-domain/config-and-symbol-rules.md`、`02-architecture/kafka-topics.md` 等 draft 文档
  继续设计和评审；
- **规则版本化/配置版本化不在本 ADR 的批准范围内**：源文档虽有描述，但未列入已确认清单，
  需另行确认；在此之前相关文档保持 draft；
- 正式 Symbol Config、Risk Tier、Fee Config 仍是待确认参数；
- 12 个币对规则的 qty_step、ADA 精度、合约乘数等仍需核实；
- 目标已由 ADR-0014 改为 256 币对/256 Partition 一币对一分区；Matching 路由由 Matching
  Gateway 承担（ADR-0015）。Broker/副本/Leader 布局、Group 数、存储/压测容量仍需确定；
- Q10 的 Gateway ACK/Offset/fencing、Q11 的 Outbox 路线 A/B、Q30 的最终 Topic 决议仍待冻结；
  P0-10 的容量/多 AZ 问题仍需解决。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §1.3、§11.3、§16、§19.1、§19.4、§21.4、§21.5。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-3、P0-10、P1、§四。
