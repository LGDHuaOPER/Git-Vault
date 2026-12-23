---
source_url: "https://mp.weixin.qq.com/s?__biz=MzI0ODU0MjkwOA%3D%3D&mid=2247483983&idx=1&sn=9b6778ea68851b83e1f8cf5cb74dbda2&chksm=e99e619cdee9e88a856e814b6e6a9bf198179e7a9aa990d93ed0e33171d38c637edf76176d0e"
title: "Agent面试_014：ReAct与RAG双核深度解析"
account: "学Agent的大叔"
published_at: "2026-09-25 07:30:00"
saved_at: "2026-12-17 18:52:22"
sync_id: "art_6a6ab1a8f1264bbea4e099269d840233"
parse_status: "ok"
---

# Agent面试_014：ReAct与RAG双核深度解析

# 本内容一次性拆透 Agent 开发两大核心机制—— ReAct（推理-行动循环） 和 RAG（检索增强生成） 的面试常考点，覆盖原理、执行细节、变体演进、组合架构、生产化落地，最后给出一份三段式答题模板。

> ReAct 与 RAG 双核深度解析

Agent 的两大支柱：ReAct 让 Agent「会思考」，RAG 让 Agent「有知识」

| ReAct 推理循环 | RAG 检索增强 | 二者协同 |
| --- | --- | --- |
| Thought → Action → Observation | Query → Retrieve → Augment → Generate | RAG 补知识，ReAct 调工具 |

## 一、面试官为什么把 ReAct 和 RAG 放一起问

这两个机制是 Agent 面试里出现频率最高的核心概念，原因有三：

**三个核心考察点**：
- 机制互通 ：ReAct 是 Agent 的「调度骨架」，RAG 是 Agent 的「知识外挂」，二者经常组合使用
- 原理考察 ：ReAct 考你 Agent 怎么思考和行动，RAG 考你系统怎么补知识
- 落地能力 ：面试官想看你能不能讲清楚为什么选、怎么组合、有什么坑

## 二、ReAct 全景：是什么 / 为什么 / 怎么用

ReAct 全称 **Reason + Act**，2022 年由 Yao et al. 在论文《ReAct: Synergizing Reasoning and Acting in Language Models》中提出，是一种让 LLM 在「推理」和「行动」之间交替执行的范式。

> ReAct 核心三步循环

| Thought（思考） | Action（行动） | Observation（观察） |
| --- | --- | --- |
| LLM 分析当前状态，决定下一步动作 | 调用工具或返回结果 | 拿到工具返回的结果，更新上下文 |

Thought → Action → Observation → Thought → Action → Observation → ... → Final Answer

**一句话理解**：ReAct 让 LLM 像人一样「边想边做、做完再想」，而不是一次性给出答案。

## 三、ReAct 与传统 Chain-of-Thought 的区别

很多人把 ReAct 和 CoT 搞混。CoT 是「只推理不行动」，ReAct 是「边推理边行动」：

> ReAct vs Chain-of-Thought

| Chain-of-Thought | ReAct | ReAct + CoT |
| --- | --- | --- |
| 纯推理，不与外部交互 适合数学题、逻辑题 | 推理+行动，每一步可调用工具 适合需查外部信息的任务 | ReAct 循环里嵌入 CoT 思维链 当前主流 Agent 框架默认做法 |

### 关键认知 ：ReAct 不是 CoT 的替代品，而是 CoT 的增强版——在推理的过程中插入工具调用，让 LLM 能接触外部世界。

## 四、ReAct 提示词模板与执行示例

标准 ReAct 提示词模板长这样（LangChain 经典版）：

Answer the following questions as best you can. You have access to the following tools:  Search: useful for when you need to answer questions about current events  Use the following format:  Question: the input question you must answer Thought: you should always think about what to do Action: the action to take, should be one of [Search] Action Input: the input to the action Observation: the result of the action ... (this Thought/Action/Action Input/Observation can repeat N times) Thought: I now know the final answer Final Answer: the final answer to the original input question  Begin!  Question: 北京今天天气如何？

LLM 会按格式输出 Thought → Action → Action Input，再拿到 Observation 后继续下一轮 Thought，直到给出 Final Answer。

> ReAct 执行示例

| 轮次 1 | 轮次 2 | 轮次 3 | 关键洞察 |
| --- | --- | --- | --- |
| Thought: 需要查天气 Action: Search Input: 北京天气 Obs: 25℃晴 | Thought: 还想知道穿衣建议 Action: Search Input: 北京25℃穿衣 Obs: 建议短袖 | Thought: 信息够了 Action: (无) Final Answer: 北京今天25℃晴，建议穿短袖 | 每一轮 LLM 都拿到上一步的 Observation 作为上下文，所以能基于真实数据推理 这就是 ReAct 与 CoT 的本质区别：能「调用外部世界」 |

## 五、ReAct 的常见变体

标准 ReAct 后又演化出多种变体，面试要能答出至少三种：

> ReAct 的常见变体

