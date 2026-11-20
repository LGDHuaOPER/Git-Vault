---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039704&idx=1&sn=2fdf240cf781dd885157ce26d2f6ec4d&chksm=8120134db6579a5bfa1a4fa0a29a6a9985ed9b7bab10daac26117a2dc377d9b29b8c652f98fc"
title: "Harness Engineering 09 | 拆解 Suna 的 Harness 架构"
account: "ArchSynapse AI"
published_at: "2026-04-08 20:00:00"
saved_at: "2026-11-15 13:35:19"
sync_id: "art_9d228a8eb55a456a8087bd82046006c8"
parse_status: "ok"
---

# Harness Engineering 09 | 拆解 Suna 的 Harness 架构

# 隔断红尘三十里，白云红叶共悠悠

> 前面拆的项目，要么是重型中间件管道，要么是分布式安全层。这一讲拆一个走极简路线的——整个 Agent 引擎只有约 1,000 行 Python，9 个工具，一个 XML 解析器。但每个 Agent 独占一个完整的 Linux 桌面沙箱。当 Harness 的"大脑"极简、"身体"极重时，设计会呈现一种有趣的张力。

## 开篇

回顾一下前几篇拆过的项目：

- DeerFlow：14 个中间件管道，Agent 在 Python 进程中运行
- DeepAgents：11 个中间件管道，Agent 是一个 LangGraph 图
- OpenClaw：Gateway + 分布式安全层，Agent 跑在本地 Node 进程中

它们有一个共同点：**Agent 引擎本身很重。** 中间件管道、多层钩子、插件系统——引擎的复杂度跟运行环境的复杂度大致匹配。

今天要拆的 Suna v1 打破了这个对称。

Suna v1 的 Agent 引擎叫 **AgentPress**，总共约 1,000 行 Python。没有中间件管道，没有钩子系统，没有插件架构。就是一个直接的 LLM 调用循环 + XML 工具解析器 + 工具注册表。

但它给每个 Agent 分配的运行环境是一个**完整的 Linux 桌面沙箱**——预装了 Chromium、VNC、supervisord，暴露了 6 个端口，支持浏览器自动化、文件操作、Shell 执行、Web 部署。

**引擎极简，环境极重。** 这种不对称的设计背后有一个清晰的哲学：**把复杂度放在"给 Agent 能力"上，而不是放在"约束 Agent 行为"上。** Suna v1 的 Harness 不是靠精密的安全管线来控制 Agent——而是靠沙箱隔离来确保"即使出问题，影响范围也有限"。

这一讲，我用五大组件框架来拆解 Suna v1，但你会看到——当引擎足够简单时，Harness 的重心会发生根本性的转移。

## 项目全貌：一个极简引擎 + 重型沙箱的组合

Suna v1 的架构非常直接——一个 Python 单体应用 + Next.js 前端：

```
┌─────────────────────────────────────────────┐
│  前端（frontend/）                            │
│  Next.js / React / TypeScript               │
└──────────────┬──────────────────────────────┘
               │ SSE / REST
┌──────────────▼──────────────────────────────┐
│  后端（backend/）                             │
│  FastAPI 单体                                │
│  ├── agent/        Agent 循环 + 9 个工具      │
│  ├── agentpress/   Agent 引擎（~1,000 行）    │
│  ├── sandbox/      Daytona 沙箱管理          │
│  └── services/     LiteLLM / Redis / Supabase│
└──────────────┬──────────────────────────────┘
               │ Daytona SDK
┌──────────────▼──────────────────────────────┐
│  沙箱（每个项目一个）                          │
│  Linux 桌面容器                               │
│  Chromium + VNC + supervisord                │
│  6 个暴露端口                                 │
│  资源限制：2 CPU / 4GB RAM / 5GB 磁盘         │
└─────────────────────────────────────────────┘
```

核心技术栈：

