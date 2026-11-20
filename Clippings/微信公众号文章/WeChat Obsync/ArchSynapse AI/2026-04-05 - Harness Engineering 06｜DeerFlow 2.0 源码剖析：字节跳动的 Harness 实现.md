---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039683&idx=1&sn=8cc53d7ff9eed7fdb7513ed75dbd9249&chksm=81201356b6579a405c9ce139fa29ffcbe4ad8d1e994d828fc80f6f4e19316da9c0c97e86e376"
title: "Harness Engineering 06｜DeerFlow 2.0 源码剖析：字节跳动的 Harness 实现"
account: "ArchSynapse AI"
published_at: "2026-04-05 20:00:00"
saved_at: "2026-11-15 13:34:03"
sync_id: "art_dfda10005a0440c19b700577c1cf0f8d"
parse_status: "ok"
---

# Harness Engineering 06｜DeerFlow 2.0 源码剖析：字节跳动的 Harness 实现

# 何处秋风至？萧萧送雁群

> 理论讲完了，这一讲我们换个方式——直接拆一个生产级开源项目的源码，看看 Harness Engineering 在真实世界里是怎么落地的。

## 开篇

在前面几讲中，我带你从概念到实践，完整走了一遍 Harness 的五大组件：约束层、验证层、反馈循环、状态持久化、可观测性。你可能会想：这套方法论听着有道理，但真正的生产项目是怎么做的？

今天我要拆的项目，是字节跳动开源的 DeerFlow 2.0。选它的原因很直接—— **它的后端核心包，名字就叫  `harness` ** 。

打开目录结构，你会发现一个熟悉的画面：

```
backend/packages/harness/deerflow/
├── agents/
│   ├── middlewares/          # 14 个中间件
│   ├── lead_agent/           # 主 Agent 编排
│   ├── memory/               # 长期记忆系统
│   └── checkpointer/         # 状态检查点
├── guardrails/               # 护栏系统
├── sandbox/                  # 沙箱执行
├── skills/                   # 技能系统
├── subagents/                # 子 Agent 编排
├── tools/                    # 工具管理
├── config/                   # 20 个 Pydantic 配置模块
└── runtime/                  # 运行时管理
```

guardrails 对应约束层，middlewares 里的错误处理对应验证层，loop detection 和 todo tracking 对应反馈循环，checkpointer 和 memory 对应状态持久化，token tracking 和 audit log 对应可观测性。五大组件，一个不少。

而且这不是一个 Demo 级别的项目。20 个配置模块、14 个有序中间件、完整的子 Agent 编排——这是一套可以直接跑在生产环境里的实现。更重要的是，**它完全开源**，你可以逐行阅读每一个设计决策。

这一讲，我就按照五大组件的框架，带你把 DeerFlow 2.0 的 Harness 源码拆开来看。

## DeerFlow 2.0 是什么？

在拆代码之前，先花一分钟了解下背景。

DeerFlow 2.0 是字节跳动今年开源的 Agent 运行框架。注意它对自己的定位——叫 **Harness**，不叫 Framework，不叫 Platform。

核心技术栈如下：

- Python 3.12+ 后端，基于 LangChain/LangGraph
- LangGraph Server 处理 Agent 编排（端口 2024）
- FastAPI 网关处理 API、记忆、技能、文件操作（端口 8001）
- 支持本地沙箱、Docker 沙箱、Kubernetes 沙箱
- 前端 React/Node.js

2.0 是完全重写的版本，跟 v1 没有共享代码。v1 定位为"深度研究"框架，2.0 则直接定位为 Agent 的运行环境。

它的设计目标一句话就能概括：**让 AI Agent 能安全、可控、可观测地处理长时间运行的复杂任务（几分钟到几小时）**。这跟我们整个系列的核心主题完全一致。

## 架构基石：有序中间件管道

在逐个拆解组件之前，我需要先讲 DeerFlow 做的一个最关键的架构决策。理解了它，后面五个组件的实现就都顺理成章了。

