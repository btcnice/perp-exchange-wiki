---
status: draft
owner: TBD
updated: 2026-12-27
---

# 数据架构、分库分表与数据保留

> 本页整理架构基线 V1.1 的表清单、数据库分层、用户分片路由与数据保留建议。
> 各领域字段与事务语义见 `01-domain/`；完整 DDL 以架构基线
> §13、§22.6、§23.3、§24.2、§24.4、§25.5、§26.6、§29 为来源。

## 1. 数据库分层（§21.3）

源文档建议按写入一致性和访问模式分域：

1. 用户交易库：账户、仓位、reservation、ledger、结算记录；按 user shard 分片；
2. OMS 订单库：订单主记录、订单状态、用户活动订单计数；按 user shard 或订单域分片，
   资金冻结事务所需记录必须与账户数据同库同事务；
3. 配置库：币对规则、风险档位、费率、版本发布记录；规模小，强一致发布控制；
4. 撮合本地持久化：JRaft 日志、元数据、快照、可恢复事件 Outbox；按 group 独立目录和磁盘隔离；
5. 行情历史库：K 线、成交归档、价格审计；按 symbol/time 分区或使用时序数据库/列式分析存储；
6. 风控/爆仓库：风险快照可重建；Liquidation Case、执行记录、ADL 排名快照和保险基金账本必须
   持久化；
7. 分析仓库：ODS/DWD/OLAP 用于报表和历史分析，不允许回写交易权威状态。

## 2. 表清单（源文档 §13 等）

### 2.1 OMS / 订单域

- `contract_order`：order_id、client_order_id、user_id、symbol、side、position_side、
  position_action、margin_mode、leverage、order_type、time_in_force、price、orig_qty、
  executed_qty、leaves_qty、status、reject_reason、配置版本、created_at/updated_at；
  建议唯一键 `UNIQUE(order_id)`、`UNIQUE(user_id, client_order_id)`；
- `contract_order_counter` / `contract_user_order_counter`：user_id、open_order_count、version；
- `contract_margin_reservation`：reservation_id、user_id、symbol、position_side、margin_mode、
  order_id、reservation_type、original/remaining/consumed/released_amount、status；
- `outbox_event`：event_id、aggregate_type/aggregate_id/aggregate_seq、event_type、topic、
  message_key、payload、status、claim_owner/claim_token/lease_until、retry_count、
  created_at/published_at。

### 2.2 Matching 域

- `matching_event_outbox`（或等价可靠事件日志）：event_id、raft_group_id/symbol、raft_term、
  raft_index、symbol_sequence、event_type、payload、publish_status、created_at/published_at；
- `matching_group_metadata`：group_id/symbol、peers、storage_path、current_config_version、
  status、leader_endpoint、created_at/updated_at；
- `symbol_partition_mapping`：symbol、topic、partition_id、mapping_version、status。

### 2.3 Settlement / Account 域

- `contract_account`：user_id、margin_asset、available_balance、frozen_balance、version；
- `cross_margin_account`：user_id、margin_asset、cross_balance、order_margin_used、
  position_im_used、version；
- `contract_position`：user_id、symbol、position_side、margin_mode、position_qty、entry_price、
  isolated_margin、leverage、realized_pnl、version；唯一键
  `(user_id, symbol, position_side)`；
- `contract_account_ledger`：ledger_id、user_id、asset、business_type、business_id、
  delta_available、delta_frozen、balance_after_available、balance_after_frozen、
  event_id、created_at；
- `contract_position_ledger`：ledger_id、user_id、symbol、position_side、trade_id、qty_delta、
  entry_price_before/after、realized_pnl、fee、funding_fee、event_id、created_at；
- `trade_settlement_record`：settlement_id、trade_id、user_id、symbol、settlement_type、
  status、source_event_id、config_version、created_at/completed_at；
- `user_settlement_sequence`（若采用显式用户序号）：user_id、next_sequence、
  applied_sequence、version；必须由统一入口分配和推进，且不能跳过失败/未完成事件；
- `transfer_record`：transfer_id、user_id、direction、amount、status、wallet_event_id、
  created_at/updated_at。

### 2.4 风险 / 清算 / ADL 域

- `risk_user_snapshot`、`risk_position_snapshot`（见架构基线 §22.6）；
- `liquidation_case`、`liquidation_position`、`liquidation_order`、`liquidation_execution`
  （见 §23.3）；
