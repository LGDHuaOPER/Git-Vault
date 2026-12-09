---
source_url: "https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ%3D%3D&mid=2650457890&idx=1&sn=1882f1aff4db104f000b9468328f5d41&chksm=bfd67b0e0d7e812ab8b31efab228659a2d54b0d65a83ca0b8346c4214137ad89687b8dc5c6d4"
title: "Agent Lake：让 Agent 从运行数据中持续改进"
account: "AINLP"
published_at: "2026-11-30 20:21:49"
saved_at: "2026-11-30 21:35:10"
sync_id: "art_3481fbcca47845e0a098c305fb059986"
parse_status: "ok"
---

# Agent Lake：让 Agent 从运行数据中持续改进

LangChain 的 Sam Crowder 最近介绍了“Agent Lake”：集中存储 Agent 的运行轨迹和实际结果，再用模型检索、分析这些数据，推动后续改进。以下是全文翻译。

![](附件资源/Agent%20Lake：让%20Agent%20从运行数据中持续改进/img_1.png)

Agent 的运行轨迹（trace）是记录其行为的权威依据。其中包含丰富的用户意图、Agent 行动过程和最终结果。最简单的用法，是把轨迹当作调试工具，将 LLM 应用执行的一系列步骤可视化，找出哪里出了问题。但随着 Agent 能力增强，轨迹越来越长；随着 Agent 进入生产环境，轨迹也越来越多，人工逐条调试就难以为继了。

要利用这些轨迹数据，在大规模应用中推动 Agent 持续改进，需要两样东西：

- 针对 Agent 轨迹优化的高效数据库
- 专门用于查询和处理这些轨迹的“智能计算”

这两方面，我们已经做了将近两年。首先推出的重要组件是 SmithDB，一个专为轨迹设计的数据库。

过去几个月，我们越来越关注“智能计算”。之所以需要它，是因为 Agent 轨迹本身记录的是非结构化的推理过程，分析这些内容也需要智能。

在传统数据工程中，数据湖存放一份共享数据，供不同引擎查询和处理。在构建 LangSmith 的过程中，我们发现平台架构也在朝这个方向发展：一份存储在 SmithDB 中的共享 Agent 数据，其上运行着多种形式的“智能计算”。

Snowflake 和 Databricks 这样的传统数据湖，并没有针对这类 Agent 数据优化存储和“智能计算”。随着 Agent 轨迹在企业生成的数据中占比越来越高，我们认为，开发这种新型平台很重要。

我们把这种新型平台称为 Agent Lake。

> Agent Lake：将针对 Agent 轨迹优化的存储，与用于查询、分析和学习这些轨迹的智能计算结合起来，推动 Agent 持续改进的平台。

## Agent Lake 里有什么

进入 Agent Lake 的大部分数据是轨迹。一条轨迹记录 Agent 一次运行的每一步：从用户输入，经过每次模型调用和工具调用，直到最终输出。多轮对话会被归入同一个会话线程（thread），这样就能把整个交互过程放在一起阅读。

我们的 Agent Lake，也就是 LangSmith，每个月都会接收数十亿次 Agent 运行的轨迹。一些客户，比如 Clay，每天会向我们发送数亿个事件。这种规模正是我们构建 SmithDB 的原因。对于 Agent 轨迹数据上的实时工作负载，它是业内性能最强的专用数据库。

Agent Lake 还会保存结果（outcomes）。轨迹告诉你 Agent 是怎么工作的，结果则告诉你这些工作产生了什么影响。理解结果，可以从两个维度入手。

第一个维度，是结果与会话线程或轨迹之间的对应关系。有些结果与某条线程或轨迹一一对应。例如，对某条轨迹点踩，意味着 Agent 在那一轮的回答不好；对整段对话打低分，则意味着整个会话线程表现不佳。另一些结果可能是多对多关系。比如，我们最近在 LangSmith 中推出了“编程 Agent”类型，其中跟踪的一项结果是已经合并的拉取请求（PR）。一个会话线程可能创建多个最终被合并的 PR，一个 PR 也可能由多个会话线程共同完成。

第二个维度，是这些结果怎样产生。有时，它们直接来自用户，比如点踩；有时，来自对 Agent 所交互系统的观察，比如 PR 被合并、代码片段被复制；还可以用大模型评审（LLM-as-a-judge）自动生成结果的代理指标，作为反馈。最后，开发者或系统构建者也可以在标注队列里，亲自给会话线程打标签。

关键在于，Agent Lake 里不只有轨迹，还有结果。最终，你要靠这些结果判断投资回报率，判断 Agent 是否有效、是否正在变好。

## 智能计算

大规模运行 Agent 的团队，对“智能计算”主要有两项需求：

- 深入筛选，找到值得关注的轨迹
- 让 Agent 改进循环实现智能化的自动运转

![](附件资源/Agent%20Lake：让%20Agent%20从运行数据中持续改进/img_2.png)

### 从海量数据中找到高价值轨迹

LangSmith 早期，开发者会逐条查看轨迹，确认模型在每一步都遵循了指令。到了大规模应用阶段，这已经不可能了。面对如此庞大的数据，开发者需要更自动化的方式，找到有价值的轨迹。

