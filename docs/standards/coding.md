# 工程规范 v0.1

状态：本轮建立的项目规范；依赖具体框架的部分随选型批准后锁定。需求不变，遵循根 AGENTS.md。

## 目录与依赖

前端采用pnpm workspace，Python后端独立管理依赖：apps/web（Vue 页面、features、API 客户端），apps/server（HTTP、modules、bootstrap），packages/shared（生成的TypeScript契约/客户端及必要前端纯工具，不供Python直接导入），apps/server/src/db（schema、migrations、仓储基础），tests（integration/e2e/fixtures）。docs 保留现有文档。顶层目录已按用户要求建立；内部模块、数据库目录及工具链仍为待实施设计。

后端模块目录采用 routes.py / service.py / repository.py / schemas.py，只有出现真实职责才拆文件；不为每个函数建立接口。依赖方向：HTTP → 应用服务 → 领域规则/端口 → 基础设施实现；跨模块通过公开服务或接口，禁止读取他模块内部状态。共享契约无 ORM/环境依赖，db 不依赖 web；测试工具不能进入生产包。

前端文件 kebab-case、Vue组件 PascalCase，TS变量/函数 camelCase；Python模块/函数/变量 snake_case、类 PascalCase；数据库 snake_case。接口 DTO 不直接序列化数据库行。

## 前端 TypeScript 与 JSDoc

启用 strict、noUncheckedIndexedAccess、exactOptionalPropertyTypes、useUnknownInCatchVariables；统一 ESM，类型导入使用 import type。外部错误/JSON 使用 unknown 并缩窄；不用非空断言代替校验，不在异步函数丢弃 Promise。时间使用服务端 UTC 时间，接口 ISO 8601，数据库 timestamptz；预算周期单独按配置时区计算。金额采用十进制字符串和数据库 numeric，不用浮点累积。

前端公开函数和复杂状态规则使用 JSDoc：一句目的、必要 @param、@returns、@throws、权限/副作用及事务要求；仅复杂并发约束解释原因。内部简单函数和 UI 回调不强制机械注释。禁止过期注释，行为变化同步更新。

业务状态使用判别联合和穷尽检查；Message 状态与 Run 状态不同类型。后端Pydantic模型是API契约源，导出OpenAPI后生成TypeScript类型；SSE模型显式导出，禁止两份手写契约漂移。格式化由 Prettier、静态检查由 ESLint 驱动，具体版本在初始化锁定。

## 后端 Python 与 docstring

使用类型注解及Pydantic边界校验，外部输入不靠Any绕过验证。公开服务、Provider接口、复杂事务函数用docstring说明Args、Returns、Raises及权限/副作用；不写JSDoc或重复注释。候选质量工具Ruff、mypy、pytest在初始化定稿。货币使用Decimal，时刻使用带时区datetime；JSON金额仍为字符串，接口字段保持已定义camelCase，由序列化别名明确映射Python snake_case。

异步I/O不使用阻塞调用；任务归应用执行器管理，请求依赖的数据库session不得被长时Run复用。Run执行器按阶段创建短事务，事务不跨模型网络请求。Python依赖不进入pnpm；前端不能直接复用Python类，生成契约需可重复验证。

Vue采用SFC、Composition API和TypeScript；vue-tsc为独立检查，禁止仅依靠Vite构建。依赖工具版本未锁定前不宣称工程已可运行。

## HTTP、错误与日志

接口遵循 docs/architecture/api.md；已认证写操作验证身份、归属、输入和 CSRF；首次登录以严格 Origin、JSON Content-Type 和限流保护，禁止相信 ownerUserId 请求字段。公开错误形如 {error:{code,message,requestId,details?}}，details 仅允许字段校验信息。保留服务端 cause，响应不带堆栈或上游原文。可重试的传输失败与新生成分开：自动重连只读订阅，模型生成不自动重试。

使用结构化 JSON 日志，字段 time/level/requestId/userId/conversationId/runId/provider/model/status/errorCode/durationMs；缺失字段省略。Request ID 每次 HTTP 唯一，逻辑幂等标识另存，不混用。日志只允许白名单字段；密码、Cookie、Authorization、连接串、模型密钥、Prompt/回复必须脱敏或不记录。普通日志保留 7 天，审计单独管理。度量只记录非内容信息。

## Git、权限与安全

初始化经用户确认后使用 main + 短期任务分支；提交前检查 diff 和 secrets，不在已运行任务中自行切分支。提交前格式化、类型检查及相关测试通过；生成锁文件随依赖变更提交。数据库迁移只追加已发布迁移，禁止对共享数据库运行 schema push；破坏性变更先备份和验证恢复。

运行用户遵循最小权限，迁移账号与应用账号分离；浏览器无 Provider 密钥。敏感配置由本机受控环境或加密存储提供，Git 仅存变量名称与占位值。Markdown 禁用原始 HTML 并过滤链接协议；不渲染未经净化的模型 HTML。所有监听限制回环，校验 Host/Origin，开发代理也不公开。不得把管理员身份作为查看他人正文的捷径。

## 测试与完成定义

按 docs/standards/testing.md 关联 PRD 验收编号。新增业务必须有正常、非法输入、越权及适用的状态/一致性测试。修复用真实失败重现而非镜像实现。对时间和流用可控时钟/屏障，不靠任意 sleep 判定竞态。

完成定义：需求/契约/实现一致，相关检查通过，无秘密泄露，无已知破坏性回归，更新文档并说明未执行部分。当前只有文档与最小目录/元数据骨架，本规范不宣称任何质量命令已通过。