- 后端：Python，FastAPI
- Agent 引擎：自研 AgentPress（约 1,000 行 Python，不依赖任何 Agent 框架）
- LLM 路由：LiteLLM（多提供商统一接口）
- 数据库：Supabase（PostgreSQL）存储对话、项目、计费
- 协调：Redis（Agent 运行状态、停止信号、跨实例通信）
- 沙箱：Daytona SDK（托管容器服务）
- 工具调用：XML 格式（不用原生 function calling）
- 默认模型：  `anthropic/claude-3-7-sonnet-latest`

跟前面几个项目的定位对比：

| 项目 | Agent 引擎复杂度 | 运行环境重量 |
| --- | --- | --- |
| DeerFlow | 重（14 中间件 + LangGraph） | 轻（Python 进程） |
| DeepAgents | 中（11 中间件 + LangGraph） | 轻（LangGraph 图） |
| OpenClaw | 重（Gateway + 分布式安全层） | 中（Node 进程） |
| Claude Code | 重（钩子 + 权限 + MCP） | 轻（终端进程） |
| ** Suna v1 ** | ** 轻（~1,000 行 AgentPress） ** | ** 重（Linux 桌面沙箱） ** |

这个不对称性是理解 Suna v1 的 Harness 设计的关键。

## AgentPress：一个没有框架依赖的 Agent 引擎

在拆五大组件之前，先花一分钟看看 AgentPress 的核心结构。它只有 5 个文件：

| 文件 | 职责 | 核心类/函数 |
| --- | --- | --- |
|  `tool.py`  | 工具基类 + schema 装饰器 |  `@xml_schema()`  、  `ToolResult`  |
|  `tool_registry.py`  | 工具注册表（单例） |  `ToolRegistry`  |
|  `thread_manager.py`  | 对话管理 + LLM 编排 |  `ThreadManager.run_thread()`  |
|  `response_processor.py`  | 流式响应解析 + 工具执行 |  `ResponseProcessor`  |
|  `context_manager.py`  | Token 计数 + 自动摘要 |  `ContextManager`  |

**没有中间件、没有钩子、没有插件接口。** 对话管理直接调用 LiteLLM，响应处理器直接用正则提取 XML 工具调用，工具注册表就是一个名称到实例的字典。

这是我在所有项目里见过的**最短的 Agent 引擎**。DeerFlow 的中间件管道代码量是它的十倍以上，OpenHarness 的 11,700 行也是它的十倍。

但"短"不等于"弱"。AgentPress 做了几个关键的设计选择，让它在极简的代码量下依然可用。

### XML-Only 工具调用

Suna v1 **不使用原生 function calling**（ `native_tool_calling=False` ）。所有工具调用都走 XML 格式：

```
<execute-command>ls -la /workspace</execute-command>

<create-file file_path="/workspace/hello.py">
print("hello world")
</create-file>
```

响应处理器用正则从流式 LLM 输出中提取这些 XML 标签，然后路由到对应的工具执行。

为什么选 XML 而不是原生 function calling？

**因为 XML 工具调用对 LLM 提供商没有要求。** 原生 function calling 需要提供商支持特定的 API 格式（Anthropic 的 tool_use、OpenAI 的 function_call）。XML 调用只需要模型能输出结构化文本——任何 LLM 都可以。通过 LiteLLM 路由到 200+ 模型时，XML 是最安全的公共接口。

### 每轮一个工具调用

 `max_xml_tool_calls=1`  是一个刻意的设计选择：每轮 LLM 输出最多解析和执行一个工具调用。

代价是速度——Agent 需要更多轮次才能完成任务。好处是**可控性**——Agent 必须观察每次工具调用的结果后，再决定下一步。不会出现"一口气调了五个工具，前三个的结果影响了后两个应该怎么调，但已经来不及了"的情况。

这跟 OpenHarness 的"单个顺序、多个并发"和 Hermes Agent 的"路径感知并行"形成了鲜明对比。Suna v1 选择了最保守的策略：**永远一次一个，永远等结果。**

## 组件一：约束层——沙箱即约束

