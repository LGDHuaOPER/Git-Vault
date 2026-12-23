---
source_url: "https://mp.weixin.qq.com/s?__biz=MzcwMDQ2MDEwNQ%3D%3D&mid=2247483936&idx=1&sn=f71c250274567f04780b10b7f37a3027&chksm=f4ae3f06c3d9b6100586a3fdf5145972cdc509095850e20d091816016d4f6423d1f4f5761880"
title: "Agent架构设计17：Agent 回归评测流水线，RAGAS + 自定义校验器，版本迭代自动回归验证"
account: "AI变革见证"
published_at: "2026-10-21 22:48:44"
saved_at: "2026-12-11 00:14:33"
sync_id: "art_79cef4a804c44dbf97bd195e080af5bd"
parse_status: "ok"
---

# Agent架构设计17：Agent 回归评测流水线，RAGAS + 自定义校验器，版本迭代自动回归验证

# 一、先总览：前面所有架构模块，对应的工具支撑盘点

按照之前文章的顺序逐个对齐：DDD 建模、Checkpoint 快照、权限、调度限流熔断、A2A、MCP。 同时区分三类标签：

✅ 开箱即用 / 框架原生支持

🟡 半成品，需要二次封装适配我们的 DDD 模型

🔴 几乎没有现成成品，需要自研业务层逻辑

![](附件资源/Agent架构设计17：Agent%20回归评测流水线，RAGAS%20+%20自定义校验器，版本迭代自动回归验证/img_1.png)

表格

| 架构模块 | 我们文章里的能力目标 | 可用开源 / 主流工具 | 适配说明 |
| --- | --- | --- | --- |
| DDD 领域模型（Session/Instruction/Message/Tool） | 聚合、实体、值对象、会话生命周期管理 | LangGraph State、Spring AI Alibaba、JPA/MyBatis、Prisma、SQLAlchemy | 🟡 框架自带的 State 只是内存载体， 不会自带 Instruction 指令、ToolCallRecord 审计流水、tenant 租户隔离模型 。框架给存储、流转能力；业务领域模型需要自己定义 POJO / 实体类。 |
| Checkpoint 断点快照 | 版本化快照、冷热分层存储、按版本恢复、和指令绑定 | LangGraph MemorySaver / RedisSaver、Spring AI Checkpoint、Redis、MinIO | ✅ 框架自带快照能力，但是短板是缺少业务语义：没有 Instruction 关联、没有快照分类、缺少过期清理策略。Demo 直接用；生产要在上面包装一层我们文章里的 CheckpointRecord 服务。 |
| Agent 权限体系（租户隔离、基线策略、指令临时授权、MCP 网关鉴权） | 四层防线、A2A 委派时权限收缩、调用前置拦截、审计日志 | Open Policy Agent(OPA)、Casbin、Higress、Kong、MCP Proxy | 🟡 Casbin/OPA 擅长策略判定；网关 Higress/Kong 可以做 MCP 接入层鉴权。但 “指令级临时授权、A2A 委派权限子集传递” 没有现成策略模型 ，需要自己设计 InstructionGrant 存储，和 OPA 联动。 |
| 调度、限流、熔断、排队、优先级队列 | 任务排队、长短任务隔离、配额、熔断器、token 速率控制 | Redis Queue、Celery、RocketMQ、Resilience4j、Sentinel、BullMQ | 🟡 Sentinel/Resilience4j 直接提供熔断、限流组件；消息队列做排队。难点：普通队列不知道 Agent 任务能不能断点恢复，不会自动绑定快照版本。需要封装一层 TaskQueueItem，和 Checkpoint 打通。 |
| A2A 多 Agent 通信 | Agent 之间任务委派、消息标准协议 | Google A2A SDK、LangGraph A2A Adapter | ✅ 协议层标准已经落地，SDK 封装了 A2A message、task、artifact；但是权限传递、任务状态同步、失败回滚，业务层需要自己实现。 |
| MCP 工具调用 | 工具发现、调用、传输层 | MCP 官方 SDK、mcp-proxy、mcp-gateway | ✅ MCP 协议和传输层（SSE/stdio）有成熟 SDK；但是 MCP 本身不带鉴权、限流、审计，需要网关层叠加。 |

> 核心结论一句话：底层基础能力几乎全都有成熟工具；带业务语义、和 Agent 生命周期绑定的业务层能力，几乎都需要自己封装一层。没有一个一站式产品，直接自带 “DDD 会话聚合 + 指令临时授权 + 可恢复排队调度” 整套业务模型。 框架和中间件是底座，我们前面讲的是业务层架构规范。

