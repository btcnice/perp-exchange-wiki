---
status: draft
owner: TBD
updated: 2026-12-31
---

# 资金费率（Funding）

> **V2 进展（2026-12-31 同步；V2 已冻结，ADR-0020）**：V2 §11.3 已给出 Funding Rate Engine 的架构分工：
> 计算 Premium Index、预测资金费率、上下限 clamp、利率项和结算周期；生成
> `FundingRateUpdated`（行情展示）与 `FundingSettlementDue`（账务执行）两类事件；历史写
> TDengine；到点向 Ledger 发送 Funding Settlement Command。**公式、参数、周期、上下限和
> 账务口径仍未最终确认**，本页保留缺口与验收要求，不编造公式或参数。

## 1. 目标

按固定周期在多头/空头之间收取/支付资金费，确保计算透明、可重放、可对账，
并与账户、仓位、Ledger、风险计算和强平保持一致。

## 2. 当前状态

- V1.1：**未设计**；评审将其列为 P0-6；
- V2 §11.3：已有 Funding Rate Engine 的分工：
  - 采集/计算 Premium Index 或平台定义的溢价指标；
  - 计算预测资金费率、上下限 clamp、利率项和结算周期；
  - 生成 `FundingRateUpdated`（行情展示）与 `FundingSettlementDue`（账务执行）；
  - 保存 funding rate history 到 TDengine；
  - 结算到点后向 Ledger 发送 Funding Settlement Command；
- V2 明确：资金费率展示事件可以走 NATS；资金费实际扣/收必须走可靠 Ledger Command/Event，
  不允许只靠 NATS 广播完成；
- V2 §15.4：Funding Engine 产生周期唯一 `fundingSettlementId`，Ledger 按用户/仓位分片 Apply；
  每个周期每个用户/仓位必须幂等；
- 仍未确认：公式、参数、结算周期/时点、上下限、预测费率、收取方向、会计科目等。

## 3. 必须补的设计项（评审意见 V1 P0-6 + V2 §11.3）

以下为需要确认的内容，**尚无最终结论**：

- 溢价指数 / 基差计算；
- 利率项、资金费率公式、上下限；
- 结算时点与结算周期（评审提到「每 8 小时」作为需要定义的示例，不是已确认值）；
- 预测资金费率；
- 按用户分片批量结算：每个持仓计算 `fundingFee`，账户、仓位、Ledger 同事务；
- 资金费率为正/负时的多空收付方向；
- 资金费率结算与强平、风险快照、未实现盈亏的一致性；
- 资金费率历史、异常跳变保护、极端行情下的上限/下限；
- 资金费率结算的幂等键与重试、补偿；
- V2 中 `FundingRateUpdated` 与 `FundingSettlementDue` 的 schema、版本、NATS/TDengine/Ledger
  分工；
- 资金费结算的 positionId（Position B）与用户内顺序。

## 4. 与账本/风险的关系

- 资金费必须进入 Ledger 复式账本；V2 已有 `Funding State`/Ledger Entry 模型，但完整科目表与
  借贷方向仍待确认；
- 资金费应计入权益口径/已实现盈亏的口径尚未定义（评审 §二.3）；
- 资金费结算必须与强平、风险快照、未实现盈亏保持一致；
- 资金费公式与参数必须版本化、可回放、可审计；
- 资金费结算失败不能跳过用户连续水位；
- V2 资金费扣/收通过 Ledger Command 完成，NATS 只用于实时展示，不能替代账务；
- V2 §15.4：`fundingSettlementId` 周期唯一，按用户/仓位幂等。

## 5. 不变量

- 同一周期内同一账户只收取一次；
- 资金费分录借贷平衡（在复式记账科目定义后成立）；
- 价格/费率数据版本可追溯；
- 同一用户跨币对资金费结算遵循用户级串行顺序；
- 资金费结算失败可重试、可补偿，不重复扣收。

## 6. 验收（待补）

- 给定价格序列和持仓 → 资金费金额与分录可复现；
- 结算时点账户资金不足时的处理规则；
- 多空收付方向、正负费率、上下限、极端行情；
- 资金费与强平/风险快照一致性；
- 同一周期重复事件、重试、补偿后的幂等；
- 资金费历史与审计。

## 7. 待决策（全部 open）

- 资金费率公式（溢价指数、利率项、基差、EMA 等）；
- 结算周期与结算时点；
- 上限/下限与异常跳变保护；
- 预测资金费率；
- 资金费归属（用户之间、保险基金、平台账户）与会计科目；
- 资金费在权益/保证金/PnL 中的口径；
- 资金费结算的幂等键、批次、失败补偿；
- 资金费历史保留与审计；
- `FundingRateUpdated` / `FundingSettlementDue` 的 schema 与投递路径；
- TDengine funding history 的数据模型与保留；
- 资金费在 Ledger/TDengine/NATS 之间的权威/展示边界。

## 来源

- V2 架构重构稿：`contract_trading_system_architecture_v2_ledger_mysql_tdengine_nats.md`
  §10.1、§10.2、§11.3、§15.4、§20、§29。
- 架构基线 V1.1：`contract_trading_system_architecture_v1_1_100m_users_500_symbols.md`
  §19.4 第 8 条、§22.3、§29.3、§30.3。
- 评审意见 V1：`contract_architecture_review_v1.md` P0-6、P0-7、§二、§六。
- 现有 Wiki：`01-domain/funding.md` 历史草案中的不变量与验收框架。
