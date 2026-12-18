# AI Chat Platform

本机部署、多用户、多模型文本聊天平台。当前处于项目准备和设计阶段，产品Gate为PASS，业务开发尚未获准。2026-11-27已确认后端Python + FastAPI、前端Vue；Vue使用TypeScript/Vite工程方案，配套版本与工具链仍待初始化验证。

## 目录

```text
.
├── AGENTS.md
├── README.md
├── package.json
├── .env.example
├── .gitignore
├── .codex/                         # 项目配置预留，当前无生效配置
├── docs/
│   ├── prd/                       # requirements.md、gate-review.md
│   ├── architecture/              # overview.md、database.md、api.md及评审/选型
│   ├── design/                    # ui-guidelines.md
│   ├── standards/                 # coding.md、testing.md
│   └── plans/                     # implementation.md、环境/验收/准入报告
├── apps/
│   ├── web/
│   └── server/
├── packages/
│   └── shared/                    # 共享契约、类型及必要纯工具
└── tests/
```

数据库实现规划放在apps/server/src/db，仅服务端访问，不进入shared。packages/shared保存由后端OpenAPI生成的TypeScript契约/客户端及必要前端工具，Python不直接导入此包。共享包不能导出服务端凭据或数据库连接。空目录使用.gitkeep保留。

## 文档入口

- [产品需求](docs/prd/requirements.md) / [产品评审](docs/prd/gate-review.md)
- [总体架构](docs/architecture/overview.md) / [数据库](docs/architecture/database.md) / [API](docs/architecture/api.md)
- [FastAPI与Vue技术栈决策](docs/architecture/framework-comparison.md)
- [编码规范](docs/standards/coding.md) / [UI规范](docs/design/ui-guidelines.md)
- [实施计划](docs/plans/implementation.md) / [开发准入](docs/plans/development-gate-review.md)
- [准备报告](docs/plans/preparation-report.md) / [环境方案](docs/plans/environment.md)
- [测试策略](docs/standards/testing.md) / [验收矩阵](docs/plans/acceptance-matrix.md)

## 运行状态

当前没有可运行应用、依赖或dev/build/test脚本。package.json仅保存项目元数据，不能执行npm run dev或pnpm dev。未初始化Git，未安装依赖，也未生成锁文件。

开发环境方案已确认：宿主机运行前后端，Docker Compose仅运行PostgreSQL；Compose文件将在后续授权初始化时创建。前后端框架已确认；获得工程初始化授权后，再配置工具链、数据库与命令；届时补充可验证的运行步骤。

.env.example是配置契约示例，尚无程序加载；真实值仅保存在本机.env，不能提交Git。未配置有效预算时不得调用云模型。.codex仅预留目录，不生成未经确认的Codex设置。

Python后端将使用apps/server/pyproject.toml及独立依赖锁文件；根package.json仅用于前端工具链，不代表后端运行时。当前未创建Python运行工程，也没有可执行的启动命令。

## 源码参考与需求澄清

- [LobeHub源码参考与适用边界](docs/architecture/lobehub-reference.md)
- [架构疑点产品确认记录Q01–Q08](docs/prd/architecture-questions.md)

参考分析不改变FastAPI/Vue选型，建议项未经确认不写入产品规则。
