---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038038&idx=1&sn=523e4b27b7f50c683616918ac376a0dd&chksm=812015c3b6579cd5657f40469349ff6ec077baa714a0939b3711968a8d8c013ff4f337524f77"
title: "深度解析 nanobot 代理循环（Agent Loop）：从理论到实现"
account: "ArchSynapse AI"
published_at: "2026-02-07 23:06:25"
saved_at: "2026-11-14 13:47:55"
sync_id: "art_136ba3f08b024cf29b25450fb05b9db9"
parse_status: "ok"
---

# 深度解析 nanobot 代理循环（Agent Loop）：从理论到实现

![图片 1](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_1.gif)

![图片 2](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_2.svg)

![图片 3](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_3.gif)

![图片 4](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_4.svg)

![图片 5](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_5.gif)

![图片 6](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_6.svg)

![图片 7](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_7.gif)

![图片 8](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_8.svg)

![图片 9](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_9.svg)

![图片 10](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_10.svg)

![图片 11](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_11.svg)

![图片 12](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_12.svg)

![图片 13](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_13.gif)

![图片 14](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_14.svg)

![图片 15](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_15.svg)

![图片 16](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_16.svg)

![图片 17](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_17.svg)

![图片 18](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_18.svg)

![图片 19](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_19.svg)

![图片 20](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_20.svg)

![图片 21](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_21.svg)

![图片 22](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_22.gif)

![图片 23](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_23.svg)

![图片 24](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_24.gif)

![图片 25](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_25.svg)

![图片 26](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_26.svg)

![图片 27](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_27.gif)

![图片 28](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_28.svg)

![图片 29](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_29.svg)

![图片 30](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_30.gif)

![图片 31](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_31.svg)

![图片 32](附件资源/深度解析%20nanobot%20代理循环（Agent%20Loop）：从理论到实现/img_32.gif)

# 伤心桥下春波绿，曾是惊鸿照影来

> 🐈 nanobot 是一个超轻量级的个人 AI 助手，仅用约 4000 行代码实现了完整的 Agent 功能。本文将深入剖析其核心组件——代理循环（Agent Loop）的设计理念、架构和具体实现。

## 一、Agent Loop 的起源与设计理念

### 1.1 什么是代理循环？

**代理循环（Agent Loop）** 是 AI Agent 系统的心脏，它是一个持续运行的处理引擎，负责接收用户消息、调用大语言模型（LLM）、执行工具、并返回响应。

这一概念源于经典的 **ReAct（Reasoning + Acting）** 范式。ReAct 的核心思想是：AI Agent 不仅仅是回答问题，而是能够**推理**（思考下一步该做什么）并**行动**（执行具体操作），然后根据执行结果继续推理，形成一个闭环。

```
┌─────────────────────────────────────────────────────────────┐
│                     ReAct 范式                               │
│                                                             │
│   用户输入 → 思考(Reasoning) → 行动(Acting) → 观察(Observation) │
│                     ↑                               │        │
│                     └───────────────────────────────┘        │
│                          (循环直到任务完成)                    │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 nanobot 的设计哲学

nanobot 的 Agent Loop 遵循以下设计原则：

- 极简主义 ：核心逻辑仅约 200 行代码，却实现了完整的 Agent 功能
- 解耦设计 ：通过消息总线（MessageBus）解耦渠道和代理核心
- 可扩展性 ：工具注册机制允许灵活添加新能力
- 状态持久化 ：会话历史以 JSONL 格式持久存储
- 错误容错 ：优雅的错误处理，不中断主循环

## 二、Agent Loop 的核心作用

Agent Loop 在 nanobot 中承担以下关键职责：

### 2.1 消息接收与路由

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   Telegram   │    │   WhatsApp   │    │     CLI      │
└──────┬───────┘    └──────┬───────┘    └──────┬───────┘
       │                   │                   │
       └───────────────────┼───────────────────┘
                           ▼
                  ┌─────────────────┐
                  │   MessageBus    │
                  │  (消息总线)      │
                  └────────┬────────┘
                           ▼
                  ┌─────────────────┐
                  │   Agent Loop    │
                  │  (代理循环)      │
                  └─────────────────┘
```

### 2.2 上下文构建

将系统提示、历史对话、记忆、技能等组装成 LLM 可理解的上下文。

