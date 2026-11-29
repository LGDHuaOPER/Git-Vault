---
source_url: "https://mp.weixin.qq.com/s?__biz=Mzk5MDYxNDYzNw%3D%3D&mid=2247486693&idx=1&sn=d02c4f8a281962c3676a6cb98a3c1725&chksm=c5e549e7f292c0f1d6f19aaad7a2b99807c9e22c51b907949108f7295c4f0e9db4f5a97c8210"
title: "上篇 | OpenTelemetry ：可观测性的统一标准，Tracer，Meter，Logger，SDK埋点"
account: "码上智篮"
published_at: "2026-11-24 11:25:28"
saved_at: "2026-11-29 12:24:58"
sync_id: "art_8d00e9ac93574f0c9ebf6d9c829f5e7a"
parse_status: "ok"
---

# 上篇 | OpenTelemetry ：可观测性的统一标准，Tracer，Meter，Logger，SDK埋点

> **摘要**：小 A 所在团队同时用着 Prometheus（Metrics）、ELK（Logs）、Jaeger（Traces）三套系统，每套都有自己的 SDK 和后端。每次新服务上线要装三套 SDK、配三套 endpoint、对接三套后端，研发抱怨"埋点代码比业务代码还多"。更糟的是团队想从 Jaeger 换成 Datadog，发现所有埋点代码都要重写——典型的 Vendor Lock-in。后来团队引入 OpenTelemetry：一套 SDK、一套 Collector、对接任意后端，换后端只改 Collector 配置。
> **标签**：opentelemetry、otel、observability、tracing、metrics、logs、otlp、collector、w3c-tracecontext
> 注：此为上文

- 一、从一个多后端运维故事开始
- 二、OpenTelemetry 是什么？CNCF 可观测性统一标准
- 2.1 定义
- 2.2 具体点
- 2.3 历史背景：OpenTracing + OpenCensus 合并
- 2.4 为什么不是 SkyWalking / Jaeger / Zipkin
- 2.5 设计哲学：标准 > 实现
- 2.6 生活类比：电源插座标准

- 三、为什么需要 OTel：Vendor Lock-in 痛点
- 3.1 痛点一：Vendor Lock-in
- 3.2 痛点二：三支柱割裂
- 3.3 痛点三：跨语言不一致
- 3.4 OTel 的解决方案

- 四、OTel 规范：API / SDK / Semantic Conventions
- 4.1 规范的三大组成
- 4.2 API 规范
- 4.3 SDK 规范
- 4.4 Semantic Conventions

- 五、核心概念：Trace / Span / Baggage / Context Propagation
- 5.1 Trace 与 Span
- 5.2 Span Kind
- 5.3 Baggage：跨进程键值对
- 5.4 Context Propagation
- 5.5 与 SkyWalking 模型对比

- 六、SDK 三件套：Tracer / Meter / Logger
- 6.1 Tracer：链路追踪
- 6.2 Meter：指标
- 6.3 Logger：日志
- 6.4 三件套协同

- 七、Context 传播：W3C TraceContext / Baggage
- 7.1 W3C TraceContext 标准
- 7.2 Propagator 注入与提取
- 7.3 多种 Propagator
- 7.4 跨进程传播场景

- 八、Java Agent 自动埋点：无侵入接入
- 8.1 Java Agent 是什么
- 8.2 支持的框架（部分）
- 8.3 配置方式
- 8.4 Agent vs SDK 选择

- 九、SDK 手动埋点：Tracer 创建 Span
- 9.1 ops-demo 实战代码
- 9.2 关键组件说明
- 9.3 业务代码使用 Tracer
- 9.4 日志关联 traceId

OpenTelemetry 是什么？它和 SkyWalking、Jaeger 是替代关系还是互补关系？API、SDK、Semantic Conventions 三件套分别是什么？Tracer、Meter、Logger 三件套怎么用？

Collector 的 receivers/processors/exporters 三段式管道怎么工作？Context 怎么跨进程传播？

本文从可观测性 Vendor Lock-in 痛点出发，逐步拆解 OTel 规范、核心概念、SDK 三件套、Collector 架构、各后端对接，再到 ops-demo 实战配置，看清楚这套 CNCF 第二大毕业项目的标准设计。

