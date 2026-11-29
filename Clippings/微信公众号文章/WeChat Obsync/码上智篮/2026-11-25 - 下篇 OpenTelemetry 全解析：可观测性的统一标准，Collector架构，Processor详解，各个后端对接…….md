---
source_url: "https://mp.weixin.qq.com/s?__biz=Mzk5MDYxNDYzNw%3D%3D&mid=2247486704&idx=1&sn=4069cfbd0986bd416cd813f94ddc4434&chksm=c5e549f2f292c0e4e38cf94b6911a8687471da00944d33fd59851ed3a5016ddc00b88001a340"
title: "下篇 | OpenTelemetry 全解析：可观测性的统一标准，Collector架构，Processor详解，各个后端对接……"
account: "码上智篮"
published_at: "2026-11-25 12:07:58"
saved_at: "2026-11-29 12:25:16"
sync_id: "art_bbe0e54f9a3b4739972690a133776e72"
parse_status: "ok"
---

# 下篇 | OpenTelemetry 全解析：可观测性的统一标准，Collector架构，Processor详解，各个后端对接……

> **摘要**：小 A 所在团队同时用着 Prometheus（Metrics）、ELK（Logs）、Jaeger（Traces）三套系统，每套都有自己的 SDK 和后端。每次新服务上线要装三套 SDK、配三套 endpoint、对接三套后端，研发抱怨"埋点代码比业务代码还多"。更糟的是团队想从 Jaeger 换成 Datadog，发现所有埋点代码都要重写——典型的 Vendor Lock-in。后来团队引入 OpenTelemetry：一套 SDK、一套 Collector、对接任意后端，换后端只改 Collector 配置。
> **标签**：opentelemetry、otel、observability、tracing、metrics、logs、otlp、collector、w3c-tracecontext
> 注：此文为下篇

- 十、Collector 架构：receivers / processors / exporters
- 10.1 Collector 是什么
- 10.2 三段式管道
- 10.3 Pipeline 配置
- 10.4 ops-demo 实战配置

- 十一、Processor 详解
- 11.1 batch：批量处理
- 11.2 memory_limiter：内存限制
- 11.3 tail_sampling：尾采样
- 11.4 filter：过滤
- 11.5 resource：资源属性增强
- 11.6 其他常用 Processor

- 十二、Exporters：OTLP / Jaeger / Prometheus / ES / Datadog
- 12.1 OTLP Exporter
- 12.2 Jaeger Exporter
- 12.3 Prometheus Exporter
- 12.4 Elasticsearch Exporter
- 12.5 Datadog Exporter
- 12.6 多后端导出

- 十三、Metrics 与 Logs 接入
- 13.1 OTLP Metrics
- 13.2 OTLP Logs
- 13.3 三支柱联动

- 十四、与各后端对接：Jaeger / Prometheus / Loki / ES / 观察云
- 14.1 对接矩阵
- 14.2 Jaeger 对接
- 14.3 Prometheus 对接
- 14.4 Loki 对接
- 14.5 观察云对接

- 十五、迁移路径：从 SkyWalking / Zipkin / 自建迁移到 OTel
- 15.1 从 SkyWalking 迁移
- 15.2 从 Zipkin 迁移
- 15.3 从自建埋点迁移
- 15.4 迁移注意事项

- 十六、实战：用 OTel Collector 搭建统一采集管道
- 16.1 整体架构
- 16.2 部署 Collector
- 16.3 应用接入
- 16.4 验证数据流
- 16.5 调试技巧

- 十七、常见坑与避坑指南
- 17.1 Span 没上报
- 17.2 traceId 跨服务不一致
- 17.3 Collector OOM
- 17.4 高 QPS 下 Exporter 阻塞
- 17.5 多后端导出失败一边
- 17.6 日志没带 traceId
- 17.7 K8s 部署 Agent 镜像冲突
- 17.8 资源属性 service.name 缺失

- 十八、总结与最佳实践
- 18.1 核心要点
- 18.2 最佳实践速查表

- 面试自测
- 参考资料

Collector 的 receivers/processors/exporters 三段式管道怎么工作？Context 怎么跨进程传播？