### 2.3 LLM 调用与工具执行

循环调用 LLM，解析工具调用请求，执行工具，并将结果反馈给 LLM。

### 2.4 响应发送

将最终响应通过消息总线发送回对应的渠道。

### 2.5 会话管理

保存对话历史，实现跨会话的连续性。

## 三、架构设计

### 3.1 整体架构

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           nanobot 架构                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │  Telegram   │  │  WhatsApp   │  │    CLI      │  │   System    │    │
│  │  Channel    │  │  Channel    │  │  Channel    │  │  (Subagent) │    │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘    │
│         │                │                │                │           │
│         └────────────────┼────────────────┼────────────────┘           │
│                          ▼                ▼                            │
│                 ┌──────────────────────────────────┐                   │
│                 │         MessageBus               │                   │
│                 │   ┌─────────┐  ┌─────────┐       │                   │
│                 │   │ inbound │  │outbound │       │                   │
│                 │   │  Queue  │  │  Queue  │       │                   │
│                 │   └────┬────┘  └────▲────┘       │                   │
│                 └────────┼────────────┼────────────┘                   │
│                          │            │                                │
│                          ▼            │                                │
│              ┌───────────────────────────────────────┐                 │
│              │           Agent Loop                  │                 │
│              │  ┌─────────────────────────────────┐  │                 │
│              │  │      ContextBuilder             │  │                 │
│              │  │  ┌─────────┐ ┌────────┐ ┌─────┐ │  │                 │
│              │  │  │ Memory  │ │ Skills │ │ ... │ │  │                 │
│              │  │  └─────────┘ └────────┘ └─────┘ │  │                 │
│              │  └─────────────────────────────────┘  │                 │
│              │                                       │                 │
│              │  ┌─────────────────────────────────┐  │                 │
│              │  │        ToolRegistry             │  │                 │
│              │  │  ┌────┐┌────┐┌────┐┌────┐┌────┐ │  │                 │
│              │  │  │Read││Exec││Web ││Msg ││Spawn││  │                 │
│              │  │  └────┘└────┘└────┘└────┘└────┘ │  │                 │
│              │  └─────────────────────────────────┘  │                 │
│              │                                       │                 │
│              │  ┌─────────────────────────────────┐  │                 │
│              │  │       SessionManager            │  │                 │
│              │  └─────────────────────────────────┘  │                 │
│              └───────────────────────────────────────┘                 │
│                          │                                             │
│                          ▼                                             │
│              ┌───────────────────────────────────────┐                 │
│              │         LLM Provider                  │                 │
│              │  (OpenRouter/Anthropic/OpenAI/...)    │                 │
│              └───────────────────────────────────────┘                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 核心组件

| 组件 | 职责 | 关键文件 |
| --- | --- | --- |
| ** AgentLoop ** | 核心处理引擎 |  `agent/loop.py`  |
| ** MessageBus ** | 异步消息总线 |  `bus/queue.py`  |
| ** ContextBuilder ** | 上下文构建器 |  `agent/context.py`  |
| ** ToolRegistry ** | 工具注册与执行 |  `agent/tools/registry.py`  |
| ** SessionManager ** | 会话管理 |  `session/manager.py`  |
| ** SubagentManager ** | 子代理管理 |  `agent/subagent.py`  |
| ** LLMProvider ** | LLM 提供者接口 |  `providers/base.py`  |

## 四、核心代码实现分析

### 4.1 AgentLoop 类定义

 `AgentLoop`  是代理循环的核心类，定义在  `nanobot/agent/loop.py` ：

```
class AgentLoop:
    """
    The agent loop is the core processing engine.

    It:
    1. Receives messages from the bus
    2. Builds context with history, memory, skills
    3. Calls the LLM
    4. Executes tool calls
    5. Sends responses back
    """

    def __init__(
        self,
        bus: MessageBus,
        provider: LLMProvider,
        workspace: Path,
        model: str | None = None,
        max_iterations: int = 20,  # 防止无限循环
        brave_api_key: str | None = None,
        exec_config: "ExecToolConfig | None" = None,
    ):
        self.bus = bus
        self.provider = provider
        self.workspace = workspace
        self.model = model or provider.get_default_model()
        self.max_iterations = max_iterations

        # 核心组件初始化
        self.context = ContextBuilder(workspace)
        self.sessions = SessionManager(workspace)
        self.tools = ToolRegistry()
        self.subagents = SubagentManager(
            provider=provider,
            workspace=workspace,
            bus=bus,
            model=self.model,
        )

        self._running = False
        self._register_default_tools()
```

