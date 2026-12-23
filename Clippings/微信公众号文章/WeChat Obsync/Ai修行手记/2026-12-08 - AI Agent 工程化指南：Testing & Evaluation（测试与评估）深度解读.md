---
source_url: "https://mp.weixin.qq.com/s?__biz=MzkwOTAxOTY4Nw%3D%3D&mid=2247485444&idx=1&sn=5fa785ad48da2d6cdfba3957dd4f8b74&chksm=c0c0574cf7b7de5a028741d972dd8995b62e58c14f03bfffd9ab537937b9e8b5fd70bf134e07"
title: "AI Agent 工程化指南：Testing & Evaluation（测试与评估）深度解读"
account: "Ai修行手记"
published_at: "2026-12-08 07:19:17"
saved_at: "2026-12-15 00:56:39"
sync_id: "art_a9d61d959cc6417eb315ac6b7f105a07"
parse_status: "ok"
---

# AI Agent 工程化指南：Testing & Evaluation（测试与评估）深度解读

# 概述

如果说前面的部分（工具架构、上下文管理、沙箱隔离）解决的是「如何让 Agent **能干活**」，那么第十二部分「测试与评估」要回答的是一个更尖锐、也更容易被忽视的问题：**你怎么知道一个 Agent 干得「好」？**

在传统的软件工程里，这件事很简单——写一堆单元测试，跑一遍，绿了就发布。但 Agent 不一样：它的核心是一个**概率性的大模型**，同一个输入每次可能给出不同的输出，还会自主决定调用什么工具、以什么顺序调用。你没法再用「输入 A 必然等于输出 B」的断言去卡它。

这一部分要解决的，正是围绕「如何衡量 Agent 能力」的三件事：

- 基准测试（Benchmarks） ：业界有哪些公认的「考卷」？它们各自考什么、谁考得最好？
- 测试策略（Testing Strategies） ：在自己的项目里，怎么给工具、给 Agent 循环、给整个系统分层写测试？
- 生产环境评估（Evals in Production） ：Agent 上线后，该盯哪些指标才知道它健康不健康？

这一部分的核心洞察可以一句话概括：**评估 Agent 不能靠一套测试，而要分三层——先用公开基准（Benchmarks）横向比能力，再用分层测试（单元 / 集成 / Eval 套件）守住自己的代码质量，最后用生产指标（Production Evals）持续监控真实表现。** 三者缺一不可。

## 摘要内容

### 一、Benchmarks（基准测试）：Agent 世界的「统一考卷」

**基准测试（Benchmark）** 是业界公认的、用来横向比较不同 Agent 或模型能力的标准化「考卷」。就像学生要参加高考、程序员要刷 LeetCode 一样，一个 Agent 强不强，先让这些权威榜单说了算。

原文给出了一张 2026 年的主流基准测试对照表：

| 基准测试（Benchmark） | 它考什么 | 2026 年的领先者 |
| --- | --- | --- |
| ** SWE-bench Verified ** | 修复真实的 GitHub 议题（issue） | SWE-agent + Claude（74% 以上） |
| ** HumanEval ** | 代码生成 | 各类模型（95% 以上） |
| ** WebArena ** | 网页浏览任务 | Stagehand、browser-use |
| ** WebVoyager ** | 网页自动化 | Skyvern 2.0（85.85%） |
| ** GAIA ** | 通用 AI 助手能力 | OpenClaw、Hermes |
| ** AgentBench ** | 多样化的 Agent 任务 | 基于 LangGraph 的 Agent |

下面逐个解释这些「考卷」到底在考什么：

- SWE-bench Verified ：这是目前 含金量最高 的编码 Agent 基准。它拿真实的 GitHub 仓库里真实被报告的 bug（issue）给 Agent 去做，看它能不能像人类开发者一样把问题修好。领先的是 SWE-agent 配合 Claude 模型，解决率超过 74% ——这意味着每 100 个真实 bug，它能修好 74 个以上。这个数字在几年前是不可想象的。
- HumanEval ：最经典的 代码生成 基准，给一段自然语言描述，让模型写出能通过的函数。如今顶尖模型的正确率已经能做到 95% 以上 ，说明「单函数代码生成」这件事对大模型来说已经基本被攻克。
- WebArena ：考的是 Agent 操作网页 完成任务的能力（比如在一个模拟的电商标牌网站里下单、查订单）。这一赛道表现突出的是 Stagehand 和 browser-use 这类浏览器自动化 Agent。
- WebVoyager ：更进一步的 网页自动化 基准，任务更复杂、更接近真实上网场景。领先者是 Skyvern 2.0，得分 85.85% 。
- GAIA （General AI Assistants，通用 AI 助手基准）：考的是一类助手能否完成需要推理、检索、多步协作的真实问题。 OpenClaw、Hermes 在这类通用任务上表现优异。
- AgentBench ：一个 覆盖多种任务类型 的综合性 Agent 评测集，用来检验 Agent 在不同场景下的泛化能力。原文指出 基于 LangGraph 构建的 Agent 在这类多样化任务上表现突出。

