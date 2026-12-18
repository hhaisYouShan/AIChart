# 技术架构提案 v0.2

依据 PRD v1.3。2026-11-27已确认Python + FastAPI、Vue；本设计尚待运行验证，不是已实现架构。仅本机、多用户、文本聊天，没有业务源码需要迁移。

## 选型与取舍

| 领域 | 方案 | 状态与边界 |
|---|---|---|
| 前端 | Vue 3 + TypeScript + Vite SPA | Vue已确认，具体版本初始化锁定 |
| 后端 | Python + FastAPI，模块化单体 | 用户已确认，不使用Node作为后端 |
| 数据 | PostgreSQL；候选SQLAlchemy + Alembic | 数据关系保留，Python ORM/迁移工具待定稿 |
| 工具 | 前端pnpm/ESLint/Prettier/vue-tsc/Vitest；后端候选uv/Ruff/mypy/pytest；Playwright E2E | 工具及版本初始化验证，不视为已安装 |
| 运行 | 单Python ASGI API/执行进程 + PostgreSQL | 保留单执行实例约束，不引Redis/队列 |
| 环境 | 宿主机web/server，Compose仅数据库 | 沿用已确认方案 |

Python依赖由apps/server/pyproject.toml及独立锁文件管理，前端由pnpm管理，当前均未初始化。Node只供前端构建测试使用；Python、Node及数据库版本在初始化时检查兼容性并锁定补丁，不沿用历史机器快照作为当前已验证事实。

