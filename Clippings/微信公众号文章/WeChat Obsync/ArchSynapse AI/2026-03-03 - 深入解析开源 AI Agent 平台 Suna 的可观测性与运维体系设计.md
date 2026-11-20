---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039141&idx=1&sn=153395eaf610f18e9b14bd63d08c9660&chksm=81201130b6579826eed9f6b47075c312d79ff9ba8980239b0ab9cdfbe3e301d22c85972a56d7"
title: "深入解析开源 AI Agent 平台 Suna 的可观测性与运维体系设计"
account: "ArchSynapse AI"
published_at: "2026-03-03 22:00:00"
saved_at: "2026-11-15 12:36:27"
sync_id: "art_42b52df67e8b4bfca7fb53b9168eaadb"
parse_status: "ok"
---

# 深入解析开源 AI Agent 平台 Suna 的可观测性与运维体系设计

## 引言

在构建一个生产级 AI Agent 平台时，可观测性（Observability）与运维（Operations）体系是确保系统稳定运行的基石。Suna 作为一个开源的通用 AI Agent 平台，其可观测性设计覆盖了日志（Logging）、追踪（Tracing）、指标（Metrics）、健康检查（Health Check）、告警（Alerting）五大核心领域，形成了一套从代码级到基础设施级的全链路可观测体系。

本文将从架构全景出发，深入 Suna 源码，逐层解析其可观测性与运维设计的每一个关键模块。

## 一、可观测性架构全景

Suna 的可观测性体系可以分为五个层次：

```
┌─────────────────────────────────────────────────────────────┐
│                     前端 (Next.js)                           │
│  ┌──────────┐  ┌──────────────┐  ┌────────────────────────┐ │
│  │ Sentry   │  │ Health Hook  │  │ Admin Dashboard (React)│ │
│  │ 错误上报  │  │ API 健康探测   │  │ 系统健康面板             │ │
│  └──────────┘  └──────────────┘  └────────────────────────┘ │
├─────────────────────────────────────────────────────────────┤
│                   后端 API 层 (FastAPI)                       │
│  ┌──────────┐  ┌──────────────┐  ┌──────────┐              │
│  │ /health  │  │ /metrics     │  │ /debug   │              │
│  │ 健康端点  │  │ Prometheus   │  │ 调试端点  │              │
│  └──────────┘  └──────────────┘  └──────────┘              │
├─────────────────────────────────────────────────────────────┤
│                   核心服务层                                  │
│  ┌──────────┐  ┌──────────────┐  ┌──────────┐ ┌──────────┐ │
│  │ structlog│  │ Langfuse     │  │ Pipeline │ │ Lifecycle│ │
│  │ 结构化日志│   │ LLM 追踪     │  │ Metrics  │ │ Tracker  │ │
│  └──────────┘  └──────────────┘  └──────────┘ └──────────┘ │
├─────────────────────────────────────────────────────────────┤
│                   运维工具层                                  │
│  ┌──────────┐  ┌──────────────┐  ┌──────────┐              │
│  │ Memory   │  │ Stream       │  │ WAL      │              │
│  │ Watchdog │  │ Cleanup      │  │ Health   │              │
│  └──────────┘  └──────────────┘  └──────────┘              │
├─────────────────────────────────────────────────────────────┤
│                   基础设施层 (AWS EKS + Pulumi)               │
│  ┌──────────┐  ┌──────────────┐  ┌──────────┐              │
│  │CloudWatch│  │ SNS 告警      │  │ K8s      │              │
│  │ 日志+指标 │  │ 邮件通知       │  │ Monitor  │              │
│  └──────────┘  └──────────────┘  └──────────┘              │
└─────────────────────────────────────────────────────────────┘
```

下面我们逐层深入分析。

## 二、日志系统：structlog + CloudWatch

### 2.1 设计理念

Suna 的日志系统基于 **structlog** 构建，采用结构化日志的设计理念。核心思想是：

- 本地开发 ：彩色控制台输出，便于人眼阅读
- 生产环境 ：JSON 格式输出，便于机器解析和日志聚合
- 云端持久化 ：通过 CloudWatch 实现日志的集中存储和查询

### 2.2 核心实现

日志系统的核心代码位于  `backend/core/utils/logger.py` ：

```
ENV_MODE = os.getenv("ENV_MODE", "LOCAL").upper()

# 根据环境设置默认日志级别
default_level = "INFO" if ENV_MODE == "PRODUCTION" else "DEBUG"
LOGGING_LEVEL = logging.getLevelNamesMapping().get(
    os.getenv("LOGGING_LEVEL", default_level).upper(),
    logging.INFO,
)
```

**环境自适应渲染器** 是一个精巧的设计——根据运行环境自动切换输出格式：

```
if ENV_MODE in ("LOCAL", "STAGING"):
    console_renderer = structlog.dev.ConsoleRenderer(colors=True)
else:
    console_renderer = structlog.processors.JSONRenderer()
```

本地开发时你看到的是带颜色的、易于阅读的日志；而在生产环境中，日志自动变为 JSON 格式，能够被 CloudWatch、ELK 等日志聚合平台直接解析。

### 2.3 structlog 处理器链

structlog 的处理器链（Processor Chain）是其核心概念，Suna 配置了以下处理器：