**DeerFlow 的整个 Harness，本质上是一条有序的中间件管道。**

每个中间件可以在四个生命周期点介入：

-  `before_model`  /  `after_model`  ：模型调用前后
-  `wrap_tool_call`  /  `wrap_model_call`  ：包装工具调用和模型调用
-  `before_agent`  /  `after_agent`  ：Agent 级别的前后钩子

14 个中间件按严格顺序排列：

```
 1. ThreadDataMiddleware        — 建立线程上下文
 2. UploadsMiddleware           — 文件处理
 3. SandboxMiddleware           — 沙箱获取（懒加载/预加载）
 4. DanglingToolCallMiddleware  — 消息历史修复
 5. GuardrailMiddleware         — 工具调用授权
 6. SandboxAuditMiddleware      — Bash 命令审计
 7. ToolErrorHandlingMiddleware — 异常转错误消息
 8. SummarizationMiddleware     — 上下文窗口管理
 9. TodoMiddleware              — 任务跟踪 + 上下文丢失检测
10. TokenUsageMiddleware        — Token 消耗统计
11. TitleMiddleware             — 自动标题
12. MemoryMiddleware            — 长期记忆更新
13. LoopDetectionMiddleware     — 死循环检测
14. ClarificationMiddleware     — 澄清确认（永远排最后）
```

**这里的重点是：顺序不是随便排的。** 每个中间件的位置都有它的道理。

举个例子：GuardrailMiddleware 排在 SandboxMiddleware 之后，因为护栏检查需要沙箱状态作为输入。SummarizationMiddleware 排在 TodoMiddleware 之前，因为 Todo 需要检测摘要是否导致了上下文丢失——先截断，再检测，再补偿，顺序反了就不工作。

DeerFlow 甚至设计了  `@Next`  和  `@Prev`  装饰器，让自定义中间件可以声明"我必须排在某个中间件之前/之后"，还内置了循环依赖检测。

**这个架构选择为什么重要？** 因为它回答了一个我们之前没有深入讨论的问题：Harness 的五个组件之间怎么协作？

中间件链就是答案。每个组件不是一个独立的系统，而是管道中的一个或多个环节。它们共享同一条管道、同一个状态（ThreadState）、同一套生命周期钩子。组件之间的交互不靠 API 调用或消息队列，而靠管道中的先后顺序和共享状态。

这比 Claude Code 的 hooks 机制更结构化，比 Codex CLI 的沙箱架构更灵活。

理解了这个基石，我们正式开始拆组件。

## 组件一：约束层——三重防线

DeerFlow 的约束层，是我在开源项目里见过的最分层的设计。它设了三道防线，每道防线拦截不同类型的风险。

### 第一道防线：Guardrail 系统

DeerFlow 定义了一个  `GuardrailProvider`  协议。注意这里用的是 Python 的 Protocol（结构化子类型），不是抽象基类——你不需要继承任何东西，只要你的类实现了  `evaluate()`  方法就行。

每次 Agent 要调用一个工具， `GuardrailMiddleware`  会拦截这次调用，交给 Provider 评估。核心逻辑简化后长这样：

```
class GuardrailMiddleware:
    async def wrap_tool_call(self, tool_call, ...):
        decision = await self.provider.aevaluate(tool_call)
        if decision.allowed:
            return await next(tool_call)  # 放行
        else:
            # 拒绝，但不崩溃——返回错误消息，让 Agent 换思路
            return ToolMessage(
                content=f"Tool call denied: {decision.reason}. "
                        f"Choose an alternative approach.",
                status="error"
            )
```

请注意被拒绝后的处理方式：**不是抛异常、不是终止运行，而是给 Agent 一个错误消息，让它自己调整。** 就像一个程序员提的 PR 被打回来——不是世界末日，换个思路再来。

