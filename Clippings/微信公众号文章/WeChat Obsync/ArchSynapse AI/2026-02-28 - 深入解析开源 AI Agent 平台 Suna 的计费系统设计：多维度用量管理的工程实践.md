---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039013&idx=1&sn=bd64454f9bb51fc8086a030044fa4c8a&chksm=812011b0b65798a6fd6b4fefb0ede3345754a1130f6b06ddeac0e4b1d66a9939552b05d889e6"
title: "深入解析开源 AI Agent 平台 Suna 的计费系统设计：多维度用量管理的工程实践"
account: "ArchSynapse AI"
published_at: "2026-02-28 23:00:00"
saved_at: "2026-11-15 12:33:47"
sync_id: "art_2d6ef4b9c1904e7bac0a0c947d0528f5"
parse_status: "ok"
---

# 深入解析开源 AI Agent 平台 Suna 的计费系统设计：多维度用量管理的工程实践

![图片 1](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_1.gif)

![图片 2](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_2.gif)

![图片 3](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_3.gif)

![图片 4](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_4.svg)

![图片 5](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_5.svg)

![图片 6](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_6.gif)

![图片 7](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_7.svg)

![图片 8](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_8.svg)

![图片 9](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_9.svg)

![图片 10](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_10.gif)

![图片 11](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_11.svg)

![图片 12](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_12.svg)

![图片 13](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_13.svg)

![图片 14](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_14.gif)

![图片 15](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_15.svg)

![图片 16](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_16.svg)

![图片 17](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_17.svg)

![图片 18](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_18.svg)

![图片 19](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_19.gif)

![图片 20](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_20.svg)

![图片 21](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_21.svg)

![图片 22](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_22.svg)

![图片 23](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_23.svg)

![图片 24](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_24.gif)

![图片 25](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_25.svg)

![图片 26](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_26.svg)

![图片 27](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_27.svg)

![图片 28](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_28.svg)

![图片 29](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_29.svg)

![图片 30](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_30.gif)

![图片 31](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_31.svg)

![图片 32](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_32.svg)

![图片 33](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_33.svg)

![图片 34](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_34.gif)

![图片 35](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_35.svg)

![图片 36](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_36.gif)

![图片 37](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_37.svg)

![图片 38](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_38.svg)

![图片 39](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_39.svg)

![图片 40](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_40.gif)

![图片 41](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_41.svg)

![图片 42](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_42.svg)

![图片 43](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_43.svg)

![图片 44](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_44.gif)

![图片 45](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_45.svg)

![图片 46](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_46.gif)

![图片 47](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_47.svg)

![图片 48](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_48.svg)

![图片 49](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_49.svg)

![图片 50](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的计费系统设计：多维度用量管理的工程实践/img_50.gif)

# 迟日江山丽，春风花草香

## 引言

对于任何 AI Agent SaaS 产品而言，计费系统都是最核心且最复杂的基础设施之一。它不仅仅是"扣钱"这么简单——它需要精确追踪多种资源的消耗、支持灵活的订阅等级、保证高并发下的数据一致性，还要与外部支付系统可靠对接。

Suna 是一个开源的通用 AI Agent 平台，其计费系统的设计展现了一个成熟 SaaS 产品在用量管理方面的工程实践。本文将从架构设计、数据模型、核心算法到具体代码实现，全方位解析 Suna 的多维度计费体系。

## 一、系统全景：计费系统解决什么问题？

Suna 的计费系统需要解决以下核心问题：

- 多维度资源计量 ：LLM Token 消耗、图片/视频/语音生成、缓存命中等不同类型的资源，各有不同的定价模型
- 多层级信用体系 ：每日刷新额度、月度订阅额度、购买额度三种信用类型，按优先级依次扣减
- 原子性扣费 ：在高并发 Agent 执行场景下，保证余额扣减的准确性和一致性
- 多支付渠道 ：同时支持 Stripe（Web端）和 RevenueCat（移动端）两套支付体系
- 实时性与性能 ：在每次 LLM 调用后毫秒级完成计费，同时不拖慢 Agent 执行速度

## 二、整体架构

### 2.1 分层架构

Suna 的计费系统采用经典的分层架构设计：

```
┌──────────────────────────────────────────────────────┐
│                   Frontend Layer                     │
│  (React组件: 定价页、信用面板、用量仪表盘、订阅管理)        │
├──────────────────────────────────────────────────────┤
│                   API Endpoints                       │
│  account_state / core / subscriptions / payments      │
├───────────────┬──────────────┬────────────────────────┤
│   Credits     │ Subscriptions│    Payments            │
│   Module      │   Module     │    Module              │
│ ┌───────────┐ │ ┌──────────┐ │ ┌────────────────────┐ │
│ │Calculator │ │ │Lifecycle │ │ │  Payment Service   │ │
│ │Integration│ │ │Service   │ │ │  Reconciliation    │ │
│ │Manager    │ │ │Handlers  │ │ │                    │ │
│ │Media Calc │ │ │Repos     │ │ │                    │ │
│ └───────────┘ │ └──────────┘ │ └────────────────────┘ │
├───────────────┴──────────────┴────────────────────────┤
│              External Integrations                    │
│     ┌─────────────┐        ┌──────────────┐           │
│     │   Stripe    │        │  RevenueCat  │           │
│     │ (Webhooks,  │        │ (Mobile IAP) │           │
│     │  Checkout)  │        │              │           │
│     └─────────────┘        └──────────────┘           │
├───────────────────────────────────────────────────────┤
│                 Data Layer                            │
│  PostgreSQL (Supabase)  +  Redis (Cache + Lock)       │
│  ┌────────────────┐  ┌──────────┐  ┌──────────────┐   │
│  │credit_accounts │  │credit_   │  │billing_      │   │
│  │                │  │ledger    │  │subscriptions │   │
│  └────────────────┘  └──────────┘  └──────────────┘   │
└───────────────────────────────────────────────────────┘
```

