# 验收追踪矩阵

从 PRD v1.3 提取全部 153 项定义（原有 137 项 + AT-Q-001–016）。负责人以任务/模块分配，正式实施时填写具体执行者和证据链接。当前没有业务代码或测试结果；T01/T02原型仅验证机制，不能将完整验收标通过。AT-CROSS和AT-Q的完整前置条件/异常断言分别见PRD §25.5、§25.6。

| 编号 | 验收主题 | 测试层 | 责任任务 | 状态 | 证据位置（规划） |
|---|---|---|---|---|---|
| AT-AUTH-001 | 正确用户名和密码可以登录。 | 集成/E2E | D01/D05 | 未实现/未运行 | 待生成 tests/reports/AT-AUTH-001 |
| AT-AUTH-002 | 错误凭证不能登录。 | 集成/E2E | D01/D05 | 未实现/未运行 | 待生成 tests/reports/AT-AUTH-002 |
| AT-AUTH-003 | 未登录用户不能访问受保护 API。 | 集成/E2E | D01/D05 | 未实现/未运行 | 待生成 tests/reports/AT-AUTH-003 |
| AT-AUTH-004 | 退出后旧会话不能继续使用。 | 集成/E2E | D01/D05 | 未实现/未运行 | 待生成 tests/reports/AT-AUTH-004 |
| AT-AUTH-005 | 修改密码后其他登录会话失效。 | 集成/E2E | D01/D05 | 未实现/未运行 | 待生成 tests/reports/AT-AUTH-005 |
| AT-AUTH-006 | 管理员重置密码后全部登录会话失效。 | 集成/E2E | D01/D05 | 未实现/未运行 | 待生成 tests/reports/AT-AUTH-006 |
| AT-AUTH-007 | 禁用用户后不能登录或继续调用业务 API。 | 集成/E2E | D01/D05 | 未实现/未运行 | 待生成 tests/reports/AT-AUTH-007 |
| AT-AUTH-008 | 用户 A 无法访问用户 B 的聊天资源。 | 集成/E2E | D01/D05 | 未实现/未运行 | 待生成 tests/reports/AT-AUTH-008 |
| AT-USER-001 | 管理员可以创建用户。 | 集成/E2E | D01 | 未实现/未运行 | 待生成 tests/reports/AT-USER-001 |
| AT-USER-002 | 重复用户名创建失败。 | 集成/E2E | D01 | 未实现/未运行 | 待生成 tests/reports/AT-USER-002 |
| AT-USER-003 | 普通用户不能访问用户管理功能。 | 集成/E2E | D01 | 未实现/未运行 | 待生成 tests/reports/AT-USER-003 |
| AT-USER-004 | 禁用用户不能发起新请求。 | 集成/E2E | D01 | 未实现/未运行 | 待生成 tests/reports/AT-USER-004 |
| AT-USER-005 | 管理员不能通过普通聊天 API 获取其他用户私密内容。 | 集成/E2E | D01 | 未实现/未运行 | 待生成 tests/reports/AT-USER-005 |
| AT-CONV-001 | 创建会话成功。 | 集成/E2E | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-CONV-001 |
| AT-CONV-002 | 首次消息后能够更新默认标题。 | 集成/E2E | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-CONV-002 |
| AT-CONV-003 | 手动标题不会被覆盖。 | 集成/E2E | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-CONV-003 |
| AT-CONV-004 | 列表只展示当前用户的数据。 | 集成/E2E | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-CONV-004 |
| AT-CONV-005 | 分页无重复、无遗漏。 | 集成/E2E | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-CONV-005 |
| AT-CONV-006 | 删除后会话立即不可见。 | 集成/E2E | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-CONV-006 |
| AT-CONV-007 | 删除活跃会话不会继续接受新消息写入。 | 集成/E2E | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-CONV-007 |
| AT-CONV-008 | 软删超过 30 天后符合物理清理规则。 | 集成/E2E | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-CONV-008 |
| AT-MSG-001 | 用户消息成功保存后才能发起生成。 | 集成/E2E | D02/D06 | 未实现/未运行 | 待生成 tests/reports/AT-MSG-001 |
| AT-MSG-002 | 模型失败不删除用户消息。 | 集成/E2E | D02/D06 | 未实现/未运行 | 待生成 tests/reports/AT-MSG-002 |
| AT-MSG-003 | 部分生成内容能够持久化。 | 集成/E2E | D02/D06 | 未实现/未运行 | 待生成 tests/reports/AT-MSG-003 |
| AT-MSG-004 | 最终生成内容与服务端确认结果一致。 | 集成/E2E | D02/D06 | 未实现/未运行 | 待生成 tests/reports/AT-MSG-004 |
| AT-MSG-005 | 重新加载不出现重复或乱序消息。 | 集成/E2E | D02/D06 | 未实现/未运行 | 待生成 tests/reports/AT-MSG-005 |
| AT-MSG-006 | Markdown 内容不会执行危险脚本。 | 集成/E2E | D02/D06 | 未实现/未运行 | 待生成 tests/reports/AT-MSG-006 |
| AT-CHAT-001 | 正常生成可以持续接收流式输出。 | 契约/集成/E2E | D02/D05/D06 | 未实现/未运行 | 待生成 tests/reports/AT-CHAT-001 |
| AT-CHAT-002 | 流数据被任意拆分时不会产生乱码。 | 契约/集成/E2E | D02/D05/D06 | 未实现/未运行 | 待生成 tests/reports/AT-CHAT-002 |
| AT-CHAT-003 | 重复事件不会重复拼接内容。 | 契约/集成/E2E | D02/D05/D06 | 未实现/未运行 | 待生成 tests/reports/AT-CHAT-003 |
| AT-CHAT-004 | 服务端确认的最终结果与落库内容一致。 | 契约/集成/E2E | D02/D05/D06 | 未实现/未运行 | 待生成 tests/reports/AT-CHAT-004 |
| AT-CHAT-005 | 前端收到终态后正确结束生成状态。 | 契约/集成/E2E | D02/D05/D06 | 未实现/未运行 | 待生成 tests/reports/AT-CHAT-005 |
| AT-CHAT-006 | 重复发送同一逻辑请求不会重复调用模型。 | 契约/集成/E2E | D02/D05/D06 | 未实现/未运行 | 待生成 tests/reports/AT-CHAT-006 |
| AT-CHAT-007 | 同会话生成中新的逻辑生成请求被拒绝；已受理请求的同参数重放按 §10.7 关联原结果。 | 契约/集成/E2E | D02/D05/D06 | 未实现/未运行 | 待生成 tests/reports/AT-CHAT-007 |
| AT-MODEL-001 | 三个 Provider 均能完成基础文本聊天。 | 契约/真实集成 | D04/V01 | 未实现/未运行 | 待生成 tests/reports/AT-MODEL-001 |
| AT-MODEL-002 | 切换模型后，新 Run 使用所选模型。 | 契约/真实集成 | D04/V01 | 未实现/未运行 | 待生成 tests/reports/AT-MODEL-002 |
| AT-MODEL-003 | 历史回复保留原模型信息。 | 契约/真实集成 | D04/V01 | 未实现/未运行 | 待生成 tests/reports/AT-MODEL-003 |
| AT-MODEL-004 | 禁用模型不能发起新请求。 | 契约/真实集成 | D04/V01 | 未实现/未运行 | 待生成 tests/reports/AT-MODEL-004 |
| AT-MODEL-005 | 普通用户无法读取模型密钥。 | 契约/真实集成 | D04/V01 | 未实现/未运行 | 待生成 tests/reports/AT-MODEL-005 |
| AT-MODEL-006 | 不同 Provider 的错误可转换为平台统一错误。 | 契约/真实集成 | D04/V01 | 未实现/未运行 | 待生成 tests/reports/AT-MODEL-006 |
| AT-MODEL-007 | UI 正确区分云模型与本地模型。 | 契约/真实集成 | D04/V01 | 未实现/未运行 | 待生成 tests/reports/AT-MODEL-007 |
| AT-RUN-001 | 每次生成创建独立 Run。 | 集成/故障 | T01/D04 | 未实现/未运行 | 待生成 tests/reports/AT-RUN-001 |
| AT-RUN-002 | Run 状态转换符合合法规则。 | 集成/故障 | T01/D04 | 未实现/未运行 | 待生成 tests/reports/AT-RUN-002 |
| AT-RUN-003 | 终态不可被后续事件覆盖。 | 集成/故障 | T01/D04 | 未实现/未运行 | 待生成 tests/reports/AT-RUN-003 |
| AT-RUN-004 | 并发生成被正确拒绝。 | 集成/故障 | T01/D04 | 未实现/未运行 | 待生成 tests/reports/AT-RUN-004 |
| AT-RUN-005 | 重复逻辑请求不会重复创建 Run。 | 集成/故障 | T01/D04 | 未实现/未运行 | 待生成 tests/reports/AT-RUN-005 |
| AT-RUN-006 | 服务重启后正确识别遗留 Run。 | 集成/故障 | T01/D04 | 未实现/未运行 | 待生成 tests/reports/AT-RUN-006 |
| AT-RUN-007 | interrupted 不会被显示为 completed。 | 集成/故障 | T01/D04 | 未实现/未运行 | 待生成 tests/reports/AT-RUN-007 |
| AT-RUN-008 | 已失效执行实例所属 pending / running Run 均转 interrupted，保留已提交内容且模型调用次数不增加。 | 集成/故障 | T01/D04 | 未实现/未运行 | 待生成 tests/reports/AT-RUN-008 |
| AT-RUN-009 | 重复恢复不覆盖终态，不误处理仍有效执行实例的任务，不重复释放名额或创建 Run。 | 集成/故障 | T01/D04 | 未实现/未运行 | 待生成 tests/reports/AT-RUN-009 |
| AT-RUN-010 | 即使用户级、平台级限额调高，同会话并发发送、重新生成或重试仍最多接纳一个活跃 Run，不产生被拒绝请求的重复消息或模型调用。 | 集成/故障 | T01/D04 | 未实现/未运行 | 待生成 tests/reports/AT-RUN-010 |
| AT-CANCEL-001 | 运行中的 Run 可以取消。 | 集成/E2E | D04/D06 | 未实现/未运行 | 待生成 tests/reports/AT-CANCEL-001 |
| AT-CANCEL-002 | 取消后部分内容保留。 | 集成/E2E | D04/D06 | 未实现/未运行 | 待生成 tests/reports/AT-CANCEL-002 |
| AT-CANCEL-003 | 重复取消幂等。 | 集成/E2E | D04/D06 | 未实现/未运行 | 待生成 tests/reports/AT-CANCEL-003 |
| AT-CANCEL-004 | 取消与完成竞态不会产生双终态。 | 集成/E2E | D04/D06 | 未实现/未运行 | 待生成 tests/reports/AT-CANCEL-004 |
| AT-CANCEL-005 | 取消他人 Run 被拒绝。 | 集成/E2E | D04/D06 | 未实现/未运行 | 待生成 tests/reports/AT-CANCEL-005 |
| AT-CANCEL-006 | 取消完成后客户端不再接受该 Run 的过期增量。 | 集成/E2E | D04/D06 | 未实现/未运行 | 待生成 tests/reports/AT-CANCEL-006 |
| AT-REGEN-001 | 重新生成创建新 Run。 | 集成/E2E | D03/D06 | 未实现/未运行 | 待生成 tests/reports/AT-REGEN-001 |
| AT-REGEN-002 | 原用户消息不被复制。 | 集成/E2E | D03/D06 | 未实现/未运行 | 待生成 tests/reports/AT-REGEN-002 |
| AT-REGEN-003 | 旧回复版本保留。 | 集成/E2E | D03/D06 | 未实现/未运行 | 待生成 tests/reports/AT-REGEN-003 |
| AT-REGEN-004 | 可以切换历史版本。 | 集成/E2E | D03/D06 | 未实现/未运行 | 待生成 tests/reports/AT-REGEN-004 |
| AT-REGEN-005 | 刷新后版本选择正确恢复。 | 集成/E2E | D03/D06 | 未实现/未运行 | 待生成 tests/reports/AT-REGEN-005 |
| AT-REGEN-006 | 重新生成失败不破坏已有版本。 | 集成/E2E | D03/D06 | 未实现/未运行 | 待生成 tests/reports/AT-REGEN-006 |
| AT-REGEN-007 | 重新生成上下文不包含同位置的其他候选回复。 | 集成/E2E | D03/D06 | 未实现/未运行 | 待生成 tests/reports/AT-REGEN-007 |
| AT-REGEN-008 | 已有后续消息时切换较早回复的 Viewed Reply Version，仅展示变化；Effective Reply Version、已形成的有效路径和后续消息保持不变。 | 集成/E2E | D03/D06 | 未实现/未运行 | 待生成 tests/reports/AT-REGEN-008 |
| AT-REGEN-009 | 刷新恢复 Viewed Reply Version；随后发送或重新生成时仍按 Effective Reply Version 构建历史，不混入仅查看的候选版本。 | 集成/E2E | D03/D06 | 未实现/未运行 | 待生成 tests/reports/AT-REGEN-009 |
| AT-CONTEXT-001 | 多轮对话能够正确引用历史。 | 单元/集成 | D03 | 未实现/未运行 | 待生成 tests/reports/AT-CONTEXT-001 |
| AT-CONTEXT-002 | 超过预算时裁剪旧历史。 | 单元/集成 | D03 | 未实现/未运行 | 待生成 tests/reports/AT-CONTEXT-002 |
| AT-CONTEXT-003 | 当前输入不得被静默截断。 | 单元/集成 | D03 | 未实现/未运行 | 待生成 tests/reports/AT-CONTEXT-003 |
| AT-CONTEXT-004 | 重新生成使用正确的历史版本路径。 | 单元/集成 | D03 | 未实现/未运行 | 待生成 tests/reports/AT-CONTEXT-004 |
| AT-CONTEXT-005 | 用户之间不存在上下文泄漏。 | 单元/集成 | D03 | 未实现/未运行 | 待生成 tests/reports/AT-CONTEXT-005 |
| AT-CONTEXT-006 | 切换模型后上下文预算随实际模型变化。 | 单元/集成 | D03 | 未实现/未运行 | 待生成 tests/reports/AT-CONTEXT-006 |
| AT-CONTEXT-007 | 参数化覆盖 failed / cancelled / interrupted 的 partial 助手回复；历史可查看，但后续发送和重新生成的模型输入均不含其正文。 | 单元/集成 | D03 | 未实现/未运行 | 待生成 tests/reports/AT-CONTEXT-007 |
| AT-CONTEXT-008 | 上述三类 partial 被排除后，对应有效用户消息在历史中保留；预算充足时仍进入后续上下文，预算不足时仅按既定历史裁剪规则处理。 | 单元/集成 | D03 | 未实现/未运行 | 待生成 tests/reports/AT-CONTEXT-008 |
| AT-RECOVERY-001 | 刷新页面不重复触发模型。 | 故障/E2E | D04/D05/D06 | 未实现/未运行 | 待生成 tests/reports/AT-RECOVERY-001 |
| AT-RECOVERY-002 | 客户端断线后服务端继续执行。 | 故障/E2E | D04/D05/D06 | 未实现/未运行 | 待生成 tests/reports/AT-RECOVERY-002 |
| AT-RECOVERY-003 | 重连后可恢复持久化内容。 | 故障/E2E | D04/D05/D06 | 未实现/未运行 | 待生成 tests/reports/AT-RECOVERY-003 |
| AT-RECOVERY-004 | 重连后 Run 状态正确。 | 故障/E2E | D04/D05/D06 | 未实现/未运行 | 待生成 tests/reports/AT-RECOVERY-004 |
| AT-RECOVERY-005 | 服务端中断后状态为 interrupted。 | 故障/E2E | D04/D05/D06 | 未实现/未运行 | 待生成 tests/reports/AT-RECOVERY-005 |
| AT-RECOVERY-006 | 历史版本选择能够恢复。 | 故障/E2E | D04/D05/D06 | 未实现/未运行 | 待生成 tests/reports/AT-RECOVERY-006 |
| AT-RECOVERY-007 | 分别在 pending 和 running 阶段模拟执行实例异常退出；恢复后显示 interrupted 及已持久化内容，不自动调用模型；仅最后一轮用户消息允许主动重试并使用新 Run。 | 故障/E2E | D04/D05/D06 | 未实现/未运行 | 待生成 tests/reports/AT-RECOVERY-007 |
| AT-ERROR-001 | 每类错误具有稳定错误语义。 | 契约/集成 | D04 | 未实现/未运行 | 待生成 tests/reports/AT-ERROR-001 |
| AT-ERROR-002 | 模型失败时保留用户消息。 | 契约/集成 | D04 | 未实现/未运行 | 待生成 tests/reports/AT-ERROR-002 |
| AT-ERROR-003 | 超时后 Run 进入正确终态。 | 契约/集成 | D04 | 未实现/未运行 | 待生成 tests/reports/AT-ERROR-003 |
| AT-ERROR-004 | 错误内容不暴露密钥和堆栈。 | 契约/集成 | D04 | 未实现/未运行 | 待生成 tests/reports/AT-ERROR-004 |
| AT-ERROR-005 | 手动重试创建新 Run。 | 契约/集成 | D04 | 未实现/未运行 | 待生成 tests/reports/AT-ERROR-005 |
| AT-ERROR-006 | 重试不会复制原用户消息。 | 契约/集成 | D04 | 未实现/未运行 | 待生成 tests/reports/AT-ERROR-006 |
| AT-ERROR-007 | 不进行隐式、无边界的模型自动重试。 | 契约/集成 | D04 | 未实现/未运行 | 待生成 tests/reports/AT-ERROR-007 |
| AT-USAGE-001 | 成功 Run 记录用量。 | 集成 | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-USAGE-001 |
| AT-USAGE-002 | 失败和取消 Run 保留可获得用量。 | 集成 | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-USAGE-002 |
| AT-USAGE-003 | 实际、估算、未知用量可区分。 | 集成 | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-USAGE-003 |
| AT-USAGE-004 | 超出单用户频率限制被拒绝。 | 集成 | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-USAGE-004 |
| AT-USAGE-005 | 超出并发限制被拒绝。 | 集成 | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-USAGE-005 |
| AT-USAGE-006 | 每日云模型调用次数限制生效。 | 集成 | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-USAGE-006 |
| AT-USAGE-007 | 超过平台预算拒绝新的云模型调用。 | 集成 | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-USAGE-007 |
| AT-USAGE-008 | 限额窗口结束后按规则恢复。 | 集成 | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-USAGE-008 |
| AT-USAGE-009 | 预算未配置时不会无保护调用云模型。 | 集成 | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-USAGE-009 |
| AT-USAGE-010 | 配置入口不能将同会话活跃 Run 上限调大；用户级、平台级其他资源限额可以调整且生效。 | 集成 | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-USAGE-010 |
| AT-USAGE-011 | 失效实例任务转 interrupted 后正确释放并发占用，保留每 Run 的逻辑用量汇总和可获得用量，不因恢复而重复累计或清空历史用量。 | 集成 | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-USAGE-011 |
| AT-SEC-001 | 普通用户不能访问他人会话。 | 集成/E2E | D01/D05/V01 | 未实现/未运行 | 待生成 tests/reports/AT-SEC-001 |
| AT-SEC-002 | 日志不出现模型密钥。 | 集成/E2E | D01/D05/V01 | 未实现/未运行 | 待生成 tests/reports/AT-SEC-002 |
| AT-SEC-003 | 危险 Markdown 不会执行脚本。 | 集成/E2E | D01/D05/V01 | 未实现/未运行 | 待生成 tests/reports/AT-SEC-003 |
| AT-SEC-004 | 模型配置接口不会泄露密钥。 | 集成/E2E | D01/D05/V01 | 未实现/未运行 | 待生成 tests/reports/AT-SEC-004 |
| AT-SEC-005 | 任意 Run 可以通过 Run ID 追踪生命周期。 | 集成/E2E | D01/D05/V01 | 未实现/未运行 | 待生成 tests/reports/AT-SEC-005 |
| AT-SEC-006 | 认证会话失效规则符合需求。 | 集成/E2E | D01/D05/V01 | 未实现/未运行 | 待生成 tests/reports/AT-SEC-006 |
| AT-SEC-007 | 默认服务监听不暴露给局域网设备。 | 集成/E2E | D01/D05/V01 | 未实现/未运行 | 待生成 tests/reports/AT-SEC-007 |
| AT-DATA-001 | 会话软删后立即不可访问。 | 集成/故障 | D07 | 未实现/未运行 | 待生成 tests/reports/AT-DATA-001 |
| AT-DATA-002 | 删除时不会继续产生新的聊天内容。 | 集成/故障 | D07 | 未实现/未运行 | 待生成 tests/reports/AT-DATA-002 |
| AT-DATA-003 | 软删达到 30 天后可以执行物理清理。 | 集成/故障 | D07 | 未实现/未运行 | 待生成 tests/reports/AT-DATA-003 |
| AT-DATA-004 | 关联聊天数据被正确清理。 | 集成/故障 | D07 | 未实现/未运行 | 待生成 tests/reports/AT-DATA-004 |
| AT-DATA-005 | 必要用量统计不会因会话删除而错误消失。 | 集成/故障 | D07 | 未实现/未运行 | 待生成 tests/reports/AT-DATA-005 |
| AT-DATA-006 | 普通应用日志超过 7 天后按策略清理。 | 集成/故障 | D07 | 未实现/未运行 | 待生成 tests/reports/AT-DATA-006 |
| AT-DATA-007 | 清理失败可检测并重试。 | 集成/故障 | D07 | 未实现/未运行 | 待生成 tests/reports/AT-DATA-007 |
| AT-DEPLOY-001 | 干净环境可以完成初始化。 | 部署集成 | P02/D07/V01 | 未实现/未运行 | 待生成 tests/reports/AT-DEPLOY-001 |
| AT-DEPLOY-002 | 数据库初始化成功。 | 部署集成 | P02/D07/V01 | 未实现/未运行 | 待生成 tests/reports/AT-DEPLOY-002 |
| AT-DEPLOY-003 | 管理员可以安全创建。 | 部署集成 | P02/D07/V01 | 未实现/未运行 | 待生成 tests/reports/AT-DEPLOY-003 |
| AT-DEPLOY-004 | 模型配置能够加载。 | 部署集成 | P02/D07/V01 | 未实现/未运行 | 待生成 tests/reports/AT-DEPLOY-004 |
| AT-DEPLOY-005 | 本机浏览器可以访问系统。 | 部署集成 | P02/D07/V01 | 未实现/未运行 | 待生成 tests/reports/AT-DEPLOY-005 |
| AT-DEPLOY-006 | 服务默认不暴露局域网监听。 | 部署集成 | P02/D07/V01 | 未实现/未运行 | 待生成 tests/reports/AT-DEPLOY-006 |
| AT-DEPLOY-007 | 没有硬编码管理员密码。 | 部署集成 | P02/D07/V01 | 未实现/未运行 | 待生成 tests/reports/AT-DEPLOY-007 |
| AT-DEPLOY-008 | 可以执行受控的管理员凭证恢复。 | 部署集成 | P02/D07/V01 | 未实现/未运行 | 待生成 tests/reports/AT-DEPLOY-008 |
| AT-DEPLOY-009 | 云模型预算未配置时不会无保护调用云模型。 | 部署集成 | P02/D07/V01 | 未实现/未运行 | 待生成 tests/reports/AT-DEPLOY-009 |
| AT-CROSS-001 | C01：Effective 建立及成功更新 | 集成/E2E/故障 | D03/D06 | 未实现/未运行 | 待生成 tests/reports/AT-CROSS-001 |
| AT-CROSS-002 | C01/B12：非成功结果不替换 | 集成/E2E/故障 | D03/D06 | 未实现/未运行 | 待生成 tests/reports/AT-CROSS-002 |
| AT-CROSS-003 | C01：Viewed 与有效上下文 | 集成/E2E/故障 | D03/D06 | 未实现/未运行 | 待生成 tests/reports/AT-CROSS-003 |
| AT-CROSS-004 | C02：历史轮次操作受限 | 集成/E2E/故障 | D03/D06 | 未实现/未运行 | 待生成 tests/reports/AT-CROSS-004 |
| AT-CROSS-005 | C02：最后一轮空回复重试 | 集成/E2E/故障 | D03/D06 | 未实现/未运行 | 待生成 tests/reports/AT-CROSS-005 |
| AT-CROSS-006 | C03：已受理请求重放 | 集成/E2E/故障 | D02 | 未实现/未运行 | 待生成 tests/reports/AT-CROSS-006 |
| AT-CROSS-007 | C03：幂等参数冲突 | 集成/E2E/故障 | D02 | 未实现/未运行 | 待生成 tests/reports/AT-CROSS-007 |
| AT-CROSS-008 | C04：取消与最终保存 | 集成/E2E/故障 | D04 | 未实现/未运行 | 待生成 tests/reports/AT-CROSS-008 |
| AT-CROSS-009 | C04：软删除与完成竞争 | 集成/E2E/故障 | D04 | 未实现/未运行 | 待生成 tests/reports/AT-CROSS-009 |
| AT-CROSS-010 | C05：退出登录 | 集成/E2E/故障 | D01/D05 | 未实现/未运行 | 待生成 tests/reports/AT-CROSS-010 |
| AT-CROSS-011 | C05：管理员重置密码 | 集成/E2E/故障 | D01/D05 | 未实现/未运行 | 待生成 tests/reports/AT-CROSS-011 |
| AT-CROSS-012 | C05：禁用用户 | 集成/E2E/故障 | D01/D05 | 未实现/未运行 | 待生成 tests/reports/AT-CROSS-012 |
| AT-CROSS-013 | C05：修改密码 | 集成/E2E/故障 | D01/D05 | 未实现/未运行 | 待生成 tests/reports/AT-CROSS-013 |
| AT-CROSS-014 | C05：认证自然过期 | 集成/E2E/故障 | D01/D05 | 未实现/未运行 | 待生成 tests/reports/AT-CROSS-014 |
| AT-CROSS-015 | C01/C05：状态恢复 | 集成/E2E/故障 | D03/D06 | 未实现/未运行 | 待生成 tests/reports/AT-CROSS-015 |
| AT-Q-001 | Q01：生成结果与有效版本 | 集成/E2E/故障 | D03/D04/D06 | 未实现/未运行 | 待生成 tests/reports/AT-Q-001 |
| AT-Q-002 | Q01：生成结果与有效版本 | 集成/E2E/故障 | D03/D04/D06 | 未实现/未运行 | 待生成 tests/reports/AT-Q-002 |
| AT-Q-003 | Q02：计次触发点 | 集成/E2E/故障 | D02/D04/D07 | 未实现/未运行 | 待生成 tests/reports/AT-Q-003 |
| AT-Q-004 | Q02：计次触发点 | 集成/E2E/故障 | D02/D07 | 未实现/未运行 | 待生成 tests/reports/AT-Q-004 |
| AT-Q-005 | Q03：预算口径 | 集成/E2E/故障 | D02/D04/D07 | 未实现/未运行 | 待生成 tests/reports/AT-Q-005 |
| AT-Q-006 | Q03：预算口径 | 集成/E2E/故障 | D02/D04/D07 | 未实现/未运行 | 待生成 tests/reports/AT-Q-006 |
| AT-Q-007 | Q04：Viewed 默认与恢复 | 集成/E2E/故障 | D03/D06 | 未实现/未运行 | 待生成 tests/reports/AT-Q-007 |
| AT-Q-008 | Q04：Viewed 默认与恢复 | 集成/E2E/故障 | D03/D06 | 未实现/未运行 | 待生成 tests/reports/AT-Q-008 |
| AT-Q-009 | Q05：系统指令权限与快照 | 集成/E2E/故障 | D03/D04 | 未实现/未运行 | 待生成 tests/reports/AT-Q-009 |
| AT-Q-010 | Q05：系统指令权限与快照 | 集成/E2E/故障 | D01/D03 | 未实现/未运行 | 待生成 tests/reports/AT-Q-010 |
| AT-Q-011 | Q06：默认模型及参数 | 集成/E2E/故障 | D02/D04/D06/D07 | 未实现/未运行 | 待生成 tests/reports/AT-Q-011 |
| AT-Q-012 | Q06：默认模型及参数 | 集成/E2E/故障 | D02/D06/D07 | 未实现/未运行 | 待生成 tests/reports/AT-Q-012 |
| AT-Q-013 | Q07：标题及活动时间 | 集成/E2E/故障 | D02/D06 | 未实现/未运行 | 待生成 tests/reports/AT-Q-013 |
| AT-Q-014 | Q07：标题及活动时间 | 集成/E2E/故障 | D02/D06 | 未实现/未运行 | 待生成 tests/reports/AT-Q-014 |
| AT-Q-015 | Q08：保留周期 | 集成/E2E/故障 | D07 | 未实现/未运行 | 待生成 tests/reports/AT-Q-015 |
| AT-Q-016 | Q08：保留周期 | 集成/E2E/故障 | D04/D07 | 未实现/未运行 | 待生成 tests/reports/AT-Q-016 |