```
structlog.configure(
    processors=[
        structlog.stdlib.add_log_level,          # 添加日志级别
        structlog.stdlib.PositionalArgumentsFormatter(),  # 格式化位置参数
        structlog.processors.TimeStamper(fmt="iso"),      # ISO 时间戳
        structlog.processors.CallsiteParameterAdder({     # 调用位置信息
            structlog.processors.CallsiteParameter.FILENAME,
            structlog.processors.CallsiteParameter.FUNC_NAME,
            structlog.processors.CallsiteParameter.LINENO,
        }),
        structlog.contextvars.merge_contextvars,  # 合并上下文变量
        structlog.stdlib.ProcessorFormatter.wrap_for_formatter,
    ],
    logger_factory=structlog.stdlib.LoggerFactory(),
    wrapper_class=structlog.stdlib.BoundLogger,
    cache_logger_on_first_use=True,
)
```

每条日志经过这个处理器链后，会自动附带：

- 日志级别（INFO/WARNING/ERROR 等）
- ISO 格式时间戳
- 源文件名、函数名、行号
- 上下文变量（如 request_id、user_id 等）

### 2.4 噪声抑制

生产环境中，第三方库的日志噪声是个常见问题。Suna 显式地将 20+ 个"吵闹"的 logger 设为 WARNING 级别：

```
NOISY_LOGGERS = (
    "boto3", "botocore", "urllib3", "s3transfer", "watchtower",
    "httpcore", "httpx", "aiohttp", "requests", "hpack",
    "asyncio", "concurrent",
    "openai", "anthropic", "httpx._client",
    "uvicorn.access", "uvicorn.error", "fastapi",
    "sqlalchemy", "databases", "aiosqlite",
    "websockets", "multipart", "charset_normalizer",
)
for noisy_logger in NOISY_LOGGERS:
    logging.getLogger(noisy_logger).setLevel(logging.WARNING)
```

这确保了在日志流中，应用自身的业务日志不会被 HTTP 客户端或数据库驱动的 DEBUG 日志淹没。

### 2.5 CloudWatch 集成

在生产环境，日志通过  `watchtower`  库自动推送到 AWS CloudWatch：

```
cloudwatch_handler = watchtower.CloudWatchLogHandler(
    log_group=log_group_name,      # /kortix/production
    stream_name=log_stream_name,   # api/{hostname}
    use_queues=True,               # 异步发送，不阻塞主线程
    send_interval=5,               # 5秒批量发送一次
    max_batch_size=100,
    max_batch_count=1000,
    boto3_client=logs_client,
)
```

关键设计点：

- 异步队列发送 （  `use_queues=True`  ）：日志写入不会阻塞业务请求
- 批量发送 （  `send_interval=5`  ）：每 5 秒批量发送一次，减少网络开销
- 独立日志级别 ：CloudWatch 可以配置独立的日志级别（如只发送 INFO 及以上）
- 日志流隔离 ：每个实例使用  `api/{hostname}`  作为独立的日志流

### 2.6 文件调试日志器

除了主日志系统，Suna 还实现了一个  `FileDebugLogger`  单例类，用于会话级的细粒度调试：

```
class FileDebugLogger:
    _instance = None

    def log(self, message, session="default", category="debug", **kwargs):
        file, start_time = self._get_file(session, category)
        elapsed_ms = (time.perf_counter() - start_time) * 1000
        line = f"[{elapsed_ms:10.1f}ms] {message}{extras_str}\n"
        file.write(line)
```

这个调试日志器的特点是：

- 按会话隔离 ：每个 session 独立的日志文件
- 高精度计时 ：使用  `time.perf_counter()`  毫秒级精度
- 按需开启 ：通过  `save_to_file`  参数控制

## 三、LLM 调用追踪：Langfuse 集成

### 3.1 为什么需要 LLM 追踪

AI Agent 系统的核心是 LLM 调用。每次调用的 prompt、token 消耗、延迟、输出质量都需要被追踪和分析。Suna 选择了 **Langfuse** 作为 LLM 可观测性平台。

### 3.2 客户端初始化与容错

Langfuse 客户端的初始化代码位于  `backend/core/services/langfuse.py` ，设计上强调了极致的容错能力：

```
public_key = os.getenv("LANGFUSE_PUBLIC_KEY")
secret_key = os.getenv("LANGFUSE_SECRET_KEY")
host = os.getenv("LANGFUSE_HOST", "https://cloud.langfuse.com")

enabled = bool(public_key and secret_key)
```

**三级降级策略**：

- 正常模式 ：使用真实的 Langfuse SDK 客户端
- Fallback 主机 ：如果主 host 认证失败，自动尝试 EU/US 备用 host
- Mock 客户端 ：当 Langfuse 完全不可用或未配置时，使用 Mock 对象

```
# 自动尝试备用 host
if "us.cloud.langfuse.com" in host:
    fallback_host = "https://cloud.langfuse.com"
elif "cloud.langfuse.com" in host and "us." not in host:
    fallback_host = "https://us.cloud.langfuse.com"
```

Mock 客户端的设计尤其精巧——通过  `__getattr__`  魔术方法，确保任何链式调用都是安全的 no-op：

```
class MockTrace:
    def __init__(self):
        self.id = "mock-trace-id"

    def span(self, **kwargs):
        return MockSpan()

    def __getattr__(self, name):
        def no_op(*args, **kwargs):
            pass
        return no_op
```

这意味着即使 Langfuse 完全不可用， `trace.span(...).end(...)`  这样的链式调用也不会抛出异常。

### 3.3 Agent 执行中的 Trace 创建

在 Agent 执行的初始化阶段，Langfuse trace 被创建并贯穿整个执行生命周期：

