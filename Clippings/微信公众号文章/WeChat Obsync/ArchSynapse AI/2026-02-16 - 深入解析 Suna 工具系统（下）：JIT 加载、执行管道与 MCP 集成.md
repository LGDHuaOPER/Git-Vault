---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038414&idx=1&sn=47b35ad1fe298f2ee34bbf8466f7b3c5&chksm=8120165bb6579f4d46754d210106201fd66a96c620d583c333b7a169c64ac31761e9dcb42b76"
title: "深入解析 Suna 工具系统（下）：JIT 加载、执行管道与 MCP 集成"
account: "ArchSynapse AI"
published_at: "2026-02-16 20:00:00"
saved_at: "2026-11-15 11:35:41"
sync_id: "art_09cbb235bd904ec3b337ebb48637081a"
parse_status: "ok"
---

# 深入解析 Suna 工具系统（下）：JIT 加载、执行管道与 MCP 集成

![图片 1](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_1.gif)

![图片 2](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_2.gif)

![图片 3](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_3.svg)

![图片 4](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_4.svg)

![图片 5](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_5.svg)

![图片 6](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_6.svg)

![图片 7](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_7.svg)

![图片 8](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_8.svg)

![图片 9](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_9.gif)

![图片 10](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_10.svg)

![图片 11](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_11.svg)

![图片 12](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_12.gif)

![图片 13](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_13.svg)

![图片 14](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_14.svg)

![图片 15](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_15.gif)

![图片 16](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_16.svg)

![图片 17](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_17.svg)

![图片 18](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_18.svg)

![图片 19](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_19.gif)

![图片 20](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_20.svg)

![图片 21](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_21.svg)

![图片 22](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_22.svg)

![图片 23](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_23.svg)

![图片 24](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_24.svg)

![图片 25](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_25.gif)

![图片 26](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_26.svg)

![图片 27](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_27.svg)

![图片 28](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_28.svg)

![图片 29](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_29.gif)

![图片 30](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_30.svg)

![图片 31](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_31.svg)

![图片 32](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_32.gif)

![图片 33](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_33.svg)

![图片 34](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_34.gif)

![图片 35](附件资源/深入解析%20Suna%20工具系统（下）：JIT%20加载、执行管道与%20MCP%20集成/img_35.gif)

# 一道残阳铺水中，半江瑟瑟半江红

> Agent 知道"有哪些工具"还远远不够，关键在于何时加载、如何执行、怎样扩展。Suna 工具系统的运行时机制，正是回答这些问题的精密引擎。

## 前情回顾

在上篇中，我们介绍了 Suna 工具系统的**定义层**——Tool 基类与三大装饰器、五大工具分类（45+ 工具）、沙箱工具基座、双轨注册制以及 ToolManager 的启动时注册机制。

本篇将深入**运行时机制**，包括：JIT 按需加载与依赖解析、Agent 自举流程、工具执行管道、MCP 外部集成、性能优化策略、权限控制以及跨轮次的工具记忆。

## 一、JIT 加载器：按需激活的核心引擎

**JIT（Just-In-Time）加载器**是 Suna 工具系统中最精巧的设计之一。它解决了一个核心矛盾：

> Agent 需要看到所有可能的工具（保证能力覆盖），但不应该在启动时加载所有工具（浪费资源并增加 LLM 的 Schema 开销）。

解决方案：**启动时只加载核心工具 + 最小索引，运行时由 Agent 按需激活所需工具。**

### 1.1 单工具激活流程