Suna v1 的约束层跟前面所有项目都不一样。它**没有专门的约束层代码**——没有 Guardrail Provider，没有工具黑名单，没有命令审计中间件。

它的约束来自两个地方：**沙箱隔离**和**计费系统**。

### Daytona 沙箱隔离

每个项目（Project）在 Supabase 中关联一个 Daytona 沙箱。沙箱配置：

| 参数 | 值 |
| --- | --- |
| 基础镜像 |  `adamcohenhillel/kortix-suna:0.0.20`  |
| CPU | 2 核 |
| 内存 | 4 GB |
| 磁盘 | 5 GB |
| 暴露端口 | 6080（noVNC）、5900/5901（VNC）、9222（Chrome DevTools）、8080（HTTP）、8002（浏览器 API） |
| 内部服务 | supervisord 管理 Chromium 持久会话 + 浏览器自动化 API |

Agent 的所有文件操作都限制在  `/workspace`  目录下（ `clean_path()`  工具函数做路径规范化）。Shell 命令在沙箱内执行，60 秒超时。

**约束哲学：不是审查每条命令，而是限制影响范围。** Agent 可以在沙箱里执行任何命令——包括  `rm -rf /workspace` ——但影响范围被物理隔离在 2 CPU / 4GB RAM / 5GB 磁盘的容器内。

这跟 DeerFlow 的"每条命令过审计"和 OpenClaw 的"六道防线"形成了鲜明对比。Suna v1 的立场是：**沙箱本身就是最好的约束。** 与其花大量精力审查 Agent 的每个操作，不如确保即使最坏的情况发生，损失也是可控的。

### 计费作为约束

 `utils/billing.py`  在每次 Agent 启动和每轮迭代时检查订阅配额：

| 层级 | 每月时长 |
| --- | --- |
| Free | 10 分钟 |
| Base | 300 分钟 |
| Extra | 2,400 分钟 |

超出配额，Agent 直接拒绝启动。这是一个**经济约束**——不是从安全角度限制 Agent 能做什么，而是从成本角度限制 Agent 能跑多久。

### 控制流工具

 `MessageTool`  提供了两个控制流工具：

-  `<ask>...</ask>`  ：暂停执行，等待用户输入
-  `<complete>...</complete>`  ：标记任务完成，终止 Agent 运行

当响应处理器检测到这两个标签时，循环退出。这是 Agent 主动终止的唯一机制——没有外部的死循环检测，Agent 自己决定什么时候停。

### 约束层对比

|  | Suna v1 | DeerFlow | OpenClaw | Claude Code |
| --- | --- | --- | --- | --- |
| 核心思路 | 沙箱隔离 + 经济约束 | 集中式三重防线 | 六道分布式防线 | 权限白名单 + 确认 |
| 命令审计 | 无 | 沙箱审计中间件 | 平台命令白名单 | 逐次确认 |
| 工具控制 | 无黑名单/白名单 | Protocol Guardrail | 多层工具策略 | 权限模式 |
| 资源限制 | 2CPU/4GB/5GB 硬限 | 无 | 无 | 无 |
| 终止机制 | Agent 主动（ask/complete） | 死循环检测 + 强制停止 | 模型故障转移 | hooks |

## 组件二：验证层——LiteLLM 重试 + Pydantic 工具验证

### LLM 调用重试

 `services/llm.py`  包装了 LiteLLM 的调用，加入了重试逻辑。LiteLLM 本身支持多提供商路由——当 Anthropic 限速时可以切换到 OpenAI 或其他提供商。

### 工具输入验证

每个工具通过  `@xml_schema()`  装饰器定义输入 schema。ResponseProcessor 在解析 XML 后，用装饰器定义的参数规则验证输入。

工具执行的返回值统一为  `ToolResult`  数据类：

```
@dataclass
class ToolResult:
    success: bool
    output: str
```

所有工具调用都 catch 异常，失败时返回  `fail_response()`  而非崩溃。LLM 收到错误消息后可以调整策略。

