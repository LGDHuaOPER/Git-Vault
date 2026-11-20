---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038919&idx=1&sn=f16a0bd6020899ee9c000ad8a5d86f8d&chksm=81201052b6579944450445dd3544193f79e9f9cb950c7bd2098b6bc96de6edef2c2621016f6e"
title: "深入解析开源 AI Agent 平台 Suna 的定时触发系统 — 用 pg_cron 让 AI Agent 按时\"上班\""
account: "ArchSynapse AI"
published_at: "2026-02-26 23:00:00"
saved_at: "2026-11-15 12:31:35"
sync_id: "art_bfc2be2aee7c4d1cb07c6eb47d25403b"
parse_status: "ok"
---

# 深入解析开源 AI Agent 平台 Suna 的定时触发系统 — 用 pg_cron 让 AI Agent 按时"上班"

![图片 1](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_1.gif)

![图片 2](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_2.gif)

![图片 3](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_3.svg)

![图片 4](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_4.gif)

![图片 5](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_5.svg)

![图片 6](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_6.svg)

![图片 7](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_7.svg)

![图片 8](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_8.gif)

![图片 9](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_9.svg)

![图片 10](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_10.svg)

![图片 11](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_11.svg)

![图片 12](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_12.svg)

![图片 13](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_13.svg)

![图片 14](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_14.gif)

![图片 15](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_15.svg)

![图片 16](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_16.svg)

![图片 17](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_17.svg)

![图片 18](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_18.gif)

![图片 19](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_19.svg)

![图片 20](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_20.svg)

![图片 21](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_21.gif)

![图片 22](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_22.svg)

![图片 23](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_23.svg)

![图片 24](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_24.svg)

![图片 25](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_25.gif)

![图片 26](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_26.svg)

![图片 27](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_27.gif)

![图片 28](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_28.gif)

![图片 29](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的定时触发系统%20—%20用%20pg_cron%20让%20AI%20Agent%20按时%20上班/img_29.svg)

# 几处早莺争暖树，谁家新燕啄春泥？

> Suna 是一款开源的 AI Agent 框架，其触发器系统让 Agent 能够自动化运行。本文聚焦**定时触发（Schedule Trigger）**的完整实现——从 Cron 表达式解析、时区转换，到利用 PostgreSQL 原生的 pg_cron 实现数据库级别的任务调度，再到最终驱动 Agent 执行的全链路。

## 一、定时触发解决什么问题？

在没有触发器系统之前，用户必须手动发起一次对话来启动 AI Agent。但很多业务场景需要**周期性自动运行**：

- 每天早上 9 点自动抓取行业新闻并生成摘要
- 每周一生成上周工作报告
- 每 6 小时检查一次竞品价格变化
- 每月 1 号自动归档上月数据

Suna 的定时触发系统就是为这些场景设计的。用户只需配置一个 Cron 表达式和要执行的 Prompt，系统就会按计划自动启动 Agent。

## 二、整体架构

定时触发采用了一个非常精巧的架构—— **以数据库为调度中心**：

```
用户创建定时触发器 (Cron + Prompt)
       │
       ▼
┌─────────────────────────────────────┐
│    ScheduleProvider (Python)        │
│  ┌─ 验证 cron 表达式               │
│  ├─ 验证时区 + UTC 转换            │
│  ├─ 构建 Webhook URL & Payload     │
│  └─ 调用 Supabase RPC             │
└──────────────┬──────────────────────┘
               ▼
┌─────────────────────────────────────┐
│    PostgreSQL (pg_cron + pg_net)    │
│                                     │
│  pg_cron: 按 cron 表达式定时触发    │
│      │                              │
│      ▼                              │
│  pg_net: 发送 HTTP POST            │
│  POST /v1/triggers/{id}/webhook    │
└──────────────┬──────────────────────┘
               ▼
┌─────────────────────────────────────┐
│    FastAPI Webhook 端点             │
│  ┌─ X-Trigger-Secret 验证          │
│  ├─ TriggerService.process_event() │
│  ├─ ScheduleProvider.process()     │
│  └─ ExecutionService.execute()     │
└──────────────┬──────────────────────┘
               ▼
       Agent 开始自动执行任务
```

**为什么选择 pg_cron 而非外部调度服务？**