- `insurance_fund_account`、`insurance_fund_ledger`、`liquidation_loss_record`（见 §24.2）；
- `adl_case`、`adl_ranking_snapshot`、`adl_execution`（见 §24.4）。

这些表按 userId 维度分片；保险基金是平台级账本，单独管理。

### 2.5 行情域

- `market_source_config`、`index_price_snapshot`、`mark_price_snapshot`、
  `market_trade_archive`、`market_kline`、`market_algorithm_config`（见 §25.5、§26.6、§29.2）。

## 3. 用户分片路由

架构基线 §21.2、§29.1：

- 建议建立 1,024 或 2,048 个逻辑 user shard ID（示例，非最终容量结论）；
- `virtualShard = hash(userId) % VIRTUAL_SHARD_COUNT`；
- 维护 `virtual_shard_mapping(virtual_shard_id -> db_cluster/db/schema/table_group, epoch)`；
- 物理扩容时迁移一部分虚拟分片，不改变用户逻辑 shard ID；
- 同一 userId 的账户、仓位、全仓池、reservation、ledger、settlement_record 必须路由到同一
  逻辑用户分片；
- 路由表由配置/控制面发布，应用本地缓存带 epoch；迁移期间要有双写/停写/校验/切流策略；
- 不能在生产环境直接改变 hash 模数导致用户跨库漂移。

## 4. 数据保留

架构基线 §29.4：

| 数据 | 保留建议 | 说明 |
|---|---|---|
| 当前账户/仓位 | 生命周期 | 权威热数据，按用户分片备份 |
| Account/Position Ledger | 按法规和审计要求长期保留 | 不可变事实，归档不能丢 |
| 订单/成交明细 | 按业务/法规长期保留 | 热冷分层，历史查询走归档/OLAP |
| Kafka 订单命令 | 满足故障重放和审计窗口 | 不替代 DB 和 Raft 日志 |
| Kafka 行情 Tick | 按回放和分析需求保留 | 高吞吐需容量预算 |
| Kline | 长期保留 | 历史库/时序库/对象存储归档 |
| Risk Snapshot | 保留近期和审计抽样/触发快照 | 普通实时快照可 TTL，触发清算快照必须留证据 |
| Liquidation/ADL Case | 长期审计保留 | 包含输入版本、排名和执行结果 |
| WebSocket Session | 短 TTL | 可重建的连接状态 |

源文档明确：数据保留时长需由合规、司法辖区、产品和审计要求确定，不能在技术文档里替代
法律政策。

## 5. 幂等/状态清理的 P1 缺口

评审意见 V1 P1：

- 状态机里的 eventId 去重集合、`trade_settlement_record`、outbox 表会无限增长；
  必须定义保留窗口、快照后裁剪、按业务水位清理的规则，否则 500 Group / 1 亿用户下会撑爆
  内存和数据库；
- `cross_margin_account` 冗余字段若与 `contract_account` / `reservation` 同时维护，必须有强
  不变量和事务保证；
- `contract_position` 唯一键 `(user_id, symbol, position_side)` 与 `margin_mode` 的冲突需明确；
- `contract_user_order_counter` 的计数必须由唯一事件源/幂等键更新并对账；
- 用户 200 笔活动订单、Outbox、Ledger、SettlementRecord 的归档和索引规模需压测。

## 6. 不变量

- 同一 userId 的资金相关数据同逻辑分片；
- 账户/仓位/ledger/outbox 的写入事务边界不因全局查询需求被破坏；
- 历史成交/流水不可变、可审计；
- Kafka/DB/Raft 日志的保留策略分别定义，不能互相替代；
- 分析仓库不回写交易权威状态；
- 路由变更必须带 epoch、迁移与校验，不直接改取模。

## 7. 待决策

- 逻辑分片数、物理库数、每库表数量、索引与连接池预算；
- 虚拟分片迁移、双写/停写/切流方案；
- 订单/流水/Kafka/行情/风控/清算数据的保留时长；
- 全局订单查询索引方案；
- 历史库/OLAP 选型；
- 幂等状态/Outbox/SettlementRecord 清理规则；
- 仓库表结构与分片键的最终 DDL。

## 来源

- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §13、§21.2–§21.3、§22.6、§23.3、§24.2、§24.4、§25.5、§26.6、§29。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-7、P0-8、P1、§四。
