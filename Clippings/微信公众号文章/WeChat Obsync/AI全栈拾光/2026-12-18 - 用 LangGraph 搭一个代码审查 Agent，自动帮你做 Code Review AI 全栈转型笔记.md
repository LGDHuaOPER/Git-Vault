---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484648&idx=1&sn=00b380a1f4ddb871eb8aa9dfa9401704&chksm=f0cbbbdbc7bc32cd5aff1e1fcbfe249281774f27977e236a42769de1b9cd8ab78c6defa0dbcc"
title: "用 LangGraph 搭一个代码审查 Agent，自动帮你做 Code Review | AI 全栈转型笔记"
account: "AI全栈拾光"
published_at: "2026-12-18 09:06:00"
saved_at: "2026-12-18 09:08:09"
sync_id: "art_e7c18bd2d86d46acb0e72923c8c1c5c6"
parse_status: "ok"
---

# 用 LangGraph 搭一个代码审查 Agent，自动帮你做 Code Review | AI 全栈转型笔记

AI全栈转型·业务实战篇

做开发这么多年，Code Review 一直是件又重要又耗精力的事。

团队里新人多的时候，命名不规范、边界没处理、异常没捕获这类基础问题反复出现，每次评审都要花大量时间抠细节，真正该重点关注的架构设计、逻辑合理性，反而容易被淹没。

这段时间我基于 LangGraph 搭了一个简易的代码审查 Agent，专门用来做初审扫雷：基础规范、常见坑、潜在 bug 这类机械性的检查，交给它先过一遍，给出修改建议；人工再审的时候，就可以把精力放在逻辑、架构、业务合理性这些更有价值的地方。

这篇把完整的实现思路和代码分享出来，和咱们日常做 CR 的思路完全对齐，拿来就能改改用到自己团队里。

![](附件资源/用%20LangGraph%20搭一个代码审查%20Agent，自动帮你做%20Code%20Review%20AI%20全栈转型笔记/img_1.png)

## 一、先定定位：辅助审查，不是替代人工

先把边界说清楚。这个 Agent 不是要替代人工评审，而是做第一道自动化筛查，和咱们用 Lint 工具、静态扫描工具的定位差不多，只是能力更灵活、能给出自然语言的修改建议。

它主要负责这几类事：

- 检查代码规范、命名风格、格式问题
- 识别常见的低级错误：空指针、边界遗漏、异常没捕获
- 给出基础的性能、安全建议
- 整理成结构化的评审报告，标注问题等级和修改建议

真正的业务逻辑、架构设计、算法合理性，还是要靠人来审。把机械重复的活交出去，人工专注在高价值的判断上，整体评审效率能提升不少。

## 二、五个核心审查维度

我按日常评审的习惯，把检查项拆成了五个维度，每个维度各有侧重，和团队里的评审清单基本对应：

- 代码规范 ：命名是否清晰、格式是否统一、注释是否完整、有没有魔法值、重复代码
- 潜在缺陷 ：边界条件处理、空值判断、异常捕获、资源释放、数组越界
- 性能建议 ：不必要的循环、冗余查询、可以优化的字符串拼接、大对象处理
- 安全风险 ：SQL 注入风险、敏感信息泄露、输入未校验、不安全的函数调用
- 最佳实践 ：可复用的逻辑是否可以抽离、有没有更简洁的写法、是否符合团队通用规范

每个维度审查完，都会给出「问题等级」（严重 /警告 /建议）和具体的修改意见，最后统一汇总成完整报告。

## 三、实战实现：三步式审查节点

整体用 LangGraph 拆成三个节点，单步职责清晰，后面加维度、改规则也方便。

### 第一步：先定义状态

```python
from typing import TypedDict, List

class CodeReviewState(TypedDict):
    code_content: str          # 待审查的代码
    language: str            # 代码语言：python/javascript等
    review_dimensions: List[str]  # 审查维度
    dimension_results: dict    # 每个维度的审查结果
    final_report: str          # 最终汇总报告
```

### 第二步：三个核心节点

**节点 1：预处理节点**

先做基础校验和格式化，判断代码语言、提取关键信息，避免脏输入直接进审查。

```cs
def preprocess_node(state: CodeReviewState):
    code = state["code_content"].strip()

    # 简单判断语言，也可以传参指定
    if not state.get("language"):
        if code.startswith("def ") or "import " in code:
            language = "python"
        else:
            language = "javascript"
    else:
        language = state["language"]

    # 默认五个维度都查
    dimensions = state.get("review_dimensions", [
        "代码规范", "潜在缺陷", "性能建议", "安全风险", "最佳实践"
    ])

    return {
        "code_content": code,
        "language": language,
        "review_dimensions": dimensions,
        "dimension_results": {}
```

**节点 2：分项审查节点**

这是核心节点，按维度逐项审查。可以串行逐个维度查，也可以并行执行，我这里用串行实现，逻辑更直观。

