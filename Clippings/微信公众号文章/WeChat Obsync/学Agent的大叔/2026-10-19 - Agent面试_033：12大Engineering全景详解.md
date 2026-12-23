---
source_url: "https://mp.weixin.qq.com/s?__biz=MzI0ODU0MjkwOA%3D%3D&mid=2247484002&idx=1&sn=8ba1f86c919f138e569535c049147902&chksm=e99e61b1dee9e8a7cdd510bae741ea0e1a5f96494d354bb7494a3317b4758f6d9fd72a48e3eb"
title: "Agent面试_033：12大Engineering全景详解"
account: "学Agent的大叔"
published_at: "2026-10-19 07:30:00"
saved_at: "2026-12-18 09:04:10"
sync_id: "art_651de718e5d44a7984d3aa17207a8d1d"
parse_status: "ok"
---

# Agent面试_033：12大Engineering全景详解

面试考的不是 LLM 多强，而是工程师把 LLM 工程化（Prompt / Context / Harness / Loop / Memory / Tool / RAG / Evaluation / Guardrail / Observability / Workflow / Cost）的全套能力

## 一、面试考察点：Agent 工程师的「工程地图」

面试官问"你怎么做 Agent"，其实是在问：你会不会用工程化的方法驾驭 LLM。光会调 API 是不够的，要把 LLM 装进一套完整的工程体系——这就是 12 大 Engineering 存在的意义。

这 12 大 Engineering，按职责可以分成三层：

| 设计层 | 运行层 | 保障层 |
| --- | --- | --- |
| Prompt Engineering Context Engineering Tool Engineering RAG Engineering | Harness Engineering Loop Engineering Memory Engineering Workflow Engineering | Evaluation Engineering Guardrail Engineering Observability Engineering Cost Engineering |

**一句话总结**：设计层让 Agent "会做事"，运行层让 Agent "稳定做事"，保障层让 Agent "可治理、可优化、可信"。三者缺一不可。

> 12 大 Engineering 全景

| Prompt | Context | Tool | RAG |
| --- | --- | --- | --- |
| 让模型听懂你说什么 | 管理 LLM 的工作记忆 | 让 LLM 用得顺手 | 把外部知识拉进来 |

| Harness | Loop | Memory | Workflow |
| --- | --- | --- | --- |
| 把 LLM 套进缰绳 | 设计 Agent 自我循环 | 让 Agent 拥有长期记忆 | 编排多步骤流程 |

| Evaluation | Guardrail | Observability | Cost |
| --- | --- | --- | --- |
| 让优化有据可循 | 守住 Agent 的安全边界 | 看得见的系统 | 让 Agent 算得过来账 |

### 关键提醒 ：面试官问"你会哪些 Engineering"，不要说"我都会"——挑 3-4 个你深入的讲透，比"12 个都会点皮毛"更能拿到 offer。

## 二、Prompt Engineering：让模型听懂你说什么

最基础的 Engineering，也是大众最熟悉的。核心是设计 System / User / Assistant 三角色 + Few-shot + CoT 提示技巧。

> Prompt Engineering

| 目标 | 关键能力 | 落地难点 |
| --- | --- | --- |
| 让模型输出符合任务要求 | Zero-shot / Few-shot / CoT / ReAct 模板 | 模型漂移、版本差异、长 Prompt 维护 |

| 代表工具 | 成熟度 |
| --- | --- |
| LangSmith / PromptFoo / DSPy / Guidance | ⭐⭐⭐⭐⭐ 业界标准，必备基础 |

**延伸阅读**：本系列 _06_Prompt工程详解.html 已深度覆盖 9 大要素 + 7 大高级模式 + 5 大模板化实践。

## 三、Context Engineering：管好 LLM 的"工作记忆"

Anthropic 在 2024 年明确提出：**Prompt 是静态的，Context 是动态的**。Context 包含 system prompt + user message + tool definitions + tool results + retrieved documents + conversation history，是一个动态变化的"信息流"。

Context Engineering 是关于"如何把对的信息、在对的时候、以对的方式送进上下文窗口"的工程。

> Context Engineering

Context = System Prompt + User Message + Tool Defs + Tool Results + Retrieved Docs + History

| 5 大整理策略 | 三大窗口 | 关键指标 |
| --- | --- | --- |
| 写入（Add）/ 读取（Get）/ 压缩（Compress）/ 引用（Cite）/ 缓存（Cache） | System Window / Working Window / Tool Result Window | Context 命中率 / Token 利用率 / 信息密度 |