```
# backend/core/agents/pipeline/stateless/coordinator/initialization.py
trace = langfuse.trace(
    name="stateless_run",
    id=ctx.agent_run_id,
    session_id=ctx.thread_id,
    metadata={"project_id": ctx.project_id}
)

thread_manager = ThreadManager(
    trace=trace,
    agent_config=ctx.agent_config,
    project_id=ctx.project_id,
    thread_id=ctx.thread_id,
    account_id=ctx.account_id,
)
```

Trace 的结构化设计：

- name ：  `stateless_run`  ，标识这是一次无状态管线执行
- id ：与  `agent_run_id`  关联，便于从数据库到 Langfuse 的双向查询
- session_id ：与  `thread_id`  关联，同一会话的多次执行在 Langfuse 中归组
- metadata ：携带  `project_id`  等业务上下文

### 3.4 ThreadManager 中的 Trace 传播

ThreadManager 接收 trace 对象后，将其传播到 LLM 调用层：

```
class ThreadManager:
    def __init__(self, trace=None, ...):
        self.trace = trace
        if not self.trace:
            self.trace = langfuse.trace(name="anonymous:thread_manager")
```

当 trace 未传入时（如直接调用场景），会创建一个匿名 trace，确保追踪链路不会断裂。

## 四、指标系统：多层次的 Metrics 体系

Suna 的指标系统是整个可观测性体系中最为复杂和精细的部分，分为三个层次：应用级指标、Worker 指标、系统资源指标。

### 4.1 应用级指标：自建 Prometheus 兼容指标

位于  `backend/core/agents/pipeline/stateless/metrics.py` ，Suna 自建了一套轻量级但功能完备的指标系统。

**三种基本指标类型**：

```
class Counter:
    """只增不减的计数器"""
    name: str
    value: int = 0

    def inc(self, n: int = 1):
        self.value += n

class Gauge:
    """可增可减的仪表盘"""
    name: str
    value: float = 0.0

    def set(self, v: float):
        self.value = v

class Histogram:
    """分布统计（含百分位数计算）"""
    name: str
    buckets: List[float]
    observations: deque  # 滑动窗口，maxlen=1000

    def percentile(self, p: float) -> float:
        s = sorted(self._observations)
        i = int(len(s) * p / 100)
        return s[min(i, len(s) - 1)]
```

同时还提供了异步安全的版本（ `AsyncCounter` 、 `AsyncGauge` 、 `AsyncHistogram` ），在并发场景下通过  `asyncio.Lock`  保证线程安全。

**指标注册表**—— `Metrics`  类定义了 Suna 关心的所有业务指标：

```
class Metrics:
    def __init__(self):
        # Gauges - 实时状态
        self.active_runs = Gauge("suna_active_runs")           # 当前活跃运行数
        self.owned_runs = Gauge("suna_owned_runs")             # 当前实例拥有的运行数
        self.pending_writes = Gauge("suna_pending_writes")     # 待写入的缓冲数量
        self.heartbeat_critical_runs = Gauge(...)              # 心跳异常的运行数
        self.buffered_runs = Gauge(...)                        # 缓冲中的运行数

        # Counters - 累计计数
        self.runs_started = Counter("suna_runs_started")       # 已启动运行数
        self.runs_completed = Counter("suna_runs_completed")   # 已完成运行数
        self.runs_failed = Counter("suna_runs_failed")         # 已失败运行数
        self.writes_dropped = Counter("suna_writes_dropped")   # 丢弃的写入数（数据丢失！）
        self.dlq_entries = Counter("suna_dlq_entries")         # 进入死信队列的条目数

        # Histograms - 延迟分布
        self.run_duration = Histogram("suna_run_duration_seconds",
            [1, 5, 10, 30, 60, 120, 300, 600, 1800, 3600])
        self.flush_latency = Histogram("suna_flush_latency_seconds",
            [0.01, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0, 10.0])
        self.step_latency = Histogram("suna_step_latency_seconds", ...)
```

**Prometheus 导出** —— 指标可以直接导出为 Prometheus 格式：

```
def to_prometheus(self) -> str:

    lines = [ ]

    for g in [self.active_runs, self.owned_runs, self.pending_writes]:
        lines.append(f"# TYPE {g.name} gauge")
        lines.append(f"{g.name} {g.get()}")
    for c in counters:
        lines.append(f"# TYPE {c.name} counter")
        lines.append(f"{c.name} {c.get()}")
    for h in [self.run_duration, self.flush_latency, self.step_latency]:
        lines.append(f"# TYPE {h.name} histogram")
        lines.append(f"{h.name}_count {h.count()}")
        lines.append(f"{h.name}_sum {h.sum()}")
    return"\n".join(lines)
```

### 4.2 智能健康检查

 `Metrics`  类中的  `check_health()`  方法实现了基于阈值的自动健康评估：

```
def check_health(self) -> Dict[str, Any]:

    alerts = [ ]

    if self.pending_writes.get() > config.PENDING_WRITES_WARNING_THRESHOLD:
        alerts.append({"level": "warning", "metric": "pending_writes", ...})

    if self.flush_latency.percentile(99) > config.FLUSH_LATENCY_WARNING_THRESHOLD_SECONDS:
        alerts.append({"level": "warning", "metric": "flush_latency_p99", ...})

    if self.writes_dropped.get() > 0:
        alerts.append({"level": "critical", "metric": "writes_dropped", ...})

    if self.dlq_entries.get() > 0:
        alerts.append({"level": "warning", "metric": "dlq_entries", ...})

    if self.heartbeat_critical_runs.get() > 0:
        alerts.append({
            "level": "critical",
            "metric": "heartbeat_critical_runs",
            "message": f"{n} runs at risk of orphan takeover",
        })

    critical_alerts = [a for a in alerts if a.get("level") == "critical"]
    return {
        "healthy": len(critical_alerts) == 0,
        "alerts": alerts,
        "metrics": self.to_dict(),
    }
```

