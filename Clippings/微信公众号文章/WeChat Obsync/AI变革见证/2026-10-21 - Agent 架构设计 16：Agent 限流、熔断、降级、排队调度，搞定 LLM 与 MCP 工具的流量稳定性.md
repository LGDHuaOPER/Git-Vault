---
source_url: "https://mp.weixin.qq.com/s?__biz=MzcwMDQ2MDEwNQ%3D%3D&mid=2247483923&idx=1&sn=dce8b4db7349d2830afa9b9eab815e0e&chksm=f4ae3f35c3d9b623f07561a10d667fcf0872eed5495096dced3ada2047693b1add7e626bd4aa"
title: "Agent 架构设计 16：Agent 限流、熔断、降级、排队调度，搞定 LLM 与 MCP 工具的流量稳定性"
account: "AI变革见证"
published_at: "2026-10-21 20:00:59"
saved_at: "2026-12-11 00:14:04"
sync_id: "art_0670b716219645d38ce4e638d0bd3075"
parse_status: "ok"
---

# Agent 架构设计 16：Agent 限流、熔断、降级、排队调度，搞定 LLM 与 MCP 工具的流量稳定性

# 一、先分清：Agent 场景下，我们要保护哪三层？

很多人做稳定性只给 LLM 加一个接口限流，这远远不够。整条 Agent 链路有三类完全不同的资源，要分开治理：

## 1. LLM 推理资源

特点：成本高、有 token 配额、服务商侧自带并发上限、流式推理容易长时间占用通道； 管控目标：控制并发推理数、token 消耗速率，防止超配额、高额账单失控。

## 2. MCP 工具资源

特点：异构，可能是数据库、内部接口、第三方 API；不同工具水位完全独立；部分工具不支持高并发； 管控目标：按工具维度独立限流，一个工具故障，不拖垮其他工具。

## 3. Agent 调度引擎自身资源

特点：任务有状态、支持断点恢复、长任务会长期占用调度 worker； 管控目标：控制同时运行中的活跃会话数量，避免内存、线程、连接池耗尽。

传统接口限流是 “来了就处理，超了直接拒绝”。

Agent 最大区别：**任务可以排队、可以暂停、可以延后执行。**拒绝不是首选，排队调度才是 Agent 稳定性的核心手段。

> 核心原则：短任务优先调度、长任务隔离排队、故障链路快速熔断、流量按租户 / Agent 类型做配额隔离。

# 二、领域模型扩展：新增任务调度相关实体

延续前面 DDD 风格，新增调度限界上下文，和 Session、Instruction 解耦，通过指令 ID 关联。

## 实体 1：AgentQuota 配额策略

表格

| 字段 | 说明 |
| --- | --- |
| quotaId | 配额 ID |
| tenantId | 租户 ID |
| agentCode | Agent 类型编码 |
| maxActiveSession | 最大同时活跃会话数 |
| maxLlmConcurrency | LLM 最大并发推理 |
| tokenPerMinute | 每分钟 token 上限 |
| queueCapacity | 排队队列最大容量 |
| queueTimeout | 排队超时时间 |
| priorityMode | 优先级模式：NORMAL / SHORT_FIRST |

业务约束：租户配额是顶层上限，同一个租户下所有 Agent 的并发总和，不能超过租户全局配额。

## 实体 2：TaskQueueItem 排队任务项

依附 Instruction，任务入队时创建

表格

| 字段 | 说明 |
| --- | --- |
| queueItemId | 队列 ID |
| instructionId / sessionId | 关联指令、会话 |
| priority | 优先级（数字越小优先级越高） |
| taskType | SHORT（短任务） / LONG（长任务） |
| enqueueAt | 入队时间 |
| expireAt | 排队过期时间 |
| status | PENDING / RUNNING / CANCELLED / EXPIRED |

## 实体 3：CircuitBreakerRecord 熔断记录（值对象 + 状态记录）

resourceType：LLM / MCP_TOOL

resourceKey：模型名称 /toolCode

state：CLOSED（正常） / OPEN（熔断打开） / HALF_OPEN（半开探测）

failureThreshold：失败阈值

resetTimeout：熔断冷却时间

lastFailureAt：最近失败时间

## 枚举：溢出策略 QueueOverflowPolicy

REJECT：直接拒绝新任务

DISCARD_LOW_PRIORITY：丢弃低优先级排队任务

BACKPRESSURE：返回排队告知，交由上游用户选择等待或取消

# 三、整套调度流程：入队 → 分配资源 → 执行 → 释放

一条新 Instruction 指令进来之后，不再直接丢给 Agent 执行，统一走调度层：

