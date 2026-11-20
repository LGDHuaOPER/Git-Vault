---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039709&idx=1&sn=9869da26879abf804b65469040d8c5d9&chksm=81201348b6579a5e459d80333e3e1b09bea9ae21fcee640af405f17ac7021d0b11a32f5d4ea1"
title: "Harness Engineering 10 | 拆解 OpenHarness：一个 11,700 行的 Harness 教科书"
account: "ArchSynapse AI"
published_at: "2026-04-09 22:00:00"
saved_at: "2026-11-15 13:35:43"
sync_id: "art_f878106b46664d1c9d4ad3302571302a"
parse_status: "ok"
---

# Harness Engineering 10 | 拆解 OpenHarness：一个 11,700 行的 Harness 教科书

# 一年好景君须记，正是橙黄橘绿时

> 前面拆了四个各有侧重的 Harness 实现。这一讲换一个完全不同的视角——不是拆一个产品，而是拆一个**对 Harness 本身的逆向工程**。11,700 行 Python，覆盖 Claude Code 98% 的工具能力。当"Harness"这个概念被人用最小代码量重新实现一遍，你会看到它的骨架到底长什么样。

## 开篇

前四篇我们拆了四个风格迥异的 Harness 实现：

- DeerFlow：14 个中间件管道，集中式三重防线
- DeepAgents：11 个中间件管道，功能默认关闭
- OpenClaw：Gateway + 分布式安全层，20+ 平台
- Suna v1：完整 Linux 桌面沙箱，极简引擎（~1,000 行 AgentPress）+ Langfuse 可观测性

每个项目都有自己的架构偏好和设计重心。但有一个问题我们一直没有正面回答：**如果把 Harness 剥到只剩骨架，它到底由哪些最核心的零件组成？**

今天要拆的 OpenHarness 正好回答了这个问题。

OpenHarness 来自香港大学数据智能实验室（HKUDS），是一个用 **Python 从零重新实现 Claude Code Agent Harness** 的开源项目。约 11,700 行代码，大约是 Claude Code 代码量的 3%，但声称覆盖了 Claude Code 98% 的工具能力，并且完全兼容 Anthropic 的技能系统和 Claude Code 插件生态。

它不是一个新产品，不是一个新框架。它是一份**X 光片**——把 Claude Code 这个闭源 TypeScript 实现的 Harness 骨架，用 Python 透明地重建出来，让你能看到每一根骨头。

这意味着这一讲的分析方式会跟前面不同。前面我们看的是"这个产品的 Harness 是怎么设计的"。这一讲我们看的是"**Harness 的最小必要组成是什么**"——当你把所有装饰性的东西去掉，Harness 的骨架由哪些不可或缺的部件构成。

## 项目全貌：Claude Code 的 Python 镜像

先了解背景。

OpenHarness 的目标非常明确：**让 Agent Harness 模式变得透明、可移植、模型无关。** Claude Code 是闭源的 TypeScript 实现，绑定 Anthropic API。OpenHarness 用 Python 重写了它的核心架构，支持 Anthropic、OpenAI 兼容格式和 GitHub Copilot 三种后端。

核心技术栈：

- Python 3.10+，全异步（asyncio）
- 验证：Pydantic v2
- CLI：Typer
- HTTP：httpx（异步）
- 终端 UI：Textual + Rich
- 构建：hatchling
- 测试：pytest + pytest-asyncio，114 个测试覆盖 21 个模块

代码组织：

```
src/openharness/
├── engine/          # 核心：Agent 循环 + 查询引擎
├── tools/           # 42 个工具实现
├── permissions/     # 三级权限系统
├── hooks/           # 四种钩子类型 + 生命周期引擎
├── coordinator/     # 多 Agent 编排
├── swarm/           # Agent 群协作（进程内/子进程）
├── sandbox/         # 沙箱适配器
├── memory/          # 持久化记忆
├── skills/          # 技能加载
├── plugins/         # 插件系统
├── mcp/             # Model Context Protocol
├── services/        # 压缩、会话存储、定时任务
├── config/          # Pydantic 配置
├── api/             # LLM API 客户端抽象
└── state/           # 会话状态
```

跟前面项目的定位对比：