Suna 早期使用过 QStash 等外部任务队列，后来迁移到了 PostgreSQL 原生的  `pg_cron` 。这个决策有三个好处：

- 减少外部依赖 ：不需要额外的 Redis/RabbitMQ/QStash 服务
- 数据一致性 ：定时任务元数据和触发器配置在同一个数据库中
- 运维简单 ：Supabase 原生支持 pg_cron，无需额外部署

## 三、数据库层：Cron 调度基础设施

### 3.1 核心数据表

触发器配置存储在  `agent_triggers`  表中：

```
CREATE TABLEIFNOTEXISTS agent_triggers (
    trigger_id UUID PRIMARY KEYDEFAULT extensions.uuid_generate_v4(),
    agent_id UUIDNOTNULLREFERENCES agents(agent_id) ONDELETECASCADE,
    trigger_type agent_trigger_type NOTNULL,  -- 'schedule'
    nameVARCHAR(255) NOTNULL,
    description TEXT,
    is_active BOOLEANDEFAULTTRUE,
    config JSONB NOTNULLDEFAULT'{}'::jsonb,
    created_at TIMESTAMPWITHTIME ZONE DEFAULTNOW(),
    updated_at TIMESTAMPWITHTIME ZONE DEFAULTNOW()
);
```

对于定时触发器， `config`  JSONB 字段存储的内容形如：

```
{
  "provider_id": "schedule",
"cron_expression": "0 9 * * 1-5",
"timezone": "Asia/Shanghai",
"agent_prompt": "请抓取今天的行业新闻并生成摘要",
"model": "kortix/basic",
"cron_job_name": "trigger_xxx-xxx-xxx",
"cron_job_id": 42
}
```

### 3.2 pg_cron 调度函数

这是定时触发的核心基础设施，定义在  `20250808120000_supabase_cron.sql`  迁移中：

```
-- 启用两个关键扩展
CREATE EXTENSION IFNOTEXISTS pg_cron;   -- 定时调度
CREATE EXTENSION IFNOTEXISTS pg_net;    -- HTTP 请求

-- 核心 RPC：注册一个定时 HTTP POST 任务
CREATEORREPLACEFUNCTION public.schedule_trigger_http(
    job_name text,
    schedule text,      -- Cron 表达式
    urltext,           -- 回调 Webhook URL
    headers jsonb,      -- 请求头（含认证信息）
    body jsonb,         -- 请求体（含 trigger_id, agent_prompt 等）
    timeout_ms integerDEFAULT8000
) RETURNSbigint
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
DECLARE
    job_id bigint;
    sql_text text;
    headers_fixed jsonb;
    body_fixed jsonb;
BEGIN
    -- 幂等设计：先取消已有的同名任务
    PERFORM cron.unschedule(j.jobid)
    FROM cron.job j
    WHERE j.jobname = job_name;

    -- 规范化 headers/body（兼容 JSON 字符串和对象两种传入方式）
    headers_fixed := COALESCE(
        CASE
            WHEN jsonb_typeof(headers) = 'object' THEN headers
            WHEN jsonb_typeof(headers) = 'string' THEN (
                replace(replace(trim(both'"'from headers::text), '\"', '"'), '\\', '\')
            )::jsonb
            ELSE'{}'::jsonb
        END,
        '{}'::jsonb
    );

    -- 构建 pg_cron 要执行的 SQL：用 pg_net 发 HTTP POST
    sql_text := format(
        $sql$select net.http_post(
            url := %L,
            headers := %L::jsonb,
            body := %L::jsonb,
            timeout_milliseconds := %s
        );$sql$,
        url, headers_fixed::text, body_fixed::text, timeout_ms
    );

    -- 注册 Cron 任务
    job_id := cron.schedule(job_name, schedule, sql_text);
    RETURN job_id;
END;
$$;

-- 辅助函数：取消定时任务
CREATEORREPLACEFUNCTION public.unschedule_job_by_name(job_name text)
RETURNSvoid
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
BEGIN
    PERFORM cron.unschedule(j.jobid)
    FROM cron.job j
    WHERE j.jobname = job_name;
END;
$$;
```

**设计亮点**：

