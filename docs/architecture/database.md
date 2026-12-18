# 数据库设计 v0.1

状态：PostgreSQL 关系与事务设计提案，待集成验证；本轮无 SQL 文件、迁移执行或业务代码。采用 UUID 主键、UTC timestamptz；数值预算 numeric，跨表关联采用受归属约束的外键。

## 关系模型

```mermaid
erDiagram
 USER ||--o{ AUTH_SESSION : owns
 USER ||--o{ CONVERSATION : owns
 CONVERSATION ||--o{ TURN : contains
 TURN ||--|| MESSAGE : user_input
 TURN ||--o{ REPLY_VERSION : candidates
 REPLY_VERSION ||--|| MESSAGE : assistant_output
 REPLY_VERSION ||--|| GENERATION_RUN : generated_by
 GENERATION_RUN ||--|| USAGE_SUMMARY : records
 MESSAGE ||--o{ MESSAGE_PART : contains
```

| 表 | 关键字段 | 约束/索引 |
|---|---|---|
| users | id, username, display_name, password_hash, role, status, auth_epoch, created_at | username unique；规范化大小写策略初始化定稿，不能改变既有账号语义 |
| auth_sessions | id,user_id,token_hash,expires_at,revoked_at,created_at | token_hash unique；user_id/expires_at；不存明文 token |
| conversations | id,owner_user_id,title,title_manual,default_model_id,activity_at,deleted_at,next_turn_no | (owner_user_id,id) unique；owner+activity_at+id 分页；deleted_at 清理索引 |
| turns | id,conversation_id,owner_user_id,turn_no,user_message_id,effective_version_id?,viewed_version_id? | conversation+turn_no unique；用户输入唯一；两个指针必须属于同轮 |
| messages | id,conversation_id,owner_user_id,role,content_status,created_at,updated_at | 归属复合外键；user/assistant 分别由 turn/version 引用；正文不重复存此表 |
| message_parts | id,message_id,ordinal,type,text | message_id+ordinal unique；MVP type=text |
| reply_versions | id,turn_id,assistant_message_id,run_id,version_no | turn+version_no unique；run_id 与 assistant_message_id 各 unique；提供 (turn_id,id) 供指针外键 |
| generation_runs | id,owner_user_id,conversation_id,turn_id,model_id,provider_id,instance_id,status,started_at,finished_at,error_code,cancel_reason,content_revision,output_offset,originating_request_id,context_refs,config_snapshot | conversation_id 的条件唯一索引：status in pending/running；instance+status 恢复索引；config_snapshot 不含密钥或正文；context_refs仅消息/版本ID与token依据 |
| idempotency_requests | user_id,operation,key,request_hash,run_id,created_at | (user_id,operation,key) unique；只存 hash/原结果 ID，不存返回正文副本 |
| model_providers | id,type,endpoint,secret_ciphertext?,enabled | 不返回密钥；本机主密钥不入库 |
| model_configs | id,provider_id,display_name,upstream_model,enabled,context_window,max_output,defaults,pricing,config_revision | Run 快照固定实际模型参数与价格；历史不跟随修改 |
| usage_summaries | run_id,user_id,provider,model,status,input_tokens?,output_tokens?,source,cost?,currency,period_id,duration | run_id PK；source actual/estimated/unknown；NULL 不等于0 |
| resource_state | singleton id, configuration, budget_period, active/reserved accounting | 一行锁串行化低并发受理和配置更新，平台≤5的默认规模足够；不先拆分锁系统 |
| quota_reservations | run_id,user_id,period_id,reserved_cost,settled_at | run_id unique；只结算一次；事务内 release/settle |
| request_admissions | run_id,user_id,accepted_at,cloud,local_day | run_id unique；user+accepted_at 用于滚动窗口；Q02：首次受理计次，失败不返还；重放不增加 |
| usage_aggregates | user_id,provider,model,period_id,currency,totals | 唯一聚合键；不存正文/原会话关联；清理时事务转移避免重复聚合 |
| execution_instances | id,fence,started_at,ended_at | active fence 在单执行实例持锁下更新；写回校验 |
| audit_records | id,actor_id,target_user_id,action,result,created_at | 不存凭证/正文；保留90天 |

Message/Turn/ReplyVersion 的循环引用以同事务分阶段插入和可延迟复合外键完成；只有成功事务可见。Effective 指针仅允许指向同轮 completed Run 的 complete 回复，这一跨表条件由受控服务终态事务检查并通过集成测试验证，不能谎称普通 CHECK 可跨表保证。Viewed 可指向 partial；两者为空均可表达。所有 owner 复合关系避免错关联用户，服务层仍独立鉴权。

