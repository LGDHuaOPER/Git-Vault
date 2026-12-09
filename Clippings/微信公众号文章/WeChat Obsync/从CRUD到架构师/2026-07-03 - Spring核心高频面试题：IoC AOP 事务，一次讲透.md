---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247483783&idx=1&sn=adf1676a62ec482f8995ef655d46a17d&chksm=f39a78d0c4edf1c6eba546abe788713c7104dfc35732d8896bced7a4ab8328ad4448ee4ea9ed"
title: "Spring核心高频面试题：IoC/AOP/事务，一次讲透"
account: "从CRUD到架构师"
published_at: "2026-07-03 08:06:00"
saved_at: "2026-12-04 09:11:01"
sync_id: "art_4bee367d3b79435b8f5222b72c204b48"
parse_status: "ok"
---

# Spring核心高频面试题：IoC/AOP/事务，一次讲透

❤️ 面试宝典 · 第四课

# Spring核心高频面试题：IoC/AOP/事务，一次讲透

发布时间：2026-07-04  |  阅读约 12 分钟  |  从CRUD到架构师

**🎯 本课覆盖考点**IoC 与 DI 的本质区别 / Bean 完整生命周期 12 阶段循环依赖三级缓存原理 / AOP 实现机制（JDK动态代理 vs CGLIB）Spring事务传播行为 7 种 + 失效场景 / @Autowired vs @ResourceFactoryBean vs BeanFactory / Spring 用到了哪些设计模式

Java 面试，Spring 是必考——几乎是第三轮技术面的重点。很多同学用了三五年 Spring Boot，但底层原理一问就卡壳。这节课把所有高频考点拆开揉碎。

Q1：IoC 和 DI 有什么区别？

**IoC（控制反转）**是思想，把对象的创建权从程序员手里交给 Spring 容器。**DI（依赖注入）**是 IoC 的具体实现方式——容器在创建 Bean 时，自动把依赖的对象注入进去。一句话：_IoC 是目的，DI 是手段_。还有个"依赖查找（DL）"也是 IoC 的实现，但很少用。

Q2：讲一下 Bean 的生命周期

完整 12 个阶段，面试能说出关键几步就过关：① 实例化（反射调用构造器） → ② 属性赋值（DI） → ③ 各种 Aware 接口回调 → ④ **BeanPostProcessor.postProcessBeforeInitialization** → ⑤ InitializingBean.afterPropertiesSet → ⑥ init-method → ⑦ **BeanPostProcessor.postProcessAfterInitialization（AOP 在这里！）** → ⑧ 容器中正常使用 → ⑨ DisposableBean.destroy → ⑩ destroy-method。💡 **加分点**：能说出 AOP 是在 postProcessAfterInitialization 阶段通过动态代理生成代理对象，直接加分。

Q3：Spring 怎么解决循环依赖？

**答案：三级缓存**。一级缓存（singletonObjects）：完全初始化好的单例 Bean二级缓存（earlySingletonObjects）：提前暴露的 Bean（未完成属性注入）三级缓存（singletonFactories）：生成代理对象的工厂**流程**：A 创建 → 发现依赖 B → B 创建 → B 发现依赖 A → 从三级缓存取出 A 的工厂 → 放入二级缓存 → B 拿到 A 的引用完成初始化 → A 拿到 B 完成初始化。💡 **加分点**：必须单例 + 构造器注入不能解决（因为实例化阶段就卡住了）+ 三级缓存的存在主要不是为了循环依赖而是为了 AOP 代理。

Q4：AOP 的实现原理？JDK 动态代理和 CGLIB 有什么区别？

**JDK 动态代理**：基于接口，Proxy + InvocationHandler，目标类必须实现接口。**CGLIB**：基于继承，生成目标类的子类，不能代理 final 类和方法。Spring Boot 2.x 默认用 CGLIB（因为不需要强制写接口），但可以通过  `spring.aop.proxy-target-class=false`  切回 JDK 代理。💡 **加分点**：说出 Spring 5.x 之后，代理对象构造器会执行两次（CGLIB 调用父类构造器），官方推荐把业务逻辑放方法里，不要在构造器里做初始化。

