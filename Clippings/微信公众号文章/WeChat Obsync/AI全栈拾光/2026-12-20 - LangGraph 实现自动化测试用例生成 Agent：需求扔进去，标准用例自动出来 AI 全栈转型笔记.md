---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484670&idx=1&sn=8437397424ff08cda007c4c0a54fc9bb&chksm=f0cbbbcdc7bc32db038994e4a3eb840d5144e3ebb9fc16a4ccd8a3604b0430e86e03dfea4896"
title: "LangGraph 实现自动化测试用例生成 Agent：需求扔进去，标准用例自动出来 | AI 全栈转型笔记"
account: "AI全栈拾光"
published_at: "2026-12-20 09:06:00"
saved_at: "2026-12-25 09:00:28"
sync_id: "art_f47203ec8f054191a1e8b73d54209ada"
parse_status: "ok"
---

# LangGraph 实现自动化测试用例生成 Agent：需求扔进去，标准用例自动出来 | AI 全栈转型笔记

AI全栈转型·业务实战篇

做项目这么多年，写测试用例一直是件又重要又磨人的事。

每次需求迭代，主流程、边界值、异常场景、回归校验，零零散散要写几十条；需求稍微改一点，用例又要跟着补一遍。机械重复的活特别多，真正花精力设计的复杂场景，反而容易被挤占时间。

这段时间我基于 LangGraph 搭了一个测试用例生成 Agent：把需求文档或者功能描述扔进去，它自动按标准格式生成用例，覆盖正常路径、边界条件、异常输入三大类，输出可以直接导入用例管理工具。测试同学只需要在此基础上审核、补充业务细节，不用从零开始一条条写。

这篇把完整的实现思路和代码分享出来，逻辑和咱们人工写用例的流程是对齐的，拿来就能改成贴合自己团队规范的版本。

![](附件资源/LangGraph%20实现自动化测试用例生成%20Agent：需求扔进去，标准用例自动出来%20AI%20全栈转型笔记/img_1.png)

## 一、先定边界：辅助生成初稿，不是替代测试

先把定位说清楚。这个 Agent 不是要替代测试工作，而是做初稿自动化生成，和咱们用代码生成器搭项目骨架是一个思路：基础体力活自动化，人专注在更有价值的地方。

### 它适合干的事

- 常规功能的主流程用例生成
- 常见边界值、异常输入场景的补充
- 回归测试用例的初稿梳理
- 按团队模板统一格式化输出

### 它不适合直接用的场景

- 强业务背景、依赖深层业务规则的复杂场景
- 需要结合历史业务数据的专项测试用例
- 性能、安全这类专项测试用例

简单说就是：标准化、重复性的用例交给它生成，需要业务理解、需要设计感的复杂场景，还是要人来把控。两者配合，效率提升最明显。

## 二、整体设计：四步走，完全对应人工写用例的思路

整个流程我是照着自己写用例的习惯拆的，一共四步，每一步只干一件事，和人工撰写逻辑一一对应：

- 需求解析 ：先读明白需求，提炼出功能点、前置条件、输入输出范围
- 主流程用例生成 ：先写正常路径的用例，覆盖核心功能
- 边界异常补充 ：补边界值、异常输入、非法操作、异常分支
- 格式化输出 ：按团队标准模板整理，标注用例级别、前置条件、预期结果

拆成单步节点的好处很明显：哪一步生成得不好，就单独优化那一步的提示词，不用动其他逻辑，调试起来特别省心。

![](附件资源/LangGraph%20实现自动化测试用例生成%20Agent：需求扔进去，标准用例自动出来%20AI%20全栈转型笔记/img_2.png)

## 三、实战实现：LangGraph 多节点落地

### 第一步：定义状态

把生成过程中的所有中间信息都存在状态里，字段和咱们平时的用例表字段基本对应。

```python
from typing import TypedDict, List

class TestCaseState(TypedDict):
    requirement: str           # 原始需求描述
    feature_points: str        # 提炼出的功能点
    main_cases: List[str]      # 主流程用例
    edge_cases: List[str]      # 边界异常用例
    case_level: str            # 用例级别
    final_cases: str           # 最终格式化用例
```

### 第二步：逐个实现节点

**节点 1：需求解析**

先把自然语言的需求，拆解成清晰的功能点、前置条件和约束范围，避免后面生成的用例跑偏。

```perl
def generate_main_cases_node(state: TestCaseState):
    prompt = f"""
    根据功能点，生成主流程测试用例。
    每条用例包含：用例名称、前置条件、操作步骤、预期结果。
    只覆盖正常路径，至少生成5条。

    功能点：{state['feature_points']}
    """
    result = llm.invoke(prompt).content.strip().split("\n\n")
    return {"main_cases": result}
```

**节点 2：生成主流程用例**

基于提炼后的功能点，先生成正常路径的用例，对应咱们写的“正向用例”。

```perl
def generate_main_cases_node(state: TestCaseState):
    prompt = f"""
    根据功能点，生成主流程测试用例。
    每条用例包含：用例名称、前置条件、操作步骤、预期结果。
    只覆盖正常路径，至少生成5条。

    功能点：{state['feature_points']}
    """
    result = llm.invoke(prompt).content.strip().split("\n\n")
    return {"main_cases": result}
```

