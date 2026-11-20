---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039828&idx=1&sn=0cb3318205f20a778e3d6d7eb62a0846&chksm=81201cc1b65795d747ca4e23cb5b9e7e168955f5b31c9b74867543889898cd3791aa4852fb9d"
title: "Hermes Agent 15 | ACP 适配器：让 Hermes Agent 进入你的编辑器"
account: "ArchSynapse AI"
published_at: "2026-05-21 20:00:00"
saved_at: "2026-11-16 09:16:38"
sync_id: "art_cc73186cd7ba463b881a33642843accc"
parse_status: "ok"
---

# Hermes Agent 15 | ACP 适配器：让 Hermes Agent 进入你的编辑器

# 最强大的工具不是让你离开工作环境的工具，而是融入其中的工具。

> 前两讲我们在 Telegram 和 Slack 上跑通了 Hermes。这一讲换个方向——不是消息平台，而是你每天写代码的地方：**编辑器**。Hermes 通过 ACP（Agent Client Protocol）协议接入 VS Code、Zed、JetBrains，让同一套 Agent 能力直接嵌入 IDE。你不需要切到终端，不需要开另一个窗口——直接在编辑器里对话、看 diff、审批命令。

## 先说清楚 ACP 是什么

ACP 不是 Hermes 发明的。它是一套开放协议，定义了**编辑器（客户端）和 AI Agent（服务端）之间的通信规范**。如果你熟悉 LSP（Language Server Protocol），可以把 ACP 理解为"AI Agent 版的 LSP"——一套 JSON-RPC 协议，跑在 stdio 上，让编辑器和 Agent 能互相理解。

ACP 定义了几件事：

- Session 生命周期 ：新建、加载、恢复、fork、列出会话
- Prompt 执行 ：用户输入 → Agent 处理 → 流式返回
- 工具调用展示 ：文件 diff、终端命令、搜索结果等在编辑器里原生渲染
- 权限审批 ：危险操作弹出确认对话框
- 模型切换 ：编辑器内选择模型和 provider
- 客户端 MCP 服务器 ：编辑器向 Agent 注入额外工具

Hermes 实现的是 ACP 的**服务端**。编辑器安装 ACP 客户端插件后，通过 stdio 启动  `hermes acp` ，两端就连上了。

## 与 Claude Code / Copilot 的协作模式对比

理解 ACP 最好的方式是跟你已经熟悉的东西对比。

### Claude Code

Claude Code 是 Anthropic 的官方 CLI 工具。它跑在终端里，也能通过 IDE 扩展在编辑器内使用。但 Claude Code **只绑定 Anthropic 的模型**——你不能换成 GPT-4o 或 Llama。它的工具集、记忆系统、技能系统都是 Claude Code 自己的实现。

### GitHub Copilot

Copilot 深度集成在 VS Code 里，以补全和聊天为主。它的 Agent 模式（Copilot Chat with @workspace）可以读文件、搜索代码，但工具集相对封闭——你不能给它加一个自定义的浏览器自动化工具。

### Hermes via ACP

Hermes 的定位不同：

- 模型无关 ——OpenRouter 上的 200+ 模型、Anthropic 直连、OpenAI 直连、本地 Ollama，随便切
- 工具集开放 ——  `hermes-acp`  工具集包含 27 个内置工具，还能通过客户端 MCP 服务器动态注入编辑器提供的工具
- 有记忆和技能 ——跨会话的 MEMORY.md、自动创建的 SKILL.md 在编辑器里一样生效
- 会话持久化 ——编辑器关掉再打开，之前的对话还在

代价是：Hermes 不像 Copilot 那样有深度的 IDE 原生集成（比如内联补全、语义高亮）。ACP 协议的能力边界决定了它更适合"对话式 Agent"而不是"输入法式补全"。

## 架构：从编辑器到 AIAgent 的完整链路

