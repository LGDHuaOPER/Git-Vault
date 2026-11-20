---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039688&idx=1&sn=49eddccb6e528121e65cca3f6cf3f925&chksm=8120135db6579a4b3b492d76f86face2988ae3107912ee7e1cf9b8898bf3a2b25118fcca52de"
title: "Harness Engineering 07｜拆解 LangChain DeepAgents 的 Harness 架构"
account: "ArchSynapse AI"
published_at: "2026-04-06 20:00:00"
saved_at: "2026-11-15 13:34:34"
sync_id: "art_eac0cb6f2175449e9c1ec85196fbf57f"
parse_status: "ok"
---

# Harness Engineering 07｜拆解 LangChain DeepAgents 的 Harness 架构

# 朝来入庭树，孤客最先闻

> 上一讲拆了字节跳动 DeerFlow 2.0，这一讲我们再拆一个——LangChain 官方出品的 DeepAgents。同样是中间件管道，但设计哲学截然不同。

## 开篇

上一讲拆 DeerFlow 2.0 的时候，我提到了一个观点：中间件链是组织 Harness 组件的好方式。DeerFlow 用 14 个有序中间件管道实现了完整的五大组件。

今天要拆的 DeepAgents，也是中间件管道架构——但它走出了一条很不一样的路。

DeepAgents 是 LangChain 官方今年开源的 Agent 运行框架。它的诞生动机非常直白：**研究 Claude Code 为什么好用，然后把这种好用复制到一个开源的、模型无关的框架里。** 官方文档里原话是"an effort to understand what made Claude Code general-purpose and extend that approach further"。

它的核心论点是：一个真正通用的 Agent 需要四根柱子—— **规划工具、子 Agent、文件系统访问、详尽的提示词**。DeepAgents 把这四根柱子做成了开箱即用的默认配置。

但让我真正感兴趣的不是这四根柱子，而是它围绕这四根柱子搭的那层 Harness。特别是，它在几个关键问题上做出了和 DeerFlow 截然不同的设计选择。

这一讲，我就把 DeepAgents 的 Harness 按五大组件框架拆开，重点对比它和 DeerFlow 的设计差异。

## 项目全貌：一个"受 Claude Code 启发"的框架

先花一分钟了解背景。

DeepAgents 是一个 **monorepo**，核心包在  `libs/`  下：

```
libs/
├── deepagents/    # 核心 SDK（Python 包）
├── cli/           # 终端 Agent（类似 Claude Code）
├── acp/           # Agent Context Protocol 支持
├── evals/         # 评估套件
└── partners/      # 集成包
```

核心技术栈：

- Python，基于 LangChain / LangGraph
- 入口函数  `create_deep_agent()`  组合中间件栈，返回一个 LangGraph 的  `CompiledStateGraph`
- 默认模型  `claude-sonnet-4-6`  ，但支持 OpenAI、OpenRouter 等多种后端
- 支持本地文件系统、内存状态、远程 Store 三种后端

跟 DeerFlow 最大的区别在定位上。DeerFlow 是一个完整的"超级 Agent 运行环境"，前后端、沙箱、技能系统一应俱全。DeepAgents 更像一个**可嵌入的 SDK**——它给你一个配好中间件的 LangGraph 图，你可以把它嵌入自己的应用。

这个定位差异会贯穿后面所有的设计决策。

## 架构基石：同样是中间件管道，但更轻量

DeepAgents 的中间件栈由  `create_deep_agent()`  按固定顺序组合：

```
 1. TodoListMiddleware              — 规划工具（write_todos）
 2. SkillsMiddleware                — 技能渐进式披露
 3. FilesystemMiddleware            — 文件操作 + 命令执行 + 输出驱逐
 4. SubAgentMiddleware              — 同步子 Agent 编排
 5. SummarizationMiddleware         — 自动摘要 + 上下文压缩
 6. PatchToolCallsMiddleware        — 悬空工具调用修复
 7. AsyncSubAgentMiddleware         — 异步子 Agent 生命周期管理
 8. [用户自定义中间件]               — 插入点
 9. AnthropicPromptCachingMiddleware — Anthropic 模型缓存优化
10. MemoryMiddleware                — AGENTS.md 注入系统提示词
11. HumanInTheLoopMiddleware        — 人工审批门控
```

