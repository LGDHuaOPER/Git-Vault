---
source_url: "https://mp.weixin.qq.com/s?__biz=MzI0ODU0MjkwOA%3D%3D&mid=2247484003&idx=1&sn=7fc16bcc597aeace7db6d0213f22cf75&chksm=e99e61b0dee9e8a67dfd286414abfbabe755efaa3c2e0db9ed8c122cbaa64bd787aeda64e173"
title: "Agent面试_034：Workflow还是Agent？选型深度解析"
account: "学Agent的大叔"
published_at: "2026-10-22 07:30:00"
saved_at: "2026-12-18 09:04:49"
sync_id: "art_d47a824fd052429b94d04416ab18a59f"
parse_status: "ok"
---

# Agent面试_034：Workflow还是Agent？选型深度解析

Workflow 管路径，Agent 管决策。能用 Workflow 就别上 Agent，能用 Agent 就不混 Workflow——这道题的本质是「控制权交给代码还是交给模型」

## 一、面试考察点：为什么这道题是 Agent 面试的"必考点"

2024 年 Anthropic 发布了一篇划时代博客《Building Effective Agents》，核心论点：

**"不要一上来就用 Agent，应该先用最简单的 Workflow，必要时才升级到 Agent。"**

这道题的本质是考你：会不会做工程取舍？很多面试者上来就"搞个 Agent"，被反问"为什么不用 Workflow"就答不上来。面试官真正想听的是「什么场景用 Workflow / 什么场景用 Agent / 怎么混合」三件事。

> Workflow vs Agent 核心差异

| Workflow（工作流） | Agent（智能体） |
| --- | --- |
| • 决策权：代码 • 路径：预定义 • 可控性：高 • 适用：标准化任务 • 成本：低 • 调试：易 | • 决策权：LLM • 路径：动态 • 可控性：低 • 适用：开放式任务 • 成本：高 • 调试：难 |

### 关键提醒 ：Workflow ≠ 没有 LLM，Agent ≠ 没有规则。两者都用 LLM，区别在「控制权交给谁」。

## 二、Workflow 详解：5 大基础模式

Anthropic 总结的 5 类 Workflow 模式是面试必答：

> 5 类 Workflow 模式

| ** 模式 ** | ** 核心思想 ** | ** 适用场景 ** |
| --- | --- | --- |
| ** Prompt Chain ** 提示链 | 多个 LLM 调用按固定顺序串联，前一步输出作为后一步输入 | 翻译 → 校对 → 润色；信息抽取 → 结构化 → 总结 |
| ** Routing ** 路由 | 输入分流到不同处理路径，按类型/意图/语言分发 | 客服问题按业务域路由；按用户等级路由 |
| ** Parallelization ** 并行化 | 多个 LLM 调用并行执行，最后汇总 | 多视角审查代码；多语言同时翻译 |
| ** Orchestrator-Workers ** 编排-工作者 | 中央 LLM 拆解任务，分发给多个 Worker LLM | 多文档并行分析；并行检索 |
| ** Evaluator-Optimizer ** 评估-优化 | 一个 LLM 生成，另一个 LLM 评估并反馈优化 | 翻译润色；代码生成 + Review；问答精炼 |

**代表框架**：LangGraph（精细流程图） / Dify（可视化编排） / Coze（低代码） / n8n（通用工作流） / Flowise（开源拖拽）

## 三、Agent 详解：让 LLM 自己做决策

Agent 把控制权完全交给 LLM——LLM 看目标、看工具、看历史，自己决定下一步做什么、调用哪个工具、什么时候停。

> Agent 核心机制

| 自主决策 | 循环执行 | 工具调用 |
| --- | --- | --- |
| LLM 看上下文动态选择工具与路径 | ReAct / Reflexion / Plan-Execute 三大范式 | Function Calling / MCP / A2A |

| 代表框架 | 核心能力 |
| --- | --- |
| LangChain Agent / AutoGen / CrewAI / OpenAI Agents SDK | 推理 + 工具 + 记忆 + 反思 |

### 关键风险 ：Agent 自主决策带来三大挑战——不可预测 / 成本难控 / 死循环风险。所以必须配 max_steps / max_cost / max_time 三大 Budget。

## 四、5 大维度深度对比

面试官问"Workflow 和 Agent 怎么选"，本质是问这 5 个维度的取舍：

> 5 大维度对比