**怎么读这张表**：它其实告诉你两件事。第一，**没有万能的 Agent**——擅长修代码bug的（SWE-bench）不一定擅长网页自动化（WebVoyager），选 Agent 要看它在你关心的那个榜单上的成绩。第二，**每个基准都对应一类真实能力**，你可以把它们当成「能力地图」：想评估编码就测 SWE-bench / HumanEval，想评估网页操作就测 WebArena / WebVoyager，想评估通用助手能力就测 GAIA。

### 二、Testing Strategies（测试策略）：给自己的 Agent 分三层写测试

公开基准只能告诉你「在考卷上考得怎么样」，但真正上线的是**你自己的 Agent**，你得有自己的测试手段。原文把测试分成了由小到大、由局部到整体的三层。

#### 第 1 层：工具的单元测试（Unit Tests for Tools）

Agent 的能力建立在**工具（Tool）之上——搜索、读写文件、调用 API 等等。测试的第一步，是把每个工具当成一个**普通函数来测：给它确定的输入，断言它返回确定的结果。这是最传统、也最可靠的一层。

```java
def test_search_tool():
    result = search_codebase("def authenticate", "**/*.py")
    assert "auth.py" in result
    assert "def authenticate" in result
```

**这段代码在做什么**：它测试一个叫  `search_codebase` （搜索代码库）的工具。传入关键词  `"def authenticate"` （想搜「认证函数定义」）和文件范围  `"**/*.py"` （所有 Python 文件），然后做两个断言（assert）：

- 结果里必须包含  `"auth.py"`  ——说明它确实找到了认证相关的那个文件；
- 结果里必须包含  `"def authenticate"`  ——说明它确实命中了「定义 authenticate 函数」的那行代码。

**为什么这一层最重要却最容易被忽视**：工具是确定性代码，**输入输出是可控的**，所以这一层测试又快又稳、从不「抽风」。把地基打牢，后面 Agent 的很多奇怪行为都能追溯到「是不是某个工具返回了不该返回的东西」。

#### 第 2 层：Agent 循环的集成测试（Integration Tests for Agent Loops）

单个工具测完，接下来要测的是**Agent 本身**——也就是「大模型 + 工具调用循环」这个整体。这一层不再断言某个函数的返回值，而是**给 Agent 一个真实任务，看它能不能跑通整个流程**。

```python
def test_agent_fixes_bug():
    agent = create_agent()
    # 给它一个已知的 bug
    result = agent.run("Fix the off-by-one error in pagination.py line 42")
    # 验证修复结果
    assert "pagination.py" in result.files_modified
    assert run_tests("pagination_test.py").passed
```

**这段代码在做什么**：

- 创建一个 Agent；
- 交给它一个 明确的真实任务 ——「修复 pagination.py（分页文件）第 42 行的差一错误（off-by-one error）」；
- 然后从两个角度验证：
-  `result.files_modified`  里包含  `"pagination.py"`  ——说明 Agent 确实动手改了对的文件（而不是瞎改别的）；
- 再跑一遍这个文件对应的测试  `pagination_test.py`  ，断言它 通过（passed） ——这是关键：不是 Agent 说「我修好了」就算数，而是 让客观的测试用例来裁判 修复是否真的生效。

**这一层的精髓**：它模拟了 Agent 真实的「思考—调用工具—再思考」的**循环（Loop）**。你不再关心它内部调了几次工具、以什么顺序调，你只关心**最终结果对不对**。这就是集成测试的价值——把 Agent 当成一个黑盒，用端到端的任务去检验它。

#### 第 3 层：Eval 套件（Eval Suites，PydanticAI 模式）

当你要测的场景变多，一个个写  `test_`  函数会很繁琐。于是出现了 **Eval 套件（Eval Suite）** 这种更工程化的做法：把一大批「输入 + 期望结果」的测试用例打包成一份清单，一次性跑完，最后给你一个**通过率（pass rate）**。原文用的是 **PydanticAI** 这个框架的写法：