11 个中间件，比 DeerFlow 的 14 个少了 3 个。但更关键的区别不在数量，在于**设计重心不同**。

DeerFlow 的 14 个中间件里，有 3 个专门做安全（Guardrail、SandboxAudit、SubagentLimit）、2 个做状态管理（ThreadData、Sandbox）。安全和状态占了三分之一。

DeepAgents 的 11 个中间件里，安全相关的只有  `HumanInTheLoopMiddleware`  一个。其余的重心放在**功能交付**上——文件系统、子 Agent、技能系统、摘要压缩。

这不是说 DeepAgents 不关心安全。它只是把安全放在了不同的位置——后面我会详细拆。

每个中间件同样可以在多个生命周期点介入： `before_agent` 、 `wrap_model_call` 、 `wrap_tool_call` 、 `modify_request` 。跟 DeerFlow 的四个钩子基本对称。

## 组件一：约束层——分散式防线

跟 DeerFlow 的"三重防线"集中设计不同，DeepAgents 的约束层是**分散在各个中间件内部**的。没有一个统一的 Guardrail 系统，但每个可能造成风险的操作点都有各自的约束。

### Shell 执行：默认关闭

这是 DeepAgents 最重要的安全决策： ** `execute`  工具不是默认可用的。**

 `LocalShellBackend`  不是默认后端。只有当你显式配置了实现  `SandboxBackendProtocol`  的后端时， `execute`  工具才会出现在 Agent 的工具列表中。如果后端不支持，这个工具会被静默过滤掉——Agent 根本不知道它的存在。

这跟 DeerFlow 的思路不同。DeerFlow 默认提供 Shell 执行，然后用  `SandboxAuditMiddleware`  做命令级审计。DeepAgents 更激进：**没配置就没有，连审计的机会都不给。**

即使启用了 Shell 执行，也有硬约束：

| 约束项 | 默认值 | 说明 |
| --- | --- | --- |
|  `max_output_bytes`  | 100 KB | Shell 输出上限 |
|  `max_execute_timeout`  | 3600 秒 | 单命令最大超时 |
|  `timeout`  校验 |  `0 ≤ t ≤ max`  | 每条命令的超时参数校验 |

### 输出驱逐：不截断，而是"搬家"

 `FilesystemMiddleware`  在约束层有一个独特的设计：当工具输出超过  `tool_token_limit_before_evict` （默认 20,000 token）时，它不是简单地截断——而是**把完整内容写入一个虚拟文件**（ `/large_tool_results/<id>` ），在消息中只保留截断预览和文件路径。

```
[Output too large - full content saved to /large_tool_results/abc123.txt]
[Showing first 500 chars...]
...truncated preview...
[Use read_file to see the full content]
```

Agent 需要时可以用  `read_file`  读回完整内容。**信息不丢失，但上下文窗口得到保护。**

HumanMessage 同样有驱逐机制，阈值是 50,000 token。

这比 DeerFlow 的  `SummarizationMiddleware`  更精细。DeerFlow 是在上下文窗口整体接近上限时做摘要压缩，是一个全局操作。DeepAgents 是在每个工具调用的粒度上做输出管理，是一个局部操作。两者可以互补，不矛盾。

### 子 Agent 类型白名单

 `SubAgentMiddleware`  的  `task`  工具对子 Agent 类型做了严格校验。 `TaskToolSchema`  要求  `subagent_type`  必须是已注册的名称之一——Agent 不能凭空发明一个子 Agent 类型来执行。

这是一个经常被忽视的攻击面。如果 LLM 可以在  `task`  调用中指定任意的 Agent 名称和 system prompt，它本质上就获得了一个"自由编程"的能力——通过构造恶意 system prompt 来绕过父 Agent 的约束。DeepAgents 用白名单堵住了这个口。

### 人工审批门控

 `HumanInTheLoopMiddleware`  是最后一道防线。它接收一个  `interrupt_on`  参数——一个工具名列表。当 Agent 要调用列表中的工具时，执行会暂停，等待人工审批。