-  `schedule_trigger_http()`  是 幂等的 ——先取消同名任务再注册新的，保证重复调用不会创建重复任务
- 对  `headers`  和  `body`  做了智能的 JSON 格式规范化，兼容了各种传参方式
- 使用  `SECURITY DEFINER`  以定义者权限运行，确保 pg_cron 操作的安全性

## 四、后端 Provider 实现

Suna 的触发器系统采用 **Provider 模式**，每种触发器类型由一个 Provider 实现。定时触发对应的是  `ScheduleProvider` 。

### 4.1 Provider 抽象接口

```
class TriggerProvider(ABC):
    """所有触发器 Provider 的抽象基类"""

    @abstractmethod
    asyncdef validate_config(self, config: Dict) -> Dict:
        """验证触发器配置"""

    @abstractmethod
    asyncdef setup_trigger(self, trigger: Trigger) -> bool:
        """设置外部资源（如注册 Cron 任务）"""

    @abstractmethod
    asyncdef teardown_trigger(self, trigger: Trigger) -> bool:
        """清理外部资源"""

    @abstractmethod
    asyncdef process_event(self, trigger: Trigger, event: TriggerEvent) -> TriggerResult:
        """处理触发事件，决定是否执行 Agent"""
```

### 4.2 配置验证 — 五道安全关卡

```
class ScheduleProvider(TriggerProvider):
    def __init__(self):
        super().__init__("schedule", TriggerType.SCHEDULE)
        self._db = DBConnection()

    asyncdef validate_config(self, config: Dict[str, Any]) -> Dict[str, Any]:
        # 关卡 1：cron 表达式必填
        if'cron_expression'notin config:
            raise ValueError("cron_expression is required")

        # 关卡 2：agent_prompt 必填且非空（否则 Agent 不知道做什么）
        agent_prompt = config.get('agent_prompt')
        ifnot agent_prompt ornot str(agent_prompt).strip():
            raise ValueError("agent_prompt is required for agent execution")

        # 关卡 3：时区验证
        user_timezone = config.get('timezone', 'UTC')
        if user_timezone != 'UTC':
            try:
                pytz.timezone(user_timezone)
            except pytz.UnknownTimeZoneError:
                raise ValueError(f"Invalid timezone: {user_timezone}")

        # 关卡 4：Cron 表达式语法验证
        try:
            croniter.croniter(config['cron_expression'])
        except Exception as e:
            raise ValueError(f"Invalid cron expression: {str(e)}")

        # 关卡 5：频率限制 — 最少 1 小时一次（防止资源滥用）
        if app_config.ENV_MODE != EnvMode.STAGING:
            cron_parts = config['cron_expression'].split()
            if len(cron_parts) == 5:
                minute, hour, day, month, weekday = cron_parts

                # 类似 "*/5 * * * *"（每5分钟）会被拒绝
                if hour == '*'and (minute == '*'or minute.startswith('*/')):
                    raise ValueError(
                        "Schedules more frequent than once per hour are not allowed."
                    )

                # 类似 "*/30 * * * *"（每30分钟）也会被拒绝
                if minute.startswith('*/'):
                    interval = int(minute[2:])
                    if interval < 60:
                        raise ValueError(
                            "Minimum interval is 1 hour."
                        )

        return config
```

### 4.3 时区转换 — 将用户的 Cron 翻译成 UTC

这是  `ScheduleProvider`  中最精细的一段逻辑。用户设置的 Cron 是基于本地时区的（如北京时间早上 9 点），但 pg_cron 运行在 UTC 时区，所以必须做转换。