### 2.2 目录结构

```
backend/core/billing/
├── credits/                # 信用管理核心
│   ├── calculator.py       # Token 费用计算器
│   ├── media_calculator.py # 多媒体生成费用计算器
│   ├── integration.py      # 计费集成层（Agent执行入口）
│   └── manager.py          # 信用管理器（增/减/查）
├── subscriptions/          # 订阅管理
│   ├── service.py          # 订阅服务主入口
│   ├── services/
│   │   └── lifecycle_service.py  # 订阅生命周期（创建/续费/升降级）
│   ├── handlers/           # 订阅事件处理器
│   └── repositories/       # 数据访问层
├── payments/               # 支付处理
│   ├── service.py          # 支付服务
│   └── reconciliation.py   # 支付对账
├── external/               # 外部支付集成
│   ├── stripe/             # Stripe 集成
│   │   ├── webhooks.py     # Webhook 事件路由
│   │   ├── handlers/       # 各类事件处理器
│   │   └── idempotency.py  # 幂等性保障
│   └── revenuecat/         # RevenueCat 移动端集成
├── endpoints/              # API 端点
│   ├── account_state.py    # 账户状态查询
│   ├── core.py             # 核心计费端点
│   ├── subscriptions.py    # 订阅管理端点
│   ├── payments.py         # 支付/交易端点
│   └── webhooks.py         # Webhook 接收端点
├── domain/entities/        # 领域实体
│   ├── credit_account.py   # 信用账户实体
│   └── subscription.py     # 订阅实体
├── shared/                 # 共享配置
│   ├── config.py           # 等级配置、定价常量
│   └── cache_utils.py      # 缓存工具
└── repo/                   # 仓储层
```

## 三、数据模型设计

### 3.1 核心表：credit_accounts（信用账户）

这是整个计费系统的核心表，每个用户对应一条记录：

```
CREATE TABLE IF NOT EXISTS credit_accounts (
    account_id UUID PRIMARY KEY,
    balance DECIMAL(12, 4) NOT NULL DEFAULT 0,        -- 总余额
    daily_credits_balance DECIMAL(10, 2) DEFAULT 0,   -- 每日刷新额度余额
    expiring_credits DECIMAL(10, 2) DEFAULT 0,        -- 月度订阅额度（会过期）
    non_expiring_credits DECIMAL(10, 2) DEFAULT 0,    -- 购买额度（不过期）
    tier TEXT DEFAULT 'none',                          -- 当前订阅等级
    plan_type TEXT,                                    -- 月付/年付
    stripe_subscription_id TEXT,                       -- Stripe 订阅ID
    billing_cycle_anchor TIMESTAMPTZ,                  -- 计费周期锚点
    next_credit_grant TIMESTAMPTZ,                     -- 下次信用发放时间
    last_grant_date TIMESTAMPTZ,                       -- 上次信用发放时间
    last_daily_refresh TIMESTAMPTZ,                    -- 上次每日刷新时间
    provider TEXT DEFAULT 'stripe',                    -- 支付提供商
    -- ... 更多字段
);
```

**设计亮点：三种余额字段分离存储**

Suna 没有使用单一的  `balance`  字段，而是将余额拆分为三个独立的字段：

| 字段 | 含义 | 来源 | 过期策略 |
| --- | --- | --- | --- |
|  `daily_credits_balance`  | 每日刷新额度 | 系统定时刷新 | 每次刷新时重置 |
|  `expiring_credits`  | 月度订阅额度 | 订阅付费发放 | 每月续费时重置 |
|  `non_expiring_credits`  | 购买/赠送额度 | 用户主动购买 | 永不过期 |
|  `balance`  | 总余额（冗余） | 三者之和 | — |

 `balance`  字段作为冗余的总计字段存在，避免了每次查询余额时都要做加法运算。

### 3.2 交易流水表：credit_ledger（信用账本）

