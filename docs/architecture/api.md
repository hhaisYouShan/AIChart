# REST / SSE 接口设计 v0.1

设计契约，未实现或执行接口验证。后端已确认FastAPI，前端已确认Vue；业务契约保持不变，Pydantic/OpenAPI负责跨语言契约源。前缀 /api/v1，同源 Cookie 认证；普通用户无跨用户查询能力。

## 公共协议

ID 为 UUID 字符串，时间 ISO 8601 UTC，金额十进制字符串，未知用量为 null + source=unknown。列表 {items,nextCursor}，limit 默认20、上限100；游标不暴露正文。成功单资源直接返回对象，错误 {error:{code,message,requestId,details?}}。所有输入运行时 schema 校验；未知写字段拒绝。已认证写操作要求 Origin 与 session 绑定 CSRF 校验。首次登录采用严格 Origin、application/json 和登录限流防护，不要求尚未签发的 session CSRF token；登录成功后才签发该token。

401 AUTH_REQUIRED/AUTH_FAILED；403 管理员角色不足；私密资源不存在/他人资源/软删均404 RESOURCE_NOT_FOUND；422 VALIDATION_FAILED/CONTEXT_LIMIT_EXCEEDED；409 IDEMPOTENCY_CONFLICT/RUN_ALREADY_ACTIVE/操作范围不合法；429 USAGE_LIMIT_EXCEEDED/PLATFORM_BUSY；模型错误转平台语义，HTTP已受理后通过 Run 状态表达，不伪造新的HTTP失败。上游堆栈/密钥/完整错误原文不返回。

## 路由目录

| 方法与路径 | 输入 | 输出/权限及副作用 |
|---|---|---|
| POST /auth/login | username,password | 200 user + CSRF token，设置会话 Cookie；通用失败及登录限流 |
| GET /auth/me | 无 | 200 user + CSRF token；无效会话401 |
| POST /auth/logout | 无 | 204，当前会话撤销并停止其 SSE；Run 继续 |
| PUT /auth/password | currentPassword,newPassword | 204，其他会话失效；建议保留当前；Run继续 |
| GET /admin/users | cursor,limit | 用户安全字段，Admin |
| POST /admin/users | username,displayName,password | 201 普通用户；不支持传role提升 |
| PATCH /admin/users/:id | status | 200；禁用撤销全部认证/推送并请求取消 Run |
| POST /admin/users/:id/password-reset | newPassword | 204；全部旧会话失效，Run继续；审计不含密码 |
| GET /conversations/:id | 无 | 200本人未删会话，含activeRunId；他人/已删404 |
| GET/POST /conversations | 列表游标 / {modelId?} | 200列表/201会话，owner取认证主体 |
| PATCH /conversations/:id | title 或 defaultModelId | 200；手动标题不自动覆盖；模型改变仅后续 Run |
| DELETE /conversations/:id | 无 | 204，自己的已删会话重复删除仍204；他人/不存在404；禁止新正文写回 |
| GET /conversations/:id/messages | beforeTurn,limit | 200 turns，user、Viewed、Effective、Run状态及activeRunId；稳定轮次分页 |
| GET /turns/:id/versions | cursor,limit | 200 版本列表，含模型和状态，不混为有效路径 |
| PATCH /turns/:id/viewed-version | versionId | 200 当前Viewed/Effective；只能选择同轮；无写Effective接口 |
| POST /conversations/:id/runs | 见下方 | 202首次受理或200重放，返回原Run引用 |
| GET /runs/:id | 无 | 200权威持久状态、文本、offset/revision、用量、Viewed/Effective |
| POST /runs/:id/cancel | 无 | 200当前Run状态 + cancelRequested；请求取消不保证已cancelled，重复幂等 |
| GET /runs/:id/events | Last-Event-ID可选 | SSE，只订阅不创建Run；失效立即停止受保护推送 |
| GET /models | 无 | 200启用模型安全信息和cloud/local，不含endpoint密钥 |
| GET/POST /admin/providers | 无 / type,endpoint,secret? | 管理配置；secret写入不回显，查询仅configured标记 |
| PATCH /admin/providers/:id | endpoint?,secret?,enabled? | 200安全配置；已有Run使用受理时捕获的endpoint/参数及仅内存凭据执行快照 |
| GET/POST /admin/models | 无 / providerId,model,limits,pricing | 管理模型，不自动探测产生收费调用 |
| PATCH /admin/models/:id | enabled?,limits?,defaults?,pricing? | 200；禁用阻止新请求，同参数旧重放仍关联原Run |
| GET/PUT /admin/limits | 无 / 用户平台限额、预算金额和统一币种配置（固定自然月） | 200，禁止同会话上限调大；预算变更不清空历史消费 |
| GET /usage/me | from,to | 200个人非正文用量；聚合明细不重复计数 |
| GET /admin/usage | from,to | 200平台非正文汇总，绝不返回Prompt/回复 |
| GET /health/live, /health/ready | 无 | 200/503；仅最少健康状态，不泄露配置 |

管理员初始化和管理员凭证恢复仅本机 CLI，不提供未认证 HTTP 管理后门。最后管理员处理不是新增用户管理能力；MVP 管理入口仅面向普通用户。

## Run 命令与幂等