```
┌──────────────────────────────────────────────────────┐
│ 编辑器（VS Code / Zed / JetBrains）                   │
│  ACP 客户端插件                                       │
│  + 可选：客户端 MCP 服务器（提供编辑器侧工具）         │
└──────────────┬───────────────────────────────────────┘
               │  JSON-RPC over stdio
               │  stdout: ACP 帧  │  stderr: 日志
┌──────────────▼───────────────────────────────────────┐
│ hermes acp                                            │
│                                                       │
│  HermesACPAgent (acp_adapter/server.py)               │
│  ├─ on_connect()       — 存储连接句柄                  │
│  ├─ initialize()       — 协议握手，声明能力            │
│  ├─ new_session()      — 创建会话 + 注册 MCP 服务器   │
│  ├─ prompt()           — 核心：运行 Agent 主循环       │
│  ├─ cancel()           — 中断执行                      │
│  ├─ fork_session()     — deep-copy 历史到新会话        │
│  ├─ list_sessions()    — 列出所有会话                  │
│  └─ set_session_model() — 切换模型                     │
│                                                       │
│  SessionManager (acp_adapter/session.py)              │
│  ├─ 内存 + state.db 双层持久化                        │
│  └─ 工作目录绑定：编辑器的 cwd → Agent 的文件操作     │
│                                                       │
│  事件桥接 (acp_adapter/events.py)                     │
│  ├─ tool_progress_cb → ToolCallStart（编辑器看到 diff）│
│  ├─ step_cb           → ToolCallComplete              │
│  ├─ thinking_cb       → 流式推理文本                   │
│  └─ message_cb        → 流式响应文本                   │
└──────────────┬───────────────────────────────────────┘
               │
┌──────────────▼───────────────────────────────────────┐
│ AIAgent (run_agent.py)                                │
│  同一套模型调用、工具系统、记忆/技能                   │
│  工具集："hermes-acp"（27 个面向编码的工具）           │
└──────────────────────────────────────────────────────┘
```

关键的设计选择：**stdout 必须尽量干净**。ACP 协议的 JSON-RPC 帧走 stdout，因此 ACP 适配层会主动把 logging 路由到 stderr，并把遵守  `agent._print_fn`  的 Agent 展示输出导向 stderr。更准确地说，这是“尽量把人类可读输出从 stdout 挪开”，而不是对仓库里所有  `print()`  做了全局重定向。

##  `hermes-acp`  工具集：为编辑器场景裁剪

不是所有 Hermes 工具都适合编辑器。你不会在 VS Code 里给 Agent 发 Telegram 消息，也不会在 IDE 里让它管理 Cron 定时任务。 `hermes-acp`  工具集（ `toolsets.py`  第 241 行）做了针对性裁剪：

```
"hermes-acp": {
    "description": "Editor integration (VS Code, Zed, JetBrains) — "
                   "coding-focused tools without messaging, audio, or clarify UI",
    "tools": [
        "web_search", "web_extract",
        "terminal", "process",
        "read_file", "write_file", "patch", "search_files",
        "vision_analyze",
        "skills_list", "skill_view", "skill_manage",
        "browser_navigate", "browser_snapshot", "browser_click",
        "browser_type", "browser_scroll", "browser_back",
        "browser_press", "browser_get_images",
        "browser_vision", "browser_console",
        "todo", "memory",
        "session_search",
        "execute_code", "delegate_task",
    ],
}
```

27 个工具，覆盖文件操作、终端、搜索、浏览器自动化、记忆/技能、子任务委派。**刻意排除了**： `send_message` （消息投递）、 `cronjob` （定时任务）、 `clarify` （交互式确认 UI）、TTS/音频类工具——这些在编辑器场景下没有意义。

## Session 管理：编辑器关了再开，对话还在

ACP 模式的会话管理是双层的：内存 + 数据库。

### SessionState

 `SessionState` （ `acp_adapter/session.py`  第 120 行）是单个会话的完整状态：

```
@dataclass
class SessionState:
    session_id: str
    agent: Any          # AIAgent 实例
    cwd: str = "."
    model: str = ""
    history: List[Dict[str, Any]] = field(default_factory=list)
    cancel_event: Any = None  # threading.Event
```

### 创建与恢复

 `SessionManager` （第 132 行）在内存中维护一个  `_sessions`  字典，同时写入默认的  `~/.hermes/state.db` （共享的 SessionDB；如果启用了 profile，则随当前  `HERMES_HOME`  切换）。

```
def create_session(self, cwd: str = ".") -> SessionState:
    session_id = str(uuid.uuid4())
    agent = self._make_agent(session_id=session_id, cwd=cwd)
    state = SessionState(
        session_id=session_id, agent=agent, cwd=cwd,
        model=getattr(agent, "model", "") or "",
        cancel_event=threading.Event(),
    )
    self._sessions[session_id] = state
    _register_task_cwd(session_id, cwd)
    self._persist(state)
    return state
```