一个有意思的设计：**声明式子 Agent 默认继承父 Agent 的  `interrupt_on`  配置**，但编译好的（ `CompiledSubAgent` ）和异步的（ `AsyncSubAgent` ）子 Agent 不继承。

这是一个实用的信任边界设计。声明式子 Agent 是你在代码中定义的，它们的行为你大致能预期，所以继承父 Agent 的审批规则是合理的。但编译好的和异步的子 Agent 可能来自外部，它们应该有自己独立的安全配置。

### 约束层对比

|  | DeepAgents | DeerFlow 2.0 | Claude Code |
| --- | --- | --- | --- |
| 总体思路 | 分散式，各操作点自行约束 | 集中式，三重防线 | 权限白名单 + 实时确认 |
| Shell 执行 | 默认关闭，需显式启用 | 默认提供，审计管控 | 逐次确认 |
| 工具调用授权 | HITL 门控 + 子 Agent 白名单 | Protocol Guardrail | 权限白名单 |
| 输出控制 | 驱逐到文件 | 摘要压缩 | 上下文管理 |
| 默认安全立场 | 功能不可用（absent by default） | 故障关闭（fail closed） | 逐次确认（ask first） |

四种安全哲学又多了一种。DeerFlow 说"过一道检查站"，Claude Code 说"每次问一下"，Codex 说"关在笼子里"，DeepAgents 说 **"没开门就没有门"** 。

## 组件二：验证层——跟 DeerFlow 同源的设计

DeepAgents 的验证层和 DeerFlow 有很多相似之处，这不意外——它们都基于 LangGraph，面临同样的问题。

### 悬空工具调用修复

 `PatchToolCallsMiddleware`  跟 DeerFlow 的  `DanglingToolCallMiddleware`  解决同一个问题：用户中断操作后，对话历史中出现没有对应 ToolMessage 的 tool_calls。

DeepAgents 的修复方式是为每个悬空调用注入一条  `status="cancelled"`  的合成 ToolMessage。模型看到的永远是结构完整的对话历史。

### 路径验证

所有文件系统操作在到达后端之前，都要过  `validate_path()`  校验。这是一道在工具层面的输入验证，防止路径遍历等攻击。

### 技能名称验证

技能系统对名称做了严格的正则校验：1-64 字符，小写字母数字加连字符，不允许前后缀连字符，不允许连续  `--` 。名称还必须与其父目录名匹配。

### Store 命名空间验证

 `StoreBackend._validate_namespace`  防止通配符和不安全字符进入命名空间路径。

### 文件写入保护

 `write()`  操作在目标路径已存在时会直接报错，不做静默覆盖。这防止了 Agent 意外覆盖重要文件。

这些验证不像 DeerFlow 那样有 20 个 Pydantic 配置模块做启动时校验，但在运行时的每个关键操作点都设了卡。思路是一样的：**能拦住的错误，越早拦住越好。**

## 组件三：反馈循环——三个层次的适应机制

### 第一层：自动摘要 + 溢出兜底

 `SummarizationMiddleware`  监控 token 使用量，当接近阈值时自动触发对话压缩。

这里有一个值得注意的**兜底设计**：如果预测没准，Agent 真的触发了  `ContextOverflowError` ，中间件会**立即执行紧急摘要并重试**，而不是直接崩溃。

```
正常路径：token 接近阈值 → 触发摘要 → 压缩后继续
异常路径：预测失败 → ContextOverflowError → 紧急摘要 → 重试
```

同时，摘要事件被持久化到  `/conversation_history/{thread_id}.md` 。这意味着你可以从摘要 + 最近消息重建完整的对话脉络。

另外， `SummarizationToolMiddleware`  还暴露了一个  `compact_conversation`  工具，允许 Agent **主动触发**摘要——但有门槛，需要达到自动摘要阈值的约 50%。这防止了 Agent 过于频繁地压缩上下文。

### 第二层：Todo 任务追踪

 `TodoListMiddleware`  提供  `write_todos`  工具，给 Agent 一个持久化的任务清单。这是一个简单但有效的反馈机制——Agent 可以在任务清单中记录进度、标记完成、发现遗漏。

