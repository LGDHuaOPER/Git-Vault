---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247484085&idx=1&sn=8686ef15d8a51af4dccd4dd4a834edea&chksm=f39a7be2c4edf2f4efe563f6e6a28c8a58bd12a3fccbb38e9ef28401cfeae7a6e843af13b4f6"
title: "第十五课：服务调用链追踪——Sleuth与Zipkin实战"
account: "从CRUD到架构师"
published_at: "2026-09-16 08:06:00"
saved_at: "2026-12-04 00:11:23"
sync_id: "art_f4b77cbbf8154668a0e1a49ce53aa651"
parse_status: "ok"
---

# 第十五课：服务调用链追踪——Sleuth与Zipkin实战

💜 架构师之路

# 第十五课：服务调用链追踪——Sleuth与Zipkin实战

2026-09-16 · 阅读约 16 分钟

**本课目标**1. 理解分布式链路追踪的核心概念：Trace、Span、SpanId2. 掌握 Spring Cloud Sleuth 自动埋点与 TraceId 跨服务传递机制3. 搭建 Zipkin Server 并可视化分析服务调用链4. 学会创建自定义 Span，精准定位性能瓶颈

## 一、为什么需要链路追踪？

想象这样一个场景：你在做一个电商项目，订单接口返回超时了。

这个请求的路径是：

```
网关 —> 订单服务 —> 用户服务（查用户信息）
                   —> 库存服务（扣库存）
                   —> 支付服务（创建支付单）
```

总共花了 _3秒_。但问题是—— **到底是哪个环节慢？**

在单体应用中，你可以直接看调用栈；但在微服务架构下，一次请求横跨多个服务，每个服务又有自己的日志文件，排查起来就像大海捞针。

**分布式系统排障的三大痛点：**

- 找不到起点 ：错误日志分散在各服务中，无法串联
- 看不清路径 ：不知道请求经过了哪些服务，每个阶段耗时多少
- 定位不到瓶颈 ：即使知道哪个接口慢，也无法下钻到具体方法

链路追踪就是为了解决这三个问题而生的。

### 核心概念

| 概念 | 说明 | 类比 |
| --- | --- | --- |
| ** Trace ** | 一次完整的请求调用链，由一组Span组成 | 一个「快递包裹」 |
| ** Span ** | 一个基本工作单元，代表一次RPC调用或方法执行 | 快递的「一站转运」 |
| ** TraceId ** | 全局唯一标识，贯穿整个调用链 | 快递单号 |
| ** SpanId ** | 每个Span的唯一标识 | 每站的内部编号 |
| ** ParentSpanId ** | 父Span的ID，用于构建调用树 | 上一站的编号 |

一个 Trace 包含多个 Span，通过 ParentSpanId 串联成调用树。所有 Span 共享同一个 TraceId。

## 二、Spring Cloud Sleuth 自动埋点

Spring Cloud Sleuth 是 Spring 官方提供的分布式追踪方案，最大的特点是**引入依赖即自动生效**，几乎零代码入侵。

### 引入依赖

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-sleuth</artifactId>
</dependency>
```

只需这一个依赖，Sleuth 就会自动完成以下事情：

- 自动生成 TraceId 和 SpanId
- 通过 HTTP Header 跨服务传递 （B3 Propagation 协议）
- 在日志中自动注入追踪信息

### 日志注入效果

引入 Sleuth 后，每条日志会自动带上格式： `[appName, TraceId, SpanId, export]`

```apache
2026-09-16 10:30:45.123 INFO [order-service,5f3a2b1c8d4e6f7a,5f3a2b1c8d4e6f7a,false] --- 用户下单成功, userId: 10086
// appName=order-service 服务名
// TraceId=5f3a2b1c... 全局追踪ID
// SpanId=5f3a2b1c... 当前Span ID
// export=false 是否已上报Zipkin
```

这意味着—— **你不需要改一行业务代码，所有微服务的日志就已经被 TraceId 串联起来了**。用 TraceId 在日志平台搜索，一次请求的完整路径一目了然。

### TraceId 的跨服务传递

Sleuth 使用 _B3 Propagation_ 协议，通过 HTTP Header 自动传递追踪上下文：

```makefile
// 发起HTTP请求时，Sleuth自动注入以下Header
X-B3-TraceId:      5f3a2b1c8d4e6f7a
X-B3-SpanId:       9a8b7c6d5e4f3a2b
X-B3-ParentSpanId: 5f3a2b1c8d4e6f7a
X-B3-Sampled:      1
```

下游服务收到请求后，Sleuth 自动提取这些 Header，延续同一个 TraceId，并生成新的 SpanId。**整个过程对业务代码完全透明。**

💡 **开发技巧：**在本地调试时，可以通过  `logging.pattern.level`  配置将 TraceId 打印在控制台每条日志前。配合 grep TraceId，快速过滤同一个请求的所有日志。

## 三、搭建 Zipkin Server

Zipkin 是 Twitter 开源的分布式追踪系统，负责**收集、存储和可视化** Sleuth 上报的 Span 数据。

### 三种部署方式

| 方式 | 命令 / 操作 | 适用场景 |
| --- | --- | --- |
| ** Docker ** |  `docker run -d -p 9411:9411 openzipkin/zipkin`  | 最推荐，一行启动 |
| ** Java Jar ** |  `java -jar zipkin-server-2.24.0-exec.jar`  | 不依赖Docker |
| ** IDE集成 ** | Spring Boot配置  `@EnableZipkinServer`  | 开发环境 |

### Docker 一键启动

```apache
# 拉取并启动 Zipkin，默认使用内存存储
docker run -d \
  --name zipkin-server \
  -p 9411:9411 \
  openzipkin/zipkin