## 一、从一个多后端运维故事开始

小 A 所在团队的监控栈是这样的：

![](附件资源/上篇%20OpenTelemetry%20：可观测性的统一标准，Tracer，Meter，Logger，SDK埋点/img_1.png)

痛点很明显：

- 1. 三套 SDK 共存 ：每个应用要同时引入 Prometheus Client、Logback ELK Appender、Jaeger Client，依赖冲突频发
- 2. 三套后端运维 ：Prometheus、ES、Jaeger 三个集群，每个都要扩容、备份、监控
- 3. traceId 不统一 ：Jaeger 用 Jaeger Header，ELK 自己造了一套 traceId，Prometheus 根本没 traceId 概念
- 4. Vendor Lock-in ：团队想把 Jaeger 换成 Datadog（功能更强），发现所有  `import io.jaegertracing.*`  都要重写，工作量 = 重写所有埋点
- 5. 新人上手难 ：每个新研发要学三套 SDK 的 API，三套后端的查询语言（PromQL / KQL / Jaeger Query）

引入 OpenTelemetry 后：

![](附件资源/上篇%20OpenTelemetry%20：可观测性的统一标准，Tracer，Meter，Logger，SDK埋点/img_2.png)

收益：

- 一套 SDK ：OTel SDK 同时输出 Traces + Metrics + Logs
- 一套 Collector ：OTel Collector 统一采集，下游后端可插拔
- traceId 统一 ：三支柱共享同一个 traceId，真正打通
- 零迁移成本 ：换后端只改 Collector 配置，应用代码一行不改
- 新人一套 API ：学一套 OTel API 就够

**OpenTelemetry 的本质**：CNCF 主导的可观测性**标准**（不是产品），统一了 Traces + Metrics + Logs 的数据模型、API、SDK、传输协议，让"采集 - 处理 - 后端"彻底解耦。

## 二、OpenTelemetry 是什么？CNCF 可观测性统一标准

### 2.1 定义

> **OpenTelemetry**（简称 OTel）：CNCF（Cloud Native Computing Foundation）托管的可观测性标准项目，由 OpenTracing 和 OpenCensus 两个项目于 2019 年合并而来。它提供一套厂商中立的可观测性规范，包含 API、SDK、Semantic Conventions、OTLP 协议，覆盖 Traces、Metrics、Logs 三大支柱。OTel 本身不提供后端存储和 UI，而是与 Jaeger、Prometheus、Loki、Elasticsearch、Datadog、观察云等后端无缝对接。OTel 是 CNCF 仅次于 Kubernetes 的第二大活跃项目。

### 2.2 具体点

OpenTelemetry 是一套"可观测性的 USB 标准"：

- USB 标准定义接口 ：设备厂商按 USB 标准生产，电脑按 USB 标准接收，谁都不用关心对方
- OTel 标准定义数据格式 ：应用按 OTel API 埋点，后端按 OTel 协议接收，换后端就像换 USB 设备一样简单

具体来说：

- API ：定义怎么创建 Span、怎么记录 Metric、怎么打日志
- SDK ：API 的实现，负责采样、批处理、导出
- OTLP 协议 ：数据传输格式（gRPC / HTTP）
- Semantic Conventions ：约定  `http.method`  、  `db.system`  等属性名，保证跨厂商语义统一
- Collector ：数据中转站，接收 → 处理 → 导出

### 2.3 历史背景：OpenTracing + OpenCensus 合并

![](附件资源/上篇%20OpenTelemetry%20：可观测性的统一标准，Tracer，Meter，Logger，SDK埋点/img_3.png)

- OpenTracing ：CNCF 项目，只做 Traces API 标准，无 SDK 实现
- OpenCensus ：Google 项目，Traces + Metrics，有 SDK 但 API 不开放
- 合并原因 ：两套标准分裂社区，厂商难以兼容，CNCF 介入促成合并

### 2.4 为什么不是 SkyWalking / Jaeger / Zipkin