**设计要点：**

- 依赖注入 ：通过构造函数注入  `MessageBus`  和  `LLMProvider`  ，实现松耦合
- 迭代限制 ：  `max_iterations=20`  防止无限循环，这是一个重要的安全机制
- 组件组合 ：组合了  `ContextBuilder`  、  `SessionManager`  、  `ToolRegistry`  、  `SubagentManager`  四个核心组件

### 4.2 工具注册机制

```
def _register_default_tools(self) -> None:
    """Register the default set of tools."""
    # 文件操作工具
    self.tools.register(ReadFileTool())
    self.tools.register(WriteFileTool())
    self.tools.register(EditFileTool())
    self.tools.register(ListDirTool())

    # Shell 命令执行
    self.tools.register(ExecTool(
        working_dir=str(self.workspace),
        timeout=self.exec_config.timeout,
        restrict_to_workspace=self.exec_config.restrict_to_workspace,
    ))

    # Web 搜索和抓取
    self.tools.register(WebSearchTool(api_key=self.brave_api_key))
    self.tools.register(WebFetchTool())

    # 消息发送（用于主动通知用户）
    message_tool = MessageTool(send_callback=self.bus.publish_outbound)
    self.tools.register(message_tool)

    # 子代理生成（用于后台任务）
    spawn_tool = SpawnTool(manager=self.subagents)
    self.tools.register(spawn_tool)
```

**nanobot 内置 9 个工具：**

| 工具 | 功能 | 使用场景 |
| --- | --- | --- |
|  `read_file`  | 读取文件内容 | 查看代码、配置文件 |
|  `write_file`  | 写入文件 | 创建新文件 |
|  `edit_file`  | 编辑文件 | 修改现有文件 |
|  `list_dir`  | 列出目录 | 浏览文件系统 |
|  `exec`  | 执行 Shell 命令 | 运行脚本、Git 操作 |
|  `web_search`  | 搜索网络 | 获取实时信息 |
|  `web_fetch`  | 抓取网页 | 读取网页内容 |
|  `message`  | 发送消息 | 主动通知用户 |
|  `spawn`  | 创建子代理 | 后台执行长任务 |

### 4.3 主循环实现

```
async def run(self) -> None:
    """Run the agent loop, processing messages from the bus."""
    self._running = True
    logger.info("Agent loop started")

    while self._running:
        try:
            # 等待下一条消息（1秒超时）
            msg = await asyncio.wait_for(
                self.bus.consume_inbound(),
                timeout=1.0
            )

            # 处理消息
            try:
                response = await self._process_message(msg)
                if response:
                    await self.bus.publish_outbound(response)
            except Exception as e:
                logger.error(f"Error processing message: {e}")
                # 发送错误响应
                await self.bus.publish_outbound(OutboundMessage(
                    channel=msg.channel,
                    chat_id=msg.chat_id,
                    content=f"Sorry, I encountered an error: {str(e)}"
                ))
        except asyncio.TimeoutError:
            continue# 超时后继续等待
```

**设计亮点：**

- 非阻塞等待 ：使用  `asyncio.wait_for`  设置 1 秒超时，允许循环响应停止信号
- 错误隔离 ：单条消息处理失败不会中断整个循环
- 优雅错误响应 ：异常时向用户发送友好的错误消息

### 4.4 消息处理核心逻辑

这是 Agent Loop 最核心的部分—— `_process_message`  方法：

