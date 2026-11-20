---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038514&idx=1&sn=2f85fbb20a404a1ae4c0a68941b16774&chksm=812017a7b6579eb1fbf0496523cb64c286e3d3508f1d61e5e14f307f2fec0dc2f794164e5200"
title: "深入解析 Suna 的数据层架构：Supabase + 直连 PostgreSQL 的双通道设计"
account: "ArchSynapse AI"
published_at: "2026-02-18 20:00:00"
saved_at: "2026-11-15 11:43:23"
sync_id: "art_c73ea56bdc3a453c978819eef1d58211"
parse_status: "ok"
---

# 深入解析 Suna 的数据层架构：Supabase + 直连 PostgreSQL 的双通道设计

![图片 1](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_1.gif)

![图片 2](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_2.gif)

![图片 3](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_3.svg)

![图片 4](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_4.gif)

![图片 5](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_5.svg)

![图片 6](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_6.svg)

![图片 7](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_7.svg)

![图片 8](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_8.svg)

![图片 9](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_9.svg)

![图片 10](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_10.svg)

![图片 11](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_11.svg)

![图片 12](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_12.svg)

![图片 13](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_13.svg)

![图片 14](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_14.svg)

![图片 15](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_15.svg)

![图片 16](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_16.gif)

![图片 17](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_17.svg)

![图片 18](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_18.svg)

![图片 19](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_19.svg)

![图片 20](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_20.svg)

![图片 21](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_21.svg)

![图片 22](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_22.svg)

![图片 23](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_23.svg)

![图片 24](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_24.svg)

![图片 25](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_25.svg)

![图片 26](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_26.svg)

![图片 27](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_27.gif)

![图片 28](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_28.svg)

![图片 29](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_29.svg)

![图片 30](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_30.svg)

![图片 31](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_31.svg)

![图片 32](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_32.gif)

![图片 33](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_33.svg)

![图片 34](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_34.svg)

![图片 35](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_35.gif)

![图片 36](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_36.svg)

![图片 37](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_37.svg)

![图片 38](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_38.gif)

![图片 39](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_39.svg)

![图片 40](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_40.svg)

![图片 41](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_41.svg)

![图片 42](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_42.gif)

![图片 43](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_43.svg)

![图片 44](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_44.gif)

![图片 45](附件资源/深入解析%20Suna%20的数据层架构：Supabase%20+%20直连%20PostgreSQL%20的双通道设计/img_45.gif)

# 日暮苍山远，天寒白屋贫

> 本文以开源 AI Agent 框架 Suna 为例，深度剖析其数据层的"双通道"设计——如何同时利用 Supabase HTTP/REST 客户端和直连 PostgreSQL 连接池，在不同场景下各取所长，构建出高性能、高可靠的数据访问层。

## 一、为什么需要"双通道"？

在大多数 Web 项目中，数据库访问通常只有一条路径：要么通过 ORM 直连数据库，要么通过 BaaS 平台的 REST API。但 Suna 选择了"两条腿走路"——既保留了 Supabase 提供的认证、存储、实时推送等生态能力，又通过直连 PostgreSQL 获得了原生 SQL 的灵活性和极致性能。

这种设计并非多余的复杂度，而是基于清晰的工程权衡：

| 维度 | Supabase HTTP 通道 | PostgreSQL 直连通道 |
| --- | --- | --- |
| ** 延迟 ** | HTTP 开销，适合简单查询 | 二进制协议，毫秒级响应 |
| ** SQL 灵活度 ** | PostgREST 语法，有限的 JOIN | 完整 SQL，任意复杂查询 |
| ** 事务支持 ** | 单表操作，依赖 RPC | 原生事务、CTE、批量操作 |
| ** 生态能力 ** | Auth、Storage、Realtime、RPC | 无 |
| ** 读写分离 ** | 不支持 | 支持 Read Replica |
| ** 连接管理 ** | HTTP/2 多路复用 | 连接池（QueuePool / NullPool） |

简单来说：**Supabase 通道负责"生态能力"（认证、文件、实时推送），PostgreSQL 直连通道负责"数据密集型"操作（复杂查询、事务、批量写入）。**

## 二、整体架构概览