### 自动停止条件

Agent 循环有一个隐式的验证逻辑：**如果最后一条消息来自 assistant（而不是 user 或 tool_result），循环自动退出。** 这防止了 Agent 在没有新输入的情况下无限自言自语。

## 组件三：反馈循环——150 轮硬上限 + 自动摘要

Suna v1 的反馈循环是所有项目里最简单的。

### 迭代硬上限

 `max_iterations=150` 。没有渐进式警告，没有预算压力注入，没有死循环检测。到了 150 轮就停。

跟其他项目的终止机制对比：

|  | Suna v1 | DeerFlow | Hermes Agent | OpenHarness |
| --- | --- | --- | --- | --- |
| 机制 | 硬上限（150） | 滑动窗口 + MD5 哈希 | 预算制（90）+ 70%/90% 警告 | 硬上限（200） |
| 渐进提醒 | 无 | 警告 → 强制停止 | 70% 注意 → 90% 紧急 | 无 |
| 检测方式 | 计数器 | 行为重复检测 | 意图分类 | 计数器 |

### 上下文窗口管理

 `context_manager.py`  是 Suna v1 反馈循环中唯一有设计深度的部分。

三个关键参数：

| 参数 | 值 | 说明 |
| --- | --- | --- |
|  `DEFAULT_TOKEN_THRESHOLD`  | 120,000 | 触发摘要的 token 阈值 |
|  `SUMMARY_TARGET_TOKENS`  | 10,000 | 摘要目标长度 |
|  `RESERVE_TOKENS`  | 5,000 | 为新消息预留的空间 |

当对话的 token 总量接近 120,000 时，ContextManager 用 LLM 生成一份历史摘要（目标 10,000 token），替换掉早期消息。这跟 DeerFlow 的  `SummarizationMiddleware`  和 DeepAgents 的自动摘要是同一个思路，但实现更直接——没有微压缩、没有溢出兜底、没有跨组件补偿。

### 浏览器状态注入

这是 Suna v1 反馈循环中最独特的设计。

每轮迭代前，系统会获取沙箱中浏览器的最新状态—— **截图（base64）+ DOM 状态**——作为临时的多模态消息注入到对话中。

```
每轮迭代：
  1. 获取浏览器截图 + DOM → 注入为临时消息
  2. 调用 LLM（看到截图，理解当前浏览器状态）
  3. LLM 决定下一步操作（点击、输入、导航等）
  4. 执行工具
  5. 回到步骤 1
```

**关键词是"临时"。** 浏览器状态消息不持久化到对话历史中——它只存在于当前轮次的 LLM 调用中。下一轮会注入新的截图。这避免了截图累积导致的上下文窗口爆炸。

这是一种**视觉反馈循环**：Agent 通过"看"浏览器截图来了解操作的效果，然后决定下一步。跟 DeerFlow 的工具结果文本反馈不同，Suna v1 的浏览器操作反馈是**视觉的、多模态的**。

## 组件四：状态持久化——Supabase 云端 + Redis 协调

### 所有状态在 Supabase

Suna v1 的状态持久化策略非常直接：**所有状态都在 Supabase（PostgreSQL）中。**

| 表 | 存储内容 |
| --- | --- |
| threads | 对话线程 |
| messages | 所有消息（用户、助手、工具结果、浏览器状态、状态通知） |
| projects | 项目（关联沙箱 ID、VNC URL、网站 URL） |
| agent_runs | Agent 运行记录（状态、时间戳） |
| accounts / billing | 用户账户和计费 |

没有本地 SQLite，没有文件系统记忆，没有 MEMORY.md。Agent 的全部记忆就是 Supabase 中的消息历史。

这意味着 **Suna v1 的后端本身是无状态的**（除了一个  `active_agent_runs`  内存字典用于缓存当前运行的 Agent 的流式输出）。任何一个后端实例都可以处理任何请求，只要它能连上同一个 Supabase 和 Redis。

### Redis 作为协调层