```
async def _process_message(self, msg: InboundMessage) -> OutboundMessage | None:
    """Process a single inbound message."""

    # 1. 处理系统消息（子代理通知）
    if msg.channel == "system":
        returnawait self._process_system_message(msg)

    logger.info(f"Processing message from {msg.channel}:{msg.sender_id}")

    # 2. 获取或创建会话
    session = self.sessions.get_or_create(msg.session_key)

    # 3. 更新工具上下文（让工具知道当前渠道和聊天ID）
    message_tool = self.tools.get("message")
    if isinstance(message_tool, MessageTool):
        message_tool.set_context(msg.channel, msg.chat_id)

    spawn_tool = self.tools.get("spawn")
    if isinstance(spawn_tool, SpawnTool):
        spawn_tool.set_context(msg.channel, msg.chat_id)

    # 4. 构建初始消息列表
    messages = self.context.build_messages(
        history=session.get_history(),
        current_message=msg.content,
        media=msg.media if msg.media elseNone,
    )

    # 5. Agent Loop - 核心循环
    iteration = 0
    final_content = None

    while iteration < self.max_iterations:
        iteration += 1

        # 5.1 调用 LLM
        response = await self.provider.chat(
            messages=messages,
            tools=self.tools.get_definitions(),
            model=self.model
        )

        # 5.2 处理工具调用
        if response.has_tool_calls:
            # 添加助手消息（包含工具调用）
            tool_call_dicts = [
                {
                    "id": tc.id,
                    "type": "function",
                    "function": {
                        "name": tc.name,
                        "arguments": json.dumps(tc.arguments)
                    }
                }
                for tc in response.tool_calls
            ]
            messages = self.context.add_assistant_message(
                messages, response.content, tool_call_dicts
            )

            # 执行每个工具
            for tool_call in response.tool_calls:
                logger.debug(f"Executing tool: {tool_call.name}")
                result = await self.tools.execute(tool_call.name, tool_call.arguments)
                messages = self.context.add_tool_result(
                    messages, tool_call.id, tool_call.name, result
                )
        else:
            # 5.3 无工具调用，循环结束
            final_content = response.content
            break

    # 6. 处理未完成的情况
    if final_content isNone:
        final_content = "I've completed processing but have no response to give."

    # 7. 保存会话历史
    session.add_message("user", msg.content)
    session.add_message("assistant", final_content)
    self.sessions.save(session)

    # 8. 返回响应
    return OutboundMessage(
        channel=msg.channel,
        chat_id=msg.chat_id,
        content=final_content
    )
```

**执行流程图：**

```
                    ┌─────────────────────┐
                    │    接收消息         │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  是系统消息？       │
                    └──────────┬──────────┘
                               │
              ┌────────────────┴────────────────┐
              │ 是                              │ 否
              ▼                                 ▼
    ┌─────────────────────┐          ┌─────────────────────┐
    │ 处理子代理通知      │          │ 获取/创建会话       │
    └─────────────────────┘          └──────────┬──────────┘
                                               │
                                               ▼
                                    ┌─────────────────────┐
                                    │ 更新工具上下文      │
                                    └──────────┬──────────┘
                                               │
                                               ▼
                                    ┌─────────────────────┐
                                    │ 构建消息列表        │
                                    │ (系统提示+历史+当前) │
                                    └──────────┬──────────┘
                                               │
                     ┌─────────────────────────┼─────────────────────────┐
                     │                         ▼                         │
                     │              ┌─────────────────────┐              │
                     │              │    调用 LLM         │              │
                     │              └──────────┬──────────┘              │
                     │                         │                         │
                     │                         ▼                         │
                     │              ┌─────────────────────┐              │
                     │              │ 有工具调用？        │              │
                     │              └──────────┬──────────┘              │
                     │                         │                         │
                     │         ┌───────────────┴───────────────┐        │
                     │         │ 是                            │ 否      │
                     │         ▼                               ▼        │
                     │ ┌─────────────────────┐      ┌─────────────────┐ │
                     │ │ 执行工具            │      │ 获取最终内容    │ │
                     │ │ 添加结果到消息列表  │      │ 跳出循环        │ │
                     │ └──────────┬──────────┘      └─────────────────┘ │
                     │            │                                      │
                     │            │ 继续循环                             │
                     └────────────┘                                      │
                                                                         │
                                    ┌────────────────────────────────────┘
                                    ▼
                          ┌─────────────────────┐
                          │ 保存会话历史        │
                          └──────────┬──────────┘
                                     │
                                     ▼
                          ┌─────────────────────┐
                          │ 返回响应消息        │
                          └─────────────────────┘
```

## 五、辅助组件详解

### 5.1 消息总线（MessageBus）

消息总线是解耦通道和代理核心的关键组件：

