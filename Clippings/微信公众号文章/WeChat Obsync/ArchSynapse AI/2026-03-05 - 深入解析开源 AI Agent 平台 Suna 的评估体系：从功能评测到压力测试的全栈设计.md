---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039200&idx=1&sn=74c22714458fdddd72935c5cb3ff8680&chksm=81201175b6579863cbd8d3380b33e9d2c8558df887d4a9315fda29ea64396f8f543e0a01de92"
title: "深入解析开源 AI Agent 平台 Suna 的评估体系：从功能评测到压力测试的全栈设计"
account: "ArchSynapse AI"
published_at: "2026-03-05 22:00:00"
saved_at: "2026-11-15 12:38:11"
sync_id: "art_32cc91ac394a451cb5ba36f717d5d235"
parse_status: "ok"
---

# 深入解析开源 AI Agent 平台 Suna 的评估体系：从功能评测到压力测试的全栈设计

## 引言

在构建 AI Agent 系统时，"它到底有多好"这个问题，远比看起来复杂。不同于传统软件的单元测试，AI Agent 的评估需要考量答案正确性、工具使用合理性、任务完成度、响应质量、延迟性能等多个维度。而在生产环境中，还需要关注并发下的稳定性和性能退化问题。

Suna 是一个全功能开源 AI Agent 平台，它设计了一套**双层评估体系**，完美覆盖了从功能正确性到生产级性能的全方位测试需求：

- Braintrust 评估层 ：基于 Braintrust 平台的功能评测框架，聚焦答案正确性、工具使用、任务完成度
- E2E 基准测试层 ：API 驱动的端到端性能测试，聚焦冷启动时间、工具调用性能、流式传输指标

本文将深入剖析这套评估体系的架构设计、核心实现与工程细节。

## 一、整体架构概览

Suna 的评估体系由两个互补的子系统构成，各自有明确的职责边界：

```
┌────────────────────────────────────────────────────────────────────┐
│                    Suna 评估体系全景                                 │
├──────────────────────────┬─────────────────────────────────────────┤
│   Braintrust 评估层       │       E2E 基准测试层                      │
│   (backend/evals/)       │   (backend/core/test_harness/)          │
├──────────────────────────┼─────────────────────────────────────────┤
│ 目标: 功能正确性评估        │ 目标: 生产性能基准测试                     │
│ 方式: 直接调用 Agent       │ 方式: 通过 HTTP API 调用                  │
│ LLM: 真实模型             │ LLM: 真实模型 + Mock 模拟                  │
│ 数据: JSON + GAIA 基准    │ 数据: 确定性测试提示词                      │
│ 评分: 多维度自定义评分器    │ 评分: 性能指标收集与聚合                     │
│ 存储: Braintrust 云平台   │ 存储: Supabase 数据库                      │
│ CI/CD: braintrust eval   │ CI/CD: GitHub Actions                    │
├──────────────────────────┼─────────────────────────────────────────┤
│ 回答 "Agent 做得对不对"    │ 回答 "Agent 跑得快不快、稳不稳"              │
└──────────────────────────┴─────────────────────────────────────────┘
```

### 文件目录结构

```
backend/
├── evals/                              # Braintrust 评估系统
│   ├── agent_eval.py                   # 主评估入口脚本 (CLI)
│   ├── runner.py                       # 评估运行器 (AgentEvalRunner)
│   ├── scorers.py                      # 多维度评分器
│   ├── datasets.py                     # 数据集加载与管理
│   ├── test_cases.json                 # JSON 格式测试用例
│   ├── external_datasets/
│   │   └── gaia.py                     # GAIA 学术基准数据集加载器
│   ├── eval_simple.py                  # 极简单测试示例
│   └── README.md
│
├── core/test_harness/                  # E2E 基准测试系统
│   ├── api.py                          # FastAPI Admin 端点
│   ├── runner.py                       # 测试执行器 (TestHarnessRunner)
│   ├── metrics.py                      # 指标收集与聚合 (MetricsCollector)
│   ├── prompts.py                      # 确定性测试提示词套件
│   ├── mock_llm.py                     # Mock LLM 提供者
│   └── README.md
│
├── supabase/migrations/
│   └── 20251219163123_benchmark_tables.sql  # 基准测试数据库表
│
.github/workflows/
├── e2e-benchmark.yml                   # E2E 基准测试 CI 工作流
└── e2e-benchmark-emergency-stop.yml    # 紧急停止工作流
```

## 二、Braintrust 评估层：功能正确性的精确度量

### 2.1 设计哲学

Braintrust 评估层的核心理念是：**将 AI Agent 的输出视为可测量的实验**。每次评估运行都是一次"实验"，通过多维度评分器量化 Agent 表现，然后在 Braintrust 平台上进行跨实验对比、趋势分析和回归检测。

数据流如下：

```
用户输入 → Agent 执行 → LiteLLM → Braintrust 追踪
                ↓
         多维度评分器 → Braintrust 实验记录
                ↓
         仪表板对比 → 性能回归检测
```

