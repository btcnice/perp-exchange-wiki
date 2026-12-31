---
status: draft
owner: TBD
updated: 2026-12-31
---

# 合约规则配置中心（Symbol / Risk / Fee Config）

> 本页整理架构基线 V1.1 的配置分层、字段、版本化和用户提供的 12 个币对规则。
> V2 §26.3 增加新增币对时的 Market Data/TDengine 子表、Index/Mark 算法配置、NATS ACL 等步骤；
> 配置版本化本身仍需单独确认（见 ADR-0007 的说明）。
> 其中「用户提供的 12 个币对规则」不是正式最终配置，源文档明确多项仍需核实。

## 1. 配置分层（源文档建议）

架构基线 §11 建议：

1. `contract_symbol_config`：币对价格、数量、订单、保护规则；
2. `contract_risk_tier`：风险档位；
3. `contract_fee_config`：Maker/Taker 费率；
4. `contract_user_symbol_config`：用户杠杆、Cross/Isolated、Hedge Mode 设置；
5. 全局交易限制配置：用户全币对最大挂单数等。

## 2. Symbol Config 字段

架构基线 §11.1：

```text
symbol
contract_type = USDT_PERPETUAL
base_asset
quote_asset = USDT
margin_asset = USDT

min_price
tick_size
price_precision

min_order_qty
qty_step
market_max_qty
limit_max_qty

limit_price_up_pct
limit_price_down_pct
market_price_up_pct
market_price_down_pct
spread_protection_pct

max_open_orders_per_user（若保留字段，需明确全局用户口径）
liquidation_fee_rate
min_notional

max_leverage
config_version
status
```

源文档强调：价格保护、价差保护、市价单保护虽然比例可能相同，但语义不同，必须独立字段。

## 3. Fee Config

架构基线 §11.2：

- 当前用户提供的**示例**费率：Maker 0.02% = 0.0002，Taker 0.05% = 0.0005；
- 建议按 feeGroup / VIP / 用户费率组配置，不写死在代码中；
- 开仓下单按 Taker 费率预留手续费；成交时按实际 Maker/Taker 身份结算，多余预留释放。

> 这些是示例费率，不是已确认的正式费率；`00-charter/product-scope.md` 已保留该语境。

## 4. 用户提供的 12 个币对规则（待核实）

架构基线 §19.2。原始列「最小下单价格 / 最小价格波动」按 `minPrice / tickSize` 记录；
数量步长暂时按最小下单数量，仍需核实。**非正式配置，不得直接生产使用。**

| 合约 | 最小数量 | minPrice | tickSize | 价格精度 | 限价保护 | 市价最大数量 | 限价最大数量 | 最大挂单 | 价差保护 | 清算费率 | 最小名义价值 | 市价保护 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 0.001 | 556.80 | 0.10 | 0.01 | 3% | 120 | 1000 | 200 | 3% | 1.25% | 50 | 3% |
| ETHUSDT | 0.001 | 39.86 | 0.01 | 0.01 | 3% | 2000 | 10000 | 200 | 3% | 1.25% | 20 | 3% |
| BCHUSDT | 0.001 | 4 | 0.01 | 0.01 | 5% | 2000 | 20000 | 200 | 5% | 1.25% | 20 | 5% |
| XRPUSDT | 0.1 | 0.0143 | 0.0001 | 0.0001 | 5% | 2000000 | 10000000 | 200 | 5% | 1.25% | 5 | 5% |
| LTCUSDT | 0.001 | 0.01 | 0.01 | 0.01 | 5% | 100000 | 170000 | 200 | 5% | 1.25% | 20 | 5% |
| TRXUSDT | 1 | 0.00132 | 0.00001 | 0.00001 | 5% | 5000000 | 20000000 | 200 | 5% | 1.25% | 5 | 5% |
| ETCUSDT | 0.01 | 0.001 | 0.001 | 0.001 | 10% | 40000 | 400000 | 200 | 10% | 1.25% | 20 | 10% |
| LINKUSDT | 0.01 | 0.001 | 0.001 | 0.001 | 10% | 50000 | 700000 | 200 | 10% | 1.25% | 20 | 10% |
| XLMUSDT | 1 | 0.00200 | 0.00001 | 0.00001 | 5% | 2000000 | 10000000 | 200 | 5% | 1.25% | 5 | 5% |
| ADAUSDT | 1 | 0.00010 | 0.00010 | 0.00001 | 5% | 3000000 | 30000000 | 200 | 5% | 1.25% | 5 | 5% |
| XMRUSDT | 0.001 | 4.36 | 0.01 | 0.01 | 5% | 1200 | 5000 | 200 | 5% | 2.00% | 5 | 5% |
| DASHUSDT | 0.001 | 0.01 | 0.01 | 0.01 | 10% | 3000 | 30000 | 200 | 10% | 1.50% | 5 | 10% |