```
CREATE TABLE IF NOT EXISTS credit_ledger (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    account_id UUID NOT NULL,
    amount DECIMAL(12, 4) NOT NULL,       -- 正数=入账, 负数=扣减
    balance_after DECIMAL(12, 4) NOT NULL, -- 操作后的余额
    type TEXT NOT NULL,                    -- 交易类型
    description TEXT,                      -- 交易描述
    metadata JSONB DEFAULT '{}',          -- 扩展信息(thread_id, model等)
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

交易类型 ( `type` ) 包括：

-  `tier_grant`  — 订阅等级发放
-  `purchase`  — 用户购买
-  `admin_grant`  — 管理员发放
-  `usage`  — 使用扣减
-  `refund`  — 退款
-  `adjustment`  — 调整
-  `expired`  — 过期清零

 `metadata`  字段使用 JSONB 存储丰富的上下文信息：

```
{
    "from_daily": 0.02,
    "from_monthly": 0.05,
    "from_extra": 0.0,
    "thread_id": "thread_abc123",
    "message_id": "msg_xyz456"
}
```

这种设计使得每笔交易都可以追溯到具体的对话线程和消息，方便用户查看"某次对话花了多少钱"。

## 四、多等级订阅体系

### 4.1 等级配置

Suna 使用 Python 数据类来定义订阅等级，每个等级包含十多个维度的配额限制：

```
@dataclass
class Tier:
    name: str                           # 等级标识
    price_ids: List[str]                # Stripe 价格ID（月付/年付/承诺制）
    monthly_credits: Decimal            # 月度信用额度
    display_name: str                   # 展示名称
    can_purchase_credits: bool          # 是否允许购买额外额度
    models: List[str]                   # 可用AI模型列表
    project_limit: int                  # 项目数量限制
    thread_limit: int                   # 对话线程限制
    concurrent_runs: int                # 并发运行数限制
    custom_workers_limit: int           # 自定义Worker限制
    scheduled_triggers_limit: int       # 定时触发器限制
    app_triggers_limit: int             # 应用触发器限制
    memory_config: Optional[Dict]       # 记忆功能配置
    daily_credit_config: Optional[Dict] # 每日信用刷新配置
    monthly_refill_enabled: bool        # 是否启用月度续费
```

### 4.2 当前等级体系

| 等级 | 显示名 | 月费 | 月度额度 | 每日刷新 | 刷新间隔 | 并发数 | 模型访问 |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  `free`  | Basic | 免费 | $0 | $3.00 | 168小时(7天) | 2 | haiku |
|  `tier_2_20`  | Plus | $2/月 | $40 | $2.00 | 24小时 | 3 | 全部 |
|  `tier_6_50`  | Pro | $6/月 | $100 | $2.00 | 24小时 | 5 | 全部 |
|  `tier_25_200`  | Ultra | $25/月 | $400 | $2.00 | 24小时 | 20 | 全部 |

注意几个精妙的设计：

**1. 免费用户的"细水长流"策略**

免费用户每 168 小时（7天）刷新一次 $3.00 的额度。这比"每天给一点"更节省成本——因为不活跃用户不会积累大量未使用额度，但活跃用户每周仍能获得足够尝鲜的资源。

**2. 付费用户的"双保险"额度**

付费用户同时拥有月度大额度（如 Plus 的  $40）和每日小额度（$ 2.00/天），日常轻度使用走每日额度（24小时刷新），大规模使用走月度额度。这种设计让用户感觉"每天都有新额度"，体验更好。

**3. 多维度配额联动**

每个等级不仅限制信用额度，还同时限制并发运行数、项目数、触发器数、记忆条数等。以记忆功能为例：

```
# Free 用户：最多10条记忆，每次检索2条
memory_config={'enabled': True, 'max_memories': 10, 'retrieval_limit': 2}

# Ultra 用户：最多2000条记忆，每次检索40条
memory_config={'enabled': True, 'max_memories': 2000, 'retrieval_limit': 40}
```

### 4.3 额度购买包

Ultra 用户还可以购买不过期的额外额度：

```
CREDIT_PACKAGES = [
    {'amount': Decimal('10.00'),  'stripe_price_id': '...'},
    {'amount': Decimal('25.00'),  'stripe_price_id': '...'},
    {'amount': Decimal('50.00'),  'stripe_price_id': '...'},
    {'amount': Decimal('100.00'), 'stripe_price_id': '...'},
    {'amount': Decimal('250.00'), 'stripe_price_id': '...'},
    {'amount': Decimal('500.00'), 'stripe_price_id': '...'},
]
```

## 五、费用计算引擎

### 5.1 LLM Token 费用计算

这是最核心的计费场景。每次 Agent 调用 LLM 后，系统需要根据实际 Token 消耗计算费用：

```
def calculate_token_cost(prompt_tokens: int, completion_tokens: int, model: str) -> Decimal:
    # 从模型注册表获取定价信息
    pricing = model_manager.get_pricing(model)

    if pricing:
        # 按百万Token定价
        input_cost = Decimal(prompt_tokens) / Decimal('1000000') \
                     * Decimal(str(pricing.input_cost_per_million_tokens))
        output_cost = Decimal(completion_tokens) / Decimal('1000000') \
                      * Decimal(str(pricing.output_cost_per_million_tokens))
        # 应用 1.2x 加价系数
        total_cost = (input_cost + output_cost) * TOKEN_PRICE_MULTIPLIER
        return total_cost

    # 找不到定价时的安全兜底
    return Decimal('0.01')
```

**关键设计点：**

- TOKEN_PRICE_MULTIPLIER = 1.2 ：在原始 API 成本基础上加价 20%，这是平台的利润来源
- Decimal 精度 ：全程使用  `Decimal`  类型避免浮点数精度丢失
- 安全兜底 ：当模型定价未配置时，返回 $0.01 作为保底费用，宁可少收也不能出错

### 5.2 缓存感知的分级计费

Suna 对 LLM 缓存命中和缓存写入实现了差异化计费：

```
# 在 BillingIntegration.deduct_usage 中
if cache_read_tokens > 0 or cache_creation_tokens > 0:
    # 将 prompt_tokens 分解为三部分
    non_cached_prompt_tokens = prompt_tokens - cache_read_tokens - cache_creation_tokens

    # 1. 缓存读取（最便宜）
    cached_read_cost = calculate_cached_token_cost(cache_read_tokens, model)

    # 2. 缓存写入（中间价格）
    cache_write_cost = calculate_cache_write_cost(cache_creation_tokens, model, cache_ttl="5m")

    # 3. 常规Token（最贵）
    non_cached_cost = calculate_token_cost(non_cached_prompt_tokens, completion_tokens, model)

    cost = cached_read_cost + cache_write_cost + non_cached_cost