本文详解Collector 架构、各后端对接，看清楚这套 CNCF 第二大毕业项目的标准设计。

## 十、Collector 架构：receivers / processors / exporters

### 10.1 Collector 是什么

OTel Collector 是数据中转站，独立部署，接收应用上报的数据，处理后导出到任意后端：

![](附件资源/下篇%20OpenTelemetry%20全解析：可观测性的统一标准，Collector架构，Processor详解，各个后端对接……/img_1.png)

**为什么需要 Collector**：

- 1. 解耦 ：应用不用知道后端是哪个，只上报到 Collector
- 2. 卸载 ：批量、采样、过滤等 CPU 密集操作从应用卸载到 Collector
- 3. 多后端 ：一份数据同时发给多个后端（如 Jaeger + ES）
- 4. 重试与缓冲 ：后端故障时 Collector 缓冲数据，避免应用阻塞
- 5. 协议转换 ：接收 OTLP，导出 Prometheus / Jaeger / ES 等格式

### 10.2 三段式管道

Collector 配置分三段：

![](附件资源/下篇%20OpenTelemetry%20全解析：可观测性的统一标准，Collector架构，Processor详解，各个后端对接……/img_2.png)

| 组件 | 作用 | 例子 |
| --- | --- | --- |
| receivers | 接收数据（支持多协议） | otlp / prometheus / jaeger / zipkin / filelog |
| processors | 处理数据 | batch / memory_limiter / tail_sampling / filter / resource |
| exporters | 导出数据 | otlp / prometheus / elasticsearch / jaeger / debug |

### 10.3 Pipeline 配置

```
service:
  pipelines:
    traces:
      receivers: [otlp, jaeger]
      processors: [memory_limiter, resource, filter, tail_sampling, batch]
      exporters: [otlp/jaeger, elasticsearch]

    metrics:
      receivers: [otlp, prometheus]
      processors: [memory_limiter, resource, batch]
      exporters: [prometheus]

    logs:
      receivers: [otlp]
      processors: [memory_limiter, resource, batch]
      exporters: [elasticsearch]
```

每条 Pipeline 定义一条数据流： `receivers → processors → exporters` 。

### 10.4 ops-demo 实战配置

参考  `code/tech-demo/ops-demo/config/otel-collector/otel-collector-config.yaml` ：

```
receivers:
  # OTLP gRPC / HTTP 接收
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

  # Prometheus 接收（指标）
  prometheus:
    config:
      scrape_configs:
        - job_name: 'ops-demo'
          scrape_interval: 15s
          static_configs:
            - targets: ['ops-demo:8091']

  # Jaeger 兼容接收
  jaeger:
    protocols:
      thrift_http:
        endpoint: 0.0.0.0:14268

processors:
  batch:
    timeout: 5s
    send_batch_size: 1024

  memory_limiter:
    check_interval: 1s
    limit_mib: 512
    spike_limit_mib: 128

  resource:
    attributes:
      - key: deployment.environment
        value: dev
        action: upsert
      - key: host.name
        from_attribute: host.name
        action: upsert

  tail_sampling:
    decision_wait: 10s
    policies:
      - name: error-policy
        type: status_code
        status_code:
          status_codes: [ERROR]
      - name: slow-policy
        type: latency
        latency:
          threshold_ms: 1000
      - name: random-policy
        type: probabilistic
        probabilistic:
          sampling_percentage: 10

  filter:
    traces:
      span:
        - 'attributes["http.route"] == "/actuator/health"'

exporters:
  otlp/jaeger:
    endpoint: jaeger:4317
    tls:
      insecure: true

  elasticsearch:
    endpoints: [http://elasticsearch:9200]
    logs_index: otel-logs
    traces_index: otel-traces

  prometheus:
    endpoint: 0.0.0.0:8889
    namespace: otel_collector

  debug:
    verbosity: basic

service:
  pipelines:
    traces:
      receivers: [otlp, jaeger]
      processors: [memory_limiter, resource, filter, tail_sampling, batch]
      exporters: [otlp/jaeger, elasticsearch]

    metrics:
      receivers: [otlp, prometheus]
      processors: [memory_limiter, resource, batch]
      exporters: [prometheus]

    logs:
      receivers: [otlp]
      processors: [memory_limiter, resource, batch]
      exporters: [elasticsearch]

  extensions:
    health_check:
      endpoint: 0.0.0.0:13133
    zpages:
      endpoint: 0.0.0.0:55679
```