在线评估器是筛选 Agent 轨迹、找出最有助于改进 Agent 的数据的起点。LangSmith 提供了一套经过调校的标准评估提示词，用于评估幻觉、有害内容和用户满意度等。在线评估器对判断 Agent 的表现至关重要，因此不能盲目使用：你需要确认，它们捕捉到的信号对自己的场景确实有价值；如果没有，就要调整。

![](附件资源/Agent%20Lake：让%20Agent%20从运行数据中持续改进/img_3.png)

用 LLM-as-a-judge 做在线评估，一个很大的障碍是成本。TypeSafe AI 在 9 月推出的决策模型，为低成本评估生产轨迹提供了新方法。LangSmith 现在提供多种决策模型，以较低成本完成轨迹分类。低成本、同时具备智能的在线评估，也是我们正在积极研究的方向。

这些在线评估器会给轨迹留下反馈。开发者因此很容易找到相关轨迹，只需要按反馈筛选就行！不过，它也有一个不足：你必须事先定义自己想衡量的信号。

有时，你可能想立刻找到有价值的轨迹，而之前并没有创建相应的在线评估器。为此，我们开发了 AI Search，支持用自然语言搜索轨迹数据。我们会用一个又快又便宜的决策模型处理搜索结果，加上一层“语义”过滤。这样，你就可以搜索“用户感到沮丧的会话线程”，或者“包含个人身份信息（PII）的轨迹”。这些语义过滤条件还可以与普通的结构化查询结合，完成更强大的搜索。

Agent Lake 需要支持快速、智能的轨迹搜索。在线评估和 AI Search 为此提供了智能能力。

### 智能自动化

在线评估器和 AI Search 用来找出有价值的轨迹。这种数据挖掘，是团队构建“Agent 改进循环”的一部分。它很有价值，但后面还有工作要做：仍然需要有人弄清这些轨迹意味着什么，以及 Agent 应该改哪里。以我们客户的运行规模，这项工作也必须自动化。于是，我们构建了自己的 Agent，让改进循环实现这种“智能自动化”。

Insights 展示人们究竟怎样使用你的 Agent。你可以针对实际请求提问，比如“我的 Agent 在哪里失败了？”Insights 会把近期轨迹分成不同类别，并随着新对话到来，持续将它们归入相应类别，让你看清哪些请求类型的表现正在变差。

LangSmith Engine 寻找需要修复的具体问题。它按计划扫描轨迹，把反复出现的失败归为问题，并利用前面提到的评估分数和用户反馈，决定重点检查哪里。连接代码仓库后，Engine 会诊断根因，以 PR 的形式提出修复方案。从 Engine v2 开始，它还能先用评测集测试这项修复，再交给你的团队查看。在我们的客户中，Engine 已经分析了超过 6000 万条生产轨迹。

如果已经调过 Agent 的 harness，它却仍然反复犯同样的错误，下一步往往是训练一个定制模型。而 Agent Lake 中已经保存了所需的数据。SmithTune 是一个 CLI 工具，可以通过 Fireworks 或 Baseten，用你最好的执行轨迹微调模型，再在 LangSmith 中将它与基础模型比较。我们也把它用到了 Engine 自身：用其中一个 Agent 的执行轨迹微调 Kimi K3。在我们用于检测和归类轨迹问题的内部基准 IssueBench 的一个子集上，微调模型得了 96 分，基础版 Kimi K3 为 90 分，GPT-5.6 Sol 为 87 分。

![](附件资源/Agent%20Lake：让%20Agent%20从运行数据中持续改进/img_4.png)

Insights、Engine 和 SmithTune，都是运行在轨迹数据之上的“智能计算”，让 Agent 改进循环中的更多环节实现自动化。它们都可以配合在线评估使用，结合起来尤其有效！在线评估提供的信号，能帮助 Insights、Engine 和 SmithTune 更快、更准确地筛选或聚类问题。

## Agent Lake 还在不断积累数据

Agent 为企业做的工作越多，产生的数据也就越多。这些数据非常宝贵，因为它们可以用来改进 Agent 本身。这个改进循环，是掌控自身智能能力的核心一环。为此，你需要一个能提供以下两项能力的 Agent Lake：

- 高效存储所有这些 Agent 数据的方式
- 运行在轨迹之上的“智能计算”，帮助你运转 Agent 改进循环

价值不在于每条轨迹本身，而在于你能基于这些轨迹，在 Agent Lake 中做些什么。现在就试试 LangSmith，让你的 Agent 离持续改进再近一步！

## 参考链接

- 原文：https://www.langchain.com/blog/the-agent-lake
- SmithDB 数据库：https://www.langchain.com/blog/introducing-smithdb
- TypeSafe AI 决策模型：https://typesafe.ai/blog/introducing-system-one-models-and-jev
- LangSmith 决策模型文档：https://docs.langchain.com/langsmith/llm-gateway-decision-models
- AI Search：https://www.langchain.com/blog/agent-traces-ai-search-langsmith
- Insights 文档：https://docs.langchain.com/langsmith/insights
- LangSmith Engine：https://www.langchain.com/blog/introducing-langsmith-engine
- SmithTune 模型微调：https://www.langchain.com/blog/langsmith-fine-tuning
- LangSmith 平台：https://www.langchain.com/langsmith-platform

---
原文链接：https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ%3D%3D&mid=2650457890&idx=1&sn=1882f1aff4db104f000b9468328f5d41&chksm=bfd67b0e0d7e812ab8b31efab228659a2d54b0d65a83ca0b8346c4214137ad89687b8dc5c6d4