当编辑器重启后调用  `load_session`  或  `resume_session` ， `get_session()`  先查内存，没有就从  `state.db`  恢复：

```
def get_session(self, session_id: str) -> Optional[SessionState]:
    state = self._sessions.get(session_id)
    if state is not None:
        return state
    return self._restore(session_id)  # 从数据库恢复
```

因为用的是 Hermes 共用的  `state.db` ，ACP 会话也能被  `session_search`  工具搜索到——在 CLI 里搜到你之前在 VS Code 里的对话，是完全正常的。

### 工作目录绑定

编辑器打开的项目在  `/Users/alice/my-project` ，但  `hermes acp`  进程可能在  `/usr/local/bin`  启动。怎么保证 Agent 的文件操作在正确的目录下？

 `_register_task_cwd()` （第 97 行）把 session_id 和编辑器的 cwd 绑定：

```
def _register_task_cwd(task_id: str, cwd: str) -> None:
    from tools.terminal_tool import register_task_env_overrides
    register_task_env_overrides(task_id, {"cwd": cwd})
```

之后， `terminal` 、 `read_file` 、 `write_file`  等工具在执行时，会用  `task_id`  查找到这个 cwd 覆盖——Agent 的文件操作自动以编辑器的工作区为根目录。

### Fork：从当前对话分叉

 `fork_session()`  用  `copy.deepcopy()`  把一个会话的完整历史复制到新会话。使用场景：你在一段对话里讨论了一个重构方案，想基于当前上下文开一个分支去尝试另一种思路——fork 一下，两条线互不干扰。

## 事件桥接：Agent 的工具调用怎么变成编辑器里的 diff

这是 ACP 适配器最有技术含量的部分。

AIAgent 运行在同步的  `ThreadPoolExecutor`  线程里（ `server.py`  第 71 行， `max_workers=4` ），ACP 的 JSON-RPC 通信跑在异步事件循环上。两者之间需要桥接。

 `acp_adapter/events.py`  定义了 4 个 callback 工厂函数：

### 1. tool_progress_cb：工具开始执行

```
def make_tool_progress_cb(conn, session_id, loop, tool_call_ids, tool_call_meta):
    def _tool_progress(event_type, name=None, preview=None, args=None, **kwargs):
        if event_type != "tool.started":
            return
        tc_id = make_tool_call_id()
        # ... FIFO 队列跟踪同名并行工具调用
        update = build_tool_start(tc_id, name, args)
        _send_update(conn, session_id, loop, update)
    return _tool_progress
```

当 Agent 开始执行一个工具时（比如  `write_file` ），这个回调触发，通过  `asyncio.run_coroutine_threadsafe()`  把  `ToolCallStart`  事件发回编辑器。编辑器侧的 ACP 客户端收到后，就可以**实时显示**正在写的文件、正在执行的命令。

对于  `write_file`  和  `patch`  这类编辑操作，回调还会在执行前用  `capture_local_edit_snapshot()`  拍一个快照（第 91 行）——这样工具完成后可以算出精确的 diff 呈现给用户。

### 2. step_cb：工具执行完成

```
def make_step_cb(conn, session_id, loop, tool_call_ids, tool_call_meta):
    def _step(api_call_count, prev_tools=None):
        for tool_info in prev_tools:
            # 从 FIFO 队列匹配 tool_call_id
            tc_id = queue.popleft()
            update = build_tool_complete(tc_id, tool_name, result, args, snapshot)
            _send_update(conn, session_id, loop, update)
    return _step
```

工具完成时，用 FIFO 队列把完成事件和对应的开始事件配对（处理同名工具并行调用的情况），发送  `ToolCallComplete`  和结果。

### 3. thinking_cb：推理过程流式输出

```
def _thinking(text: str) -> None:
    update = acp.update_agent_thought_text(text)
    _send_update(conn, session_id, loop, update)
```

模型的 extended thinking / reasoning 内容实时流式发给编辑器，编辑器可以在 UI 上展示"Agent 正在思考..."的过程。

### 4. message_cb：响应文本流式输出

```
def _message(text: str) -> None:
    update = acp.update_agent_message_text(text)
    _send_update(conn, session_id, loop, update)
```

Agent 的最终回复文字分 chunk 流式推送，编辑器实时渲染。

### 线程桥接的核心

所有回调内部都用同一个  `_send_update()`  函数：