```
class MessageBus:
    """
    Async message bus that decouples chat channels from the agent core.
    """

    def __init__(self):
        self.inbound: asyncio.Queue[InboundMessage] = asyncio.Queue()
        self.outbound: asyncio.Queue[OutboundMessage] = asyncio.Queue()
        self._outbound_subscribers: dict[str, list[Callable]] = {}

    asyncdef publish_inbound(self, msg: InboundMessage) -> None:
        """发布入站消息（来自渠道）"""
        await self.inbound.put(msg)

    asyncdef consume_inbound(self) -> InboundMessage:
        """消费入站消息（Agent Loop 调用）"""
        returnawait self.inbound.get()

    asyncdef publish_outbound(self, msg: OutboundMessage) -> None:
        """发布出站消息（来自 Agent）"""
        await self.outbound.put(msg)

    def subscribe_outbound(self, channel: str, callback) -> None:
        """订阅出站消息（渠道调用）"""
        if channel notin self._outbound_subscribers:

            self._outbound_subscribers[channel] = [ ]

        self._outbound_subscribers[channel].append(callback)
```

**设计模式：发布-订阅模式**

- 渠道（Telegram/WhatsApp/CLI）发布消息到  `inbound`  队列
- Agent Loop 从  `inbound`  队列消费消息
- Agent Loop 将响应发布到  `outbound`  队列
- 渠道订阅  `outbound`  队列，接收并发送响应

### 5.2 上下文构建器（ContextBuilder）

上下文构建器负责组装 LLM 的输入：

```
class ContextBuilder:
    """
    Builds the context (system prompt + messages) for the agent.
    """

    BOOTSTRAP_FILES = ["AGENTS.md", "SOUL.md", "USER.md", "TOOLS.md", "IDENTITY.md"]

    def build_system_prompt(self, skill_names: list[str] | None = None) -> str:
        """构建系统提示"""

        parts = [ ]

        # 1. 核心身份
        parts.append(self._get_identity())

        # 2. 引导文件（AGENTS.md, SOUL.md 等）
        bootstrap = self._load_bootstrap_files()
        if bootstrap:
            parts.append(bootstrap)

        # 3. 记忆上下文
        memory = self.memory.get_memory_context()
        if memory:
            parts.append(f"# Memory\n\n{memory}")

        # 4. 技能（渐进式加载）
        always_skills = self.skills.get_always_skills()
        if always_skills:
            always_content = self.skills.load_skills_for_context(always_skills)
            parts.append(f"# Active Skills\n\n{always_content}")

        # 5. 可用技能摘要
        skills_summary = self.skills.build_skills_summary()
        if skills_summary:
            parts.append(f"# Skills\n\n{skills_summary}")

        return"\n\n---\n\n".join(parts)

    def build_messages(
        self,
        history: list[dict],
        current_message: str,
        skill_names: list[str] | None = None,
        media: list[str] | None = None,
    ) -> list[dict]:
        """构建完整的消息列表"""

        messages = [ ]

        # 系统提示
        system_prompt = self.build_system_prompt(skill_names)
        messages.append({"role": "system", "content": system_prompt})

        # 历史消息
        messages.extend(history)

        # 当前消息（可能包含图片）
        user_content = self._build_user_content(current_message, media)
        messages.append({"role": "user", "content": user_content})

        return messages
```

**上下文层次结构：**

```
┌─────────────────────────────────────────────────────────────┐
│                      System Prompt                          │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐│
│  │ 核心身份 (Identity)                                      ││
│  │ - 我是 nanobot，一个 AI 助手                              ││
│  │ - 当前时间、工作区路径                                     ││
│  │ - 可用能力说明                                            ││
│  └─────────────────────────────────────────────────────────┘│
│  ┌─────────────────────────────────────────────────────────┐│
│  │ 引导文件 (Bootstrap Files)                               ││
│  │ - AGENTS.md: 代理指令                                    ││
│  │ - SOUL.md: 人格设定                                      ││
│  │ - USER.md: 用户信息                                      ││
│  └─────────────────────────────────────────────────────────┘│
│  ┌─────────────────────────────────────────────────────────┐│
│  │ 记忆 (Memory)                                            ││
│  │ - 长期记忆: memory/MEMORY.md                             ││
│  │ - 每日笔记: memory/YYYY-MM-DD.md                         ││
│  └─────────────────────────────────────────────────────────┘│
│  ┌─────────────────────────────────────────────────────────┐│
│  │ 技能 (Skills)                                            ││
│  │ - 常驻技能: 完整内容                                      ││
│  │ - 可用技能: 仅摘要                                        ││
│  └─────────────────────────────────────────────────────────┘│
├─────────────────────────────────────────────────────────────┤
│                    History Messages                          │
│  user: 之前的对话...                                         │
│  assistant: 之前的回复...                                    │
├─────────────────────────────────────────────────────────────┤
│                    Current Message                           │
│  user: 当前用户输入                                          │
└─────────────────────────────────────────────────────────────┘
```

