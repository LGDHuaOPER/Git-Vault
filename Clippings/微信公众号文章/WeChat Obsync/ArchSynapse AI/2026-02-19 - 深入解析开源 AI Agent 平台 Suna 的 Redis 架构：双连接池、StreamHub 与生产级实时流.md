---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038629&idx=1&sn=241620be6d2593d04c55825ad974e371&chksm=81201730b6579e26585b8737164eb6b286066d4944859b5834be787f2031e556e847cb77fe88"
title: "深入解析开源 AI Agent 平台 Suna 的 Redis 架构：双连接池、StreamHub 与生产级实时流"
account: "ArchSynapse AI"
published_at: "2026-02-19 22:00:00"
saved_at: "2026-11-15 12:18:32"
sync_id: "art_02ca5a68338845709d19ea7ed28e82f9"
parse_status: "ok"
---

# 深入解析开源 AI Agent 平台 Suna 的 Redis 架构：双连接池、StreamHub 与生产级实时流

![图片 1](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_1.gif)

![图片 2](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_2.gif)

![图片 3](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_3.svg)

![图片 4](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_4.svg)

![图片 5](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_5.svg)

![图片 6](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_6.svg)

![图片 7](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_7.svg)

![图片 8](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_8.svg)

![图片 9](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_9.gif)

![图片 10](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_10.svg)

![图片 11](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_11.svg)

![图片 12](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_12.svg)

![图片 13](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_13.svg)

![图片 14](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_14.svg)

![图片 15](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_15.svg)

![图片 16](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_16.svg)

![图片 17](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_17.gif)

![图片 18](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_18.svg)

![图片 19](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_19.svg)

![图片 20](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_20.svg)

![图片 21](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_21.svg)

![图片 22](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_22.svg)

![图片 23](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_23.gif)

![图片 24](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_24.svg)

![图片 25](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_25.svg)

![图片 26](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_26.svg)

![图片 27](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_27.svg)

![图片 28](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_28.svg)

![图片 29](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_29.svg)

![图片 30](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_30.gif)

![图片 31](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_31.svg)

![图片 32](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_32.svg)

![图片 33](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_33.svg)

![图片 34](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_34.svg)

![图片 35](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_35.gif)

![图片 36](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_36.svg)

![图片 37](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_37.svg)

![图片 38](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_38.gif)

![图片 39](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_39.svg)

![图片 40](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_40.svg)

![图片 41](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_41.gif)

![图片 42](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_42.svg)

![图片 43](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_43.gif)

![图片 44](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_44.svg)

![图片 45](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_45.svg)

![图片 46](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_46.gif)

![图片 47](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_47.svg)

![图片 48](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_48.svg)

![图片 49](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_49.gif)

![图片 50](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_50.svg)

![图片 51](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_51.svg)

![图片 52](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_52.svg)

![图片 53](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_53.svg)

![图片 54](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_54.gif)

![图片 55](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Redis%20架构：双连接池、StreamHub%20与生产级实时流/img_55.gif)

# 夜深知雪重，时闻折竹声

> Suna 是一款开源的通用 AI Agent 平台，其后端大量依赖 Redis 实现实时通信、状态管理和缓存加速。本文将从架构设计动机出发，逐层拆解 Suna 对 Redis 的每一种应用模式，并配合核心源码进行详细分析。

## 一、全景：Redis 在 Suna 中扮演什么角色？

在 Suna 的后端架构里，Redis 并非简单的缓存层，而是承载了**五大核心职责**：

| 职责 | 使用的 Redis 数据结构 | 典型场景 |
| --- | --- | --- |
| ** 实时消息流 ** | Streams（XADD / XREAD） | Agent 执行结果 → SSE 推送到前端 |
| ** 多层缓存 ** | String（GET / SET） | Agent 配置、用户上下文、Tier 信息等 |
| ** 分布式锁与所有权 ** | String + NX + EX | Worker 抢占 Agent Run、幂等性保证 |
| ** 信号传递 ** | String + TTL | 停止信号（stop signal）、心跳（heartbeat） |
| ** WAL 持久化 ** | Streams | Write-Ahead Log，保障数据库写入不丢失 |

下面我们逐一深入。

## 二、双连接池架构：防止 XREAD 阻塞饿死普通操作

### 2.1 问题背景

Redis 是单线程模型，客户端发出的阻塞命令（如  `XREAD BLOCK 500` ）会长时间占用连接池中的连接。如果普通的  `GET/SET`  操作和阻塞的  `XREAD`  共享同一个连接池，当大量 SSE 客户端同时进行流式读取时，连接池会被耗尽，导致简单的缓存读写也无法完成——这就是经典的**连接池饥饿**（Pool Starvation）问题。

### 2.2 Suna 的解决方案：物理隔离双池

Suna 将 Redis 连接拆分为两个独立的连接池：

