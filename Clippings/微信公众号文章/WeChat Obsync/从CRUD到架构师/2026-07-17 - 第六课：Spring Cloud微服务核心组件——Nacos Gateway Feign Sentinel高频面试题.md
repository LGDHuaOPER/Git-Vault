---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247483853&idx=1&sn=f6b40084f98f260b6e59ef8a42242949&chksm=f39a789ac4edf18c124f1584ea97a84f1cd5ac1ad0c22da9ec730079da413fa229f6408249b1"
title: "第六课：Spring Cloud微服务核心组件——Nacos/Gateway/Feign/Sentinel高频面试题"
account: "从CRUD到架构师"
published_at: "2026-07-17 08:08:00"
saved_at: "2026-12-04 09:11:37"
sync_id: "art_0b122e67169a4a7ca5d5fb0eb98f584a"
parse_status: "ok"
---

# 第六课：Spring Cloud微服务核心组件——Nacos/Gateway/Feign/Sentinel高频面试题

❤️ 面试宝典

# 第六课：Spring Cloud微服务核心组件——Nacos/Gateway/Feign/Sentinel高频面试题

发布于 2026-07-17 ｜ 预计阅读 12 分钟 ｜ 面试不再慌，答案都在这里

**🎯 本课目标**① 掌握 Nacos 注册中心 + 配置中心的核心原理与面试高频问题
② 理解 Gateway 网关的路由、过滤器、限流机制
③ 搞懂 OpenFeign 的负载均衡、超时重试机制
④ 掌握 Sentinel 限流熔断降级的核心概念与配置

![](附件资源/第六课：Spring%20Cloud微服务核心组件——Nacos%20Gateway%20Feign%20Sentinel高频面试题/img_1.png)

## Q1：Nacos 和 Eureka 的区别是什么？

**答：**这道题考察你对注册中心选型的理解。核心差异有三点：

| 对比维度 | Nacos | Eureka |
| --- | --- | --- |
| CAP 模型 | AP + CP（可切换） | AP |
| 健康检查 | 主动检查（支持TCP/HTTP/MySQL） | 心跳续约（客户端主动） |
| 配置管理 | ✅ 内置，支持动态刷新 | ❌ 需要配合 Config Server |
| 控制台 | 功能完善，支持可视化管理 | 简单 |
| 服务实例类型 | 临时实例 + 持久实例 | 只有临时实例 |

💡 **面试加分点：**Nacos 临时实例采用心跳续约（类似 Eureka），持久实例采用主动健康检查。服务宕机时，临时实例会自动剔除，持久实例标记为不健康但保留在注册列表中，适合不能随意下线的服务（如数据库节点）。

## Q2：Nacos 配置中心如何实现配置的动态刷新？

**答：**分三步理解：

- 客户端长轮询 ：Nacos 客户端每 30 秒发起一次长轮询请求，询问配置是否变更（服务端挂起请求，有变更立即返回）
- MD5 比较 ：客户端本地缓存配置的 MD5，服务端返回最新 MD5，不一致则触发刷新
- @RefreshScope ：Bean 上加  `@RefreshScope`  注解，配置变更时该 Bean 会被销毁重建，注入最新值

```kotlin
// 启用动态刷新的配置 Bean
@RestController
@RefreshScope  // 配置变更时自动刷新
public class ConfigController {
    @Value("${order.timeout:30}")
    private int orderTimeout;
    @GetMapping("/timeout")
    public String getTimeout() {
        return "当前超时配置：" + orderTimeout + "秒";
    }
}
```

## Q3：Gateway 的过滤器链是怎么工作的？

**答：**Gateway 的过滤器分两类：

- GlobalFilter ：全局过滤器，对所有路由生效（鉴权、日志、限流通常在这里）
- GatewayFilter ：局部过滤器，只对特定路由生效（AddRequestHeader、RewritePath 等）

执行顺序由  `Ordered`  接口的  `getOrder()`  决定，**数字越小优先级越高**，Pre 阶段从小到大，Post 阶段从大到小（类似洋葱模型）。