### 5.3 工具注册表（ToolRegistry）

工具注册表管理所有可用工具：

```
class ToolRegistry:
    """Registry for agent tools."""

    def __init__(self):
        self._tools: dict[str, Tool] = {}

    def register(self, tool: Tool) -> None:
        """注册工具"""
        self._tools[tool.name] = tool

    def get_definitions(self) -> list[dict]:
        """获取所有工具定义（OpenAI 格式）"""
        return [tool.to_schema() for tool in self._tools.values()]

    asyncdef execute(self, name: str, params: dict) -> str:
        """执行工具"""
        tool = self._tools.get(name)
        ifnot tool:
            returnf"Error: Tool '{name}' not found"

        try:
            # 参数验证
            errors = tool.validate_params(params)
            if errors:
                returnf"Error: Invalid parameters: " + "; ".join(errors)
            returnawait tool.execute(**params)
        except Exception as e:
            returnf"Error executing {name}: {str(e)}"
```

### 5.4 工具基类（Tool）

所有工具都继承自  `Tool`  抽象基类：

```
class Tool(ABC):
    """Abstract base class for agent tools."""

    @property
    @abstractmethod
    def name(self) -> str:
        """工具名称"""
        pass

    @property
    @abstractmethod
    def description(self) -> str:
        """工具描述"""
        pass

    @property
    @abstractmethod
    def parameters(self) -> dict:
        """参数的 JSON Schema"""
        pass

    @abstractmethod
    asyncdef execute(self, **kwargs) -> str:
        """执行工具"""
        pass

    def validate_params(self, params: dict) -> list[str]:
        """验证参数"""
        # 根据 JSON Schema 验证参数
        ...

    def to_schema(self) -> dict:
        """转换为 OpenAI 函数格式"""
        return {
            "type": "function",
            "function": {
                "name": self.name,
                "description": self.description,
                "parameters": self.parameters,
            }
        }
```

### 5.5 会话管理器（SessionManager）

会话管理器负责持久化对话历史：

```
class SessionManager:
    """Manages conversation sessions."""

    def __init__(self, workspace: Path):
        self.sessions_dir = Path.home() / ".nanobot" / "sessions"
        self._cache: dict[str, Session] = {}

    def get_or_create(self, key: str) -> Session:
        """获取或创建会话"""
        if key in self._cache:
            return self._cache[key]

        session = self._load(key)
        if session isNone:
            session = Session(key=key)

        self._cache[key] = session
        return session

    def save(self, session: Session) -> None:
        """保存会话到磁盘（JSONL 格式）"""
        path = self._get_session_path(session.key)

        with open(path, "w") as f:
            # 写入元数据
            f.write(json.dumps({
                "_type": "metadata",
                "created_at": session.created_at.isoformat(),
                "updated_at": session.updated_at.isoformat(),
            }) + "\n")

            # 写入消息
            for msg in session.messages:
                f.write(json.dumps(msg) + "\n")
```

**会话文件格式（JSONL）：**

```
{"_type": "metadata", "created_at": "2024-01-15T10:30:00", "updated_at": "2024-01-15T11:00:00"}
{"role": "user", "content": "你好", "timestamp": "2024-01-15T10:30:00"}
{"role": "assistant", "content": "你好！有什么我可以帮助你的吗？", "timestamp": "2024-01-15T10:30:05"}
{"role": "user", "content": "帮我查一下天气", "timestamp": "2024-01-15T10:31:00"}
{"role": "assistant", "content": "好的，我来帮你查询天气...", "timestamp": "2024-01-15T10:31:10"}
```

### 5.6 子代理管理器（SubagentManager）

子代理用于执行后台任务：