```
┌─────────────────────────────────────────────────────┐
│                   RedisClient                       │
│                                                     │
│  ┌──────────────────┐    ┌──────────────────────┐   │
│  │   General Pool   │    │    Stream Pool       │   │
│  │   (200 conns)    │    │    (50 conns)        │   │
│  │                  │    │                      │   │
│  │  GET / SET /     │    │  XREAD BLOCK /       │   │
│  │  DELETE / XADD   │    │  XREADGROUP BLOCK    │   │
│  │  INCR / EXPIRE   │    │                      │   │
│  │  ... 非阻塞操作    │    │  ... 所有阻塞读操作    │   │
│  └──────────────────┘    └──────────────────────┘   │
│                                                     │
│  ┌──────────────────────────────────────────────┐   │
│  │              StreamHub                        │   │
│  │     (基于 Stream Pool 的 fan-out 层)           │   │
│  └──────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

- General Pool（通用池） ：默认 200 个连接，服务所有非阻塞操作
- Stream Pool（流式池） ：默认 50 个连接，专门服务阻塞式流读取

### 2.3 核心代码实现

连接池的初始化发生在  `RedisClient.get_client()`  方法中：

```
# backend/core/services/redis.py

# 连接池大小可通过环境变量覆盖
GENERAL_POOL_SIZE = int(os.getenv("REDIS_GENERAL_POOL_SIZE", "200"))
STREAM_POOL_SIZE = int(os.getenv("REDIS_STREAM_POOL_SIZE", "50"))

class RedisClient:
    def __init__(self):
        # 通用池 - 用于 GET/SET/XADD（非阻塞操作）
        self._pool: Optional[ConnectionPool] = None
        self._client: Optional[Redis] = None
        # 流式池 - 用于 XREAD/XREADGROUP（阻塞操作）- 防止饥饿
        self._stream_pool: Optional[ConnectionPool] = None
        self._stream_client: Optional[Redis] = None
        # 用于 SSE fan-out 的 Hub（每个 stream 一个 reader，N 个客户端）
        self._hub: Optional[StreamHub] = None
```

初始化时创建两个独立的  `ConnectionPool` ，并分别绑定到不同的  `Redis`  客户端实例：

```
async def get_client(self) -> Redis:
    asyncwith self._init_lock:
        retry = Retry(ExponentialBackoff(), 3)

        # 通用池 - 用于 GET/SET/XADD（非阻塞操作）
        self._pool = ConnectionPool.from_url(
            config["url"],
            decode_responses=True,
            max_connections=GENERAL_POOL_SIZE,
            socket_timeout=SOCKET_TIMEOUT,
            socket_connect_timeout=SOCKET_CONNECT_TIMEOUT,
            socket_keepalive=True,
            retry_on_timeout=True,
            health_check_interval=HEALTH_CHECK_INTERVAL,
        )
        self._client = Redis(
            connection_pool=self._pool,
            retry=retry,
            retry_on_error=[BusyLoadingError]
        )

        # 流式池 - 用于 XREAD/XREADGROUP（阻塞操作）- 隔离以防饥饿
        self._stream_pool = ConnectionPool.from_url(
            config["url"],
            decode_responses=True,
            max_connections=STREAM_POOL_SIZE,
            # ... 相同的超时和心跳配置
        )
        self._stream_client = Redis(
            connection_pool=self._stream_pool,
            retry=retry,
            retry_on_error=[BusyLoadingError]
        )

        # 初始化验证
        await asyncio.wait_for(self._client.ping(), timeout=5.0)
        await asyncio.wait_for(self._stream_client.ping(), timeout=5.0)
        # StreamHub 使用流式池的客户端
        self._hub = StreamHub(self._stream_client)
```

### 2.4 路由策略：命令如何选择连接池

在每个流操作方法中，Suna 根据操作是否阻塞来选择客户端：

```
async def stream_read(self, stream_key, last_id="0", block_ms=None, ...):
    # 阻塞读 → 使用 stream pool
    if block_ms and block_ms > 0:
        client = self._stream_client
    else:
        # 非阻塞读 → 使用 general pool
        client = self._client
```

而写入操作  `stream_add` （底层是  `XADD` ）始终使用通用池，因为 XADD 是非阻塞的：

```
async def stream_add(self, stream_key, fields, maxlen=None, ...):
    # XADD 是非阻塞操作，使用 general pool
    client = self._client
    await client.xadd(stream_key, fields, **kwargs)
```

### 2.5 超时配置体系

Suna 建立了分层的超时保护机制，所有超时值均可通过环境变量覆盖：

| 配置项 | 默认值 | 作用 |
| --- | --- | --- |
|  `REDIS_OP_TIMEOUT`  | 5s | 普通操作（GET/SET/DELETE）超时 |
|  `REDIS_STREAM_TIMEOUT`  | 10s | 流操作（XRANGE/XLEN）超时 |
|  `REDIS_SOCKET_TIMEOUT`  | 10s | Socket 读写超时 |
|  `REDIS_SOCKET_CONNECT_TIMEOUT`  | 5s | 连接建立超时 |
|  `REDIS_HEALTH_CHECK_INTERVAL`  | 15s | 连接健康检查间隔 |

每个操作都通过统一的  `_with_timeout`  包装器执行，确保不会无限阻塞：

```
async def _with_timeout(self, coro, timeout_seconds, operation_name, default=None):
    self._op_count += 1
    try:
        return await asyncio.wait_for(coro, timeout=timeout_seconds)
    except asyncio.TimeoutError:
        self._timeout_count += 1
        logger.warning(f"[REDIS TIMEOUT] {operation_name} timed out after {timeout_seconds}s")
        return default
    except (ConnectionError, RedisConnectionError, OSError) as e:
        self._error_count += 1
        return default