| 维度 | SkyWalking / Jaeger / Zipkin | OpenTelemetry |
| --- | --- | --- |
| 定位 | APM 产品（含后端 + UI） | 可观测性标准（不含后端） |
| 厂商绑定 | 各自协议、各自后端 | 厂商中立 |
| 三支柱 | 多数只做 Traces | Traces + Metrics + Logs 统一 |
| 换后端 | 重写埋点代码 | 改 Collector 配置 |
| 标准化 | 各自定义 | CNCF 标准 |

**核心区别**：SkyWalking / Jaeger / Zipkin 是"产品"，OTel 是"标准"。OTel 不替代它们，而是让它们成为 OTel 的"后端"——SkyWalking 9.x 已支持 OTLP 接收，Jaeger 1.35+ 原生支持 OTLP。

### 2.5 设计哲学：标准 > 实现

OTel 的核心理念：

- 1. API 与 SDK 分离 ：应用只依赖 API（接口），SDK（实现）可替换
- 2. No-op 默认 ：没有 SDK 时 API 调用是空操作，零开销
- 3. 配置驱动 ：换后端、调采样率都通过环境变量 / 配置文件，不改代码
- 4. 三支柱统一 ：Traces + Metrics + Logs 共享 Resource、Context、Baggage

### 2.6 生活类比：电源插座标准

把 OTel 类比成电源插座标准：

- 没有标准 ：每个电器厂商自带插头规格，去不同国家要带不同转换器
- OTel 标准 ：定义统一的插头形状（API）+ 电压协议（OTLP），电器厂商按标准生产，插座厂商按标准制造
- 后端厂商 ：相当于插座制造商（公牛、突破……），按标准生产就能用

换插座厂商（后端）不影响电器（应用），这就是 OTel 的价值。

## 三、为什么需要 OTel：Vendor Lock-in 痛点

### 3.1 痛点一：Vendor Lock-in

没有 OTel 之前，每个 APM 厂商有自己的 SDK：

| 厂商 | SDK |
| --- | --- |
| Datadog | dd-trace-java |
| New Relic | newrelic-api |
| Dynatrace | dynatrace-oneagent |
| 阿里云 ARMS | arms-sdk |
| SkyWalking | apm-toolkit |

应用一旦用了某厂商 SDK，迁移到另一厂商需要重写所有埋点代码。这个工作量在小团队是 1-2 周，在大型团队是 3-6 个月。

### 3.2 痛点二：三支柱割裂

Traces、Metrics、Logs 三套系统各自为政：

| 支柱 | SDK | 后端 | traceId |
| --- | --- | --- | --- |
| Traces | Jaeger Client | Jaeger | 有 |
| Metrics | Prometheus Client | Prometheus | 无 |
| Logs | Logback + Logstash | Elasticsearch | 自己造 |

后果：

- traceId 不统一 ：日志里的 traceId 和 Jaeger 里的可能不一致
- 关联困难 ：从 Prometheus 告警跳到 Jaeger 看链路，再跳到 ES 看日志，手动拼接
- 重复埋点 ：同一个请求要打 Trace、记 Metric、写 Log，三套 API 三套代码

### 3.3 痛点三：跨语言不一致

微服务架构里 Java、Go、Python、Node.js 共存：

- Java 用 Jaeger Client
- Go 用 OpenTracing Go
- Python 用 OpenCensus Python

每个语言的 API 风格、特性、成熟度都不一样，跨语言 traceId 透传要做适配。

### 3.4 OTel 的解决方案

![](附件资源/上篇%20OpenTelemetry%20：可观测性的统一标准，Tracer，Meter，Logger，SDK埋点/img_4.png)

- 统一 API + SDK ：换后端只换 SDK 配置，应用代码不变 → 解决 Vendor Lock-in
- 统一 OTLP 协议 ：三支柱共享传输协议 → 解决三支柱割裂
- 统一 Semantic Conventions ：  `http.method`  、  `db.system`  等属性名跨厂商一致 → 解决语义割裂
- 多语言 SDK 一致 ：Java、Go、Python、Node.js API 风格统一 → 解决跨语言不一致

## 四、OTel 规范：API / SDK / Semantic Conventions

### 4.1 规范的三大组成

OTel 规范（Specification）定义了"标准"的细节，分三大块：

![](附件资源/上篇%20OpenTelemetry%20：可观测性的统一标准，Tracer，Meter，Logger，SDK埋点/img_5.png)