| 项目 | 性质 | 代码量 | 目标 |
| --- | --- | --- | --- |
| Claude Code | 闭源产品 | ~430k 行 | 生产级终端 Agent |
| DeerFlow | 开源框架 | 中等 | 多 Agent 运行环境 |
| DeepAgents | 开源 SDK | 中等 | 可嵌入 Agent 图 |
| OpenClaw | 开源产品 | 大型 | 跨平台个人助理 |
| Suna v1 | 开源平台 | 轻量（~1,000 行引擎） | 带桌面沙箱的 Web Agent |
| ** OpenHarness ** | ** 开源参考实现 ** | ** ~11.7k 行 ** | ** Harness 模式的可读教材 ** |

这个定位差异决定了 OpenHarness 的独特价值：**它不是最强的，但它是最可读的。** 如果你想理解 Harness 的本质而不是某个产品的实现细节，OpenHarness 是最好的起点。

## 骨架零件一：Agent 循环——Harness 的心跳

 `engine/query.py`  中的  `run_query()`  函数是整个 Harness 的心跳。所有的约束、验证、反馈、状态管理，都围绕这个循环运转。

```
# 简化后的核心逻辑
async def run_query(messages, tools, max_turns=200):
    for turn in range(max_turns):
        # 1. 自动压缩上下文（如果接近窗口上限）
        messages = auto_compact_if_needed(messages)

        # 2. 调用 LLM（流式）
        response = await api_client.stream(messages, tools)

        # 3. 检查是否有工具调用
        if not response.tool_use_blocks:
            return response  # 自然结束：模型没有请求工具

        # 4. 执行工具（单个顺序执行，多个并发执行）
        if len(tool_calls) == 1:
            result = await execute_tool(tool_calls[0])
        else:
            results = await asyncio.gather(*[
                execute_tool(tc) for tc in tool_calls
            ])

        # 5. 把工具结果追加为用户消息
        messages.append(tool_results_as_user_message)

        # 6. 回到步骤 1
    raise MaxTurnsExceeded()
```

这个循环结构在前面所有项目中都存在，但形态不同：

| 项目 | 循环实现 |
| --- | --- |
| DeerFlow | LangGraph 的  `CompiledStateGraph.astream()`  |
| DeepAgents | LangGraph 的  `create_agent()`  返回的图 |
| OpenClaw | Pi 运行时的消息循环 |
| Suna v1 | AgentPress 的 XML 工具循环 |
| ** OpenHarness ** | ** 一个  `for`  循环 ** |

OpenHarness 用最朴素的方式展示了 Agent 循环的本质：**调用模型 → 检查工具请求 → 执行工具 → 把结果喂回模型 → 重复**。所有的 Harness 组件都是在这个循环的不同位置"挂"上去的钩子。

两个关键的设计细节：

**第一， `max_turns`  硬上限（默认 200）。** 这是最简单也最可靠的循环终止保障。DeerFlow 用滑动窗口 + MD5 哈希检测重复，Suna v1 用 150 轮硬上限。OpenHarness 说：不管怎样，200 轮就是上限。简单粗暴，但绝不会无限循环。

**第二，多工具调用并发执行。** 当模型一次请求多个工具时，用  `asyncio.gather`  并发执行。单个工具调用则顺序执行。这是一个在性能和可控性之间的平衡——并发执行快，但可能有副作用冲突；顺序执行安全，但慢。OpenHarness 选择了"多个并发、单个顺序"的折中方案。

## 骨架零件二：权限系统——三档 + 细粒度规则

 `permissions/checker.py`  的  `PermissionChecker`  实现了一个三档权限系统：

| 模式 | 行为 |
| --- | --- |
|  `FULL_AUTO`  | 所有工具自动允许，不需要确认 |
|  `DEFAULT`  | 只读工具自动允许，修改操作需要用户确认 |
|  `PLAN`  | 修改操作完全禁止（只读 Agent） |

在三档之上，还有细粒度规则，在  `evaluate()`  中按优先级评估：

```
1. 显式拒绝列表（denied_tools）
2. 显式允许列表（allowed_tools）
3. Glob 路径规则（PathRule + fnmatch）
4. 命令拒绝模式（如阻断 rm -rf /）
5. 工具的只读分类（BaseTool.is_read_only()）
```