### 2.2 核心数据结构

评估系统围绕两个核心数据类构建：

**EvalCase — 评估用例**

```
@dataclass
class EvalCase:
    """一个评估测试用例"""
    input: str                                  # 用户输入提示词
    expected: Optional[str] = None              # 期望的精确答案
    expected_tools: Optional[List[str]] = None  # 期望调用的工具
    expected_behavior: Optional[str] = None     # 期望行为描述 (给 LLM 判官)
    metadata: Dict[str, Any] = field(default_factory=dict)
    tags: List[str] = field(default_factory=list)
```

这个设计的巧妙之处在于： `expected`  用于精确匹配（如数学题答案）， `expected_behavior`  用于模糊匹配（如"应该创建一个 React 组件"）， `expected_tools`  用于验证工具调用链路。三者覆盖了 AI Agent 评估的三个关键维度。

**EvalResult — 评估结果**

```
@dataclass
class EvalResult:
    """Agent 执行的完整结果"""
    input: str
    output: str
    expected: Optional[str]
    tools_called: List[str]
    messages: List[Dict[str, Any]]
    duration_ms: float
    error: Optional[str] = None

    # LLM 使用指标 — 用于成本追踪
    llm_calls: int = 0
    prompt_tokens: int = 0
    prompt_cached_tokens: int = 0
    prompt_cache_creation_tokens: int = 0
    completion_tokens: int = 0
    completion_reasoning_tokens: int = 0
    total_tokens: int = 0
    time_to_first_token_ms: Optional[float] = None
    llm_duration_ms: Optional[float] = None
    estimated_cost: Optional[float] = None
```

 `EvalResult`  不仅记录了输出结果，还详尽追踪了 Token 使用量、缓存命中、推理 Token、首次响应延迟（TTFT）等关键指标。这意味着每次评估不仅能告诉你"答对了没"，还能告诉你"花了多少钱"、"用了多久"。

### 2.3 AgentEvalRunner：评估执行引擎

 `AgentEvalRunner`  是整个 Braintrust 评估层的核心引擎，它负责为每个测试用例创建隔离环境、执行 Agent、收集结果。

**初始化阶段的性能优化**

```
class AgentEvalRunner:
    def __init__(self, ...):
        # 禁用昂贵的特性以加速评估
        os.environ["EVAL_MODE"] = "true"
        os.environ["SKIP_MEMORY_RETRIEVAL"] = "true"
        os.environ["SKIP_ENRICHMENT"] = "true"  # 跳过 Phase B 富化
```

Runner 在初始化时会设置三个环境变量来禁用不必要的特性：评估模式标记、跳过记忆检索、跳过内容富化。这使得单次评估的执行时间从可能的 30+ 秒降低到 10 秒级别。

**单用例执行的完整流程**

 `run_case`  方法的执行流程展现了一个完善的评估执行管线：

```
1. 确保测试用户存在 (_ensure_test_user)
          ↓
2. 创建/复用项目 (用于沙箱工具)
          ↓
3. 创建隔离 Thread (线程)
          ↓
4. 添加用户消息到 Thread
          ↓
5. 启动超时守卫 (timeout_handler)
          ↓
6. 执行 run_agent() 并实时消费流式输出
   ├── 追踪首次 Token 时间 (TTFT)
   ├── 记录工具调用
   ├── 累计 LLM 使用量
   └── 收集文本输出
          ↓
7. 从数据库提取完整消息 (后处理)
   ├── 从 llm_response_end 消息提取 usage
   ├── 从 assistant 消息提取 tool_calls
   └── 从 ask/complete 工具调用提取干净输出
          ↓
8. 计算成本估算
          ↓
9. 构建 EvalResult 返回
```

**输出提取的多重降级策略**

一个值得注意的实现细节是输出提取的多层降级策略。由于 Agent 的输出可能以多种形式出现（流式文本、工具调用参数、消息内容等），Runner 采用了优先级递减的提取逻辑：

```
# 优先级 1: 从 ask/complete 工具调用中提取 (最干净的输出)
for msg in reversed(final_messages):
    if msg.get('role') == 'assistant':
        for tool_call in tool_calls:
            if func_name in ('ask', 'complete'):
                clean_output = args.get('text', args.get('message', ''))

# 优先级 2: 从 assistant 消息的直接内容中提取
for msg in reversed(final_messages):
    if msg.get('role') == 'assistant':
        content = msg.get('content', '')

# 优先级 3: 从 tool 结果中提取
for msg in reversed(final_messages):
    if msg.get('role') == 'tool':
        content = msg.get('content', '')

# 优先级 4: 降级到流式输出 (可能包含 JSON 碎片)
ifnot output:
    output = streaming_output
```

### 2.4 多维度评分器体系

Suna 实现了五种评分器，覆盖了 AI Agent 评估的各个维度：