### 4.2 API 规范

API 是"接口"，应用代码只依赖 API。API 必须**无实现**——没有 SDK 时调用 API 是空操作（No-op）。

```
// 应用代码只依赖 API
import io.opentelemetry.api.trace.Tracer;

public class OrderService {
    private final Tracer tracer;

    public OrderService(Tracer tracer) {
        this.tracer = tracer;
    }

    public Order create(OrderRequest req) {
        // 创建 Span（API 调用，没有 SDK 时是 No-op）
        Span span = tracer.spanBuilder("OrderService.create").startSpan();
        try (Scope scope = span.makeCurrent()) {
            // 业务逻辑
            return doCreate(req);
        } catch (Exception e) {
            span.recordException(e);
            span.setStatus(StatusCode.ERROR);
            throw e;
        } finally {
            span.end();
        }
    }
}
```

API 分类：

| API | 作用 |
| --- | --- |
| Tracer | 创建 Span（链路） |
| Meter | 创建 Instrument（指标） |
| Logger | 记录 LogRecord（日志） |
| Context | 跨进程传播上下文 |
| Propagators | 注入/提取 Context（如 W3C TraceContext） |

### 4.3 SDK 规范

SDK 是 API 的实现，负责"采样 - 处理 - 导出"三段流水线：

![](附件资源/上篇%20OpenTelemetry%20：可观测性的统一标准，Tracer，Meter，Logger，SDK埋点/img_6.png)

SDK 三大组件：

| 组件 | 作用 | 例子 |
| --- | --- | --- |
| Sampler | 决定是否采样（不采样的 Span 不上报） | AlwaysOn / TraceIDRatio / ParentBased |
| Processor | 处理 Span（批量、增强、过滤） | BatchSpanProcessor / SimpleSpanProcessor |
| Exporter | 导出到后端 | OTLP / Jaeger / Prometheus / Logging |

### 4.4 Semantic Conventions

Semantic Conventions 约定"属性名"的标准命名，保证跨厂商语义统一。例如 HTTP 请求的标准属性：

| 属性 | 说明 |
| --- | --- |
|  `http.method`  | HTTP 方法（GET/POST） |
|  `http.url`  | 完整 URL |
|  `http.route`  | 路由模板（  `/users/:id`  ） |
|  `http.status_code`  | HTTP 状态码 |
|  `http.request_content_length`  | 请求体大小 |
|  `http.response_content_length`  | 响应体大小 |

数据库的标准属性：

| 属性 | 说明 |
| --- | --- |
|  `db.system`  | 数据库类型（mysql/postgresql/redis） |
|  `db.connection_string`  | 连接串 |
|  `db.user`  | 数据库用户 |
|  `db.name`  | 数据库名 |
|  `db.statement`  | SQL 语句 |
|  `db.operation`  | 操作（SELECT/INSERT） |

**为什么不约定就乱**：厂商 A 用  `http.method` ，厂商 B 用  `httpMethod` ，厂商 C 用  `method` ——跨厂商查询要适配。OTel 约定后，所有厂商统一用  `http.method` 。

## 五、核心概念：Trace / Span / Baggage / Context Propagation

### 5.1 Trace 与 Span

**Trace**：一次完整请求的调用链，由唯一  `traceId`  标识。

**Span**：一个操作单元，包含：

| 字段 | 说明 |
| --- | --- |
|  `traceId`  | 所属 Trace 的 ID |
|  `spanId`  | 本 Span 的 ID |
|  `parentSpanId`  | 父 Span ID（根 Span 为空） |
|  `name`  | 操作名（如  `GET /order`  ） |
|  `kind`  | Span 类型（SERVER / CLIENT / INTERNAL / PRODUCER / CONSUMER） |
|  `startTime / endTime`  | 开始/结束时间 |
|  `attributes`  | 键值对（如  `http.method=POST`  ） |
|  `events`  | 事件列表（带时间戳） |
|  `status`  | 状态（OK / ERROR / UNSET） |
|  `links`  | 关联其他 Span（多父场景） |
|  `resource`  | 资源属性（service.name 等） |

### 5.2 Span Kind