这跟 Claude Code 的权限模型几乎一致——因为 OpenHarness 就是在重新实现 Claude Code。但把它抽出来单独看，你会发现这个设计的精妙之处：

**三档提供粗粒度的默认行为，五层规则提供细粒度的覆盖。** 你不需要为每个工具单独配置权限——选一个档位就行。但如果你需要精确控制，可以逐层叠加规则。

跟其他项目对比：

|  | OpenHarness | DeerFlow | OpenClaw | Suna v1 |
| --- | --- | --- | --- | --- |
| 权限粒度 | 三档 + 五层规则 | Protocol Guardrail | 六道分布式防线 | 沙箱隔离 + 计费限制 |
| 默认行为 | 只读允许，修改确认 | 故障关闭 | 功能分散控制 | 沙箱内全部允许 |
| 配置方式 | Pydantic 模型 | Protocol 接口 | 各模块独立配置 | Daytona 沙箱配置 + 环境变量 |

## 骨架零件三：钩子系统——四种类型 × 两个时机

 `hooks/`  目录实现了一个完整的钩子系统，这是 Harness 可扩展性的核心机制。

### 四种钩子类型

| 类型 | 说明 |
| --- | --- |
| ** Command ** | 执行一条 Shell 命令 |
| ** Prompt ** | 调用 LLM 评估当前操作 |
| ** HTTP ** | 发送 HTTP 请求到外部服务 |
| ** Agent ** | 用 LLM 判断是否应该阻断操作 |

### 两个生命周期时机

| 时机 | 说明 |
| --- | --- |
|  `PreToolUse`  | 工具执行前，可以阻断 |
|  `PostToolUse`  | 工具执行后，用于日志和通知 |

 `PreToolUse`  钩子可以设置  `block_on_failure=True` ——如果钩子执行失败或返回拒绝信号，工具调用被阻断。这是约束层的扩展点：你可以用钩子实现任何自定义的审批逻辑。

 `PostToolUse`  钩子接收工具名称、输入、输出和错误状态——这是可观测性的扩展点：你可以用钩子把每次工具调用的数据发送到外部日志系统。

钩子还支持 **Glob 匹配器**和**热重载**（ `hooks/hot_reload.py` ）。你可以写一个钩子只拦截特定工具的调用，修改钩子文件后不需要重启 Agent。

**钩子系统的本质是什么？** 它是一个**非侵入式的扩展机制**。你不需要修改 Agent 循环的代码，不需要写中间件，只需要声明"在什么时机、对什么工具、执行什么操作"。DeerFlow 用中间件管道，DeepAgents 也用中间件管道，OpenHarness（和 Claude Code）用钩子。

两种方式的本质区别：

- 中间件管道 ：所有逻辑在同一条管道中按顺序执行，共享状态，强耦合
- 钩子系统 ：每个钩子独立声明和执行，松耦合，但缺少钩子之间的协作机制

DeerFlow 的 TodoMiddleware 能检测 SummarizationMiddleware 的副作用，靠的是中间件管道的顺序和共享状态。OpenHarness 的钩子系统做不到这一点——每个钩子只看到自己的输入和输出。

这是一个取舍，不是优劣。

## 骨架零件四：工具注册表——42 个工具的统一抽象

 `tools/base.py`  定义了所有工具的基类：

```
class BaseTool(ABC):
    name: str
    description: str
    input_model: type[BaseModel]  # Pydantic 输入验证

    @abstractmethod
    async def execute(self, arguments, context) -> ToolResult: ...

    def is_read_only(self, arguments) -> bool:
        return False  # 默认是修改操作
```

 `ToolRegistry`  是一个简单的名称到实例的映射，提供  `register()` 、 `get()` 、 `list_tools()`  和  `to_api_schema()` （把所有工具转换为 Anthropic Messages API 格式）。

OpenHarness 实现了 **42 个工具**，覆盖了 Agent 操作的所有主要类别：