跟 DeerFlow 的  `TodoMiddleware`  对比，DeepAgents 的版本更简单：**没有上下文丢失检测。** DeerFlow 会在摘要截断后检测  `write_todos`  调用是否丢失，并注入补偿信息。DeepAgents 没有这个机制——它的摘要中间件（第 5 位）和 Todo 中间件（第 1 位）之间没有这种跨组件协作。

这是一个设计取舍。DeerFlow 选择了更精密的跨组件协作，代价是中间件顺序更脆弱、耦合更强。DeepAgents 选择了更简单的独立设计，代价是在极端情况下 Agent 可能会忘记自己的任务清单。

### 第三层：Ralph Mode——上下文窗口之外的反馈循环

这是 DeepAgents 里最让我眼前一亮的设计。

在  `examples/ralph_mode/`  目录下，有一个看似简单的 bash 脚本：

```
while :; do cat PROMPT.md | agent; done
```

每次迭代，Agent 从  `PROMPT.md`  读取指令，执行任务，输出结果。然后上下文被清空，下一次迭代重新开始。

**状态通过文件系统和 git 传递，而不是通过对话历史。**

这是一种**外部反馈循环**：每次迭代都是无状态的，但文件系统提供了跨迭代的连续性。Agent 可以读上一轮留下的文件，继续未完成的工作，提交 git commit——然后干净地退出，让下一轮带着全新的上下文窗口继续。

这种模式彻底绕开了上下文窗口的限制。DeerFlow 用摘要压缩来延长上下文的寿命，DeepAgents 的 Ralph Mode 说：**上下文用完就扔，用文件系统做记忆。**

这不是一个通用方案——它要求任务可以被自然地切分成独立的迭代。但对于很多实际场景（代码审查、日常维护、持续监控），这种模式出奇地好用。

## 组件四：状态持久化——三后端 + 复合路由

DeepAgents 的状态持久化设计得非常灵活，核心是一个 **Backend Protocol** 和三种实现。

### 三种后端

| 后端 | 持久性 | 适用场景 |
| --- | --- | --- |
|  `StateBackend`  | 进程内，线程生命周期 | 开发调试、快速原型 |
|  `FilesystemBackend`  | 磁盘，跨重启 | 本地开发、真实文件操作 |
|  `StoreBackend`  | 跨线程，通过 LangGraph BaseStore | 生产环境、多 Agent 多用户 |

跟 DeerFlow 的三后端 Checkpointer（InMemory / SQLite / PostgreSQL）对比，思路类似但抽象层次不同。DeerFlow 的 Checkpointer 是对 LangGraph 检查点机制的适配，专注于"运行间状态恢复"。DeepAgents 的 Backend 是对**整个文件系统操作**的抽象——不只是检查点，而是 Agent 所有的文件读写、目录操作都经过这个接口。

### 复合后端：混合策略

这是 DeepAgents 持久化设计里最精巧的部分。

 `CompositeBackend`  可以按路径前缀把操作路由到不同的后端：

```
CompositeBackend(
    default=StateBackend(),           # 默认：进程内临时存储
    routes={"/memories/": StoreBackend()}  # /memories/ 路径：持久化存储
)
```

这意味着你可以让 Agent 的临时文件用快速的进程内存储，而记忆文件用持久的远程存储—— **同一个 Agent，不同路径，不同持久化策略**。

这种设计在 DeerFlow 和 Claude Code 中都没有出现。DeerFlow 是统一的 ThreadState + Checkpointer + Memory 三层分离。Claude Code 是 CLAUDE.md + Memory + 进度文件各自独立。DeepAgents 把"文件系统"作为统一的抽象层，然后用路由策略来实现差异化持久化。

### State-as-Filesystem 抽象

 `StateBackend`  有一个很有意思的实现细节：它让 LangGraph 的 State 看起来像一个文件系统。文件就是 State 的 channel，目录结构就是 channel 的命名层级。

这意味着同一套中间件代码——文件读写、目录遍历、grep 搜索——可以无缝工作在进程内状态、本地磁盘或远程 Store 上。**后端可以换，上层代码不用改。**

### 记忆系统对比

