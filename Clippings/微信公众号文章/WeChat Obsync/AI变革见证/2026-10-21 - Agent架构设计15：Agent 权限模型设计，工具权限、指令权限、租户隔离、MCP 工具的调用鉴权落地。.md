---
source_url: "https://mp.weixin.qq.com/s?__biz=MzcwMDQ2MDEwNQ%3D%3D&mid=2247483917&idx=1&sn=ff893b603b079f1c894aee3fa54aec00&chksm=f4ae3f2bc3d9b63d005ac5f730cfd74a4ad9db366feaf5b338bd88a708c6212de21ad5e2f46d"
title: "Agent架构设计15：Agent 权限模型设计，工具权限、指令权限、租户隔离、MCP 工具的调用鉴权落地。"
account: "AI变革见证"
published_at: "2026-10-21 15:04:26"
saved_at: "2026-12-11 00:13:15"
sync_id: "art_9442c34f026d4f3ea34a5ba67edc2bb0"
parse_status: "ok"
---

# Agent架构设计15：Agent 权限模型设计，工具权限、指令权限、租户隔离、MCP 工具的调用鉴权落地。

# 一、先理清：Agent 权限和传统后台权限有什么不一样？

传统 RBAC核心主体是「用户」：用户→角色→资源权限。

而 Agent 场景里主体变复杂了，有三层主体：

- 租户（Tenant）：顶层隔离单元，多租户 SaaS 场景的第一道防线；
- Agent 实例（AgentCode）：一类 Agent 本身的基础权限；
- 单次指令 / 会话（Instruction / Session）：本次任务临时授予的权限。

最大的差异点：

✅ 传统权限：权限是静态绑定在账号上，长期有效

✅ Agent 权限 =基础静态权限 + 本次指令的临时授权 + 调用时动态校验

Agent 可以被下发不同任务，同一个 Agent，处理 A 任务允许查询订单，处理 B 任务就不允许。只用固定角色根本满足不了。 另外还有一个特殊点：MCP 工具是独立服务，工具本身也需要鉴权，Agent 只是 MCP 的一个调用客户端，不能把 MCP 完全放开。

我们整套方案的核心思路：租户隔离打底，Agent 基础权限做基线，指令临时授权做收缩，MCP 侧二次鉴权做兜底。

# 二、限界上下文与权限分层模型

权限体系单独作为一个限界上下文，和 Agent 会话上下文解耦。 权限上下文向外只提供校验接口，不侵入 Session、Instruction、Tool 的内部业务逻辑。

![](附件资源/Agent架构设计15：Agent%20权限模型设计，工具权限、指令权限、租户隔离、MCP%20工具的调用鉴权落地。/img_1.png)

四层权限防线，顺序从上到下，逐层校验，任意一层不通过直接拦截：

**1.租户隔离层（全局第一层）**

所有数据、工具、权限策略，顶层都绑定 tenantId。租户之间资源完全隔离，租户 A 的 Agent，永远看不到租户 B 的工具、数据、会话记录。 这是多租户场景不可突破的底线。

**2.Agent 基线权限层（Agent 维度，长期静态）**

给每一类 Agent（agentCode）分配固定权限包，定义这个 Agent默认可以访问哪些工具。 例如：报表 Worker Agent，基线权限只有只读类 MCP 查询工具，没有数据写入、删除工具。 基线权限是上限，后续指令授权不能超过基线权限的范围，只允许 “在基线里缩小范围”，不允许越界放大权限。

**3.Instruction 指令临时授权层（任务维度，短期生效）**

这是 Agent 权限最核心、最独特的一层。 即使 Agent 本身有一堆工具权限，单次指令可以再裁剪权限列表。 例子：报表 Agent 基线可以查订单、用户、支付三张表；本次指令只是 “统计今日订单量”，那么临时授权只开放订单查询工具，用户、支付工具直接禁用。 权限生命周期和 Instruction 绑定，指令完成 / 取消之后，临时授权自动失效。

**4.MCP 网关鉴权层（工具侧兜底）**

Agent 发起 MCP 调用时，不是直连 MCP 服务，先走权限网关。网关接收 Agent 携带的权限凭证，再次校验：当前这个 session + 本次 tool 调用，是否在授权清单内。 就算上层逻辑被绕过，MCP 网关还能拦住非法调用。

> 一句话总结规则：租户划边界、Agent 定上限、指令收范围、MCP 做兜底。

# 三、权限领域实体设计（延续 DDD 风格）

