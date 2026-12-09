---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247483818&idx=1&sn=5eaff6cfba8eb0ff12b7d493cf171d5f&chksm=f39a78fdc4edf1eba7c4757a63fdf6e7ea2e9207dacda03e87b231757f09b6c084788dcf099e"
title: "第五课：Spring Boot自动装配原理——面试必考题"
account: "从CRUD到架构师"
published_at: "2026-07-10 08:06:00"
saved_at: "2026-12-04 09:11:21"
sync_id: "art_5cd4057dc7c94db2b60d1b23f422389a"
parse_status: "ok"
---

# 第五课：Spring Boot自动装配原理——面试必考题

❤️ 面试宝典

# 第五课：Spring Boot自动装配原理——面试必考题

发布于 2026-07-10 ｜ 预计阅读 9 分钟 ｜ 面试不再慌，答案都在这里

**🎯 本课目标**1. 能一句话说清 Spring Boot 自动装配的底层原理2. 搞懂 @SpringBootApplication 这个注解背后藏了什么3. 理解 spring.factories 和 AutoConfiguration 的加载机制4. 学会手写一个自定义的 Starter

## Q1：什么是 Spring Boot 的自动装配？

**答：**自动装配（Auto-Configuration）是 Spring Boot 最核心的特性。它根据你引入的**依赖**和**配置**，自动帮你创建和配置 Spring 容器中的 Bean——你不需要写一行 XML 或 Java Config。

举个例子：只要在 pom.xml 中加了  `spring-boot-starter-web` ，Spring Boot 就自动配置好了 DispatcherServlet、嵌入式 Tomcat、Jackson 序列化……你什么都不用做。

💡 **面试一句总结：**「Spring Boot 通过 @EnableAutoConfiguration 注解，利用 SpringFactoriesLoader 扫描 classpath 下所有 META-INF/spring.factories 文件，加载其中声明的自动配置类，再根据条件注解（@Conditional）决定哪些配置生效。」

## Q2：@SpringBootApplication 到底干了什么？

**答：**它是一个**组合注解**，等价于以下三个注解的合并：

```typescript
@SpringBootConfiguration // ≈ @Configuration
@EnableAutoConfiguration // 自动装配核心
@ComponentScan // 组件扫描
public @interface SpringBootApplication{ }
```

其中  `@EnableAutoConfiguration`  是自动装配的**入口**。它内部又组合了  `@Import(AutoConfigurationImportSelector.class)` ，这个 Selector 就是扫描 spring.factories 的关键。

## Q3：自动装配的执行流程是怎样的？

**答：**可以用一张流程图概括：

![](附件资源/第五课：Spring%20Boot自动装配原理——面试必考题/img_1.png)

## Q4：spring.factories 文件长什么样？

**答：**以  `spring-boot-autoconfigure`  这个 jar 为例，打开它的 spring.factories：

```apache
# Auto Configure
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration,\
org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration,\
org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration,\
org.springframework.boot.autoconfigure.data.redis.RedisAutoConfiguration,\
# ... 省略 100+ 个配置类
```

每个 AutoConfiguration 类上都有各种  `@Conditional`  注解来决定是否生效：

```kotlin
@Configuration
@ConditionalOnClass(RedisOperations.class)    // 只有引入 Redis 依赖才生效
@ConditionalOnMissingBean(RedisConnectionFactory.class)  // 没有自定义时才创建
public class RedisAutoConfiguration {
    @Bean
    public RedisTemplate<?,?> redisTemplate(...) { ... }
}
```

⚠️ **注意：**Spring Boot 3.x 之后，自动配置的注册方式改为了  `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`  文件，不再是 spring.factories。面试时提这一点能加分！

## Q5：如何手写一个自定义 Starter？

**答：**分四步走——这是面试里展示实力的大杀器：

- 创建 autoconfigure 模块： 写一个 AutoConfiguration 类，用 @Bean 声明要自动创建的 Bean
- 加条件注解： 用 @ConditionalOnClass、@ConditionalOnProperty 控制生效条件
- 注册配置类： 在 META-INF/spring.factories（Spring Boot 2.x）或 .imports 文件（3.x）中声明
- 创建 Starter 模块： pom.xml 引入 autoconfigure 模块和所有必要依赖

```java
// 一个最简单的自定义 Starter
@Configuration
@ConditionalOnClass(MyService.class)
@EnableConfigurationProperties(MyProperties.class)
public class MyAutoConfiguration {
    @Bean
    @ConditionalOnMissingBean
    public MyService myService(MyProperties props) {
        return new MyService(props.getPrefix());
    }
}
```

## Q6：Spring Boot 2.x 和 3.x 在自动装配上有什么变化？

| 维度 | Spring Boot 2.x | Spring Boot 3.x |
| --- | --- | --- |
| 注册文件 | META-INF/spring.factories | META-INF/spring/...AutoConfiguration.imports |
| 自动配置注解 | @Configuration + spring.factories | @AutoConfiguration（新注解） |
| JDK 要求 | Java 8+ | Java 17+ |
| 底层框架 | Spring Framework 5 | Spring Framework 6 |

🎯 **面试加分金句：**「自动装配的本质是**约定优于配置**——Spring Boot 根据你引入的依赖和默认约定，自动完成配置。但你可以通过自定义 Bean 或配置文件覆盖任何自动配置。」

下次课：**《第六课：Spring Cloud 微服务核心组件面试题》**——Nacos、Gateway、Feign、Sentinel，一站式搞定微服务面试。

**💬 今日讨论**这道自动装配题你在面试中遇到过吗？留言区回忆一下当时的回答，我帮你优化到让面试官眼前一亮。

·

**📖 获取完整题库：**后台回复「**自动装配**」，获取本课知识点速查卡片 + Spring Boot 自动装配源码导读 + 自研 Starter 完整示例项目。

💬 加入面试备战群，一起冲！

你被问到过 Spring Boot 自动装配吗？面经分享出来！进群和战友们一起刷题、模拟面试，早日上岸！欢迎加入「从CRUD到架构师」面试交流群

**👉 点击下方菜单「联系我」→ 扫码添加 → 备注「进群」**

### ❤️ 面试宝典 · 每周五更新

关注「从CRUD到架构师」，面试不再慌下周：Spring Cloud 微服务核心组件面试题深度解析！

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247483818&idx=1&sn=5eaff6cfba8eb0ff12b7d493cf171d5f&chksm=f39a78fdc4edf1eba7c4757a63fdf6e7ea2e9207dacda03e87b231757f09b6c084788dcf099e