```

这个设计的优雅之处在于：超时不会抛出异常，而是返回默认值，让上层调用者可以 gracefully degrade。

## 三、StreamHub：从 O(N) 到 O(1) 的连接多路复用

### 3.1 问题：SSE 连接暴涨

在 Suna 中，每个前端客户端通过 SSE（Server-Sent Events）实时接收 Agent 的执行输出。如果 100 个用户同时观察同一个 Agent Run 的输出流，朴素实现会创建 100 个  `XREAD`  循环——即 100 个阻塞连接。这不仅浪费连接池，还会给 Redis 带来不必要的负载。

### 3.2 StreamHub 的架构

StreamHub 是 Suna 自研的一层 **发布-订阅复用器**，其核心思想是：

> **每个 stream key 只维护 1 个 XREAD 循环（pump），新消息通过内存队列 fan-out 到 N 个订阅者。**

```
                   Redis Stream
                       │
                       │ XREAD BLOCK 500 (1 个连接)
                       ▼
                   ┌───────┐
                   │ Pump  │  ← asyncio.Task
                   └───┬───┘
                       │
              ┌────────┼────────┐
              ▼        ▼        ▼
           Queue₁   Queue₂   Queue₃  ← asyncio.Queue (maxsize=256)
              │        │        │
              ▼        ▼        ▼
           SSE₁     SSE₂     SSE₃    ← SSE 客户端
```

### 3.3 核心实现

**StreamHub 类完整源码分析：**

```
class StreamHub:
    """
    Multiplexes stream reads: 1 XREAD per stream key, fan-out to N clients.

    Usage:
        async with redis.hub.subscription(stream_key) as queue:
            async for msg in redis.hub.iter_queue(queue):
                yield format_sse(msg)
    """

    def __init__(self, redis_client: Redis, queue_maxsize: int = 256):
        self._redis = redis_client          # 使用 stream pool 的客户端
        self._queue_maxsize = queue_maxsize  # 每个订阅者队列的上限
        self._pumps: Dict[str, asyncio.Task] = {}       # stream_key → pump task
        self._subs: Dict[str, Set[asyncio.Queue]] = {}  # stream_key → subscriber queues
        self._lock = asyncio.Lock()
```

**订阅流程** —— 当一个 SSE 客户端接入时：

```
async def subscribe(self, stream_key: str, last_id: str = "0") -> asyncio.Queue:
    queue = asyncio.Queue(maxsize=self._queue_maxsize)
    async with self._lock:
        self._subs[stream_key].add(queue)
        self.subscribers_total += 1
        # 如果这是该 stream 的第一个订阅者，启动 pump
        if stream_key not in self._pumps:
            self._pumps[stream_key] = asyncio.create_task(self._pump(stream_key, last_id))
            self.streams_active += 1
    return queue
```

关键点：**pump 是惰性创建的**——只有当第一个客户端订阅某个 stream 时才启动，最后一个客户端退出时自动停止。

**Pump 循环** —— 唯一的 Redis 读取者：

```
async def _pump(self, stream_key: str, last_id: str):
    try:
        whileTrue:
            try:
                # 唯一的 XREAD 调用，block=500ms 后返回
                result = await self._redis.xread(
                    {stream_key: last_id}, block=500, count=10
                )
                ifnot result:
                    continue
                for stream_name, entries in result:
                    for msg_id, fields in entries:
                        last_id = msg_id
                        # 获取当前所有订阅者的快照
                        asyncwith self._lock:

                            subs = list(self._subs.get(stream_key, [ ]))

                        # Fan-out：将消息投递到每个订阅者的队列
                        for queue in subs:
                            try:
                                queue.put_nowait((msg_id, fields))
                                self.messages_delivered += 1
                            except asyncio.QueueFull:
                                # 慢消费者不会阻塞其他人
                                self.messages_dropped += 1
            except (ConnectionError, RedisConnectionError, OSError):
                await asyncio.sleep(0.5)  # 连接断开时退避
    except asyncio.CancelledError:
        raise# 被 unsubscribe 取消时正常退出