| 代表工具 | 成熟度 |
| --- | --- |
| Anthropic Contextual Retrieval / Mem0 / LangGraph Checkpoint | ⭐⭐⭐⭐ 2025 年新兴热点 |

**核心理念**：把 Context 当作"LLM 的内存数据库"来管理——有 schema、有索引、有压缩、有失效机制。

## 四、Harness Engineering：把 LLM 套进"缰绳"

Harness 原意是"马的挽具"——把 LLM 这匹"野马"装上缰绳，让它按人类预期的方式工作。具体包括工具调用管理、状态管理、错误兜底、日志埋点、超时控制等。

如果说 LLM 是大脑，Harness 就是 Agent 的"身体 + 神经系统"。

> Harness Engineering

| 工具调用管理 | 状态管理 | 错误兜底 |
| --- | --- | --- |
| Tool 注册 / 路由 / 重试 / 限流 / 熔断 | 会话态 / 任务态 / 全局态 | 重试 / 降级 / 旁路 / 人工接管 |

| 代表工具 | 成熟度 |
| --- | --- |
| LangChain / LangGraph / LlamaIndex / Haystack / AutoGen | ⭐⭐⭐⭐⭐ 业界框架扎堆的赛道 |

**关键能力**：Harness 是 Agent 能不能"上生产"的决定性因素。光调 OpenAI API 只能跑 Demo，必须配 Harness 才能稳定运行。

## 五、Loop Engineering：设计 Agent 自我循环

Agent 与 LLM 的最大区别是：Agent 能自己决定下一步做什么、并循环执行直到任务完成。Loop Engineering 就是设计这个"自我循环"——包括循环的入口、出口、终止条件、Step 预算。

> Loop Engineering

| 三大模式 | 终止条件 | 资源预算 |
| --- | --- | --- |
| ReAct Loop / Reflexion Loop / Plan-Execute Loop | 任务完成 / Step 用尽 / 超时 / 置信度达标 | Step Budget / Cost Budget / Time Budget |

| 代表实现 | 成熟度 |
| --- | --- |
| LangGraph Loop / AutoGen GroupChat / CrewAI Process | ⭐⭐⭐⭐ Loop 设计已成 Agent 标配 |

### 关键提醒 ：不设计终止条件的 Agent 一定会死循环。Step 预算（max_steps）+ Cost 预算（max_cost）+ 超时 是三大保命法宝。

## 六、Memory Engineering：让 Agent 拥有"长期记忆"

LLM 默认是无状态的，每次对话都是"金鱼脑"。Memory Engineering 让 Agent 能记住用户偏好、历史会话、关键事实，并在未来对话中检索调用。

> Memory Engineering

| 三层记忆 | 写入策略 | 检索架构 |
| --- | --- | --- |
| 短期（Buffer）/ 长期（Vector + KG）/ 工作（Scratchpad） | 全量 / 滑动窗口 / 重要性评分 / Mem0 范式 | 向量 + BM25 + Cross-Encoder + 时间衰减 |

| 代表工具 | 成熟度 |
| --- | --- |
| Mem0 / LangGraph MemoryStore / Letta / Zep | ⭐⭐⭐⭐ 工程化框架趋于稳定 |

**延伸阅读**：本系列 _20_记忆系统详解.html 已深度覆盖 18 节内容。

## 七、Tool Engineering：让 LLM 用得顺手

Tool Engineering 是关于"工具设计、定义、调度、错误处理"的工程。很多人以为工具调用只是"让 LLM 知道有哪些函数"——实际上，工具的 docstring、参数 schema、错误信息、并行/串行策略都会显著影响调用效果。

> Tool Engineering

| 工具定义 | 工具选择 | 工具编排 |
| --- | --- | --- |
| JSON Schema / docstring / Few-shot / 错误说明 | 7±2 法则 / 路由 / 抽象 / 分层 | DAG / 并行 / 串行 / 失败兜底 |

| 代表规范 | 成熟度 |
| --- | --- |
| OpenAI Function Calling / Anthropic Tool Use / MCP / A2A | ⭐⭐⭐⭐⭐ MCP 协议已成行业标准 |

### 经验法则 ：单次对话暴露的工具不要超过 7±2 个；工具 docstring 要包含「使用场景 + 参数含义 + 返回结构 + 失败模式」四要素。

## 八、RAG Engineering：把外部知识拉进来

RAG (Retrieval-Augmented Generation) 是 Agent 接入私有知识的标准范式。RAG Engineering 包含 Embedding 模型选型、文档切分、索引构建、检索策略、重排序、引用证据等。