else:
    # 无缓存，全部按常规计费
    cost = calculate_token_cost(prompt_tokens, completion_tokens, model)
```

这种设计意味着：当 Anthropic Claude 的 Prompt Caching 命中时，用户实际支付的费用会大幅降低。系统忠实地将缓存带来的成本降低传递给用户（虽然仍收取 1.2x 加价）。

### 5.3 多媒体生成计费

除了 LLM Token，Suna 还支持图片、视频、语音等多媒体生成的计费。 `media_calculator.py`  实现了一套完整的多媒体定价体系：

```
# Replicate 平台的模型定价表
REPLICATE_PRICING = {
    # GPT Image —— 支持质量变体(low/medium/high)
    "openai/gpt-image-1.5": {
        "type": "per_image",
        "has_variants": True,
        "variants": {
            "low": Decimal("0.02"),
            "medium": Decimal("0.05"),
            "high": Decimal("0.136"),
        }
    },
    # Seedance 视频 —— 按秒计费，有无音频价格不同
    "bytedance/seedance-1.5-pro": {
        "type": "per_second",
        "cost_usd_per_second_with_audio": Decimal("0.052"),
        "cost_usd_per_second_without_audio": Decimal("0.026"),
        "min_seconds": 2,
        "max_seconds": 12,
    },
    # 语音生成 —— 按字符数计费
    "resemble-ai/chatterbox-turbo": {
        "type": "per_characters",
        "cost_usd_per_1k_chars": Decimal("0.025"),
    },
}
```

**多维计费模型**一览：

| 资源类型 | 计费单位 | 计费公式 | 加价系数 |
| --- | --- | --- | --- |
| LLM Token | 每百万Token | (input_tokens × input_price + output_tokens × output_price) × 1.2 | 1.2x |
| 缓存读取 Token | 每Token | cache_read_tokens × cached_read_price × 1.2 | 1.2x |
| 图片生成 | 每张 | variant_price × count × 1.2 | 1.2x |
| 视频生成 | 每秒 | cost_per_second × clamped_duration × 1.2 | 1.2x |
| 语音合成 | 每千字符 | (chars / 1000) × cost_per_1k × 1.2 | 1.2x |

**等级差异化质量控制**：

```
def select_image_quality(tier_name: str) -> str:
    """免费用户默认 low 质量，付费用户默认 medium"""
    if tier_name in FREE_TIERS:
        return "low"   # 成本 $0.02
    else:
        return "medium"  # 成本 $0.05
```

免费用户的图片生成自动降级为 low 质量，既节省了平台成本，也作为付费升级的激励。

## 六、原子扣费：并发安全的核心

### 6.1 问题场景

在 Agent 执行过程中，一次完整的任务可能触发数十次 LLM 调用。如果多个 Agent 并行执行，就会出现经典的并发扣费问题：

```
Thread A 读取余额: $10.00
Thread B 读取余额: $10.00
Thread A 扣减 $3.00 → 更新为 $7.00
Thread B 扣减 $3.00 → 更新为 $7.00  ← 错误！应该是 $4.00
```

### 6.2 PostgreSQL 原子函数解决方案

Suna 使用 PostgreSQL 存储过程（ `FOR UPDATE`  行级锁）实现原子扣费：

```
CREATE OR REPLACE FUNCTION atomic_use_credits(
    p_account_id UUID,
    p_amount NUMERIC(10, 2),
    p_description TEXT DEFAULT 'Credit usage',
    p_thread_id TEXT DEFAULT NULL,
    p_message_id TEXT DEFAULT NULL
) RETURNS JSONB AS $$
DECLARE
    v_daily_balance NUMERIC(10, 2);
    v_expiring_balance NUMERIC(10, 2);
    v_non_expiring_balance NUMERIC(10, 2);
    v_amount_from_daily NUMERIC(10, 2) := 0;
    v_amount_from_expiring NUMERIC(10, 2) := 0;
    v_amount_from_non_expiring NUMERIC(10, 2) := 0;
    v_remaining NUMERIC(10, 2);