关键告警规则：

| 指标 | 级别 | 含义 |
| --- | --- | --- |
|  `writes_dropped > 0`  | CRITICAL | 数据已丢失 |
|  `heartbeat_critical_runs > 0`  | CRITICAL | 运行面临孤儿接管风险 |
|  `flush_tasks_active > MAX`  | CRITICAL | 可能的任务泄漏 |
|  `dlq_entries > 0`  | WARNING | 有条目进入死信队列 |
|  `pending_writes > threshold`  | WARNING | 写入缓冲积压 |
|  `flush_latency_p99 > threshold`  | WARNING | 刷新延迟过高 |
|  `buffered_runs > 80%`  | WARNING | 内存缓冲接近上限 |

### 4.3 Worker 指标与 CloudWatch 推送

 `backend/core/services/worker_metrics.py`  负责收集 Worker 级别的运行时指标，并推送到 CloudWatch：

```
async def get_worker_metrics() -> dict:
    # 从数据库查询活跃运行数（全局真实值）
    active_runs_result = await client.table('agent_runs')\
        .select('id', count='exact')\
        .eq('status', 'running')\
        .execute()

    # 从 Redis SCAN 活跃流（实时值）
    pattern = "agent_run:*:stream"
    while True:
        cursor, keys = await redis_client.scan(cursor, match=pattern, count=100)
        active_redis_streams += len(keys)
        if cursor == 0:
            break

    # 孤儿流 = Redis 流 - DB 活跃运行（应为 0）
    orphaned_streams = max(0, active_redis_streams - active_agent_runs)

    return {
        "active_agent_runs": active_agent_runs,
        "active_redis_streams": active_redis_streams,
        "orphaned_streams": orphaned_streams,
    }
```

**孤儿流检测**是一个关键的运维指标——当  `orphaned_streams > 0`  时，意味着存在 Redis 流没有对应的数据库记录，这通常指示了清理逻辑的 bug 或进程崩溃。

CloudWatch 指标推送以后台任务形式运行：

```
async def start_cloudwatch_publisher(interval_seconds=60):
    while True:
        await asyncio.sleep(interval_seconds)
        metrics = await get_worker_metrics()
        cloudwatch.put_metric_data(
            Namespace='Kortix',
            MetricData=[
                {'MetricName': 'ActiveAgentRuns', 'Value': ..., 'Unit': 'Count'},
                {'MetricName': 'OrphanedStreams', 'Value': ..., 'Unit': 'Count'},
            ]
        )
```

### 4.4 系统资源指标

 `backend/core/services/system_metrics.py`  使用  `psutil`  采集主机级系统指标：

```
def get_system_metrics() -> Dict[str, Any]:
    process = psutil.Process()
    mem = process.memory_info()

    return {
        "memory_rss_mb": round(mem.rss / 1024 / 1024, 1),       # 进程 RSS 内存
        "memory_vms_mb": round(mem.vms / 1024 / 1024, 1),       # 进程虚拟内存
        "memory_system_percent": round(vm.percent, 1),            # 系统内存使用率
        "cpu_process_percent": round(process.cpu_percent(), 1),   # 进程 CPU
        "cpu_system_percent": round(psutil.cpu_percent(), 1),     # 系统 CPU
        "open_fds": process.num_fds(),                            # 打开的文件描述符数
        "disk_percent": round(du.percent, 1),                     # 磁盘使用率
        "disk_free_gb": round(du.free / 1024**3, 2),             # 磁盘剩余空间
    }
```

这些指标通过  `_metrics_logger_loop()`  每 5 分钟记录一次到 CloudWatch：

```
METRICS_LOG_INTERVAL_SECONDS = int(os.getenv("METRICS_LOG_INTERVAL_SECONDS", "300"))

async def _metrics_logger_loop():
    while True:
        metrics = _get_health_metrics()
        logger.info("system_metrics %s", json.dumps({"event": "system_metrics", **metrics}))
        await asyncio.sleep(METRICS_LOG_INTERVAL_SECONDS)
```

### 4.5 指标历史与时序数据

管理面板支持查看指标的历史趋势，时序数据存储在 Redis 中：

```
@router.get("/metrics/history")
asyncdef get_metrics_history(minutes: int = 30):
    HISTORY_KEY = "stateless:metrics:history"
    MAX_ENTRIES = 360

    current = {
        "timestamp": now,
        "active_runs": int(metrics.active_runs.get()),
        "pending_writes": int(metrics.pending_writes.get()),
        "flush_latency_avg": metrics.flush_latency.avg(),
        "flush_latency_p99": metrics.flush_latency.percentile(99),
        ...
    }

    await redis.lpush(HISTORY_KEY, json.dumps(current))
    await redis.ltrim(HISTORY_KEY, 0, MAX_ENTRIES - 1)
    await redis.expire(HISTORY_KEY, 86400)  # 24 小时过期
```

每次调用该端点时，当前指标会追加到 Redis List，保留最近 360 个点，24 小时自动过期。前端管理面板可以基于这些数据绘制趋势图。

## 五、健康检查体系