| ** 维度 ** | ** Workflow 优势 ** | ** Agent 优势 ** |
| --- | --- | --- |
| ** 可控性 ** | 高——路径确定可复现 | 低——每次运行可能不同 |
| ** 灵活性 ** | 低——加新场景要改流程 | 高——LLM 自适应新情况 |
| ** 成本 ** | 低——固定 LLM 调用次数 | 高——循环调用不可控 |
| ** 调试 ** | 易——固定节点易追踪 | 难——决策路径不可预测 |
| ** 适用 ** | 标准化、高频、可枚举 | 开放式、低频、复杂 |

**选型核心**：可控性 vs 灵活性的权衡。越标准用 Workflow，越开放用 Agent。

## 五、混合架构：现代框架都支持两者结合

实战中很少有纯 Workflow 或纯 Agent，通常是混合架构：

> 3 类混合架构

| ① 外 Workflow 内 Agent | ② Agent 调度 Workflow | ③ LLM-as-Router |
| --- | --- | --- |
| 外层是固定流程图，内嵌一个 Agent 处理开放式子任务 | Agent 看场景调用不同的 Workflow 子模块 | LLM 先判断走 Workflow 还是 Agent |

| 实战案例 |
| --- |
| ：客服系统外层是 Workflow（路由 + 兜底），子任务（投诉处理）交给 Agent；数据分析 Agent 外层 Workflow（SQL 执行），内部 Agent 决定"分析哪个维度"；复杂 RAG 外层 Workflow（检索 → 重排 → 生成），内嵌 Agent 决定"检索几次、是否追问"。 |

**核心理念**：用 Workflow 控制主线（确定性），用 Agent 处理分支（开放性）。

## 六、决策树：什么时候选 Workflow？什么时候选 Agent？

面试官问"怎么选"，标准答法是"5 条判断标准"：

> 5 条选型判断标准

| ** 判断标准 ** | ** 选 Workflow ** | ** 选 Agent ** |
| --- | --- | --- |
| ** 任务结构 ** | 步骤固定、可枚举 | 步骤动态、依赖上下文 |
| ** 业务频次 ** | 高频（日万+） | 低频（日千-） |
| ** 容错要求 ** | 低容错（金融/医疗） | 高容错（探索/创意） |
| ** 成本敏感 ** | 高（单次成本必须可控） | 低（追求效果） |
| ** 合规审计 ** | 强（每步可解释） | 弱（结果导向即可） |

### 决策口诀 ：标准高频低容错 → Workflow；开放低频高容错 → Agent；其他 → 混合。

## 七、真实生产案例

| 案例一：电商客服选 Workflow | 案例二：研发 Copilot 选 Agent |
| --- | --- |
| 客服问题 80% 是标准化（查订单/退换/物流），20% 是开放式（投诉/情绪）。 选型：80% 用 Workflow（路由 + 模板回复），20% 用 Agent（理解情绪 + 灵活应对）。 结果：客服人力节省 60%，首响 4 秒 → 1.2 秒，合规审计 100% 可追溯。 | 用户需求千变万化（写代码/调试/重构/Review），无法枚举所有步骤。 选型：纯 Agent 路线，LLM 自主决定下一步——读文件 / 编辑 / 运行测试 / Review。 结果：复杂需求一次通过率 23% → 67%，Token 消耗涨 3.2 倍（值得，因为单任务价值高）。 |

| 案例三：数据分析师 Agent 混合架构 | 案例四：选型"翻车"反例 |
| --- | --- |
| 外层 Workflow：① 权限校验 ② SQL 执行 ③ 结果渲染。 内层 Agent：决定"分析哪个维度/用哪种聚合/是否追问用户"。 结果：分析师自助覆盖率 28% → 71%，Token 总成本仅涨 18%。 | 某团队给"日报自动生成"用纯 Agent（每天 LLM 自由组合 5 个工具），周成本 ¥30 万。 复盘：日报生成是 100% 标准化任务，应该用 Workflow（数据查询 → 模板填充）。 教训：Workflow 能做就别上 Agent——Agent 是"贵且不可控"的工具，要用在刀刃上。 |

**案例启示**：选型 = 业务特征 × 成本预算 × 合规要求。Workflow 不是"低端"，Agent 不是"高端"——只是不同工具，适合不同场景。

## 八、面试误区陷阱

| 误区一：把 Agent 当万能解 | 误区二：把 Workflow 当"低端"标签 |
| --- | --- |
| 上来就"我要搞个 Agent"，被反问"为什么不用 Workflow"就答不上来——这是面试官必问的反驳 | 觉得用 Workflow 就是"水平低"，其实是工程判断力的体现——能选简单方案是本事 |

