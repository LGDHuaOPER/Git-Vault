---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247483771&idx=1&sn=144774f7f68ba40855457fa53a6a1edf&chksm=f39a782cc4edf13a3c8f9a38f0ba76d2c04f6aa0195c14d280e0d2f1a78c9ee7e03a0a3aa05d"
title: "AI辅助代码Debug与优化：让AI当你的Code Review搭档"
account: "从CRUD到架构师"
published_at: "2026-06-30 08:06:00"
saved_at: "2026-12-03 23:48:00"
sync_id: "art_28132691baee4d9eaf3dc874a409bcfb"
parse_status: "ok"
---

# AI辅助代码Debug与优化：让AI当你的Code Review搭档

💚 AI编程实战 · 第三课

# AI辅助代码Debug与优化：让AI当你的Code Review搭档

发布时间：2026-07-01  |  阅读约 10 分钟  |  从CRUD到架构师

**🎯 本课学习目标**① 学会用 AI 定位空指针、并发 Bug、性能瓶颈
② 掌握 AI 代码 Review 的标准 Prompt 模板
③ 用 AI 辅助 SQL 优化和缓存策略设计
④ 实战：一段烂代码从诊断到修复的完整流程

前两课我们学会了 Copilot 写代码、Cursor 对话式编程。但 AI 更大的价值其实是**帮你看代码——找 Bug、做 Review、做优化**。这节课教你把 AI 从「打字员」升级为「资深技术搭档」。

## 一、AI Debug 的正确打开方式

### 1.1 直接复制报错信息？太低效了

很多人 debug 的操作就是把报错堆栈往对话框一扔——AI 只能猜。高效的 AI Debug 需要你提供**四件套**：

| 要素 | 说明 | 示例 |
| --- | --- | --- |
| 📋 代码片段 | 出错的方法或类（不是整个文件） | 贴出  `transfer()`  方法 |
| 💥 报错信息 | 完整的异常栈（不要只贴第一行） |  `NullPointerException at Line 42`  |
| 🎯 预期行为 | 你希望这段代码做什么 | "转账后两个账户余额应该变化" |
| 🔄 触发条件 | 什么操作触发的（输入/并发/特定数据） | "并发转账时偶发，单线程正常" |

### 1.2 实战：追查一个线上空指针

来，这是一段有问题的代码：

```typescript
public class OrderService {
    public String getReceiverCity(Order order) {
        return order.getAddress().getCity();
    }
}
```

线上报  `NullPointerException` ，用刚才的四件套给 AI：

```css
// 👇 这样发给 AI
这段代码线上报 NPE：order.getAddress().getCity()
- 预期：返回收货城市名
- 报错：NullPointerException at getReceiverCity Line 3
- 订单有时 address 字段为 null（用户没填收货地址）
请帮我用 Optional + 默认值的方式修复，并列出其他可能的修复方案。
```

AI 会给你几种方案：

```typescript
// 方案一：Optional（推荐）
public String getReceiverCity(Order order) {
    return Optional.ofNullable(order)
        .map(Order::getAddress)
        .map(Address::getCity)
        .orElse("未填写");
}
// 方案二：传统判空（简单场景够用）
public String getReceiverCity(Order order) {
    if (order == null || order.getAddress() == null) {
        return "未填写";
    }
    return order.getAddress().getCity();
}
```

💡 **关键技巧**：不要只问"怎么修"，加上"列出其他可能的修复方案"——AI 会帮你做方案对比，提升你的技术判断力。

## 二、AI 代码 Review 模板

把一个 PR 里的改动丢给 AI，用这个模板：

```markdown
// AI Code Review Prompt 模板（直接复制用）
请帮我 Review 以下代码，从这几个维度给反馈：
1. 逻辑正确性：边界条件、空值处理、异常情况
2. 安全性：SQL注入、XSS、敏感信息泄露
3. 性能：不必要的循环、重复查询、内存浪费
4. 可读性：命名是否清晰、有没有过度设计
5. 并发安全：是否有线程安全问题
对每个问题标注严重程度（🔴严重 🟡建议 🟢优化），
并给出具体的修改建议和代码示例。
```

⚠️ **注意隐私**：不要直接把包含敏感数据的生产代码贴给公开 AI！脱敏或用本地模型（如 CodeGemma/Qwen-Coder）是更好的选择。