## 十一、Processor 详解

### 11.1 batch：批量处理

```
processors:
  batch:
    timeout: 5s          # 每 5s 导出一次
    send_batch_size: 1024  # 攒够 1024 条导出
    send_batch_max_size: 2048
```

**作用**：把零散的 Span/Metric/Log 攒成批量，降低下游网络开销。生产必加。

### 11.2 memory_limiter：内存限制

```
processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 512        # 软上限 512MB
    spike_limit_mib: 128  # 突发上限 128MB
```

**作用**：内存超限时拒绝接收数据（背压），避免 OOM。**必须放在 processors 列表第一位**。

### 11.3 tail_sampling：尾采样

```
processors:
  tail_sampling:
    decision_wait: 10s  # 等 10s 看完整 Trace 再决定
    policies:
      - name: error-policy
        type: status_code
        status_code:
          status_codes: [ERROR]
      - name: slow-policy
        type: latency
        latency:
          threshold_ms: 1000
      - name: random-policy
        type: probabilistic
        probabilistic:
          sampling_percentage: 10
```

**作用**：等 Trace 完成后再决定是否采样。比"头采样"（一开始就决定）更智能——保证错误请求和慢请求都被采到。

**头采样 vs 尾采样**：

| 维度 | Head Sampling | Tail Sampling |
| --- | --- | --- |
| 决策时机 | Trace 开始时 | Trace 完成后 |
| 资源开销 | 低（不采就丢弃） | 高（全部缓存） |
| 智能度 | 低（无差别采样） | 高（保留错误/慢请求） |
| 适合 | 超高 QPS | 中等 QPS |

### 11.4 filter：过滤

```
processors:
  filter:
    traces:
      span:
        - 'attributes["http.route"] == "/actuator/health"'
        - 'attributes["http.route"] == "/actuator/info"'
```

**作用**：过滤健康检查等噪音 Span，降低后端存储压力。

### 11.5 resource：资源属性增强

```
processors:
  resource:
    attributes:
      - key: deployment.environment
        value: dev
        action: upsert
      - key: cloud.provider
        value: aliyun
        action: upsert
```

**作用**：统一补充 Resource 属性，避免每个应用都配一遍。

### 11.6 其他常用 Processor

| Processor | 作用 |
| --- | --- |
| attributes | 修改 Span Attribute（删除、哈希、截断） |
| spanmetrics | 从 Span 生成 Metric（如 RED 指标） |
| k8sattributes | 补充 K8s 元数据（Pod 名、Namespace） |
| probabilistic_sampler | 头采样 |
| routing | 按条件路由到不同后端 |

## 十二、Exporters：OTLP / Jaeger / Prometheus / ES / Datadog

### 12.1 OTLP Exporter

```
exporters:
  otlp:
    endpoint: backend:4317
    tls:
      insecure: true
    headers:
      Authorization: Bearer xxx
```

OTLP 是 OTel 原生协议，所有 OTel 兼容后端都支持。

### 12.2 Jaeger Exporter

```
exporters:
  otlp/jaeger:
    endpoint: jaeger:4317
    tls:
      insecure: true
```

Jaeger 1.35+ 原生支持 OTLP，直接用 OTLP Exporter。

### 12.3 Prometheus Exporter

```
exporters:
  prometheus:
    endpoint: 0.0.0.0:8889
    namespace: otel_collector
    const_labels:
      collector: ops-demo
```

Collector 暴露 Prometheus 格式接口，Prometheus 拉取。

### 12.4 Elasticsearch Exporter

```
exporters:
  elasticsearch:
    endpoints: [http://elasticsearch:9200]
    logs_index: otel-logs
    traces_index: otel-traces
    user: elastic
    password: ${ES_PASSWORD}
```

### 12.5 Datadog Exporter

```
exporters:
  datadog:
    api:
      key: ${DD_API_KEY}
      site: datadoghq.com
```