DeerFlow 内置了  `AllowlistProvider` ，支持工具白名单和黑名单。你也可以实现自己的 Provider，比如基于用户权限的动态授权、基于时间段的访问控制，甚至让另一个 LLM 来判断调用是否合理。

这里有一个关键细节值得你记住： ** `fail_closed`  默认为 True** 。也就是说，如果 Provider 本身出了错（超时、崩溃），默认是**拒绝**工具调用，而不是放行。

这在安全设计里叫"故障关闭"——不确定的时候，宁可误拦，不可漏放。

### 第二道防线：沙箱审计

 `SandboxAuditMiddleware`  专门盯 Bash 命令。它用正则把命令分成三类：

| 类别 | 示例 | 处理方式 |
| --- | --- | --- |
| Block |  `rm -rf /`  、  `curl | bash`  、  `dd`  、  `mkfs`  | 直接拦截 |
| Warn |  `pip install`  、  `apt-get`  、  `chmod 777`  | 允许执行，但写审计日志 |
| Pass | 其他正常命令 | 正常放行 |

每条审计记录都是结构化 JSON：

```
{
  "timestamp": "2026-03-15T10:23:45Z",
  "thread_id": "t_abc123",
  "command": "pip install requests",
  "verdict": "warn"
}
```

这不是约束层和可观测性的分界模糊了。恰恰相反，**这是约束层在主动为可观测性提供数据**。审计日志是你后续优化 Harness 的原材料。

### 第三道防线：并发约束

 `SubagentLimitMiddleware`  硬性限制每次模型响应中的并行子 Agent 数量。默认最多 3 个，范围锁定在  `[2, 4]` 。超出的工具调用直接从模型响应中静默截断。

同时，系统提示词里还有一句加粗的强调：

> **"MAXIMUM {n}  `task`  CALLS PER RESPONSE. THIS IS NOT OPTIONAL."**

这是**硬约束和软约束的经典配合**。提示词告诉模型不要超限（软约束），中间件确保即使模型不听话也没关系（硬约束）。两层兜底，滴水不漏。

另外， `LocalSandboxProvider`  默认禁用宿主机 Bash 执行，你必须显式设置  `sandbox.allow_host_bash: true`  才能打开——又一个"默认安全"的设计。

### 三种约束哲学的对比

|  | DeerFlow 2.0 | Claude Code | Codex CLI |
| --- | --- | --- | --- |
| 约束机制 | Protocol Guardrail + 沙箱审计 + 并发限制 | 权限白名单 + 实时确认 | 沙箱物理隔离 + 三档权限 |
| 默认立场 | 故障关闭（fail_closed） | 逐次确认（ask-first） | 全部隔离（sandbox-first） |
| 扩展方式 | 实现 Protocol 接口 | 修改 settings.json | 不可自定义 |

三种完全不同的哲学。Codex 说"关在笼子里"，Claude Code 说"每次问一下"，DeerFlow 说"过一道检查站"。没有绝对的优劣，取决于你的场景和信任模型。

## 组件二：验证层——优雅降级而非崩溃

DeerFlow 验证层最突出的特征是：**它几乎不会让 Agent 崩溃。**

### 工具错误处理

 `ToolErrorHandlingMiddleware`  包装了所有工具调用。任何异常——超时、网络错误、参数错误——都会被捕获，转换成错误类型的 ToolMessage：

```
ToolMessage(
    content=f"Error: {truncated_detail[:500]}. "
            f"Continue with available context, "
            f"or choose an alternative tool.",
    status="error"
)
```

这里有三个设计细节值得你注意：

- 错误信息截断到 500 字符。 一个巨大的堆栈跟踪会吃掉 Agent 宝贵的上下文窗口。
- 明确告诉 Agent 下一步怎么做。 不是一个冷冰冰的错误码，而是具体指导："用已有信息继续，或者换一个工具。"
- 保留 LangGraph 的控制流信号（  `GraphBubbleUp`  ）。 框架内部通信的异常不会被吞掉，需要正常传播。