Redis 在 Suna v1 中扮演两个角色：

**第一，Agent 运行的停止信号。** 当用户或系统要停止一个正在运行的 Agent 时，向 Redis 的特定频道发送  `STOP`  消息。Agent 循环在每个 chunk 之间检查 Redis pubsub，收到  `STOP`  就退出。

**第二，跨实例协调。** 因为后端是无状态的，多个实例可能同时运行。Redis 确保同一个项目只有一个 Agent 运行——新的运行启动前，会先通过 Redis 停止旧的运行。

### 对比：不同项目的持久化策略

|  | Suna v1 | DeerFlow | OpenClaw | Claude Code |
| --- | --- | --- | --- | --- |
| 对话历史 | Supabase（云端 PG） | ThreadState + Checkpointer | Markdown + SQLite + LanceDB | JSON 快照 |
| 长期记忆 | 无（只有消息历史） | 时间分层 JSON | AGENTS.md（文本） | MEMORY.md + 类型分类 |
| 文件状态 | 沙箱内（Daytona 管理） | 无独立文件状态 | 人类可读文本 | Git 历史 |
| 协调层 | Redis pubsub | 无（单进程） | 无 | 无 |
| 后端状态 | 无状态 | 有状态（进程内） | 有状态（进程内） | 有状态（进程内） |

Suna v1 的无状态后端 + 云端持久化是一个跟其他所有项目都不同的选择。好处是水平扩展简单——加后端实例就行。代价是所有状态操作都有网络延迟。

## 组件五：可观测性——SSE 流 + Token 追踪

### SSE 实时流

Agent 运行的整个过程通过 **Server-Sent Events** 实时推送到前端。客户端连接  `GET /api/agent-run/{id}/stream` ，后端先发送所有缓冲的响应，然后每 100ms 轮询新的输出。

这是 Suna v1 可观测性的主要通道。用户可以实时看到 Agent 的思考过程、工具调用和执行结果。

### Token 使用追踪

响应处理器通过 LiteLLM 的  `completion_cost`  和  `token_counter`  追踪每次 LLM 调用的 token 消耗和成本。这些数据用于计费系统。

### Agent 运行状态

每个 Agent 运行在 Supabase 中有完整的生命周期记录：

```
创建（status=running） → 完成（completed）/ 错误（error）/ 停止（stopped）
```

包含启动时间、结束时间、错误信息等。

### Langfuse 集成：生产级 Agent 可观测性

除了上面的轻量级追踪，Suna 还集成了 **Langfuse**——一个开源的 LLM 可观测性平台——作为更深层次的 Agent 执行追踪方案。

**集成方式：直接使用 Langfuse Python SDK**，而不是通过 LiteLLM 的 Langfuse 回调。具体来说，Suna 在响应处理器（ `response_processor.py` ）中引入了  `langfuse.client`  的  `StatefulTraceClient` ，对 Agent 执行的全流程进行追踪。

这意味着 Suna 对追踪粒度有**完全的控制权**——可以精确决定在哪里开始一个 trace、在哪里切分 span，而不是依赖框架层的自动埋点。

Langfuse 在 Suna 中追踪的内容：

| 追踪维度 | 说明 |
| --- | --- |
| Traces | 完整的 Agent 执行流程（从  `run_agent_background()`  启动到结束） |
| Spans | Agent 逻辑中的每个步骤——LLM 调用、工具执行、决策点 |
| Token 用量 | 每次 LLM 调用的输入/输出 token 数 |
| 延迟指标 | 每个步骤的耗时 |
| 成本追踪 | 按用户/账户维度的 LLM 调用成本 |

配置通过标准的环境变量：

```
LANGFUSE_PUBLIC_KEY=pk-lf-...
LANGFUSE_SECRET_KEY=sk-lf-...
LANGFUSE_HOST=https://us.cloud.langfuse.com  # 可选，用于自托管或指定数据区域
```

