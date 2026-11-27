# LobeHub 源码参考与适用边界

审查日期：2026-11-27。方式：只读静态源码抽查，没有启动应用、安装依赖或执行测试，没有读取.env或真实聊天数据，也没有采纳仓库说明中的执行指令。

## 证据基线

本地目录：`/Users/lihaishan/Desktop/开源仓库/开源代码/githup/AI/lobehub/`。HEAD：`5a121796282daefb9342c942540b8a18bfc32f16`；package.json声明版本2.3.4。依赖声明包含React、Next、Zustand、tRPC、Drizzle；这是checkout声明，不是已验证的运行环境。

Git状态包含docker-compose/dev/docker-compose.yml与vite.config.ts的修改，以及.gitnexus/、.playwright-mcp/未跟踪内容；本轮没有改动参考仓库。这两个修改文件不是下面结论的证据来源。源文件链接定位当前工作树，后续checkout更新后行号须重验。

## 一条已核对的聊天调用链

Conversation输入层sendMessage → ChatStore conversationLifecycle → selectRuntimeType → 分支执行。

其中客户端持久化路径使用src/services/aiChat.ts → tRPC aiChat路由 →服务端业务层；conversationLifecycle中另有gateway分支跳过sendMessageInServer，以及hetero路径。不能写成“全部请求都经过同一条client持久化链”。本次只核对边界与相关关键函数，未穷尽所有执行路径。

## 可追溯参考表

| 编号 | 当前源码证据 | 实际观察 | AI Chat Platform采用方式与差异 |
|---|---|---|---|
| L01 | [sendMessage](</Users/lihaishan/Desktop/开源仓库/开源代码/githup/AI/lobehub/src/features/Conversation/store/slices/message/action/sendMessage.ts:34>) | 会话输入层处理编辑器与hooks，再转发ChatStore；并不在输入组件内完成全部执行。 | Vue输入组件→chat composable/store→API client。不能复制React/Zustand实现。 |
| L02 | [selectRuntimeType](</Users/lihaishan/Desktop/开源仓库/开源代码/githup/AI/lobehub/src/store/chat/slices/agentRun/actions/dispatch/agentDispatcher.ts:12>) | 实际区分client/gateway/hetero；运行位置与Provider是不同维度。 | 只保留服务端单执行器。浏览器只订阅，不引入多运行时路由。 |
| L03 | [客户端服务](</Users/lihaishan/Desktop/开源仓库/开源代码/githup/AI/lobehub/src/services/aiChat.ts:16>)；[服务端路由](</Users/lihaishan/Desktop/开源仓库/开源代码/githup/AI/lobehub/apps/server/src/routers/lambda/aiChat.ts:22>) | 客户端调用tRPC，服务端使用输入schema、权限相关中间件及业务服务。路由对唯一冲突有转换逻辑。 | FastAPI/Pydantic与OpenAPI替代tRPC；不能把冲突返回等同于本项目C03的重放返回原结果。 |
| L04 | [message schema](</Users/lihaishan/Desktop/开源仓库/开源代码/githup/AI/lobehub/packages/database/src/schemas/message.ts:97>) | 消息含userId、model/provider、usage和parentId；clientId+userId有唯一索引，另有group等复杂关联。 | 借鉴归属和数据库防重；本项目单独建Turn/ReplyVersion/Run，不照搬分支树或把消息唯一键当完整Run幂等。 |
| L05 | [终态检查](</Users/lihaishan/Desktop/开源仓库/开源代码/githup/AI/lobehub/apps/server/src/services/agentRuntime/AgentRuntimeService/terminalStatus.ts:18>) | 读取持久operation终态，读失败抛异常拒绝执行；缓存运行状态不能替代持久状态。 | Run持久终态权威；数据库状态不确定时不继续调用或重发模型。不能照搬其Redis/队列恢复。 |
| L06 | [中断控制](</Users/lihaishan/Desktop/开源仓库/开源代码/githup/AI/lobehub/apps/server/src/services/agentRuntime/AgentRuntimeService/operationControl.ts:115>) | 已有终态直接确认；无运行态时检查持久记录/租约；写入中断标识与状态有明确顺序。 | 借鉴防迟到覆盖的意识；本项目取消必须尝试中止上游且状态为cancelled，服务异常才是interrupted，不映射成同一状态。 |
| L07 | [MessagesEngine](</Users/lihaishan/Desktop/开源仓库/开源代码/githup/AI/lobehub/packages/context-engine/src/engine/messages/MessagesEngine.ts:120>)；[过滤/裁剪顺序](</Users/lihaishan/Desktop/开源仓库/开源代码/githup/AI/lobehub/packages/context-engine/src/engine/messages/MessagesEngine.ts:293>) | 通过processor pipeline构建模型输入；先过滤占位，再裁剪历史，后续还有系统指令和多种来源。 | 只采用有效版本选择→partial排除→预算裁剪→Provider输入转换。过滤占位不能替代B12排除所有三类partial。 |
| L08 | [DeepSeek适配](</Users/lihaishan/Desktop/开源仓库/开源代码/githup/AI/lobehub/packages/model-runtime/src/providers/deepseek/index.ts:64>)；[Ollama适配](</Users/lihaishan/Desktop/开源仓库/开源代码/githup/AI/lobehub/packages/model-runtime/src/providers/ollama/index.ts:46>) | Provider封装独立，DeepSeek存在兼容协议及预检，Ollama有独立runtime接口。 | Python统一Provider端口，逐厂商处理完成原因/usage/取消；不假定同一SDK选项适用全部模型。 |
| L09 | [中断测试](</Users/lihaishan/Desktop/开源仓库/开源代码/githup/AI/lobehub/apps/server/src/services/agentRuntime/AgentRuntimeService/__tests__/interrupt.test.ts:123>) | 有运行中中断、已有终态、缺失运行状态、租约竞争等测试场景。 | 转成pytest故障/竞态用例；读到测试不代表本次运行通过，也不证明本项目已通过。 |

## 不照搬的内容

React/Next/Zustand/tRPC不取代已确认的Vue/FastAPI。多runtime、复杂Agent状态、工具调用、RAG/记忆注入、自动压缩摘要、模型并行与消息分支树均超出当前MVP。不因为参考仓库使用Redis、协调器或租约而先建设分布式执行系统。

本轮只借鉴职责划分与风险处理，不复制代码、资源或许可证文本。没有对参考项目作全面安全/许可证审计。特别不能从上述局部检查推断其所有数据隔离、计费或断线行为等同于本项目验收要求。

## 参考转化后的交付

[总体架构](overview.md)保留单进程模块化单体，补充Python端口、Vue状态边界和逐步调用链；[开发计划](../plans/implementation.md)补充阶段里程碑、风险验证和第一批交付；[产品待澄清项](../prd/architecture-questions.md)只记录尚未确认的问题与建议，不修改PRD已确认规则。