```
class JITLoader:
    @staticmethod
    async def activate_tool(tool_name, thread_manager, project_id=None, jit_config=None):
        # Step 1: 配置检查——该工具是否被允许激活？
        if jit_config:
            is_valid, error_msg = jit_config.validate_activation_request(tool_name)
            if not is_valid:
                return ActivationError(error_type=BLOCKED_BY_CONFIG, message=error_msg)

        # Step 2: 从静态注册表查找工具信息
        tool_info = get_tool_info(tool_name)    # (name, module_path, class_name)
        if not tool_info:
            return ActivationError(error_type=TOOL_NOT_FOUND, ...)

        # Step 3: 动态导入工具类
        _, module_path, class_name = tool_info
        tool_class = get_tool_class(module_path, class_name)

        # Step 4: 自动检测构造函数参数并构建 kwargs（核心亮点）
        detector = ParameterDetector()
        init_params = detector.detect_init_parameters(tool_class)
        kwargs = detector.build_kwargs(init_params, thread_manager, project_id)

        # Step 5: 注册到运行时注册表
        thread_manager.add_tool(tool_class, **kwargs)
        thread_manager.tool_registry.invalidate_function_cache()

        return ActivationSuccess(tool_name=tool_name, load_time_ms=elapsed_ms)
```

### 1.2 ParameterDetector：智能参数注入

JIT 加载的一个难点是——不同工具类有不同的构造函数签名。 `ParameterDetector`  通过**反射 + 命名约定**解决了这个问题：

```
class ParameterDetector:
    @staticmethod
    def detect_init_parameters(tool_class) -> Dict[str, type]:
        """通过反射获取构造函数的参数列表"""
        sig = inspect.signature(tool_class.__init__)
        params = {}
        for param_name, param in sig.parameters.items():
            if param_name == 'self':
                continue
            params[param_name] = param.annotation
        return params

    @staticmethod
    def _resolve_parameter(param_name, thread_manager, project_id):
        """按参数名约定解析对应的值"""
        if param_name == 'project_id':
            return project_id
        elif param_name == 'thread_id':
            return getattr(thread_manager, 'thread_id', None)
        elif param_name == 'thread_manager':
            return thread_manager
        elif param_name == 'db_connection':
            from core.services.supabase import DBConnection
            return DBConnection()
        elif param_name == 'account_id':
            return getattr(thread_manager, 'account_id', None)
        else:
            return None  # 未知参数跳过
```

**设计精妙之处**：只要工具类在构造函数中使用标准参数名（如  `project_id` 、 `thread_manager` ），就能被 JIT 加载器正确初始化—— **无需修改加载器代码，零适配成本**。这是典型的**约定大于配置**思想。

### 1.3 依赖解析：拓扑排序保证加载顺序

某些工具依赖其他工具才能正常工作。 `DependencyResolver`  使用**拓扑排序**确保正确的加载顺序：

```
# 工具依赖关系定义
TOOL_DEPENDENCIES = {
    'sb_presentation_tool': ['sb_files_tool', 'web_search_tool', 'image_search_tool'],
    'sb_image_edit_tool': ['sb_files_tool'],
    'sb_vision_tool': ['sb_files_tool'],
    'sb_expose_tool': ['sb_shell_tool'],
    'browser_tool': ['sb_files_tool'],
    'agent_creation_tool': ['sb_files_tool', 'agent_config_tool'],
}
```

当 Agent 请求加载  `sb_presentation_tool`  时，依赖解析器会自动补全所有依赖：

```
请求: [sb_presentation_tool]
    ↓ 递归解析依赖
    ↓ 发现依赖: sb_files_tool, web_search_tool, image_search_tool
    ↓ 拓扑排序
加载顺序: [sb_files_tool, web_search_tool, image_search_tool, sb_presentation_tool]
```

拓扑排序使用**Kahn 算法**实现，并用双优先队列确保"被直接请求的工具"优先加载：