### 12.6 多后端导出

```
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp/jaeger, otlp/tempo, elasticsearch]
```

一份 Trace 同时发给 Jaeger、Tempo、ES——双写或多写，便于灰度迁移。

## 十三、Metrics 与 Logs 接入

### 13.1 OTLP Metrics

应用 SDK 上报 Metric，Collector 接收后导出到 Prometheus：

![](附件资源/下篇%20OpenTelemetry%20全解析：可观测性的统一标准，Collector架构，Processor详解，各个后端对接……/img_3.png)

应用代码：

```
Meter meter = GlobalOpenTelemetry.getMeter("com.example.ops");
LongCounter orderCounter = meter.counterBuilder("orders.created").build();
orderCounter.add(1, Attributes.of(AttributeKey.stringKey("region"), "cn-north-1"));
```

Collector 配置见 ops-demo（ `prometheus`  exporter 暴露 8889 端口）。

### 13.2 OTLP Logs

应用 SDK 上报 LogRecord，Collector 接收后导出到 ES / Loki：

![](附件资源/下篇%20OpenTelemetry%20全解析：可观测性的统一标准，Collector架构，Processor详解，各个后端对接……/img_4.png)

应用代码：

```
Logger logger = openTelemetry.getLogsBridge().loggerBuilder("com.example.ops").build();
logger.logRecordBuilder()
        .setSeverity(Severity.INFO)
        .setBody("订单创建成功")
        .setAttribute("order.id", orderId)
        .emit();
```

### 13.3 三支柱联动

OTel 的杀手锏：Traces + Metrics + Logs 共享 traceId：

![](附件资源/下篇%20OpenTelemetry%20全解析：可观测性的统一标准，Collector架构，Processor详解，各个后端对接……/img_5.png)

后端查询时：

- 在 Jaeger 看到 Trace
- 点击 Span，关联跳转到 ES 看该 traceId 的日志
- 在 Prometheus 看 SpanMetrics 生成的 RED 指标

三支柱真正打通。

## 十四、与各后端对接：Jaeger / Prometheus / Loki / ES / 观察云

### 14.1 对接矩阵

| 后端 | Traces | Metrics | Logs | 协议 |
| --- | --- | --- | --- | --- |
| Jaeger | 是 | 否 | 否 | OTLP |
| Prometheus | 否 | 是 | 否 | Prometheus Remote Write / Exporter |
| Loki | 否 | 否 | 是 | OTLP / Loki HTTP |
| Elasticsearch | 是 | 否 | 是 | ES Bulk API |
| Tempo | 是 | 否 | 否 | OTLP |
| Mimir | 否 | 是 | 否 | Prometheus Remote Write |
| Datadog | 是 | 是 | 是 | Datadog API |
| 观察云 | 是 | 是 | 是 | OTLP / DataKit |
| SkyWalking 9.x | 是 | 是 | 是 | OTLP |

### 14.2 Jaeger 对接

Jaeger 1.35+ 原生支持 OTLP，配置环境变量即可：

```
jaeger:
  image: jaegertracing/all-in-one:latest
  environment:
    - COLLECTOR_OTLP_ENABLED=true
  ports:
    - "16686:16686"  # UI
    - "4317:4317"    # OTLP gRPC
    - "4318:4318"    # OTLP HTTP
```

### 14.3 Prometheus 对接

两种方式：

**方式一：Collector 暴露 Prometheus 接口（推荐）**

```
exporters:
  prometheus:
    endpoint: 0.0.0.0:8889
```

Prometheus 配置 scrape Collector 的 8889 端口。

**方式二：Prometheus Remote Write**

```
exporters:
  prometheusremotewrite:
    endpoint: http://prometheus:9090/api/v1/write
```

主动推给 Prometheus（需要 Prometheus 开启 remote write receiver）。

### 14.4 Loki 对接

```
exporters:
  loki:
    endpoint: http://loki:3100/loki/api/v1/push
```

注意：OTel 官方推荐用 OTLP → Collector → Loki，而不是应用直接推 Loki。

### 14.5 观察云对接

