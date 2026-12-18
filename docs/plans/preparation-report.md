# 项目准备报告

日期：2026-11-18。结论：这是只有需求文档的新项目，准备规范与设计草案已完成，产品Gate保持PASS，正式业务开发Gate为HOLD。

## 现状与复用

开始时只有 docs/prd/requirements.md 与 docs/prd/gate-review.md，没有源码、package.json、锁文件、数据库迁移、测试或Git仓库。git status明确返回not a git repository。可复用的是PRD v1.2、B01–B14、M01–M13、C01–C06和137项验收定义，不存在可复用业务模块。没有覆盖磁盘既有AGENTS；新AGENTS保留用户提供的四项工作原则。

工具版本和daemon错误证据见 [环境方案](environment.md)。未读取密钥、连接数据库、调用模型或启动Docker，因此模型可用性、数据库服务和性能均未知。

## 本轮交付索引

| 文件 | 用途 |
|---|---|
| [AGENTS.md](../../AGENTS.md) | 协作、阶段授权、编码前思考、精准改动及验证规则 |
| [engineering-standards.md](../standards/coding.md) | Python/docstring、Vue/TypeScript/JSDoc、目录、接口、错误、日志、Git、安全和测试规范 |
| [framework-comparison.md](../architecture/framework-comparison.md) | 2026-11-27已确认FastAPI/Vue，配套工具和版本待定稿 |
| [architecture.md](../architecture/overview.md) | 模块职责、运行流程、认证/SSE、执行实例恢复和清理设计 |
| [database-design.md](../architecture/database.md) | 实体、外键、唯一约束、事务、迁移与清理 |
| [api-design.md](../architecture/api.md) | REST输入/响应、错误、权限、幂等和SSE事件/恢复 |
| [architecture-review.md](../architecture/gate-review.md) | 产品/前端/后端/测试视角及独立Agent实际草案复审 |
| [environment-plan.md](environment.md) | 工具实测、已确认部署方案、初始化步骤及配置清单 |
| [testing-strategy.md](../standards/testing.md) | 分层测试、故障注入、真实Provider及性能基准提案 |
| [acceptance-matrix.md](acceptance-matrix.md) | 153项逐条关联测试层、责任任务与待生成证据 |
| [development-plan.md](implementation.md) | P/T/D/V任务、文件范围、依赖、串并行及验收 |
| [development-gate-review.md](development-gate-review.md) | 分层准入、D01–D05人工决策与最终HOLD结论 |

原PRD及原Gate Review保持不变：它们记录上一轮产品基线，本轮设计以新文档补充，不把既有阶段“停止于文档”的历史记录误作禁止当前已授权架构设计。

## 独立审查汇总

产品/测试Agent检查PRD规则与验收：没有新产品Blocking；真实三类模型和性能基准不能被模拟测试替代。架构Agent检查数据/生命周期：支持单进程模块化单体，强调受理和终态两个事务。

随后两者对实际落盘草案复审，识别登录CSRF引导循环、迟到usage处理、Provider凭据快照、缺失引用字段、计划依赖及原型验收误标风险。主Agent已修正文档并在architecture-review记录关闭程度；运行机制仍需未来T01/T02验证，没有把文字修订当作测试通过。

## 当前建议

框架决策D01已于2026-11-27关闭：FastAPI/Vue；宿主机前后端+Compose数据库继续沿用。首批建议P00→P01→P02→T01/T02，取得工具链和关键机制证据后，再单独确认进入D01–D07业务开发。

所有新增文件均为Markdown文档；没有git init、依赖安装、业务代码或迁移执行。产品PASS不等于业务开发授权，详细准入结论见development-gate-review。

## 后续目录整理记录

按用户指定布局迁移文档至prd、architecture、design、standards、plans，更新AGENTS及文档引用。新增README、仅项目元数据的package.json、无真实值的.env.example、.gitignore及空的.codex/apps/web/apps/server/packages/shared/tests目录。此前报告的“只有Markdown”描述限于准备报告交付时；当前已有上述非业务骨架。新增UI行为规范引用既有PRD，未决定视觉主题。共享契约路径改为packages/shared，数据库实现规划归apps/server/src/db，不向前端共享。

没有安装依赖、生成锁文件或业务脚本，FastAPI/Vue已确认，Python工具链仍待验证；业务开发Gate保持HOLD。