```
┌──────────────────────────────────────────────────────────────────┐
│                        Suna 数据层架构                             │
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌────────────────────┐  │
│  │  Frontend    │    │   Backend    │    │    Mobile App      │  │
│  │  (Next.js)   │    │  (FastAPI)   │    │   (React Native)   │  │
│  └──────┬───────┘    └──────┬───────┘    └────────┬───────────┘  │
│         │                   │                     │              │
│         ▼                   ▼                     ▼              │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │              Supabase HTTP 通道 (Channel 1)               │    │
│  │  ┌────────┐ ┌─────────┐ ┌──────────┐ ┌───────────────┐   │    │
│  │  │  Auth  │ │ Storage │ │ Realtime │ │ PostgREST/RPC │   │    │
│  │  └────────┘ └─────────┘ └──────────┘ └───────────────┘   │    │
│  └──────────────────────────────────────────────────────────┘    │
│                             │                                    │
│                    ┌────────┴────────┐                           │
│                    ▼                 ▼                           │
│  ┌─────────────────────┐  ┌─────────────────────────────┐        │
│  │  PostgreSQL 直连通道 │  │       Redis 缓存层           │        │
│  │  (Channel 2)        │  │  ┌──────────┐ ┌──────────┐  │        │
│  │  ┌───────────────┐  │  │  │ General  │ │ Stream   │  │        │
│  │  │ Primary Engine│  │  │  │ Pool(200)│ │ Pool(50) │  │        │
│  │  │ (SQLAlchemy)  │  │  │  └──────────┘ └──────────┘  │        │
│  │  └───────────────┘  │  └─────────────────────────────┘        │
│  │  ┌───────────────┐  │                                         │
│  │  │ Read Replica  │  │                                         │
│  │  │ (Failover)    │  │                                         │
│  │  └───────────────┘  │                                         │
│  └─────────────────────┘                                         │
│                    │                                             │
│                    ▼                                             │
│         ┌──────────────────┐                                     │
│         │   PostgreSQL DB  │                                     │
│         │  (Supabase 托管)  │                                     │
│         └──────────────────┘                                     │
└──────────────────────────────────────────────────────────────────┘
```

## 三、通道一：Supabase HTTP 客户端

### 3.1 核心实现：  `DBConnection`  单例

Supabase 通道的核心是  `backend/core/services/supabase.py`  中的  `DBConnection`  类。它采用**单例模式**，确保每个 Worker 进程只有一个 Supabase 客户端实例。

```
class DBConnection:
    """
    Singleton database connection per worker process.
    Provides connection pooling stats for monitoring and diagnostics.
    """
    _instance: Optional['DBConnection'] = None
    _lock = threading.Lock()

    def __new__(cls):
        if cls._instance isNone:
            with cls._lock:
                if cls._instance isNone:
                    cls._instance = super().__new__(cls)
                    cls._instance._initialized = False
                    cls._instance._client = None
                    cls._instance._async_lock = None
        return cls._instance
```

### 3.2 HTTP/2 连接池配置

Supabase 客户端底层使用  `httpx`  进行 HTTP 通信，Suna 对其进行了深度优化：

```
# 连接池参数（每个 Worker）
SUPABASE_MAX_CONNECTIONS = 50      # 最大连接数
SUPABASE_MAX_KEEPALIVE = 30        # 保活连接数
SUPABASE_KEEPALIVE_EXPIRY = 60.0   # 保活超时

# 超时配置
SUPABASE_CONNECT_TIMEOUT = 15.0   # 连接超时
SUPABASE_READ_TIMEOUT = 60.0      # 读超时
SUPABASE_WRITE_TIMEOUT = 60.0     # 写超时
SUPABASE_POOL_TIMEOUT = 45.0      # 连接池获取超时

# HTTP/2 多路复用
SUPABASE_HTTP2_ENABLED = True
```

为什么选择 HTTP/2？因为 HTTP/2 支持**多路复用**——单个 TCP 连接上可以并行处理 100 个请求。这意味着：

> 8 个 Worker × 1 个连接 × 100 并发流 = **800 并发请求能力**（单容器）

这是 Suna 架构文档中明确注释的容量设计：

```
"""
Architecture:
- Gunicorn runs 8-16 workers (separate processes)
- Each worker has its own DBConnection singleton
- Each singleton creates one HTTP/2 connection to Supabase
- HTTP/2 supports 100 concurrent streams per connection
- Total capacity: 8 workers × 100 streams = 800 concurrent requests
"""
```