#### AnswerCorrectness — LLM 判官评分

这是最核心的评分器，使用另一个 LLM（Gemini Flash）作为"判官"来评判答案正确性：

```
FACTUALITY_PROMPT = """You are comparing a submitted answer to an expert answer...

Question: {input}
Expert Answer: {expected}
Submitted Answer: {output}

Score guide:
- 1.0: Correct - key information matches
- 0.5: Partially correct
- 0.0: Incorrect
"""

def AnswerCorrectness(output, expected, input, **kwargs):
    # 使用 Gemini Flash 作为判官
    response = litellm.completion(
        model="gemini/gemini-2.0-flash",
        messages=[{"role": "user", "content": prompt}],
        temperature=0,  # 确保评判的确定性
    )

    # 解析 JSON 评分结果
    result_json = json.loads(result_text)
    score = float(result_json.get("score", 0))

    # 降级策略：如果 LLM 判官失败，退回到子串匹配
    except Exception:
        score = 1.0if expected.lower() in output_text.lower() else0.0
```

设计亮点：使用  `temperature=0`  确保评分的一致性；LLM 判官失败时有字串匹配的降级策略；输出长度限制在 2000 字符防止上下文溢出。

#### TaskCompletionScorer — 任务完成度评分

基于启发式规则判断 Agent 是否成功完成了任务：

```
def TaskCompletionScorer(output, **kwargs):
    # 错误信号立即判定为失败
    if error:
        return {"score": 0.0}

    # 完成信号词
    completion_signals = ["completed", "done", "finished", "successfully",
                          "here is", "here's", "i've", "created", "implemented"]

    # 失败信号词
    failure_signals = ["i cannot", "i can't", "unable to", "failed to",
                       "error", "sorry, i", "unfortunately"]

    # 组合判断逻辑
    if has_failure_signal andnot has_completion_signal:
        score = 0.2
    elif has_completion_signal andnot has_failure_signal:
        score = 0.8
    elifnot output_str.strip():
        score = 0.0# 空输出 = 完全失败
    else:
        score = 0.5# 模糊情况
```

#### ToolUsageScorer — 工具使用评分

使用精确率（Precision）和召回率（Recall）的组合来评估工具使用的合理性：

```
def ToolUsageScorer(output, input, **kwargs):

    tools_called = set(output.get("tools_called", [ ]))

    expected_tools_set = set(input.get("expected_tools", [ ]))

    correct_tools = tools_called & expected_tools_set    # 正确调用的工具
    missing_tools = expected_tools_set - tools_called    # 遗漏的工具
    extra_tools = tools_called - expected_tools_set      # 多余的工具

    precision = len(correct_tools) / len(tools_called) if tools_called else0
    recall = len(correct_tools) / len(expected_tools_set)
    score = (precision + recall) / 2# F1-like 组合
```

这个评分器借鉴了信息检索领域的 F1 分数思想：**精确率惩罚不必要的工具调用，召回率惩罚遗漏的工具调用**。

#### ResponseTimeScorer — 响应时间评分

线性衰减评分，30 秒为满分-零分分界线：

```
def ResponseTimeScorer(output, **kwargs):
    max_acceptable_ms = 30000.0

    if duration_ms <= 0:
        score = 1.0
    elif duration_ms >= max_acceptable_ms:
        score = 0.0
    else:
        score = 1.0 - (duration_ms / max_acceptable_ms)
```

#### ResponseQualityScorer — 响应质量评分

从多个子维度综合评估响应质量：

```
def ResponseQualityScorer(output, **kwargs):

    scores = [ ]

    # 维度1: 长度适宜性 (太短或太长都扣分)
    if word_count < 5: scores.append(0.2)
    elif word_count < 20: scores.append(0.5)
    elif word_count > 2000: scores.append(0.7)
    else: scores.append(1.0)

    # 维度2: 内容实质性 (扣除填充词比例)
    filler_phrases = ["let me think", "i'll help you", ...]
    non_filler_ratio = 1.0
    for phrase in filler_phrases:
        if phrase in output: non_filler_ratio -= 0.1

    # 维度3: 结构化内容 (代码块、格式化输出)
    if"```"in output or output.count("\n") > 5:
        scores.append(0.9)

    return sum(scores) / len(scores)