| Kind | 说明 | 例子 |
| --- | --- | --- |
| SERVER | 服务端入口 | HTTP Server 接收请求 |
| CLIENT | 客户端出口 | HTTP Client 发起请求 |
| INTERNAL | 进程内方法 | 内部方法调用 |
| PRODUCER | 消息生产者 | Kafka Producer 发送 |
| CONSUMER | 消息消费者 | Kafka Consumer 消费 |

Span Kind 帮助后端 UI 正确绘制调用关系。

### 5.3 Baggage：跨进程键值对

Baggage 是"随 Trace 传递的键值对"，与 Span Attribute 区别：

| 维度 | Span Attribute | Baggage |
| --- | --- | --- |
| 作用范围 | 单个 Span | 整条 Trace 跨进程 |
| 用途 | 描述本 Span | 传递业务上下文 |
| 上报 | 随 Span 上报 | 随 Context 透传 |
| 例子 |  `http.method=POST`  |  `user.id=123`  、  `region=cn-north-1`  |

典型场景：在网关层把  `user.id`  写入 Baggage，下游所有服务都能读到，不用每个服务自己解析 token。

```
// 网关层写入 Baggage
Baggage.current().toBuilder()
    .put("user.id", "123")
    .put("region", "cn-north-1")
    .build()
    .makeCurrent();

// 下游服务读取
String userId = Baggage.current().getEntryValue("user.id");
```

### 5.4 Context Propagation

Context 是 OTel 的核心机制，让 traceId、Baggage 跨进程传递：

![](附件资源/上篇%20OpenTelemetry%20：可观测性的统一标准，Tracer，Meter，Logger，SDK埋点/img_7.png)

W3C TraceContext Header 格式：

```
traceparent: 00-<traceId>-<spanId>-<flags>
```

示例：

```
traceparent: 00-a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4-7890abcdef123456-01
```

-  `00`  ：版本
-  `traceId`  ：32 字符 hex
-  `spanId`  ：16 字符 hex
-  `flags`  ：采样标志（01 表示采样）

### 5.5 与 SkyWalking 模型对比

| OTel | SkyWalking | 说明 |
| --- | --- | --- |
| Trace | Trace | 一致 |
| Span | Span | 一致 |
| Resource | Service + Instance | OTel 用 Resource 描述服务/实例 |
| Attribute | Tag | 一致 |
| Event | Log | 一致 |
| Baggage | 无直接对应 | SkyWalking 用 Context Carrier 透传 |
| Context | Context Carrier | OTel 标准化，SkyWalking 用 SW8 |

详细对比见 SkyWalking 全解析。

## 六、SDK 三件套：Tracer / Meter / Logger

### 6.1 Tracer：链路追踪

Tracer 用于创建 Span：

```
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.StatusCode;
import io.opentelemetry.api.trace.Tracer;

public class OrderService {
    private final Tracer tracer;

    public OrderService(Tracer tracer) {
        this.tracer = tracer;
    }

    public Order create(OrderRequest req) {
        Span span = tracer.spanBuilder("OrderService.create")
                .setSpanKind(SpanKind.INTERNAL)
                .startSpan();
        try (Scope scope = span.makeCurrent()) {
            span.setAttribute("order.amount", req.getAmount());
            span.setAttribute("order.items", req.getItems().size());

            Order order = doCreate(req);

            span.addEvent("order.created", Attributes.of(
                    AttributeKey.stringKey("order.id"), order.getId()
            ));
            return order;
        } catch (Exception e) {
            span.recordException(e);
            span.setStatus(StatusCode.ERROR, e.getMessage());
            throw e;
        } finally {
            span.end();
        }
    }
}
```

### 6.2 Meter：指标

Meter 用于创建 Instrument（指标），OTel 定义了多种 Instrument 类型：

| Instrument | 说明 | 对应 Prometheus 类型 |
| --- | --- | --- |
| Counter | 单调递增 | Counter |
| UpDownCounter | 可增可减 | Gauge |
| Histogram | 分桶统计 | Histogram |
| Gauge | 瞬时值 | Gauge |
| ObservableCounter | 异步观测的 Counter | Counter |
| ObservableGauge | 异步观测的 Gauge | Gauge |