**节点 3：补充边界异常用例**

主流程写完，再专门补边界值、异常输入、非法操作这类反向用例，对应咱们写的“反向用例”。

```perl
def generate_edge_cases_node(state: TestCaseState):
    prompt = f"""
    基于下面的功能点，补充边界值和异常场景测试用例。
    覆盖：空值、超长输入、非法字符、越界数值、异常操作。
    每条用例包含：用例名称、前置条件、操作步骤、预期结果。
    至少生成8条。

    功能点：{state['feature_points']}
    """
    result = llm.invoke(prompt).content.strip().split("\n\n")
    return {"edge_cases": result}
```

**节点 4：格式化整理**

最后把两类用例合并，按团队标准模板整理好，标注用例等级，方便直接导入用例管理工具。

```perl
def format_cases_node(state: TestCaseState):
    all_cases = state["main_cases"] + state["edge_cases"]

    prompt = f"""
    把下面的测试用例整理成标准格式，统一编号，标注用例级别：高/中/低。
    输出格式：
    用例编号 | 用例名称 | 级别 | 前置条件 | 操作步骤 | 预期结果

    用例列表：
    {chr(10).join(all_cases)}
    """
    result = llm.invoke(prompt).content.strip()
    return {"final_cases": result}
```

### 第三步：串成完整流程图

```python
from langgraph.graph import StateGraph, END

workflow = StateGraph(TestCaseState)

# 注册节点
workflow.add_node("parse", parse_requirement_node)
workflow.add_node("main_cases", generate_main_cases_node)
workflow.add_node("edge_cases", generate_edge_cases_node)
workflow.add_node("format", format_cases_node)

# 连线
workflow.set_entry_point("parse")
workflow.add_edge("parse", "main_cases")
workflow.add_edge("main_cases", "edge_cases")
workflow.add_edge("edge_cases", "format")
workflow.add_edge("format", END)

app = workflow.compile()
```

### 运行测试

```bash
result = app.invoke({
    "requirement": "用户登录功能，支持手机号+密码登录，密码错误5次锁定账号15分钟。"
})

print(result["final_cases"])
```

![](附件资源/LangGraph%20实现自动化测试用例生成%20Agent：需求扔进去，标准用例自动出来%20AI%20全栈转型笔记/img_3.png)

运行之后会输出规整的表格格式用例，主流程、边界异常都覆盖到了，简单调整一下就能直接用。

## 四、落地的几点实际经验

### 1. 一定要套上团队自己的用例模板

每个团队的用例规范、字段、分级标准都不一样。不要用通用模板，把你们现有的用例格式、示例写进提示词里，生成出来的内容可以直接导入系统，不用再手动改格式。

### 2. 支持需求文档导入

可以扩展一下，接入文档加载能力，支持直接上传 Word、Markdown 格式的需求文档，不用手动粘贴需求描述。和咱们之前讲的文档加载能力打通就行，实现起来很简单。

### 3. 生成后必须人工审核

这是底线。Agent 只能覆盖通用场景，业务相关的细节、隐藏的规则、历史遗留逻辑，它是不知道的。生成的用例必须经过测试同学审核补充，才能正式入库。

### 4. 沉淀业务专属用例库

把团队历史上的经典用例、高频踩坑点，整理成示例喂给 Agent。用得越久，生成的用例就越贴合你们的业务习惯，准确率也会越来越高。

## 五、可以继续扩展的方向

### 1. 对接用例管理平台

生成完直接同步到 TestLink、禅道这类用例管理工具，不用手动导入导出，完全融入现有工作流。

### 2. 代码变更自动生成回归用例

对接代码仓库，根据代码变更范围，自动生成对应的回归测试用例，迭代的时候特别实用。

### 3. 结合自动化测试框架

生成用例的同时，自动生成对应的自动化测试脚本骨架，测试同学只需要补细节，效率再提一档。

## 结尾

总的来说，这个工具最实在的价值，就是把写用例里最机械、最重复的那部分工作自动化了。

它不会让你不用写用例，但能帮你把基础框架搭好、把常见场景补全，让你把精力放在业务逻辑、复杂场景设计这些真正考验能力的地方。和研发效能提升的思路一模一样：工具做体力活，人做决策和设计。

到这里，我们已经落地了好几个业务场景的 Agent：智能工单、代码审查、数据分析、测试用例生成。

但相信你也能感觉到：Agent 写出来不难，难的是知道它跑得好不好、哪一步出了问题、怎么量化效果、怎么持续优化。这就需要一套完整的可观测与评估体系。

下一篇我们就正式进入 LangSmith 实战：从链路追踪、调试排障，到效果评估、线上监控，一步步把 Agent 从“ 能跑” 变成 “可观测、可度量、可迭代” 的生产级服务。

我会持续分享 AI 转型相关学习内容，如果感兴趣，可以点赞 + 关注我。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484670&idx=1&sn=8437397424ff08cda007c4c0a54fc9bb&chksm=f0cbbbcdc7bc32db038994e4a3eb840d5144e3ebb9fc16a4ccd8a3604b0430e86e03dfea4896