```
class DependencyResolver:
    def topological_sort(self, tool_names, prioritized=None):
        """拓扑排序，优先排列被直接请求的工具"""
        prioritized = prioritized or set()

        # 1. 收集所有需要的工具（包括传递依赖）
        all_tools = set(tool_names)
        for tool in tool_names:
            all_tools.update(self.get_all_dependencies(tool))

        # 2. 构建入度表和邻接表
        in_degree = defaultdict(int)
        adj_list = defaultdict(list)
        for tool in all_tools:

            deps = self.dependencies.get(tool, [ ])

            for dep in deps:
                if dep in all_tools:
                    adj_list[dep].append(tool)
                    in_degree[tool] += 1

        # 3. 双队列 BFS——优先处理被直接请求的工具
        queue_priority = deque([t for t in all_tools if in_degree[t] == 0 and t in prioritized])
        queue_normal = deque([t for t in all_tools if in_degree[t] == 0 and t not in prioritized])

        result = [ ]

        while queue_priority or queue_normal:
            current = queue_priority.popleft() if queue_priority else queue_normal.popleft()
            result.append(current)
            for dependent in adj_list[current]:
                in_degree[dependent] -= 1
                if in_degree[dependent] == 0:
                    target = queue_priority if dependent in prioritized else queue_normal
                    target.append(dependent)

        # 4. 环检测
        if len(result) != len(all_tools):
            logger.warning("Circular dependency detected!")

        return result
```

### 1.4 批量激活与 MCP 混合加载

JIT 加载器还支持同时激活原生工具和 MCP 工具，两者采用不同策略：

```
@staticmethod
async def activate_multiple_with_mcp(tool_names, thread_manager, ...):
    """混合激活原生工具和 MCP 工具"""
    mcp_loader = getattr(thread_manager, 'mcp_loader', None)

    regular_tools = [ ]

    mcp_tools = [ ]

    # 1. 区分原生工具和 MCP 工具
    for tool_name in tool_names:
        if mcp_loader and await mcp_loader.is_tool_available(tool_name):
            mcp_tools.append(tool_name)
        else:
            regular_tools.append(tool_name)

    # 2. 原生工具：按依赖顺序串行激活（有依赖关系）
    if regular_tools:
        regular_result = await JITLoader.activate_multiple(regular_tools, ...)

    # 3. MCP 工具：并行激活（无依赖关系，追求速度）
    if mcp_tools:
        mcp_tasks = [JITLoader.activate_mcp_tool(name, ...) for name in mcp_tools]
        mcp_results = await asyncio.gather(*mcp_tasks, return_exceptions=True)
```

## 二、initialize_tools：Agent 自举的关键入口

 `initialize_tools`  是 Agent 与工具系统交互的**核心桥梁**。它本身就是  `ExpandMessageTool`  上的一个方法，允许 LLM 在需要时**主动"加载"其他工具并获取使用指南**：

```
async def initialize_tools(self, tool_names: str | List[str]) -> ToolResult:
    # 1. 参数标准化（支持单个字符串或数组）
    if isinstance(tool_names, str):
        tool_names = [tool_names]

    # 2. 验证工具名是否合法
    registry = get_tool_guide_registry()
    for tool_name in tool_names:
        if not registry.has_tool(tool_name):
            return self.fail_response(f"Tools not found: {tool_name}. Available: {available}")

    # 3. 并行激活所有工具（通过 JIT 加载器）
    activation_tasks = [
        JITLoader.activate_tool(name, self.thread_manager, project_id, jit_config)
        for name in valid_tool_names
    ]
    activation_results = await asyncio.gather(*activation_tasks, return_exceptions=True)

    # 4. 获取工具使用指南（先查 Redis 缓存，再查注册表）
    tool_cache = get_tool_cache()
    cached_guides = await tool_cache.get_multiple(valid_tool_names)

    guides = [ ]

    for tool_name in valid_tool_names:
        cached_guide = cached_guides.get(tool_name)
        if cached_guide:
            guides.append(cached_guide)       # 缓存命中
        else:
            guide = get_tool_guide(tool_name)  # 从 @tool_metadata 获取
            guides.append(guide)

    # 5. 持久化已激活的工具列表到线程元数据（用于跨轮次恢复）
    await self._save_dynamic_tools_to_metadata(successfully_activated)

    # 6. 返回使用指南给 LLM
    return self.success_response({
        "status": "success",
        "guides": "\n\n---\n\n".join(guides),
        "activated_tools": activated_tools
    })
```

**完整的"Agent 自举"流程**：