请求头 Idempotency-Key 必填。send body={operation:'send',text,modelId}；regenerate/retry body={operation,sourceUserMessageId,modelId}，禁止混传text复制输入。普通用户提交temperature、max output或parameters等生成参数返回422 VALIDATION_FAILED；仅管理员模型配置接口可修改支持的参数。实际限额、模型能力、归属及末轮校验在服务端。

响应示意：{runId,userMessageId,assistantMessageId,turnId,status,replayed,requestId}。requestId 是本次HTTP，Run的 originatingRequestId 稳定，不能把两者混淆。参数hash覆盖规范化后的operation/conversation/source/text/model（仅客户端请求字段；不混入当前管理员参数快照）；相同字段顺序不应制造冲突，不擅自trim有意义正文。幂等作用域 (userId,operation,key)，保留至会话物理清理；客户端不复用旧key发新意图。

并发同键同参只能一次受理，后续返回同Run；同键异参409。重放不重复扣减资源，但权限/软删除检查仍先行。新请求受理后在模型调用前崩溃，恢复为interrupted，不补调用。DELETE/取消本身状态幂等；Viewed更新是绝对值设置而非翻页增量。

## SSE 事件契约

统一 envelope={eventId,sequence,requestId,runId,messageId,type,payload}。eventId 为 runId:sequence；sequence 同Run单调，内存事件序号不要求持久事件日志。崩溃后的旧Run只提供权威快照终态，不继续原增量序列。snapshot 不参与历史delta追加。

| type | payload | 客户端处理 |
|---|---|---|
| run.snapshot | status,text,persistedOffset,contentRevision,usage,viewedVersionId,effectiveVersionId,watermark | 替换本地正文和状态，重置偏移；不是append |
| message.start | versionId,modelId | 显示生成占位 |
| message.delta | startOffset,endOffset,text | 仅接受预期偏移且序号未处理的增量；重复丢弃，缺口重新取snapshot |
| message.completed | text,contentRevision,offset | 权威完整内容替换，Run completed |
| message.failed | errorCode,text,contentRevision | 展示失败和partial/空状态 |
| run.cancelled / run.interrupted | text,contentRevision,reason | 展示终态并停止追加 |
| usage.updated | source,inputTokens?,outputTokens?,cost?,currency? | actual/estimated/unknown分开展示 |

可靠的迟到usage可在终态后通过usage.updated或GET状态返回，按actual优于estimated/unknown幂等补充，不改正文/终态/Effective，不再次释放并发名额。

所有终态事件由终态事务成功后产生；SSE断开不是完成或取消。心跳是SSE注释，不携带受保护内容。未登录先返回401；连接已建立后认证失效，停止受保护发包并关闭流，前端通过me查询显示登录要求。

### 无重放日志的恢复算法

按Run订阅串行屏障注册待发送缓冲区→读取持久snapshot及其offset/revision→建立快照后的直播基线→先发送snapshot，再发送从该基线开始的delta。若已有未持久化正文，执行器在屏障内提供从persistedOffset起的内存补齐；缓冲区按offset去重。终态在屏障期间产生也必须缓冲并发送，不能读完snapshot后再注册而丢失完成事件。缓冲超限直接关闭并要求快照恢复，不无限占内存。Last-Event-ID仅作去重提示，不承诺全部delta重放。

offset 定义为已解码文本的 Unicode code point 数，不以网络字节或JS UTF-16长度混用；UTF-8跨块解码与offset换算必须契约测试。数据库版本与事件序号分别表达持久进度和传输顺序。

本协议需 T02 原型验证后冻结；不能凭文档宣称已解决快照与直播竞态。

## Q01–Q08 契约同步（已确认产品口径）

- Run 快照增加规范化 finishReason / errorCode；正常完整拒答为 completed，截断、过滤错误、空正文为 failed。建议稳定错误码 OUTPUT_LIMIT_REACHED / CONTENT_FILTERED / EMPTY_RESPONSE，最终命名在契约冻结时校验；已受理失败通过 message.failed 和查询状态表达，不改 HTTP 202。
- POST runs 受理事务同时计次、设置新 Viewed、更新 activity_at，首次用户输入创建自动标题；重放不重复这些副作用。Viewed PATCH 以最后成功保存值为准；其他标签页重新加载时取权威值，无新增实时同步协议。
- 默认模型不可用时不自动替代；GET conversations 返回已保存选择，GET models 提供可用选项。模型和参数快照属于 Run，不能由后续配置改写。同参幂等重放不重新校验当前模型配置，不因管理员参数改变产生冲突。
- 系统指令只由部署配置提供，无新增业务编辑接口。受理时固定快照，不通过公开响应暴露内部指令。
- limits/usage 契约明确平台单币种（默认USD）、配置时区自然月、acceptedPeriod、acceptedCloudGenerationCount、reservedCost 和 usage source；币种不匹配配置拒绝。预算金额仍由管理员设置，不引入任意周期或自动换汇。未知费用与预留占用分开展示，跨月归原期，迟到可靠用量幂等调整。
- 保留期限按 PRD Q08；用量查询区分仍可查的90天明细与12个月汇总，二者不重复累加，无新增正文归档接口。

关联验收 AT-Q-001–016。以上为设计契约，尚未生成 schema 或运行测试。