BEGIN
    -- 🔒 使用 FOR UPDATE 锁定行，阻止并发读写
    SELECT COALESCE(daily_credits_balance, 0),
           COALESCE(expiring_credits, 0),
           COALESCE(non_expiring_credits, 0)
    INTO v_daily_balance, v_expiring_balance, v_non_expiring_balance
    FROM public.credit_accounts
    WHERE account_id = p_account_id
    FOR UPDATE;

    v_remaining := p_amount;

    -- Step 1: 优先扣减【每日额度】（最先过期的先用）
    IF v_remaining > 0 AND v_daily_balance > 0 THEN
        IF v_daily_balance >= v_remaining THEN
            v_amount_from_daily := v_remaining;
            v_remaining := 0;
        ELSE
            v_amount_from_daily := v_daily_balance;
            v_remaining := v_remaining - v_daily_balance;
        END IF;
    END IF;

    -- Step 2: 其次扣减【月度订阅额度】（每月过期）
    IF v_remaining > 0 AND v_expiring_balance > 0 THEN
        IF v_expiring_balance >= v_remaining THEN
            v_amount_from_expiring := v_remaining;
            v_remaining := 0;
        ELSE
            v_amount_from_expiring := v_expiring_balance;
            v_remaining := v_remaining - v_expiring_balance;
        END IF;
    END IF;

    -- Step 3: 最后扣减【购买额度】（永不过期，可透支为负）
    IF v_remaining > 0 THEN
        v_amount_from_non_expiring := v_remaining;
        v_remaining := 0;
    END IF;

    -- 更新所有余额
    UPDATE public.credit_accounts SET
        daily_credits_balance = v_daily_balance - v_amount_from_daily,
        expiring_credits = v_expiring_balance - v_amount_from_expiring,
        non_expiring_credits = v_non_expiring_balance - v_amount_from_non_expiring,
        balance = (v_daily_balance - v_amount_from_daily)
                + (v_expiring_balance - v_amount_from_expiring)
                + (v_non_expiring_balance - v_amount_from_non_expiring),
        updated_at = NOW()
    WHERE account_id = p_account_id;

    -- 记录交易流水（含三池扣减明细）
    INSERT INTO public.credit_ledger (account_id, amount, balance_after, type, description, metadata)
    VALUES (p_account_id, -p_amount, ..., 'usage', p_description,
        jsonb_build_object(
            'from_daily', v_amount_from_daily,
            'from_monthly', v_amount_from_expiring,
            'from_extra', v_amount_from_non_expiring,
            'thread_id', p_thread_id,
            'message_id', p_message_id
        ));

    RETURN jsonb_build_object('success', true, ...);
END;
$$ LANGUAGE plpgsql;
```

### 6.3 三池扣减优先级

```
扣费金额 → [每日额度] → [月度额度] → [购买额度]
           (先到期的先用)  (每月过期)  (永不过期，可透支)
```

这个优先级的经济逻辑：

- 每日额度 最先消耗：因为它会在下次刷新时重置，不用白不用
- 月度额度 其次消耗：因为它会在下个计费周期重置
- 购买额度 最后消耗：这是用户真金白银买的，永不过期，要优先保护

**允许透支设计**：购买额度（ `non_expiring_credits` ）允许扣成负数。这是为了避免一次 LLM 调用中途因为零头差异导致失败，宁可让用户稍微透支几分钱，也不要中断正在进行的任务。

### 6.4 应用层的降级策略

应用层代码优先使用原子函数，失败时自动降级到手动事务：

```
class CreditManager:
    def __init__(self):
        self.use_atomic_functions = True  # 优先使用原子函数

    async def deduct_credits(self, account_id, amount, ...):
        if self.use_atomic_functions:
            try:
                result = await billing_repo.atomic_use_credits(
                    account_id=account_id,
                    amount=float(amount),
                    description=description,
                    thread_id=thread_id,
                    message_id=message_id
                )
                if result:
                    # 更新 Redis 缓存
                    await Cache.set(f"credit_balance:{account_id}",
                                    balance_data, ttl=300)
                    return result
            except Exception as e:
                logger.warning("[ATOMIC] Falling back to manual transaction")

        # 降级：手动查询 + 更新（仍有事务保障，但不是行级锁）
        return await self._deduct_credits_manual(...)
```

## 七、Agent 执行中的完整计费流程

下面梳理一次完整的 Agent 执行中，计费系统是如何工作的：

### 7.1 执行前检查

```
用户发送消息
    ↓
API 层: start_agent_run()
    ↓
_check_billing_and_limits()
    ├── 1. 检查模型访问权限 (is_model_allowed)
    │     Free 用户只能用 haiku，付费用户可用所有模型
    ├── 2. 检查/刷新每日额度 (check_and_refresh_daily_credits)
    │     通过 Redis 缓存判断今天是否已检查，避免重复刷新
    ├── 3. 检查余额 (check_and_reserve_credits)
    │     balance >= 0 才允许执行
    └── 4. 检查并发限制 (concurrent_runs)
          不同等级有不同并发上限
```

代码实现的关键逻辑：

```
class BillingIntegration:
    @staticmethod
    async def check_and_reserve_credits(account_id, ...):
        # 本地开发模式直接放行
        if config.ENV_MODE == EnvMode.LOCAL:
            return True, "Local mode", None

        # 1. 检查每日信用刷新（Redis 缓存1小时）
        today = datetime.now(timezone.utc).date().isoformat()
        cache_key = f"daily_credit_check:{account_id}:{today}"
        cached_check = await redis.get(cache_key)

        if not cached_check:
            refreshed, amount = await credit_service.check_and_refresh_daily_credits(account_id)
            await redis.set(cache_key, "checked", ex=3600)  # 缓存1小时

        # 2. 查询余额（优先用缓存，缓存TTL=5分钟）
        balance_info = await credit_manager.get_balance(account_id, use_cache=True)
        balance = Decimal(str(balance_info.get('total', 0)))

        # 3. 余额判断
        if balance < 0:
            return False, "Insufficient credits...", None
        return True, f"Credits available: {int(balance * 100)}", None
```

### 7.2 执行中计费

Agent 每一轮 LLM 调用完成后，都会触发计费：

```
LLM 调用完成
    ↓