> RAG Engineering

| 切分策略 | 检索架构 | 质量控制 |
| --- | --- | --- |
| 语义切分 / 层级切分 / 父子文档 / Overlap | 向量 + BM25 + 重排 + 混合检索 | 引用证据 / 置信度 / 拒答兜底 |

| 代表工具 | 成熟度 |
| --- | --- |
| Pinecone / Milvus / Qdrant / Weaviate / pgvector | ⭐⭐⭐⭐⭐ 知识库是 Agent 的标配 |

**延伸阅读**：本系列 _13_生产级向量库详解.html / _14_ReAct与RAG双核.html / _15-19_RAG实战.html 5 篇已系统覆盖。

## 九、Evaluation Engineering：让优化有据可循

"没有评测，Agent 就是黑盒"。Evaluation Engineering 包括离线评测集、线上 A/B、LLM-as-Judge、人工评测、回归测试等，是 Agent 迭代闭环的核心驱动力。

> Evaluation Engineering

| 离线评测 | 线上评测 | LLM-as-Judge |
| --- | --- | --- |
| 黄金集 / 单元测试 / 回归测试 | A/B / 用户反馈 / 埋点 | 多模型交叉 / 维度评分 |

| 四维度评估 | 成熟度 |
| --- | --- |
| 质量 + 延迟 + 成本 + 合规 | ⭐⭐⭐ 仍是业界难点 |

**关键理念**：评测先行于优化。先有"什么算好"的标准，才能谈"如何更好"。没有黄金集的 Agent 系统，不配谈迭代。

## 十、Guardrail Engineering：守住 Agent 的安全边界

Agent 能调工具、能执行代码、能访问数据库——这意味着风险敞口比传统软件大得多。Guardrail Engineering 是关于"在 Agent 的输入、输出、执行三个环节设置安全护栏"的工程。

> Guardrail Engineering

| 输入防护 | 输出过滤 | 权限控制 |
| --- | --- | --- |
| Prompt Injection 检测 / 输入消毒 / 角色锁定 | 敏感词 / PII 检测 / 幻觉检测 | RBAC / 审批点 / 沙箱 |

| 合规审计 | 成熟度 |
| --- | --- |
| 完整 Trace / 决策可回溯 / 监管可查 | ⭐⭐⭐⭐ 金融/医疗刚需 |

### 核心理念 ：Agent 系统"不设护栏 = 不上生产"。每一层护栏都要有 fail-secure 默认——宁可不答，不能答错。

## 十一、Observability Engineering：看得见的系统

"可观测性"是云原生时代的核心概念。Agent 的可观测性包括 Trace 串联、Token 计量、失败告警、行为回放等——让系统"透明化"，出问题能快速定位。

> Observability Engineering

| Trace 串联 | Token 计量 | 失败告警 |
| --- | --- | --- |
| OpenTelemetry / Langfuse / LangSmith | 输入/输出/Cache 分项 | 错误率 / 延迟 / 成本告警 |

| 行为回放 | 成熟度 |
| --- | --- |
| 会话重放 / 决策可重做 | ⭐⭐⭐⭐ 框架扎堆 |

**价值**：可观测性 = Agent 系统的"心电图"。没有 Trace 就没有 debug，没有 debug 就没有迭代。

## 十二、12 类 Engineering 横评矩阵

这一节给面试官画一张完整的工程地图：

> 12 类 Engineering 横评矩阵

| ** Engineering ** | ** 层级 ** | ** 核心目标 ** | ** 成熟度 ** |
| --- | --- | --- | --- |
| ** Prompt ** | 设计层 | 让模型听懂指令 | ⭐⭐⭐⭐⭐ |
| ** Context ** | 设计层 | 管理 LLM 工作记忆 | ⭐⭐⭐⭐ |
| ** Tool ** | 设计层 | 让 LLM 用得顺手 | ⭐⭐⭐⭐⭐ |
| ** RAG ** | 设计层 | 接入外部知识 | ⭐⭐⭐⭐⭐ |
| ** Harness ** | 运行层 | 把 LLM 套进缰绳 | ⭐⭐⭐⭐⭐ |
| ** Loop ** | 运行层 | 设计 Agent 自我循环 | ⭐⭐⭐⭐ |
| ** Memory ** | 运行层 | 长期记忆与状态 | ⭐⭐⭐⭐ |
| ** Workflow ** | 运行层 | 多步骤流程编排 | ⭐⭐⭐⭐ |
| ** Evaluation ** | 保障层 | 让优化有据可循 | ⭐⭐⭐ |
| ** Guardrail ** | 保障层 | 守住安全边界 | ⭐⭐⭐⭐ |
| ** Observability ** | 保障层 | 看得见的系统 | ⭐⭐⭐⭐ |
| ** Cost ** | 保障层 | 让 Agent 算得过来账 | ⭐⭐⭐ |