```python
from pydantic_ai import Agent
from pydantic_ai.evals import EvalSuite
agent = Agent("claude-sonnet-4-6")
eval_suite = EvalSuite([
    {"input": "What's 2+2?", "expected": "4"},
    {"input": "Fix the typo in README", "expected_files": ["README.md"]},
    {"input": "Create a Python function...", "expected_pattern": r"def \w+"},
])
results = eval_suite.run(agent)
print(f"Pass rate: {results.pass_rate:.1%}")
```

**这段代码在做什么**：

- 创建一个基于  `claude-sonnet-4-6`  模型的 Agent；
- 用  `EvalSuite`  组织 三种不同类型的测试用例 ，注意它们的「期望」写法各不相同，正好展示了 Eval 的三种校验维度：
- 精确匹配 ：  `{"input": "What's 2+2?", "expected": "4"}`  ——问 2+2 等于几，期望答案严格等于  `"4"`  ；
- 副作用校验 ：  `{"input": "Fix the typo in README", "expected_files": ["README.md"]}`  ——让它「修复 README 里的拼写错误」，不检查结果文本，而是检查它 是否真的修改了 README.md 这个文件 （和上面集成测试的思路一脉相承）；
- 模式匹配 ：  `{"input": "Create a Python function...", "expected_pattern": r"def \w+"}`  ——让它「创建一个 Python 函数」，不关心函数叫什么、干什么，只用 正则表达式  `def \w+`  去匹配输出里 有没有函数定义 这种结构。

-  `eval_suite.run(agent)`  一次性跑完所有用例，最后打印出 整体通过率（pass rate） ，比如  `Pass rate: 66.7%`  。

**为什么 Eval 套件是 Agent 测试的主力形态**：

- 可扩展 ：测试用例就是一份数据（列表里的字典），加场景就是加一行，不用写一堆样板代码；
- 校验灵活 ：支持精确匹配、文件副作用、正则模式等多种断言方式，正好适配 Agent「输出不唯一」的特点——你不再要求它一字不差，而是要求它 满足某种条件或产生某种效果 ；
- 结果直观 ：一个通过率百分比，让你能横向比较「改提示词前后」「换模型前后」的效果差异。

**三层策略串起来看**：单元测试守住**工具的确定性**，集成测试守住**单任务的端到端正确性**，Eval 套件则用**批量 + 多维度校验**覆盖大量场景并给出可量化的质量分。这三层由点到面，构成了 Agent 测试的完整防线。

### 三、Evals in Production（生产环境评估）：上线后该盯哪些指标

测试写得再好，也只能保证「发布那一刻」的质量。Agent 真正面对的是**千变万化的真实用户和真实数据**，所以评估必须延伸到生产环境，靠**持续监控指标**来判断它健不健康。原文给出了一张需要重点盯防的指标表：

| 指标（Metric） | 它告诉你什么 | 目标值 |
| --- | --- | --- |
| ** Task completion rate ** （任务完成率） | Agent 多久能真正把任务做完 | > 80% |
| ** Avg turns per task ** （每个任务的平均轮数） | 效率如何 | 大多数任务  95% |
| ** Compaction frequency ** （上下文压缩频率） | 上下文管理是否健康 | 每个任务 下面逐个解释这些指标背后的「人话」：

- 任务完成率（Task completion rate） ：每 100 次任务，Agent 有多少次能 真正做完 而不是半途卡住、报错或放弃。原文建议的健康线是 高于 80% 。低于这条线，说明你的 Agent 在很多任务上根本走不到终点。
- 每个任务的平均轮数（Avg turns per task） ：Agent 完成一个任务，平均要跟自己「对话」多少轮（一问一答算一轮）。轮数越多，说明它越「磨叽」、花的 token 和时间越多。原文建议 大多数任务应控制在 20 轮以内 ——超过这个数，往往意味着 Agent 在兜圈子、反复试错。
- 工具调用成功率（Tool call success rate） ：Agent 每次调用工具，有多少次是 成功执行 的。这条线建议 高于 95% 。它低，说明问题不在大模型、而在你的工具本身（接口不稳、参数不对、权限不够），该去修工具了。
- 上下文压缩频率（Compaction frequency） ：Agent 的上下文窗口快满时，系统会把历史对话 压缩（compaction） 以腾出空间。每个任务压缩次数反映了 上下文管理的健康程度 ，建议 每个任务少于 3 次 。压缩太频繁，说明任务太长或上下文浪费严重，而且压缩本身会丢信息、可能让 Agent 犯迷糊。
- 用户介入率（User intervention rate） ：Agent 跑的过程中， 人类需要出手纠正或接管 的比例。这是衡量「自动化程度」最真实的指标，建议 低于 20% 。它高，说明 Agent 还不够可信，人还得时刻盯着。
- 每个任务的成本（Cost per task） ：跑完一个任务平均花多少钱（token 费用）。这个没有统一标准， 视你的业务而定 ，但必须纳入监控——否则一个失控的 Agent 可能在一夜之间烧掉巨额 API 费用。
- 完成耗时（Time to completion） ：一个任务从开始到结束要多久，反映 速度/体验 。同样视业务而定，但对交互式场景尤其关键。
- 错误率（Error rate） ：任务执行过程中 出错的比例 ，建议 低于 5% 。这是可靠性的底线指标。