```

### 2.5 数据集管理系统

Suna 的数据集管理支持静态定义、JSON 文件、外部基准三种来源，通过统一的  `get_dataset()`  接口提供：

```
DATASET_PRESETS = {
    # 静态内置数据集
    "basic": BASIC_TESTS,          # 基础能力
    "coding": CODING_TESTS,        # 代码生成
    "tools": TOOL_TESTS,           # 工具使用
    "reasoning": REASONING_TESTS,  # 推理能力
    "edge_cases": EDGE_CASE_TESTS, # 边缘场景
    "quick": BASIC_TESTS[:2] + CODING_TESTS[:1],  # 快速冒烟测试

    # JSON 文件数据集 (懒加载)
    "math": lambda: load_test_cases("math_basic"),
    "complex": lambda: load_test_cases("complex"),
    "real_world": lambda: load_test_cases("real_world"),

    # GAIA 学术基准 (从 HuggingFace 下载)
    "gaia-level1": lambda count=None: _load_gaia(1, count),
    "gaia-level2": lambda count=None: _load_gaia(2, count),
    "gaia-level3": lambda count=None: _load_gaia(3, count),
}
```

#### GAIA 学术基准集成

GAIA（General AI Assistants）是一个专门评估 AI Agent 增强能力（工具使用、搜索、多步推理）的学术基准数据集，分为三个难度级别。Suna 通过 HuggingFace Hub 集成了 GAIA：

```
@dataclass
class GAIAQuestion:
    task_id: str
    question: str
    level: int                        # 1=简单, 2=中等, 3=困难
    final_answer: str
    file_name: Optional[str] = None   # 附件文件名
    file_path: Optional[str] = None   # 附件路径
    annotator_metadata: Optional[Dict] = None

def _ensure_gaia_downloaded() -> Path:
    """从 HuggingFace 下载并缓存 GAIA 数据集"""
    gaia_dir = Path.home() / ".cache" / "suna_evals" / "datasets" / "gaia-benchmark"

    if gaia_dir.exists():
        return gaia_dir

    from huggingface_hub import snapshot_download
    data_dir = snapshot_download(
        repo_id="gaia-benchmark/GAIA",
        repo_type="dataset",
        local_dir=gaia_dir,
    )
    return Path(data_dir)
```

值得注意的是，GAIA 是一个 **Gated Dataset**（受控数据集），需要 HuggingFace 账号和访问权限。代码中对此有完善的错误处理和用户引导。

### 2.6 CLI 入口与 Braintrust 集成

主评估脚本  `agent_eval.py`  提供了灵活的 CLI 接口：

```
# 运行默认数据集 (complex, 3条)
uv run python evals/agent_eval.py

# 运行 GAIA Level 1, 5条用例
uv run python evals/agent_eval.py --dataset gaia-level1 --count 5

# 自定义模型和超时
uv run python evals/agent_eval.py -d complex -n 3 -m anthropic/claude-sonnet-4-20250514 --timeout 600

# 列出所有可用数据集
uv run python evals/agent_eval.py --list

# 使用 Braintrust CLI (生产级)
braintrust eval evals/agent_eval.py
```

最终的 Braintrust Eval 调用将所有组件串联起来：

```
Eval(
    "Kortix Agent",                    # Braintrust 项目名
    data=get_eval_data,                # 数据集加载器
    task=create_agent_task(            # Agent 执行任务
        model_name=ARGS.model,
        max_iterations=ARGS.max_iterations,
        timeout_seconds=ARGS.timeout,
        project_id=ARGS.project_id,    # 可选：启用沙箱工具
    ),
    scores=[                           # 四维评分
        AnswerCorrectness,
        TaskCompletionScorer,
        ToolUsageScorer,
        ResponseTimeScorer,
    ],
    experiment_name=ARGS.experiment,
    max_concurrency=1,  # 关键：顺序执行避免死锁
)
```

 `max_concurrency=1`  的设计决策：由于 Agent 执行涉及数据库操作、沙箱管理等有状态操作，并发执行可能导致资源竞争和死锁，因此强制顺序执行。

### 2.7 事件循环隔离机制

由于 Braintrust 在线程池中运行 task，而 Agent 的运行是异步的， `create_agent_task`  中实现了严格的事件循环隔离：

```
def sync_task(input_data):
    # 1. 重置所有持有异步状态的单例
    def reset_singletons():
        DBConnection._instance = None
        redis_module._redis_client = None
        db_helpers_module._db_instance = None

    reset_singletons()  # 运行前重置

    # 2. 创建全新的事件循环
    loop = asyncio.new_event_loop()
    asyncio.set_event_loop(loop)

    try:
        result = loop.run_until_complete(task(input_data))
        return result
    finally:
        # 3. 清理所有待处理任务
        pending = asyncio.all_tasks(loop)
        for t in pending:
            t.cancel()
        loop.run_until_complete(asyncio.gather(*pending, return_exceptions=True))
        loop.run_until_complete(loop.shutdown_asyncgens())
        loop.close()

        # 4. 再次重置单例，强制 GC
        reset_singletons()
        gc.collect()
        time.sleep(1.0)  # 确保资源完全释放
```

这段代码解决了一个棘手的工程问题：**跨线程的异步状态泄漏**。每次测试执行前后都彻底重置数据库连接、Redis 客户端等单例，确保测试间的完全隔离。

## 三、E2E 基准测试层：生产级性能的精确度量

### 3.1 设计哲学

E2E 基准测试层关注的不是"对不对"，而是"快不快"和"稳不稳"。它通过 HTTP API 调用真实的 Agent 端点，模拟真实用户的交互方式，收集全链路性能指标。

```
GitHub Actions → Admin API → TestHarnessRunner → /agent/start API
                                                       ↓
                                                 SSE 流式解析器
                                                       ↓
                                                 MetricsCollector
                                                       ↓
                                                 Supabase 存储