```

几个设计要点：

-  `block=500`  ：每次最多等 500ms，确保 pump 可以被及时取消
-  `count=10`  ：每次批量读取最多 10 条消息，平衡延迟和吞吐
-  `put_nowait`  +  `QueueFull`  ：慢消费者不会阻塞 pump，消息被丢弃并计入  `messages_dropped`  指标
- 连接错误退避 ：网络抖动时不会疯狂重试

**退订与清理：**

```
async def unsubscribe(self, stream_key: str, queue: asyncio.Queue):
    async with self._lock:
        subs = self._subs.get(stream_key)
        subs.discard(queue)
        # 当最后一个订阅者离开时，取消 pump 任务
        if not subs:
            task = self._pumps.pop(stream_key, None)
            if task:
                task.cancel()
                await task
            self._subs.pop(stream_key, None)
```

### 3.4 安全订阅：Context Manager 模式

为了防止"订阅了但忘记退订"导致的资源泄漏，Suna 提供了上下文管理器：

```
class _HubSubscription:
    """Context manager for safe subscribe/unsubscribe."""
    async def __aenter__(self) -> asyncio.Queue:
        self._queue = await self._hub.subscribe(self._stream_key, self._last_id)
        return self._queue

    async def __aexit__(self, exc_type, exc_val, exc_tb):
        if self._queue:
            await self._hub.unsubscribe(self._stream_key, self._queue)
        return False
```

使用方式非常简洁：

```
async with redis.hub.subscription(stream_key) as queue:
    async for msg in redis.hub.iter_queue(queue, timeout=0.5):
        if msg is not None:
            yield format_sse(msg)
```

## 四、SSE 实时流端点：完整的消息投递保证

### 4.1 端点定义

SSE 流端点是连接 Agent 执行器和前端的桥梁：

```
GET /agent-run/{agent_run_id}/stream
```

stream key 的命名规则为  `agent_run:{agent_run_id}:stream` 。

### 4.2 消息流转全链路

```
Agent Executor                    Redis                       SSE Endpoint
     │                              │                              │
     │  stream_add(data, maxlen=200)│                              │
     │──────────────────────────────▶│                              │
     │                              │                              │
     │                              │  StreamHub._pump (XREAD)     │
     │                              │◀─────────────────────────────│
     │                              │                              │
     │                              │  fan-out to Queue            │
     │                              │─────────────────────────────▶│
     │                              │                              │
     │                              │                   yield SSE event
     │                              │                              │──▶ 前端
```

### 4.3 "先订阅后追赶"策略

SSE 端点中最精妙的设计是解决一个经典的竞态条件：

```
async def stream_generator(agent_run_data, client_last_id=None):
    # ⚠️ 竞态条件分析：
    # 1. catch-up 读取消息 1-5
    # 2. 消息 6-8 在 catch-up 期间被写入 Redis
    # 3. Hub pump 读取并处理 6-8（但此时还没有订阅者）
    # 4. 订阅者在 6-8 被处理后才加入
    # 5. 订阅者永远错过 6-8
    #
    # 解决方案：先订阅，再 catch-up，然后去重

    catchup_ids = set()

    # 第一步：先订阅，让队列开始捕获新消息
    asyncwith redis.redis.hub.subscription(stream_key, last_id) as queue:

        # 第二步：读取历史消息（catch-up）

        entries = await redis.stream_range(stream_key) or [ ]

        for entry_id, fields in entries:
            response = json.loads(fields.get('data', '{}'))
            response['_event_id'] = entry_id
            yieldf"data: {json.dumps(response)}\n\n"
            catchup_ids.add(entry_id)  # 记录已发送的消息 ID

        # 第三步：处理队列中的实时消息，跳过重复
        asyncfor msg in redis.redis.hub.iter_queue(queue, timeout=0.5):
            if msg isnotNone:
                entry_id, fields = msg
                # 去重：跳过 catch-up 阶段已发送的消息
                if entry_id in catchup_ids:
                    continue
                yieldf"data: {json.dumps(response)}\n\n"
```

这个三步策略确保了**零消息丢失**：

- 先订阅 ：队列立即开始捕获新消息
- 再追赶 ：读取所有历史消息发送给客户端
- 去重处理 ：队列中可能包含追赶阶段已发送的消息，通过  `catchup_ids`  集合过滤

### 4.4 Stream 裁剪与内存管理

Agent 执行器写入时限制 stream 长度：

```
# executor.py - 写入端
await redis.stream_add(
    stream_key,
    {"data": json.dumps(response)},
    maxlen=200,           # 最多保留 ~200 条消息
    approximate=True      # 使用近似裁剪（性能更好）
)
```

SSE 端点在 catch-up 完成后也会主动裁剪旧消息：

```
# 找到最后一个安全边界（确保不会截断未完成的 LLM 响应）
safe_idx = find_last_safe_boundary(entries)
if safe_idx >= 0:
    safe_id = entries[safe_idx][0]
    next_id = f"{parts[0]}-{int(parts[1]) + 1}"
    await redis.xtrim_minid(stream_key, next_id, approximate=True)