```
import io.opentelemetry.api.metrics.Meter;
import io.opentelemetry.api.metrics.LongCounter;

public class OrderService {
    private static final LongCounter ORDER_COUNTER;

    static {
        Meter meter = GlobalOpenTelemetry.getMeter("com.example.ops");
        ORDER_COUNTER = meter
                .counterBuilder("orders.created")
                .setDescription("Number of orders created")
                .setUnit("1")
                .build();
    }

    public Order create(OrderRequest req) {
        Order order = doCreate(req);
        ORDER_COUNTER.add(1, Attributes.of(
                AttributeKey.stringKey("region"), req.getRegion()
        ));
        return order;
    }
}
```

### 6.3 Logger：日志

OTel Logs 是 2024 年 GA 的支柱，让日志带上 traceId：

```
import io.opentelemetry.api.logs.Logger;
import io.opentelemetry.api.logs.Severity;

public class OrderService {
    private final Logger logger;

    public OrderService(Logger logger) {
        this.logger = logger;
    }

    public void create(OrderRequest req) {
        LogRecord record = logger.logRecordBuilder()
                .setSeverity(Severity.INFO)
                .setBody("订单创建成功")
                .setAttribute("order.amount", req.getAmount())
                .setAttribute("trace.id", Span.current().getSpanContext().getTraceId())
                .emit();
    }
}
```

OTel Logs 的价值：日志自带 traceId，后端可以"按 traceId 查所有日志"，无需手动关联。

### 6.4 三件套协同

![](附件资源/上篇%20OpenTelemetry%20：可观测性的统一标准，Tracer，Meter，Logger，SDK埋点/img_8.png)

三件套共享同一个 Context（traceId），实现"Traces + Metrics + Logs 三位一体"。

## 七、Context 传播：W3C TraceContext / Baggage

### 7.1 W3C TraceContext 标准

OTel 默认使用 W3C TraceContext 协议（ `traceparent`  Header）传播 Context：

```
traceparent: 00-<traceId>-<spanId>-<flags>
tracestate:  vendor1=value1,vendor2=value2
```

-  `traceparent`  ：标准字段，所有厂商必须解析
-  `tracestate`  ：厂商扩展字段，可选

### 7.2 Propagator 注入与提取

```
import io.opentelemetry.context.Context;
import io.opentelemetry.context.propagation.TextMapPropagator;
import io.opentelemetry.api.trace.Tracer;

// 调用方：注入 Context 到 HTTP Header
TextMapPropagator propagator = openTelemetry.getPropagators().getTextMapPropagator();
Map<String, String> headers = new HashMap<>();
propagator.inject(Context.current(), headers, (carrier, key, value) -> {
    carrier.put(key, value);
});

// 被调方：从 HTTP Header 提取 Context
Context extractedContext = propagator.extract(Context.current(), headers,
        (carrier, key) -> carrier.get(key));

Span span = tracer.spanBuilder("receive")
        .setParent(extractedContext)
        .startSpan();
```

### 7.3 多种 Propagator

| Propagator | 说明 |
| --- | --- |
| W3C TraceContext | 默认，标准 |
| W3C Baggage | Baggage 传播 |
| B3 (Zipkin) | 兼容 Zipkin |
| Jaeger | 兼容 Jaeger |
| AWS X-Ray | 兼容 AWS X-Ray |

生产环境建议：默认 W3C，兼容老系统时配置多 Propagator：

```
OpenTelemetry openTelemetry = OpenTelemetrySdk.builder()
        .setPropagators(ContextPropagators.create(
                TextMapPropagator.composite(
                        W3CTraceContextPropagator.getInstance(),
                        W3CBaggagePropagator.getInstance(),
                        B3Propagator.injectingMultiHeaders()
                )
        ))
        .build();
```

### 7.4 跨进程传播场景

![](附件资源/上篇%20OpenTelemetry%20：可观测性的统一标准，Tracer，Meter，Logger，SDK埋点/img_9.png)

- HTTP：用  `traceparent`  Header
- gRPC：用  `grpc-trace-bin`  Metadata
- Kafka：用消息 Header
- 异步线程：用  `Context.wrap(Runnable)`  显式传递

异步线程传播示例：