- 校验租户 + AgentQuota 配额，判断当前活跃会话、LLM 并发是否已经打满；
- 如果资源充足：直接分配调度 worker，标记指令 RUNNING，开始执行；
- 如果资源已满：封装成 TaskQueueItem 进入优先级队列；
- 调度中心持续消费队列，有资源释放时，取出最高优先级任务启动；
- 任务执行过程中，每次调用 LLM、调用 MCP 工具，单独走独立的限流 + 熔断校验；
- 任务结束、失败、被取消，自动释放占用的并发配额；
- 排队超时的任务，自动标记指令失败，写入消息流水通知用户。

> 和 Checkpoint 联动：排队中的任务、被暂停调度的任务，都保留快照。等调度到它的时候，直接从快照恢复继续跑，不需要从头开始。这是 Agent 排队能落地的关键，如果不能断点续跑，排队等待就没有意义。

## A2A 委派场景调度要点

主管 Agent 下发子任务给 Worker 时，子指令同样进入 Worker 侧的调度队列：

- 子任务配额消耗，归属 Worker 所属租户；
- 主管可以设置子任务优先级；
- Worker 侧熔断打开时，返回状态给主管 Agent，主管可以选择重试、换方案或者通知人工介入。

# 四、分级防护：限流、熔断、降级详细方案

## 4.1 限流：多维度分层限流，不是单一 QPS

四层限流，由粗到细：

## 1. 租户全局限流 ：一个租户整体最大活跃任务、总 token 速率，防止单个租户吃光整个集群资源；

## 2. Agent 类型限流 ：报表 Agent、数据修改 Agent 分开配额，写操作 Agent 配额收紧；

## 3. LLM 模型限流 ：按模型维度控制并发推理，比如 gpt 系列、本地大模型分开并发池；

## 4. MCP 工具独立限流 ：每个 toolCode 独立配置并发上限。数据库查询工具、第三方接口工具分开管控。

> 避坑：不要只做请求次数限流，一定要增加 token 速率限流。少量超长 prompt，很容易短时间耗尽月度 token 配额。

## 4.2 熔断：区分 LLM 熔断与 MCP 工具熔断

熔断的核心目标：故障隔离，坏的资源快速切走，不持续消耗资源、不持续堆积失败重试。

- CLOSED 闭合：正常放行请求，统计失败率；
- 失败率到达阈值 → OPEN 打开：直接拒绝该资源的调用，不再发起请求；
- 冷却时间结束 → HALF_OPEN 半开：放少量探测请求，探测是否恢复；
- 探测成功 → 切回 CLOSED；探测失败，重新回到 OPEN。

区分两种熔断触发逻辑：

✅ MCP 工具熔断：工具超时、返回业务异常、连接失败都计入失败；工具熔断之后，所有要调用这个工具的 Agent 都会被拦截，调度层可以选择降级方案。

✅ LLM 推理熔断：连续推理超时、服务商返回 5xx、配额耗尽触发熔断；熔断期间不再发起推理请求。

⚠️ 重要：熔断粒度必须按资源隔离。A 工具熔断，不能影响 B 工具正常使用。

## 4.3 降级：Agent 场景下可以做哪些降级

普通接口降级一般返回兜底静态数据，Agent 降级要结合任务语义，可选方案：

- 能力降级：禁用高风险、慢的 MCP 工具，仅保留只读基础工具；
- 模型降级：主模型熔断，自动切换到备用低成本模型（适合非高精度任务）；
- 策略降级：关闭自动工具调用，直接转人工审核；
- 简化计划降级：Agent 放弃复杂分步规划，改用简化执行方案；
- 拒绝降级：核心强一致性任务，不允许降级，直接排队或返回繁忙。

降级策略绑定在 Quota 配置里，可以全局开关，也可以按 AgentCode 单独配置。

## 4.4 重试控制（稳定性的隐形杀手）

无节制重试是 Agent 雪崩最常见诱因：

- 增加重试间隔退避（指数退避）；
- 区分可重试错误：网络抖动、超时可以重试；权限拒绝、参数错误这类业务错误禁止重试；
- 重试次数上限，并且重试同样占用配额；
- 熔断打开期间，禁止重试。

# 五、调度架构落地示意 & 伪代码逻辑

整体分层：业务请求层 → 调度排队层 → 配额 & 熔断校验层 → Agent 执行引擎 → LLM / MCP 资源层