| 类别 | 工具 |
| --- | --- |
| 文件操作 |  `file_read`  、  `file_write`  、  `file_edit`  、  `glob`  、  `grep`  |
| Shell |  `bash`  （带沙箱包装） |
| Web |  `web_fetch`  、  `web_search`  |
| Agent 编排 |  `agent`  、  `send_message`  、  `task_*`  系列 |
| MCP |  `mcp_tool`  、  `list_mcp_resources`  、  `read_mcp_resource`  |
| 规划 |  `enter_plan_mode`  、  `exit_plan_mode`  |
| 工作区 |  `enter_worktree`  、  `exit_worktree`  |
| 定时任务 |  `cron_create`  、  `cron_delete`  、  `cron_list`  |
| 其他 |  `notebook_edit`  、  `todo_write`  、  `skill`  、  `tool_search`  、  `sleep`  |

每个工具的输入都通过 Pydantic 验证。无效输入返回结构化的  `ToolResultBlock` （ `is_error=True` ），不会导致 Agent 崩溃。未知工具名称也优雅处理——返回  `"Unknown tool: {name}"` 。

**这里有一个值得注意的设计： `is_read_only()`  方法。** 它决定了工具在  `DEFAULT`  权限模式下是否需要用户确认。 `file_read`  返回  `True` （只读，自动允许）， `file_write`  返回  `False` （修改操作，需要确认）。

这个方法是权限系统和工具系统之间的**接口契约**。权限系统不需要知道每个工具的实现细节，只需要问一句"你是只读的吗？"

## 骨架零件五：多 Agent 编排——Coordinator + Worker + Swarm

 `coordinator/`  和  `swarm/`  目录实现了 Claude Code 的多 Agent 系统。

### Coordinator 模式

通过环境变量  `CLAUDE_CODE_COORDINATOR_MODE=1`  激活（注意这个变量名——OpenHarness 刻意保持了跟 Claude Code 的兼容性）。

Coordinator 是一个特殊的 Agent，它有三个专属工具：

-  `agent`  ：生成 Worker
-  `send_message`  ：向运行中的 Worker 发送指令
-  `task_stop`  ：终止 Worker

Worker 的执行结果以  `<task-notification>`  XML 信封注入到 Coordinator 的对话中，作为用户消息。这维持了跟模型对话格式的兼容性——XML 标签对 LLM 来说是可解析的结构化信息。

Coordinator 的系统提示词直接嵌在源码中（ `coordinator_mode.py` ），非常详细——包含任务工作流的 6 个阶段、并发指南、提示词编写最佳实践和反模式。这跟 Claude Code 不同：Claude Code 的 Coordinator 提示词从远程服务加载，OpenHarness 把它放在本地，完全可审计。

### 两种 Worker 后端

| 后端 | 实现 | 隔离方式 |
| --- | --- | --- |
| ** 进程内 ** （  `in_process.py`  ） | asyncio Task + ContextVar | 变量隔离 |
| ** 子进程 ** （  `subprocess_backend.py`  ） | 独立 OS 进程 | 进程隔离 |

进程内后端是首选。它用 Python 的  `ContextVar`  实现任务局部状态——每个 asyncio Task 有自己的  `TeammateContext` ，包含 Agent 身份、终止控制器、消息队列、指标和生命周期信息。

这是一个在 Python 异步生态中的精巧设计。 `ContextVar`  是 Python 3.7 引入的机制，专门为 asyncio 的协作式并发设计——不需要线程，不需要进程，只需要协程上下文。

### Git Worktree 隔离

 `swarm/worktree.py`  的  `WorktreeManager`  为每个并行 Worker 创建独立的 Git worktree，防止多个 Worker 同时修改同一份文件。

包含符号链接优化（ `node_modules` 、 `.venv`  等大目录用符号链接而不是复制）和 slug 验证（防止路径遍历攻击）。

### 双信号取消

 `TeammateAbortController`  模仿了 JavaScript 的  `AbortController`  模式，但有两个信号：

-  `cancel_event`  ：优雅取消——让 Worker 完成当前工具调用后退出
-  `force_cancel`  ：强制取消——立即终止

### 信箱轮询

进程内 Agent 在每个 turn 之间检查自己的信箱（ `swarm/mailbox.py` ），接收关闭信号和注入的消息。这是一种**非侵入式的跨 Agent 通信**——不需要修改 Agent 循环的代码，只需要在循环间隙检查一下信箱。