```
exporters:
  guancecloud:
    endpoint: https://open-api.guance.com/v1/write
    token: ${GUANCE_TOKEN}
```

观察云是国内首家原生支持 OTel 的可观测平台。

## 十五、迁移路径：从 SkyWalking / Zipkin / 自建迁移到 OTel

### 15.1 从 SkyWalking 迁移

**阶段一：双写**

应用同时挂 SkyWalking Agent + OTel SDK，两套后端并行运行：

![](附件资源/下篇%20OpenTelemetry%20全解析：可观测性的统一标准，Collector架构，Processor详解，各个后端对接……/img_6.png)

**阶段二：切换 UI**

团队习惯 OTel 后端 UI 后，下线 SkyWalking UI。

**阶段三：下线 SkyWalking**

移除 SkyWalking Agent，只保留 OTel。

### 15.2 从 Zipkin 迁移

Zipkin 的 B3 Header 兼容 OTel，迁移步骤：

- 1. 应用换装 OTel Agent（配置 B3 Propagator 兼容老服务）
- 2. Collector 接收 OTLP，导出到 Zipkin（过渡期）
- 3. 后端切换到 Jaeger / Tempo

### 15.3 从自建埋点迁移

自建埋点（如手动 traceId 透传）迁移：

- 1. 引入 OTel SDK，新建 Span 替代自建 traceId
- 2. 老 traceId 字段保留，OTel Span 加上  `attribute("legacy.trace_id", oldId)`  关联
- 3. 历史数据保留期过后，下线自建代码

### 15.4 迁移注意事项

| 注意点 | 说明 |
| --- | --- |
| 双写性能 | 双 Agent 开销大，建议灰度切换 |
| traceId 兼容 | 老 Header 与 W3C 共存期配多 Propagator |
| 数据对齐 | 双写期两边数据可能略有差异（采样不同） |
| UI 习惯 | 提前培训新 UI，避免切换时手足无措 |
| 回滚预案 | 保留老后端至少 1 个月，便于回滚 |

## 十六、实战：用 OTel Collector 搭建统一采集管道

### 16.1 整体架构

![](附件资源/下篇%20OpenTelemetry%20全解析：可观测性的统一标准，Collector架构，Processor详解，各个后端对接……/img_7.png)

### 16.2 部署 Collector

 `docker-compose.yml`  片段：

```
otel-collector:
  image: otel/opentelemetry-collector-contrib:latest
  container_name: ops-otel-collector
  ports:
    - "4317:4317"     # OTLP gRPC
    - "4318:4318"     # OTLP HTTP
    - "8889:8889"     # Prometheus exporter
    - "13133:13133"   # Health check
  volumes:
    - ../config/otel-collector/otel-collector-config.yaml:/etc/otelcol/config.yaml:ro
  command: --config=/etc/otelcol/config.yaml
```

### 16.3 应用接入

ops-demo 用 SDK 手动埋点（生产环境推荐 Agent 自动埋点）：

```
# application.yml
otel:
  exporter:
    otlp:
      endpoint: http://localhost:4318
  service:
    name: ops-demo

app:
  region: cn-north-1
  cloud: aliyun
```

启动后日志：

```
[OTel] OpenTelemetry 初始化完成 service=ops-demo region=cn-north-1 cloud=aliyun endpoint=http://localhost:4318
```

### 16.4 验证数据流

**步骤一：发请求**

```
curl http://localhost:8091/api/order -d '{"amount":100}'
```

**步骤二：查 Jaeger**

访问  `http://localhost:16686` ，Service 选  `ops-demo` ，看到 Trace：

```
OrderService.create (50ms)
├── HTTP GET /api/order (SERVER, 50ms)
│   └── OrderService.create (INTERNAL, 30ms)
│       └── MySQL.select (CLIENT, 15ms)
```

**步骤三：查 Prometheus**

访问 Collector 暴露的  `http://localhost:8889/metrics` ：

```
# HELP otel_collector_receiver_accepted_spans
otel_collector_receiver_accepted_spans{receiver="otlp"} 1.0
```

**步骤四：查 ES Logs**

```
GET otel-logs/_search
{
  "query": {
    "term": {"traceId": "abc123"}
  }
}
```