#

# 二、评测体系为什么单独拿出来讲？工具栈选择

Agent 最难的工程痛点：隐性退化。 你改一句 System Prompt、换一个模型版本、升级 MCP 服务，可能一部分任务直接失败、回答跑偏，人工测不完所有场景。 回归评测，就是用来解决这个问题。

## 2.1 评测工具选型对比

**1.RAGAS（首选，本文实战使用）**

优势：开源、指标丰富，支持答案相关性、事实一致性、工具调用正确性、召回评估；支持自定义校验器；Python 生态友好，和 LangGraph 打通简单。 适合：工具调用 Agent、RAG Agent、需要自动打分回归。 局限：原生偏向问答，对多步工具编排、A2A 委派任务支持弱，必须写自定义校验逻辑。

**2.PromptEval / DeepEval**

轻量替代，上手更快，内置大量断言，适合简单场景。

**3.LangSmith / Langfuse**

偏观测追踪，自带评测面板，可以挂载 RAGAS 校验器，不是独立评测引擎，是观测 + 评测的载体。

**3.Evals（OpenAI 官方 eval）**

适合简单 Prompt 回归，国内模型适配麻烦。

> 推荐生产组合：Langfuse 做追踪存储 + RAGAS 做评估器 + 自研用例管理平台。

## 2.2 评测用例怎么设计（贴合我们的 DDD 模型）

不要只存 “问题 - 预期答案”，我们的用例要贴合 Instruction 指令模型：

- testCaseId：用例 ID
- instructionContent：原始指令
- allowedToolList：本次授权可用工具（对齐权限模块）
- expectedPlan：预期执行路径（应该调用哪些 MCP 工具、调用顺序）
- assertRules：校验规则集合（自定义校验器）
- threshold：最低合格分数
- tags：标签（报表场景、数据库查询、A2A 委派场景）

每一轮回归，系统自动创建 Instruction，走完整 Agent 链路，执行结束后，跑校验器打分。

#

# 三、实战：RAGAS + 自定义校验器，搭建回归流水线

![](附件资源/Agent架构设计17：Agent%20回归评测流水线，RAGAS%20+%20自定义校验器，版本迭代自动回归验证/img_2.png)

RAGAS 默认的几个指标：answer_relevancy、faithfulness、context_recall，偏向问答。 Agent 工具调用场景，我们最关心的指标是三类：

- 有没有调用正确的工具；
- 工具入参是否符合预期；
- 最终结果是否满足指令目标；

所以重点是写自定义校验器（Custom Evaluator）。

## 3.1 依赖安装

```nginx
pip install ragas langgraph langfuse openai
```

## 3.2 自定义校验器示例：工具调用校验器

这个校验器会读取本次会话的 ToolCallRecord 流水（就是我们 DDD 模型里的实体），校验是否调用了预期工具、有没有调用未授权工具。

```python
from ragas import SingleTurnSample
from ragas.evaluator import BaseEvaluator
from pydantic import BaseModel
class ToolCallExpect(BaseModel):
    must_call: list[str]       # 必须调用的toolCode
    must_not_call: list[str]   # 禁止调用的toolCode
class ToolCallConsistencyEvaluator(BaseEvaluator):
    def __init__(self, expect: ToolCallExpect):
        self.expect = expect
    async def _evaluate_sample(self, sample: SingleTurnSample):
        # sample里挂载本次会话的tool_call_records（从ToolCallRecord实体读取）
        actual_tools = [rec.toolCode for rec in sample.metadata["tool_call_records"]]

        # 必须调用的工具是否全部出现
        missing = [t for t in self.expect.must_call if t not in actual_tools]
        # 违规调用了禁止工具
        forbidden = [t for t in self.expect.must_not_call if t in actual_tools]
        score = 1.0
        if missing:
            score -= 0.4 * len(missing)
        if forbidden:
            score -= 0.6 * len(forbidden)
        score = max(score, 0)
        return {"score": score, "missing": missing, "forbidden": forbidden}
```

## 3.3 整条回归流水线流程（和现有架构打通）

- 版本触发：代码提交 / Prompt 版本变更 / MCP 工具版本变更，CI 触发流水线；
- 从用例库批量读取测试 Instruction；
- 调度层接收指令，正常走全套链路：权限校验 → Agent 执行 → MCP 调用；
- 执行完成后，从数据库读取本次 Session、Message、ToolCallRecord；
- 送入 RAGAS 评估器：基础指标 + 工具自定义校验器；
- 生成评测报告：每个用例分数、失败原因、Langfuse 追踪链接；
- 门禁：低于阈值的用例标记失败，阻断版本上线；
- 所有评测记录入库，绑定 Agent 版本号，形成历史趋势。