BillingHandler.handle()              ← 提取 Token 使用量
    ├── prompt_tokens
    ├── completion_tokens
    ├── cache_read_tokens             ← Prompt Caching 命中
    └── cache_creation_tokens         ← Prompt Caching 写入
    ↓
billing_integration.deduct_usage()   ← 计算费用并扣减
    ├── calculate_token_cost()        ← 常规Token费用
    ├── calculate_cached_token_cost() ← 缓存读取费用
    ├── calculate_cache_write_cost()  ← 缓存写入费用
    ↓
credit_manager.deduct_credits()      ← 执行扣减
    ↓
atomic_use_credits()                 ← PostgreSQL 原子操作
    ├── FOR UPDATE 行级锁
    ├── 三池优先级扣减
    └── 写入 credit_ledger 流水
    ↓
Cache.set(credit_balance:xxx)        ← 更新 Redis 缓存
```

 `BillingHandler`  的实现展示了如何从 LLM 响应中精确提取各类 Token 计数：

```
class BillingHandler:
    @staticmethod
    async def handle(thread_id, content, saved_message, account_id):
        usage = content.get("usage", {})

        prompt_tokens = int(usage.get("prompt_tokens", 0) or 0)
        completion_tokens = int(usage.get("completion_tokens", 0) or 0)

        # 缓存读取Token（兼容不同API格式）
        cache_read_tokens = int(usage.get("cache_read_input_tokens", 0) or 0)
        if cache_read_tokens == 0:
            cache_read_tokens = int(
                (usage.get("prompt_tokens_details") or {})
                .get("cached_tokens", 0) or 0
            )

        # 缓存写入Token
        cache_creation_tokens = int(usage.get("cache_creation_input_tokens", 0) or 0)

        if account_id and (prompt_tokens > 0 or completion_tokens > 0):
            await billing_integration.deduct_usage(
                account_id=account_id,
                prompt_tokens=prompt_tokens,
                completion_tokens=completion_tokens,
                model=model or "unknown",
                message_id=str(saved_message['message_id']),
                thread_id=str(thread_id),
                cache_read_tokens=cache_read_tokens,
                cache_creation_tokens=cache_creation_tokens
            )
```

### 7.3 执行中的余额监控

Agent 执行过程中会周期性检查余额，避免在余额用完后继续执行：

```
Agent 运行中
    ↓ (每轮循环)
RunState._check_credits()
    ├── 余额 >= 0 → 继续执行
    └── 余额 < 0 → 终止执行，返回"余额不足"消息
```

## 八、缓存策略：性能与一致性的平衡

### 8.1 多层缓存体系

```
查询层级:
    Redis Cache (TTL=5min) → PostgreSQL → Cache Write-back

缓存Key设计:
    credit_balance:{account_id}        → 余额数据 (TTL=300s)
    credit_summary:{account_id}        → 余额摘要 (TTL=300s)
    account_state:{account_id}         → 完整账户状态 (TTL=120s)
    account_state_minimal:{account_id} → 轻量账户状态 (TTL=60s)
    daily_credit_check:{account_id}:{date} → 每日刷新标记 (TTL=3600s)
    stripe_sub:{subscription_id}       → Stripe订阅数据 (TTL=600s)
```

### 8.2 Write-Through 缓存更新

每次余额变动后，不是简单地失效缓存，而是直接写入新的缓存值：

```
# 扣减成功后，立即更新缓存（而不是等下次查询时重新加载）
balance_data = {
    'total': float(new_balance),
    'account_id': account_id
}
await Cache.set(f"credit_balance:{account_id}", balance_data, ttl=300)
await Cache.invalidate(f"credit_summary:{account_id}")
```

这种策略的好处：下一次 Agent 调用的余额检查可以直接命中缓存，避免了额外的数据库查询。

### 8.3 账户状态的双端点设计

```
# 轻量端点 —— 仅返回余额和订阅状态，单次DB查询，~10ms
@router.get("/account-state/minimal")
async def get_minimal_account_state():
    # 仅查询 credit_accounts 表
    # 适用于仪表盘页面高频轮询
    ...

# 完整端点 —— 返回余额+模型列表+各类限额+调度变更，~50ms
@router.get("/account-state")
async def get_account_state():
    # 并行查询 credit_accounts + subscription_tier
    # 加载所有模型列表和限额
    # 适用于设置页面
    ...
```

## 九、每日信用刷新机制

### 9.1 分布式锁防重复

每日信用刷新是一个关键操作——它必须保证每个用户在每个刷新周期内只执行一次。Suna 使用分布式锁 + 数据库级防重双重保障：

```
async def check_and_refresh_daily_credits(self, user_id: str):
    # 获取分布式锁（基于 Redis）
    lock_key = f"daily_refresh:{user_id}:{today}"
    lock = DistributedLock(lock_key, timeout_seconds=60)
    acquired = await lock.acquire(wait=True, wait_timeout=5)

    if not acquired:
        return False, Decimal('0')  # 另一个请求正在处理

    try:
        # 调用原子数据库函数（内部再次检查时间间隔）
        result = await client.rpc('atomic_daily_credit_refresh', {
            'p_account_id': user_id,
            'p_credit_amount': str(credit_amount),
            'p_refresh_interval_hours': refresh_interval_hours
        }).execute()

        if response.get('duplicate_prevented'):
            return False, Decimal('0')  # 数据库层面防重成功

        if response.get('success'):
            # 刷新缓存
            await self.cache.invalidate(f"credit_balance:{user_id}")
            return True, credits_granted
    finally:
        await lock.release()