```
用户请求: "帮我生成一个竞品分析 PPT"
    ↓
LLM 看到系统提示词中的 Minimal Index（工具名列表）
    ↓
LLM 分析需要哪些工具
    ↓
LLM 调用: initialize_tools(["web_search_tool", "sb_presentation_tool", "browser_tool"])
    ↓
JIT 加载器:
  ├─ 依赖解析: sb_presentation_tool → 需要 sb_files_tool, web_search_tool, image_search_tool
  ├─ 拓扑排序: 确定加载顺序
  └─ 并行激活: 注册到运行时注册表
    ↓
返回详细使用指南给 LLM:
  ├─ web_search: 支持批量查询，query 参数可以是数组...
  ├─ create_slide: 参数包含 slide_data, template_id...
  └─ browser_navigate: 参数包含 url, wait_for...
    ↓
LLM 据此学会如何调用这些工具
    ↓
LLM 开始执行:
  web_search(query=["竞品A", "竞品B"]) → browser_navigate(url=...) → create_slide(...)
```

## 三、工具执行器：从 LLM 输出到实际调用

当 LLM 决定调用一个工具时， `ToolExecutor`  负责完成从 LLM 的 JSON 输出到实际函数调用的全过程。

### 3.1 完整执行管道

```
class ToolExecutor:
    def __init__(self, state, tool_registry, message_builder):
        self._state = state
        self._tool_registry = tool_registry
        self._message_builder = message_builder

    async def execute_tools(self, stream_start, assistant_message_id=None):
        """顺序执行所有待处理的工具调用"""
        # 从状态中取出 LLM 请求的工具调用列表
        pending = self._state.take_pending_tools()
        available_functions = self._tool_registry.get_available_functions()

        for tool_index, tc in enumerate(pending):
            name = tc["function"]["name"]       # 工具方法名
            args = tc["function"]["arguments"]   # 参数（JSON 字符串）

            # ① 发送"工具开始执行"状态（前端显示加载动画）
            yield build_tool_started(tc_id, name, tool_index, stream_start)

            # ② 执行工具
            output, success, error = await self._execute_single_tool(
                name, args, available_functions
            )

            # ③ 记录结果到运行状态
            self._state.record_tool_result(ToolResult(
                tool_call_id=tc_id,
                tool_name=name,
                success=success,
                output=output,
                error=error,
                execution_time_ms=exec_time,
            ), assistant_message_id)

            # ④ 发送工具执行结果（前端显示结果）
            yield build_tool_result(tc_id, name, output, success, error, ...)

            # ⑤ 发送"工具执行完成"状态
            yield build_tool_completed(tc_id, name, success, ...)

            # ⑥ 处理终止工具（ask/complete 会结束当前轮次）
            if name in {"ask", "complete"} and success:
                self._state.complete()
                yield build_termination_message()
```

### 3.2 单个工具的执行细节

```
async def _execute_single_tool(self, name, args, available_functions):
    # Step 1: 订阅层级权限检查（执行时检查，而非注册时过滤）
    account_id = getattr(self._state, 'account_id', None)
    if account_id:
        access_result = await check_tool_access_for_account(account_id, name)
        if not access_result.allowed:
            return json.dumps({
                "error": access_result.reason,
                "upgrade_required": access_result.upgrade_required,
                "current_tier": access_result.current_tier,
            }), False, access_result.reason

    # Step 2: 解析 JSON 参数并查找对应函数
    parsed = json.loads(args)
    tool_fn = available_functions.get(name)

    if tool_fn:
        # Step 3: 调用实际的工具方法
        result = await tool_fn(**parsed)

        # Step 4: 统一处理结果（兼容 ToolResult 和原始值）
        if hasattr(result, 'success') and hasattr(result, 'output'):
            return result.output, result.success, None if result.success else str(result.output)
        else:
            return result, True, None
    else:
        return None, False, f"Tool '{name}' not found"
```

### 3.3 执行管道中的关键设计

**流式输出**：整个执行过程通过  `async yield`  逐步向前端推送状态，用户可以实时看到：

