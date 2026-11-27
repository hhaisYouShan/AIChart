# 架构与多视角评审 v0.1

状态：设计草案完成，正式架构准入 HOLD；产品 Gate 继续 PASS。两名独立分析Agent分别检查产品/测试和架构/数据边界，主Agent汇总并对照实际设计。没有运行实现测试，不将建议当作测试证据。

## PRD多视角结论

| 视角 | 已核查 | 结果与准备事项 |
|---|---|---|
| 产品 | B11–B14、C01–C06、仅本机、MVP排除项 | 无新可证实产品Blocking；不重写已通过PRD |
| 前端 | Viewed/Effective、最后一轮操作、错误状态、刷新及SSE | 状态设计已分离；新版本默认展示策略D03待定，不改变Effective规则 |
| 后端 | 受理、终态、删写竞态、幂等、预算、实例恢复 | 设计已给锁序和事务边界；真实DB验证尚未执行 |
| 测试 | 137项验收、竞态、三类真实Provider、性能 | 矩阵与分层方案已建立；环境/真实模型/性能证据未就绪 |

## 风险分级

Blocking专指不能继续相应阶段的条件，不与产品Blocking混用。产品Blocking=0；业务开发受用户未授权和以下Major未关闭限制。

| ID | 级别/适用Gate | 风险与当前处理 | 关闭证据/任务 |
|---|---|---|---|
| AR01 | Major/骨架准入 | FastAPI/Vue框架决策已关闭；Python工具链、OpenAPI到TS契约与依赖兼容尚未验证 | P00记录已确认框架；P01验证Python与Vue工具链，不再要求选择NestJS/Fastify |
| AR02 | Major/业务模块准入 | 幂等与限额事务可能重复受理；设计统一资源锁+唯一键 | T01真实PG同键/异键/限额重放及模型计数 |
| AR03 | Major/业务模块准入 | 完成/取消/删除竞态可能错写Effective或正文；设计统一终态事务 | T01枚举提交顺序，CROSS-008/009，终态唯一及删后无正文 |
| AR04 | Major/流式模块准入 | 撤销提交到停止推送窗口；设计发布屏障、发包校验与过期检查 | T02多认证会话CROSS-010–014，提交后无新受保护发包 |
| AR05 | Major/流式模块准入 | snapshot和直播交接丢增量/终态；设计屏障注册、offset补齐 | T02重连/并发终态/缓冲超限/Unicode拆分 |
| AR06 | Major/恢复准入 | 老实例迟到写入、未知usage错误释放预算 | T01进程/DB故障，fence与幂等结算；unknown预占不当0 |
| AR07 | Major/相关统计模块准入 | 频率/调用次数口径与预算币种周期未配置 | D04确认计量口径，模型价格及预算部署配置；USAGE契约验证 |
| AR08 | Major/最终验收 | 模拟器不能替代三类真实Provider，性能目标无运行证据 | V01各实际模型+固定基准记录 |
| AR09 | Minor/UI | 新版本Viewed默认行为及当前改密会话策略 | D03；当前改密建议保留，UI行为明确后测试 |
| AR10 | Minor/运维 | 审计保留周期需独立于普通日志7天 | 建议90天，初始化前批准并验证清理 |

以上Major是未来实现风险及准入待办，不是对不存在代码的缺陷判定，也不重新打开产品Gate。

## 重要方案评审结论

模块化单体适配当前本机和低并发范围；单进程执行器独立于连接、无Redis/队列减少额外故障面。事务采用统一资源锁是有意取舍，不追求高并发伸缩。数据库/接口提案覆盖核心规则，正式通过仍需Python/Vue工具链、契约校验和T01/T02证据。

不批准在这些条件未关闭前直接开发完整聊天功能。允许继续文档澄清；用户明确批准后可按分层Gate开展骨架和验证任务，不要求先完成所有业务测试才搭建骨架。

## 实际草案复审与修正记录

独立Agent对落盘草案复审，主Agent已逐项修正文档：

| 问题 | 处理位置 | 关闭程度 |
|---|---|---|
| 首次登录依赖登录后CSRF形成循环 | api-design公共协议、architecture认证、engineering-standards | 文字契约已关闭，登录安全测试待D01 |
| 终态后一概拒绝usage导致已知用量遗漏 | architecture受理/执行、database TX-C、api事件 | 明确可幂等补usage、不可改正文或重复释放；测试待D04 |
| Provider配置变化使pending请求实际凭据漂移 | architecture受理快照、database配置修订、api管理接口 | 捕获仅内存凭据，崩溃不续跑；测试待D04 |
| originatingRequestId/context引用缺少存储位置 | database generation_runs字段 | 设计字段已补齐，迁移测试待T01 |
| T01/T02依赖及P02迁移范围含混 | testing-strategy、development-plan | 按模块适用验证；P02只测迁移设施；正式schema在T01 |
| 原型验证可能被误记完整AT通过 | testing-strategy、development-plan、acceptance-matrix | 明确机制证据不能关闭完整验收；全部137项仍未运行 |

这是设计文档复审，不是运行机制通过证明。剩余AR01–AR08仍按适用阶段关闭。

## 2026-11-27 LobeHub参考增量复审

本次为主Agent只读源码分析及文档设计更新，未进行新的子Agent评审或运行测试。参考commit与具体函数见[lobehub-reference](lobehub-reference.md)。采用职责分离、持久终态权威、Provider边界和上下文处理顺序；排除多运行时、分支树、Redis队列续跑及Agent扩展。

[Q01–Q08](../prd/architecture-questions.md)分别记录输出结束语义、计次、预算、Viewed默认、系统指令、模型默认、列表标题和审计口径；Major在相关模块前澄清，建议未作为已确认需求。未发现推翻已确认决策的直接冲突，产品Gate保持PASS；架构/开发Gate仍HOLD，不能把参考项目实现或测试文件当本项目通过证据。