```

**双重防护**：

- Redis 分布式锁 ：防止同一用户的并发请求同时触发刷新
- 数据库原子函数 ：即使锁失效，数据库内部的时间间隔检查也能防止重复发放

## 十、Stripe Webhook 支付集成

### 10.1 Webhook 事件路由

```
class WebhookService:
    async def process_stripe_webhook(self, request: Request):
        # 1. 验证签名
        event = stripe.Webhook.construct_event(
            payload, sig_header, config.STRIPE_WEBHOOK_SECRET
        )

        # 2. 幂等性检查（防止重复处理）
        can_process, reason = await WebhookLock.check_and_mark_webhook_processing(
            event.id, event.type
        )
        if not can_process:
            return {'status': 'success', 'message': f'Already processed: {reason}'}

        # 3. 事件路由
        if event.type == 'checkout.session.completed':
            await CheckoutHandler.handle_checkout_session_completed(event, client)
        elif event.type in ['customer.subscription.created', 'customer.subscription.updated']:
            await SubscriptionHandler.handle_subscription_created_or_updated(event, client)
        elif event.type in ['invoice.payment_succeeded', 'invoice.paid']:
            await InvoiceHandler.handle_invoice_payment_succeeded(event, client)
        elif event.type == 'customer.subscription.deleted':
            await SubscriptionHandler.handle_subscription_deleted(event, client)
        elif event.type in ['charge.refunded', 'payment_intent.refunded']:
            await RefundHandler.handle_refund(event, client)

        # 4. 标记处理完成
        await WebhookLock.mark_webhook_completed(event.id)
```

### 10.2 订阅生命周期

```
用户选择等级 → 前端调用 create-checkout-session
    ↓
Stripe Checkout 页面完成支付
    ↓
Stripe 发送 checkout.session.completed Webhook
    ↓
CheckoutHandler:
    1. 查找/创建 credit_account
    2. 设置 tier、plan_type
    3. 计算 billing_cycle_anchor
    4. 调用 lifecycle_service.grant_subscription_credits()
    5. 设置 next_credit_grant 日期
    6. 失效所有缓存
    ↓
每月续费：Stripe 发送 invoice.payment_succeeded
    ↓
InvoiceHandler:
    1. 判断是续费（非首次付款）
    2. 调用 credit_manager.reset_expiring_credits()
    3. 重置月度额度为新的满额
    4. 更新 next_credit_grant
```

### 10.3 内联结算与升级

Suna 还实现了一套精巧的 **内联结算（Inline Checkout）**机制，允许用户无需跳转 Stripe 页面即可完成订阅升级：

```
@router.post("/create-inline-checkout")
async def create_inline_checkout(request, account_id):
    # 检查是否已有活跃订阅
    existing_subs = await stripe.Subscription.list_async(
        customer=customer_id, status='active', limit=1
    )

    if existing_subs.data:
        existing_sub = existing_subs.data[0]
        # 比较月度额度判断是否为升级
        if new_credits > current_credits:
            # 直接修改订阅（使用已有支付方式，即时扣费）
            updated_sub = await stripe.Subscription.modify_async(
                existing_sub['id'],
                items=[{'id': existing_items[0]['id'], 'price': price_id}],
                proration_behavior='always_invoice',  # 按比例计费
            )
            # 立即发放新等级额度
            await lifecycle_service.grant_subscription_credits(...)
            return {'upgraded': True, 'credits_granted': ...}

    # 新订阅：创建 incomplete 状态的订阅
    subscription = await stripe.Subscription.create_async(
        customer=customer_id,
        items=[{'price': price_id}],
        payment_behavior='default_incomplete',
        expand=['latest_invoice.payment_intent'],
    )
    # 返回 client_secret 供前端 PaymentElement 使用
    return {'client_secret': payment_intent['client_secret'], ...}
```

## 十一、用量分析与可视化

### 11.1 多维度用量查询

Suna 提供了丰富的用量查询 API：

```
GET /billing/payments/transactions          # 交易流水（分页）
GET /billing/payments/transactions/summary  # 交易汇总（按类型）
GET /billing/payments/credit-usage          # 信用使用记录（含模型、Token详情）
GET /billing/payments/credit-usage-by-thread # 按对话线程聚合用量
GET /billing/core/usage-history             # 使用历史（按天）
GET /billing/core/credit-breakdown          # 信用构成明细
```

### 11.2 按线程聚合分析

一个特别实用的功能是按对话线程查看用量，帮助用户了解"哪次对话花了多少钱"：

```
@router.get("/credit-usage-by-thread")
async def get_credit_usage_by_thread(account_id, limit, offset, days, start_date, end_date):
    # 从 credit_ledger 按 thread_id 聚合
    paginated_threads, total_threads, total_usage = \
        await billing_repo.get_credit_usage_by_thread_with_dates(
            account_id=account_id,
            start_date=start_dt,
            end_date=end_dt
        )

    # 关联对话详情（项目名称等）
    thread_details = await billing_repo.get_thread_details(thread_ids)

    return {
        'thread_usage': [
            {
                'thread_id': t['thread_id'],
                'project_name': details.get('project_name', ''),
                'credits_used': t['total_amount'] * CREDITS_PER_DOLLAR,
                'last_used': t['last_usage'],
            }
            for t in paginated_threads
        ],
        'summary': {
            'total_credits_used': total_usage * CREDITS_PER_DOLLAR,
            'total_threads': total_threads,
        }
    }