新增权限上下文的核心实体、值对象，和前面的 Session、Instruction、Tool 联动。

**实体 1：AgentPolicy Agent 基线权限策略**

表格

| 字段 | 说明 |
| --- | --- |
| policyId | 策略 ID |
| tenantId | 租户 ID |
| agentCode | 绑定的 Agent 编码 |
| allowedToolCodes | 允许的工具编码列表（基线最大范围） |
| denyToolCodes | 黑名单工具，基线内强制禁用 |
| permissionMode | 模式：ALLOW_LIST（白名单优先） |
| createdAt、updatedAt | 更新时间 |
| creator | 配置人 |

业务约束： Agent 的基线策略一旦绑定，所有该类型 Agent 的会话，可用工具不能超出 allowedToolCodes。

**实体 2：InstructionGrant 指令临时授权记录（聚合依附 Instruction）**

表格

| 字段 | 说明 |
| --- | --- |
| grantId | 授权 ID |
| instructionId | 归属指令 ID |
| sessionId | 归属会话 |
| allowedToolCodes | 本次任务实际放行的工具子集，是基线的子集 |
| expireAt | 授权过期时间，默认跟随指令生命周期 |
| grantSource | 授权来源：AUTO（自动裁剪）、MANUAL（人工审批授权） |
| auditRemark | 备注，用于审计 |

重点：allowedToolCodes ⊆ AgentPolicy.allowedToolCodes，不允许超出基线。

**值对象：ToolPermissionClaim 权限凭证**

Agent 每次发起工具调用时携带的凭证，序列化后传递给 MCP 网关

- tenantId
- sessionId
- instructionId
- agentCode
- toolCode
- grantId
- claimSign：签名，防止凭证篡改

**枚举定义**

GrantStatus：EFFECTIVE（生效） / EXPIRED（过期） / REVOKED（手动撤销）

AuthResult：PASS / DENY_TENANT / DENY_AGENT_POLICY / DENY_INSTRUCTION_GRANT / DENY_MCP_AUTH

# 四、完整权限校验链路（Agent 调用 MCP 工具时）

![](附件资源/Agent架构设计15：Agent%20权限模型设计，工具权限、指令权限、租户隔离、MCP%20工具的调用鉴权落地。/img_2.png)

我们串一条标准流程，结合之前的 DDD 模型：

- 创建 Session、Instruction，选定 agentCode；
- 读取该租户下这个 Agent 的 AgentPolicy 基线权限；
- 根据指令内容，自动裁剪工具列表，生成 InstructionGrant 临时授权；

> 进阶场景：自动裁剪拿不准时，进入人工审批，人工确认后授权才生效；

4. Agent 在思考、选择工具阶段，框架侧先做第一层过滤：LLM 输出想要调用的 toolCode，如果不在本次 grant 清单里，直接拦截，不发起调用；

5. 放行的调用请求，组装 ToolPermissionClaim，签名；

6. 请求转发到 MCP 网关，网关校验签名，二次核对 grant 授权记录；

7. MCP 服务内部再做数据行级权限（比如只能查本租户的数据）；

8. 调用结果返回，同时生成一条权限审计日志，绑定 ToolCallRecord；

9. Instruction 标记完成，自动撤销本次 InstructionGrant 授权。

> 非常关键：在 LLM 输出 tool_call 之后、真正发起 MCP 请求之前，增加一层权限拦截器。 很多方案把校验放在 MCP 后端，LLM 依然会生成越权的工具调用请求，只是最后被挡住，浪费 token、容易出现异常报错。前置拦截，直接不允许模型选择未授权工具。

A2A 委派场景的权限传递

主管 Agent 通过 A2A 下发任务给 Worker Agent 时，权限不能无差别传递：

- 主管本身有一套基线权限；
- 下发子 Instruction 的时候，同步生成子 InstructionGrant；
- 传递给 Worker 的授权，只能是主管当前 grant 的子集；
- Worker 拿到 A2A 任务，使用子授权清单执行 MCP 调用；
- 主管可以随时主动撤销子任务的授权，Worker 后续工具调用直接被拦截。

这个设计可以避免权限沿着委派链无限放大。

# 五、MCP 侧的鉴权实现方案

![](附件资源/Agent架构设计15：Agent%20权限模型设计，工具权限、指令权限、租户隔离、MCP%20工具的调用鉴权落地。/img_3.png)

MCP 本身协议标准里没有内置复杂权限，所以要自己在接入层补齐，两种主流落地方式：

**方案 A：MCP 网关（推荐，生产首选）**