DeepAgents 的记忆系统比 DeerFlow 简单得多。它用  `MemoryMiddleware`  把  `AGENTS.md`  文件的内容直接注入到系统提示词中——没有时间分层，没有结构化 Schema，没有自动摘要。

|  | DeepAgents | DeerFlow 2.0 | Claude Code |
| --- | --- | --- | --- |
| 记忆载体 | AGENTS.md 文件 | 结构化 JSON（时间分层） | Markdown 文件（类型分类） |
| 注入方式 | 系统提示词直接拼接 | before_model 动态注入 | 上下文加载 |
| 更新方式 | 手动编辑 | after_agent 自动触发 | 对话中显式/隐式触发 |
| 结构化程度 | 低（自由文本） | 高（Schema 约束） | 中（前置元数据） |

DeepAgents 在记忆上做了一个明确的取舍：**简单优先。** AGENTS.md 就是一个普通的 Markdown 文件，你想写什么写什么。好处是零学习成本、完全可控。坏处是没有自动化——记忆的更新完全靠人。

## 组件五：可观测性——轻量但关键数据齐全

DeepAgents 的可观测性不像 DeerFlow 那样有三条独立的观测线，但它在关键数据上并不缺失。

### LangSmith 集成

每个 Agent 在创建时被打上  `ls_integration: "deepagents"`  标签和版本元数据。如果你接入了 LangSmith，所有的调用链、工具执行、模型交互都会自动出现在追踪面板上。

这是"站在巨人肩膀上"的策略——不自己造观测系统，直接用 LangGraph 生态的 LangSmith。好处是开箱即用、功能完整。代价是对 LangSmith 有依赖。

### 异步任务追踪

 `AsyncSubAgentMiddleware`  维护完整的任务生命周期状态：

```
class AsyncTask(TypedDict):
    task_id: str
    thread_id: str
    run_id: str
    status: str                # pending / running / completed / failed
    created_at: datetime
    last_checked_at: datetime
    last_updated_at: datetime
```

每个异步子 Agent 的启动、检查、更新、取消都有时间戳记录。

### 摘要事件持久化

每次自动摘要触发时，事件被写入  `/conversation_history/{thread_id}.md` 。这不只是日志——它是可观测性数据和状态持久化的交叉点。你可以事后审计"Agent 在什么时候丢了哪些上下文"。

## 两个独特的设计模式

拆完五大组件，我再提炼两个 DeepAgents 独有的、在其他框架里没见过的设计模式。

### 模式一：渐进式技能披露

 `SkillsMiddleware`  实现了一种**信息的按需加载**模式。

系统提示词中只注入技能的名称和一行描述。Agent 如果觉得某个技能有用，必须主动调用  `read_file`  去读技能的  `SKILL.md`  文件，才能获得完整的指令。

```
系统提示词中：
  - code-review: 代码审查技能
  - deploy: 部署技能

Agent 需要时：
  → read_file("/skills/code-review/SKILL.md")
  → 获得完整的审查流程和规则
```

这是一种**渐进式披露（Progressive Disclosure）**——不把所有信息一股脑塞给 Agent，而是让它按需获取。好处是节省上下文窗口，坏处是 Agent 可能不知道去读、或者读了不用。

DeerFlow 没有类似的机制，它的技能系统是一次性加载的。Claude Code 的技能（slash commands）也是按需展开的，但展开方式不同——是通过 Skill tool 触发，而不是文件读取。

### 模式二：Memory-Last 排序优化

 `MemoryMiddleware`  被刻意放在  `AnthropicPromptCachingMiddleware`  **之后**。

这是一个微妙但重要的优化。Anthropic 的 prompt caching 机制是基于前缀匹配的——系统提示词的前缀部分如果不变，就可以命中缓存。如果把 Memory（可能频繁变化的 AGENTS.md 内容）放在缓存中间件之前，每次记忆更新都会导致缓存失效。

放在之后，缓存前缀保持稳定，记忆变化不影响缓存命中率。

这种"中间件顺序影响性能"的设计，跟 DeerFlow 的"中间件顺序影响正确性"（SummarizationMiddleware 必须在 TodoMiddleware 之前）形成了有意思的对照。一个是功能约束，一个是性能约束，但本质上都说明了同一件事：**中间件管道的顺序是一等公民，不是实现细节。**