```
import io.opentelemetry.context.Context;

public class OrderService {
    public void createAsync(OrderRequest req) {
        Context currentContext = Context.current();
        executorService.submit(() -> {
            try (Scope scope = currentContext.makeCurrent()) {
                // 子线程内 Span 自动继承父线程 traceId
                create(req);
            }
        });
    }
}
```

## 八、Java Agent 自动埋点：无侵入接入

### 8.1 Java Agent 是什么

OTel 提供  `opentelemetry-java-instrumentation`  Agent，基于 ByteBuddy 字节码增强，对 200+ 主流框架自动埋点：

```
java -javaagent:/path/to/opentelemetry-javaagent.jar \
     -Dotel.service.name=order-service \
     -Dotel.exporter.otlp.endpoint=http://collector:4317 \
     -jar order-service.jar
```

### 8.2 支持的框架（部分）

| 类别 | 框架 |
| --- | --- |
| Web | Spring MVC、Spring WebFlux、JAX-RS、Servlet |
| HTTP Client | Apache HttpClient、OkHttp、Spring RestTemplate |
| RPC | gRPC、Dubbo、Apache Thrift |
| 数据库 | JDBC、MySQL、PostgreSQL、MongoDB、Redis、Cassandra |
| 消息 | Kafka、RabbitMQ、Pulsar、RocketMQ |
| 日志 | Logback、Log4j2、JUL（自动注入 traceId） |
| 云 | AWS SDK、Google Cloud、Azure |

### 8.3 配置方式

通过环境变量 / 系统属性配置：

```
# 服务名
-Dotel.service.name=order-service

# OTLP 导出地址
-Dotel.exporter.otlp.endpoint=http://collector:4317
-Dotel.exporter.otlp.protocol=grpc

# 采样率（0-1）
-Dotel.traces.sampler=parentbased_traceidratio
-Dotel.traces.sampler.arg=0.1

# 资源属性
-Dotel.resource.attributes=service.name=order-service,service.version=1.0.0,deployment.environment=prod

# 日志关联
-Dotel.instrumentation.logback-appender.experimental.capture-code-attributes=true
```

### 8.4 Agent vs SDK 选择

| 维度 | Java Agent | SDK 手动埋点 |
| --- | --- | --- |
| 接入成本 | 极低（一行启动参数） | 高（每个方法手动加） |
| 代码侵入 | 零 | 高 |
| 灵活度 | 框架级自动 | 任意方法 |
| 业务方法埋点 | 不支持 | 支持 |
| 适合 | 通用框架监控 | 业务关键方法 |

**生产实践**：Agent 自动埋点（框架级） + SDK 手动埋点（业务关键方法）。

## 九、SDK 手动埋点：Tracer 创建 Span

### 9.1 ops-demo 实战代码

参考  `code/tech-demo/ops-demo/src/main/java/com/example/ops/config/OtelConfig.java` ：

```
@Slf4j
@Component
public class OtelConfig {

    @Value("${otel.exporter.otlp.endpoint:http://localhost:4318}")
    private String otlpEndpoint;

    @Value("${otel.service.name:ops-demo}")
    private String serviceName;

    @Value("${app.region:cn-north-1}")
    private String region;

    @Value("${app.cloud:aliyun}")
    private String cloud;

    @Getter
    private OpenTelemetry openTelemetry;

    @Getter
    private Tracer tracer;

    private SdkTracerProvider tracerProvider;

    @PostConstruct
    public void init() {
        // 1. 构建 Resource（描述服务/实例/环境）
        Resource resource = Resource.getDefault()
                .merge(Resource.create(Attributes.builder()
                        .put("service.name", serviceName)
                        .put("service.version", "1.0.0")
                        .put("region", region)
                        .put("cloud", cloud)
                        .build()));

        // 2. 构建 OTLP Exporter
        OtlpHttpSpanExporter spanExporter = OtlpHttpSpanExporter.builder()
                .setEndpoint(otlpEndpoint + "/v1/traces")
                .setTimeout(2, TimeUnit.SECONDS)
                .build();

        // 3. 构建 TracerProvider（含 BatchSpanProcessor）
        tracerProvider = SdkTracerProvider.builder()
                .addSpanProcessor(BatchSpanProcessor.builder(spanExporter)
                        .setScheduleDelay(1, TimeUnit.SECONDS)
                        .build())
                .setResource(resource)
                .build();

        // 4. 构建 OpenTelemetry 实例
        openTelemetry = OpenTelemetrySdk.builder()
                .setTracerProvider(tracerProvider)
                .build();

        tracer = openTelemetry.getTracer("com.example.ops", "1.0.0");

        log.info("[OTel] OpenTelemetry 初始化完成 service={} region={} cloud={} endpoint={}",
                serviceName, region, cloud, otlpEndpoint);
    }

    @PreDestroy
    public void destroy() {
        if (tracerProvider != null) {
            tracerProvider.close();
        }
    }

    public String currentTraceId() {
        io.opentelemetry.api.trace.Span currentSpan = Span.fromContext(Context.current());
        if (!currentSpan.getSpanContext().isValid()) {
            return "no-trace";
        }
        return currentSpan.getSpanContext().getTraceId();
    }
}
```