### 消息历史修复

 `DanglingToolCallMiddleware`  解决了一个隐蔽但棘手的问题：如果用户在 Agent 执行工具调用的过程中中断了操作，对话历史里就会出现"悬空的工具调用"——AIMessage 里有  `tool_calls` ，但没有对应的 ToolMessage 回复。

大多数 LLM 看到这种不完整的历史会困惑甚至报错。

DeerFlow 的解法是：在  `wrap_model_call`  阶段检测所有悬空的工具调用，在正确的位置注入合成的错误 ToolMessage。模型看到的永远是格式完整的对话历史。

### 配置验证

20 个 Pydantic 配置模块负责在启动阶段就把错误拦住。 `resolve_variable()`  和  `resolve_class()`  做动态类加载时，会做  `isinstance` / `issubclass`  检查，出错时给出**可操作的错误信息**——不只告诉你"类型不对"，还会提示你可能需要安装什么包。

这是验证层的前移：**能在启动时拦住的错误，就不要等到运行时再发现。**

## 组件三：反馈循环——从温和提醒到强制停止

这是整个 Harness 里我认为设计最精巧的部分。

### 死循环检测

 `LoopDetectionMiddleware`  用了一个**滑动窗口 + MD5 哈希**的方案来检测 Agent 是否在重复同样的工具调用。

具体机制分四步：

- 每次工具调用，把工具名和参数拼接后做 MD5 哈希
- 哈希值放进一个按线程隔离的滑动窗口
- 当重复次数达到  `warn_threshold`  （默认 3），注入警告消息："你在重复自己，请总结并收尾"
- 当重复次数达到  `hard_limit`  （默认 5）， 直接从 AIMessage 里剥离所有 tool_calls ，强制 Agent 只能输出文本

用一张图来表示这个渐进过程：

```
重复 1 次 → 正常
重复 2 次 → 正常
重复 3 次 → ⚠️ 警告："你在重复，换个思路"
重复 4 次 → ⚠️ 再次警告
重复 5 次 → 🛑 强制停止工具调用，只允许文本输出
```

这里有两个实战经验的沉淀值得你关注：

**第一，警告消息用的是 HumanMessage，不是 SystemMessage。** 原因是 Anthropic 的 Claude 模型不支持多条 SystemMessage，注入 SystemMessage 会直接报错。DeerFlow 用 HumanMessage 绕过了这个限制。

**第二，滑动窗口按线程隔离，最多跟踪 100 个线程，用 LRU 淘汰。** 这意味着中间件是有状态的，但不会无限膨胀。

### Todo 上下文丢失检测

这个设计解决了一个跨组件的边界问题，也是中间件有序管道的价值体现。

 `SummarizationMiddleware` （第 8 位）会在上下文窗口接近上限时截断历史消息。但如果原始的  `write_todos`  工具调用在截断中被丢弃了，Agent 就会忘记自己还有未完成的任务。

 `TodoMiddleware` （第 9 位）的解法是：在  `before_model`  阶段检测当前消息历史中是否还存在  `write_todos`  调用。如果不存在，说明被摘要截断了，就注入一个  `<system_reminder>` ，把当前 todo 状态重新告诉 Agent。

**先截断，再检测丢失，再补偿。** 这就是中间件顺序至关重要的原因——把这两个的位置互换，整个机制就失效了。

### 子 Agent 反馈

 `SubagentExecutor`  使用双线程池（调度池 + 执行池），通过  `astream()`  实时收集子 Agent 输出。每个子 Agent 有状态跟踪： `PENDING → RUNNING → COMPLETED / FAILED / TIMED_OUT` 。

父 Agent 可以轮询子 Agent 的状态，综合多个结果后再做下一步决策。这是一种**层级化的反馈循环**——子 Agent 的结果汇聚到父 Agent，父 Agent 基于汇聚结果做判断。