```

### 3.2 双模式测试架构

系统支持两种测试模式：

| 特性 | Core Test (核心测试) | Stress Test (压力测试) |
| --- | --- | --- |
| LLM | 真实模型调用 | Mock LLM 模拟 |
| 目标 | 功能+性能验证 | 并发稳定性验证 |
| 并发 | 低并发 (1-10) | 高并发 (10-100) |
| 执行量 | 10-13 提示词 | 100-10000 次执行 |
| 超时 | 120 秒/提示词 | 30 秒/提示词 |
| 成本 | 高 (真实 API 调用) | 几乎为零 |

### 3.3 TestHarnessRunner 实现

Runner 是 E2E 测试的核心执行器，负责测试生命周期管理和并发控制：

```
class TestHarnessRunner:
    def __init__(self, ...):
        self.metrics = MetricsCollector()
        self._active_runs: Dict[str, bool] = {}    # 运行状态管理
        self._test_threads: Dict[str, List[str]] = {}  # 线程追踪 (用于清理)
        self._tasks: Dict[str, asyncio.Task] = {}  # 后台任务引用 (防止 GC)
```

**核心测试执行流程：**

```
async def run_core_test(self, prompt_ids, concurrency, model, metadata) -> str:
    # 1. 确保测试用户存在
    await self._ensure_test_user()

    # 2. 创建数据库记录 (立即返回 run_id)
    run_id = await self.metrics.start_run(
        run_type='core_test',
        model_name=model,
        concurrency_level=concurrency,
        total_prompts=len(prompts),
    )

    # 3. 后台异步执行 (非阻塞)
    task = asyncio.create_task(
        self._execute_core_test(run_id, prompts, concurrency, model)
    )
    self._tasks[run_id] = task  # 防止垃圾回收

    return run_id  # 立即返回，调用方可轮询状态
```

这里的  `self._tasks[run_id] = task`  是一个重要的工程细节：如果不持有 task 引用，Python 的垃圾回收可能会在 task 完成前将其回收。

### 3.4 单次提示词执行与指标收集

 `execute_single_prompt`  方法展示了完整的 E2E 测试流程：

```
async def execute_single_prompt(self, prompt, run_id, model):
    start_time = time.time()

    # 1. 调用 /agent/start API (带 JWT 认证)
    start_response = await client.post(
        f"{self.base_url}/agent/start",
        data={'prompt': prompt.text, 'model_name': model},
        headers=auth_headers,
    )
    thread_id = start_data.get('thread_id')
    agent_run_id = start_data.get('agent_run_id')

    # 2. 连接 SSE 流式端点
    asyncwith client.stream('GET', stream_url, headers=auth_headers) as stream:
        asyncfor line in stream.aiter_lines():
            if line.startswith('data: '):
                data = json.loads(line[6:])

                # 记录冷启动时间 (首个 chunk)
                ifnot first_chunk_received:
                    cold_start_time_ms = int((chunk_time - start_time) * 1000)
                    first_chunk_received = True

                # 追踪工具调用
                if data.get('type') == 'assistant':
                    # 从 metadata 中提取 tool_calls
                    ...

                # 检测完成信号
                if data.get('type') == 'status':
                    if data.get('status') in ['completed', 'stopped']:
                        break

    # 3. 计算指标
    result = BenchmarkResult(
        cold_start_time_ms=cold_start_time_ms,      # 冷启动时间
        total_duration_ms=total_duration_ms,         # 总执行时间
        tool_calls_count=tool_calls_count,           # 工具调用次数
        tool_call_breakdown=tool_call_breakdown,     # 按工具名分组统计
        expected_tools_present=expected_tools_present, # 期望工具验证
        avg_tool_call_time_ms=avg_tool_call_time_ms, # 平均工具调用时间
        slowest_tool_call=slowest_tool_call,         # 最慢工具调用
        stream_chunk_count=stream_chunk_count,       # 流式 chunk 总数
        avg_chunk_interval_ms=avg_chunk_interval_ms, # 平均 chunk 间隔
    )
```

### 3.5 确定性测试提示词套件

E2E 测试的提示词经过精心设计，每个提示词都有明确的预期行为和量化目标：

```
@dataclass
class TestPrompt:
    id: str                                 # 唯一标识
    text: str                               # 提示词文本
    category: str                           # 类别
    expected_tools: List[str]               # 期望的工具列表
    min_tool_calls: int                     # 最小工具调用次数
    max_duration_ms: int                    # 最大执行时间
    description: str                        # 描述
    expected_tool_calls: Optional[dict]     # 每个工具的精确调用次数