### 5.1 多层健康检查端点

Suna 在不同层次提供了多个健康检查端点，服务于不同的使用场景：

| 端点 | 用途 | 检查内容 |
| --- | --- | --- |
|  `/v1/health`  | 基础可用性 | API 进程是否活跃 |
|  `/v1/health-docker`  | K8s 探针 | Redis + 数据库连通性 + 系统指标 |
|  `/v1/debug/redis`  | Redis 诊断 | 连接池状态、延迟、超时配置 |
|  `/admin/stateless/health`  | 管线健康 | Flusher/Recovery/Ownership 服务状态 |
|  `/admin/sandbox-pool/health`  | 沙箱池健康 | 池大小、后台服务状态 |
|  `/health`  （沙箱内） | 沙箱内服务 | supervisord 管理的所有服务 |

### 5.2 Docker/K8s 健康检查

用于 K8s 存活探针（Liveness Probe）的端点会检查关键依赖的连通性：

```
@api_router.get("/health-docker")
asyncdef health_check_docker():
    # 1. Redis 连通性
    client = await redis.get_client()
    await client.ping()

    # 2. 数据库连通性
    db_client = await db.client
    await db_client.table("threads").select("thread_id").limit(1).execute()

    # 3. 系统资源指标
    metrics = _get_health_metrics()

    return {
        "status": "ok",
        "instance_id": instance_id,
        "metrics": {k: v for k, v in metrics.items() ...},
    }
```

### 5.3 Redis 详细诊断

Redis 健康检查端点返回丰富的连接池诊断信息：

```
@api_router.get("/debug/redis")
async def redis_health_endpoint():
    health_data = await redis.health_check()

    # 根据健康状态返回不同 HTTP 状态码
    if health_data.get("status") == "unhealthy":
        return JSONResponse(status_code=503, content=health_data)
    elif health_data.get("status") == "degraded":
        return JSONResponse(status_code=200, content=health_data)
```

返回三种状态：

- healthy ：一切正常
- degraded ：延迟较高但仍可用
- unhealthy ：503 不可用

### 5.4 沙箱内健康检查

每个沙箱容器内部也运行着独立的健康检查，监控 supervisord 管理的所有服务：

```
@app.get("/health")
asyncdef health_check():
    critical_services = ['xvfb', 'x11vnc', 'novnc', 'http_server', 'browserApi']

    result = subprocess.run(["supervisorctl", "status"], ...)

    for line in result.stdout.strip().split('\n'):
        service_name = parts[0]
        state = parts[1].lower()
        if state == 'running':
            services_status[service_name] = 'running'
        elif state in ('stopped', 'exited', 'fatal'):
            services_status[service_name] = 'stopped'

    # 根据关键服务状态判定整体健康
    if all_critical_running:
        status = "healthy"
    elif some_critical_starting:
        status = "starting"
    elif some_critical_running:
        status = "degraded"
    else:
        status = "unhealthy"
```

### 5.5 前端健康探测

前端通过 React Hook 定期探测后端健康状态：

```
// apps/frontend/src/lib/api/health.ts
exportconst checkApiHealth = async (): Promise<HealthCheckResponse> => {
const response = await backendApi.get<HealthCheckResponse>(
    '/health',
    { showErrors: false, cache: 'no-store' }
  );
if (response.error) {
    thrownewError(`API health check failed: ${response.error.message}`);
  }
return response.data!;
};
```

当后端不可达时，前端会显示维护页面，提供友好的用户体验。

## 六、错误追踪：Sentry 集成

### 6.1 前端 Sentry 隧道

Suna 前端使用 Sentry 进行错误追踪，但采用了**隧道模式**（Tunnel）来避免广告拦截器阻断 Sentry 上报：

```
// apps/frontend/src/app/monitoring/route.ts
exportconst POST = async (req: Request) => {
const envelopeBytes = await req.arrayBuffer();
const envelope = new TextDecoder().decode(envelopeBytes);
const header = JSON.parse(piece) as { dsn: string };
const dsn = new URL(header.dsn);

// 安全验证：校验 DSN hostname 和 project ID
if (dsn.hostname !== SENTRY_HOST) {
    thrownewError(`Invalid sentry hostname: ${dsn.hostname}`);
  }
if (project_id !== SENTRY_PROJECT_ID) {
    thrownewError(`Invalid sentry project id: ${project_id}`);
  }

// 代理转发到 Sentry
const upstream_sentry_url = `https://${SENTRY_HOST}/api/${project_id}/envelope/`;
returnawait fetch(upstream_sentry_url, {
    body: envelopeBytes,
    method: 'POST',
  });
};
```

隧道模式的工作原理：前端 Sentry SDK 将事件发送到自己域名下的  `/monitoring`  路由，由 Next.js 服务端代理转发到 Sentry。这样：

- 绕过广告拦截器（因为请求去向的是同域名）
- 服务端验证 DSN 和 Project ID，防止数据泄漏

## 七、运维工具

### 7.1 Memory Watchdog（内存看门狗）

这是 Suna 最关键的运维工具之一，以后台协程运行，持续监控进程内存使用：

```
async def _memory_watchdog():
    workers = int(os.getenv("WORKERS", "16"))
    total_ram_mb = psutil.virtual_memory().total / 1024 / 1024
    per_worker_limit_mb = (total_ram_mb * 0.8) / workers

    critical_threshold_mb = per_worker_limit_mb * 0.87  # 87%
    warning_threshold_mb = per_worker_limit_mb * 0.80   # 80%
    info_threshold_mb = per_worker_limit_mb * 0.67      # 67%