```

这里的  `find_last_safe_boundary`  非常巧妙——它会追踪  `llm_response_start`  和  `llm_response_end`  的配对关系，确保不会在一个 LLM 响应的中间截断 stream。

## 五、多层缓存体系

### 5.1 缓存架构全景

Suna 在 Redis 上构建了一套分层缓存系统，不同类型的数据有不同的 TTL 策略：

```
┌────────────────────────────────────────────────────────────────┐
│                       缓存层级                                  │
│                                                                │
│  ┌──────────────────┐  热数据 (TTL: 5-60s)                     │
│  │ running_runs     │  当前正在运行的 Agent Run（5s）             │
│  │ message_history  │  消息历史（60s）                           │
│  │ pending_thread   │  等待中的线程（60s）                        │
│  └──────────────────┘                                          │
│                                                                │
│  ┌──────────────────┐  温数据 (TTL: 300-900s)                   │
│  │ project_meta     │  项目元数据（300s / 5min）                  │
│  │ kb_context       │  知识库上下文（300s）                       │
│  │ mcp_version      │  MCP 版本配置（300s）                      │
│  │ thread_count     │  线程计数（300s）                          │
│  │ tier_info        │  用户层级信息（600s / 10min）               │
│  │ user_context     │  用户上下文（900s / 15min）                 │
│  └──────────────────┘                                          │
│                                                                │
│  ┌──────────────────┐  冷数据 (TTL: 3600s)                      │
│  │ agent_config     │  Agent 配置（3600s / 1h）                  │
│  │ agent_mcps       │  Agent MCP 配置（3600s）                   │
│  │ agent_run_stream │  Agent Run 流数据（3600s）                  │
│  └──────────────────┘                                          │
│                                                                │
│  ┌──────────────────┐  通用缓存                                 │
│  │ cache:*          │  通用缓存层（默认 900s / 15min）            │
│  └──────────────────┘                                          │
└────────────────────────────────────────────────────────────────┘
```

### 5.2 runtime_cache：高性能运行时缓存

 `runtime_cache.py`  是 Suna 缓存系统的核心，它为每种业务数据提供了类型安全的缓存接口。以 Agent 配置缓存为例：

```
AGENT_CONFIG_TTL = 3600  # 1 小时

asyncdef get_cached_agent_config(agent_id, version_id=None):
    cache_key = f"agent_config:{agent_id}:{version_id or 'current'}"
    cached = await redis_service.get(cache_key)
    if cached:
        return _json_loads(cached)  # 使用 orjson 高性能反序列化
    returnNone

asyncdef set_cached_agent_config(agent_id, config, version_id=None, is_suna_default=False):
    # 对于 Suna 默认配置，走特殊的快速路径
    if is_suna_default:

        await set_cached_user_mcps(agent_id, config.get('configured_mcps', [ ]), ...)

        return
    cache_key = f"agent_config:{agent_id}:{version_id or 'current'}"
    await redis_service.set(cache_key, _json_dumps(config), ex=AGENT_CONFIG_TTL)
```

**序列化优化**：优先使用  `orjson` （比标准库  `json`  快 3-10 倍），fallback 到标准库：

```
try:
    import orjson
    _HAS_ORJSON = True
except ImportError:
    _HAS_ORJSON = False

def _json_dumps(value):
    if _HAS_ORJSON:
        return orjson.dumps(value).decode('utf-8')
    return json.dumps(value)
```

### 5.3 缓存失效策略

每种缓存都提供了对应的失效方法。以 Agent 配置为例，当用户修改 Agent 设置时，会一次性清除所有相关缓存：

```
async def invalidate_agent_config_cache(agent_id):
    keys = [
        f"agent_config:{agent_id}:current",
        f"agent_mcps:{agent_id}",
        f"agent_type:{agent_id}",
        f"mcp_version_config:{agent_id}",
    ]
    deleted = await delete_multiple(keys, timeout=5.0)
```

这里使用了 Redis pipeline 进行批量删除，比逐个删除效率高得多：

```
async def delete_multiple(self, keys, timeout=None):
    pipe = client.pipeline()
    for key in keys:
        pipe.delete(key)
    results = await self._with_timeout(pipe.execute(), ...)
```

### 5.4 缓存预热

Suna 在用户登录时主动预热缓存，避免首次请求的冷启动延迟：

```
async def prewarm_user_agents(user_id):
    agent_ids = await agents_repo.get_user_agent_ids(user_id)

    asyncdef prewarm_single(agent_id):
        # 检查缓存是否已存在
        agent_type = await get_cached_agent_type(agent_id)
        if agent_type == "suna":
            mcps = await get_cached_user_mcps(agent_id)
            if mcps isnotNone:
                returnNone# 已缓存，跳过

        # 加载并缓存
        agent_data = await loader.load_agent(agent_id, user_id, load_config=True)
        # 异步预热知识库缓存
        asyncio.create_task(warm_kb_context_for_agent(agent_id, client))
        returnTrue

    # 分批并行预热，每批 5 个
    for i in range(0, len(agent_ids), batch_size):
        batch = agent_ids[i:i + batch_size]
        await asyncio.gather(*[prewarm_single(aid) for aid in batch])
