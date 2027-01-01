---
status: approved
owner: lead
updated: 2027-01-01
requirement_status: Frozen
requirement_source: V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md
module: V1 / Version history
---

# V1 需求基线 · 版本记录

> 需求状态：**Frozen**。V1 需求基线版本记录。

## 13. 需求变更记录

  ------------------------------------------------------------------------------
  日期                    变更                           状态
  ----------------------- ------------------------------ -----------------------
  2027-01-01              汇总 V1 Matching、Ledger、Risk 本文基线
                          Engine、Liquidation            
                          Service、Market                
                          Data、WebSocket、Kline         
                          已冻结需求                     

  2027-01-01              冻结 Liquidation Service       已冻结
                          三类消息协议：Command / Result 
                          / Business Event 独立          

  2027-01-01              冻结 Ledger 同一次             已冻结
                          StateMachine Apply             
                          生成创建结果和业务事件 Outbox  

  2027-01-01              冻结 Mark Price admission      已冻结
                          校验与强平订单执行前重新校验   
  ------------------------------------------------------------------------------

## 14. 文档维护规则

-   本文是 V1 需求基线，不等同于完整技术设计文档、数据库 DDL 或最终消息
    Schema。
-   需求冻结后，开发实现不得自行改变业务语义。
-   发现冲突时先记录问题并发起决策，不得通过代码"默认解释"。
-   新增需求应标记为 Open，完成讨论并明确确认后才转为 Frozen。
-   对已冻结需求的变更必须记录原因、影响、兼容方案和验收标准。

## 来源

- V1 需求基线：`V1_Perpetual_Trading_Frozen_Requirements_2027-01-01.md`（2027-01-01）。