```

Memory Watchdog 不仅监控内存，还负责 **清理僵尸状态**：

```
# 清理超过 2 小时的僵尸运行记录
evicted = evict_stale_runs(max_age_seconds=7200)
if evicted:
    logger.warning(f"[WATCHDOG] Evicted {evicted} zombie entries")

# 清理孤儿取消事件
stale_event_ids = [
    rid for rid in _cancellation_events
    if rid not in active_runs
]
for rid in stale_event_ids:
    _cancellation_events.pop(rid, None)
```

当内存到达 CRITICAL 级别时，自动触发 GC：

```
if mem_mb > critical_threshold_mb:
    logger.error(f"🚨 CRITICAL: Worker memory {mem_mb:.0f}MB")
    import gc
    gc.collect()
```

### 7.2 Lifecycle Tracker（生命周期追踪器）

位于  `backend/core/utils/lifecycle_tracker.py` ，用于追踪每个 Agent 运行的完整生命周期：

```
_active_runs: Dict[str, tuple] = {}  # agent_run_id -> (start_time, thread_id)

def log_run_start(agent_run_id: str, thread_id: str):
    _active_runs[agent_run_id] = (time.time(), thread_id)
    logger.info(f"[LIFECYCLE] START agent_run={agent_run_id} active_count={len(_active_runs)}")

def log_cleanup_error(agent_run_id: str, step: str, error: Exception):
    logger.error(f"[LIFECYCLE] CLEANUP_ERROR agent_run={agent_run_id} step={step}")

def log_run_cleanup(agent_run_id: str, success: bool, ...):
    start_info = _active_runs.pop(agent_run_id, None)
    duration = time.time() - start_info[0]
    if success:
        logger.info(f"[LIFECYCLE] CLEANUP_OK duration={duration:.1f}s active_count={len(_active_runs)}")
    else:
        logger.error(f"[LIFECYCLE] CLEANUP_FAIL reason={reason}")
```

这个追踪器有两个关键用途：

- 清理失败诊断 ：当清理步骤失败时，精确记录是哪一步出了问题
- 僵尸检测 ：  `get_stale_runs()`  和  `evict_stale_runs()`  为 Watchdog 提供数据

### 7.3 Redis 流清理

后台任务定期清理孤儿 Redis 流（由于进程崩溃导致未设置 TTL 的流）：

```
async def cleanup_orphaned_redis_streams(max_age_seconds=3600):
    pattern = "agent_run:*:stream"
    while True:
        cursor, keys = await redis_client.scan(cursor, match=pattern, count=100)
        for key in keys:
            ttl = await redis_client.ttl(key)
            if ttl == -1:  # 没有 TTL = 潜在的孤儿流
                await redis_client.expire(key, max_age_seconds)
                fixed_count += 1
        if cursor == 0:
            break
```

### 7.4 WAL 健康检查脚本

 `backend/check_wal_health.py`  是一个独立的运维诊断工具，用于检查 Write-Ahead Log 的健康状态：

```
async def check_wal_health():

    issues = [ ]

    warnings = [ ]

    # CRITICAL 级别检查
    if metrics_dict["dlq_entries"] > 0:
        issues.append("🚨 CRITICAL: DLQ 中有条目 - 存在数据丢失风险!")
    if metrics_dict["writes_dropped"] > 0:
        issues.append("🚨 CRITICAL: 写入被丢弃 - 数据丢失已确认!")
    if metrics_dict["heartbeat_critical_runs"] > 0:
        issues.append("🚨 CRITICAL: 运行面临孤儿接管风险!")

    # WARNING 级别检查
    if wal_stats["total_pending"] > 1000:
        warnings.append("⚠️ WARNING: 待处理条目过多")
    if metrics_dict.get("flush_latency_p99", 0) > 10.0:
        warnings.append("⚠️ WARNING: 刷新延迟 P99 过高")
    if backpressure_state.level.value == "critical":
        warnings.append("⚠️ WARNING: 背压级别为 CRITICAL - 系统过载")

    if issues:
        return"CRITICAL"
    elif warnings:
        return"WARNING"
    else:
        return"HEALTHY"
```

## 八、基础设施监控：CloudWatch + Pulumi

### 8.1 CloudWatch 告警

Suna 使用 Pulumi（IaC 工具）声明式地定义了 CloudWatch 监控告警：

```
// infra/modules/monitoring/alarms.ts
exportclass EksMonitoring extends pulumi.ComponentResource {
    constructor(name: string, config: MonitoringConfig) {
        // CPU 预警告警（5分钟周期，连续 2 次超阈值）
        this.cpuWarningAlarm = new aws.cloudwatch.MetricAlarm({
            metricName: "node_cpu_utilization",
            namespace: "ContainerInsights",
            period: 300,
            evaluationPeriods: 2,
            threshold: config.cpuThresholdWarning,  // 默认 70%
        });

        // CPU 严重告警（1分钟周期，快速响应）
        this.cpuCriticalAlarm = new aws.cloudwatch.MetricAlarm({
            period: 60,
            threshold: config.cpuThresholdCritical,  // 默认 85%
        });

        // Pod 数量告警（无运行 Pod = 服务中断）
        this.podCountAlarm = new aws.cloudwatch.MetricAlarm({
            metricName: "pod_number_of_running_pods",
            threshold: 1,
            comparisonOperator: "LessThanThreshold",
            treatMissingData: "breaching",  // 无数据视为异常
        });

        // 节点数量告警
        this.nodeCountAlarm = new aws.cloudwatch.MetricAlarm({
            metricName: "cluster_node_count",
            threshold: 2,
            treatMissingData: "breaching",
        });
    }
}
```

告警配置的精妙之处：

- 分级阈值 ：CPU/内存分为 Warning 和 Critical 两级
- 弹性周期 ：Warning 用 5 分钟周期（避免抖动误报），Critical 用 1 分钟周期（快速响应）
- 缺失数据策略 ：Pod 和 Node 数量告警设置  `treatMissingData: "breaching"`  ——如果连指标都收不到，那一定是出了大问题

### 8.2 SNS 邮件通知

告警通过 SNS Topic 发送邮件通知：

```
this.alertTopic = new aws.sns.Topic(`${name}-alerts`);