```
class SubagentManager:
    """Manages background subagent execution."""

    asyncdef spawn(
        self,
        task: str,
        label: str | None = None,
        origin_channel: str = "cli",
        origin_chat_id: str = "direct",
    ) -> str:
        """生成子代理执行后台任务"""
        task_id = str(uuid.uuid4())[:8]

        # 创建后台任务
        bg_task = asyncio.create_task(
            self._run_subagent(task_id, task, label, origin)
        )
        self._running_tasks[task_id] = bg_task

        returnf"Subagent started (id: {task_id})"

    asyncdef _run_subagent(self, task_id, task, label, origin):
        """执行子代理任务"""
        # 构建子代理专用工具集（无 message、spawn）
        tools = ToolRegistry()
        tools.register(ReadFileTool())
        tools.register(WriteFileTool())
        tools.register(ExecTool(...))
        tools.register(WebSearchTool(...))

        # 子代理循环（最多 15 次迭代）
        max_iterations = 15
        iteration = 0

        while iteration < max_iterations:
            iteration += 1

            response = await self.provider.chat(
                messages=messages,
                tools=tools.get_definitions(),
            )

            if response.has_tool_calls:
                # 执行工具...
            else:
                final_result = response.content
                break

        # 通过消息总线通知主代理
        await self._announce_result(task_id, label, task, final_result, origin)
```

**子代理 vs 主代理对比：**

| 特性 | 主代理 | 子代理 |
| --- | --- | --- |
| 最大迭代次数 | 20 | 15 |
| message 工具 | ✓ | ✗ |
| spawn 工具 | ✓ | ✗ |
| 会话历史 | 完整 | 无 |
| 执行方式 | 同步 | 后台异步 |
| 结果通知 | 直接返回 | 通过消息总线 |

## 六、LLM 提供者实现

nanobot 使用 LiteLLM 实现多提供者支持：

```
class LiteLLMProvider(LLMProvider):
    """
    LLM provider using LiteLLM for multi-provider support.
    Supports OpenRouter, Anthropic, OpenAI, Gemini, and more.
    """

    asyncdef chat(
        self,
        messages: list[dict],
        tools: list[dict] | None = None,
        model: str | None = None,
        max_tokens: int = 4096,
        temperature: float = 0.7,
    ) -> LLMResponse:
        """发送聊天完成请求"""
        model = model or self.default_model

        # 根据提供者添加前缀
        if self.is_openrouter andnot model.startswith("openrouter/"):
            model = f"openrouter/{model}"

        kwargs = {
            "model": model,
            "messages": messages,
            "max_tokens": max_tokens,
            "temperature": temperature,
        }

        if tools:
            kwargs["tools"] = tools
            kwargs["tool_choice"] = "auto"

        response = await acompletion(**kwargs)
        return self._parse_response(response)

    def _parse_response(self, response) -> LLMResponse:
        """解析 LLM 响应"""
        choice = response.choices[0]
        message = choice.message

        tool_calls = [ ]

        if message.tool_calls:
            for tc in message.tool_calls:
                tool_calls.append(ToolCallRequest(
                    id=tc.id,
                    name=tc.function.name,
                    arguments=json.loads(tc.function.arguments),
                ))

        return LLMResponse(
            content=message.content,
            tool_calls=tool_calls,
            finish_reason=choice.finish_reason,
        )
```

**支持的 LLM 提供者：**

| 提供者 | 前缀 | 示例模型 |
| --- | --- | --- |
| OpenRouter |  `openrouter/`  |  `openrouter/anthropic/claude-opus-4-5`  |
| Anthropic |  `anthropic/`  |  `anthropic/claude-opus-4-5`  |
| OpenAI |  `openai/`  |  `openai/gpt-4o`  |
| Gemini |  `gemini/`  |  `gemini/gemini-2.0-flash`  |
| vLLM |  `hosted_vllm/`  |  `hosted_vllm/llama-3.1-8b`  |
| Zhipu |  `zai/`  |  `zai/glm-4.7-flash`  |

## 七、消息事件定义

### 7.1 入站消息（InboundMessage）