| 误区三：忽视混合架构 | 误区四：选 Workflow 后忘了 LLM | 误区五：Agent 不设计终止条件 |
| --- | --- | --- |
| 以为必须二选一——其实现代系统都是混合，"Workflow 主线 + Agent 分支"才是常态 | Workflow ≠ 不要 LLM，Workflow 里的每一步都可以是 LLM 调用 | 选 Agent 后没配 max_steps / max_cost / max_time，Agent 死循环烧光 Token |

| 正确做法 |
| --- |
| ：① 先问"能不能用 Workflow"——能就别升级；② 评估 5 条判断标准；③ 设计混合架构；④ Agent 必配三大 Budget |

### 关键提醒 ：面试官问"Workflow vs Agent 怎么选"，标准答法不是"看场景"——而是"5 条判断标准 + 混合架构 + 成本账"。

## 九、面试答题四段式

| ① 抓本质 | ② 列对比 | ③ 讲混合 | ④ 谈场景 |
| --- | --- | --- | --- |
| Workflow vs Agent 的本质是「控制权交给代码 vs 交给 LLM」。 关键词：控制权、确定性、开放性。 | 5 大维度（可控性 / 灵活性 / 成本 / 调试 / 适用）对比，标准答案 关键词：维度、对比、量化。 | 现代系统都是混合：Workflow 主线 + Agent 分支（或反之），配 LLM-as-Router。 关键词：混合、Router、主线。 | 客服 → Workflow；Copilot → Agent；数据分析 → 混合；研发 → Agent。 关键词：场景、案例、ROI。 |

Workflow 管路径，Agent 管决策；能 Workflow 就别 Agent，能 Agent 就不混 Workflow

**面试加分项**：能讲出"我把 Agent 改回 Workflow，月省 30 万"——比"我搞了个 Agent"更显工程判断力，因为面试官在意的是"你能不能选对工具"。

> 常见追问与标准答法

| Q1: 为什么不用 Agent？ | Q2: 什么时候必须用 Agent？ |
| --- | --- |
| 答法：任务标准高频低容错，Workflow 更划算。 例：「客服 80% 是标准化问题，用 Workflow 路由 + 模板回复，月省 60% 成本。」 | 答法：开放式任务、用户需求不可枚举。 例：「研发 Copilot 的需求千变万化，必须用 Agent 才能应对。」 |

| Q3: Workflow 和 Agent 哪个更难？ | Q4: 混合架构怎么落地？ |
| --- | --- |
| 答法：Workflow 难在设计（流程图要严谨），Agent 难在治理（不可预测要兜底）。 工程师选 Workflow 是因为"难在设计"比"难在治理"更可控。 | 答法：Workflow 主线 + Agent 分支（外 Workflow 内 Agent / Agent 调度 Workflow / LLM-as-Router）。 现代框架（LangGraph / Dify）都原生支持混合。 |

| Q5: Agent 怎么避免死循环？ | Q6: 业务变化后怎么改？ |
| --- | --- |
| 必修三大 Budget：max_steps / max_cost / max_time。配终止判断（任务完成 / 重复检测 / 置信度达标）。 | Workflow 改流程图（几天），Agent 改 Prompt + 工具（几小时）。 业务频繁变化选 Agent，标准化场景选 Workflow。 |

## 十、面试总结：选型能力的本质是工程判断力

Workflow vs Agent 这道题，本质考的不是"你会哪个框架"，而是：

- 本质认知 ：你知不知道两者的核心差异是"控制权交给谁"？
- 维度对比 ：能不能从 5 个维度（可控性/灵活性/成本/调试/适用）展开？
- 混合思维 ：会不会用 Workflow 主线 + Agent 分支的混合架构？
- 成本账 ：能不能算清"Agent 月烧 30 万 vs Workflow 月 5 万"的 ROI？

选型能力的本质 = 业务理解 × 工程判断 × 成本意识。能选对工具，比会用工具更重要

**面试加分项**：能讲出"我把 Agent 改回 Workflow 的故事"——这是更高阶的工程判断力，能让你从"会用工具的人"升级为"能选工具的人"。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzI0ODU0MjkwOA%3D%3D&mid=2247484003&idx=1&sn=7fc16bcc597aeace7db6d0213f22cf75&chksm=e99e61b0dee9e8a67dfd286414abfbabe755efaa3c2e0db9ed8c122cbaa64bd787aeda64e173