### 3.3 初始化与自动重连

初始化时，Suna 使用 Service Role Key（服务端密钥）来创建客户端，从而获得管理员级别的数据库访问权限：

```
async def initialize(self):
    supabase_url = config.SUPABASE_URL
    supabase_key = config.SUPABASE_SERVICE_ROLE_KEY or config.SUPABASE_ANON_KEY

    options = AsyncClientOptions(
        postgrest_client_timeout=SUPABASE_READ_TIMEOUT,
        storage_client_timeout=SUPABASE_READ_TIMEOUT,
        function_client_timeout=SUPABASE_READ_TIMEOUT,
    )

    self._client = await create_async_client(supabase_url, supabase_key, options=options)
    self._configure_clients()  # 替换底层 httpx transport 为 HTTP/2
```

当遇到可恢复错误时（如连接关闭、路由未找到），Suna 提供了自动重连机制：

```
async def execute_with_reconnect(db: DBConnection, operation, max_retries: int = 2):
    """Execute database operation with automatic reconnection on errors."""
    for attempt in range(max_retries + 1):
        try:
            client = await db.client
            return await operation(client)
        except Exception as e:
            if DBConnection.is_recoverable_connection_error(e) and attempt < max_retries:
                await db.force_reconnect()
            else:
                raise
```

### 3.4 Supabase 通道承担的职责

#### (1) 认证（Auth）

Supabase Auth 是 Suna 整个认证体系的基础。前端通过 Supabase 客户端完成登录/注册，后端通过 JWT 验证用户身份。

**前端浏览器客户端：**

```
// apps/frontend/src/lib/supabase/client.ts
import { createBrowserClient } from '@supabase/ssr'

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  )
}
```

**前端服务端客户端（SSR）：**

```
// apps/frontend/src/lib/supabase/server.ts
import { createServerClient } from'@supabase/ssr'
import { cookies } from'next/headers'

exportasyncfunction createClient() {
const cookieStore = await cookies()
return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() { return cookieStore.getAll() },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value, options }) =>
            cookieStore.set(name, value, options)
          )
        },
      },
    }
  )
}
```

#### (2) 文件存储（Storage）

Suna 使用 Supabase Storage 管理多种文件，设计了多个存储桶：

-  `file-uploads`  ：用户上传文件（私有，50MB 限制）
-  `browser-screenshots`  ：浏览器截图
-  `agent-profile-images`  ：Agent 头像
-  `image-uploads`  ：图片文件（公开）

```
# 上传文件
await client.storage.from_('file-uploads').upload(
    storage_path, file_content, {"content-type": content_type}
)

# 生成签名 URL
signed_url = await client.storage.from_('file-uploads').create_signed_url(
    storage_path, expires_in=3600
)

# 下载文件
data = await client.storage.from_('file-uploads').download(file_path)
```

#### (3) RPC 调用（服务端函数）

对于需要**原子性保证**的复杂操作，Suna 通过 Supabase RPC 调用 PostgreSQL 存储过程。典型场景包括：

- 积分管理 ：  `deduct_credits`  、  `add_credits`  、  `atomic_daily_credit_refresh`
- 向量相似度搜索 ：  `search_memories_by_similarity`
- 分布式锁 ：  `acquire_distributed_lock`  、  `release_distributed_lock`
- 定时任务 ：  `schedule_trigger_http`  、  `unschedule_job_by_name`

以积分扣除为例：

```
# backend/core/services/credits.py
async def deduct_credits(self, user_id, amount, description=None, ...):
    client = await self._get_client()
    result = await client.rpc('deduct_credits', {
        'p_user_id': user_id,
        'p_amount': str(amount),
        'p_description': description or f'Credit usage: {amount}',
        'p_reference_id': reference_id,
        'p_reference_type': reference_type
    }).execute()
```

以记忆向量搜索为例：

```
# backend/core/memory/retrieval_service.py
result = await client.rpc(
    'search_memories_by_similarity',
    {
        'p_account_id': account_id,
        'p_query_embedding': query_embedding,
        'p_limit': retrieval_limit,
        'p_similarity_threshold': similarity_threshold
    }
).execute()
```

#### (4) 简单 CRUD 查询

对于不需要复杂 JOIN 的简单查询，Supabase 的 PostgREST 链式调用足够简洁：