```
@dataclass
class InboundMessage:
    """Message received from a chat channel."""

    channel: str      # telegram, whatsapp, cli, system
    sender_id: str    # 用户标识
    chat_id: str      # 聊天/频道标识
    content: str      # 消息文本
    timestamp: datetime = field(default_factory=datetime.now)
    media: list[str] = field(default_factory=list)  # 媒体文件路径
    metadata: dict = field(default_factory=dict)    # 渠道特定数据

    @property
    def session_key(self) -> str:
        """会话唯一标识"""
        returnf"{self.channel}:{self.chat_id}"
```

### 7.2 出站消息（OutboundMessage）

```
@dataclass
class OutboundMessage:
    """Message to send to a chat channel."""

    channel: str
    chat_id: str
    content: str
    reply_to: str | None = None
    media: list[str] = field(default_factory=list)
    metadata: dict = field(default_factory=dict)
```

## 八、启动与运行

### 8.1 网关模式启动

```
@app.command()
def gateway(port: int = 18790):
    """Start the nanobot gateway."""

    # 创建核心组件
    bus = MessageBus()
    provider = LiteLLMProvider(api_key=api_key, default_model=model)

    # 创建 Agent Loop
    agent = AgentLoop(
        bus=bus,
        provider=provider,
        workspace=workspace_path,
        max_iterations=config.agents.defaults.max_tool_iterations,
    )

    # 创建渠道管理器
    channels = ChannelManager(config, bus)

    asyncdef run():
        await asyncio.gather(
            agent.run(),           # 运行 Agent Loop
            channels.start_all(),  # 启动所有渠道
        )

    asyncio.run(run())
```

### 8.2 CLI 直接交互

```
@app.command()
def agent(message: str = None, session_id: str = "cli:default"):
    """Interact with the agent directly."""

    bus = MessageBus()
    provider = LiteLLMProvider(...)
    agent_loop = AgentLoop(bus=bus, provider=provider, ...)

    if message:
        # 单条消息模式
        asyncdef run_once():
            response = await agent_loop.process_direct(message, session_id)
            print(response)
        asyncio.run(run_once())
    else:
        # 交互模式
        asyncdef run_interactive():
            whileTrue:
                user_input = input("You: ")
                response = await agent_loop.process_direct(user_input, session_id)
                print(f"nanobot: {response}")
        asyncio.run(run_interactive())
```

## 九、技术亮点总结

### 9.1 极简设计

- 核心循环仅约 200 行 ：  `loop.py`  全文仅 338 行，核心逻辑约 200 行
- 清晰的职责划分 ：每个组件职责单一，易于理解和修改

### 9.2 优雅的解耦

```
┌────────────┐    ┌────────────┐    ┌────────────┐
│  Channels  │◄──►│ MessageBus │◄──►│ AgentLoop  │
└────────────┘    └────────────┘    └────────────┘
     渠道层           通信层            处理层
```

### 9.3 安全机制

- 迭代限制 ：  `max_iterations=20`  防止无限循环
- 工作区限制 ：  `restrict_to_workspace`  限制文件操作范围
- 命令超时 ：  `exec`  工具有超时设置
- 参数验证 ：工具执行前验证参数

### 9.4 可扩展性

- 工具插件化 ：继承  `Tool`  基类即可添加新工具
- 提供者插件化 ：继承  `LLMProvider`  即可支持新模型
- 渠道插件化 ：继承  `Channel`  基类即可支持新渠道

### 9.5 异步优先

- 全程使用  `asyncio`  实现非阻塞操作
- 子代理使用  `asyncio.create_task`  后台执行
- 消息队列使用  `asyncio.Queue`

## 十、结语

nanobot 的 Agent Loop 展示了如何用极简的代码实现一个功能完整的 AI Agent。其设计哲学是：

> **"Simplicity is the ultimate sophistication."** （简约是终极的复杂）

通过清晰的架构设计、优雅的解耦方式、以及对核心功能的专注，nanobot 用约 4000 行代码实现了：

- 多渠道消息处理
- LLM 调用与工具执行循环
- 会话历史持久化
- 记忆与技能系统
- 子代理后台任务
- 定时任务调度

这对于希望理解 Agent 工作原理、进行 Agent 研究、或构建轻量级 AI 助手的开发者来说，是一个极佳的学习和参考资源。


---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038038&idx=1&sn=523e4b27b7f50c683616918ac376a0dd&chksm=812015c3b6579cd5657f40469349ff6ec077baa714a0939b3711968a8d8c013ff4f337524f77