单位说明（源文档）：

- 数量为对应 base asset 数量；
- 价格和最小名义价值单位为 USDT；
- 保护比例为相对参考价格的百分比；
- 最大挂单数按用户所有币对合计 200 笔执行，而不是每币对 200 笔。

## 5. 规则版本

架构基线 §11.3：

- 每次修改规则生成新版本；
- OMS `ledger.user-command` / Ledger Order 保存 `symbolConfigVersion`、`riskConfigVersion`、
  `feeConfigVersion`；
- 订单事件携带配置版本；
- 成交事件保留对应版本；
- 结算使用成交时对应费率/规则版本；
- tick size、qty step 等影响订单簿解释的规则变更，必须协调撮合端和未成交订单，
  不能仅更新 Redis 后立即生效；
- 配置中心发布变更事件，各服务加载并确认版本后再切换 ACTIVE。

动态新增币对的流程（创建配置、分配 Partition、创建 Group、健康检查、切换 ACTIVE）
见架构基线 §16；与撮合集群的关系见
[../02-architecture/matching-cluster.md](../02-architecture/matching-cluster.md)。

## 6. 主要数据结构（源文档）

- `contract_symbol_config` / `contract_risk_tier` / `contract_fee_config` /
  `contract_user_symbol_config`（配置分层）；
- `symbol_partition_mapping`：symbol、topic、partition_id、mapping_version、status；
- `matching_group_metadata`：group_id / symbol、peers、storage_path、
  current_config_version、status、leader_endpoint、created_at / updated_at；
- `market_algorithm_config`：symbol、algorithm_type（INDEX/MARK）、algorithm_version、
  config_json、status、effective_at（行情算法版本，见架构基线 §29.2）。

## 7. 不变量

- 历史订单/成交能用当时配置版本解释；
- 配置版本发布后，各服务确认加载再切换 ACTIVE；
- 影响订单簿解释的规则变更不能只改缓存立即生效；
- 用户级 200 笔活动挂单是全局口径，不是每币对；
- 风险档位、费率、最大杠杆等不得写死在代码中。

## 8. 验收（源文档测试清单摘录）

- 各币对价格/数量精度、tick/step、最小名义价值、单笔最大数量；
- 配置版本切换与未成交订单协调；
- 动态新增币对：Group 创建、部分节点失败、配置版本确认、ACTIVE 切换；
- 用户全币对 200 笔边界；
- 风控配置版本变更与风险快照一致性。

## 9. 待决策（源文档 §19.4）

- 每个币对的 `qty_step` 是否确实等于 `min_order_qty`；
- ADA 的 `price_precision=0.00001` 与 `tick_size=0.00010` 是否为原始规则本意；
- 各币对正式 Risk Tier 的档位边界、最大杠杆、IMR、MMR、Maintenance Amount；
- 各币对最大持仓量/风险限额；
- 合约乘数是否全部为 1；
- Mark Price、Index Price 的计算与异常保护规则；
- 市价保护参考价采用 Mark、Index、Mid 或盘口报价中的哪一种；
- 资金费率、结算周期、上下限和结算时点；
- 清算费率是强平手续费、清算费用预留，还是保险基金相关费用；
- 普通挂单 200 笔是否包括条件单、止盈止损单；
- 用户跨币对结算顺序的统一序号分配机制；
- 撮合成交事件 Outbox 的具体持久化实现；
- Kafka Partition 数、Broker 规格、Retention、压测目标；
- MySQL 分片数量、用户路由表、连接池预算和扩容迁移方案。

## 来源

- 2026-12-31 架构决策记录：`contract_trading_architecture_decisions_Q8_Q9_Q10_Q11_Q12_Q30_Q31_Q32.md`
  §0、§3、§9。
- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §7.2、§10、§11、§26.3、§29。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §11、§16、§19.1、§19.2、§19.4、§29.2、§30.3。
- 评审意见 V1：`contract_architecture_review_v1.md` P1、§三、§四。
- 现有 Wiki：`01-domain/` 领域文档历史草案。