```
def _send_update(conn, session_id, loop, update):
    future = asyncio.run_coroutine_threadsafe(
        conn.session_update(session_id, update), loop
    )
    future.result(timeout=5)
```

 `asyncio.run_coroutine_threadsafe`  是关键——它把 worker 线程里的同步调用安全地投递到主线程的异步事件循环上。 `timeout=5`  秒防止死锁。

## 工具渲染：让编辑器知道"这是一个 diff"

仅仅把工具调用通知给编辑器不够——编辑器需要知道**怎么渲染**这个工具。一个  `patch`  调用应该显示为文件 diff，一个  `terminal`  调用应该显示为命令输出，一个  `web_search`  应该显示为搜索结果。

 `acp_adapter/tools.py`  负责这个映射。

### ToolKind 映射

 `TOOL_KIND_MAP` （第 20 行）把 Hermes 工具名映射到 ACP 的  `ToolKind` ：

```
TOOL_KIND_MAP = {
    "read_file": "read",
    "write_file": "edit",
    "patch": "edit",
    "search_files": "search",
    "terminal": "execute",
    "process": "execute",
    "web_search": "fetch",
    "web_extract": "fetch",
    "browser_navigate": "fetch",
    "browser_snapshot": "read",
    "delegate_task": "execute",
    "vision_analyze": "read",
    "_thinking": "think",
    # ... 其他工具默认 "other"
}
```

编辑器收到  `ToolKind`  后决定用什么 UI 组件渲染—— `"edit"`  类型会显示文件 diff 面板， `"execute"`  类型显示终端输出框， `"search"`  类型显示搜索结果列表。

### 人类可读的工具标题

 `build_tool_title()` （第 63 行）为每个工具调用生成简短的标题：

```
def build_tool_title(tool_name, args):
    if tool_name == "terminal":
        cmd = args.get("command", "")
        return f"terminal: {cmd[:77]}..."  # 截断长命令
    if tool_name == "read_file":
        return f"read: {args.get('path', '?')}"
    if tool_name == "patch":
        return f"patch ({args.get('mode', 'replace')}): {args.get('path', '?')}"
    # ...
```

在编辑器里，用户看到的不是  `tool_call_id: tc-3a8f2c...` ，而是  `patch (replace): src/main.py` ——一目了然。

## 客户端 MCP 服务器：编辑器向 Agent 注入工具

这是 ACP 模式特有的能力：**编辑器可以把自己的 MCP 服务器注册到 Agent 里**。

### 什么是客户端 MCP 服务器

MCP（Model Context Protocol）是一个工具注册协议。在正常的 Hermes 使用中，MCP 服务器是 Agent 连接的外部服务——比如一个提供 GitHub 操作的 MCP 服务器。

在 ACP 模式下，方向反过来了：**编辑器本身运行着 MCP 服务器**（比如 VS Code 的内置文件系统 MCP、代码智能 MCP），在创建 session 时把这些服务器的连接信息传给 Agent。

### 注册流程

 `_register_session_mcp_servers()` （ `server.py`  第 244 行）处理注册：

```
async def _register_session_mcp_servers(self, state, mcp_servers):
    config_map = {}
    for server in mcp_servers:
        name = server.name
        if isinstance(server, McpServerStdio):
            config = {
                "command": server.command,
                "args": list(server.args),
                "env": {item.name: item.value for item in server.env},
            }
        else:  # McpServerHttp / McpServerSse
            config = {
                "url": server.url,
                "headers": {item.name: item.value for item in server.headers},
            }
        config_map[name] = config

    await asyncio.to_thread(register_mcp_servers, config_map)
```

注册完成后，刷新 Agent 的工具表面：

```
state.agent.tools = get_tool_definitions(
    enabled_toolsets=["hermes-acp"],
    disabled_toolsets=disabled_toolsets,
    quiet_mode=True,
)
state.agent.valid_tool_names = {

    tool["function"]["name"] for tool in state.agent.tools or [ ]

}
invalidate = getattr(state.agent, "_invalidate_system_prompt", None)
if callable(invalidate):
    invalidate()
```

最后一行很关键—— `_invalidate_system_prompt()`  强制重建系统提示词，让 Agent 在下一次 API 调用时看到新注册的 MCP 工具。

支持三种 MCP 传输方式： `McpServerStdio` （命令行启动）、 `McpServerHttp` （HTTP 端点）、 `McpServerSse` （Server-Sent Events）。这意味着编辑器可以把任意外部能力注入进来——数据库查询、CI/CD 操作、内部 API 调用——只要它有一个 MCP 接口。