```typescript
// 自定义全局鉴权过滤器
@Component
public class AuthGlobalFilter implements GlobalFilter, Ordered {
    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String token = exchange.getRequest().getHeaders().getFirst("Authorization");
        if (token == null) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }
        return chain.filter(exchange);  // 通过，继续执行后续过滤器
    }
    @Override
    public int getOrder() { return -100; }  // 优先级最高
}
```

## Q4：OpenFeign 的超时和重试机制是什么？

**答：**Feign 的超时配置有两层：

```apache
# application.yml
spring:
  cloud:
    openfeign:
      client:
        config:
          default:               # 全局默认配置
            connectTimeout: 2000  # 连接超时 2s
            readTimeout: 5000     # 读取超时 5s
          order-service:         # 针对特定服务的配置（优先级更高）
            connectTimeout: 1000
            readTimeout: 3000
```

⚠️ **重试陷阱**：Feign 默认不重试（Retryer.NEVER_RETRY），如果开启重试，**POST 接口必须做幂等处理**，否则重试会导致重复下单等严重问题！

💡 **面试加分点：**Feign 底层的负载均衡由 LoadBalancer（Spring Cloud 3.x）实现，默认轮询策略。可以通过配置  `@LoadBalancerClient`  自定义策略（随机、权重、最少连接数等）。

## Q5：Sentinel 的限流、熔断、降级有什么区别？

**答：**三个概念经常被混淆，记住这个类比：

- 🚦 限流 （Flow Control）：红绿灯——控制流量进入速率，超过阈值直接拒绝/排队
- 🔌 熔断 （Circuit Breaker）：跳闸保险丝——下游服务异常率过高时，主动断开链路，快速失败
- 🪂 降级 （Degrade）：备用方案——熔断/超时后，执行兜底逻辑（如返回缓存数据/默认值）

| 维度 | 限流 | 熔断 | 降级 |
| --- | --- | --- | --- |
| 触发条件 | QPS / 并发数超阈值 | 异常率/慢调用率超阈值 | 熔断打开时执行 |
| 目的 | 保护服务不被压垮 | 防止故障扩散 | 保证基本可用 |
| 恢复方式 | 流量降下来自动恢复 | 半开探测 → 关闭 | 上游服务恢复后关闭 |

## Q6：Spring Cloud 各组件高频速查

| 组件 | 作用 | 常问考点 |
| --- | --- | --- |
| Nacos | 注册中心 + 配置中心 | AP vs CP、长轮询、@RefreshScope |
| Gateway | API 网关 | 过滤器执行顺序、限流实现 |
| OpenFeign | 声明式 HTTP 客户端 | 超时配置、重试幂等问题 |
| Sentinel | 流量控制、熔断降级 | 限流 vs 熔断 vs 降级区别 |
| Seata | 分布式事务 | AT/TCC/SAGA 三种模式 |
| LoadBalancer | 客户端负载均衡 | 轮询策略、自定义策略 |

下次课：**《第七课：分布式事务——Seata AT/TCC/SAGA全解析》**——面试必考的分布式事务题，彻底搞懂三种模式的适用场景和实现原理。

**💬 今日讨论**
你们公司用的是哪个微服务注册中心？Nacos、Eureka 还是 Consul？面试被问到过这道题吗？留言区说说你的面试经历。

.

**📖 获取完整题库：**后台回复「**Spring Cloud**」，获取《Spring Cloud 高频面试题 TOP 30 + 答题模板 + 架构图速查》PDF。

💬 加入面试备战群，一起冲！

Spring Cloud 微服务是大厂面试必考方向，进群一起刷高频题！
欢迎加入「从CRUD到架构师」面试交流群
大家互相分享面经、讨论高频考点，一起上岸！

**👉 点击下方菜单「联系我」→ 扫码添加 → 备注「进群」**

### ❤️ 面试宝典 · 每周五更新

关注「从CRUD到架构师」，面试不再慌
下周：分布式事务 Seata 全解析，AT/TCC/SAGA 一次搞懂！

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247483853&idx=1&sn=f6b40084f98f260b6e59ef8a42242949&chksm=f39a789ac4edf18c124f1584ea97a84f1cd5ac1ad0c22da9ec730079da413fa229f6408249b1