- "正在执行 web_search..."（tool_started）
- 搜索结果（tool_result）
- "web_search 完成 ✓"（tool_completed）

**图片上下文处理**：如果工具返回中包含  `_image_context_data` ，执行器会自动将图片数据追加到对话状态中，确保后续 LLM 调用可以"看到"这些图片。

**终止工具处理**： `ask` （向用户提问）和  `complete` （任务完成）是特殊的终止工具。执行它们后，当前执行循环会被中断，控制权交还给用户或结束整个会话。

## 四、MCP 集成：连接外部世界

MCP（Model Context Protocol）是 Suna 连接外部服务（Gmail、Twitter、Slack、GitHub 等）的协议层。它有一套**独立于原生工具**的发现-执行流程。

### 4.1 为什么 MCP 需要独立处理？

原生工具（如  `web_search` 、 `create_file` ）的 Schema 是确定的、数量有限的，可以直接通过 Function Calling 暴露给 LLM。

但 MCP 工具数量庞大（Gmail 就有十几个操作）、且可以动态扩展。如果全部放入 Function Calling 的 Schema 中，会导致：

- Token 消耗爆炸（每次 LLM 调用都要传递全部 Schema）
- LLM 选择困难（工具太多反而降低准确率）

Suna 的解决方案：**原生工具直接暴露，MCP 工具按需发现**。

### 4.2 发现-执行两步流程

```
LLM: "用户想发一封邮件，我需要 Gmail 工具"
  ↓
LLM 调用: discover_mcp_tools(filter="GMAIL_SEND_MESSAGE,GMAIL_CREATE_EMAIL_DRAFT")
  ↓
MCPRegistry 查找匹配的工具，返回完整 Schema:
  {
    "GMAIL_SEND_MESSAGE": {
      "name": "GMAIL_SEND_MESSAGE",
      "description": "Send an email via Gmail",
      "parameters": { "to": "string", "subject": "string", "body": "string" }
    }
  }
  ↓
Schema 写入对话历史（永久可用，无需重复发现）
  ↓
LLM 调用: execute_mcp_tool(tool_name="GMAIL_SEND_MESSAGE", args={"to": "...", ...})
  ↓
MCPExecutionContext 执行实际的 MCP 调用
  ↓
返回执行结果
```

### 4.3 智能分离：隐藏 MCP Schema

运行时注册表在返回 Schema 时，会自动过滤 MCP 工具：

```
def get_openapi_schemas(self) -> List[Dict]:

    schemas = [ ]

    for tool_name, tool_info in self.tools.items():
        # 检测是否为 MCP 工具（通过实例类型和注册表双重判断）
        is_mcp_by_instance = 'MCPToolWrapper' in str(tool_instance.__class__.__name__)
        is_mcp_by_registry = mcp_registry.is_tool_available(tool_name)
        is_mcp_tool = is_mcp_by_instance or is_mcp_by_registry

        if not is_mcp_tool:
            schemas.append(tool_info['schema'].schema)  # 只暴露原生工具
        else:
            logger.debug(f"Hiding MCP tool: {tool_name}")
    return schemas
```

这样，LLM 的 Function Calling 参数中只有几十个原生工具的 Schema，而 MCP 工具通过  `discover_mcp_tools`  /  `execute_mcp_tool`  两个"代理方法"间接使用。

### 4.4 MCPRegistry 的 Schema 缓存

MCP 工具的 Schema 获取可能涉及网络请求，因此  `MCPRegistry`  实现了多层缓存：

```
class MCPRegistry:
    SCHEMA_CACHE_TTL_HOURS = 24               # Redis 缓存 24 小时
    SCHEMA_CACHE_KEY_PREFIX = "mcp_schema:"

    def __init__(self):
        self._tools: Dict[str, MCPToolInfo] = {}       # 内存缓存
        self._schema_cache: Dict[str, Dict] = {}       # 本地 Schema 缓存
        self._redis_client = None                       # Redis 持久化缓存
```

## 五、性能优化：启动预热与多层缓存