```python
from langchain_core.prompts import ChatPromptTemplate

REVIEW_PROMPT_TEMPLATE = """
你是资深代码评审工程师，请从【{dimension}】维度审查下面的{language}代码。

要求：
1. 只针对当前维度给出问题和建议
2. 每个问题标注等级：严重 / 警告 / 建议
3. 说明问题位置和修改建议
4. 没有问题就说"本维度无明显问题"
5. 分点输出，简洁明了

待审查代码：
{code}

"""

def review_by_dimension_node(state: CodeReviewState):
    results = {}
    code = state["code_content"]
    lang = state["language"]

    llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

    for dim in state["review_dimensions"]:
        prompt = ChatPromptTemplate.from_template(REVIEW_PROMPT_TEMPLATE)
        chain = prompt | llm
        result = chain.invoke({
            "dimension": dim,
            "language": lang,
            "code": code
        }).content.strip()
        results[dim] = result

    return {"dimension_results": results}
```

如果追求速度，也可以把五个维度拆成并行节点，同时审查，总耗时等于最慢的那一个，和咱们之前讲的并行多 Agent 思路一致。

**节点 3：汇总报告节点**

把各维度的结果整理成一份结构化的最终评审报告，方便阅读和存档。

```cs
def summarize_report_node(state: CodeReviewState):
    dim_results = state["dimension_results"]

    # 拼接成完整报告
    report_parts = ["# 代码审查报告\n"]
    for dim, content in dim_results.items():
        report_parts.append(f"## {dim}")
        report_parts.append(content)
        report_parts.append("")

    report_parts.append("---")
    report_parts.append("> 本报告为AI自动初审结果，关键逻辑请人工复核。")

    final_report = "\n".join(report_parts)
    return {"final_report": final_report}
```

### 第三步：串成完整流程图

```python
from langgraph.graph import StateGraph, END

workflow = StateGraph(CodeReviewState)

workflow.add_node("preprocess", preprocess_node)
workflow.add_node("review", review_by_dimension_node)
workflow.add_node("summarize", summarize_report_node)

workflow.set_entry_point("preprocess")

workflow.add_edge("preprocess", "review")
workflow.add_edge("review", "summarize")
workflow.add_edge("summarize", END)

app = workflow.compile()
```

### 运行测试

```python
test_code = """
def calculate_total(price_list):
    total = 0
    for p in price_list:
        total += p
    return total
"""

result = app.invoke({
    "code_content": test_code,
    "language": "python"
})

print(result["final_report"])
```

运行之后就能得到一份分维度的结构化审查报告，有问题等级、有修改建议，直接就能用。

![](附件资源/用%20LangGraph%20搭一个代码审查%20Agent，自动帮你做%20Code%20Review%20AI%20全栈转型笔记/img_2.png)

## 四、落地的几点实际经验

### 1. 一定要加上团队自定义规则

通用审查只能查普遍问题，真正贴合团队的，是你们自己的编码规范。

可以把团队的编码规范、最佳实践、踩过的坑，整理成提示词加进去，审查出来的建议会更贴合实际，不会出现 “建议没错但不符合我们团队习惯” 的情况。

### 2. 严重等级要和流程挂钩

建议把「严重」级别的问题和 CI 流程绑定，提交代码自动拦截；「警告」和「建议」级别作为参考，不强制修改。和咱们静态扫描工具的分级思路一样，有松有紧，不会因为太严反而没人用。

### 3. 别让它审查核心业务逻辑

业务规则、算法逻辑、架构设计这类需要理解业务背景的内容，不要交给 Agent 审。它适合做的是标准化、机械化的检查，把人从重复劳动里解放出来，而不是替代人的判断。

### 4. 敏感代码注意数据安全

内部核心代码、涉密逻辑，尽量用本地部署的开源模型来跑审查，不要直接传到第三方大模型里。和咱们代码安全管理的原则一致，要守住底线。

## 五、可以继续扩展的方向

### 1. 接入 Git，直接审提交记录

可以扩展成自动拉取 Merge Request 的代码变更，自动生成审查评论，直接集成到现有的研发流程里，不用手动贴代码。

### 2. 增量审查，只看变更部分

不用每次审查整个文件，只针对本次修改的代码行做审查，速度更快，也不会反复提历史遗留问题。

### 3. 积累团队问题库

把历史评审中反复出现的问题、团队特有的规范，沉淀成规则库，越用越贴合团队习惯，准确率也会越来越高。

## 结尾

总的来说，这个代码审查 Agent，本质上就是把咱们日常评审里机械重复的部分，自动化了。

它不会让你不用做 Code Review，但能帮你把 80% 的基础问题先筛出来，让你把精力放在真正需要判断力、需要业务理解的地方。和这些年研发效能提升的思路一模一样：工具做体力活，人做决策。

下一篇我们继续业务实战，做一个更实用的：自然语言转 SQL 数据分析 Agent。用户用大白话提问，自动生成 SQL、查数据库、返回分析结论，不用每次都等数据同学拉数。

我会持续分享 AI 转型相关学习内容，如果感兴趣，可以点赞 + 关注我。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484648&idx=1&sn=00b380a1f4ddb871eb8aa9dfa9401704&chksm=f0cbbbdbc7bc32cd5aff1e1fcbfe249281774f27977e236a42769de1b9cd8ab78c6defa0dbcc