```
# 查询账户信息
result = await client.from_('credit_accounts') \
    .select('balance') \
    .eq('account_id', user_id) \
    .execute()

# 查询交易记录
result = await client.from_('credit_ledger') \
    .select('*') \
    .eq('account_id', user_id) \
    .order('created_at', desc=True) \
    .limit(50) \
    .execute()
```

## 四、通道二：PostgreSQL 直连

### 4.1 核心实现：  `db.py`  连接池管理

直连通道的核心是  `backend/core/services/db.py` ，基于 **SQLAlchemy AsyncEngine + psycopg3** 构建异步连接池。

#### 连接池策略：智能选择

Suna 会根据连接目标自动选择连接池类型：

```
async def init_db() -> None:
    dsn = _get_dsn()
    is_supavisor = "pooler.supabase.com"in dsn or":6543"in dsn

    use_nullpool = USE_NULLPOOL == "true"or (USE_NULLPOOL == "auto"and is_supavisor)

    if use_nullpool:
        # Supavisor（端口 6543）已有连接池，使用 NullPool 避免双层池化
        _engine = create_async_engine(dsn, poolclass=NullPool, ...)
    else:
        # 直连 PostgreSQL（端口 5432），使用 QueuePool 管理连接
        _engine = create_async_engine(
            dsn,
            poolclass=AsyncAdaptedQueuePool,
            pool_size=POOL_SIZE,        # 每 Worker 3 个基础连接
            max_overflow=MAX_OVERFLOW,   # 允许额外 7 个溢出连接
            pool_timeout=POOL_TIMEOUT,   # 等待连接超时 30s
            pool_recycle=POOL_RECYCLE,   # 5 分钟回收连接
            pool_pre_ping=True,          # 使用前检测连接活性
            ...
        )
```

> **为什么区分 Supavisor 和直连？** Supavisor 是 Supabase 的连接池代理（PgBouncer 的替代方案）。如果应用层再加一层连接池，会导致"双层池化"——连接管理冲突，反而降低性能。因此连接 Supavisor 时使用 NullPool（不池化），连接原生 PostgreSQL 时才启用 QueuePool。

#### 连接池容量计算

Suna 对连接池大小做了精确的容量规划：

```
"""
With 8 workers per container (production):
- pool_size=3 × 8 workers = 24 base connections
- max_overflow=7 × 8 workers = 56 overflow
- Total max = 80 connections per container (safe for Supabase Pro ~200 limit)
"""
```

不同环境的配置：

| 参数 | 本地环境 | Staging/生产 |
| --- | --- | --- |
| pool_size | 3 | 3 |
| max_overflow | 5 | 7 |
| pool_timeout | 10s | 30s |
| statement_timeout | 15s | 30s |
| connect_timeout | 5s | 15s |

### 4.2 读写分离：Read Replica 支持

Suna 内置了**读写分离**支持——可选配置只读副本，将读查询自动路由到副本数据库，减轻主库压力。

```
# 初始化时同时创建主库和副本引擎
read_dsn = _get_read_replica_dsn()  # DATABASE_READ_REPLICA_URL 环境变量
if read_dsn:
    _has_read_replica = True
    _read_engine = create_async_engine(read_dsn, ...)
    _read_session_factory = async_sessionmaker(_read_engine, ...)
```

**读操作**走副本，**写操作**走主库：

```
@asynccontextmanager
asyncdef get_read_session() -> AsyncIterator[AsyncSession]:
    """读操作使用只读副本，失败时自动降级到主库"""
    use_replica = _has_read_replica and _read_session_factory isnotNone
    factory = _read_session_factory if use_replica else _session_factory

    # ... 自动故障转移逻辑
    if use_replica and attempt == MAX_RETRIES - 1:
        logger.warning("Read replica unavailable, falling back to primary")
        _stats["replica_fallbacks"] += 1
        asyncwith _session_factory() as session:
            yield session
```

Suna 还内置了**使用统计**功能，可以监控读写分离的效果：

```
_stats = {
    "primary_reads": 0,      # 主库读次数
    "replica_reads": 0,      # 副本读次数
    "replica_fallbacks": 0,  # 降级到主库的次数
}

def get_db_stats() -> Dict[str, Any]:
    total_reads = _stats["primary_reads"] + _stats["replica_reads"]
    replica_pct = (_stats["replica_reads"] / total_reads * 100) if total_reads > 0else0.0
    return {
        "has_read_replica": _has_read_replica,
        "replica_usage_pct": round(replica_pct, 2),
        ...
    }
```