跨 Agent 的文件锁用  `swarm/lockfile.py`  实现，支持 POSIX（ `fcntl` ）和 Windows（ `msvcrt` ）。

## 骨架零件六：沙箱适配器——一层薄薄的包装

 `sandbox/adapter.py`  是整个沙箱系统的实现。它做的事情很简单：

- 检测当前平台（macOS / Linux）
- 检查  `srt`  （Anthropic 的 sandbox-runtime CLI）是否可用
- 把原始命令包装成  `srt --settings <path> -c <command>`  的形式
- 设置文件包含网络域名白名单/黑名单和文件系统读写路径限制

**就这些。**

没有自己实现沙箱，没有 Docker 集成，没有操作系统级的系统调用拦截。OpenHarness 直接复用了 Anthropic 的  `srt`  工具——如果你的机器上有  `srt` ，就用沙箱；如果没有， `fail_if_unavailable`  标志决定是报错还是裸跑。

这是一个非常务实的选择。沙箱是一个深度的系统级工程问题——macOS 的  `sandbox-exec` 、Linux 的  `bubblewrap`  /  `seccomp`  /  `namespaces` ，每个平台都不一样。与其自己重新实现，不如直接用现成的工具。

Bash 工具的输出有硬上限：**12,000 字符**。超时在 1-600 秒之间可配置。

## 骨架零件七：状态持久化——会话快照 + 文件记忆

### 会话存储

 `services/session_storage.py`  把完整的对话状态序列化为 JSON，包括消息、模型、系统提示词、使用指标和摘要。

采用**双写策略**：同时保存  `latest.json`  和  `session-{id}.json` 。前者是"最新会话"的快速入口，后者是完整的历史归档。

会话按项目隔离——项目标识是工作目录路径的 SHA1 哈希。

还有一个巧妙的细节： `has_pending_continuation()`  检测被中断的工具循环（最后一条消息是带工具结果的用户消息）， `continue_pending()`  可以恢复它们。这意味着你可以在 Agent 执行工具调用的中途退出，下次启动时接着上次的位置继续。

### 记忆系统

 `memory/manager.py`  用  `MEMORY.md`  作为索引文件，每条记忆是独立的 Markdown 文件。跟 Claude Code 的记忆系统完全一致。

### 自动压缩

 `services/compact/`  实现了两阶段的上下文压缩：

- 微压缩 ：清除旧的工具结果内容（保留结构，删除正文）
- LLM 摘要 ：如果微压缩不够，用 LLM 对早期消息做摘要

压缩在 Agent 循环的每个 turn 之前自动检查和触发。

## 一张骨架图：Harness 的最小必要组成

拆完 OpenHarness 的七个骨架零件，我们可以画一张图，展示 Harness 的最小必要组成：

```
┌─────────────────────────────────────────────────┐
│                  Agent 循环                      │
│                                                 │
│  ┌──── 调用 LLM ◄──── 自动压缩（状态管理）          │
│  │         │                                    │
│  │    工具请求？──── 否 → 结束                     │
│  │         │                                     │
│  │         是                                    │
│  │         │                                     │
│  │    ┌────▼────┐                                │
│  │    │权限检查  │ ◄── 权限系统（约束层）             │
│  │    └────┬────┘                                 │
│  │         │                                      │
│  │    ┌────▼────┐                                 │
│  │    │PreToolUse│ ◄── 钩子系统（可扩展约束）        │
│  │    │  钩子    │                                │
│  │    └────┬────┘                                 │
│  │         │                                      │
│  │    ┌────▼────┐                                 │
│  │    │执行工具  │ ◄── 工具注册表 + 沙箱             │
│  │    │(Pydantic │     (验证层 + 约束层)           │
│  │    │ 输入验证)│                                 │
│  │    └────┬────┘                                 │
│  │         │                                      │
│  │    ┌────▼─────┐                                │
│  │    │PostToolUse│ ◄── 钩子系统（可观测性）         │
│  │    │  钩子     │                               │
│  │    └────┬─────┘                                │
│  │         │                                      │
│  └── 结果追加到消息 → 回到循环顶部                 │
│                                                   │
│  ┌─────────────┐  ┌──────────┐  ┌──────────────┐ │
│  │ 会话存储     │  │ 记忆系统  │  │ 成本跟踪     │ │
│  │(状态持久化)   │  │(跨会话)  │  │(可观测性)    │ │
│  └─────────────┘  └──────────┘  └──────────────┘ │
│                                                   │
│  ┌─────────────────────────────────────────────┐  │
│  │ max_turns 硬上限（反馈循环 / 终止保障）         │  │
│  └─────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────┘
```