## 三、用 AI 做性能优化

### 3.1 识别慢 SQL

```sql
// 典型的问题 SQL
SELECT * FROM orders o
JOIN users u ON o.user_id = u.id
WHERE o.status = 'PAID'
AND u.created_at > '2025-01-01'
ORDER BY o.amount DESC;
```

把这条 SQL 和表结构（脱敏后）发给 AI，加上这句：

```sql
这条 SQL 执行 3.2 秒，两张表各 100 万行，请分析瓶颈并给出索引建议。
```

AI 会告诉你： `orders.status`  和  `users.created_at`  各建一个索引， `orders.amount`  如果经常排序也建一个——组合索引  `(status, amount)`  效果更好。

### 3.2 发现 N+1 查询问题

```java
// ❌ N+1 问题：循环里查数据库
List<Order> orders = orderDao.findAll();
for (Order o : orders) {
    User user = userDao.findById(o.getUserId()); // 1 条 SQL × N 次!
    o.setUserName(user.getName());
}
```

把这段代码扔给 AI，问「怎么改成一条 SQL 查完」，你会学到  `JOIN`  或者  `IN (id1, id2, ...)`  批量查询的写法。

## 四、实战案例：一段烂代码的完整救赎

#### 原始代码（3 个问题：重复查库 / 可读性差 / 没有事务）

```java
public void processOrder(Long orderId) {
    Order order = orderDao.findById(orderId);
    if (order.getStatus().equals("NEW")) {
        orderDao.updateStatus(orderId, "PROCESSING");
        User user = userDao.findById(order.getUserId());
        int discount = 0;
        if (user.getLevel() > 3) discount = 10;
        if (user.getLevel() > 5) discount = 20;
        // ... 后面还有 50 行
        Order order2 = orderDao.findById(orderId); // 😱 又查一次
        order2.setDiscount(discount);
        orderDao.update(order2);
    }
}
```

#### AI 优化后：

```java
@Transactional  // ✅ 加事务
public void processOrder(Long orderId) {
    Order order = orderDao.findByIdWithUser(orderId);  // ✅ JOIN 一把查完
    OrderStatus status = OrderStatus.valueOf(order.getStatus());
    if (status != OrderStatus.NEW) {
        throw new OrderException("订单状态不允许操作");
    }
    order.setStatus(OrderStatus.PROCESSING);
    order.setDiscount(calculateDiscount(order.getUser())); // ✅ 提取方法
    orderDao.update(order);
}
private int calculateDiscount(User user) {  // ✅ 单一职责
    if (user == null) return 0;
    if (user.getLevel() > 5) return 20;
    if (user.getLevel() > 3) return 10;
    return 0;
}
```

🎯 AI 不是消灭 Bug 的魔法——它给你的是**另一种思路**。最终理解为什么改、改了什么，这个学习过程才是你自己的积累。

## 本课小结

- Debug 四件套： 代码 + 报错 + 预期 + 触发条件
- Code Review 用模板，五个维度全覆盖
- 性能调优让 AI 帮你找索引、改 N+1
- 永远要理解 AI 给的代码，不要盲信

下次课：**《AI 辅助写单元测试》**——让 AI 帮你写测试，从此告别"这段代码我不敢改"。

**📖 获取本课资料：**后台回复「**AIDebug**」，获取 AI Code Review 完整模板 + 10 大常见 Bug 诊断 Prompt + 本课实战代码。

💬 加入 AI 编程交流群，一起提升效率！

你的 AI 提示词总是不灵？想学更多实战技巧？
欢迎加入「从CRUD到架构师」AI编程交流群
大家一起分享 AI Debug 经验，互相学习

**👉 点击下方菜单「联系我」→ 扫码添加 → 备注「进群」**

### 💚 AI编程实战 · 每周二更新

关注「从CRUD到架构师」，让 AI 成为你的超级助手
下一课：AI 辅助写单元测试 —— 从此告别不安

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY4NTAxMTAwMA%3D%3D&mid=2247483771&idx=1&sn=144774f7f68ba40855457fa53a6a1edf&chksm=f39a782cc4edf13a3c8f9a38f0ba76d2c04f6aa0195c14d280e0d2f1a78c9ee7e03a0a3aa05d
