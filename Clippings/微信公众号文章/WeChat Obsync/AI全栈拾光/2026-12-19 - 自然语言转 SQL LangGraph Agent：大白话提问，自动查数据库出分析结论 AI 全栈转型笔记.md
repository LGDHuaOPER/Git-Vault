---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484660&idx=1&sn=08761854c414ecc5b47abdbc2088c4ce&chksm=f0cbbbc7c7bc32d1848f10dfa32a26655bd9806019d0e3d4101fe524d59ba9f541d60b0aee6f"
title: "自然语言转 SQL LangGraph Agent：大白话提问，自动查数据库出分析结论 | AI 全栈转型笔记"
account: "AI全栈拾光"
published_at: "2026-12-19 09:06:00"
saved_at: "2026-12-19 09:40:09"
sync_id: "art_777e26fa5e0b4acca1a7d78ca4d05ea2"
parse_status: "ok"
---

# 自然语言转 SQL LangGraph Agent：大白话提问，自动查数据库出分析结论 | AI 全栈转型笔记

AI 全栈转型·业务实战篇

做开发的朋友应该都有类似经历：业务方隔三差五来找数据，“帮我拉一下上周的订单量” “各个品类的销量排行是什么” “新用户转化率多少”。问题都不复杂，但每次都要手写 SQL、查库、整理结果，零零碎碎特别占精力。

这段时间我基于 LangGraph 搭了一个轻量的数据分析 Agent：用户用大白话提问，它自动生成 SQL、查询数据库、整理成带结论的分析结果。简单的统计、查询、报表类需求，基本能自助完成，不用每次都走人工提数流程。

这篇把完整的实现思路和代码分享出来，整体逻辑和咱们人工查数的流程完全一致：理解需求→写SQL→校验语法→执行查询→整理结论。拿来就能改改对接自己的业务库，把重复劳动交出去。

![](附件资源/自然语言转%20SQL%20LangGraph%20Agent：大白话提问，自动查数据库出分析结论%20AI%20全栈转型笔记/img_1.png)

## 一、先定边界：辅助提效，不是替代

先把适用范围说清楚，它定位是自助查询助手，用来消化 80% 的简单、标准化数据需求，不是要替代数据分析师。

### 适合用的场景

- 日常经营数据查询：订单量、销售额、用户数、转化率
- 简单维度统计：按品类、按时间、按地区分组汇总
- 排行类查询：销量 Top10、用户活跃度排行
- 固定报表类：日报、周报核心指标自动生成

### 不建议直接用的场景

- 特别复杂的多表关联、多层嵌套查询
- 涉及敏感数据、核心财务数据的查询
- 需要深度业务解读、趋势预测的分析

和之前所有 Agent 的定位一致：工具负责标准化、重复性的工作，人负责复杂判断和业务解读，两者配合效率最高。

## 二、整体设计：五步走，和人工查数逻辑一致

整个流程完全模拟人工查数的步骤，拆成五个节点，每一步只干一件事，出了问题也好定位。

- 需求理解 ：把用户的大白话需求，拆解成查询目标、统计维度、筛选条件
- 生成 SQL ：根据表结构和需求，生成对应的查询 SQL
- SQL 校验 ：检查语法是否正确、是否有权限访问对应表、有没有危险操作
- 执行查询 ：连接数据库执行 SQL，拿到查询结果
- 生成结论 ：把表格数据翻译成自然语言的分析结论，给出关键信息

拆成单步节点的好处很明显：哪一步出问题都能单独调试、单独优化，比一步生成到底的黑盒可控得多。

![](附件资源/自然语言转%20SQL%20LangGraph%20Agent：大白话提问，自动查数据库出分析结论%20AI%20全栈转型笔记/img_2.png)

## 三、实战实现：LangGraph 多节点落地

### 第一步：定义状态

把查询全流程用到的信息都存在状态里，和咱们平时写查询接口的参数、返回值结构差不多。

```python
from typing import TypedDict

class NL2SQLState(TypedDict):
    user_query: str          # 用户自然语言问题
    table_schema: str        # 表结构说明
    parsed_intent: str       # 解析后的查询意图
    generated_sql: str       # 生成的SQL
    sql_valid: bool          # SQL是否校验通过
    error_msg: str           # 校验/执行错误信息
    query_result: str        # 查询结果
    final_analysis: str      # 最终分析结论
```