## 十三、组合策略：不同场景需要的 Engineering

不是每个项目都需要 12 大工程全覆盖。不同业务场景需要不同组合：

> 场景 → Engineering 组合

| 客服 Agent | 研发 Copilot | 数据分析 Agent |
| --- | --- | --- |
| Prompt + Tool + Memory + Harness + Guardrail + Observability + Evaluation | Prompt + Context + Tool + RAG + Harness + Loop + Cost | Prompt + Tool + RAG + Guardrail + Evaluation + Observability |

| 多 Agent 协作 | 创业团队 MVP | 企业级生产 |
| --- | --- | --- |
| Workflow + Harness + Loop + Guardrail + Observability | Prompt + Context + Tool + Harness（最少必要） | 12 大全套 + 治理体系 |

**选型原则**：先做最少必要（MVP），再按业务复杂度叠加。Demo 阶段 4 个就够，生产阶段 8-12 个都要有。

## 十四、真实生产案例

| 案例一：某 SaaS 公司 3 个月从 Demo 到上线 | 案例二：电商大促客服系统（Engineering 全套） |
| --- | --- |
| 第 1 个月：Prompt + Context + Tool + Harness（4 件套跑通 MVP）。 第 2 个月：加 RAG + Memory（接入知识库 + 长期记忆）。 第 3 个月：加 Evaluation + Guardrail + Observability（通过金融客户合规审计）。 结果：3 个月拿到第一个付费客户，单位人力产出 ×5。 | Prompt + Context：明确客服话术与边界。 Tool + RAG：订单/物流/退换 API + 商品知识库。 Harness + Loop：超时熔断 + 自动转人工。 Memory + Guardrail：用户画像 + 敏感业务（退款）双档审批。 Observability + Evaluation：Trace + Token 计量 + 黄金集 + 线上 A/B。 结果：双11 客服人力节省 60%，首响 4s→1.2s，差评率反降 23%。 |

| 案例三：金融风控 Agent（保障层为主） | 案例四：创业团队"AI 全栈工程师"提效 |
| --- | --- |
| 设计层用 Prompt + Tool + RAG（合规话术）。 运行层 Harness + Loop（强流程审批）。 保障层 Evaluation + Guardrail + Observability（重头戏）： • Evaluation：每条输出经 LLM-as-Judge + 人工抽检。 • Guardrail：金额阈值 + 强审批点 + 审计日志。 • Observability：完整 Trace + 决策可重做。 结果：监管检查零问题，人工替代率 64%。 | 3 人团队用 Claude Code + Aider 提效 5 倍，但踩坑不少。 关键：① PRD 用 Markdown 标准化（Context） ② 每个组件有单测（Evaluation） ③ 自动 PR + 自动 review（Harness + Observability） ④ 生产部署必须人工二次确认（Guardrail）。 教训：MVP 阶段不要堆 Engineering，先做 4 件套（Prompt/Context/Tool/Harness）跑通，再补其他。 |

**案例启示**：12 大 Engineering 不是"都要做满"，而是"按场景组合"。MVP 阶段 4 件套，生产阶段 8-12 件套，企业级治理再加审计与合规。

## 十五、面试误区陷阱

| 误区一：把 12 个 Engineering 当名词背 | 误区二：忽视 Engineering 之间的协同 |
| --- | --- |
| 背出名字 ≠ 理解内涵。面试官追问"Context Engineering 怎么做"，只会说"管理上下文"是不够的 | 不是"做 12 个独立的项目"，而是一个体系——Prompt 错了 Evaluation 测不出来，Guardrail 缺了 Observability 抓不到 |

| 误区三：MVP 阶段堆全套 | 误区四：以为 Harness = 框架 | 误区五：Evaluation 只做离线 |
| --- | --- | --- |
| 创业团队一上来就做 12 件套，结果 3 个月还在搭框架，没机会验证业务 | 框架只是 Harness 的载体，Harness 本身是"工程能力"——状态管理、错误兜底、超时控制这些 | 没有线上 A/B 和用户反馈，Evaluation 就是自嗨——数据好看但用户不买账 |