```

系统包含 **11 个确定性测试提示词**，覆盖 7 个类别：

| 类别 | 提示词 ID | 期望工具 | 最小调用次数 | 超时 |
| --- | --- | --- | --- | --- |
| 文件操作 | file_ops_comprehensive | create_file, str_replace, edit_file, full_file_rewrite | 6 | 45s |
| Shell 命令 | shell_comprehensive | execute_command | 7 | 50s |
| Web 搜索 | web_search_comprehensive | web_search | 3 | 60s |
| 图片搜索 | image_search_comprehensive | image_search | 3 | 55s |
| Git 操作 | git_comprehensive | create_file, edit_file, git_commit | 9 | 60s |
| 知识库 | kb_comprehensive | create_file, execute_command, ls_kb, semantic_search | 6 | 50s |
| 浏览器 | browser_comprehensive | browser_navigate_to, screenshot, act, extract | 4 | 60s |
| 多工具链 | multi_tool_research_report | web_search, image_search, create_file, git_commit, execute_command | 7 | 80s |
| 多工具链 | multi_tool_python_project | create_file, execute_command, git_commit | 7 | 70s |
| 边缘用例 | edge_conversation | (无) | 0 | 10s |
| 边缘用例 | edge_knowledge | (无) | 0 | 15s |

每个测试提示词都精确定义了  `expected_tool_calls` （工具名到期望调用次数的映射），这使得系统不仅能验证"工具是否被调用"，还能检测"工具调用次数是否偏离预期"。

### 3.6 Mock LLM 提供者

压力测试模式使用  `MockLLMProvider`  避免真实 API 调用的成本和延迟：

```
class MockLLMProvider:
    def __init__(self, delay_ms: int = 20):
        self.delay_ms = delay_ms  # 模拟延迟

    def _determine_tool_calls(self, prompt, tools):
        """基于关键词模式匹配决定调用哪些工具"""
        prompt_lower = prompt.lower()

        if any(kw in prompt_lower for kw in ['file', 'create', 'read']):
            if self._has_tool(tools, 'sb_files_tool'):
                tool_calls.append({'name': 'sb_files_tool', ...})

        if any(kw in prompt_lower for kw in ['run', 'execute', 'command']):
            if self._has_tool(tools, 'sb_shell_tool'):
                tool_calls.append({'name': 'sb_shell_tool', ...})

        if any(kw in prompt_lower for kw in ['search', 'find', 'web']):
            if self._has_tool(tools, 'web_search_tool'):
                tool_calls.append({'name': 'web_search_tool', ...})

    asyncdef get_mock_response(self, messages, tools, model):
        """生成 LiteLLM 兼容的流式响应"""
        # 1. 发送 TTFT 元数据
        yield {"__llm_ttft_seconds__": self.delay_ms / 1000.0}

        # 2. 流式发送工具调用
        for tool_call in tool_calls:
            await asyncio.sleep(self.delay_ms / 1000)
            yield MockStreamChunk(...)

        # 3. 分 chunk 流式发送文本
        for i in range(0, len(text_response), 20):
            await asyncio.sleep(self.delay_ms / 1000)
            yield MockStreamChunk(content=text_response[i:i+20])

        # 4. 发送终止 chunk (含 usage)
        yield MockStreamChunk(finish_reason="stop", usage={...})
```

**Mock LLM 的设计精巧之处在于：它完整模拟了真实 LLM 的流式响应格式，包括 TTFT、工具调用、分 chunk 文本、终止信号和 usage 统计，使得上游代码无需任何修改即可切换到 Mock 模式。**

### 3.7 指标聚合与偏差分析

 `MetricsCollector`  负责将单次结果聚合为运行级别的统计摘要：

```
async def get_run_summary(self, run_id):
    # 聚合统计
    avg_duration_ms = int(sum(durations) / len(durations))
    avg_cold_start_ms = int(sum(cold_starts) / len(cold_starts))

    # 工具使用分布
    tool_call_breakdown = {}
    for result in completed_results:

        for tool_call in result.get('tool_calls', [ ]):

            tool_name = tool_call.get('tool_name')
            tool_call_breakdown[tool_name] += 1

    # Top 5 最慢工具调用
    slowest_tool_calls.sort(key=lambda x: x.get('duration_ms'), reverse=True)
    slowest_tool_calls = slowest_tool_calls[:5]

    # 工具调用偏差分析
    for result in results:
        deviations = self._calculate_tool_deviations(
            actual=result['tool_call_breakdown'],
            expected=result['metadata']['expected_tool_calls']
        )