五大组件在这张图里的位置：

- 约束层 ：权限检查 + PreToolUse 钩子 + 沙箱
- 验证层 ：Pydantic 输入验证 + 工具错误处理
- 反馈循环 ：  `max_turns`  硬上限 + 自动压缩
- 状态持久化 ：会话存储 + 记忆系统
- 可观测性 ：PostToolUse 钩子 + 成本跟踪 + 流事件

**这就是 Harness 的骨架。** 所有前面拆过的项目，不管用中间件管道、分布式安全层还是容器级隔离，最终都是在这个骨架上添加血肉。

## 从骨架反看其他项目

有了 OpenHarness 这个最小实现作为参照，我们可以更清楚地看到其他项目在骨架之上各自添加了什么：

| 骨架零件 | OpenHarness（基线） | DeerFlow 加了什么 | Suna v1 加了什么 | OpenClaw 加了什么 |
| --- | --- | --- | --- | --- |
| Agent 循环 |  `for`  循环 +  `max_turns`  | LangGraph 状态图 | AgentPress XML 循环（单工具/轮） | Gateway 消息路由 |
| 约束层 | 三档权限 + 钩子 | Protocol Guardrail + 沙箱审计 + 并发限制 | Daytona 沙箱隔离 + 计费限制 | 六道防线 + SSRF |
| 验证层 | Pydantic + 工具错误处理 | 消息历史修复 + 配置校验 | LiteLLM 重试 + ToolResult 错误处理 | 40+ Zod Schema + 沙箱验证 |
| 反馈循环 |  `max_turns`  + 自动压缩 | 死循环检测 + Todo 补偿 | 150 轮硬上限 + 自动摘要 + 视觉反馈（浏览器截图） | 模型故障转移 + 树形会话 |
| 状态持久化 | JSON 快照 + MEMORY.md | ThreadState + Checkpointer + 时间分层 Memory | Supabase 全云端 + Redis 协调（无状态后端） | Markdown + SQLite + LanceDB |
| 可观测性 | 钩子 + 成本跟踪 | Token 统计 + 审计日志 + trace | SSE 实时流 + Token 追踪 + Langfuse 深度追踪 | 日志脱敏 + 安全审计 CLI |
| 多 Agent | Coordinator/Worker + Git Worktree | 完整父子编排 | 单 Agent（无多 Agent 编排） | 动态子 Agent + 树形会话 |

每个项目的"血肉"都不同，但"骨架"是共通的。

## 三个来自"最小实现"的启示

### 启示一：Agent 循环是一切的起点

当你剥掉所有装饰，Harness 的核心就是一个循环：调用模型 → 执行工具 → 喂回结果。所有的约束、验证、反馈、持久化、可观测性，都是这个循环的附属设施。

如果你要从零搭 Harness，先写好这个循环，确保它能正确终止（ `max_turns` ）、正确处理错误（工具异常不崩溃）、正确管理上下文（自动压缩）。然后再一层一层往上加。

### 启示二：钩子和中间件是两种等价的扩展模式

OpenHarness 用钩子（PreToolUse / PostToolUse），DeerFlow 用中间件管道（before_model / after_model / wrap_tool_call）。两者的表达能力在大多数场景下是等价的。

选哪个取决于你的偏好：

- 如果你喜欢 显式的执行顺序 和 共享状态 ，选中间件管道
- 如果你喜欢 松耦合 和 声明式配置 ，选钩子系统

在实践中，很多项目两者都用——核心逻辑用中间件管道保证顺序，扩展逻辑用钩子保证灵活。

### 启示三：11,700 行就够了