> 亮点：这条流水线完全复用线上同一套 Agent 服务，不是单独写一套测试脚本。用的是一模一样的权限、调度、快照逻辑，评估结果可信度很高。

## 3.4 A2A 多 Agent 场景怎么回归？

A2A 委派场景，校验器要额外校验：

- 主管是否正确下发子 Instruction；
- Worker 收到的授权集合是不是父授权的子集（权限校验回归）；
- 子任务失败后，主管是否执行预期的重试 / 降级逻辑。 这部分 RAGAS 原生不支持，需要我们基于 A2A 消息流水，单独开发 A2A 专用校验器。

# 四、评测落地的工程避坑

![](附件资源/Agent架构设计17：Agent%20回归评测流水线，RAGAS%20+%20自定义校验器，版本迭代自动回归验证/img_3.png)

坑 1：评测和线上运行两套代码

单独写一套 Demo 脚本跑测试，线上是另一套逻辑，评测结果没有参考意义。

✅ 方案：回归测试调用正式 Agent 服务接口，复用全部领域模型和中间件。

坑 2：评测用例硬编码依赖真实业务数据

数据库数据变化，导致上一轮合格的用例本轮无故失败。

✅ 方案：回归环境使用固定 Mock MCP 工具，MCP 网关支持 mock 模式，返回固定数据集。

坑 3：评测成本爆炸，大量 LLM 打分

每一条评测样例都要调用大模型打分，token 成本很高。

✅ 方案：分层策略：

- 轻量断言（工具调用、参数格式）：代码直接判断，不消耗 LLM；
- 语义、事实一致性：才交给 RAGAS LLM 评估器；
- 夜间批量跑全量回归，开发阶段只跑核心冒烟用例。

坑 4：没有区分 “功能 bug” 和 “模型随机波动”

Agent 本身有随机性，相同输入偶尔结果不一样，误报很多。

✅ 方案：同一个用例重复跑 N 次，统计通过率；设置宽松阈值，同时保存追踪链路人工复核。

# 五、整套工具栈总清单（你可以直接落地）

- 框架层：LangGraph / Spring AI Alibaba（Agent 编排、原生 Checkpoint）
- 存储层：PostgreSQL（领域实体持久化）+ Redis（快照、队列、限流计数器）
- 协议层：A2A SDK + MCP SDK + mcp-proxy
- 安全权限：Casbin / OPA + Higress 网关
- 稳定性：Sentinel / Resilience4j + RocketMQ / BullMQ 任务队列
- 可观测：Langfuse（追踪、日志）
- 评测回归：RAGAS + 自定义校验器 + CI（Jenkins/GitHub Actions）

> 再次强调： 这些工具是零件；我们前面 DDD、指令生命周期、临时授权、可恢复排队，是组装零件的架构规范。 你可以换掉其中任意一个工具，但是这套领域模型、分层防护思路依然成立。

#

# 六、本篇小结

Agent 工程化不是选一个框架就结束，而是两层：

- 标准化协议与开源组件，解决底层通信、存储、熔断、追踪、评测这些通用问题；
- 在组件之上，定义贴合业务的领域模型，把会话、指令、权限、任务状态串起来。

RAGAS 是评测环节非常好用的抓手，但它只是一个评估引擎，必须和我们的 Instruction、ToolCallRecord 流水结合，才能覆盖工具调用、多 Agent 委派这类复杂场景的回归验证。

到这里，我们从概念、建模、持久化、权限、稳定性、评测，把单 Agent+A2A 委派的生产底座全部走完了。

## 下一篇预告：Agent架构设计18：Agent项目CI/CD 与灰度发布，模型版本、Prompt 版本、MCP 工具版本的版本管理、灰度放量、回滚方案。

![](附件资源/Agent架构设计17：Agent%20回归评测流水线，RAGAS%20+%20自定义校验器，版本迭代自动回归验证/img_4.png)

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzcwMDQ2MDEwNQ%3D%3D&mid=2247483936&idx=1&sn=f71c250274567f04780b10b7f37a3027&chksm=f4ae3f06c3d9b6100586a3fdf5145972cdc509095850e20d091816016d4f6423d1f4f5761880