### 5.1 启动预热 (Warm-up)

 `warm_up_tools_cache()`  在服务进程启动时**预加载全部内容**，避免首次请求时的冷启动延迟：

```
def warm_up_tools_cache():
    """预加载工具类、预计算 Schema、预实例化无状态工具"""
    # Step 1: 导入所有工具类（避免首次 import 的 IO 延迟）
    tools_map = discover_tools()

    # Step 2: 预计算每个工具类的 Schema（不实例化，直接从类定义提取）
    for tool_name, tool_class in tools_map.items():
        schemas = _precompute_schemas_for_class(tool_class)
        _SCHEMA_CACHE[tool_class] = schemas

    # Step 3: 预实例化无状态工具（构造函数无参数的工具）
    STATELESS_TOOLS = {'expand_msg_tool', 'message_tool', 'task_list_tool', ...}
    for tool_name, tool_class in tools_map.items():
        if tool_name in STATELESS_TOOLS and not required_params:
            _STATELESS_TOOL_INSTANCES[tool_class] = tool_class()
```

### 5.2 Schema 预计算：无需实例化

Schema 的提取不需要实例化工具类——直接从类定义中读取装饰器附加的数据：

```
def _precompute_schemas_for_class(tool_class):
    """从类定义中直接提取 Schema，无需实例化"""
    schemas = {}
    for name in dir(tool_class):
        if name.startswith('_'):
            continue
        attr = getattr(tool_class, name)
        if callable(attr) and hasattr(attr, 'tool_schemas'):
            schemas[name] = attr.tool_schemas
    return schemas
```

这比  `tool_instance.get_schemas()`  快得多——省去了对象实例化和  `inspect.getmembers`  反射遍历的开销。

### 5.3 三级缓存架构

```
┌───────────────────────┐
│  _TOOLS_CACHE         │  Level 1: 工具类缓存（避免重复 importlib）
├───────────────────────┤
│  _SCHEMA_CACHE        │  Level 2: Schema 缓存（避免重复反射提取）
├───────────────────────┤
│  _STATELESS_INSTANCES │  Level 3: 无状态实例缓存（避免重复 __init__）
└───────────────────────┘
```

### 5.4 运行时缓存

运行时注册表对高频查询同样有缓存：

```
class ToolRegistry:
    def get_available_functions(self):
        if self._cached_functions is not None:
            return self._cached_functions    # O(1) 返回
        # ...构建并缓存...

    def get_openapi_schemas(self):
        if self._cached_openapi_schemas is not None:
            return self._cached_openapi_schemas  # O(1) 返回
        # ...构建并缓存...
```

缓存在工具注册变更时通过  `invalidate_function_cache()`  /  `invalidate_schema_cache()`  失效，保证一致性。

### 5.5 工具指南缓存

 `initialize_tools`  中的指南获取也有 Redis 缓存层：

```
# 先查 Redis 缓存
tool_cache = get_tool_cache()
cached_guides = await tool_cache.get_multiple(valid_tool_names)

# 未命中的从元数据获取，并写入缓存
if not cached_guide:
    guide = get_tool_guide(tool_name)
    guides_to_cache[tool_name] = guide

await tool_cache.set_multiple(guides_to_cache)  # 批量写入缓存
```

## 六、权限与计费控制

### 6.1 "注册时宽松，执行时严格"

Suna 的权限控制是**在工具执行时检查**，而非在注册时过滤。这是一个深思熟虑的设计：

- 如果在注册时过滤：Agent 看不到受限工具，可能尝试用其他方式完成任务（效果差）或直接放弃
- 在执行时检查：Agent 可以"看到"所有工具，尝试调用时收到明确的权限提示，前端可以显示升级入口