### 16.5 调试技巧

**zpages 扩展**

Collector 配置 zpages：

```
extensions:
  zpages:
    endpoint: 0.0.0.0:55679
```

访问  `http://localhost:55679/debug/tracez`  查看：

- 各 Span 的采样情况
- 错误 Span 详情
- 延迟分布

**debug exporter**

临时加 debug exporter，把数据打到 stdout：

```
exporters:
  debug:
    verbosity: detailed
```

## 十七、常见坑与避坑指南

### 17.1 Span 没上报

**现象**：应用日志显示创建 Span，但 Jaeger 看不到。

**排查**：

- 1. 确认 Exporter endpoint 可达：  `telnet collector 4317`
- 2. 确认  `tracerProvider.close()`  在 JVM 退出前调用（否则 BatchSpanProcessor 缓冲区丢数据）
- 3. 确认采样器不是 AlwaysOff
- 4. 查 Collector 日志看是否收到数据

### 17.2 traceId 跨服务不一致

**现象**：服务 A 调服务 B，两边 traceId 不同。

**原因**：Propagator 没配，或 HTTP Client 没注入 Header。

**解决**：

- 1. 确认两边都用 W3C TraceContext
- 2. HTTP Client 用 OTel 自动埋点（Agent），或手动注入 Header
- 3. 检查是否有反向代理剥除了 Header

### 17.3 Collector OOM

**现象**：Collector 进程 OOM 重启。

**原因**：tail_sampling 缓存太多 Trace，或批量队列太大。

**解决**：

- 1. 调小  `tail_sampling.decision_wait`  （10s → 5s）
- 2. 加大  `memory_limiter.limit_mib`
- 3. 加 Collector 节点

### 17.4 高 QPS 下 Exporter 阻塞

**现象**：应用请求延迟随 Collector 压力上升而上升。

**原因**：BatchSpanProcessor 队列满后阻塞业务线程。

**解决**：

- 1. 设置  `max_queue_size`  和导出超时
- 2. 用  `BatchSpanProcessor`  的  `blocking: false`  （队列满直接丢）
- 3. 调高 Collector 吞吐（加节点）

### 17.5 多后端导出失败一边

**现象**：导出到 Jaeger 成功，导出到 ES 失败。

**原因**：ES 凭证错误或索引模板未创建。

**解决**：

- 1. 配置  `sending_queue`  和  `retry_on_failure`  ，ES 故障时 Collector 缓冲
- 2. 监控每个 Exporter 的失败指标

### 17.6 日志没带 traceId

**现象**：OTel Logs 接入后，日志的 traceId 字段为空。

**原因**：Logback MDC 没注入 traceId，或 Agent 没启用日志关联。

**解决**：

```
# Agent 启用日志关联
-Dotel.instrumentation.logback-appender.experimental.capture-code-attributes=true
-Dotel.instrumentation.logback-appender.experimental.capture-marker-attribute=true
```

### 17.7 K8s 部署 Agent 镜像冲突

**现象**：K8s 部署 OTel Agent 用 Init Container，业务镜像里有同名 jar 冲突。

**解决**：

- 1. Init Container 拷贝 Agent 到独立目录
- 2.  `JAVA_TOOL_OPTIONS`  指定 Agent 绝对路径
- 3. 用 OTel Operator 自动注入（推荐）

### 17.8 资源属性 service.name 缺失

**现象**：Jaeger UI 上服务名是  `unknown_service` 。

**原因**： `service.name`  没配，OTel 用默认值。

**解决**：

```
-Dotel.service.name=order-service
# 或
-Dotel.resource.attributes=service.name=order-service
```

## 十八、总结与最佳实践

### 18.1 核心要点

- 1. OTel 是标准不是产品 ：CNCF 主导的可观测性统一标准，不含后端
- 2. API 与 SDK 分离 ：应用只依赖 API，SDK 可替换
- 3. 三支柱统一 ：Traces + Metrics + Logs 共享 traceId、Resource、Context
- 4. Collector 三段式 ：receivers → processors → exporters
- 5. W3C TraceContext ：默认 Context 传播协议
- 6. Java Agent 自动埋点 ：200+ 框架开箱即用
- 7. 尾采样更智能 ：保证错误/慢请求被采到
- 8. 多后端导出 ：一份数据同时发 Jaeger / Prometheus / ES
- 9. Semantic Conventions ：跨厂商属性名统一
- 10. 解决 Vendor Lock-in ：换后端只改 Collector 配置