```

## 六、分布式所有权管理：Run Ownership

### 6.1 设计动机

在多实例部署中，多个 Worker 可能尝试执行同一个 Agent Run。Suna 使用 Redis 实现了一套完整的分布式所有权机制：

```
Worker A                 Redis                    Worker B
   │                       │                         │
   │  SET run:{id}:owner   │                         │
   │  NX=True EX=TTL       │                         │
   │───────────────────────▶│                         │
   │  ✅ claimed            │                         │
   │◀───────────────────────│                         │
   │                       │  SET run:{id}:owner     │
   │                       │  NX=True EX=TTL         │
   │                       │◀────────────────────────│
   │                       │  ❌ already claimed      │
   │                       │────────────────────────▶│
```

### 6.2 核心操作

**抢占（Claim）**：使用  `SET NX` （仅当键不存在时设置）实现原子性抢占：

```
async def claim(self, run_id: str) -> bool:
    client = await redis.get_client()
    pipeline = client.pipeline()
    pipeline.set(f"run:{{{run_id}}}:owner", self.worker_id, nx=True, ex=self.CLAIM_TTL)
    pipeline.set(f"run:{{{run_id}}}:status", "running", ex=self.CLAIM_TTL)
    pipeline.set(f"run:{{{run_id}}}:start", str(time.time()), ex=self.CLAIM_TTL)
    pipeline.set(f"run:{{{run_id}}}:heartbeat", str(time.time()), ex=self.HEARTBEAT_TTL)
    results = await pipeline.execute()
    claimed = results[0]  # NX 返回 True 表示成功抢占

    if claimed:
        await client.sadd("runs:active", run_id)  # 加入活跃集合
    return claimed
```

注意 key 中使用  `{run_id}`  的花括号——这是 Redis Cluster 的 **hash tag** 语法，确保同一个 run 的所有 key 落在同一个 slot 上，从而支持 pipeline 操作。

**心跳（Heartbeat）**：定期续约以证明 Worker 仍在活跃：

```
async def _heartbeat_batch(self, run_ids):
    client = await redis.get_client()
    now_str = str(time.time())
    # 批量更新所有 owned runs 的心跳
    results = await asyncio.gather(*[
        client.set(f"run:{{{run_id}}}:heartbeat", now_str, ex=self.HEARTBEAT_TTL)
        for run_id in run_ids
    ])
```

**孤儿检测**：当某个 Worker 崩溃后，其他 Worker 可以发现并接管其 runs：

```
async def find_orphans(self):
    active = await redis.smembers("runs:active")
    for run_id in active:
        hb = await client.get(f"run:{{{run_id}}}:heartbeat")
        if not hb or now - float(hb) > self.ORPHAN_THRESHOLD:
            orphans.append(run_id)
    return orphans
```

### 6.3 心跳健康度分级

Suna 对心跳状态进行了精细分级：

| 状态 | 判定条件 | 含义 |
| --- | --- | --- |
| ** Healthy ** | 最后成功  75s | 即将被判定为孤儿（阈值默认 90s） |

## 七、信号系统：停止信号与控制面

### 7.1 停止信号

当用户点击"停止"按钮时，前端发起 API 请求，后端将停止信号写入 Redis：

```
async def set_stop_signal(self, agent_run_id):
    key = f"agent_run:{agent_run_id}:stop"
    await self.set(key, "1", ex=300, timeout=2.0)  # TTL 5 分钟
```

Agent 执行器在每个迭代循环中轮询停止信号：

```
async def check_stop_signal(self, agent_run_id):
    key = f"agent_run:{agent_run_id}:stop"
    value = await self.get(key, timeout=2.0)  # 快速超时
    return value == "1"
```

注意这里使用了短超时（2s）——停止信号的检查不能阻塞主执行流程。

## 八、Write-Ahead Log（WAL）：用 Redis Streams 保障数据一致性

### 8.1 设计目的

Agent 执行过程中会产生大量需要持久化的数据（消息、信用扣费、状态更新）。直接写入数据库可能因网络故障而丢失。Suna 使用 Redis Streams 实现了 WAL，确保"写入 Redis 即视为安全"：

```
Agent Executor
     │
     │  append(run_id, WriteType.MESSAGE, data)
     ▼
┌─────────────┐         ┌──────────────┐
│  Redis WAL  │  ────▶  │   Flusher    │  ────▶  Database
│ (Streams)   │         │  (异步批量)    │
└─────────────┘         └──────────────┘
```

### 8.2 核心实现

WAL 使用独立的 stream key 前缀  `wal:run:{run_id}` ：

```
class WriteAheadLog:
    STREAM_PREFIX = "wal:run:"
    STREAM_MAXLEN = 1000
    ENTRY_TTL_SECONDS = 3600

    asyncdef append(self, run_id, write_type, data):
        entry = WALEntry(
            entry_id=str(uuid.uuid4()),
            run_id=run_id,
            write_type=write_type,
            data=data,
        )
        stream_key = f"{self.STREAM_PREFIX}{run_id}"

        try:
            msg_id = await redis.xadd(
                stream_key,
                {"payload": json.dumps(entry.to_dict())},
                maxlen=self.STREAM_MAXLEN,
            )
            if msg_id:
                await redis.expire(stream_key, self.ENTRY_TTL_SECONDS)
                return entry.entry_id
        except Exception:
            # Redis 不可用时，回退到本地内存缓冲
            self._local_buffer[run_id].append(entry)