config.alertEmails.forEach((email, index) => {
    new aws.sns.TopicSubscription(`${name}-email-${index}`, {
        topic: this.alertTopic.arn,
        protocol: "email",
        endpoint: email,
    });
});
```

### 8.3 CloudWatch Dashboard

自动创建的监控面板包含 7 个核心组件：

```
┌─────────────────────────┬─────────────────────────┐
│  Node CPU Utilization   │  Node Memory Utilization│
│  (含 Warning/Critical   │  (含 Warning/Critical   │
│   阈值标注线)            │   阈值标注线)            │
├─────────────────────────┼─────────────────────────┤
│  Running Pods           │  Node Count             │
├─────────────────────────┼─────────────────────────┤
│  Pod CPU Utilization    │  Pod Memory Utilization  │
├─────────────────────────┴─────────────────────────┤
│              Network IO (Rx/Tx)                    │
└───────────────────────────────────────────────────┘
```

### 8.4 K8s 终端监控工具

 `infra/scripts/k8s-monitor.sh`  是一个美观的终端仪表盘脚本：

```
#!/usr/bin/env bash
NAMESPACE="${1:-suna}"
REFRESH="${2:-5}"

while true; do
    clear
    render_header     # ASCII Art Banner + 集群信息
    render_summary    # 集群健康概要
    render_nodes      # 节点 CPU/内存使用率（带进度条）
    render_pods       # Pod 状态、资源使用
    render_deployment # 部署状态、副本数
    render_hpa        # HPA 自动伸缩状态
    render_services   # Service 和 Ingress 信息
    render_events     # 最近 10 条 K8s 事件
    sleep "$REFRESH"
done
```

它提供了彩色的 ASCII 进度条、状态指示灯、Box Drawing 边框，让运维人员在终端中就能获得类似仪表盘的体验。

## 九、管理面板（Admin Dashboard）

### 9.1 系统健康面板

前端 Admin Dashboard 提供了直观的系统健康视图：

```
// apps/frontend/src/app/(dashboard)/admin/stateless/components/system-health.tsx
export function SystemHealthPanel({ health, backpressure }) {
    return (
        <Card>
            {/* 服务状态网格 */}
            <ServiceStatus name="Flusher" running={health?.flusher?.running} />
            <ServiceStatus name="Recovery Service" running={health?.recovery?.running} />
            <ServiceStatus name="Ownership Tracker" running={health?.ownership?.running} />

            {/* 背压指标 */}
            <div>Memory: {backpressure.memory_percent}%</div>
            <div>Flush Latency: {backpressure.flush_latency_ms}ms</div>
            <div>Accept Work: {backpressure.should_accept_work}</div>
            <div>Shed Load: {backpressure.should_shed_load}</div>
        </Card>
    );
}
```

面板监控三个核心服务的运行状态：

- Flusher ：负责将内存缓冲刷写到数据库
- Recovery Service ：负责发现和恢复卡住的运行
- Ownership Tracker ：负责追踪运行的所有权

### 9.2 管理 API

Admin API 提供了丰富的运维操作端点：

```
GET  /admin/stateless/dashboard     # 仪表盘总览
GET  /admin/stateless/health        # 健康状态
GET  /admin/stateless/metrics       # Prometheus 指标
GET  /admin/stateless/metrics/history  # 指标历史
GET  /admin/stateless/stuck         # 卡住的运行列表
POST /admin/stateless/resume/{id}   # 强制恢复运行
POST /admin/stateless/complete/{id} # 强制完成运行
POST /admin/stateless/fail/{id}     # 强制失败运行
POST /admin/stateless/sweep         # 触发清扫
POST /admin/stateless/flush         # 触发刷写
GET  /admin/stateless/dlq/entries   # 死信队列条目
POST /admin/stateless/dlq/retry     # 重试死信条目
POST /admin/stateless/dlq/purge     # 清除死信队列
GET  /admin/stateless/circuit-breakers  # 熔断器状态
POST /admin/stateless/circuit-breakers/reset  # 重置熔断器
GET  /admin/stateless/rate-limiters    # 限流器状态
GET  /admin/stateless/backpressure     # 背压状态
```

这些端点全部需要  `require_admin`  认证，所有操作都会记录审计日志：

```
logger.info(f"[Admin] {admin_user.get('id')} resumed {run_id}: {result.success}")
```

## 十、E2E 测试指标系统

Suna 还建立了独立的基准测试指标收集系统，用于持续性能评估：

```
# backend/core/test_harness/metrics.py
@dataclass
class BenchmarkResult:
    prompt_id: str
    cold_start_time_ms: Optional[int]      # 冷启动耗时
    total_duration_ms: Optional[int]        # 总耗时
    tool_calls_count: int                   # 工具调用次数
    tool_call_breakdown: Dict[str, int]     # 各工具调用统计
    expected_tools_present: bool            # 预期工具是否被调用
    missing_tools: List[str]               # 缺失的工具列表
    avg_tool_call_time_ms: Optional[float]  # 平均工具调用耗时
    stream_chunk_count: int                 # 流式响应块数
    avg_chunk_interval_ms: Optional[float]  # 平均块间隔
    status: str                            # 'completed'|'failed'|'timeout'