OpenHarness 用 Claude Code 3% 的代码量实现了 98% 的工具能力。这说明 Harness 的核心复杂度并不高—— **大部分代码在处理边缘情况、多平台兼容和产品化打磨。**

如果你只是想给自己的 Agent 搭一个够用的 Harness，不需要写几万行代码。OpenHarness 证明了：一个循环、一个权限系统、一个钩子引擎、一个工具注册表、一个会话存储——这五样东西加起来，就是一个功能完整的 Harness。

## 全景对比

| 维度 | OpenHarness | Suna v1 | OpenClaw | DeepAgents | DeerFlow | Claude Code |
| --- | --- | --- | --- | --- | --- | --- |
| ** 性质 ** | 参考实现 | 带桌面沙箱的 Web Agent | 跨平台助理 | 可嵌入 SDK | 运行环境 | 终端产品 |
| ** 代码量 ** | ~11.7k 行 | ~1,000 行（AgentPress 引擎） | 大型 | 中等 | 中等 | ~430k 行 |
| ** 语言 ** | Python | Python | TypeScript | Python | Python | TypeScript |
| ** 循环实现 ** | for 循环 | AgentPress XML 循环 | Gateway 消息循环 | LangGraph 图 | LangGraph 图 | 闭源 |
| ** 扩展机制 ** | 钩子（4 类型 × 2 时机） | 无（无中间件/钩子/插件） | 插件 SDK | 中间件 | 中间件（14 个） | 钩子 + MCP |
| ** 多 Agent ** | Coordinator/Worker + ContextVar | 单 Agent | 动态子 Agent | 同步/异步子 Agent | 父子编排 | Coordinator/Worker |
| ** 沙箱 ** | srt 包装 | Daytona（强制，每项目一个） | Docker 可选 | 无 | 可选 | srt 原生 |
| ** CC 兼容 ** | 完全兼容 | 不兼容 | 不兼容 | 不兼容 | 不兼容 | -- |

## 小结：三条可以直接拿走的经验

**第一，Harness 的骨架由五个零件组成：Agent 循环、权限系统、工具注册表、状态存储、扩展机制（钩子或中间件）。** 其他一切——沙箱、多 Agent、对抗性验证、分布式追踪——都是在这个骨架上长出来的。理解骨架，你就能理解任何 Harness 的设计。

**第二，"参考实现"的价值被严重低估了。** OpenHarness 不是最强的、最快的、功能最全的 Harness。但它是最可读的。当你想理解一个复杂系统时，最好的方式不是读最复杂的实现，而是读最简单的实现。11,700 行 Python 比 430,000 行 TypeScript 更适合学习。

**第三，Claude Code 的 Harness 模式是可移植的。** OpenHarness 证明了这一点——同样的架构（循环 + 权限 + 钩子 + 工具 + 状态），可以用不同的语言、对接不同的模型。Harness 不是某个产品的专利，它是一种可复用的工程模式。

## 课后思考

OpenHarness 用 3% 的代码量覆盖了 98% 的能力。那缺失的 2% 是什么？是边缘情况处理、性能优化，还是安全加固？如果你要把一个"参考实现"级别的 Harness 升级为"生产级"，你认为需要在哪些方面投入最多？欢迎在评论区分享。

## 下一讲预告

前面拆的所有 Harness 都是静态的——部署什么样就是什么样。下一讲我们拆一个"活的"Harness：Nous Research 的 Hermes Agent。它会从经验中创建技能，会自主决定什么值得记住，会在运行中变得越来越强。当 Harness 从"管理 Agent"变成"跟 Agent 一起成长"，设计会发生什么变化？

_这是 Harness Engineering 系列的第十讲。上一讲：__[《Harness Engineering 09 | 拆解 Suna 的 Harness 架构》](https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg==&mid=2651039704&idx=1&sn=2fdf240cf781dd885157ce26d2f6ec4d&scene=21#wechat_redirect)__，下一讲：《Harness Engineering 11 |拆解 Hermes Agent：一个会自我进化的 Harness》。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039709&idx=1&sn=9869da26879abf804b65469040d8c5d9&chksm=81201348b6579a5e459d80333e3e1b09bea9ae21fcee640af405f17ac7021d0b11a32f5d4ea1