| 正确做法 |
| --- |
| ：① 选 3-4 个你深入的 Engineering 讲透 ② 强调 Engineering 之间的协同 ③ 用真实场景说明组合策略 ④ 体现"工程取舍"——什么不做比做什么更能体现判断力 |

### 关键提醒 ：面试官问"你会哪些 Engineering"，标准答法不是"我会 12 个"，而是"我最深入的是 X / Y / Z，这 3 个能拿出手"。

## 十六、面试答题四段式

| ① 画地图 | ② 挑重点 | ③ 讲协同 | ④ 谈取舍 |
| --- | --- | --- | --- |
| 先用三层（设计/运行/保障）× 12 类 Engineering 画一张全景图，让面试官知道你视野完整。 关键词：全景、分层、12 类。 | 选 3-4 个你最深入的 Engineering 讲透：背景、目标、关键能力、工具、落地难点。 关键词：深入、案例、数据。 | 强调 Engineering 之间的依赖与组合——Guardrail 依赖 Observability，Evaluation 依赖 RAG + Tool 等。 关键词：组合、依赖、协同。 | 不同场景的 Engineering 组合不同——MVP 4 件套、生产 8 件套、企业级 12 件套，体现工程判断力。 关键词：取舍、MVP、治理。 |

12 大 Engineering = 设计层（4）+ 运行层（4）+ 保障层（4），全景视角 + 重点深入 + 协同组合 + 工程取舍

**面试加分项**：能讲出"我做了 8 件套但故意不做 Cost Engineering 的原因"——比"我全做了"更能体现工程判断力，因为面试官在意的是"你知道什么时候该停"。

> 常见追问与标准答法

| Q1: 你最熟的 Engineering 是什么？ | Q2: 这些 Engineering 怎么选？ |
| --- | --- |
| 答法：选 3-4 个 + 真实生产数据。 例：「我做过 8 件套，最熟 Harness + Evaluation + Guardrail——曾用 LangGraph 重构 Harness 把 P95 从 8s 降到 2.1s」 | 答法：业务特征 + 风险等级 + 资源约束。 例：「金融场景优先 Guardrail + Evaluation + Observability；MVP 阶段优先 Prompt + Tool + Harness + Context」 |

| Q3: Harness 和 Loop 的区别？ | Q4: Context 和 Prompt 的区别？ |
| --- | --- |
| Harness 是"容器"——管理 Agent 的运行状态、工具调用、错误处理。 Loop 是"循环结构"——Agent 怎么一步一步往下走。Harness 包含 Loop，Loop 是 Harness 的核心能力之一。 | Prompt 是静态文本（System + User message）。 Context 是动态信息流（Prompt + Tool Defs + Tool Results + History + Retrieved Docs）。 Context Engineering 是"管理动态信息流"的工程，Prompt Engineering 是"写好静态文本"的工程。 |

| Q5: 没有 Evaluation 能上生产吗？ | Q6: Agent 系统的最大坑是什么？ |
| --- | --- |
| 不能。Evaluation 是 Agent 系统的"心电图"——没有评测就不知道系统好不好，更不知道如何优化。哪怕 Demo 阶段也要有 50-100 条黄金集。 | Loop 没设计终止条件 → 死循环 → Token 烧光 → 服务崩溃。 必修三件套：max_steps + max_cost + max_time 三大 Budget。 |

## 十七、面试总结：工程化能力 = Agent 工程师的分水岭

面试官问"你怎么做 Agent"，本质是在考察：

- 地图视野 ：你知不知道 Agent 系统的全貌？12 大 Engineering 听过几个？
- 重点深度 ：你最熟的 3-4 个 Engineering 能讲多透？有真实生产数据吗？
- 工程取舍 ：什么场景该用什么组合？为什么不做 Cost？
- 协同能力 ：Engineering 之间怎么配合？Guardrail 缺了 Observability 会怎样？

Agent 工程师的竞争壁垒 = LLM 基础 × 工程化深度 × 业务场景理解

**面试加分项**：能说出"哪些 Engineering 你故意不做、为什么不做"——这是更高阶的工程判断力，能让你从"会用工具的人"升级为"能管系统的人"。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzI0ODU0MjkwOA%3D%3D&mid=2247484002&idx=1&sn=8ba1f86c919f138e569535c049147902&chksm=e99e61b1dee9e8a7cdd510bae741ea0e1a5f96494d354bb7494a3317b4758f6d9fd72a48e3eb