## 权限审批：危险命令在编辑器里弹窗确认

Agent 要执行  `rm -rf build/`  这种命令时，不能偷偷摸摸就跑了。ACP 模式下，审批流程桥接到编辑器。

 `make_approval_callback()` （ `acp_adapter/permissions.py`  第 26 行）创建桥接回调：

```
def _callback(command: str, description: str) -> str:
    options = [
        PermissionOption(option_id="allow_once", kind="allow_once", name="Allow once"),
        PermissionOption(option_id="allow_always", kind="allow_always", name="Allow always"),
        PermissionOption(option_id="deny", kind="reject_once", name="Deny"),
    ]
    coro = request_permission_fn(
        session_id=session_id, tool_call=tool_call, options=options,
    )
    future = asyncio.run_coroutine_threadsafe(coro, loop)
    response = future.result(timeout=60.0)
    # ...
```

三个选项：

- Allow once ：仅允许这一次
- Allow always ：以后同类命令都允许
- Deny ：拒绝

60 秒超时——如果用户没反应，默认拒绝。超时和异常都走安全路径（deny），不会因为网络抖动就自动放行。

这个回调在  `prompt()`  执行前安装到  `terminal_tool` ，执行后恢复原来的回调——保证 ACP 的审批逻辑不会泄漏到其他使用场景。

## 斜杠命令：不经过 LLM 的本地快捷操作

ACP 模式支持 7 个斜杠命令，在  `prompt()`  入口处被拦截，不走 Agent 主循环：

| 命令 | 说明 |
| --- | --- |
|  `/help`  | 列出所有可用命令 |
|  `/model [name]`  | 查看或切换当前模型 |
|  `/tools`  | 列出可用工具及描述 |
|  `/context`  | 显示对话消息数量（按角色统计） |
|  `/reset`  | 清空对话历史 |
|  `/compact`  | 压缩对话上下文 |
|  `/version`  | 显示 Hermes 版本 |

这些命令在  `_handle_slash_command()` （第 636 行）里本地处理。比如  `/model anthropic:claude-sonnet-4`  会走  `_cmd_model()` ，直接调用  `SessionManager._make_agent()`  重建当前 session 的 Agent——不需要一次 LLM 调用，也不会经过 ACP 协议层的  `set_session_model()` 。

命令列表还会通过  `_send_available_commands_update()`  推送给编辑器，编辑器可以在输入框里提供自动补全。

## 模型切换：编辑器内无缝换模型

 `set_session_model()` （ `server.py`  第 783 行）支持从**编辑器的模型选择器**切换模型。这和上面的  `/model`  是两条并行路径：前者是 ACP 协议方法，后者是 ACP 会话里的本地 slash command。

初始化时， `_build_model_state()`  会调用  `curated_models_for_provider()`  获取当前 provider 的推荐模型列表，以  `SessionModelState`  返回给编辑器。编辑器在 UI 上渲染一个下拉菜单让用户选择。

模型标识符用  `provider:model`  格式编码（比如  `anthropic:claude-sonnet-4` ）， `_resolve_model_selection()`  负责解析和归一化——无论输入来自模型选择器，还是  `/model`  命令，最终都走这套解析逻辑。即使用户直接输入模型名不带 provider，也能尝试通过  `detect_provider_for_model()`  自动推断。

切换模型后， `SessionManager`  重建 Agent 实例（新 provider + 新模型），但**保留对话历史**——不需要重新开始对话。

## 编辑器配置实战

### VS Code

安装一个 ACP 客户端扩展，在  `settings.json`  里加：

```
{
  "acpClient.agents": [
    {
      "name": "hermes-agent",
      "registryDir": "/path/to/hermes-agent/acp_registry"
    }
  ]
}
```

 `acp_registry/agent.json`  是注册清单：

```
{
  "schema_version": 1,
"name": "hermes-agent",
"display_name": "Hermes Agent",
"description": "AI agent by Nous Research with 90+ tools, persistent memory, and multi-platform support",
"icon": "icon.svg",
"distribution": {
    "type": "command",
    "command": "hermes",
    "args": ["acp"]
  }
}
```

 `distribution.type`  是  `"command"` ——意味着编辑器通过执行命令来启动 ACP 服务器，而不是连接到一个已运行的 HTTP 服务。编辑器会自动管理进程的生命周期。

### Zed