## 关键约束与事务

PostgreSQL 的部分唯一索引能表达每会话最多一个 pending/running Run；未来若加入活跃中间态，必须同步索引谓词与测试。[官方说明](https://www.postgresql.org/docs/current/indexes-partial.html)。

- TX-A 受理：统一锁序（docs/architecture/overview.md），鉴权/资源有效性在锁内重验；幂等分流、限额检查、用户消息/轮次、助手占位、Run、usage 占位和预占同事务。唯一冲突后重读原逻辑请求，参数冲突返回409；不能自动重跑上游。
- TX-B 检查点：锁会话及 Run，验证未删/未终态/实例 fence，只允许 revision 和 offset 单调递增；完整覆盖到当前偏移，不对重放增量盲 append。
- TX-C 终态：按资源→用户→会话→Run 锁序，以当前 active 状态条件更新；未删时正文与状态一起保存，成功更新 Effective；已删不写新正文，不提升新 Effective。usage、预占结算与终态同事务。终态后可靠usage可用独立幂等事务提升来源质量并校正预算差额，不能二次释放名额或改正文/终态/Effective。
- TX-D 删除：同锁序，提交 deleted_at；提交后通知执行器 abort。通知丢失时后续写回仍因 deleted_at 拒绝。取消是意图，不抢写第二个终态。
- TX-E 恢复：持有新实例排他锁，对旧实例 active Run 分批套用 interrupted 收尾；终态无效更新返回0行，不重复释放。
- TX-F 清理：正文软删满30天时清除幂等引用、context ID、版本指针和正文关系，解除非正文计量对聊天记录的删除级联/强外键依赖；用量明细按90天独立保留，不能被正文清理提前删除。明细到期后汇总转移与明细删除同事务，汇总保留12个月；未结算仅留最小核算信息，不能影响有效预算。失败回滚重试，避免重复汇总。删除后不保留正文摘要或可还原副本。

终态状态、正文、Effective、usage 更新的顺序由一个事务保证，不能只靠前端事件。Run 不允许从任意终态回 running。

## 查询与迁移

会话使用 (activity_at,id) 游标；列表活动变化时采用查询上界与客户端 ID 去重，严格“分页无遗漏”需同一查询快照/固定排序会话 token，技术验证 T01 需证明动态活动下行为。消息按 turn_no 与版本号排序，展示每轮 Viewed，历史版本另分页。全部查询约束 owner 和 deleted_at。

生成 SQL 必须人工审查索引、外键、回填、锁表成本；空库迁移和重复启动必须通过。只在独立测试库验证迁移，不访问现有业务数据库。应用连接与迁移连接分离；本轮未连接任何数据库。幂等记录建议随会话保留，软删后不可重放访问，清理后一并移除；键作用域和保留说明写入接口契约。

Provider配置更新与受理共享配置修订保护；受理读取endpoint及解密凭据形成仅内存执行快照，提交后交执行器。运行记录只存非密钥配置修订，崩溃不恢复凭据，而按interrupted收尾；避免为了恢复复制密钥到每个Run。

2026-11-27技术栈同步：后端改为Python/FastAPI，现有PostgreSQL关系、索引、锁序与事务边界不变。数据访问/迁移候选SQLAlchemy与Alembic尚待定稿；不生成或执行迁移。

## Q01–Q08 数据约束补充

- generation_runs 记录规范化结束原因，成功资格按Q01检查；不得把任意正常EOF判为completed。已有状态枚举和条件唯一索引不变。
- TX-A 原子记录request_admissions、accepted_at、受理日/月、价格/模型参数及系统指令版本，设Viewed、activity_at、首条自动标题。重放不产生这些写入。TX-C成功提升Effective但不得覆盖用户后来保存的Viewed。
- 系统指令受理快照可由不可变配置版本引用及执行器内存固定；崩溃不续跑。不得仅保存指向可变最新配置的引用，也不得把指令正文或凭证写入日志。具体配置载入机制待技术验证。
- quota_reservations按受理月归属；未知费用不因周期结束释放。可靠用量只结算差额，修改上限不重置历史。usage source与cost来源须可区分，实际token不等于厂商实际收费金额。
- usage_summaries及最小未结算信息独立于聊天生命周期，Run标识仅作为不重复计量键，不保留无必要会话关联。审计90天、明细90天、汇总12个月的时间基准和边界计算在清理技术设计中固定，并用AT-Q-015–016验证；不修改既有正文30天、日志7天规则。