```

### 11.3 内部计量单位转换

Suna 在内部统一使用**美元**作为计量单位，面向用户展示时转换为**信用点**（Credits）：

```
CREDITS_PER_DOLLAR = 100  # 1美元 = 100信用点

# API 响应中统一转换
return {
    'balance': current_balance * CREDITS_PER_DOLLAR,  # $10.00 → 1000 credits
    'total_usage': total_usage * CREDITS_PER_DOLLAR,
}
```

这种设计的好处：

- 内部计算始终使用美元，与 API 定价直接对应，避免转换误差
- 面向用户使用"信用点"概念，整数展示更友好（"您还有 1000 点" vs "您还有 $10.00"）

## 十二、账户状态聚合 API

 `account-state`  接口是前端获取所有计费信息的统一入口，它聚合了多个维度的数据：

```
async def _build_account_state(account_id):
    # 并行获取：信用账户 + 订阅等级信息
    credit_account, subscription_tier_info = await asyncio.gather(
        get_credit_account(account_id),
        subscription_service.get_user_subscription_tier(account_id)
    )

    return {
        'credits': {
            'total': total_credits,          # 总额度
            'daily': daily_credits,          # 每日额度余额
            'monthly': monthly_credits,      # 月度额度余额
            'extra': extra_credits,          # 购买额度余额
            'can_run': total_credits >= 1,   # 是否可执行
            'daily_refresh': {               # 下次刷新信息
                'next_refresh_at': '...',
                'seconds_until_refresh': 3600,
            }
        },
        'subscription': {
            'tier_key': 'tier_6_50',
            'tier_display_name': 'Pro',
            'status': 'active',
            'billing_period': 'monthly',
            'commitment': {...},             # 年度承诺信息
            'scheduled_change': {...},       # 计划中的降级/变更
        },
        'models': [...],                     # 可用模型列表
        'limits': {
            'projects': {'current': 5, 'max': 100000, 'can_create': True},
            'threads': {'current': 12, 'max': 100000, 'can_create': True},
            'concurrent_runs': {'running_count': 1, 'limit': 5, 'can_start': True},
            'ai_worker_count': {'current_count': 3, 'limit': 20, 'can_create': True},
            'trigger_count': {
                'scheduled': {'current_count': 2, 'limit': 10},
                'app': {'current_count': 5, 'limit': 50},
            }
        },
        'tier': {
            'name': 'tier_6_50',
            'display_name': 'Pro',
            'monthly_credits': 10000,
            'can_purchase_credits': False,
        }
    }
```

## 十三、值得学习的设计模式

### 13.1 本地开发模式

每个关键的计费检查点都有本地开发模式的旁路：

```
if config.ENV_MODE == EnvMode.LOCAL:
    return True, "Local mode", None
```

这意味着开发者在本地调试时完全不受计费限制，极大提升了开发体验。

### 13.2 渐进式降级

原子函数 → 手动事务 → 保底费用，三层降级策略确保了系统的鲁棒性：

```
原子函数调用成功 → 返回精确结果
    ↓ (失败)
手动事务降级 → 返回近似结果
    ↓ (定价查询失败)
保底费用 $0.01 → 宁可少收也不出错
```

### 13.3 幂等性设计

从 Webhook 处理到信用发放，每个关键操作都有幂等性保障：

```
# Webhook: 事件ID去重
can_process, reason = await WebhookLock.check_and_mark_webhook_processing(event.id, event.type)

# 信用添加: 幂等键
idempotency_key = f"{account_id}_{description}_{amount}_{timestamp}"

# 每日刷新: 分布式锁 + 数据库时间检查
lock_key = f"daily_refresh:{user_id}:{today}"
```

### 13.4 冗余余额的最终一致性

 `balance`  字段是  `daily_credits_balance + expiring_credits + non_expiring_credits`  的冗余总和。原子函数保证了它在每次操作后与三个子余额严格一致。即使出现不一致（如bug或故障恢复），系统也可以随时根据三个子余额重新计算总余额。

## 十四、总结

Suna 的计费系统是一个典型的**多维度、多层级、高并发** SaaS 计费方案。它的设计可以总结为以下核心原则：

- 数据分离 ：三种信用池独立存储、独立管理、按优先级扣减
- 原子保障 ：关键扣费操作在数据库层面实现原子性，不依赖应用层锁
- 缓存优先 ：余额查询走 Redis 缓存（5 分钟 TTL），扣费后立即回写缓存
- 渐进降级 ：原子函数 → 手动事务 → 保底费用，层层兜底
- 精确计量 ：区分常规 Token、缓存读取 Token、缓存写入 Token，以及图片/视频/语音的不同计费模型
- 幂等全覆盖 ：从 Webhook 到每日刷新，每个关键操作都有幂等性保障
- 开发友好 ：本地模式旁路、详细的日志、清晰的模块分层

对于正在构建 AI Agent 产品的团队来说，Suna 的计费系统提供了一个极具参考价值的工程范本——它不是一个教科书式的"简化设计"，而是一个经历了真实生产环境锤炼的、工业级的计费解决方案。


---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039013&idx=1&sn=bd64454f9bb51fc8086a030044fa4c8a&chksm=812011b0b65798a6fd6b4fefb0ede3345754a1130f6b06ddeac0e4b1d66a9939552b05d889e6