```

**双重保障**：当 Redis 不可用时，WAL 条目会暂存在本地内存缓冲中，等 Redis 恢复后由 Flusher 统一处理。

## 九、幂等性保障

在分布式环境中，同一个操作可能被重复执行。Suna 使用 Redis 的  `SET NX`  来实现操作级别的幂等性检查：

```
class IdempotencyTracker:
    async def check(self, run_id, step, operation):
        key = f"run:{{{run_id}}}:idem:{step}:{operation}"
        # NX=True：仅当 key 不存在时设置，返回 True 表示"首次执行"
        return bool(await redis.set(key, "1", nx=True, ex=self.ttl))

    async def mark_step(self, run_id, step):
        # 同时更新本地缓存和 Redis
        self._local_cache[run_id] = (step, time.time())
        await redis.set(f"run:{{{run_id}}}:last_step", str(step), ex=self.ttl)
```

这确保了即使 Worker 崩溃后被另一个 Worker 接管，已完成的步骤不会被重复执行。

## 十、并发资源管理：Slot Manager

### 10.1 并发槽位控制

Suna 使用 Redis 实现了每用户的并发 Agent Run 限制：

```
def _slot_key(account_id: str) -> str:
    return f"slots:{account_id}"

# 槽位管理通过 Redis String + INCR/DECR 实现
# 每个用户根据其订阅层级有不同的并发上限
```

### 10.2 Tier 信息缓存

用户的订阅层级信息被缓存在 Redis 中，避免每次都查询数据库：

```
async def get_tier_limits(account_id):
    # 先查 Redis 缓存
    cached = await redis.get(_tier_info_key(account_id))
    if cached:
        return json.loads(cached)
    # 未命中则查数据库并缓存
    tier_info = await subscription_service.get_user_subscription_tier(account_id)
    await redis.set(_tier_info_key(account_id), json.dumps(tier_info), ex=SLOT_KEY_TTL)
    return tier_info
```

## 十一、UX 实时流：丰富的前端事件类型

Suna 通过 Redis Streams 向前端推送多种类型的实时事件，不仅仅是 Agent 的输出文本：

```
# ux_streaming.py - 统一的事件推送接口

asyncdef _stream_event(stream_key, event, timeout=2.0):
    await redis.stream_add(stream_key, {"data": json.dumps(event)}, maxlen=200)

# 事件类型包括：
await stream_ack(stream_key, agent_run_id, "Working on your request...")  # 确认收到
await stream_estimate(stream_key, estimated_seconds=15)                  # 预计耗时
await stream_prep_stage(stream_key, "loading_tools", progress=30)       # 准备阶段
await stream_thinking(stream_key, "AI is processing...")                 # 思考中
await stream_context_usage(stream_key, current_tokens=8000)              # Token 用量
await stream_summarizing(stream_key, "started", tokens_before=12000)     # 上下文压缩
await stream_degradation(stream_key, "llm", "Rate limited")             # 降级通知
await stream_user_error(stream_key, "Credit insufficient", "NO_CREDITS") # 用户错误
```

此外，工具执行的实时输出（如命令行输出）也通过 Redis Streams 流式传输：

```
# tool_output_streaming.py
async def stream_tool_output(tool_call_id, output_chunk, is_final=False):
    message = {
        "type": "tool_output_stream",
        "tool_call_id": tool_call_id,
        "output": output_chunk,      # 增量输出
        "is_final": is_final,
    }
    await redis.stream_add(ctx.stream_key, {"data": json.dumps(message)}, maxlen=200)
```

## 十二、运维与监控

### 12.1 健康检查

Suna 提供了综合的 Redis 健康检查接口：

```
async def health_check(self):
    start = time.time()
    await client.ping()
    latency_ms = (time.time() - start) * 1000

    return {
        "status": "healthy"if latency_ms < 100else"degraded",
        "latency_ms": round(latency_ms, 2),
        "pool": {
            "general_pool": {
                "max_connections": pool.max_connections,
                "available_connections": len(pool._available_connections),
                "in_use_connections": len(pool._in_use_connections),
            },
            "stream_pool": { ... },
            "hub": {
                "streams_active": hub.streams_active,
                "subscribers_total": hub.subscribers_total,
                "messages_delivered": hub.messages_delivered,
                "messages_dropped": hub.messages_dropped,
            }
        },
        "op_count": self._op_count,
        "timeout_count": self._timeout_count,
        "error_count": self._error_count,
    }