Zed 原生支持 ACP。在 settings 里配置：

```
{
  "agent_servers": {
    "hermes-agent": {
      "type": "custom",
      "command": "hermes",
      "args": ["acp"]
    }
  }
}
```

### JetBrains

安装 ACP 兼容的插件，指向  `acp_registry/`  目录即可。

### 前提条件

三个编辑器都需要：

- Hermes 已安装且在 PATH 上
- ACP 依赖已安装：  `pip install -e '.[acp]'`  （安装  `agent-client-protocol`  包）
- Provider 已配置（默认的  `~/.hermes/.env`  或  `~/.hermes/config.yaml`  里有模型凭证；profile 模式下随  `HERMES_HOME`  变化）

ACP 模式**没有自己的登录流程**——它复用 Hermes CLI 的配置。如果  `hermes chat`  能正常工作， `hermes acp`  就能用。

## ACP 模式的启动方式

三种等价的启动命令：

```
hermes acp          # CLI 子命令
hermes-acp          # 独立入口点
python -m acp_adapter  # 模块方式
```

启动后，进程在 stdio 上等待 ACP 客户端连接。ACP 适配层自己的日志会走 stderr，stdout 预留给 JSON-RPC 帧。换句话说，stdout 是协议通道，不应该承载人类可读的常规日志。

## 一些容易忽略的细节

### 并发

 `_executor = ThreadPoolExecutor(max_workers=4)`  意味着最多同时处理 4 个 prompt。这在单用户场景下绰绰有余——你不可能同时在 4 个编辑器标签页里让 Agent 执行任务。如果你开了多个项目窗口，每个窗口有自己的 session，但共享同一个 ACP 进程。

### cwd 跨平台归一化

 `_normalize_cwd_for_compare()` （ `session.py`  第 28 行）处理 Windows/WSL 路径差异：

```
match = re.match(r"^([A-Za-z]):[\/](.*)$", expanded)
if match:
    drive = match.group(1).lower()
    tail = match.group(2).replace("\", "/")
    expanded = f"/mnt/{drive}/{tail}"
```

 `C:\Users\alice\project`  和  `/mnt/c/Users/alice/project`  会被归一化到同一个路径——在 WSL 里用 VS Code Remote 开发时，编辑器发的是 Windows 路径，但 Hermes 可能跑在 WSL 里。这个归一化保证  `list_sessions(cwd=...)`  能正确匹配。

### 自动标题

 `prompt()`  完成后会调用  `maybe_auto_title()` （第 563 行）为会话生成标题。这个标题出现在编辑器的会话列表里——让你能区分"那个讨论数据库重构的对话"和"那个调试 CI 的对话"。

## 小结

这一讲我们拆开了 ACP 适配器的完整实现。

**协议层**：ACP 是 JSON-RPC over stdio 协议， `HermesACPAgent`  继承  `acp.Agent` ，实现了完整的 session 生命周期（new / load / resume / fork / list / cancel）和 prompt 执行。

**工具集**： `hermes-acp`  包含 27 个面向编码的工具，排除了消息投递、音频、Cron 等不适合编辑器的能力。工具调用通过  `ToolKind`  映射告诉编辑器"这是 diff / 命令 / 搜索"，编辑器据此选择渲染方式。

**事件桥接**：AIAgent 在 worker 线程里同步运行，4 个 callback 通过  `asyncio.run_coroutine_threadsafe()`  把工具开始/完成、推理过程、响应文本实时推送到主线程的 ACP 连接。

**客户端 MCP**：编辑器可以在创建 session 时注入自己的 MCP 服务器，Agent 动态刷新工具表面后就能调用这些编辑器侧的工具。支持 Stdio / HTTP / SSE 三种传输。

**持久化**：会话存到共享的  `state.db` ，编辑器重启后自动恢复。CLI 的  `session_search`  也能搜到 ACP 的会话。工作目录绑定保证文件操作在编辑器项目根目录下执行。

**审批**：危险命令桥接到编辑器弹窗，三个选项（allow once / allow always / deny），60 秒超时默认拒绝。

下一讲进入进阶篇—— **扩展机制**：General Plugin、Memory Provider、Context Engine，三条线打开 Hermes 的定制空间。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039828&idx=1&sn=0cb3318205f20a778e3d6d7eb62a0846&chksm=81201cc1b65795d747ca4e23cb5b9e7e168955f5b31c9b74867543889898cd3791aa4852fb9d