## 全景对比

| 维度 | DeepAgents | DeerFlow 2.0 | Claude Code |
| --- | --- | --- | --- |
| ** 定位 ** | 可嵌入的 SDK | 完整的运行环境 | 终端产品 |
| ** 中间件数量 ** | 11 个 | 14 个 | hooks（无固定管道） |
| ** 约束层思路 ** | 分散式，功能默认关闭 | 集中式，三重防线 | 权限白名单 + 确认 |
| ** Shell 执行 ** | 默认不可用 | 默认可用，审计管控 | 逐次确认 |
| ** 验证层 ** | 路径校验 + 名称校验 + 写入保护 | 异常→错误消息 + 历史修复 + Pydantic 校验 | 本地即时验证 + hooks |
| ** 反馈循环 ** | 自动摘要 + 溢出兜底 + Ralph Mode | 死循环检测 + Todo 补偿 + 子 Agent 汇聚 | hooks + 压缩回顾 |
| ** 状态持久化 ** | 三后端 + 复合路由 + State-as-Filesystem | ThreadState + 三后端 Checkpointer + 时间分层 Memory | CLAUDE.md + Memory + 进度文件 |
| ** 可观测性 ** | LangSmith 集成 + 任务追踪 | Token 统计 + 审计日志 + 分布式 trace | 过程实时透明 |
| ** 多 Agent ** | 同步 + 异步子 Agent，白名单控制 | 完整父子编排 + 超时 + trace 传播 | 单 Agent |
| ** 记忆系统 ** | AGENTS.md（自由文本） | 结构化 JSON（时间分层） | Markdown（类型分类） |
| ** 独特设计 ** | 输出驱逐到文件、渐进式技能披露、Ralph Mode | 声明式中间件定位、Protocol 扩展 | MCP 协议、CLAUDE.md |

## 小结：三条可以直接拿走的经验

**第一，"功能默认不存在"是一种有效的安全策略。** DeepAgents 对 Shell 执行的处理方式——不配置就没有——比"默认开放再审计"在很多场景下更安全。如果你的 Agent 不需要执行 shell 命令，最好的约束不是审计每条命令，而是压根不给这个工具。

**第二，大输出的正确处理方式是"搬家"而不是"截断"。** 截断意味着信息丢失。驱逐到文件意味着信息保全 + 上下文保护。Agent 需要时可以回头读，不需要时不占窗口。这个模式在任何 Harness 中都可以复用。

**第三，文件系统可以是状态持久化的统一抽象层。** DeepAgents 的  `CompositeBackend`  证明了一个优雅的设计：用同一个文件系统接口，通过路由策略把不同路径映射到不同的持久化后端。这比为每种状态类型（检查点、记忆、临时文件）分别设计独立系统要简洁得多。

## 课后思考

DeepAgents 的 Ralph Mode 用"清空上下文 + 文件系统传递状态"来绕开上下文窗口限制，DeerFlow 用"摘要压缩 + 跨组件补偿"来延长上下文寿命。这两种策略分别适合什么样的任务类型？在你的实际工作中，哪种更实用？欢迎在评论区分享。

## 下一讲预告

DeepAgents 和 DeerFlow 都是 Python + LangGraph 技术栈，都用中间件管道。下一讲我们换个画风——拆一个 TypeScript 写的、347k Star 的、跑在 20 多个聊天平台上的 Agent 框架：OpenClaw。它的 Harness 不是中间件管道，而是一种完全不同的架构。

_这是 Harness Engineering 系列的第七讲。上一讲：__[《Harness Engineering 06｜DeerFlow 2.0 源码剖析：字节跳动的 Harness 实现》](https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg==&mid=2651039683&idx=1&sn=8cc53d7ff9eed7fdb7513ed75dbd9249&scene=21#wechat_redirect)__，下一讲：《Harness Engineering 08｜拆解 OpenClaw 的 Harness 架构》。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039688&idx=1&sn=49eddccb6e528121e65cca3f6cf3f925&chksm=8120135db6579a4b3b492d76f86face2988ae3107912ee7e1cf9b8898bf3a2b25118fcca52de