### 9.2 关键组件说明

**Resource**：描述"数据来源"，类似 SkyWalking 的 Service + Instance。

```
Resource resource = Resource.getDefault()  // 默认含 host.name、os.type 等
        .merge(Resource.create(Attributes.builder()
                .put("service.name", "ops-demo")  // 必填
                .put("service.version", "1.0.0")
                .put("region", "cn-north-1")
                .put("cloud", "aliyun")
                .build()));
```

**Exporter**：导出 Span 到后端，OTLP 是首选。

```
OtlpHttpSpanExporter.builder()
        .setEndpoint("http://collector:4318/v1/traces")
        .setTimeout(2, TimeUnit.SECONDS)
        .build();
```

**SpanProcessor**：处理 Span。 `BatchSpanProcessor`  批量导出，生产推荐：

```
BatchSpanProcessor.builder(spanExporter)
        .setScheduleDelay(1, TimeUnit.SECONDS)  // 每 1s 导出一次
        .setMaxQueueSize(2048)                  // 队列上限
        .setMaxExportBatchSize(512)             // 单次导出上限
        .build();
```

**Tracer**：创建 Span 的入口。

```
Tracer tracer = openTelemetry.getTracer("com.example.ops", "1.0.0");
```

 `getTracer`  的两个参数：

-  `instrumentationName`  ：埋点模块名（如  `com.example.ops`  ）
-  `instrumentationVersion`  ：版本号

### 9.3 业务代码使用 Tracer

```
@Service
public class OrderService {

    @Autowired
    private Tracer tracer;

    public Order create(OrderRequest req) {
        Span span = tracer.spanBuilder("OrderService.create")
                .setSpanKind(SpanKind.INTERNAL)
                .startSpan();
        try (Scope scope = span.makeCurrent()) {
            // 设置属性
            span.setAttribute("order.amount", req.getAmount());
            span.setAttribute("order.region", req.getRegion());

            // 添加事件
            span.addEvent("validation.passed");

            Order order = doCreate(req);

            span.addEvent("order.persisted", Attributes.of(
                    AttributeKey.stringKey("order.id"), order.getId()
            ));
            return order;
        } catch (Exception e) {
            span.recordException(e);
            span.setStatus(StatusCode.ERROR, e.getMessage());
            throw e;
        } finally {
            span.end();
        }
    }
}
```

### 9.4 日志关联 traceId

利用  `currentTraceId()`  把 traceId 写入日志 MDC：

```
@Component
public class TraceIdFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse resp,
                                     FilterChain chain) throws ServletException, IOException {
        MDC.put("traceId", otelConfig.currentTraceId());
        try {
            chain.doFilter(req, resp);
        } finally {
            MDC.remove("traceId");
        }
    }
}
```

Logback 配置：

```
<pattern>%d{yyyy-MM-dd HH:mm:ss} [%X{traceId}] %-5level %logger{36} - %msg%n</pattern>
```

未完待续……

---
原文链接：https://mp.weixin.qq.com/s?__biz=Mzk5MDYxNDYzNw%3D%3D&mid=2247486693&idx=1&sn=d02c4f8a281962c3676a6cb98a3c1725&chksm=c5e549e7f292c0f1d6f19aaad7a2b99807c9e22c51b907949108f7295c4f0e9db4f5a97c8210
