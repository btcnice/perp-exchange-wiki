# Agent 开发规则（本仓库）

本仓库是永续合约交易所的唯一技术知识源。所有 Agent 在动手前遵守以下规则。

## 开工前（必须）

1. 读 `README.md`、`00-charter/README.md`。
2. 读与任务相关的 `01-domain/`、`02-architecture/`、`03-decisions/` 文档。
3. 如果相关规则没有写成文档：**先补文档 / 提议 ADR**，不要直接写实现。
4. 只有 `status: approved` 的文档才能作为开发依据；`draft` 先讨论。

## 开发规范入口

- 工程规范总索引：`05-standards/README.md`；
- 金融计算/舍入、事件消息、幂等重试、数据一致性、并发、测试、CI-CD、安全等规范见
  `05-standards/`；
- 接口/错误码/分页见 `04-contracts/`；
- 安全控制平面与安全事件应急见 `02-architecture/security-control-plane.md`、
  `06-runbooks/security-incident.md`；
- 规范中的历史/待评审项不得当作 approved；以对应文件的 `status` 为准。

## 开发中

- 任何行为变更都必须先在 spec/ADR 写清「做什么 / 不做什么 / 验收标准 / 影响范围」。
- 遵循不变量（见 `00-charter/README.md`）：账本守恒、不重复成交、确定性回放、风控 fail-closed、命令幂等。
- 不要写死热点路径的数据库事务：按 `02-architecture` 的事件/日志/单写者约定实现。
- 每个改动要有测试与可复现验证步骤。
- 禁止把密钥、凭据、真实资金数据写进仓库或记忆。

## 完成后

- 更新相关文档 status / 验收结果 / 变更记录。
- 有新的架构取舍 → 新增 ADR。
- 提交时写清关联的 ADR / issue。

## 记忆使用

- 聊天摘要 / 长期记忆只能作为线索，**不得覆盖 approved 文档**。
- 从记忆中发现的重要结论：整理成 ADR 或 spec 草稿，评审通过后再改状态。
- 详细约定见 `10-memory/README.md`。