| Standard ReAct | ReWOO | Reflexion | Plan-and-Execute |
| --- | --- | --- | --- |
| 原始论文版本 Thought+Action+Obs | Reasoning WithOut Observation 先规划后执行，少一轮交互 | 加自我反思 失败后写入长期记忆重试 | 先出完整计划 再逐步执行 |

| MRKL | Toolformer | Self-Ask | OpenAI o1/o3 |
| --- | --- | --- | --- |
| Multi-Route Keyed LLM 神经符号结合 | 让模型学会何时调用 API 训练成本高 | 让模型自问自答 拆解复合问题 | 内置思维链的推理模型 部分场景下无需显式 ReAct |

**面试要点**：标准 ReAct 是基础，但要能说出 ReWOO 和 Reflexion 这两个变体的差异，体现你了解演进方向。

## 六、ReAct 落地的五大坑

生产环境用 ReAct 必踩的五个坑，提前讲出来加分：

> ReAct 落地的五大坑

| 坑一：循环不收敛 | 坑二：上下文爆炸 | 坑三：工具选择错误 | 坑四：幻觉 Observation | 坑五：成本失控 |
| --- | --- | --- | --- | --- |
| LLM 一直调工具不结束 | 每轮 Observation 累积超出窗口 | LLM 选错工具调用 | 编造不存在的工具返回 | 单次任务几万美元 Token |

### 解决方案 ：必须加最大轮次限制、上下文摘要、工具白名单、Observation 真实验证、成本护栏。这是判断候选人有没有真生产经验的试金石。

## 七、RAG 全景：是什么 / 为什么 / 怎么用

RAG 全称 **Retrieval-Augmented Generation**，2020 年由 Facebook AI Research 提出，是一种「先检索、后生成」的架构，用于解决 LLM 知识陈旧和幻觉问题。

> RAG 核心原理

用户问题 → 检索相关文档 → 拼到 Prompt → LLM 基于真实文档生成答案

| 解决的问题 | 核心思想 | 三大组件 | 典型场景 |
| --- | --- | --- | --- |
| 知识陈旧 幻觉胡说 长文档无法塞入上下文 | 让 LLM 「开卷考试」 答案永远来自真实文档 | 向量库（检索） Embedding（向量化） LLM（生成） | 企业知识库 客服问答 代码助手 |

## 八、RAG 四步标准流水线

RAG 的标准流程分四步，每一步都有大量工程细节，面试要能展开：

> RAG 四步标准流水线

| ① 文档加载 | ② 文档切分 | ③ 向量化 | ④ 检索生成 |
| --- | --- | --- | --- |
| PDF/Word/Markdown 清洗、规范化 | Chunk 大小 200-500 保留语义完整 | Embedding 模型 存入向量库 | Query 向量化 相似度召回 + LLM 生成 |

**核心要点**：四步中任何一步出问题，最终答案质量都会崩。切分不当 → 召回不准；Embedding 选错 → 语义失真；提示词拼接乱 → LLM 抓不住重点。

## 九、文档切分策略：RAG 的隐形杀手

切分看似简单，实则决定 RAG 的召回上限。三种主流策略：

> 文档切分策略

| 固定长度切分 | 语义切分 | 父子文档 |
| --- | --- | --- |
| 每 500 字一段 简单但可能切断语义 | 按章节/段落自然分隔 推荐生产首选 | 检索子块 返回父文档做上下文 |

### 实战经验 ：法律/医疗类文档必须按条款切分，代码按函数切分，技术文档按 H2/H3 切分。切完务必做「断句评估」，看切分点是否合理。

## 十、RAG 的核心改进：检索质量优化

标准 RAG 上线后召回率往往不够，需要做一系列增强：

> RAG 检索质量优化六板斧

| Query 改写 | 混合检索 | 重排序 | HyDE | 元数据过滤 | 多路召回 |
| --- | --- | --- | --- | --- | --- |
| 用 LLM 把模糊问题改写清晰 | BM25 + 向量双路召回 | Rerank 模型精排 | 假设文档嵌入 | 按时间/部门/权限过滤 | 多 query 并行检索去冗 |

**进阶组合**：Query 改写 + 混合检索 + 重排序是当前生产级 RAG 的三件套，能把召回准确率提升 30%-50%。

## 十一、高级 RAG 变体：Self-RAG / CRAG / Agentic RAG

2024 年开始 RAG 进入「高级变体」时代，面试加分项：

> 高级 RAG 三大变体

| Self-RAG | CRAG | Agentic RAG |
| --- | --- | --- |
| LLM 自评检索质量 决定是否重检索 | Corrective RAG 引入评估器修正检索 | Agent 决定何时检索 ReAct + RAG |

**关键洞察**：Self-RAG 和 CRAG 解决「检索质量」，Agentic RAG 解决「检索时机」。三者代表 RAG 的不同演进方向。

## 十二、RAG 的常见误区

RAG 看似简单，工程里踩坑极多：

> RAG 六大误区

| 误区一：Embedding 模型选错 | 误区二：Chunk 越大越好 | 误区三：不评估就直接上线 |
| --- | --- | --- |
| 中文用英文 Embedding | 实际召回率反而下降 | 召回率不到 60% 还以为挺好 |