## Spring 事务传播行为 7 种

| 传播行为 | 当前有事务 | 当前无事务 |
| --- | --- | --- |
| ** REQUIRED ** （默认） | 加入当前事务 | 新建事务 |
| REQUIRES_NEW | ** 挂起 ** 当前，新建事务 | 新建事务 |
| SUPPORTS | 加入当前事务 | 非事务运行 |
| NOT_SUPPORTED | 挂起当前，非事务运行 | 非事务运行 |
| MANDATORY | 加入当前事务 | ** 抛异常 ** |
| NEVER | ** 抛异常 ** | 非事务运行 |
| ** NESTED ** | 嵌套事务（savepoint） | 新建事务 |

Q5：Spring 事务什么时候会失效？

**经典 5 大失效场景：**① **本类方法自调用**：this.method() 不走代理，最常踩坑② 方法非 public：CGLIB 代理只能拦截 public③ 异常被 catch 吞掉了：事务只回滚 RuntimeException 和 Error④ 数据库引擎不支持事务：MyISAM 不支持⑤ 多线程调用：事务绑定在 ThreadLocal，新线程拿不到

Q6：@Autowired 和 @Resource 的区别

**@Autowired**：Spring 的注解，**默认按类型**注入，配合 @Qualifier 可以按名称。**@Resource**：JDK 的注解（javax.annotation），**默认按名称**，找不到名称再按类型。💡 面试官爱问：如果有多个实现类怎么办？—— @Qualifier 指定名称 / @Primary 标记首选 / 注入 List 收集所有实现。

Q7：BeanFactory 和 FactoryBean 的区别

**BeanFactory**：Spring IoC 容器的顶层接口，负责管理和生产 Bean。**FactoryBean**：一个特殊的 Bean，它的  `getObject()`  方法可以自定义 Bean 的创建逻辑（如 MyBatis 的 Mapper 接口代理对象就是通过 MapperFactoryBean 生成的）。💡 记忆技巧：BeanFactory 结尾是「工厂」→ 是个工厂；FactoryBean 结尾是「Bean」→ 它本身是个 Bean，但能生产别的 Bean。

Q8：Spring 用了哪些设计模式？

**至少说出 5 个：**①**单例模式**：默认 scope=singleton②**工厂模式**：BeanFactory / ApplicationContext③**代理模式**：AOP 底层④**模板方法**：JdbcTemplate、RestTemplate⑤**观察者模式**：ApplicationListener 事件机制⑥**适配器模式**：HandlerAdapter（Spring MVC）⑦**策略模式**：InstantiationStrategy💡 不要把 10 个全背，挑熟悉的 5 个能举出 Spring 中的具体例子即可。

## 面试速记口诀

🎯 IoC 管生，DI 管养；三级缓存解循环；JDK 代理要接口，CGLIB 靠继承；事务失效五件套，自调用排第一。

下次课：**《Spring Boot 自动装配原理》**——@SpringBootApplication 那行代码到底做了多少事？

**📖 获取完整题库：**后台回复「**Spring面试**」，获取 Spring 面试题完整版（15道）+ Bean 生命周期图 + 循环依赖流程图 + AOP 代理选择决策树。

💬 加入面试备战群，一起上岸！

最近在面 Spring 相关的岗位？想模拟面试对答案？欢迎加入「从CRUD到架构师」面试交流群大家互相分享面经、讨论高频考点，一起拿下 Offer

**👉 点击下方菜单「联系我」→ 扫码添加 → 备注「进群」**

### ❤️ 面试宝典 · 每周五更新

关注「从CRUD到架构师」，每期拆解一类高频面试题下一课：Spring Boot 自动装配原理

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247483783&idx=1&sn=adf1676a62ec482f8995ef655d46a17d&chksm=f39a78d0c4edf1c6eba546abe788713c7104dfc35732d8896bced7a4ab8328ad4448ee4ea9ed