### 第二步：逐个实现节点

**节点 1：需求解析**

先把模糊的自然语言，整理成清晰的查询目标，减少后面生成 SQL 的偏差。

```python
def parse_intent_node(state: NL2SQLState):
    prompt = f"""
    请解析用户的数据查询需求，整理成：查询目标、统计维度、筛选条件。
    不要生成SQL，只做需求拆解。

    用户需求：{state['user_query']}
    可用表结构：{state['table_schema']}
    """
    result = llm.invoke(prompt).content.strip()
    return {"parsed_intent": result}
```

**节点 2：生成 SQL**

基于解析后的需求和表结构，生成对应的查询语句。

```python
def generate_sql_node(state: NL2SQLState):
    prompt = f"""
    根据查询需求和表结构，生成正确的SQL查询语句。
    只返回SQL代码，不要其他解释。
    只允许SELECT查询，禁止任何增删改操作。

    表结构：{state['table_schema']}
    查询需求：{state['parsed_intent']}
    """
    sql = llm.invoke(prompt).content.strip()
    # 去掉可能的markdown代码块标记
    sql = sql.replace("```sql", "").replace("```", "").strip()
    return {"generated_sql": sql}
```

**节点 3：SQL 校验节点**

这一步很重要，是安全的第一道闸门。既检查语法，也检查权限和风险。

```python
def validate_sql_node(state: NL2SQLState):
    sql = state["generated_sql"]

    # 基础安全校验：只允许SELECT，禁止危险关键字
    forbidden = ["insert", "delete", "update", "drop", "alter", "truncate"]
    lower_sql = sql.lower()
    for word in forbidden:
        if word in lower_sql:
            return {
                "sql_valid": False,
                "error_msg": f"禁止执行{word}操作，仅支持查询。"
            }

    # 表权限校验：只允许访问白名单内的表
    allowed_tables = ["orders", "users", "products"]
    has_valid_table = any(t in lower_sql for t in allowed_tables)
    if not has_valid_table:
        return {
            "sql_valid": False,
            "error_msg": "查询包含未授权的表，请调整查询范围。"
        }

    # 语法校验可以接入SQL解析工具，这里简化处理
    return {"sql_valid": True, "error_msg": ""}
```

真实落地建议接入专业的 SQ L解析库做语法校验，再加一层权限控制，双重保险。

**节点 4：执行查询节点**

校验通过后，连接数据库执行查询。这里用模拟数据演示，真实环境替换成自己的数据库连接即可。

```python
def execute_query_node(state: NL2SQLState):
    if not state["sql_valid"]:
        return {"query_result": ""}

    # 真实场景这里替换成数据库查询逻辑
    # import sqlite3
    # conn = sqlite3.connect("your_db.db")
    # cursor = conn.execute(state["generated_sql"])
    # result = cursor.fetchall()

    # 模拟查询结果
    mock_result = """
    日期        | 订单量 | 销售额
    2026-12-01  | 128   | 25600
    2026-12-02  | 156   | 31200
    2026-12-03  | 142   | 28400
    """
    return {"query_result": mock_result}
```

**节点 5：生成分析结论**

把干巴巴的表格数据，翻译成带总结的自然语言结论，用户不用自己看数找重点。

```python
def analyze_result_node(state: NL2SQLState):
    if not state["sql_valid"]:
        return {"final_analysis": f"查询失败：{state['error_msg']}"}

    prompt = f"""
    根据查询结果，给出简洁的分析结论，提炼3个核心数据点。
    口语化表达，不要堆砌数据，重点讲趋势和结论。

    查询需求：{state['user_query']}
    查询结果：
    {state['query_result']}
    """
    analysis = llm.invoke(prompt).content.strip()
    return {"final_analysis": analysis}
```

### 第三步：串成完整流程图