```
@dataclass
class ToolAccessResult:
    allowed: bool
    reason: Optional[str] = None
    error_code: Optional[str] = None
    upgrade_required: bool = False
    current_tier: Optional[str] = None
    current_tier_display: Optional[str] = None

def check_tool_access(tier_name: str, tool_name: str) -> ToolAccessResult:
    """只检查已知的受限工具"""
    tool_class = get_tool_class_for_function(tool_name)
    if tool_class is None:
        return ToolAccessResult(allowed=True)  # 不在受限列表中 → 放行

    if is_tool_disabled(tier_name, tool_class):
        return ToolAccessResult(
            allowed=False,
            reason=f"Tool '{tool_name}' not available on {display_name} plan.",
            upgrade_required=True,
            current_tier=tier_name,
        )
    return ToolAccessResult(allowed=True)
```

### 6.2 函数名到工具类的映射

LLM 调用的是函数名（如  `create_slide` ），而权限控制是按工具类（如  `sb_presentation_tool` ）配置的。一个映射表完成转换：

```
FUNCTION_TO_TOOL_CLASS = {
    'create_slide': 'sb_presentation_tool',
    'load_template_design': 'sb_presentation_tool',
    'create_canvas': 'sb_canvas_tool',
    'add_canvas_element': 'sb_canvas_tool',
    'create_spreadsheet': 'sb_spreadsheet_tool',
    'update_spreadsheet': 'sb_spreadsheet_tool',
}
```

**关键点**：只有在这个映射表中的函数才会被权限检查拦截，其他所有函数**默认放行**。这确保了基础功能不受影响，只有高级功能受订阅层级限制。

### 6.3 异步账户层级查询

权限检查还支持从缓存中异步获取用户的订阅层级信息：

```
async def check_tool_access_for_account(account_id: str, tool_name: str) -> ToolAccessResult:
    try:
        tier_info = await get_cached_tier_info(account_id)  # Redis 缓存
        if not tier_info:
            return ToolAccessResult(allowed=True)  # 查不到层级 → 放行
        tier_name = tier_info.get('name', 'free')
        return check_tool_access(tier_name, tool_name)
    except Exception:
        return ToolAccessResult(allowed=True)  # 异常时不阻塞用户
```

## 七、动态工具持久化：跨轮次的工具记忆

Agent 通过  `initialize_tools`  加载的工具会被**持久化到线程元数据**中。这样当 Agent 在后续轮次重新启动时，可以自动恢复之前加载过的工具，而不需要重新调用  `initialize_tools` 。

### 7.1 保存：工具激活成功后

```
async def _save_dynamic_tools_to_metadata(self, new_tool_names):
    """将新激活的工具保存到线程元数据"""
    client = await self.thread_manager.db.client
    result = await client.table('threads').select('metadata').eq('thread_id', self.thread_id).execute()

    metadata = result.data.get('metadata') or {}

    existing_tools = set(metadata.get('dynamic_tools', [ ]))

    updated_tools = list(existing_tools | set(new_tool_names))  # 合并（不重复）
    metadata['dynamic_tools'] = updated_tools

    await client.table('threads').update({'metadata': metadata}).eq('thread_id', self.thread_id).execute()
```

### 7.2 恢复：Agent 启动时

```
async def _reload_dynamic_tools(ctx, thread_manager, jit_config):
    """Agent 启动时自动恢复之前加载过的工具"""
    client = await thread_manager.db.client
    result = await client.table('threads').select('metadata').eq('thread_id', ctx.thread_id).execute()

    dynamic_tools = metadata.get('dynamic_tools', [ ])

    if dynamic_tools:
        # 并行重新激活所有之前加载过的工具
        tasks = [
            JITLoader.activate_tool(name, thread_manager, ctx.project_id, jit_config)
            for name in dynamic_tools
        ]
        results = await asyncio.gather(*tasks, return_exceptions=True)
```

**效果**：第一轮对话中 Agent 加载了  `web_search_tool`  和  `sb_presentation_tool` ，第二轮对话开始时这些工具会自动可用，无需 LLM 再次调用  `initialize_tools` 。

## 八、完整的生命周期

综合以上所有组件，一个工具从"定义"到"执行"的完整生命周期如下：