```

测试结果存储在 Supabase 的  `benchmark_runs`  和  `benchmark_results`  表中，支持：

- 多次运行的趋势对比
- 工具调用偏差分析
- 冷启动时间统计
- 最慢调用追踪

## 十一、环境变量全景

Suna 的可观测性通过以下环境变量进行配置：

| 变量名 | 默认值 | 说明 |
| --- | --- | --- |
|  `LOGGING_LEVEL`  | INFO/DEBUG | 日志级别 |
|  `CLOUDWATCH_LOG_LEVEL`  | INFO | CloudWatch 日志级别 |
|  `CLOUDWATCH_LOGGING_ENABLED`  | true (prod) | 是否启用 CloudWatch |
|  `CLOUDWATCH_LOG_GROUP`  | /kortix/production | 日志组名 |
|  `CLOUDWATCH_LOG_STREAM`  | api/{hostname} | 日志流名 |
|  `LANGFUSE_PUBLIC_KEY`  | - | Langfuse 公钥 |
|  `LANGFUSE_SECRET_KEY`  | - | Langfuse 密钥 |
|  `LANGFUSE_HOST`  | cloud.langfuse.com | Langfuse 主机 |
|  `SENTRY_DSN`  | - | 后端 Sentry DSN |
|  `NEXT_PUBLIC_SENTRY_DSN`  | - | 前端 Sentry DSN |
|  `METRICS_LOG_INTERVAL_SECONDS`  | 300 | 指标日志间隔 |
|  `ANONYMIZED_TELEMETRY`  | false | 匿名遥测（已禁用） |

## 十二、架构总结与设计哲学

### 12.1 设计哲学

回顾 Suna 的可观测性体系，可以总结出以下设计哲学：

- 渐进式降级 ：每个可观测性组件（Langfuse、CloudWatch、Sentry）都有完善的降级策略，任何外部服务不可用都不会影响主业务
- 分层监控 ：从进程级（psutil）到应用级（Pipeline Metrics）到基础设施级（CloudWatch Alarms），每一层都有独立的监控
- 自愈优先 ：Memory Watchdog 和 Stream Cleanup 不仅监控，还主动清理僵尸状态
- 运维友好 ：丰富的 Admin API、终端仪表盘、WAL 健康检查脚本，让运维操作简单直接
- 审计可追溯 ：所有管理操作都有日志，生命周期追踪器记录了每一步的成败

### 12.2 数据流全景

```
用户请求 ──→ FastAPI ──→ Agent Pipeline
                │                 │
                │                 ├──→ Langfuse (LLM 追踪)
                │                 ├──→ Pipeline Metrics (业务指标)
                │                 └──→ Lifecycle Tracker (生命周期)
                │
                ├──→ structlog ──→ Console (本地)
                │              ──→ CloudWatch (生产)
                │
                ├──→ system_metrics ──→ CloudWatch Metrics
                │
                └──→ worker_metrics ──→ CloudWatch (ActiveAgentRuns)

前端 ──→ Sentry Tunnel ──→ Sentry (错误追踪)
     ──→ Health Hook ──→ /v1/health (健康探测)
     ──→ Admin Dashboard ──→ Admin API (运维管理)

基础设施:
  CloudWatch Alarms ──→ SNS ──→ Email (告警通知)
  K8s Monitor Script ──→ Terminal (终端仪表盘)
```

### 12.3 值得借鉴的点

如果你正在构建自己的 AI Agent 平台，Suna 的可观测性设计有以下值得学习的地方：

- Mock 降级模式 ：Langfuse Mock Client 的设计模式可以推广到所有外部依赖
- 指标健康检查 ：不只是收集指标，还要基于指标自动判定健康状态
- Lifecycle Tracker ：对于长时间运行的异步任务，追踪每一步的清理状态至关重要
- Memory Watchdog 主动清理 ：监控不应只是被动的，应该能主动清理异常状态
- 分级告警 ：Warning 和 Critical 使用不同的评估周期，平衡灵敏度和准确性

## 结语

Suna 的可观测性体系虽然没有使用重量级的 OpenTelemetry 全链路追踪框架，但通过精心设计的日志、指标、追踪和运维工具的组合，构建了一套实用且高效的可观测性方案。特别是其自建的 Pipeline Metrics 系统、Langfuse LLM 追踪集成、以及 Memory Watchdog 自愈机制，都体现了对 AI Agent 平台特有运维挑战的深刻理解。

对于中小团队而言，Suna 的方案提供了一个很好的参考—— **不一定需要最复杂的工具链，但一定需要在正确的地方建立可观测性**。每一个后台任务都需要清理追踪，每一个外部调用都需要降级策略，每一个关键指标都需要健康检查——这才是生产级系统的可观测性之道。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039141&idx=1&sn=153395eaf610f18e9b14bd63d08c9660&chksm=81201130b6579826eed9f6b47075c312d79ff9ba8980239b0ab9cdfbe3e301d22c85972a56d7