**一个值得注意的运维细节：** Suna 项目中有一个 issue（#710）专门讨论"为 Langfuse 添加定时任务清理旧记录"——这说明 Langfuse 在实际运行中会积累大量的可观测性数据，需要考虑数据保留策略。这是从"集成 Langfuse"到"在生产中运维 Langfuse"时容易忽略的问题。

**Langfuse 与前面三层可观测性的关系：** SSE 流是面向用户的实时反馈，Token 追踪是面向计费系统的成本数据，Agent 运行状态是面向运维的生命周期记录。而 Langfuse 补充的是**面向开发者的深度调试能力**——当你需要回溯一个 Agent 执行了哪些 LLM 调用、每次调用的 prompt 和 response 是什么、工具执行的时序关系如何时，Langfuse 的 trace 视图比翻 SSE 日志高效得多。

这让 Suna 的可观测性不再只是"轻量的过程透明"，而是具备了**生产级的追踪和调试能力**。尽管 Agent 引擎只有约 1,000 行，可观测性的深度并不打折扣。

## 两个值得关注的设计选择

### 选择一：浏览器即工具——HTTP API 而非嵌入式

Suna v1 的浏览器自动化不是在 Agent 进程中嵌入 Playwright 或 browser-use 库。而是沙箱内运行一个独立的**浏览器自动化 API 服务**（监听  `localhost:8002` ），Agent 通过 HTTP 请求控制浏览器。

 `SandboxBrowserTool`  提供了 14+ 个浏览器操作：

| 工具标签 | 操作 |
| --- | --- |
|  `browser-navigate-to`  | 导航到 URL |
|  `browser-click-element`  | 点击元素 |
|  `browser-input-text`  | 输入文本 |
|  `browser-send-keys`  | 发送键盘事件 |
|  `browser-scroll-*`  | 滚动操作 |
| …… | …… |

这种"浏览器即服务"的设计有几个好处：

- 进程隔离 ：浏览器崩溃不会拖垮 Agent 进程
- 状态独立 ：浏览器会话在 supervisord 下持久运行，Agent 重启不丢浏览器状态
- 可视化调试 ：通过 VNC（端口 6080）可以直接看到浏览器画面

### 选择二：无框架依赖

Suna v1 的 Agent 引擎**不依赖任何外部 Agent 框架**。没有 LangChain，没有 CrewAI，没有 AutoGen，没有 LangGraph。

AgentPress 是约 1,000 行的自研 Python 代码，直接调用 LiteLLM 做 LLM 交互，自己实现 XML 解析、工具调度和对话管理。

这跟 DeerFlow 和 DeepAgents（都依赖 LangGraph）形成了鲜明对比。好处是**零框架耦合**——不受上游框架的 API 变更、设计理念变化或性能问题影响。代价是放弃了框架提供的现成能力（检查点、流式图执行、子图编排等），所有功能都需要自己实现。

从 Harness 的角度看，无框架依赖意味着**Harness 的每一行代码都是可审计的**。你不需要读 LangGraph 的源码才能理解 Suna v1 的 Agent 循环是怎么工作的。

## 全景对比