```

**偏差分析** 是一个独特的功能：它将每个测试用例的实际工具调用次数与预期次数对比，计算偏差值。这在 GitHub Actions 的结果报告中会以颜色编码展示：

- 绿色（偏差 = 0）：完美匹配
- 黄色（偏差 = +1）：轻微偏差
- 橙色（偏差 = +2）：中度偏差
- 红色（偏差 > 2 或 基准测试结果存储在 Supabase 的两张表中：

```
-- 测试运行元数据表
CREATETABLE benchmark_runs (
    idUUID PRIMARY KEY,
    run_type benchmark_run_type NOTNULL,     -- 'core_test' | 'stress_test'
    model_name TEXTNOTNULL,
    concurrency_level INTEGERNOTNULL,
    total_prompts INTEGERNOTNULL,
    started_at TIMESTAMPTZ NOTNULL,
    completed_at TIMESTAMPTZ,
    duration_ms INTEGER,
    status benchmark_run_status NOTNULL,      -- 'running' | 'completed' | 'failed' | 'cancelled'
    metadata JSONB DEFAULT'{}'::jsonb,
    created_by UUIDREFERENCES auth.users(id)
);

-- 单条提示词执行结果表
CREATETABLE benchmark_results (
    idUUID PRIMARY KEY,
    run_id UUIDREFERENCES benchmark_runs(id) ONDELETECASCADE,
    prompt_id TEXTNOTNULL,
    prompt_text TEXTNOTNULL,
    cold_start_time_ms INTEGER,               -- 冷启动时间
    total_duration_ms INTEGER,                -- 总执行时间
    tool_calls_count INTEGERDEFAULT0,

    tool_calls JSONB DEFAULT'[ ]'::jsonb,     -- 详细工具调用记录

    tool_call_breakdown JSONB,                -- 工具使用分布
    expected_tools_present BOOLEAN,           -- 期望工具验证
    missing_tools JSONB,                      -- 缺失工具列表
    avg_tool_call_time_ms FLOAT,
    slowest_tool_call JSONB,
    stream_chunk_count INTEGERDEFAULT0,
    avg_chunk_interval_ms FLOAT,              -- 流式 chunk 间隔
    status benchmark_result_status NOTNULL,
    error_message TEXT,
    metadata JSONB DEFAULT'{}'::jsonb
);
```

数据库设计的几个亮点：

- 枚举类型 ：  `benchmark_run_type`  、  `benchmark_run_status`  、  `benchmark_result_status`  使用 PostgreSQL 枚举确保数据一致性
- 级联删除 ：  `ON DELETE CASCADE`  确保删除运行记录时自动清理结果
- JSONB 列 ：  `tool_calls`  、  `metadata`  使用 JSONB 存储灵活的结构化数据
- RLS 策略 ：服务角色完全访问，管理员只读访问
- 性能索引 ：针对常见查询模式建立了 8 个索引

## 四、Admin API 端点设计

E2E 测试系统通过 FastAPI 暴露了一套完整的 RESTful API：

| 端点 | 方法 | 功能 |
| --- | --- | --- |
|  `/v1/admin/test-harness/run`  | POST | 启动基准测试 |
|  `/v1/admin/test-harness/runs/{run_id}`  | GET | 获取测试结果 |
|  `/v1/admin/test-harness/runs`  | GET | 列出历史测试 |
|  `/v1/admin/test-harness/runs/{run_id}/cancel`  | POST | 取消测试 |
|  `/v1/admin/test-harness/emergency-stop`  | POST | 紧急停止所有测试 |
|  `/v1/admin/test-harness/prompts`  | GET | 列出可用提示词 |
|  `/v1/admin/tests/e2e`  | POST | 运行 pytest E2E 套件 |

所有端点都通过  `verify_admin_api_key`  依赖项进行认证保护。

### 启动测试的请求模型

```
class StartTestRequest(BaseModel):
    mode: str = Field(..., description="'core_test' 或 'stress_test'")
    prompt_ids: Optional[List[str]] = None   # None = 运行所有
    concurrency: int = Field(1, ge=1, le=100)
    model: str = Field("kortix/basic")
    num_executions: int = Field(100, ge=1, le=10000)  # 仅压力测试
    cleanup_threads: bool = Field(True)       # 自动清理测试线程
    metadata: Optional[dict] = None           # 附加元数据 (git commit 等)
```

### 紧急停止机制

紧急停止端点是一个重要的安全机制，可以一键取消所有运行中的测试：

```
@router.post("/emergency-stop")
asyncdef emergency_stop_all_tests():
    active_runs = list(runner._active_runs.keys())

    for run_id in active_runs:
        await runner.cancel_run(run_id)
        if run_id in _background_tasks:
            task = _background_tasks[run_id]
            ifnot task.done():
                task.cancel()

    return {
        "message": f"Emergency stop completed - cancelled {len(cancelled)} test runs",
        "cancelled_count": len(cancelled),
        "cancelled_runs": cancelled,
    }
```

## 五、CI/CD 集成：GitHub Actions 工作流

### 5.1 E2E 基准测试工作流

 `.github/workflows/e2e-benchmark.yml`  定义了一个手动触发的工作流，支持：

- 环境选择 ：dev / staging / production
- 测试模式 ：core_test / stress_test
- 并发控制 ：可配置并发级别
- 提示词筛选 ：可选择特定测试用例

工作流的执行步骤：

```
1. 确定 API URL (根据环境)
      ↓