这也是 DeerFlow 相比 Claude Code 和 Codex CLI 最大的架构差异。后两者都是单 Agent 系统，DeerFlow 是**真正的多 Agent 编排**，有完整的父子关系、超时控制和 trace ID 传播。

## 组件四：状态持久化——从内存到数据库的渐进升级

DeerFlow 的状态持久化分三个层次，对应不同的生命周期。

### 第一层：ThreadState（单次运行）

```
class ThreadState(AgentState):
    sandbox: SandboxState         # 沙箱 ID
    thread_data: ThreadDataState  # 工作目录、上传目录、输出目录
    title: str | None             # 会话标题
    artifacts: list[str]          # 产出物（自动去重）
    todos: list | None            # 任务清单
    uploaded_files: list[dict]    # 上传的文件
    viewed_images: dict           # 已查看的图片
```

这个 State 在整条中间件管道中共享，任何中间件都可以读写。它是中间件之间协作的 **"公共黑板"** 。

### 第二层：Checkpointer（运行间恢复）

DeerFlow 用工厂模式支持三种后端：

| 后端 | 适用场景 |
| --- | --- |
| InMemory | 开发调试 |
| SQLite | 单机生产 |
| PostgreSQL | 分布式生产 |

检查点用懒初始化（单例 + 延迟创建），避免测试时产生不必要的文件系统访问。还提供了  `checkpointer_context()`  上下文管理器，用于一次性任务。

### 第三层：Memory（跨会话长期记忆）

这是持久化设计里最值得细看的部分。

 `FileMemoryStorage`  基于文件系统，用  `mtime` （文件修改时间）做缓存失效判断——不是轮询，而是每次加载时检查文件是否被修改过。简单、可靠、零开销。

记忆的 Schema 采用了**时间分层**设计：

```
{
  "user": {
    "workContext": "...",           # 工作背景
    "personalContext": "...",       # 个人偏好
    "topOfMind": "..."             # 当前关注点
  },
"history": {
    "recentMonths": "...",         # 近几个月的记录
    "earlierContext": "...",       # 更早的上下文
    "longTermBackground": "..."   # 长期背景
  },
"facts": [...]                   # 结构化事实
}
```

越近的记忆越详细、占的上下文越多；越远的记忆越概括、越精简。这个分层不是随意设计的，它直接影响了上下文窗口的利用效率。

 `MemoryMiddleware`  在 Agent 完成工作后（ `after_agent` ）触发，过滤掉工具调用和临时文件引用，把清理后的对话异步提交给摘要服务。每个 Agent 有独立的记忆命名空间，Agent 名称经过正则验证防止路径遍历攻击，文件写入使用  `.tmp`  + 原子  `replace()`  确保不会因中断导致损坏。

### 对比：两种记忆组织方式

|  | DeerFlow 2.0 | Claude Code |
| --- | --- | --- |
| 存储方式 | 文件系统，结构化 JSON Schema | 文件系统，Markdown 文件 |
| 组织维度 | ** 时间分层 ** （近期/较早/长期） | ** 类型分类 ** （user/feedback/project/reference） |
| 缓存策略 | mtime 检查 | 每次启动时加载 |
| 更新触发 | after_agent 自动触发 | 对话中显式或隐式触发 |
| 安全措施 | Agent 名称正则 + 原子写入 | 文件路径验证 |

哪种更好？取决于场景。如果 Agent 主要做短期任务，时间分层更实用——你需要区分"上周做了什么"和"三个月前做了什么"。如果 Agent 做跨项目工作，类型分类更有用——你需要区分"这是用户偏好"还是"这是项目约定"。

## 组件五：可观测性——三条并行的观测线

### 第一条：Token 消耗

 `TokenUsageMiddleware`  在每次模型调用后记录输入/输出/总 token 数，通过  `token_usage.enabled`  控制开关。