```
def _convert_cron_to_utc(self, cron_expression: str, user_timezone: str) -> str:
    parts = cron_expression.split()
    if len(parts) != 5:
        return cron_expression

    minute, hour, day, month, weekday = parts

    # 通配符和步进值无法静态转换，直接返回原表达式
    # 例如 "*/30 * * * *" 在任何时区都是一样的效果
    if'*'in minute or'*'in hour or'/'in minute or'/'in hour:
        return cron_expression

    user_tz = pytz.timezone(user_timezone)
    now_in_user_tz = datetime.now(user_tz)
    reference_date = now_in_user_tz.date()  # 用今天作为 DST 参考

    # 解析小时 — 支持单值、逗号分隔、范围
    if','in hour:
        hours = [int(h.strip()) for h in hour.split(',')]
    elif'-'in hour:
        start, end = hour.split('-')
        hours = list(range(int(start), int(end) + 1))
    else:
        hours = [int(hour)]

    # 逐个时间点转换
    utc_hours = set()
    utc_minutes = set()
    day_offset = 0

    for h in hours:
        for m in [int(minute)]:
            # 在用户时区构造时间
            user_time = user_tz.localize(
                datetime.combine(reference_date,
                                 datetime.min.time().replace(hour=h, minute=m))
            )
            # 转换到 UTC
            utc_time = user_time.astimezone(timezone.utc)

            utc_hours.add(utc_time.hour)
            utc_minutes.add(utc_time.minute)

            # 检测是否跨日
            if utc_time.date() != user_time.date():
                day_offset = 1if utc_time.date() > user_time.date() else-1

    # 如果跨日，调整 day-of-week
    converted_weekday = weekday
    if day_offset != 0and weekday.isdigit():
        converted_weekday = str((int(weekday) + day_offset) % 7)

    utc_hour_str = ','.join(str(h) for h in sorted(utc_hours))
    utc_minute_str = ','.join(str(m) for m in sorted(utc_minutes))

    converted = f"{utc_minute_str} {utc_hour_str} {day} {month} {converted_weekday}"
    return converted
```

**转换示例**：

| 用户设置 | 时区 | 转换后 (UTC) | 说明 |
| --- | --- | --- | --- |
|  `0 9 * * 1-5`  | Asia/Shanghai (UTC+8) |  `0 1 * * 1-5`  | 北京时间 9:00 → UTC 1:00 |
|  `0 9,17 * * *`  | America/New_York (UTC-5) |  `0 14,22 * * *`  | 纽约 9:00/17:00 → UTC 14:00/22:00 |
|  `30 0 * * 1`  | Asia/Tokyo (UTC+9) |  `30 15 * * 0`  | 东京周一 0:30 → UTC 周日 15:30（跨日！） |

注意第三个例子：东京时间的周一 0:30 转换到 UTC 后变成了**周日** 15:30，day-of-week 从  `1`  (Monday) 变成了  `0`  (Sunday)。这就是跨日检测和 weekday 调整的意义。

### 4.4 注册 Cron 任务

```
async def setup_trigger(self, trigger: Trigger) -> bool:
    try:
        # 1. 构建回调 URL
        base_url = app_config.WEBHOOK_BASE_URL or'http://localhost:8000'
        webhook_url = f"{base_url}/v1/triggers/{trigger.trigger_id}/webhook"

        # 2. 时区转换
        cron_expression = trigger.config['cron_expression']
        user_timezone = trigger.config.get('timezone', 'UTC')
        if user_timezone != 'UTC':
            cron_expression = self._convert_cron_to_utc(cron_expression, user_timezone)

        # 3. 构建 pg_cron 回调时发送的 payload
        payload = {
            "trigger_id": trigger.trigger_id,
            "agent_id": trigger.agent_id,
            "agent_prompt": trigger.config.get('agent_prompt'),
            "timestamp": datetime.now(timezone.utc).isoformat()
        }

        # 4. 构建 HTTP 请求头（含安全认证）
        headers = {
            "Content-Type": "application/json",
            "X-Trigger-Source": "schedule"
        }
        secret = os.getenv("TRIGGER_WEBHOOK_SECRET")
        if secret:
            headers["X-Trigger-Secret"] = secret

        # 5. 通过 Supabase RPC 注册 pg_cron 任务
        job_name = f"trigger_{trigger.trigger_id}"
        client = await self._db.client
        result = await client.rpc(
            "schedule_trigger_http",
            {
                "job_name": job_name,
                "schedule": cron_expression,
                "url": webhook_url,
                "headers": headers,
                "body": payload,
                "timeout_ms": 8000,
            },
        ).execute()

        # 6. 记录任务信息到触发器配置
        trigger.config['cron_job_name'] = job_name
        trigger.config['cron_job_id'] = result.data
        returnTrue

    except Exception as e:
        logger.error(f"Failed to setup schedule: {e}")
        returnFalse
```

### 4.5 停用与清理