### 4.3 瞬态错误重试

直连通道内置了对**瞬态错误**的智能重试机制：

```
TRANSIENT_ERRORS = (
    "connection reset", "connection refused", "connection timed out",
    "server closed the connection", "ssl connection has been closed",
    "too many connections", "connection pool exhausted",
    "canceling statement due to statement timeout",
)

# 带指数退避的重试（最多 2 次）
for attempt in range(MAX_RETRIES):
    try:
        asyncwith _session_factory() as session:
            yield session
            return
    except (OperationalError, InterfaceError) as e:
        if _is_transient(e) and attempt < MAX_RETRIES - 1:
            await asyncio.sleep(RETRY_DELAY * (2 ** attempt))
            continue
        raise
```

### 4.4 SQL 执行函数矩阵

 `db.py`  提供了一套完整的 SQL 执行函数，覆盖所有数据访问场景：

```
# 写操作（使用主库）
execute(sql, params)         # 返回多行
execute_one(sql, params)     # 返回单行
execute_mutate(sql, params)  # 带自动 commit
execute_scalar(sql, params)  # 返回标量值

# 读操作（优先使用只读副本）
execute_read(sql, params)         # 返回多行（读副本）
execute_one_read(sql, params)     # 返回单行（读副本）
execute_scalar_read(sql, params)  # 返回标量值（读副本）

# 事务
asyncwith transaction() as session:
    # 多个操作在同一事务中执行
    pass
```

每个函数内部还带有**性能监控**——当连接获取或查询执行超过 100ms 时自动打印警告日志：

```
async def execute(sql, params=None):
    async with get_session() as session:
        t1 = time.time()
        result = await session.execute(text(sql), _prep_params(params))
        t2 = time.time()
        query_ms = (t2 - t1) * 1000
        if conn_ms > 100 or query_ms > 100:
            logger.warning(f"⏱️ [DB] execute: conn={conn_ms:.0f}ms, query={query_ms:.0f}ms")
        return rows
```

### 4.5  `Table`  辅助类：类型安全的 CRUD

为了简化常见的 CRUD 操作，Suna 提供了  `Table`  辅助类——它不是 ORM，但提供了比裸 SQL 更安全、更便捷的 API：

```
from core.services.db import table

# 创建 Table 实例（启用读副本）
agents_table = table("agents", use_read_replica=True)

# 查询
agent = await agents_table.get(id_col="agent_id", id_val="xxx")
agent = await agents_table.get_by(filters={"account_id": "yyy"})
agents = await agents_table.list(filters={}, limit=20, order_by="created_at DESC")
count = await agents_table.count(filters={"account_id": "yyy"})

# 写入
await agents_table.insert(data={...})
await agents_table.update(id_col="agent_id", id_val="xxx", data={...})
await agents_table.upsert(conflict_col="agent_id", data={...})
await agents_table.delete(id_col="agent_id", id_val="xxx")
```

 `Table`  类内置了严格的 **SQL 注入防护**——所有表名、列名、排序字段都经过正则校验：

```
_IDENTIFIER_RE = re.compile(r'^[a-zA-Z_][a-zA-Z0-9_]*$')

def _validate_identifier(name: str, ctx: str = "identifier") -> str:
    if not name or not _IDENTIFIER_RE.match(name):
        raise ValueError(f"Invalid SQL {ctx}: {name!r}")
    return name
```

## 五、Repository 模式：业务与数据的桥梁

Suna 采用 **Repository 模式** 将数据访问逻辑封装在专门的仓库文件中，每个业务领域都有自己的  `repo.py` ：

```
backend/core/
├── threads/repo.py       # 线程、消息、项目
├── agents/repo.py        # Agent、Agent Run
├── memory/repo.py        # 用户记忆
├── billing/repo/         # 计费相关
├── credentials/repo.py   # 凭证管理
├── sandbox/pool_repo.py  # 沙箱池
├── triggers/repo.py      # 触发器
└── admin/repo.py         # 管理员功能
```

### 5.1 典型示例：线程列表查询