看起来简单，但这是**成本控制的基础数据**。不知道每个 Agent 每次运行花了多少 token，就不可能设合理的预算，也不可能发现哪些步骤在浪费上下文窗口。

### 第二条：沙箱审计

前面约束层提到的  `SandboxAuditMiddleware` ，同时也是可观测性的数据源。每条 Bash 命令的执行记录以结构化 JSON 写入审计日志。

### 第三条：分布式追踪

子 Agent 执行器在启动子 Agent 时生成  `trace_id` ，所有相关日志都带  `[trace={trace_id}]`  前缀。父 Agent 和子 Agent 的日志通过这个 ID 关联。

 `make_lead_agent()`  在创建 Agent 时注入元数据（agent 名称、模型名称、是否启用思维链等）到 LangSmith 的运行配置中。接入 LangSmith 后，这些元数据会自动出现在追踪面板上。

### 关键在于交叉分析

单看任何一条线都只能看到局部。**三条线关联起来，才能看到完整的故事。** 举两个例子：

- 某个  `trace_id`  对应的运行消耗了异常多的 token → 检查审计日志 → 发现 Agent 执行了一个输出巨大的命令 → 在约束层加规则限制输出大小
- 某个 Agent 的死循环检测频繁触发 → 检查 token 消耗 → 发现每次循环都在浪费 token → 优化提示词或降低循环阈值

可观测性不是"看一看就完了"，**它是 Harness 迭代优化的数据驱动**。

## 贯穿全局的四个设计模式

拆完五个组件，我再提炼几个贯穿整个 Harness 的工程模式。这些不是组件级别的，而是架构哲学级别的。

### 模式一：优雅降级 > 崩溃停止

整个 Harness 的错误处理逻辑高度一致：

- 工具调用报错？→ 转成错误消息，Agent 继续
- 护栏拒绝调用？→ 返回拒绝原因并附建议，Agent 继续
- 死循环检测？→ 先警告，再强制停止工具调用，Agent 仍能输出文本
- 消息历史不完整？→ 注入合成消息修复，Agent 继续

**Agent 永远有机会适应和恢复。** Harness 不是一个"出错就停"的保安，而是一个"出错就引导"的教练。

背后的实战逻辑很朴素：**长时间运行的 Agent 任务，中间崩溃一次的成本极高**。一个运行了 30 分钟的 Agent，因为一个工具超时就崩了，前面的工作全白费。但如果它能绕过错误继续，最终结果可能质量降一点，但 80% 的工作成果保住了。

### 模式二：按角色定制中间件栈

DeerFlow 区分了两套中间件配置：

-  `build_lead_runtime_middlewares()`  ：完整 14 个中间件
-  `build_subagent_runtime_middlewares()`  ：精简版，去掉了文件上传和悬空调用处理

原因很简单：子 Agent 不直接跟用户交互，不会有文件上传，也不会被用户中途打断。给它们加这些中间件是纯粹的浪费。

**中间件栈应该按角色定制，而不是一刀切。**

### 模式三：Protocol 而非继承

DeerFlow 大量使用 Python 的 Protocol（结构化子类型）而非抽象基类：

```
@runtime_checkable
class GuardrailProvider(Protocol):
    def evaluate(self, tool_call, ...) -> GuardrailDecision: ...
    async def aevaluate(self, tool_call, ...) -> GuardrailDecision: ...
```

扩展极其简单——你甚至可以把一个现有的审批服务包装成 Guardrail Provider，只要它有一个  `evaluate`  方法返回允许/拒绝就行。不需要改一行现有代码，不需要引入任何依赖。

### 模式四：声明式中间件定位

```
@Next(SummarizationMiddleware)
class MyMiddleware:
    # 声明：我必须排在 SummarizationMiddleware 之前
    ...
```

当你有十几个中间件时，手动维护顺序是噩梦。声明式定位让每个中间件自己表达约束，框架自动排序。如果 A 说"我在 B 之前"、B 说"我在 A 之前"，框架会在启动时直接报错。