跨语言模型以Pydantic及OpenAPI为契约来源，前端类型/客户端生成到packages/shared，Python不导入该TS包；SSE事件另显式导出。详见[技术栈决策](framework-comparison.md)及[FastAPI客户端生成](https://fastapi.tiangolo.com/advanced/generate-clients/)。Vue SFC需独立vue-tsc检查，Vite构建不替代类型验证。[Vue类型检查](https://vuejs.org/guide/typescript/overview)。

## 总体结构

```mermaid
flowchart LR
  UI[本机 Vue 浏览器] -->|同源 REST / SSE| HTTP[FastAPI HTTP 与鉴权]
  HTTP --> App[应用服务 / Generation]
  App --> DB[(PostgreSQL)]
  App --> Exec[独立于连接的 Run 执行器]
  Exec --> Context[Context Engine]
  Context --> DB
  Exec --> Gateway[Model Gateway]
  Gateway --> Cloud[OpenAI / DeepSeek]
  Gateway --> Local[本地模型服务]
  Exec --> DB
  Exec --> Stream[订阅器与事件同步]
  Stream --> UI
```

部署方案由 FastAPI 提供构建后的静态前端和 API 同源，开发期 Vite 将 /api 代理至回环 API。PostgreSQL 只向本机公开。云 Provider 是主动出站请求，不等于开放局域网入口。

| 模块 | 所有职责 | 不承担 |
|---|---|---|
| Identity/User | 密码、认证会话、撤销、角色、用户状态 | 读取其他用户聊天 |
| Conversation/Message | 归属、软删、轮次、正文块、Viewed/Effective | 调用模型 |
| Generation | 受理、幂等、状态机、取消、超时、恢复、终态事务 | 厂商协议解析 |
| Context | 有效路径、partial 排除、预算裁剪 | 改写历史、自动摘要 |
| Model Gateway | 模型配置快照、Provider 转换、usage 来源 | 重试生成、用户权限 |
| Event Stream | 按认证订阅、序号、快照和增量同步 | 拥有 Run 生命周期 |
| Usage/Limits | 预占、统计、频率、预算及一次结算 | 商业计费 |
| Lifecycle/Observability | 清理、审计、非正文日志与指标 | 保存 Prompt 的第二份副本 |

## 受理与执行

1. 鉴权/启用状态/归属/未软删除检查。进入短事务，固定锁序：平台资源行 → 用户行 → 会话行 → 幂等/Run 行。所有需要这些锁的路径遵守同序，单锁更新不反向索取前置锁。
2. 幂等键按用户+操作类型+客户端 key 作用域唯一，规范化请求（会话、源输入、模型、参数、正文）计算 hash。同键不同 hash 返回 409；同 hash 已受理返回原 Run，不再用当前模型配置或限额拒绝重放。失效认证/软删除仍不可通过重放读取。
3. 新请求在锁内校验最后一轮、同会话活跃、用户/平台限额及预算，插入用户消息（仅 send）、轮次、Run、助手占位版本、用量占位及预占，幂等关联原子提交。失败全部回滚，无孤立用户消息、无上游调用。当前输入超限可在受理前完成纯计算校验，使用锁内确认的配置和有效历史版本。
4. 受理时在配置修订一致性保护下捕获endpoint、模型参数和凭据执行快照，密钥只保留于执行器私有内存，不复制到Run数据库快照；配置更新不能改变已受理Run。提交后唤醒本实例内执行器；pending 仅为受理后的短暂执行状态，不是让用户排队绕过资源限制。断开 HTTP/SSE 不停止执行。执行器按 Run CAS pending→running；请求只调用上游一次。
5. 模型流使用流式 UTF-8 解码，标准化 delta/usage/errors。约 1 秒或建议 4 KiB 增量保存检查点；持久化版本与输出偏移共同前进。
6. 终态事务按同锁序检查会话 deleted_at 及 Run 状态。唯一合法终态和最终正文/Effective/usage/释放占用一起提交。已删除则禁止新增正文，保留检查点，完成合法状态与非正文计量。终态已提交则迟到回调不更新正文、状态或Effective；可靠usage可单独幂等补充，actual优于estimated/unknown，校正预算差额但不得再次释放并发名额或重复累计。

数据库调用与上游网络调用不可组成原子事务：绝不自动重发存在调用不确定性的 Run；崩溃标 interrupted，unknown usage 保守处理。不得声称端到端 exactly-once 计费。

## 版本、上下文与前端

每轮只有一条 user Message，多个 ReplyVersion 指向各自 assistant Message 和 Run；turn 上两个独立可空指针。首次成功或最后一轮新成功更新 Effective；failed/cancelled/interrupted 不替换。Viewed 的恢复取已保存选择，不隐式改变 Effective。Q04已确认：新Run受理时展示新版本，用户切走后完成不强制切回；账户级最后成功保存Viewed，其他标签页重新加载恢复，不要求实时同步。

新用户轮次提交后，旧轮不得再重新生成；上下文从前序轮次 Effective 读取，目标轮自己的助手版本全部排除。有效 user 输入保留，旧历史可裁剪；没有 Effective 不拼 partial，也不丢弃对应 user。Context 在Run的context_refs中记录消息/版本 ID 与 token 估算依据，不复制完整 Prompt 到日志或长期快照；该字段随Run清理。

前端按 feature 分为 auth/chat/admin/settings；服务端状态是权威，乐观输入须等受理确认后绑定稳定 ID。同一逻辑请求网络重发保留 key；主动重试新 key。页面切换解绑订阅，不发送取消；仅停止按钮显式取消。重连以 snapshot 替换本地未确认内容，不盲目追加。Viewed/Effective、Message 内容状态和 Run 状态分开建模。Markdown 安全渲染、分页保留阅读位置、离底不强制滚动。

## SSE 与认证

POST 受理返回 202；GET Run 状态和 GET events 独立。事件细节见 docs/architecture/api.md。服务进程中维护订阅 registry，所有认证变更由同一 Auth 服务处理；会话撤销提交与订阅发送共享用户/会话级发布屏障，阻止提交后发送任何新受保护 payload。每次发包检查撤销标记和 expiresAt，空闲心跳也检查；仅依赖每隔几秒轮询不满足 C05。提交前已发到网络的字节不可追回，验收以服务端推送边界为准。

采用服务端随机 session token，数据库只存 hash；Cookie HttpOnly、SameSite=Lax、Path=/，仅回环 HTTP 开发时明确 Secure=false，其余场景不扩展到公网。已认证写接口验证 Origin 和 session 绑定 CSRF token；首次登录使用严格Origin、JSON Content-Type及限流，不要求登录后才签发的token；不把 token 放 localStorage。建议 12 小时绝对会话寿命、Argon2id，参数初始化基准校准。撤销同用户旧会话的事务与发布屏障配合，当前改密会话建议保留。[会话安全参考](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)。

## 执行实例与恢复

进程启动获取 PostgreSQL 会话级单执行实例 advisory lock，持锁连接断开立即停止新受理并中止本进程执行/推送。实例 UUID 标记每个 Run；新进程获锁后，仅将旧失效实例 pending/running 转 interrupted，保留正文，结算可获得用量并释放占用，重复恢复无副作用。数据库写入同时校验 instanceId/fence，旧进程迟到回调不能写入。锁丢失即停止服务，不在租约不明确时启动两个执行器。优雅退出停止受理、尝试收尾；不能完成的任务下次恢复，不自动续跑。

## 预算与数据清理

Q02/Q03已确认：首次受理Run计频率，云Run另计每日额度；失败不退，重放不重复。平台单币种默认USD、配置时区自然月、按受理月份归属。按输入与最大输出及同币价格预留；无法保守估算或余额不足拒绝云请求。unknown费用保留原期占用至可靠结算，不因跨月释放。补充用量幂等校正，调整上限不清空消费或预留，已受理Run继续。

Q08已确认：正文软删30天、普通日志7天、审计90天、每Run非正文用量明细90天、月汇总12个月。正文清理不得级联提前删除非正文用量，明细到期先汇总；未知费用仅留最小核算记录至结算。清理分批事务、失败重试，不引入自动备份。

## Python运行与生命周期约束

沿用独立于HTTP/SSE连接的执行器，但实现改为应用生命周期管理的异步任务注册表。不能将生成绑定到请求协程、StreamingResponse迭代器或请求级后台任务的存活；断线只取消订阅。首期只启动一个ASGI worker，禁止未验证的多worker复制执行器；开发自动重载视为实例中断，不自动续跑模型。阻塞数据库/模型调用不得阻塞事件循环。具体ASGI服务与数据驱动初始化时验证。

## LobeHub参考后的架构细化（2026-11-27）

源码证据及采用/舍弃边界见 [LobeHub参考](lobehub-reference.md)，编号L01–L09均可定位当前checkout。此节把参考经验转为本项目方案，不改变FastAPI/Vue选择；[Q01–Q08](../prd/architecture-questions.md)已由用户确认，按PRD v1.3实施；接口仍需schema与机制验证后冻结。

### 三层状态所有权

| 层 | 保存什么 | 不能决定什么 | 参考 |
|---|---|---|---|
| Vue页面/组合函数 | 输入草稿、加载状态、查看选择的界面映射、滚动位置 | 不决定Effective、计费或Run终态，不负责持续驱动生成 | L01/L02 |
| 应用执行层 | 活跃Run任务句柄、模型流缓冲、订阅者、取消意图 | 不能覆盖数据库终态；进程内对象不是恢复依据 | L05/L06 |
| PostgreSQL | 用户归属、消息/版本、Run、幂等、检查点、usage/预算 | 不存可恢复Agent执行栈，也不保存重复Prompt副本 | L04/L05 |

### Python接口边界

以下为契约职责，不是本轮新增代码。接口数量只对应真实替换或测试边界，不为每个service创建抽象基类。

| 服务/端口 | 输入 | 输出与责任 |
|---|---|---|
| GenerationService.admit | principal、operation、conversation/source、model、idempotencyKey | 原Run或新Run引用；受理事务、末轮/并发检查，不直接向浏览器返回厂商流 |
| RunExecutor.start/cancel | 已提交Run引用/取消意图 | 管理应用级任务；执行一次Provider请求，检查点和合法收尾 |
| ContextBuilder.build | owner、有效历史版本引用、当前user、固定模型预算/系统指令 | 有序文本消息、token估算依据、被裁剪历史引用；无摘要/RAG/工具注入 |
| ModelProvider.stream | 模型配置快照、构建后上下文、执行器取消信号 | TextDelta / Usage / Finish / ProviderError；不写数据库、不处理用户权限 |
| RunRepository | 同事务上下文、owner、instance fence | 原子更新及归属过滤；不跨事务等待网络 |
| EventPublisher.subscribe/publish | 已认证principal、Run、事件/快照 | 校验订阅有效性和偏移；无受理/重新生成副作用 |
| UsageService.reserve/settle | Run、预算周期、价格快照、来源标记 | 每Run一次逻辑汇总；成本未知不假装免费，按已确认Q02/Q03预占和结算 |

Provider的Finish需保留上游结束原因，而不是把流EOF直接转换为completed。按Q01：正常有效正文/完整拒答completed；长度截断、过滤错误、空正文failed，不更新Effective；异常断流无完成确认不得判成功。取消尝试关闭实际上游连接，但不能承诺厂商不再计费。若使用SDK，其隐式重试必须明确关闭，以满足M09。

### 一次聊天的时序与失败位置

```mermaid
sequenceDiagram
 participant V as Vue
 participant A as FastAPI/应用服务
 participant D as PostgreSQL
 participant E as Run执行器
 participant P as Provider
 V->>A: POST runs + 幂等键
 A->>D: 授权后受理事务/重放查询
 D-->>A: 原Run或已提交新Run
 A-->>V: Run引用
 A->>E: 仅新Run提交后启动
 V->>A: GET events（只订阅）
 E->>D: pending→running条件更新
 E->>P: 一次模型请求
 P-->>E: delta/usage/finish
 E->>D: 检查点（受删除/终态/fence约束）
 E-->>V: 经订阅器发送标准事件
 E->>D: 正文/Effective/终态/usage一致提交
 E-->>V: 权威终态事件
```

- 受理前失败：没有新用户消息/Run或上游调用；重放查到已有结果则不再占用资源。
- 提交后、上游发起前进程退出：已保存输入保留，恢复标interrupted，不重发。
- 上游已输出、检查点前进程退出：只恢复已提交正文，UI重新以服务端快照为准。
- 删除先提交：正文写入拒绝，执行器仍收尾非内容元数据；完成先提交：原合法终态保持，会话仍不可见。
- 浏览器断线或认证退出：仅失去订阅，Run继续；禁用用户另外发送取消意图。
- 状态库不可用：不能继续接受新生成；不得在无法确认持久状态时尝试“补调用”。错误必须可观察，恢复后再判断中断。

### Vue组件与模块结构

建议apps/web/src/features/chat下分ConversationSidebar、MessageList、MessageItem、ReplyVersionSwitcher、Composer、RunStatus；useConversation负责查询及版本选择，useRunStream负责订阅与快照，api client仅封装契约。是否使用Pinia由实际跨页面状态需求决定，不因LobeHub使用Zustand就引入复杂全局store。

apps/server/src/modules按identity/conversations/messages/generation/context/models/usage/streaming/lifecycle划分；小模块可保持少量文件。models/adapters下分别openai.py、deepseek.py、local.py；数据库及迁移在服务端目录。packages/shared只放生成的TS契约及前端纯工具，Python模型是契约源。API基础路径沿用现有设计，不能照搬tRPC路由和共享TS类型导入方式。

### 最小实现与后续扩展

第一阶段只实现一层文本输入/输出、一条服务端执行路径和一份每Run用量汇总。未来添加Provider通过端口扩展；未来上下文来源可接入ContextBuilder之前的明确入口；消息内容通过type扩展。当前不建设通用processor插件系统、AgentRuntime、持久消息总线或任务恢复编排。

对照LobeHub不能推断本项目已经具备：跨进程恢复、强一致SSE撤销、端到端只计费一次。相关验证仍由T01/T02及后续业务测试承担。架构Gate保持HOLD，产品Gate保持PASS。

Q05/Q06/Q07：受理时固定部署系统指令与管理员模型参数，用户仅选可用模型；默认失效要求显式重选，不自动替代。首条受理输入触发标题，新受理Run更新活动时间，重放/增量/完成/查看不更新。详见PRD业务章节及API、数据库补充。