以  `threads/repo.py`  中的  `list_user_threads`  为例，展示了直连通道处理复杂 JOIN 查询的能力：

```
async def list_user_threads(account_id: str, limit: int = 100, offset: int = 0):
    sql = """
    SELECT
        t.thread_id, t.project_id, t.name, t.metadata, t.is_public,
        t.created_at, t.updated_at,
        -- 关联项目信息
        p.name AS project_name,
        p.icon_name AS project_icon_name,
        p.is_public AS project_is_public,
        -- 关联沙箱信息
        r.external_id AS sandbox_id,
        r.config AS sandbox_config,
        -- 窗口函数计算总数（无需额外 COUNT 查询）
        COUNT(*) OVER() AS total_count
    FROM threads t
    LEFT JOIN projects p ON t.project_id = p.project_id
    LEFT JOIN resources r ON p.sandbox_resource_id = r.id
    WHERE t.account_id = :account_id
    ORDER BY t.created_at DESC
    LIMIT :limit OFFSET :offset
    """
    rows = await execute(sql, {"account_id": account_id, "limit": limit, "offset": offset})
```

**为什么不用 Supabase PostgREST？** 因为这个查询涉及三表 LEFT JOIN、窗口函数  `COUNT(*) OVER()` 、以及复杂的结果映射——这些都超出了 PostgREST 的表达能力。

### 5.2 典型示例：CTE 原子操作

创建线程时需要同时创建项目、线程、消息和 Agent Run 四条记录，Suna 使用 CTE（公共表表达式）在单条 SQL 中完成：

```
async def create_thread_with_message_and_run(...):
    sql = """
    WITH new_project AS (
        INSERT INTO projects (project_id, account_id, name, created_at)
        VALUES (:project_id, :account_id, :project_name, :created_at)
        ON CONFLICT (project_id) DO UPDATE SET updated_at = EXCLUDED.created_at
        RETURNING project_id
    ),
    new_thread AS (
        INSERT INTO threads (thread_id, project_id, account_id, name, status, ...)
        SELECT :thread_id, project_id, :account_id, :thread_name, 'ready', ...
        FROM new_project
        RETURNING thread_id
    ),
    new_message AS (
        INSERT INTO messages (message_id, thread_id, type, ...)
        SELECT CAST(:message_id AS uuid), thread_id, 'user', ...
        FROM new_thread
        WHERE :has_message = true
        RETURNING message_id
    ),
    new_run AS (
        INSERT INTO agent_runs (id, thread_id, status, ...)
        SELECT :agent_run_id, thread_id, 'running', ...
        FROM new_thread
        RETURNING id
    )
    SELECT
        (SELECT project_id FROM new_project) as project_id,
        (SELECT thread_id FROM new_thread) as thread_id,
        (SELECT message_id FROM new_message) as message_id,
        (SELECT id FROM new_run) as agent_run_id
    """
    result = await execute_one(sql, {...}, commit=True)
```

这展现了直连通道的核心价值：**单次网络往返完成四表插入，原子性保证，且性能远超四次独立请求。**

### 5.3 典型示例：批量压缩消息

对话上下文压缩时需要批量更新数百条消息的 metadata，Suna 使用动态构建的 VALUES 子句一次性完成：

```
async def save_compressed_messages_batch(compressed_messages, batch_size=500):
    for batch_start in range(0, len(valid), batch_size):
        batch = valid[batch_start:batch_start + batch_size]

        values_parts = [ ]

        params = {}
        for i, (msg_id, content, is_omit) in enumerate(batch):
            values_parts.append(f"(:id_{i}, :content_{i}, :omit_{i})")
            params[f'id_{i}'] = msg_id
            params[f'content_{i}'] = content
            params[f'omit_{i}'] = is_omit

        sql = f"""
        UPDATE messages m
        SET
            metadata = COALESCE(m.metadata, '{{}}'::jsonb)
                || jsonb_build_object(
                    'compressed', true,
                    'compressed_content', data.compressed_content,
                    'omitted', data.is_omission
                ),
            updated_at = NOW()
        FROM (VALUES {', '.join(values_parts)}) AS data(id, compressed_content, is_omission)
        WHERE m.message_id = data.id::uuid
        """
        await execute_mutate(sql, params)
```

> 400 条消息的压缩：直连通道只需 1 次 SQL 调用，Supabase PostgREST 则需要 800 次（每条消息 2 次）。