```

### 12.2 孤儿 Stream 清理

后台任务每 5 分钟扫描一次，为丢失 TTL 的 stream 补上过期时间：

```
async def cleanup_orphaned_redis_streams(max_age_seconds=3600):
    pattern = "agent_run:*:stream"
    cursor = 0
    while True:
        cursor, keys = await redis_client.scan(cursor, match=pattern, count=100)
        for key in keys:
            ttl = await redis_client.ttl(key)
            if ttl == -1:  # 没有设置 TTL
                await redis_client.expire(key, max_age_seconds)
                fixed_count += 1
        if cursor == 0:
            break
```

### 12.3 实例感知的孤儿 Run 清理

在应用启动时，Suna 只清理属于**当前实例**的孤儿 Run，不会误杀其他实例正在运行的任务：

```
async def cleanup_orphaned_agent_runs(db_client):
    current_instance_id = get_instance_id()
    stale_runs = await db_client.table('agent_runs') \
        .select('id, thread_id, started_at, metadata') \
        .eq('status', 'running').execute()

    for run in stale_runs.data:
        run_instance_id = metadata.get('instance_id')
        if run_instance_id == current_instance_id:
            runs_to_cleanup.append(run)      # 本实例的孤儿 → 清理
        elif run_instance_id isNone:
            if started_at < legacy_cutoff:
                runs_to_cleanup.append(run)  # 遗留的老数据 → 清理
        else:
            skipped_other_instance += 1      # 其他实例的 → 不碰
```

### 12.4 启动时缓存刷新

应用启动时主动清除可能过期的 tier 缓存，确保配置变更立即生效：

```
# api.py - FastAPI startup
await redis.initialize_async()
tier_keys = await redis.scan_keys("tier_info:*")
sub_keys = await redis.scan_keys("subscription_tier:*")
for key in tier_keys + sub_keys:
    await redis.delete(key)
```

## 十三、Redis Key 命名规范一览

| Key 模式 | 数据类型 | TTL | 用途 |
| --- | --- | --- | --- |
|  `agent_run:{id}:stream`  | Stream | 动态设置 | Agent 执行的实时输出流 |
|  `agent_run:{id}:stop`  | String | 300s | 停止信号 |
|  `agent_config:{id}:current`  | String | 3600s | Agent 配置缓存 |
|  `agent_mcps:{id}`  | String | 3600s | Agent MCP 配置缓存 |
|  `agent_type:{id}`  | String | 3600s | Agent 类型标识 |
|  `agent_run_stream:{id}`  | String | 3600s | Agent Run 元数据缓存 |
|  `mcp_version_config:{id}`  | String | 300s | MCP 版本配置缓存 |
|  `project_meta:{id}`  | String | 300s | 项目元数据缓存 |
|  `running_runs:{account_id}`  | String | 5s | 运行中的 Agent Run 计数 |
|  `thread_count:{account_id}`  | String | 300s | 线程计数缓存 |
|  `kb_context:{agent_id}`  | String | 300s | 知识库上下文缓存 |
|  `user_context:{user_id}`  | String | 900s | 用户上下文缓存 |
|  `message_history:{thread_id}`  | String | 60s | 消息历史缓存 |
|  `tier_info:{account_id}`  | String | 600s | 订阅层级缓存 |
|  `pending_thread:{thread_id}`  | String | 60s | 待处理线程 |
|  `slots:{account_id}`  | String | 7200s | 并发槽位计数 |
|  `run:{id}:owner`  | String | TTL | Worker 所有权 |
|  `run:{id}:heartbeat`  | String | TTL | Worker 心跳 |
|  `run:{id}:status`  | String | TTL | Run 状态 |
|  `run:{id}:idem:{step}:{op}`  | String | 3600s | 幂等性标记 |
|  `runs:active`  | Set | - | 所有活跃 Run 的集合 |
|  `wal:run:{id}`  | Stream | 3600s | Write-Ahead Log |
|  `cache:*`  | String | 900s | 通用缓存 |

## 十四、架构总结

Suna 对 Redis 的使用堪称教科书级别的工程实践，几个关键的架构决策值得借鉴：

- 双连接池隔离 ：物理隔离阻塞和非阻塞操作，从根本上杜绝连接饥饿
- StreamHub 多路复用 ：将 N 个 XREAD 合并为 1 个，连接消耗从 O(N) 降到 O(1)
- 先订阅后追赶 ：优雅地解决了 SSE 场景下的消息丢失竞态条件
- 分层 TTL 策略 ：不同热度的数据使用不同的过期时间，平衡一致性和性能
- WAL 双重保障 ：Redis Stream + 本地内存缓冲，确保任何情况下数据不丢失
- 实例感知清理 ：多实例部署时只清理自己的孤儿，不误杀他人的运行任务
- 统一超时保护 ：所有 Redis 操作都有超时兜底，超时返回默认值而非抛异常

这套架构让 Suna 能够在高并发场景下稳定运行，同时保持了代码的可维护性和可观测性。


---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038629&idx=1&sn=241620be6d2593d04c55825ad974e371&chksm=81201730b6579e26585b8737164eb6b286066d4944859b5834be787f2031e556e847cb77fe88