**怎么用这张表**：它其实是给生产环境的 Agent 做「**体检**」的一套标准项目。你可以把它做成一张**监控看板（Dashboard）**，每天看这几个数字：完成率低了就优化提示词或工具，轮数多了就检查是不是在兜圈子，工具成功率低就去修工具，用户介入率高了说明还得加人工兜底。**这些指标合在一起，比任何单次测试都更能反映 Agent 在真实世界里的健康状况。**

## 总结

第十二部分「测试与评估」围绕一个核心问题展开：**如何衡量并保证 Agent 的能力与可靠性？** 全文的论证链条可以归纳为层层递进的三步：

- 用公开基准（Benchmarks）横向比能力 ：SWE-bench Verified（修真实 bug，SWE-agent + Claude 74%+）、HumanEval（代码生成 95%+）、WebArena / WebVoyager（网页自动化，Skyvern 2.0 85.85%）、GAIA（通用助手）、AgentBench（多样任务）——每个基准对应一类真实能力，选 Agent 要看它在 你关心的那个榜单 上的成绩，因为没有万能的 Agent。
- 用分层测试（Testing Strategies）守住自己的代码质量 ：这是本部分的实操核心，分三层——
- 工具的单元测试 ：把工具当普通函数测，输入输出可控、又快又稳；
- Agent 循环的集成测试 ：给一个真实任务，把 Agent 当黑盒，看它能否跑通全流程，并 用客观测试用例来裁判 修复是否生效（如改完后再跑  `pagination_test.py`  断言通过）；
- Eval 套件（PydanticAI 模式） ：把大量「输入 + 期望」打包成清单一次性跑，支持 精确匹配 / 文件副作用 / 正则模式 等多种校验维度，最后给出一个 通过率 ，便于横向比较改提示词、换模型的效果。

- 用生产指标（Evals in Production）持续监控真实表现 ：上线后盯紧任务完成率（>80%）、平均轮数（95%）、上下文压缩频率（❤️ 次/任务）、用户介入率（贯穿始终的一条主线是：**评估 Agent 不能靠单一手段，而要「基准 + 分层测试 + 生产监控」三管齐下。** 公开基准给你一张横向对比的「能力地图」，分层测试在你的工程边界内筑起由点到面的质量防线，生产指标则把评估从「发布那一刻」延伸到「上线后的每一天」。正如文中反复体现的思路—— **Agent 是概率性的、会自主决策的系统，所以衡量它既需要确定性的单元测试打底，也需要接受「满足条件即可」的灵活 Eval，更需要用持续的指标去拥抱真实世界的不确定性。**

## 参考 URL

- 主链接（本指南全文）：https://github.com/vasilyevdm/ai-agent-handbook/blob/main/COMPREHENSIVE_AGENT_ENGINEERING_GUIDE_2026.md
- 原文 Part XII 锚点（Testing & Evaluation）：https://github.com/vasilyevdm/ai-agent-handbook/blob/main/COMPREHENSIVE_AGENT_ENGINEERING_GUIDE_2026.md#part-xii-testing–evaluation
- 相关项目与基准（供进一步核对）：
- SWE-bench（含 Verified 榜单）：https://www.swebench.com
- HumanEval（OpenAI 代码生成基准）
- WebArena：https://webarena.dev
- WebVoyager / Skyvern：https://www.skyvern.com
- GAIA（通用助手基准，Meta 等提出）
- AgentBench：https://github.com/THUDM/AgentBench
- PydanticAI（Eval 套件所在框架）：https://ai.pydantic.dev/evals/
- LangGraph（构建多样化 Agent 的框架）：https://langchain-ai.github.io/langgraph/

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzkwOTAxOTY4Nw%3D%3D&mid=2247485444&idx=1&sn=5fa785ad48da2d6cdfba3957dd4f8b74&chksm=c0c0574cf7b7de5a028741d972dd8995b62e58c14f03bfffd9ab537937b9e8b5fd70bf134e07