## 六、双通道的协同：CreditService 案例

 `CreditService`  是理解双通道协同工作的最佳案例。同一个服务类中，**简单查询走 Supabase PostgREST，原子操作走 Supabase RPC（实际调用 PostgreSQL 存储过程）**：

```
class CreditService:
    def __init__(self):
        self.db = DBConnection()  # Supabase HTTP 客户端

    asyncdef get_balance(self, user_id: str) -> Decimal:
        client = await self._get_client()
        # 简单查询 → PostgREST
        result = await client.from_('credit_accounts') \
            .select('balance').eq('account_id', user_id).execute()
        ...

    asyncdef deduct_credits(self, user_id: str, amount: Decimal, ...) -> Dict:
        client = await self._get_client()
        # 原子扣费 → RPC（PostgreSQL 存储过程）
        result = await client.rpc('deduct_credits', {
            'p_user_id': user_id,
            'p_amount': str(amount),
            ...
        }).execute()
        ...

    asyncdef check_and_refresh_daily_credits(self, user_id: str):
        client = await self._get_client()
        # 先查询 → PostgREST
        account = await client.from_('credit_accounts') \
            .select('tier, last_daily_refresh').eq('account_id', user_id).execute()
        ...
        # 原子刷新 → RPC
        result = await client.rpc('atomic_daily_credit_refresh', {
            'p_account_id': user_id,
            'p_credit_amount': str(credit_amount),
            ...
        }).execute()
```

而线程管理等数据密集型操作则完全走直连通道：

```
# threads/repo.py - 全部使用直连通道
from core.services.db import execute, execute_one, execute_mutate

async def list_user_threads(account_id, ...):
    rows = await execute(sql, params)  # 直连 PostgreSQL

async def create_thread_with_message_and_run(...):
    result = await execute_one(sql, params, commit=True)  # 直连 PostgreSQL
```

## 七、辅助层：Redis 缓存与 Stream

除了双通道数据库访问，Suna 还引入了 Redis 作为缓存和实时流层：

```
# 分离的连接池设计
GENERAL_POOL_SIZE = 200  # 通用操作（GET/SET）
STREAM_POOL_SIZE = 50    # 流操作（XREAD）
```

**为什么要分离连接池？** Redis 的  `XREAD BLOCK`  会长时间占用连接。如果不分离，100 个 SSE 客户端的 XREAD 会占满所有连接，导致普通的 GET/SET 操作"饿死"。

Suna 还实现了  `StreamHub` ——一个巧妙的多路复用层：

```
class StreamHub:
    """
    1 XREAD per stream key, fan-out to N clients.
    100 SSE clients → 1 XREAD + 100 queues（而不是 100 个 XREAD）
    """
```

Redis 在 Suna 中的主要用途：

- 缓存 ：积分余额、用户信息等热点数据（TTL 300s）
- 停止信号 ：Agent Run 的停止控制
- SSE 流 ：实时消息推送到前端
- 分布式锁 ：配合 PostgreSQL 实现跨进程锁

## 八、前端数据访问

前端通过 Supabase JS SDK 访问数据，分为三种客户端：

### 8.1 浏览器端客户端

```
// apps/frontend/src/lib/supabase/client.ts
import { createBrowserClient } from '@supabase/ssr'

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  )
}
```

使用匿名密钥（Anon Key），配合 RLS（行级安全策略）确保用户只能访问自己的数据。

### 8.2 服务端渲染客户端

```
// apps/frontend/src/lib/supabase/server.ts
export async function createClient() {
  const cookieStore = await cookies()
  return createServerClient(url, anonKey, {
    cookies: {
      getAll() { return cookieStore.getAll() },
      setAll(cookiesToSet) { /* ... */ },
    },
  })
}
```

用于 Next.js 服务端组件和 Server Actions，通过 Cookie 传递认证状态。

### 8.3 移动端客户端

```
// apps/mobile/api/supabase.ts
export const supabase = createClient(supabaseUrl, supabaseAnonKey, {
  auth: {
    storage: AsyncStorage,           // React Native 持久化
    autoRefreshToken: true,          // 自动刷新 Token
    persistSession: true,            // 持久化会话
    detectSessionInUrl: false,       // 移动端不检测 URL
  },
})
```

## 九、Schema 管理：迁移驱动

