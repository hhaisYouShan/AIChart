# 开发阶段与任务计划 v0.2

当前仅规划，以下文件路径是未来目标，不表示已创建。用户未授权业务开发；首批可实施指满足依赖并获得授权后可开始。

## 依赖顺序

```mermaid
flowchart TD
 A[批准选型和阶段范围] --> P01[初始化骨架]
 P01 --> P02[配置与测试基础]
 P02 --> T01[数据库并发验证]
 P02 --> T02[SSE认证与恢复验证]
 T01 --> D01[身份权限]
 T01 --> D02[受理与限额]
 D01 --> D02
 D02 --> D03[版本上下文]
 D03 --> D04[执行收尾恢复]
 T02 --> D05[事件订阅]
 D04 --> D05
 D05 --> D06[完整聊天UI]
 D04 --> D07[管理与生命周期]
 D06 --> V01[全量验收]
 D07 --> V01
```

| ID | 目标与涉及文件 | 依赖 | 验收标准 | 并行边界 |
|---|---|---|---|---|
| P00 | 落实已确认FastAPI/Vue，锁定版本与文档契约；docs/architecture/*.md、docs/architecture/framework-comparison.md | 人工决定 | 决策记录有选项/理由/日期；技术待办明确 | 可与环境准备并行 |
| P01 | Git和workspace骨架；前端package.json/pnpm-workspace.yaml/锁文件/tsconfig；后端apps/server/pyproject.toml及Python锁文件 | P00+明确授权 | 前后端独立干净安装、静态/类型/测试入口与前端构建成功；无业务功能 | 串行公共文件，禁止多人同时改锁文件 |
| P02 | 配置校验、日志脱敏、独立测试DB及CI脚本；apps/server/src/config、tests/helpers、compose.yaml、.env.example | P01；Docker可连接 | 回环绑定、无密钥入Git、仅迁移基础设施/空迁移执行验证（正式schema迁移归T01）、测试隔离 | web空页面/测试工具可由独立任务并行 |
| T01 | 真实PG验证受理、唯一活跃、终态、删除与计量；tests/integration/transactions、apps/server/src/db | P02+schema契约 | AT-CROSS-006–009、AT-RUN-008–010对应机制子场景及正式schema空库迁移反例通过，不能关闭完整AT，记录证据 | 与T02并行，公共schema由一人维护 |
| T02 | SSE快照/直播和认证失效原型；tests/integration/stream、packages/shared | P02+事件契约 | AT-CROSS-010–015相关机制子场景验证，不能关闭完整AT，丢终态/缺口/缓冲超限可恢复 | 与T01并行；无完整聊天业务交付承诺 |
| D01 | 认证/用户/安全CLI；apps/server/src/modules/identity、users、cli | T01；授权业务阶段 | AT-AUTH/USER/SEC相关；改密重置禁用权限，CLI不设默认密码 | 可与Provider适配独立准备并行 |
| D02 | 会话/消息受理、幂等与限额；modules/conversations、generation/admission、usage | D01、T01 | AT-CONV/MSG/CHAT-006/007、CROSS-004–007；失败无孤立输入 | 共享事务由单负责人实现 |
| D03 | 版本/Context；modules/messages、context | D02 | AT-REGEN/CONTEXT、CROSS-001–005/015；预算裁剪不丢当前输入 | Provider适配可并行，接口先冻结 |
| D04 | Gateway三适配器、执行器、检查点/取消/超时/恢复；modules/models、generation/executor | D03、T01 | AT-MODEL/RUN/CANCEL/ERROR/RECOVERY；CROSS-008/009 | 三Provider适配可独立，统一契约测试 |
| D05 | REST订阅/SSE与会话失效；modules/streaming、contracts/events | D01、D04、T02 | AT-CHAT/RECOVERY、CROSS-010–015；无受保护迟到推送 | 服务端API与web客户端按冻结协议并行 |
| D06 | 登录/聊天/设置UI；apps/web/src/features | D05（此前仅可基于mock并行开发） | 多轮、停止、版本、空回复重试、分页阅读位置、Markdown安全E2E | 页面按feature分工，路由/状态契约统一 |
| D07 | 管理模型/限额、用量、清理；modules/admin、lifecycle及web/admin | D01、D04 | AT-USAGE/DATA/DEPLOY；软删30天、日志7天、汇总不含正文 | 与D06并行，预算schema不能双写 |
| V01 | 三Provider真实验收、故障/安全/性能与部署；tests/e2e、docs验收报告 | D06、D07、模型预算就绪 | acceptance-matrix 全部有证据，干净环境重现 | 各测试可隔离并行，最终整合串行 |

首批建议仅批准 P00→P01→P02→T01/T02，先证明状态与订阅机制，再放行业务 D01–D07。T01/T02仍会产生验证代码，本轮不执行，必须包含在用户批准的下一阶段范围中。

任务完成必须写实际改动、测试命令、证据路径、未决问题和下游契约变更；不以固定工期承诺未知复杂度。任何子Agent不得自动拉起下游任务，协调Agent按依赖与用户授权推进。

## LobeHub参考后的阶段交付（2026-11-27）

沿用原P/T/D/V编号，保留原137项并补充16项验收追踪。[源码参考](../architecture/lobehub-reference.md)只指导职责和风险边界，不引入LobeHub的Agent、工具或多运行时功能。[产品确认Q01–Q08](../prd/architecture-questions.md)已关闭，相关技术实现和验收仍待完成。

| 阶段 | 任务与具体交付 | 完成判定 | 进入下一阶段的条件 |
|---|---|---|---|
| 0 契约收敛 | P00：Q01–Q08已确认；确定Python数据工具、Provider协议及TS契约生成路线 | 决策有明确选项、责任与验收；未决项对应受影响任务，不假定批准 | 骨架授权与技术基线；Q01–Q08产品口径已关闭 |
| 1 工程与机制 | P01/P02、T01/T02：Python/Vue可构建，测试DB、身份stub和模拟流；检查受理/终态/快照/认证屏障 | 质量命令有真实输出；数据库竞争与订阅机制证据；不将原型标为完整AT通过 | T01完成才进入对应数据业务，T02完成才放行正式订阅；用户批准业务阶段 |
| 2 最小聊天闭环 | D01/D02，D03的文本基础、D04的单模拟Provider、D05的基础订阅、D06的最小页面 | 登录→新会话→保存输入→显示流→完成→刷新读取；使用真实PG，预算规则不靠UI绕过 | 同会话单活跃、用户隔离、重复请求不重复调用通过 |
| 3 生命周期和版本 | 完成D03/D04/D05，D06版本/错误UI | 取消/超时/刷新/服务中断/末轮重试/Viewed与Effective/删除竞态全部连通 | CROSS-001–015通过相应真实业务集成，不只原型 |
| 4 三Provider和管理 | D04三适配器、D07管理/用量/清理、D06完整页面 | 管理员能安全配置模型和预算；OpenAI/DeepSeek/本地各1真实模型；普通用户看不到密钥和他人正文 | 真实模型与预算就绪；unknown用量可解释，不重复结算 |
| 5 系统验收 | V01：干净安装、权限、故障、清理、性能、153项证据归档 | 每项有测试位置与实际结果；未运行不写通过；评审运行限制 | 单独发布Gate，不由文档或本地happy path自动放行 |

阶段2的模拟Provider是测试夹具，不是新增产品模型，也不能代替阶段4真实验收。阶段2只交付纵向闭环，不能宣布D03–D06整体完成。D06可在P01后先做基于冻结契约的空状态/组件测试，与后端并行；正式联调仍依赖D05。

### 第一批可实施任务（下一次明确授权后）

1. P00：已完成Q01–Q08产品确认记录；后续锁定契约schema组织；校验已有PRD/API命名，不擅自更改需求。产物：文档决策及接口基线。
2. P01：建立apps/server/pyproject.toml、前端package/构建和测试配置；只做空应用与工具链，不实现聊天。产物：干净安装与类型/静态检查记录。
3. P02：配置新项目独立测试数据库、回环监听、脱敏与迁移基础设施。产物：空库迁移设施及隔离证据，不连接其他项目数据库。
4. T01与T02在契约冻结后并行：一人维护数据库schema/事务验证；另一人维护SSE客户端/事件验证。产物：失败反例及修复后的机制结果，不是产品验收完成。

### 串并行约束

公共schema、错误码、事件模型、锁文件、迁移序号由单一任务负责；其他任务通过契约调用。三Provider可在ModelProvider端口稳定后并行，先统一完成原因/usage语义。Vue页面与后端API可在契约冻结后并行，禁止一边手改生成TS一边改Python模型。

完成标准：每次交付说明变更文件、关联AT、实际测试命令/结果、未验证范围和下一步依赖。工期需在工具链与T01/T02验证后估算，本轮不以未经验证的人日承诺替代计划。

Q01–Q08已关闭产品疑点；新增AT-Q-001–016分配至D01–D04、D06/D07，具体责任见验收矩阵。P00的技术工具版本和契约冻结仍未完成；用户本轮确认不等于批准实施第一批任务。