```
async def teardown_trigger(self, trigger: Trigger) -> bool:
    """从 pg_cron 中取消定时任务"""
    try:
        job_name = trigger.config.get('cron_job_name') orf"trigger_{trigger.trigger_id}"
        client = await self._db.client

        await client.rpc(
            "unschedule_job_by_name",
            {"job_name": job_name},
        ).execute()

        returnTrue
    except Exception as e:
        logger.error(f"Failed to teardown schedule: {e}")
        returnFalse
```

## 五、事件处理链路

当 pg_cron 按时触发并发送 HTTP POST 请求后，请求到达 FastAPI 的 Webhook 端点。

### 5.1 Webhook 端点接收

```
@router.post("/{trigger_id}/webhook")
asyncdef trigger_webhook(trigger_id: str, request: Request):
    """处理 pg_cron 发送的定时回调"""

    # 1. 安全验证 — 确认请求来源
    secret = os.getenv("TRIGGER_WEBHOOK_SECRET")
    incoming_secret = request.headers.get("x-trigger-secret", "")
    ifnot hmac.compare_digest(incoming_secret, secret):
        raise HTTPException(status_code=401, detail="Unauthorized")

    # 2. 解析 payload
    raw_data = await request.json()

    # 3. 处理触发事件
    trigger_service = get_trigger_service(db)
    result = await trigger_service.process_trigger_event(trigger_id, raw_data)

    # 4. 执行 Agent
    if result.should_execute_agent:
        trigger = await trigger_service.get_trigger(trigger_id)
        event = TriggerEvent(
            trigger_id=trigger_id,
            agent_id=trigger.agent_id,
            trigger_type=trigger.trigger_type,
            raw_data=raw_data
        )

        execution_service = get_execution_service(db)
        execution_result = await execution_service.execute_trigger_result(
            agent_id=trigger.agent_id,
            trigger_result=result,
            trigger_event=event
        )

        return {"success": True, "execution": execution_result}
```

### 5.2 ScheduleProvider 事件处理

```
async def process_event(self, trigger: Trigger, event: TriggerEvent) -> TriggerResult:
    raw_data = event.raw_data

    execution_variables = {
        'scheduled_time': raw_data.get('timestamp'),
        'trigger_id': event.trigger_id,
        'agent_id': event.agent_id
    }

    # 优先从 webhook payload 获取 prompt，回退到触发器配置
    # 这处理了遗留触发器中 payload 可能没有 agent_prompt 的情况
    agent_prompt = raw_data.get('agent_prompt')
    ifnot agent_prompt ornot str(agent_prompt).strip():
        agent_prompt = trigger.config.get('agent_prompt')

    ifnot agent_prompt:
        raise ValueError("agent_prompt is required")

    model = trigger.config.get('model')

    return TriggerResult(
        success=True,
        should_execute_agent=True,
        agent_prompt=agent_prompt,
        execution_variables=execution_variables,
        model=model
    )
```

### 5.3 ExecutionService — 启动 Agent

```
class ExecutionService:
    asyncdef execute_trigger_result(self, agent_id, trigger_result, trigger_event):
        # 1. 全局开关检查
        ifnot config.ACTIVATE_MCPS_TRIG:
            return {"success": False, "error": "Trigger functionality disabled"}

        # 2. 获取账户信息
        client = await self._db.client
        agent_result = await client.table('agents') \
            .select('account_id').eq('agent_id', agent_id).single().execute()
        account_id = agent_result.data['account_id']

        # 3. 限额检查（项目数、线程数）
        if config.ENV_MODE != EnvMode.LOCAL:
            project_limit = await check_project_count_limit(account_id)
            ifnot project_limit['can_create']:
                return {"success": False, "error": "Project limit reached"}

            thread_limit = await check_thread_limit(account_id)
            ifnot thread_limit['can_create']:
                return {"success": False, "error": "Thread limit reached"}

        # 4. 渲染 Prompt 模板（替换 {{variable}} 变量）
        rendered_prompt = self._render_prompt(
            trigger_result.agent_prompt,
            trigger_result.execution_variables,
            trigger_event
        )

        # 5. 调用核心 Agent 启动接口
        from core.agents.api import start_agent_run
        result = await start_agent_run(
            account_id=account_id,
            prompt=rendered_prompt,
            agent_id=agent_id,
            model_name=trigger_result.model,
            metadata={
                "trigger_execution": True,
                "trigger_id": trigger_event.trigger_id,
            },
            skip_limits_check=True
        )

        return {"success": True, "thread_id": result.get("thread_id")}
```