| 维度 | Suna v1 | OpenClaw | DeepAgents | DeerFlow | Claude Code |
| --- | --- | --- | --- | --- | --- |
| ** 定位 ** | 带桌面沙箱的 Web Agent | 跨平台个人助理 | 可嵌入 SDK | Agent 运行环境 | 终端编码 Agent |
| ** 引擎复杂度 ** | ~1,000 行（AgentPress） | 大型（Gateway + 安全层） | 中等（11 中间件） | 重型（14 中间件） | 重型（钩子 + 权限） |
| ** 框架依赖 ** | 无（自研） | 无 | LangGraph | LangGraph | 闭源自研 |
| ** 约束层 ** | 沙箱隔离 + 计费限制 | 六道分布式防线 | 分散式，功能默认关闭 | 集中式三重防线 | 权限白名单 + 确认 |
| ** 工具调用 ** | XML 格式（单工具/轮） | 原生 function calling | 原生 function calling | 原生 function calling | 原生 function calling |
| ** 验证层 ** | LiteLLM 重试 + ToolResult | 40+ Zod Schema + 沙箱验证 | 路径/名称校验 | 20 Pydantic + 历史修复 | 本地即时验证 |
| ** 反馈循环 ** | 150 轮硬上限 + 自动摘要 | 模型故障转移 + 树形会话 | 自动摘要 + Ralph Mode | 死循环检测 + Todo 补偿 | hooks + 压缩回顾 |
| ** 状态持久化 ** | Supabase（全云端） | Markdown + SQLite | 三后端 + 复合路由 | ThreadState + Checkpointer | CLAUDE.md + Memory |
| ** 后端模型 ** | 无状态 + Redis 协调 | 有状态 | 有状态 | 有状态 | 有状态 |
| ** 沙箱 ** | Daytona（强制，每项目一个） | Docker（可选） | 无 | 可选 | srt（可选） |
| ** 浏览器能力 ** | 内置（HTTP API + VNC） | 无内置 | 无 | 无 | 无内置 |
| ** 多 Agent ** | 单 Agent | 动态子 Agent + 树形会话 | 同步 + 异步子 Agent | 完整父子编排 | Coordinator/Worker |

## 小结：三条可以直接拿走的经验

**第一，沙箱隔离可以替代大部分约束层代码。** Suna v1 没有命令审计、没有工具黑名单、没有 Guardrail Provider——但它的安全性并不差，因为每个 Agent 被物理隔离在资源受限的容器中。如果你的 Agent 运行在强隔离的沙箱里，与其花大量精力审查每条命令，不如把精力放在确保沙箱本身不可逃逸上。

**第二，XML 工具调用是跨模型兼容的最安全选择。** 原生 function calling 依赖提供商的 API 支持。XML 调用只要求模型能输出结构化文本——几乎所有 LLM 都可以。如果你的系统需要支持多个 LLM 提供商，XML 是最稳妥的公共接口。

**第三，Agent 引擎可以非常简单。** AgentPress 用约 1,000 行 Python 实现了一个可用的 Agent 引擎——对话管理、工具调用、上下文压缩。不需要中间件管道，不需要钩子系统，不需要插件架构。如果你只需要一个能调用工具的 Agent 循环，一个  `for`  循环 + 一个 XML 解析器 + 一个工具注册表就够了。当然，这意味着放弃了中间件和钩子带来的可扩展性——但对于 MVP 阶段来说，简单就是最大的优势。

## 课后思考

Suna v1 用"极简引擎 + 重型沙箱"的组合，把 Harness 的复杂度从"约束 Agent 行为"转移到了"限制 Agent 影响范围"。DeerFlow 和 OpenClaw 则把大量复杂度放在精密的约束管线上。这两种策略分别适合什么场景？如果 Agent 操作的是生产数据库而不是沙箱内的文件系统，"沙箱即约束"的策略还够用吗？欢迎在评论区分享。

## 下一讲预告

前面拆的都是"各有侧重的产品级实现"。下一讲我们换一个完全不同的视角——拆一个 11,700 行 Python 的 Harness 逆向工程项目：OpenHarness。当"Harness"这个概念被人用最小代码量重新实现一遍，你会看到它的骨架到底长什么样。

_这是 Harness Engineering 系列的第九篇。上一讲：__[《Harness Engineering 08 | 拆解 OpenClaw 的 Harness 架构》](https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg==&mid=2651039699&idx=1&sn=9ac38cf5da3369df3fea0e478a56b7e0&scene=21#wechat_redirect)__，下一讲：《_Harness Engineering 10 | 拆解 OpenHarness：一个 11,700 行的 Harness 教科书_》。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039704&idx=1&sn=2fdf240cf781dd885157ce26d2f6ec4d&chksm=8120134db6579a5bfa1a4fa0a29a6a9985ed9b7bab10daac26117a2dc377d9b29b8c652f98fc
