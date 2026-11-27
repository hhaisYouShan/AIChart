# 环境与初始化方案

2026-11-18 已确认：Docker Compose 仅运行 PostgreSQL；web/server在宿主机运行。环境方案尚未执行；后续目录整理已添加最小package.json和.env.example，但未创建Compose文件、未git init、未安装依赖或启动服务。

## 历史环境证据（2026-11-18，非当前复测）

| 检查 | 实际结果 | 不能据此推断 |
|---|---|---|
| 初始目录 | 仅docs/prd/requirements.md、docs/prd/gate-review.md | 没有可复用业务模块 |
| Git | git status返回not a git repository | 没有已验证远端或分支策略 |
| Node/npm/pnpm | v22.18.0 / 11.7.0 / 10.26.1 | 所有候选依赖兼容、安全补丁已就绪 |
| Docker/Compose | 28.3.2 / v2.39.1-desktop.1 | daemon可用 |
| Docker daemon | docker info无法连接本机socket | 不认定Docker未安装；未自行启动Desktop |
| PostgreSQL客户端 | psql 17.10(Homebrew) | 数据库服务已启动或版本相同 |
| 密钥、模型、预算 | 未读取私密配置，也未调用模型 | 云凭据/本地模型已可用 |

## 下一阶段初始化顺序（待授权）

1. 落实FastAPI/Vue：验证Python及独立包管理工具，锁定Python版本；另锁定前端Node兼容LTS补丁与pnpm版本，git init和.gitignore，保留现有docs及AGENTS。
2. 建立前端workspace/web/shared及独立Python server/pyproject最小工具链，仅空构建/测试入口；提交锁文件，禁止latest浮动。
3. Compose数据库绑定127.0.0.1，独立命名volume、开发与测试库分开；无默认生产密码。启动daemon并验证health后迁移空库。只验证新项目数据库，不检查或修改其他项目库。
4. 生成不含真实值的.env.example，校验必填项；启动时非回环Host直接拒绝，不自动fallback为0.0.0.0。
5. 按P02/T01/T02执行测试并记录机器信息；确认质量脚本可用后再评估业务准入。

## 配置契约（建议默认，不是已加载值）

| 配置 | 规则 |
|---|---|
| SERVER_HOST / PORT / WEB_DEV_PORT | 固定回环，建议3001/5173；冲突明确报错 |
| DATABASE_URL / MIGRATION_DATABASE_URL / TEST_DATABASE_URL | 机密；独立权限/测试库，禁止提交Git |
| SESSION_SECRET / MODEL_SECRET_KEY | 本地安全生成，不设公开默认值；模型配置密钥加密主密钥不入库 |
| SESSION_TTL | 建议12小时绝对有效期；自然过期停止订阅 |
| PROVIDER_ENDPOINTS / API_KEYS | 管理端受控配置或安全环境加载，不回显；不扫描用户其他配置找密钥 |
| LOCAL_MODEL_ENDPOINT | 候选Ollama回环服务，实际模型待选；不自动下载大型模型 |
| TIMEZONE | 默认部署主机时区，本机上下文Asia/Shanghai；可显式覆盖 |
| RUN_TIMEOUT / CHECKPOINT_INTERVAL | PRD默认120秒；检查点建议约1秒 |
| USER_ACTIVE / PLATFORM_ACTIVE / REQUEST_RATE | 默认2/5/10次滚动60秒；同会话固定1 |
| DAILY_CLOUD_CALLS / BUDGET | 默认100次/自然日；预算金额、币种、周期必须显式设置，否则关闭云调用 |
| LOG_RETENTION / DELETED_RETENTION | 7天 / 30天；审计独立策略待确认 |

配置错误不打印连接串或密钥。初始化CLI用受控终端读取管理员密码，不通过命令行参数暴露；有管理员时不能重复无条件创建。恢复凭证只本机执行、记录审计、撤销旧会话。

## 未知与验收

尚未验证daemon可用、PG实例、端口占用、目标机器性能、实际Provider及价格。此类事实只能在授权初始化/集成阶段验证，不在本轮编造通过结果。发布前验证回环监听及干净初始化/受控恢复、数据清理；外部备份由维护者管理，本项目不自动安装备份系统。

2026-11-27已确认FastAPI/Vue；Python、ASGI服务、包管理/ORM/迁移工具尚未安装或验证。Node仅用于前端构建测试，不能把历史Node检查当作Python环境准入证据。