## 六、TriggerService 的协调逻辑

 `TriggerService`  是整个触发器系统的"大管家"，负责协调 Provider 与数据库的交互。

### 6.1 创建流程

```
class TriggerService:
    asyncdef create_trigger(self, agent_id, provider_id, name, config, description=None):
        trigger_id = str(uuid.uuid4())

        # 委托 Provider 验证配置
        provider_service = get_provider_service(self._db)
        validated_config = await provider_service.validate_trigger_config(provider_id, config)
        trigger_type = await provider_service.get_provider_trigger_type(provider_id)

        trigger = Trigger(trigger_id=trigger_id, agent_id=agent_id, ...)

        # 先让 Provider 设置外部资源（注册 Cron 任务）
        setup_success = await provider_service.setup_trigger(trigger)
        ifnot setup_success:
            raise ValueError("Failed to setup trigger")

        # 再持久化到数据库
        await self._save_trigger(trigger)
        return trigger
```

### 6.2 更新流程 — 智能协调

```
    async def update_trigger(self, trigger_id, config=None, is_active=None, ...):
        trigger = await self.get_trigger(trigger_id)
        previous_is_active = trigger.is_active

        # 先更新数据库（确保 Provider 看到的是最新状态）
        await self._update_trigger(trigger)

        config_changed = config isnotNone
        activation_toggled = (is_active isnotNone) and (previous_is_active != trigger.is_active)

        if config_changed:
            # 配置变了 → 完全重建：先拆除旧 Cron 任务，再创建新的
            await provider_service.teardown_trigger(trigger)
            if trigger.is_active:
                await provider_service.setup_trigger(trigger)
        elif activation_toggled:
            # 只是开关切换
            if trigger.is_active:
                await provider_service.setup_trigger(trigger)   # 重新注册 Cron
            else:
                await provider_service.teardown_trigger(trigger) # 取消 Cron
```

**关键设计决策**：**先更新数据库，再操作外部资源**。这样即使 pg_cron 操作失败，数据库中的状态依然是正确的，下次重试时可以正确恢复。

## 七、辅助工具：可视化与预测

### 7.1 计算下次执行时间

```
def get_next_run_time(cron_expression: str, user_timezone: str) -> Optional[datetime]:
    """根据 cron 表达式和用户时区计算下次运行的 UTC 时间"""
    tz = pytz.timezone(user_timezone)
    now_local = datetime.now(tz)

    cron = croniter.croniter(cron_expression, now_local)
    next_run_local = cron.get_next(datetime)
    next_run_utc = next_run_local.astimezone(timezone.utc)

    return next_run_utc
```

### 7.2 Cron 可读化

```
def get_human_readable_schedule(cron_expression: str, user_timezone: str) -> str:
    # 预定义的常用模式
    patterns = {
        '0 * * * *': 'Every hour',
        '0 */2 * * *': 'Every 2 hours',
        '0 0 * * *': 'Daily at midnight',
        '0 9 * * *': 'Daily at 9:00 AM',
        '0 9 * * 1-5': 'Weekdays at 9:00 AM',
        '0 9 1 * *': 'Monthly on the 1st at 9:00 AM',
        '0 9,17 * * *': 'Daily at 9:00 AM and 5:00 PM',
        '0 10 * * 0,6': 'Weekends at 10:00 AM',
    }

    if cron_expression in patterns:
        description = patterns[cron_expression]
        if user_timezone != 'UTC':
            description += f" ({user_timezone})"
        return description

    # 通用解析回退
    parts = cron_expression.split()
    minute, hour, day, month, weekday = parts
    if minute.isdigit() and hour.isdigit() and day == '*'and month == '*':
        if weekday == '*':
            returnf"Daily at {hour.zfill(2)}:{minute.zfill(2)}"
        elif weekday == '1-5':
            returnf"Weekdays at {hour.zfill(2)}:{minute.zfill(2)}"

    returnf"Custom schedule: {cron_expression}"
```

### 7.3 "即将执行" API

前端可以调用此接口展示 Agent 接下来何时运行：