| 误区四：Prompt 拼接不严谨 | 误区五：忽视增量更新 | 误区六：把 RAG 当万能解 |
| --- | --- | --- |
| LLM 看不懂上下文 | 文档更新了向量没更新 | 不适合时强上反而更差 |

## 十三、ReAct 与 RAG 的组合架构

实战中 ReAct 和 RAG 经常组合：用 ReAct 调度工具，把 RAG 当作一个「知识检索工具」。

> ReAct + RAG 组合架构

Thought → (决定调知识库工具) → Action: RAG_Retrieve → Observation: 检索结果 → Thought → (生成答案) → Final Answer

| ① Agent 判断 | ② RAG 检索 | ③ 生成答案 |
| --- | --- | --- |
| 用户问题需不需要外部知识 需 → 调 RAG 工具 | 向量库召回 Top-K 文档 作为 Observation 反馈 | 基于检索内容 + 原问题 Thought → Final Answer |

**核心思想**：ReAct 是「调度骨架」，RAG 是「知识工具」。一个负责思考与决策，一个负责提供事实依据。

## 十四、三角架构：ReAct + RAG + Function Calling

生产级 Agent 系统往往同时使用三大机制，三者职责清晰互补：

> 三角架构 ReAct + RAG + Function Calling

| ReAct | RAG | Function Calling |
| --- | --- | --- |
| 负责思考与决策 Thought/Action/Observation | 负责提供知识 静态文档检索 | 负责执行操作 动态数据获取 |

**面试考点**：能清晰说出三者的职责分工——ReAct 调度、RAG 给知识、Function Calling 给实时数据——说明你理解了 Agent 系统的完整骨架。

### 举例 ：订机票 Agent 中，ReAct 决定下一步要做什么，RAG 检索退改签政策，Function Calling 实时调航班 API。三者协同完成一个完整任务。

## 十五、生产化落地：性能 / 成本 / 评估

ReAct + RAG 上线后要解决三类问题：

> 生产化三大挑战

| 性能 | 成本 | 评估 |
| --- | --- | --- |
| ReAct 多轮延迟高 RAG 检索 100ms 以内要保 | ReAct 每轮都耗 Token RAG 长文档 Token 爆炸 | RAG 召回率/准确率 ReAct 任务完成率 |

**优化手段**：性能靠 KV Cache + 异步；成本靠 max_iter 限制 + Observation 摘要；评估靠人工标注 200 条测试集 + LLM-as-Judge 自动打分。

## 十六、面试答题模板：三段式回答

答「ReAct 和 RAG」类问题最稳的方式：

> 面试答题模板：三段式

| 第一段：分层职责 | 第二段：场景匹配 | 第三段：生产风险 |
| --- | --- | --- |
| 说清 ReAct 是「调度」 RAG 是「知识外挂」 | 说明为什么组合用 分别承担什么角色 | 循环不收敛、上下文爆炸 召回率、Token 成本 |

一句话总结：ReAct 让 Agent 会思考，RAG 让 Agent 有知识，二者组合形成完整的「思考-行动-知识」三角。

**示例回答**：我们项目里用 ReAct 做主调度，让 Agent 能决定下一步动作；用 RAG 当作「知识检索工具」，挂到 ReAct 的工具列表里；同时用 Function Calling 接实时 API。文档先做语义切分 + BGE Embedding 进 Milvus，召回做混合检索 + BGE-Reranker 重排；ReAct 加了 max_iter=10 防止不收敛，上线后召回率 85%、任务完成率 92%。

## 十七、常见误区与避坑

面试时能指出误区，会让面试官眼前一亮：

> 常见误区

| 误区一：把 ReAct 当万能 | 误区二：RAG 能解决幻觉 | 误区三：Embedding 越大越好 |
| --- | --- | --- |
| 简单问答也强行上 ReAct | 检索失败时仍会幻觉 | 中文场景不一定 |

| 误区四：忽视 Token 成本 | 误区五：不评估就上线 | 误区六：忽视提示工程 |
| --- | --- | --- |
| ReAct 循环 + 长文档双重 | 召回率/完成率无反馈 | Prompt 设计决定答案质量 |

## 十八、总结：双核驱动 Agent 系统

ReAct 让 Agent「会思考」，RAG 让 Agent「有知识」；二者协同形成「思考-检索-生成」闭环。生产化要解决循环收敛、上下文爆炸、召回质量、Token 成本四件事。

最后送一句话：Agent 的骨架是 ReAct，知识外挂是 RAG，加上 Function Calling 拿实时数据，三者协同才是完整的 Agent 系统。把握住这个三角，未来无论框架怎么演进，核心思路不变。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzI0ODU0MjkwOA%3D%3D&mid=2247483983&idx=1&sn=9b6778ea68851b83e1f8cf5cb74dbda2&chksm=e99e619cdee9e88a856e814b6e6a9bf198179e7a9aa990d93ed0e33171d38c637edf76176d0e