## 全景对比

| 维度 | DeerFlow 2.0 | Claude Code | Codex CLI |
| --- | --- | --- | --- |
| ** 架构核心 ** | 14 个有序中间件管道 | 单 Agent 循环 + hooks | 单 Agent + 沙箱 |
| ** 约束层 ** | Protocol Guardrail + 沙箱审计 + 并发限制 | 权限白名单 + 实时确认 | 沙箱隔离 + 三档权限 |
| ** 验证层 ** | 异常→错误消息 + 历史修复 + Pydantic 校验 | 本地即时验证 + hooks | 沙箱内试错 + CI |
| ** 反馈循环 ** | 死循环检测 + Todo 补偿 + 子 Agent 汇聚 | hooks 步骤级反馈 + 压缩回顾 | 任务级反馈 |
| ** 状态持久化 ** | ThreadState + 三后端 Checkpointer + 时间分层 Memory | CLAUDE.md + Memory + 进度文件 | AGENTS.md + git 历史 |
| ** 可观测性 ** | Token 统计 + 审计日志 + 分布式 trace | 过程实时透明 | 结果导向 |
| ** 多 Agent ** | 完整父子编排 + 超时 + trace 传播 | 单 Agent | 单 Agent |
| ** 扩展方式 ** | Protocol 接口 + 声明式定位 | settings.json + MCP + CLAUDE.md | AGENTS.md |
| ** 默认安全立场 ** | 故障关闭 | 逐次确认 | 全部隔离 |

## 小结：五条可以直接拿走的经验

不管你用不用 DeerFlow，这个项目的 Harness 设计有五条经验值得你记住：

**第一，中间件链是组织 Harness 组件的好方式。** 多个组件需要协作时，把它们组织成有序管道，比各自为政通过 API 互调要好——顺序明确、状态共享、扩展简单。

**第二，错误处理的第一原则是"别让 Agent 停下来"。** 在长时间任务里，崩溃的代价远高于降级的代价。把异常转成带指导的错误消息，让 Agent 自己决定怎么恢复。

**第三，约束层要分层，且要有默认安全立场。** Guardrail 管工具调用，沙箱审计管 Bash 命令，并发限制管资源消耗。每一层各管各的，默认"拒绝"而不是"放行"。

**第四，反馈循环要考虑跨组件的边界效应。** 摘要中间件截断历史 → Todo 中间件检测丢失 → 注入补偿信息。如果这两个组件各自独立设计，谁也想不到对方的副作用。

**第五，可观测性的数据要能交叉分析。** Token 消耗、命令审计、分布式追踪——单看任何一条线都只能看到局部，通过 thread_id 或 trace_id 关联起来，才能看到完整的故事。

## 课后思考

DeerFlow 选择了中间件管道作为架构基石，Claude Code 选择了 hooks 机制，Codex CLI 选择了沙箱隔离。如果让你从零设计一个 Harness，你会选择哪种架构？为什么？欢迎在评论区分享你的思考。

## 下一讲预告

DeerFlow 选择了"14 个中间件 + 集中式三重防线"的重型方案。下一讲我们再拆一个走轻量路线的项目——LangChain 官方的 DeepAgents。同样是中间件管道，但设计哲学截然不同。

_这是 Harness Engineering 系列的第六讲。上一讲：__[《Harness Engineering 05｜从零搭建生产级 Agent Harness：分步实战指南》](https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg==&mid=2651039677&idx=1&sn=605a3d225828b81a3c398ad28d9d5239&scene=21#wechat_redirect)__，下一讲：《Harness Engineering 07｜拆解 LangChain DeepAgents 的 Harness 架构》。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039683&idx=1&sn=8cc53d7ff9eed7fdb7513ed75dbd9249&chksm=81201356b6579a405c9ce139fa29ffcbe4ad8d1e994d828fc80f6f4e19316da9c0c97e86e376
