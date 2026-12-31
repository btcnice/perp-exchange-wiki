---
status: draft
owner: TBD
updated: 2026-12-31
---

# 资金与数值计算规范（P0-1）

> 来源：开发规范与约束汇总 §8A P0-1（工程规范升级建议，2026-12-31，待评审）。
> 相关：现有 [determinism-and-precision.md](determinism-and-precision.md)、Q14 舍入规则。

## 1. 精度与类型

- 资金、价格、数量、撮合、账务、手续费、资金费核心计算**禁用 `float`/`double`**；
- 统计/监控等非账务场景需独立边界，不能回流资金；
- Java 金额：`BigDecimal` 或严格定义的整数最小单位；
- 明确每个币种 amount scale、price scale/tick size、quantity scale/lot size；
- 统一 `RoundingMode`，禁止隐式舍入；
- 金额序列化优先字符串，避免 JSON 浮点精度丢失；
- 禁止用 `BigDecimal.equals()` 做数值相等比较（用 `compareTo`）；
- 整数计算做溢出检查。

## 2. 精度与舍入

- 费率精度、计算顺序、舍入规则统一定义；
- 明确价格/数量/名义价值/保证金/手续费/资金费各自精度、中间值精度是否高于入账精度；
- Maker/Taker 手续费、平仓盈亏、强平价、资金费正负方向和结算精度；
- **不同服务不得各自决定舍入规则**：Matching、Ledger、Liquidation 对同一笔成交金额计算结果
  必须一致；
- 关键金融计算抽象为带版本的公共规则/领域模块，并有跨模块一致性测试；
- 舍入残差账户/处理规则仍待确认（Q14）。

## 3. 验收

- 禁止 double/float 的静态检查与代码评审；
- 金额/价格/数量精度边界、tick/step、舍入边界测试；
- Matching/Ledger/Liquidation 跨模块一致性测试；
- 重复计算/重放结果一致；
- 与 V2 `contract_multiplier`、positionId、Position B 等字段一致。

## 4. 待决策

- 统一舍入规则、残差账户；
- amount/price/quantity scale、lot size；
- 是否用整数最小单位或 BigDecimal；
- 公共金融计算模块/版本；
- 与 Q14、Q18 的最终口径。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §8A P0-1、§10 第 18 条。
- 现有 Wiki：`05-standards/determinism-and-precision.md`、`01-domain/margin-and-liquidation.md`。