Suna 的数据库 Schema 完全通过 **Supabase Migrations** 管理，已有 239+ 个迁移文件：

```
backend/supabase/migrations/
├── 20250416133920_agentpress_schema.sql      # 核心 Schema
├── 20250524062639_agents_table.sql           # Agents 表
├── 20250525000000_agent_versioning.sql       # 版本化系统
├── 20251211102440_user_memories.sql          # 记忆系统（含向量索引）
├── 20251226185737_resources_table.sql        # 资源/沙箱
└── ... (239+ migration files)
```

值得注意的是，Suna **没有使用 ORM 模型**。所有 Schema 定义在迁移文件中，应用层直接使用裸 SQL 操作。这个选择背后的考量是：

- 性能 ：无 ORM 反射开销
- 灵活性 ：可以充分利用 PostgreSQL 特性（JSONB、向量索引、CTE、窗口函数等）
- 可控性 ：精确控制每条 SQL 的执行计划

## 十、双通道路由决策矩阵

最后，总结 Suna 中各类操作的通道选择：

| 操作类型 | 选择通道 | 原因 |
| --- | --- | --- |
| 用户认证（登录/注册/JWT 验证） | Supabase Auth | 内置 JWT、OAuth 支持 |
| 文件上传/下载 | Supabase Storage | S3 兼容存储，签名 URL |
| 简单 CRUD（积分查询、账户信息） | Supabase PostgREST | 链式 API，代码简洁 |
| 原子操作（积分扣除、每日刷新） | Supabase RPC | 调用 PostgreSQL 存储过程 |
| 向量相似度搜索（记忆检索） | Supabase RPC | pgvector 扩展 + 存储过程 |
| 复杂 JOIN 查询（线程列表、项目详情） | PostgreSQL 直连 | 完整 SQL，多表关联 |
| CTE 批量操作（创建线程+消息+Run） | PostgreSQL 直连 | 单次往返，原子事务 |
| 批量更新（消息压缩） | PostgreSQL 直连 | 动态 VALUES，高吞吐 |
| 只读查询优化 | PostgreSQL Read Replica | 减轻主库负载 |
| 实时订阅（前端数据变更推送） | Supabase Realtime | WebSocket 推送 |
| 实时流（Agent 消息流） | Redis Stream | 高吞吐，低延迟 |
| 热点数据缓存 | Redis | TTL 缓存，减少 DB 压力 |

## 十一、设计亮点总结

**1. 清晰的职责分工**

- Supabase 通道 = "BaaS 生态能力"（Auth + Storage + Realtime + RPC）
- PostgreSQL 通道 = "数据密集型引擎"（复杂 SQL + 事务 + 读写分离）
- Redis = "加速层"（缓存 + 流 + 分布式锁）

**2. 智能连接管理**

- HTTP/2 多路复用（800 并发/容器）
- 自适应连接池（Supavisor 用 NullPool，直连用 QueuePool）
- 精确的容量规划（每 Worker 3+7 连接，8 Worker = 80 连接）

**3. 生产级可靠性**

- 瞬态错误自动重试（指数退避）
- 读副本故障自动降级
- 连接状态监控与统计
- SQL 注入防护（标识符正则校验）

**4. 性能优化到位**

- orjson 替代 json（JSONB 序列化）
- 窗口函数替代额外 COUNT 查询
- CTE 合并多表操作为单次往返
- 批量 VALUES 替代逐条操作
- 慢查询自动告警（>100ms）

**5. 开发体验友好**

-  `Table`  辅助类提供类型安全的 CRUD
- Repository 模式隔离业务逻辑与数据访问
- FastAPI Depends 注入数据库连接
- 统一的序列化工具（UUID、datetime、Decimal）

这种"双通道"设计是 Suna 数据层最显著的工程特色——它不是简单的技术堆砌，而是基于每种工具最擅长的场景做出的精准选择。Supabase 提供了开箱即用的认证、存储和实时功能，而直连 PostgreSQL 则在性能关键路径上提供了不可替代的灵活性和速度。两者协同工作，构成了一个既高效又可靠的数据访问层。


---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038514&idx=1&sn=2f85fbb20a404a1ae4c0a68941b16774&chksm=812017a7b6579eb1fbf0496523cb64c286e3d3508f1d61e5e14f307f2fec0dc2f794164e5200