```
@router.get("/agents/{agent_id}/upcoming-runs")
asyncdef get_agent_upcoming_runs(agent_id: str, limit: int = 10, ...):
    triggers = await trigger_service.get_agent_triggers(agent_id)

    # 只过滤活跃的定时触发器
    schedule_triggers = [
        t for t in triggers
        if t.is_active and t.trigger_type == TriggerType.SCHEDULE
    ]

    upcoming_runs = [ ]

    for trigger in schedule_triggers:
        cron_expression = trigger.config.get('cron_expression')
        user_timezone = trigger.config.get('timezone', 'UTC')

        next_run = get_next_run_time(cron_expression, user_timezone)
        human_readable = get_human_readable_schedule(cron_expression, user_timezone)

        upcoming_runs.append(UpcomingRun(
            trigger_id=trigger.trigger_id,
            trigger_name=trigger.name,
            next_run_time=next_run.isoformat(),
            human_readable=human_readable,
            ...
        ))

    # 按时间排序
    upcoming_runs.sort(key=lambda x: x.next_run_time)
    return UpcomingRunsResponse(upcoming_runs=upcoming_runs[:limit])
```

## 八、Agent Builder 中的定时触发工具

Agent 自身也可以通过工具调用创建定时触发器：

```
@tool_metadata(
    display_name="Triggers & Automation",
    icon="Zap",
)
class TriggerTool(AgentBuilderBaseTool):

    asyncdef create_scheduled_trigger(self, name, cron_expression,
                                        agent_prompt, model=None):
        # 提取 {{variable}} 模板变量
        variables = self._extract_variables(agent_prompt)

        trigger_config = {
            "cron_expression": cron_expression,
            "provider_id": "schedule",
            "agent_prompt": agent_prompt,
            "model": model or"kortix/basic"
        }

        if variables:
            trigger_config["trigger_variables"] = variables

        trigger = await trigger_svc.create_trigger(
            agent_id=self.agent_id,
            provider_id="schedule",
            name=name,
            config=trigger_config,
        )

        # 同步到 Agent 版本配置
        await self._sync_triggers_to_version_config()
```

模板变量功能支持在 Prompt 中使用  `{{company_name}}`  这样的占位符。当 Agent 被发布为模板后，其他用户安装时可以填入自己的值。

## 九、安全设计

定时触发系统的安全防护是多层的：

| 层级 | 措施 | 说明 |
| --- | --- | --- |
| ** 配置层 ** | 频率限制 | 最低 1 小时间隔，防止资源滥用 |
| ** 配置层 ** | Cron 合法性验证 | 使用 croniter 库确保表达式有效 |
| ** 传输层 ** | X-Trigger-Secret | pg_cron 回调时携带共享密钥 |
| ** 传输层 ** | hmac.compare_digest() | 时间安全的字符串比较，防计时攻击 |
| ** 数据层 ** | 行级安全 (RLS) | 用户只能操作自己 Agent 的触发器 |
| ** 业务层 ** | 限额控制 | 按套餐限制触发器数量 |
| ** 业务层 ** | 全局开关 |  `ACTIVATE_MCPS_TRIG`  可一键禁用 |

## 十、设计亮点总结

### 10.1 数据库即调度器

这是最大的架构亮点。通过  `pg_cron`  +  `pg_net` ，定时调度完全在数据库内完成：

```
传统方案：App → 消息队列 → Worker → App
Suna 方案：PostgreSQL (pg_cron → pg_net → App)
```

少了一整个组件，运维复杂度大大降低。

### 10.2 完备的时区处理

用户只需指定自己的时区和本地时间的 Cron，系统自动处理 UTC 转换、跨日边界、DST 偏移等棘手问题。

### 10.3 先数据库后外部资源

所有变更操作都遵循"先更新数据库，再操作 pg_cron"的顺序。即使 pg_cron 操作失败，系统状态也不会不一致。

### 10.4 幂等的任务管理

 `schedule_trigger_http()`  函数先取消再创建， `teardown_trigger()`  也是安全的——取消一个不存在的任务不会报错。这种幂等设计让系统在异常恢复时非常健壮。


---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038919&idx=1&sn=f16a0bd6020899ee9c000ad8a5d86f8d&chksm=81201052b6579944450445dd3544193f79e9f9cb950c7bd2098b6bc96de6edef2c2621016f6e