# 访问：http://localhost:9411
```

启动后访问  `http://localhost:9411` ，你就能看到 Zipkin 的 Web UI。

### 微服务接入 Zipkin

在每个微服务的 pom.xml 中添加 Zipkin 客户端依赖：

```xml
<!-- pom.xml — 在每个微服务中添加 -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-zipkin</artifactId>
</dependency>
```

application.yml 配置：

```apache
# application.yml
spring:
  application:
    name: order-service
  zipkin:
    base-url: http://localhost:9411
    sender:
      type: web      # 使用HTTP上报（默认）
  sleuth:
    sampler:
      probability: 1.0  # 开发环境 100% 采样
```

### Zipkin UI 核心功能

打开 Zipkin 界面，你会看到三个核心功能：

- 服务列表 ：展示所有上报追踪数据的微服务，可按服务名筛选
- 依赖图 ：展示服务间的调用关系拓扑图，一眼看清系统架构
- 调用链详情 ：点击某条 Trace，进入 瀑布图 （Waterfall Timeline），展示每个 Span 的起点、终点和耗时

### 调用链瀑布图

在 Zipkin 中选择一条 Trace，你会看到类似这样的瀑布图：

```sql
TraceId: 5f3a2b1c8d4e6f7a  |  总耗时: 287ms
|---- order-service: POST /api/order     [287ms]
|     |---- user-service: GET /user/10086    [45ms]
|     |     |---- user-db: SELECT user        [12ms]
|     |     |---- redis: GET user:cache       [3ms]
|     |---- inventory-service: POST /deduct   [120ms]
|     |     |---- inventory-db: UPDATE stock  [98ms]
|     |---- payment-service: POST /pay        [65ms]
|     |     |---- payment-db: INSERT pay      [32ms]
```

**一眼就能看出：**库存服务消耗 120ms，是最慢的环节；其中数据库 UPDATE 操作占了 98ms——这就是瓶颈所在。

## 四、Sleuth + Zipkin 完整实战

### 项目结构

```bash
project/
├── eureka-server/        # 注册中心（端口 8761）
├── gateway-service/      # 网关（端口 8080）
├── order-service/        # 订单服务（端口 8101）
├── user-service/         # 用户服务（端口 8102）
└── inventory-service/    # 库存服务（端口 8103）
```

### 订单服务完整代码

以  `order-service`  为例，展示完整的集成代码：

```typescript
// pom.xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-sleuth</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-zipkin</artifactId>
</dependency>
// application.yml
server:
  port: 8101
spring:
  application:
    name: order-service
  zipkin:
    base-url: http://localhost:9411
  sleuth:
    sampler:
      probability: 1.0
// OrderController.java
@RestController
@RequestMapping("/api/order")
public class OrderController {
    @Autowired
    private RestTemplate restTemplate;
    @PostMapping
    public String createOrder(@RequestBody Order order) {
        // RestTemplate 自动传播 TraceId
        String user = restTemplate.getForObject(
            "http://user-service/api/user/" + order.getUserId(),
            String.class);
        restTemplate.postForObject(
            "http://inventory-service/api/inventory/deduct",
            order.getItems(), String.class);
        return "订单创建成功: " + order.getId();
    }
}
```

核心要点：使用 _RestTemplate_ 发起 HTTP 请求时，Sleuth 会自动在 Header 中注入 TraceId/SpanId；使用 _Feign_ 同样自动支持，无需额外配置。

**注意：**如果你用的是  `RestTemplate` ，必须通过  `@Bean`  注入到 Spring 容器中（加  `@LoadBalanced` ），直接用  `new RestTemplate()`  不会自动传播 TraceId。

## 五、自定义 Span 与 Tag —— 精准定位慢调用

自动埋点只能追踪 HTTP 调用级别的耗时。如果你想**定位到具体方法**的执行时间，需要创建自定义 Span。

### 方式一：@NewSpan 注解

```typescript
// 最简单的方式：给方法加 @NewSpan
@NewSpan("calculate-discount")
public BigDecimal calculateDiscount(Order order) {
    // ... 折扣计算逻辑
    return discount;
}
```

### 方式二：Tracer 手动创建（更灵活）

