---
status: draft
owner: TBD
updated: 2026-12-31
---

# Java 工程与技术栈规范

> **来源与状态**：开发规范与约束汇总 §1、§2。原文为 2018 年 Coinmex/kubiex 历史体系；旧
> JDK/框架/环境配置仅作历史基线，新项目版本由 ADR 决定。所有内容先为 draft。
> 原文含示例凭据，本页不复制任何密码、key、secret。

## 1. 历史技术基线（仅背景）

- JDK 1.8、IntelliJ IDEA 2019+、MySQL 5+、Maven 3+、Redis 4+；
- 常用框架：Lombok、Spring Boot、Spring Security、Spring、MyBatis、Logback、Spring Cloud；
- 开发工具：IDEA；Alibaba Java Coding Guidelines、Maven Helper、Save Actions、Lombok；
- 代码最大列宽 180；禁止 `*` 通配 import；代码规范参考阿里巴巴 Java 开发规范。

> 以上是 2018 年历史选型，不能直接作为新项目基线。

## 2. 新项目建议（待评审/待 ADR）

- **运行时**：JDK 25 LTS（推荐；若依赖库暂不兼容，可评估 JDK 21 LTS 作为过渡；最终由技术
  版本 ADR 确认）；
- Spring Boot / Spring Cloud / Maven / MySQL / Redis 版本由 ADR 决定，不在通用规范写死；
- 新项目统一命名 `cryptoex`：groupId `com.cryptoex.*`，artifactId 前缀 `cryptoex-`；
  旧 `kubiex/newex/coinmex` 只作历史记录；
- 技术栈包含 Kafka、JRaft、TDengine、NATS、MySQL、Redis；其权威/持久化边界见
  [data-consistency.md](data-consistency.md) 与 V2 架构文档；
- NATS 不启用 JetStream（ADR-0019）；持久化/重放由 Kafka、Raft WAL/Snapshot 承担。

## 3. Maven / POM

- Maven 仓库：中央仓走镜像，其他依赖走内部 Nexus；凭据由运维/配置中心管理，**不得写入仓库**；
- groupId：`com.cryptoex.commons`、`com.cryptoex.springboot`、`com.cryptoex.dax`、
  `com.cryptoex.wallet`、`com.cryptoex.stat`、`com.cryptoex.devops`、
  `com.cryptoex.springcloud`；
- artifactId 统一前缀 `cryptoex-`（如 `cryptoex-spot`、`cryptoex-market`、`cryptoex-users`）；
- 应用 POM 以 `cryptoex-*-parent` 为 parent；模块可拆为 `-client`、`-dto`、`-service`、
  `-rest`、`-job`（可选）。

## 4. 微服务模块与命名

- 应用名统一 `cryptoex-${app-name}`；
- 模块职责：
  - `-job`：定时任务（可选）；
  - `-dto`：跨服务序列化/反序列化对象；
  - `-client`：给消费端调用的接口导出层（消费端不要自己写 Client）；
  - `-service`：业务逻辑、domain、dao、service 实现；
  - `-rest`：REST 接口对外提供层；
- REST controller 包与路径前缀（历史规则，需确认）：
  - `openapi.v${x}` → `/api/v${x}/${app-name}`；
  - `inner.v${x}` → `/inner/v${x}/${app-name}`；
  - `admin.v${x}` → `/admin/v${x}/${app-name}`；
  - `outer.v${x}` → `/v${x}/${app-name}`；
  - `outer.v${x}.h5` → `/v${x}/${app-name}`（与 outer 前缀相同，是否冲突待确认）；
  - `outer.v${x}.mobile` → `/v${x}/mobile/${app-name}`；
- 模块依赖方向建议：DTO → Service → Rest；DTO → Service → Job；DTO → Client；需用 Maven
  依赖图/ArchUnit 确认。

## 5. Client / DTO 兼容性

- 历史规则：`client` 接口方法、`dto` 字段/类/方法「只增不删不改」；废弃先加 `@Deprecated`，
  再新增替代项；
- 升级建议：已发布字段不能随意改变含义/类型；删除需废弃通知与调用方迁移；不兼容变更升级
  契约主版本；用契约测试验证生产者/消费者兼容。

## 6. VO / DTO / Domain

- VO：View Object，前端交互对象，Controller 层 Model 包，后缀 `VO`（如 `FooReqVO` /
  `BooResVO`）；
- DTO：跨应用分布式调用对象，放 DTO 模块并与 Client 一起对外，后缀 `DTO`；
- Domain：领域对象/实体，放 Service 模块 Domain 包；原文采用贫血模型，升级建议不强制，
  按领域复杂度决定；
- Controller 负责把 Domain 映射为 DTO/VO，不直接暴露 Domain。

## 7. 环境与配置

- 历史环境：`dev`（本机，与 daily 共享 DB/缓存）、`daily`（每日构建发布）、`test`（集成
  测试）、`stag`（预发，与 prod 共用 DB/存储/缓存）、`prod`；
- 升级建议（强制方向，待评审）：环境资源原则上完全隔离，尤其资金、密钥、生产数据；
  staging 必须使用独立资源、脱敏数据和独立密钥，**不得与 prod 共享 DB/缓存/存储**；
- 配置：Spring Boot `application.yml` + `bootstrap.yml`；Spring Cloud Config + Eureka 为
  历史方案；
- 敏感配置用 KMS/Secret Manager 加密/托管，不得在仓库写明文；原文示例配置中的明文密码、
  secret、过宽 CSRF/鉴权白名单**禁止继承**。

## 8. 编码与评审

- Alibaba Java Coding Guidelines 为基线；IDEA 启用相关检查；
- 格式、最大列宽、import、Save Actions 统一；
- Code Review、技术规范、接口兼容性检查；client/dto 变更评估下游兼容；
- 禁止提交凭据、密钥、真实用户数据；使用 KMS/环境变量/配置中心；
- 升级建议：增加静态分析、复杂度、依赖/安全扫描（Checkstyle/SpotBugs/ArchUnit/Semgrep
  等，具体工具由 ADR 定）；CI 强制检查。

## 9. 待决策

- JDK 25 LTS vs JDK 21 LTS 过渡、Spring Boot/Cloud 版本；
- 模块拆分与依赖方向；
- `outer.v${x}` 与 `outer.v${x}.h5` 前缀冲突；
- 环境隔离、KMS/Secret Manager 落地；
- 分支模型见 [branching.md](branching.md)。

## 来源

- 开发规范与约束汇总：`开发规范与约束-汇总.md` §0、§1、§2、§10、§11。
- 现有 Wiki：`05-standards/README.md`、`05-standards/security.md`。