```
───── 定义阶段 ──────────────────────────────────────
① 开发者编写工具类，继承 Tool / SandboxToolsBase
② 使用 @tool_metadata 装饰器声明元数据和使用指南
③ 使用 @openapi_schema 装饰器为每个方法定义 Schema
④ 在 tool_registry.py 的对应分类中注册工具三元组

───── 启动阶段 ──────────────────────────────────────
⑤ warm_up_tools_cache(): 预导入类、预计算 Schema、预实例化
⑥ ToolGuideRegistry.initialize(): 加载所有工具指南
⑦ ToolManager.register_core_tools(): 注册核心工具到运行时注册表
⑧ _reload_dynamic_tools(): 从线程元数据恢复上一轮动态工具

───── 运行时阶段 ────────────────────────────────────
⑨  LLM 看到 Minimal Index（系统提示词中的工具名列表）
⑩  LLM 调用 initialize_tools(["tool_a", "tool_b"])
⑪  JITLoader 依赖解析 → 拓扑排序 → 并行激活 → 注册
⑫  使用指南返回给 LLM → LLM 学会如何调用工具
⑬  LLM 生成工具调用: tool_a(arg1=..., arg2=...)
⑭  ToolExecutor: 权限检查 → 获取函数 → 执行 → 返回结果
⑮  结果写入对话状态 → LLM 继续推理

───── 收尾阶段 ──────────────────────────────────────
⑯  动态工具列表持久化到线程元数据（跨轮次记忆）
⑰  缓存按需清理
```

## 九、架构启示

Suna 的工具系统有五个值得借鉴的设计模式：

### 9.1 "Agent 自举"模式

不把所有工具 Schema 塞给 LLM，而是只给一个最小索引 +  `initialize_tools`  入口。让 Agent 自己决定需要什么工具、自己加载、自己学习使用方法。

**核心价值**：大幅减少系统提示词大小（节省 Token），同时保持能力完整性（45+ 工具随时可用）。

### 9.2 "注册时宽松，执行时严格"的权限模型

工具在注册时不做权限过滤，所有工具对 Agent 可见。权限检查推迟到执行时，给出明确的错误信息和升级提示。

**核心价值**：避免"Agent 不知道有这个功能"的糟糕体验，同时实现商业变现。

### 9.3 多级缓存加速

从启动预热到运行时缓存，Schema 计算、实例创建、函数映射、使用指南都有对应的缓存层。

**核心价值**：确保即使有 45+ 工具，注册和查询的延迟也在毫秒级。

### 9.4 约定大于配置的依赖注入

JIT 加载器通过参数名约定（ `project_id` 、 `thread_manager`  等）自动注入依赖，新工具无需修改加载器代码即可被正确初始化。

**核心价值**：大幅降低新工具的开发成本——只需遵循命名约定，无需了解加载器内部细节。

### 9.5 原生 + MCP 的混合架构

原生工具通过 Function Calling 直接调用（低延迟、高可控），MCP 工具通过发现-执行两步流程间接调用（高灵活性、无限扩展）。两者共存于同一个注册表，但在 Schema 暴露层面智能分离。

**核心价值**：在保持核心工具高性能的同时，实现对外部服务（Gmail、Slack、GitHub 等）的无限扩展。

## 十、总结

Suna 的工具系统是一个**高度工程化的可扩展能力层**。它的核心设计哲学可以概括为一句话：

> **让工具的定义足够简单（装饰器模式），让工具的加载足够智能（JIT + 依赖解析），让工具的执行足够安全（权限检查 + 沙箱隔离），让工具的发现足够灵活（自举模式 + MCP 集成）。**

从 45+ 内置工具到无限的 MCP 外部集成，从毫秒级的缓存加速到跨轮次的工具记忆，这套系统为 Suna 提供了一个坚实的能力基座——无论用户的需求多么复杂多变，Agent 总能找到并使用正确的工具来完成任务。


---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038414&idx=1&sn=47b35ad1fe298f2ee34bbf8466f7b3c5&chksm=8120165bb6579f4d46754d210106201fd66a96c620d583c333b7a169c64ac31761e9dcb42b76