```python
# 任务入调度队列核心逻辑
def submit_instruction(instruction: Instruction):
    # 1. 读取租户+Agent配额
    quota = quota_repo.get(tenant_id=instruction.tenantId, agent_code=instruction.agentCode)
    # 2. 判断当前活跃会话是否超限
    active_count = scheduler_stat.get_active_count(tenant_id, instruction.agentCode)
    if active_count >= quota.maxActiveSession:
        # 资源满，进入排队
        queue_item = TaskQueueItem(
            instructionId=instruction.instructionId,
            priority=get_priority(instruction),
            task_type=judge_long_or_short(instruction)
        )
        queue.push(queue_item)
        return QueueResult(status="QUEUED", queue_item_id=queue_item.queueItemId)
    # 3. 资源充足，直接启动执行
    start_agent_run(instruction)
    return QueueResult(status="RUNNING")
# 调用MCP前熔断校验
def check_mcp_circuit(tool_code: str):
    breaker = breaker_repo.get("MCP", tool_code)
    if breaker.state == "OPEN":
        raise CircuitOpenError("工具已熔断，暂时不可用")
    if breaker.state == "HALF_OPEN" and not allow_probe():
        raise CircuitOpenError("半开阶段，禁止非探测请求")
```

#

#

# 六、生产落地避坑清单

## 坑 1：长任务不隔离，饿死短任务

几十个几十分钟的长任务占满全部调度 worker，新进来的简单查询任务一直排队超时。

✅ 方案：分开调度池，长短任务独立 worker 池，分开配额。

## 坑 2：排队无上限，队列无限膨胀

流量持续涌入，排队任务越堆越多，内存打爆，大量任务排队超时。

✅ 方案：设置队列上限，溢出策略选择丢弃低优先级任务或者返回繁忙。

## 坑 3：熔断全局一把锁，一个工具故障全部停摆

✅ 方案：熔断实例按 toolCode、模型独立实例化，资源之间互不影响。

## 坑 4：排队中的任务不做过期控制

用户已经关闭页面、取消需求，任务还静静排在队列里，白白消耗配额。 ✅ 方案：每个队列项带 expireAt，调度消费前先判断是否过期；支持主动撤销排队中的 Instruction。

## 坑 5：配额只控制并发，不管控 token 消耗

并发不多，但是每个任务都跑长文本，短时间 token 打爆，账单失控。 ✅ 方案：并发 + token 速率双限流。

## 坑 6：熔断恢复后瞬间流量冲击

熔断关闭一瞬间，堆积的排队任务同时放行，瞬间压垮资源。

✅ 方案：半开探测 + 限流平缓释放，不要一次性全部放行。

## 坑 7：和 Checkpoint 快照脱节

排队的任务丢失状态，调度起来之后无法恢复。

✅ 方案：任务入队前打快照，队列项绑定快照版本号。

# 七、典型业务场景演示

场景：租户内部有报表 Agent，配额配置：最大活跃 10 个，LLM 并发 5，短任务优先。

- 同时来了 12 个报表任务，前 10 个直接开始执行，2 个进入排队队列；
- 其中一个任务调用订单 MCP 工具，连续超时，工具熔断打开；
- 后续所有需要调用订单工具的 Agent，都会触发熔断，不再发起调用，可选择降级返回提示；
- 有一个执行完成，释放活跃配额，调度从队列取出优先级更高的短任务启动；
- 排队超过 15 分钟还没调度到的任务，自动超时失败，通知用户。

# 八、本篇小结

Agent 的稳定性，核心不在于写好单次调用，而在于管好任务的生命周期和资源分配。 我们在 DDD 调度上下文里，用配额做上限、优先级队列做调度、熔断隔离故障资源、降级保障核心链路，同时和前面的快照、权限体系打通。 Agent 不再是来了就跑的一次性脚本，而是一套具备流量自愈能力的任务系统。

到这里，我们已经覆盖了建模、持久化、权限、稳定性四大生产底座。下一篇我们将进入评测体系进阶：基于 RAGAS + 自定义校验器，搭建持续回归评测流水线，自动验证 Agent 迭代会不会把原有能力改坏。

## 下一篇预告：Agent架构设计17：Agent 回归评测流水线实战，RAGAS + 自定义校验器，版本迭代自动回归验证

![](附件资源/Agent%20架构设计%2016：Agent%20限流、熔断、降级、排队调度，搞定%20LLM%20与%20MCP%20工具的流量稳定性/img_1.png)

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzcwMDQ2MDEwNQ%3D%3D&mid=2247483923&idx=1&sn=dce8b4db7349d2830afa9b9eab815e0e&chksm=f4ae3f35c3d9b623f07561a10d667fcf0872eed5495096dced3ada2047693b1add7e626bd4aa