```java
@Autowired
private Tracer tracer;
public void placeOrder(Order order) {
    // 创建自定义 Span
    Span span = tracer.nextSpan()
        .name("place-order")
        .start();
    // 添加 Tag：记录业务参数
    span.tag("orderId", order.getId());
    span.tag("userId", order.getUserId().toString());
    span.tag("amount", order.getTotalAmount().toString());
    try (Tracer.SpanInScope ws = tracer.withSpanInScope(span)) {
        // 业务逻辑
        doInventoryCheck(order);
        doPayment(order);
        span.event("订单处理完成");
    } catch (Exception e) {
        span.tag("error", e.getMessage());
        span.error(e);
        throw e;
    } finally {
        span.end();
    }
}
```

在 Zipkin 中查看这条 Trace 时，你会看到一个名为  `place-order`  的独立 Span，上面携带了  `orderId` 、 `userId` 、 `amount`  等 Tag。**出问题时，通过 Tag 可以快速筛选出特定用户或订单的调用链。**

💡 **自定义 Span 最佳实践：**1. **粒度适中**：不要给每个方法都加 Span，只对关键业务节点（下单、支付、发送通知）创建2. **标签命名规范**：使用  `entity.field`  格式，如  `order.id` 、 `user.mobile` 3. **记录异常**：在 catch 块中调用  `span.error(e)` ，异常会直接显示在 Zipkin 中4. **避免循环中建 Span**：for 循环内创建 Span 会导致 Span 数量爆炸，影响性能

## 六、链路追踪进阶 —— 采样策略与性能优化

链路追踪本身会带来一定的性能开销（创建 Span、序列化、HTTP 上报）。在生产环境的高并发场景下，**全量采样不可取**。

### 采样策略对比

| 维度 | 全量采样（1.0） | 概率采样（0.1） | 限速采样 |
| --- | --- | --- | --- |
| ** 数据量 ** | 100% 请求 | 随机 10% 请求 | 每秒 N 条 |
| ** 性能开销 ** | 较高（2~5% CPU） | 很低（

```apache
# 开发环境：全量采样
spring:
  sleuth:
    sampler:
      probability: 1.0
# 生产环境：10% 采样
spring:
  sleuth:
    sampler:
      probability: 0.1
```

**生产环境建议：**采样率设为  `0.1` （10%）是最常见的设置。如果 QPS 超过 1 万，建议进一步降低到  `0.01` （1%）并使用消息队列异步上报，避免 Zipkin Server 成为瓶颈。

## 七、Sleuth/Zipkin vs 其他方案

链路追踪领域不止 Sleuth + Zipkin 一种方案，不同团队有不同选择：

| 维度 | Sleuth+Zipkin | SkyWalking | Pinpoint | Jaeger |
| --- | --- | --- | --- | --- |
| ** 侵入性 ** | 需引入依赖 | Java Agent，无侵入 | Java Agent，无侵入 | 需引入SDK |
| ** 上报协议 ** | HTTP/Kafka | gRPC | Thrift | UDP/HTTP |
| ** 存储后端 ** | MySQL/ES/Cassandra | ES/H2/MySQL | HBase | ES/Cassandra |
| ** UI体验 ** | 简洁，瀑布图直观 | 功能最丰富 | 调用链最详细 | 现代化UI |
| ** 社区活跃 ** | Spring 生态 | Apache 顶级项目 | 韩国 Naver | CNCF 毕业项目 |
| ** 适用场景 ** | Spring Cloud 项目 | 中大型项目 | 超大规模集群 | 云原生/K8s |

**选型建议：**如果你的项目是 Spring Cloud 生态、规模在几十个服务以内， `Sleuth + Zipkin`  足够好用。如果服务规模超过 100 个，或者不想改代码，推荐 _SkyWalking_（Java Agent 零侵入，自动监控 JVM、数据库、MQ）。超大规模（500+服务）考虑 Pinpoint。

## 下期预告

**第十六课：分布式配置中心——Apollo深度解析**配置热更新、灰度发布、权限管理 —— 携程开源的配置中心到底有多强？如何让几百个微服务在同一秒完成配置切换？Apollo 的设计哲学和最佳实践，下周揭晓。

**回复「链路追踪」获取：**1. 本课完整 Docker Compose 配置（一键启动 Zipkin + ES）2. 3 个微服务完整示例源码（订单-用户-库存）3. Zipkin 采样配置最佳实践 PDF4. SkyWalking vs Zipkin 选型指南（含性能测试数据）

💜 架构师之路 · 技术交流群

你是否也遇到过「线上故障排查花了一天，最后发现是库存服务慢」的无奈？加入交流群，和 2000+ 架构师一起探讨链路追踪、日志分析、性能调优的实战经验。

### 下周预告：第十六课 · 分布式配置中心 Apollo

配置的「热更新」是怎么做到的？Apollo 的设计哲学和架构剖析

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247484085&idx=1&sn=8686ef15d8a51af4dccd4dd4a834edea&chksm=f39a7be2c4edf2f4efe563f6e6a28c8a58bd12a3fccbb38e9ef28401cfeae7a6e843af13b4f6