所有 Agent 访问 MCP Server，统一经过网关。网关承担：

- 校验 ToolPermissionClaim 签名
- 查询 InstructionGrant 授权记录
- 租户隔离校验

限流、审计日志 网关通过之后，再转发到后端真实 MCP 服务。 优势：MCP 原生服务不用改代码，多个 Agent、多个 MCP 服务统一收口。

**方案 B：MCP 服务内置鉴权中间件**

把权限校验逻辑写进 MCP 服务的 transport 层（SSE /stdio），收到请求先解析 claim、校验授权。 适合自建、数量少的内部 MCP 工具，简单快速，缺点是每个 MCP 服务都要重复开发鉴权逻辑。

> 不推荐：直接用静态 Token 给 Agent。静态 Token 长期有效，一旦泄露风险巨大，而且无法绑定 session、指令做细粒度回收。

# 六、工程落地避坑清单

**坑 1：权限只在前端 / 上层校验，MCP 底层没有兜底**

上层代码万一 bug、绕过拦截器，直接裸奔。必须双层校验：Agent 侧拦截 + MCP 网关兜底。

**坑 2：临时授权范围大于 Agent 基线权限**

比如 Agent 基线只允许查订单，指令授权开放删除工具，权限逃逸。代码里强制校验子集关系。

**坑 3：授权不会自动回收，指令结束权限还能用**

指令完成、取消、会话终止时，主动把 InstructionGrant 标记 REVOKED；同时设置 expireAt 兜底，防止漏回收。

**坑 4：权限日志缺失，出事无法审计**

每一次工具调用，不管放行还是拒绝，都生成审计日志，关联：tenantId、sessionId、instructionId、agentCode、toolCode、校验结果、操作人。和 ToolCallRecord 绑定，排查越权问题才有依据。

**坑 5：A2A 委派直接全量下放权限**

主管有什么权限，Worker 就拿到什么权限，一旦 Worker 失控风险极高。委派必须做权限收缩，子授权是父授权的子集。

**坑 6：权限策略热更新问题**

修改 AgentPolicy 基线策略，已经在运行中的老 session 要不要生效？ 推荐策略：已存在的 Instruction 沿用授权快照；新创建的指令才读取新策略，避免正在跑的长任务中途权限被切断。

# 七、两种典型业务场景示例

**场景 1：内部报表 Agent（自动授权）**

租户：企业 A AgentCode：report_worker

AgentPolicy 基线：允许 order_query、user_query、payment_query 用户指令：统计本周订单金额

系统自动裁剪，InstructionGrant 仅放行 order_query

Agent 只能调用订单查询 MCP 工具，无法访问用户、支付数据。

**场景 2：数据变更 Agent（人工审批授权）**

Agent 基线包含 order_update 工具；

下发指令：修改订单状态；

系统识别这是写操作，不自动授权，进入人工审批队列； 管理员审核通过之后，InstructionGrant 才生效，Agent 才能发起 MCP 更新调用；审批驳回，直接拒绝。

> 这就是读写分离的权限策略：只读工具自动授权，变更类工具强制人工审批。

#

# 八、本篇小结

Agent 的权限体系，核心难点不在于 “能不能拦接口”，而在于适配 Agent 自主决策的特性。 单纯照搬传统 RBAC，控制不住模型自主选工具带来的风险。 我们这套四层权限模型：租户隔离打底、Agent 基线定上限、指令临时授权做动态收缩、MCP 网关兜底鉴权，同时支持 A2A 委派链路的权限传递与收缩。

这套权限模型和之前的 Session、Instruction、Checkpoint 快照完全打通： 权限跟着指令走，指令结束权限回收；任务暂停恢复的时候，读取同一个授权凭证继续校验；随时可以撤销授权，立刻阻断 Agent 后续所有工具调用。

到这里，我们的 Agent 生产架构又补齐了安全底座。会话可持久、任务可恢复、调用可管控、越权可拦截。

## 下一篇预告: Agent架构设计16：解决大流量下 LLM、MCP 工具抖动、并发打爆资源的问题

![](附件资源/Agent架构设计15：Agent%20权限模型设计，工具权限、指令权限、租户隔离、MCP%20工具的调用鉴权落地。/img_4.png)

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzcwMDQ2MDEwNQ%3D%3D&mid=2247483917&idx=1&sn=ff893b603b079f1c894aee3fa54aec00&chksm=f4ae3f2bc3d9b63d005ac5f730cfd74a4ad9db366feaf5b338bd88a708c6212de21ad5e2f46d