```python
from langgraph.graph import StateGraph, END

workflow = StateGraph(NL2SQLState)

# 注册节点
workflow.add_node("parse_intent", parse_intent_node)
workflow.add_node("generate_sql", generate_sql_node)
workflow.add_node("validate_sql", validate_sql_node)
workflow.add_node("execute_query", execute_query_node)
workflow.add_node("analyze", analyze_result_node)

# 连线
workflow.set_entry_point("parse_intent")
workflow.add_edge("parse_intent", "generate_sql")
workflow.add_edge("generate_sql", "validate_sql")

# 校验不通过直接出结果，通过了就执行查询
workflow.add_conditional_edges(
    "validate_sql",
    lambda s: "execute_query" if s["sql_valid"] else "analyze",
    {"execute_query": "execute_query", "analyze": "analyze"}
)
workflow.add_edge("execute_query", "analyze")
workflow.add_edge("analyze", END)

app = workflow.compile()
```

### 运行测试

```python
# 先定义表结构说明，越详细生成的SQL越准
table_info = """
表 orders：订单表
字段：order_id, user_id, product_id, amount, create_time, status
表 users：用户表
字段：user_id, username, register_time, region
表 products：商品表
字段：product_id, product_name, category, price
"""

result = app.invoke({
    "user_query": "12月前三天每天的订单量和销售额是多少",
    "table_schema": table_info
})

print(result["final_analysis"])
```

![](附件资源/自然语言转%20SQL%20LangGraph%20Agent：大白话提问，自动查数据库出分析结论%20AI%20全栈转型笔记/img_3.png)

运行后会直接输出整理好的分析结论，附带核心数据和趋势判断，不用自己对着表格找重点。

## 四、落地必做的安全防护

直接把数据库开放给自然语言查询，安全是第一位的。这几个防护措施一定要做，和咱们平时做数据接口的安全思路是一致的。

### 1. 账号权限最小化

专门给 Agent 用一个数据库账号，只给 SELECT 权限，只能查指定的表，连核心敏感表的权限都不要开。和咱们做业务系统的账号权限最小化原则一样。

### 2. SQL 白名单+关键字黑名单

除了校验 SELECT 之外，还要限制可查询的表、可执行的函数。聚合函数、排序、分页可以放开，存储过程、系统表、文件操作这类一律禁止。

### 3. 超时 + 限流

给查询加超时时间，防止慢查询把库拖垮；同时加调用频率限制，避免短时间大量请求压垮数据库。和接口限流、SQL 超时的思路是对应的。

### 4. 复杂查询自动转人工

识别到多表复杂关联、子查询嵌套太多的情况，直接转人工处理，不要硬生成 SQL。生成的 SQL 越复杂，出错概率越高，与其查错数据，不如交给人来写。

## 五、可以继续优化的方向

### 1. 接入业务指标词典

把公司里统一的指标定义、统计口径整理成词典，喂给 Agent。避免 “订单量” “下单量” “成交量” 这类口径不一致的问题，生成的 SQL 准确率会高很多。

### 2. 增加纠错机制

如果 SQL 执行报错，把错误信息返回给模型，让它自动修正 SQL 再重试一次。简单的语法错误、字段名错误，大多一次就能修正过来。

### 3. 沉淀常用查询模板

把高频使用的查询做成模板，用户问类似问题直接套用模板，不用每次重新生成 SQL。既快又准，还能减少模型调用成本。

### 4. 对接 BI 系统

可以直接对接公司现有的 BI 工具，查询结果自动生成图表，输出完整的数据报告，体验会更完整。

## 结尾

总的来说，这个工具最实在的价值，就是把日常重复的提数工作自动化。

它不一定能处理特别复杂的分析，但 80% 的日常简单查询都能自助完成，省下的时间可以用来做更有价值的数据分析和业务支持。本质上还是那个思路：机械重复的事交给工具，人专注在判断和决策上。

下一篇我们继续业务实战，做一个和研发流程结合的：自动化测试用例生成 Agent。根据需求文档自动生成测试用例、覆盖常见场景，把测试同学从重复的用例编写里解放一部分精力。

我会持续分享 AI 转型相关学习内容，如果感兴趣，可以点赞 + 关注我。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484660&idx=1&sn=08761854c414ecc5b47abdbc2088c4ce&chksm=f0cbbbc7c7bc32d1848f10dfa32a26655bd9806019d0e3d4101fe524d59ba9f541d60b0aee6f