### 18.2 最佳实践速查表

| 维度 | 实践 |
| --- | --- |
| 接入 | 优先 Agent 自动埋点，业务关键方法用 SDK 补 |
| 配置 | 环境变量驱动（  `-Dotel.*`  ），代码零配置 |
| Collector | memory_limiter 必加且放第一位 |
| 采样 | 中等 QPS 用尾采样，超高 QPS 用头采样 |
| 后端 | Jaeger + Prometheus + ES 三件套，或多后端冗余 |
| Context | 默认 W3C，兼容老系统配多 Propagator |
| 异步 |  `Context.wrap`  显式传递 Context |
| 日志 | Agent 启用 logback 关联，traceId 自动注入 |
| 资源属性 | service.name + version + environment 必填 |
| 迁移 | 双写 → UI 切换 → 下线老系统 |

## 面试自测

| # | 题目 | 对应章节 |
| --- | --- | --- |
| Q1 | OpenTelemetry 是什么？它和 SkyWalking、Jaeger、Zipkin 是替代关系还是互补关系？为什么需要 OTel？ | 二、OpenTelemetry 是什么 |
| Q2 | OTel 的 API 和 SDK 为什么要分离？No-op 默认是什么意思？这种设计带来什么好处？ | 四、OTel 规范 |
| Q3 | OTel 的 Trace、Span、Baggage、Context Propagation 分别是什么？Span Kind 有哪几种？ | 五、核心概念 |
| Q4 | W3C TraceContext 是什么？traceparent Header 的格式是什么？Context 怎么跨进程传播？异步线程怎么传递 Context？ | 七、Context 传播 |
| Q5 | OTel Collector 的 receivers、processors、exporters 三段式管道怎么工作？为什么需要 Collector？memory_limiter 为什么必须放第一位？ | 十、Collector 架构 |
| Q6 | 头采样和尾采样有什么区别？tail_sampling 怎么配置？什么场景用头采样什么场景用尾采样？ | 十一、Processor 详解 |
| Q7 | OTel Java Agent 自动埋点和 SDK 手动埋点有什么区别？生产环境应该怎么选？结合 ops-demo 的 OtelConfig.java 讲讲 SDK 埋点的关键组件。 | 八、九、Agent 与 SDK |
| Q8 | 公司同时用 Prometheus + ELK + Jaeger，怎么用 OTel 统一改造？从 SkyWalking 迁移到 OTel 怎么做？给出迁移路径和注意事项。 | 十五、迁移路径 |

👉 OpenTelemetry 全解析（面试自测与答案）

## 参考资料

- 1. OpenTelemetry 官方文档 — 概念、规范、SDK、Collector
- 2. OTel Specification — API/SDK/Semantic Conventions 规范
- 3. Semantic Conventions — HTTP/DB/Messaging 属性命名约定
- 4. OTel Java Agent — 自动埋点 Agent
- 5. OTel Collector — Collector 源码与配置
- 6. OTLP 协议 — OTel 传输协议规范
- 7. W3C TraceContext — traceparent / tracestate 标准
- 8. Jaeger 官方文档 — OTel 后端实现
- 9. SkyWalking 全解析 — 本系列前置文章，APM 与 OTel 对比
- 10. Prometheus 全解析 — 本系列前置文章，Metrics 体系
- 11. ops-demo OtelConfig — SDK 实战代码
- 12. ops-demo Collector 配置 — Collector 实战配置

---
原文链接：https://mp.weixin.qq.com/s?__biz=Mzk5MDYxNDYzNw%3D%3D&mid=2247486704&idx=1&sn=4069cfbd0986bd416cd813f94ddc4434&chksm=c5e549f2f292c0e4e38cf94b6911a8687471da00944d33fd59851ed3a5016ddc00b88001a340