2. 健康检查 (GET /v1/health)
      ↓
3. 构建请求 (含 git 元数据: branch, commit, actor)
      ↓
4. 启动测试 (POST /v1/admin/test-harness/run)
      ↓
5. 轮询状态 (每 10 秒, 最多 30 分钟)
      ↓
6. 生成 GitHub Step Summary (含颜色编码偏差报告)
      ↓
7. 上传结果 Artifact (benchmark-results.json)
```

### 5.2 紧急停止工作流

独立的紧急停止工作流需要操作者输入 "STOP" 确认，防止误操作：

```
on:
  workflow_dispatch:
    inputs:
      confirm:
        description:'Type STOP to confirm'
        required:true
        type:string

jobs:
emergency-stop:
    steps:
      -name:ValidateConfirmation
        run:|
          if [ "${{ inputs.confirm }}" != "STOP" ]; then
            echo "❌ Confirmation failed"
            exit 1
          fi
```

## 六、两套系统的协同工作

两个评估子系统并非孤立运作，而是在 Agent 开发生命周期的不同阶段发挥作用：

```
开发阶段                  集成阶段                    生产阶段
   │                        │                          │
   ▼                        ▼                          ▼
┌──────────┐           ┌───────────┐             ┌────────────┐
│Braintrust│           │ Braintrust│             │  E2E 基准   │
│ 快速测试  │    →      │ 完整套件   │      →      │  性能测试    │
│ (3条用例) │           │ (全部用例) │             │ (11条提示词) │
└──────────┘           └───────────┘             └────────────┘
  目标：                 目标：                      目标：
  功能验证                回归检测                    性能基线
  快速迭代                实验对比                    压力验证
```

| 维度 | Braintrust 评估 | E2E 基准测试 |
| --- | --- | --- |
| 执行方式 | 直接调用 Agent 代码 | 通过 HTTP API |
| 评估重点 | 答案正确性、工具选择 | 冷启动、延迟、稳定性 |
| 数据集 | 静态 + JSON + GAIA | 确定性提示词 |
| 结果存储 | Braintrust 云平台 | Supabase 数据库 |
| 评分体系 | 5 种自定义评分器 | 性能指标聚合 |
| CI/CD |  `braintrust eval`  | GitHub Actions |
| 成本 | 中等 (真实 LLM) | 低 (支持 Mock) |
| 并发 | 顺序执行 | 最高 100 并发 |

## 七、工程亮点总结

### 7.1 多层降级策略

无论是输出提取（4 层降级）还是 LLM 评分（降级到字串匹配），系统在每个环节都设计了降级路径，确保评估过程不会因为单点异常而中断。

### 7.2 严格的隔离机制

- 每个测试用例创建独立的 Thread 和 Project
- 事件循环隔离防止异步状态泄漏
- 单例重置确保测试间无状态干扰
- 测试完成后自动清理线程和资源

### 7.3 精确的偏差分析

E2E 测试不仅验证"工具是否被调用"，还精确追踪"每个工具被调用了几次"，并与预期值对比计算偏差。这种精细度使得开发者能够检测到 Agent 行为的细微变化。

### 7.4 成本意识设计

- 评估模式禁用记忆检索和内容富化以加速执行
- 压力测试使用 Mock LLM 将成本降至零
- 每次评估自动计算 Token 使用量和预估成本
- 缓存命中率追踪帮助优化提示词设计

### 7.5 安全与可控性

- Admin API 全部需要 API Key 认证
- 紧急停止机制支持一键取消所有测试
- GitHub Actions 紧急停止需要二次确认
- RLS 策略控制数据库访问权限

## 结语

Suna 的评估体系展现了一个成熟的 AI Agent 系统在质量保证方面的全面思考。从 Braintrust 集成的功能评测，到 E2E 基准测试的性能度量，再到 GAIA 学术基准的能力对标，这套双层评估体系为 Agent 的持续迭代提供了可靠的质量信号。

对于正在构建自己的 AI Agent 系统的开发者来说，Suna 的评估体系提供了一个值得借鉴的参考架构：

- 功能评估用 LLM 判官 ，而非简单的字串匹配
- 性能评估用真实 API 调用 ，而非孤立的单元测试
- 压力测试用 Mock 模拟 ，降低成本的同时验证系统极限
- 偏差分析用精确计数 ，而非粗粒度的通过/失败
- CI/CD 用自动化工作流 ，确保每次部署前的质量门禁

这套评估体系的设计，本质上回答了一个核心问题：**我们如何系统地、持续地、量化地知道，我们的 AI Agent 正在变得更好？**

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039200&idx=1&sn=74c22714458fdddd72935c5cb3ff8680&chksm=81201175b6579863cbd8d3380b33e9d2c8558df887d4a9315fda29ea64396f8f543e0a01de92
