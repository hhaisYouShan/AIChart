# 技术栈决策记录

2026-11-27 用户明确选择：**后端 Python + FastAPI，前端 Vue**。此前 React、Node.js 后端及 Fastify/NestJS 比较已被本决定替代，不再属于待选项。文件路径保留以兼容既有引用。

| 范围 | 当前决定 | 状态 |
|---|---|---|
| 后端语言与框架 | Python + FastAPI | 用户已确认 |
| 前端框架 | Vue；采用Vue 3 + TypeScript + Vite作为工程方案 | Vue已确认，其余版本和工具链初始化时验证 |
| 数据库/环境 | PostgreSQL；宿主机前后端，Compose仅数据库 | 沿用既有设计与已确认环境方案 |
| Python数据访问/迁移 | 候选SQLAlchemy + Alembic | 技术提案，不视为用户已批准 |
| 包与工具 | 前端pnpm；Python使用独立pyproject.toml和依赖锁定，候选uv | 初始化前定稿，不安装依赖 |

Node.js仅作为前端构建/测试工具运行时，不再承担API或Run执行。根package.json只服务前端工具链；apps/server不创建package.json，不纳入pnpm作为Python依赖管理手段。

跨语言契约以FastAPI/Pydantic模型导出OpenAPI，生成前端TypeScript类型或客户端至packages/shared；Python不导入TypeScript包。SSE事件模型需显式纳入契约导出与验证，不能假设普通REST OpenAPI会自动描述全部事件。生成器选型留给初始化，不维护两套手写DTO。[FastAPI官方客户端生成说明](https://fastapi.tiangolo.com/advanced/generate-clients/)。

Vue采用SFC与Composition API的工程方案，类型检查独立使用vue-tsc，不能把Vite构建成功当作类型检查通过。[Vue官方TypeScript说明](https://vuejs.org/guide/typescript/overview)。

本决定不更改产品范围、Run规则、数据库关系或REST/SSE业务语义；产品Gate保持PASS。框架选择关闭决策D01（非开发任务D01身份权限），不等于授权安装依赖或开发业务。
