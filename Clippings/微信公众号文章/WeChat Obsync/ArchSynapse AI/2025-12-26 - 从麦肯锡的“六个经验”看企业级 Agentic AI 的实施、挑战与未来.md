---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651037363&idx=1&sn=0c6b80bb8ed4b4a3727c83772cb2ecaf&chksm=81202a26b657a330e274c96fc72c71d75322c53e4410b9ed55932ace1e7021f34a1298cb107d"
title: "从麦肯锡的“六个经验”看企业级 Agentic AI 的实施、挑战与未来"
account: "ArchSynapse AI"
published_at: "2025-12-26 00:00:00"
saved_at: "2026-11-14 13:19:16"
sync_id: "art_b8647fcb97f84deb917adff0e4c76203"
parse_status: "ok"
---

# 从麦肯锡的“六个经验”看企业级 Agentic AI 的实施、挑战与未来

# 书犹药也，善读之可以医愚。

## 核心洞察：从技术驱动到系统工程的范式转移

在探讨企业如何成功部署 Agentic AI 之前，必须首先深刻理解其内涵以及当前市场所面临的巨大现实鸿沟。Agentic AI 并非传统人工智能（AI）的简单延续，而是一种**具备自主性、目标导向性和环境交互能力**的全新范式 [33, 53]。它与只能执行预设规则的聊天机器人或自动化脚本有着本质区别，能够自主地设置目标、做出决策并独立采取行动，无需人类直接干预 [5]。这种能力使其成为推动生产力革命的关键引擎，但同时也引入了前所未有的复杂性、风险和组织挑战。然而，市场的热情与实际的落地效果之间存在着巨大的差距。尽管高达 92% 的企业计划在未来三年增加 AI 投资，甚至有近 80% 的公司已在至少一个业务功能中使用生成式 AI 解决方案，但真正能规模化产生可衡量业务影响的企业却寥寥无几 [66, 67]。数据显示，只有约 30% 的软件厂商能够公布其 AI 部署的量化投资回报率（ROI），仅有 1% 的企业达到了 AI 部署的“成熟”阶段，定义为 AI 已全面融入工作流并驱动显著的商业成果 [36, 82, 84]。这一被称为“落地鸿沟”的现象，正是 McKinsey 总结的“六个经验”所要解决的核心问题。

McKinsey 的这六个经验——“工作流重设计”、“审慎选型”、“停止 ‘AI 垃圾’”、“端到端追踪”、“规模化复用”以及“人机协作”——并非孤立的技术建议，而是共同指向一个根本性的结论：Agentic AI 的成功实施是一项复杂的**系统工程**，而非单纯的技术项目 [28, 32]。这一认知构成了所有后续讨论的基石。这意味着，企业的成功转型必须超越对单个 Agent 的关注，转向对端到端工作流、人机协同模式以及治理框架的重新设计。失败的案例往往源于将 Agent 视为一种可以随意插入现有僵化流程的“插件”，结果不仅未能提升效率，反而放大了原有流程的瓶颈和缺陷，导致“人被 Agent 绕晕” [28, 50]。成功的实践则始于深刻的业务理解，并以此为起点，重新思考人、流程和技术的互动方式 [29]。因此，Agentic AI 的本质是一场深刻的组织变革，它要求领导者和执行者从根本上转变思维，从关注“是什么”（what）转向关注“怎么做”（how）和“为什么”（why）。这种范式转移要求**企业不仅要投入资金购买先进的模型和框架，更要投入资源去培养新的思维方式、调整组织结构、重塑企业文化，并建立一套全新的治理体系**。这不仅是技术层面的升级，更是对整个商业模式、运营模型和人才战略的全面重塑 [27, 44]。

这一系统工程的转型体现在多个层面。首先是工作流层面，Agentic AI 要求企业进行彻底的业务流程再造（BPR），而不是简单的流程自动化 [80]。其次是人才层面，它催生了对**“T 型”或“M 型”复合型人才**的需求，他们既懂技术又懂业务，能够在人机协作中扮演教练、监督者和合作者的角色 [44]。再次是组织结构层面，传统的层级金字塔正在被更扁平、更灵活的“人+Agent”混合团队所取代，团队的价值单元也从单一的任务完成转变为混合能力的组合 [44]。最后是领导力层面，领导者自身也需要进化，从传统的指令发布者转变为系统架构师和文化塑造者，他们需要更强的技术敏锐度、系统思维能力和伦理决策能力，以引导组织在变革中行稳致远 [44]。因此，McKinsey 的六个经验共同描绘了一幅通往企业级 Agentic AI 成功的全景图，它强调的不是某项技术的突破，而是组织整体能力的系统性提升。只有当企业在这些层面都做好了准备，才能真正抓住 Agentic AI 带来的历史性机遇，跨越那道看似遥远的落地鸿沟。

## 经验一：重构工作流——价值创造的根本源泉

“关键不在于智能体（Agent）本身，而在于工作流（Workflow）。”（It’s not about the agent; it’s about the workflow）是 McKinsey 六大经验中最为核心和根本的一条。这条经验直指 Agentic AI 价值实现的本质：**价值并非来源于 Agent 本身，而是源于它们被整合进的业务流程中所产生的效率提升、决策优化和创新能力的涌现**。这意味着，企业在启动 Agentic AI 项目时，首要任务不是寻找最先进的模型或最酷的 Agent 应用，而是必须对现有的业务流程进行一次彻底的审视和重构。许多 Agentic AI 项目的失败恰恰是因为将 Agent 作为一种外部工具，“嫁接”或“附加”到僵化的旧流程上，结果不仅没有带来预期的收益，反而因为 Agent 的自主性和灵活性与原有流程的刚性产生了冲突，放大了原有的瓶颈和缺陷，最终导致项目停滞不前 [28, 50]。相反，那些取得显著成效的案例，其成功的基础都是从零开始，围绕 Agent 的能力重新设计端到端的工作流 [49]。

从技术视角来看，这要求技术团队必须深入理解业务领域的知识（Domain Knowledge），并运用 Agentic Workflow Patterns 来构建新的流程架构。这些模式为如何组织 Agent 的活动提供了结构化的蓝图。例如，“规划模式”（Planning Pattern）适用于需要分解高阶目标为一系列有序子任务的场景，如员工入职流程，其中 Agent 可以负责规划、调度、执行和监控整个过程 [17]。“响应式执行模式”（Reactive Execution Pattern）则适用于需要实时响应事件的场景，如 IT 工单分诊，Agent 监听事件输入，根据上下文进行分类和响应 [17]。“迭代精炼模式”（Iterative Refinement Pattern）则用于需要不断生成、评估和改进输出的场景，例如撰写知识库文章，Agent 可以循环往复地生成初稿、自我评估、并根据反馈进行修改，直到达到预定的质量标准 [17]。这些模式明确映射了人类解决问题的思维过程，使得 Agentic 系统能够处理传统自动化难以应对的复杂任务 [17]。一个典型的成功案例是欧洲一家保险公司，他们并没有简单地让 Agent 去处理理赔申请，而是重新设计了整个销售和客户服务工作流。他们引入了知识 Agent 来集中管理超过 1000 份政策文档，教练 Agent 来自动审查 95% 的销售通话（此前仅为 3%），以及集成 Agent 来连接 CRM 和门户网站，实现了单点登录和实时仪表盘 [35]。这一系列工作流的重构，最终带来了 25% 的通话时间缩短和客户满意度的大幅提升，其价值远非一个孤立的 Agent 所能企及。

![](附件资源/从麦肯锡的“六个经验”看企业级%20Agentic%20AI%20的实施、挑战与未来/img_1.png)

对于管理者而言，理解这一经验的深层含义至关重要。Agentic AI 项目本质上是一次业务流程再造（BPR），其投资回报（ROI）的计算也必须超越单一 Agent 的成本效益分析，转而评估整个工作流重塑后的综合价值。这种价值是多维度的，包括但不限于：人力成本的节约，研究表明 Agentic AI 可以减少 25% 至 40% 的员工低价值工作时间 [7]；运营效率的提升，AI 赋能的工作流可以将业务流程速度加快 30% 至 50% [7]；错误率的降低，从而规避潜在的财务损失和声誉风险；以及收入的增长，例如通过更精准的营销和更快的客户服务响应 [33]。例如，一家金融企业通过部署 Agentic AI 系统来自动化季度财务报告，该系统能够自动从销售、法律、人力资源等多个部门获取数据，进行清洗、分析、撰写报告并生成风险摘要 [69]。这项工作流的重构，将报告编制时间从 15 个业务日锐减至 35 分钟，同时将成本降低了超过 99%，并将错误率减少了九成，最终使利益相关者的满意度从 72% 跃升至 91% [69]。这个案例生动地说明，ROI 的来源在于工作流的整体优化，而不是某个环节的局部改善。因此，管理者在立项 Agentic AI 项目时，必须锚定具体的业务痛点和客户价值，定义清晰的 KPI，如周转时间的缩短、客户投诉的下降或市场份额的增加，而不是仅仅追求模型的准确率或新颖的技术指标 [50]。

| 工作流重构 vs. 流程自动化对比 | 流程自动化 (Automation) | 工作流重构 (Workflow Redesign) |
| --- | --- | --- |
| ** 核心思想 ** | 将现有流程电子化、标准化，提高执行效率。 | 重新思考业务目标，利用 AI Agent 的能力设计全新的、更高效的工作流程。[80] |
| ** 关注点 ** | 优化现有步骤，减少人工干预。 | 重新定义任务、责任和信息流，可能完全消除某些步骤。[44] |
| ** 技术依赖 ** | RPA、规则引擎、API 集成。 | LLMs、Reasoning Engines、Multi-agent Systems。[8, 71] |
| ** 变化范围 ** | 对现有系统进行增量改进。 | 可能涉及企业架构、组织结构和文化的颠覆性变革。[32] |
| ** 成功标志 ** | 成功地将任务从手动转移到自动化。 | 实现业务成果的根本性改善，如收入增长、客户体验提升。[50] |
| ** 典型场景 ** | 自动化发票处理、数据录入。 | 赋能 AI-native 渠道进行超个性化服务、重构供应链预测与补货逻辑。[27] |

## 经验二与三：审慎选型与质量控制——超越技术炒作

继“工作流重设计”之后，第二和第三个经验——“智能体（Agents）并非总是最佳解决方案”（Agents aren’t always the answer）与“杜绝劣质 AI 输出”（Stop “AI slop”）——共同构成了对 Agentic AI 开发过程的理性约束和质量保障。这两条经验提醒我们，在激动人心的技术浪潮面前，必须保持清醒的头脑和严谨的态度。它们倡导一种务实的技术选型哲学和一种对 Agent 生命周期的精细化管理方法，旨在避免盲目跟风导致的资源浪费和质量低下，确保 Agentic AI 的投资能够产生真正的、可持续的价值。

### 智能体（Agents）并非总是最佳解决方案

“智能体（Agents）并非总是最佳解决方案”这一经验强调了技术选型的审慎性。它明确指出，Agentic AI 并非解决所有问题的万灵药，对于许多特定类型的业务场景，更为简单、稳定且经济高效的传统方法可能是更优的选择。特别是对于那些高度标准化、低变异性的任务，采用传统的规则引擎、RPA（机器人流程自动化）或简单的 LLM 提示（prompting）可能比构建一个复杂的、具有学习能力的 Agent 系统更具成本效益 [13, 80]。设计过度复杂的 Agent 系统往往会引入不必要的复杂性、脆弱性和维护成本，甚至可能因为其内在的不确定性而适得其反。例如，在处理标准的贷款申请审批流程或定期的监管信息披露时，一个基于明确定义规则的系统可能比一个 Agent 更可靠、更易于审计和验证。因此，技术团队在面对一个新需求时，不应立即将其归类为“Agentic AI 问题”，而应首先进行一个详细的评估，分析任务的特性，如任务的变异性、决策的复杂度、所需记忆的长度以及对实时性的要求。**只有当任务符合“松散定义的步骤、多路由解决、高级别分类、丰富的上下文依赖”等特征时，才应考虑采用 Agentic 工作流** [17]。这种审慎的选型过程有助于将有限的资源集中在那些能够最大化发挥 Agentic AI 优势的关键领域，避免在边缘地带进行无效的探索。

### 杜绝劣质 AI 输出

与此相辅相成的是“杜绝劣质 AI 输出”的经验，它直指 Agentic AI 开发过程中的质量控制问题，倡导一种“员工招聘”的思维模式。这意味着，组织在对待每个 Agent 时，都应该像对待一位新雇员一样，为其设定清晰的“职位描述”（Job Description）、提供严格的“岗前培训”、建立科学的“绩效考核体系”、并持续提供“结构化的反馈循环” [28, 81]。这不仅仅是技术上的比喻，而是对高质量 Agentic AI 开发流程的深刻洞察。首先，**Agent 必须有明确的职责边界和性能指标，不能是模糊不清的“全能选手”**。其次，Agent 的训练和测试过程需要精心设计，类似于人类员工的上岗培训，确保其行为符合业务逻辑和合规要求。第三，必须建立持续的评估机制，定期检查 Agent 的表现，就像对员工进行绩效评估一样，及时发现并纠正其偏离目标的行为。最后，反馈循环是 Agent 学习和进化的核心，无论是来自用户的显式反馈，还是来自系统运行数据的隐式反馈，都必须被有效捕获和利用，以持续优化 Agent 的性能 [13]。这一理念要求技术团队投入大量资源来构建强大的观测（Observability）和评估（Evaluation）基础设施。例如，通过 LangSmith 等工具进行链式调试、版本控制和性能监控 [75, 76]，或者设计专门的评估数据集来系统性地测试 Agent 在特定任务上的表现，确保其输出的准确性、一致性和安全性。

从管理者的角度看，这两个经验共同指向了一个核心诉求：**质量优于数量，稳健优于冒进**。管理者需要认识到，高质量的 Agentic AI 产品背后是持续的研发投入和严谨的流程管理。ROI 的计算不仅要包括最终的业务成果，还应涵盖因 Agent “出错”而导致的运营损失和修复成本。因此，**投资于评估和验证流程本身就是一种至关重要的风险管理**。此外，这种精细化的管理方法也有助于建立内部的信任。当管理层看到团队在引入新 Agent 之前进行了充分的论证和测试，并且建立了完善的监控和改进机制时，他们就更有可能批准更多的 Agentic AI 项目，从而形成一个正向循环。反之，如果一个组织充斥着未经深思熟虑、质量低劣的“AI 垃圾”，那么任何后续的努力都将事倍功半，甚至会引发对整个 Agentic AI 战略的怀疑和抵制。因此，将“审慎选型”和“质量控制”作为 Agentic AI 战略的两大支柱，是确保长期成功的关键所在。

## 经验四至六：透明度、规模化与人机协作——构建可持续的 Agentic 生态系统

随着企业开始走出试点阶段，迈向规模化应用，第四、第五和第六条经验——“让每一步都易于追踪和验证”（Make it easy to track and verify every step）、“最佳用例就是可复用的用例”（The best use case is the reuse case）以及“人类依然不可或缺，但其角色和人数将发生变化”（Humans remain essential, but their roles and numbers will change）——便显得愈发重要。这三条经验共同勾勒出了构建一个可持续、可扩展且值得信赖的Agentic生态系统的蓝图。它们分别聚焦于三个核心支柱：透明度与治理、资产化与效率，以及人机共生的未来。

### 让每一步都易于追踪和验证

“让每一步都易于追踪和验证”强调了在动态、非线性的 Agentic 工作流中，透明度和可追溯性的极端重要性。由于 Agentic AI 的决策过程往往是多步推理、调用多种工具的结果，一旦出现问题，其根源极难追溯。为了应对这一挑战，必须在工作流的每一个步骤中嵌入可观测性（Observability），详细记录下 Agent 的思考过程（Chain-of-Thought）、使用的工具、获取的数据以及做出的决策 [13, 34]。这种端到端的可见性不仅是诊断故障、进行根因分析的必要条件，也是建立信任、满足强监管行业（如金融、医疗）合规要求的基础 [47]。为了实现这一点，技术架构上催生了“AI Control Plane”或“AI 安全网关”的概念，这是一个位于 Agent 和数字资源之间的基础层，提供三大核心能力：全面的安全强制执行（如实时检测提示注入）、全面的可观测性与可追溯性（如不可变的审计日志和完整的性能指标），以及集中的治理与合规（如敏感信息脱敏和高风险交易的人机审核）[31]。LangGraph 等先进的 Orchestration 框架通过其状态图（State Graph）的设计，天然支持在任意节点设置中断（Interrupt）和检查点（Checkpoint），使得在执行过程中暂停、审查 Agent 的状态和决策，并允许人类介入修改，从而极大地增强了系统的可控性和可靠性 [12, 18]。

### 最佳用例就是可复用的用例

“最佳用例就是可复用的用例”则聚焦于规模化和资产化，旨在解决 Agentic AI 开发成本高昂和周期过长的问题。为了实现规模效应并降低长期成本，企业应该致力于构建可重复使用的 Agent 组件、共享工具库和统一的开发平台，而不是为每个新需求都从零开始。这类似于软件开发中的模块化和微服务理念，能够极大地加速新项目的启动速度并保证质量的一致性 [13]。这一理念推动了“Agentic AI Mesh”架构的发展，它是一个由领域专用的微调模型、受管的数据基础设施、集成层、可观测性工具以及人机协作机制组成的模块化、可互操作的网络 [34, 66]。在这个架构中，企业可以创建通用的 Agent 模板、可插拔的工具封装，并通过开放标准（如 Agent-to-Agent 协议）实现不同 Agent 之间的无缝协作。研究表明，通过这种方式构建可复用的组件，可以削减 30% 至 50% 的非必要工作量，这对于希望快速扩展 Agentic AI 能力的企业来说是一个巨大的吸引力 [81]。管理者应将投资于构建中央化的 Agent 开发平台（如 Azure AI Foundry 或自建平台）视为战略性举措，这不仅能促进知识沉淀和能力共享，还能加强治理，确保所有 Agent 的开发都遵循统一的标准和最佳实践 [13]。

### 人类依然不可或缺，但其角色和人数将发生变化

最后，“人类依然不可或缺，但其角色和人数将发生变化”揭示了 Agentic AI 时代人与机器关系的深刻变革。Agentic AI 的目标并非完全取代人类，而是增强人类的能力，并将他们从重复性、低价值的工作中解放出来，专注于更高层次的战略判断、创造性解决问题和处理边缘案例 [27, 44]。因此，人类的角色正在从“执行者”转变为“监督者”、“教练”和“合作者”。为了实现这种新型协作，技术架构必须深度集成智能的人在环路（Human-in-the-Loop, HITL）机制。HITL 不应是简单的“开关”式的强制审批，而应是智能的、基于阈值的、上下文感知的介入系统 [9]。例如，当 Agent 的置信度低于某个阈值、遇到高风险交易（如大额转账）、或检测到异常情况（如身份信息不匹配）时，系统才会触发人工介入 [9, 10]。这种智能的 HITL 机制可以在保证安全和准确性的前提下，最大限度地保留自动化带来的效率优势。LangGraph、CrewAI 等主流框架都提供了原生的 HITL 支持，允许开发者轻松地在工作流中插入人类审批节点 [12]。对于管理者而言，最大的挑战是如何重塑组织结构、岗位职责和绩效管理体系来适应这种新的工作模式。这涉及到大规模的技能再培训（Reskilling/Upskilling），培养既懂业务又懂 AI 的“M 型”或“T 型”复合人才，并重新设计 HR 系统，以跟踪和评估人与 Agent 团队的混合绩效 [27, 44]。

## 宏观趋势与治理挑战：从孤岛到协同，从被动到主动

深入分析 McKinsey 的六个经验，我们可以识别出几个贯穿始终的宏观趋势和由此产生的治理挑战。这些趋势标志着 Agentic AI 正在从早期的实验性应用走向更深层次的组织融合，同时也对企业提出了更高的要求。其中最为突出的两个趋势是：从孤立的 Agent 走向协同的多 Agent 生态系统，以及从被动的安全响应走向主动的嵌入式治理。

### 从“孤岛式” Agent 向“协同式”多 Agent 生态系统的演进

第一个宏观趋势是从“孤岛式” Agent 向“协同式”多 Agent 生态系统的演进。早期的 Agentic AI 项目往往局限于单一 Agent 处理单一任务，例如一个 Agent 负责邮件分类。然而，真正的颠覆性价值来自于多个专业化 Agent 之间的协同工作，它们可以分工合作，共同解决一个复杂的业务问题 [8]。KPMG 提出的 Agent 分类法为我们描绘了这一演进路径：从处理结构化任务的“任务者”（Taskers），到自动化端到端流程的“自动化器”（Automators），再到作为人类同事的“协作者”（Collaborators），最终发展到协调整个 Agent 生态系统的“编排器”（Orchestrators）[8]。实现这种协同需要先进的 Agentic Orchestration（编排）技术。这已经远远超出了简单的 API 调用顺序，它涉及 Agent 间的通信协议（如 Google A2A Protocol）、状态同步、任务动态路由和冲突解决等一系列复杂的系统工程问题 [19, 58]。LangGraph 等图状框架因其对状态管理和复杂控制流的支持而备受青睐，它们能够清晰地表达 Agent 之间的协作关系 [13]。对于管理者而言，这意味着治理的重心需要从管理单个项目转向管理一个 Agent 生态系统。这要求建立新的治理模型，明确每个 Agent 的责任边界、数据所有权和决策权限，并建立全生命周期的管理能力，例如 Kyndryl 提供的从 Agent 发现、注册、测试认证到持续监控的数字信任套件 [4]。

### 从“被动响应”到“主动治理”

第二个宏观趋势则是治理范式的转型：从“被动响应”到“主动治理”。随着 Agent 自主性的不断增强，传统的静态、被动的安全和合规措施已不再适用。Agentic AI Governance 必须是动态的、嵌入式的，即在 Agent 设计之初就将合规性、安全性和伦理要求内化于其行为之中 [5]。Kyndryl 提出的三层次治理框架为这一转型提供了清晰的蓝图：第一层是“基础层”，涵盖隐私、透明度、安全等基本要求；第二层是“风险层”，根据应用的风险等级实施差异化的管控，例如零售聊天机器人只需基本监控，而银行的争议处理 Agent 则需要经过严格的预部署测试和实时监督；第三层是“社会层”，涉及更广泛的伦理考量、社区参与和公共政策投入 [2]。在技术实现层面，这催生了多种主动治理机制。首先是“**身份优先的安全架构**”，以应对 Agent 数量指数级增长带来的身份管理挑战，这要求实现短时效的凭据、委托链和零信任访问控制 [3]。其次是“嵌入式合规”，即将法规要求（如 GDPR、EU AI Act Article 14）直接编码到 Agent 的设计和运行逻辑中，实现实时监控和自动风险预警 [3, 5]。最后是“自我调节机制”，Agentic Governance 框架要求 AI 系统具备自我监控、自我修正和向上级汇报的能力，形成一个闭环的治理系统 [6]。参考资料中提到，一家大型航空公司因人工智能聊天机器人的误导性政策建议而被追究责任，凸显了缺乏足够护栏的严重后果，警示我们必须将主动治理置于 Agentic AI 战略的核心位置 [2]。

这些宏观趋势也带来了严峻的安全挑战。针对 Agentic AI 的各个层面，业界已经识别出一系列关键风险。[OWASP LLM Top 10 2025 报告](https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg==&mid=2651037331&idx=1&sn=00c357ca89dff0982ad5579234d9c306&scene=21#wechat_redirect)就列出了相应的攻击面，例如在感知层，存在提示注入（LLM01:2025）和敏感信息泄露（LLM02:2025）的风险；在规划层，存在过度代理（LLM06:2025）和不当输出处理（LLM05:2025）的风险；在行动层，则面临着供应链攻击（LLM03:2025）、未受限制的消耗（LLM10:2025）等威胁；而在记忆层，向量/嵌入的弱点（LLM08:2025）也可能被利用 [3]。因此，构建一个健壮的 Agentic AI 系统，不仅需要强大的推理能力，更需要一个全面的安全纵深防御体系。这包括在开发阶段进行严格的红队演练（Red-teaming），模拟各种攻击场景来发现漏洞；在部署后实施持续的 AI-MDR（Managed AI Detection and Response）监控；并建立紧急停机/关闭（Emergency Pause/Shutdown）控制，以防 Agent 失控造成严重后果 [2, 31]。

## 行动指南：面向技术团队的实现细节与面向管理者的实施路径

基于对 McKinsey 六个经验及其背后宏观趋势的深入分析，我们可以为技术团队和管理者提炼出一套更具操作性的行动指南。这些建议旨在将理论洞察转化为具体的行动计划，帮助组织在 Agentic AI 的征程中少走弯路，更有效地驾驭其带来的机遇与挑战。

### 面向技术团队的深入实现细节

技术团队是 Agentic AI 从概念走向现实的核心驱动力，他们的架构设计、开发实践和运维能力直接决定了项目的成败。为此，技术团队应重点关注以下几个方面：

- 拥抱分层架构与分离原则 ：Agentic AI 系统应被设计为一个结构化的系统，借鉴 LangChain 等框架的设计思想，将其解耦为四个核心层： 感知层 （负责解析输入，如自然语言理解和意图识别）、 规划层 （负责制定策略和行动步骤，如任务分解和工具选择）、 行动层 （负责与外部世界交互，如 API 调用和工具执行）和 记忆层 （负责保留上下文，如短期和长期记忆管理）[3]。在这一架构中，必须严格遵守“Agent 与工具分离”的原则。一个核心的决策规则是：“检测/执行 → 工具；解读/策略 → Agent” [56]。这意味着 Agent 应专注于战略性决策、情境理解和模糊性处理，而工具则应提供确定性的、原子性的、有明确输入输出契约的操作 [56]。这种分离有助于提高系统的模块化程度、可维护性和可测试性。
- 选择合适的 Orchestration 框架并内置可观测性 ：Orchestration 框架是 Agentic 系统的大脑，负责协调 Agent 的行为。技术团队应根据项目复杂度和需求选择合适的框架。对于需要严格状态管理和复杂控制流的场景，LangGraph 因其图状结构和中断/检查点功能而非常适用 [13, 18]。对于需要模拟多 Agent 对话协作的场景，AutoGen 是不错的选择 [58]。无论选择哪个框架，都必须将可观测性（Observability）作为一项核心功能内置到系统中。这意味着要在代码中显式地集成日志记录、性能监控和分布式追踪 ID，确保每个 Agent 的动作、决策和所使用的数据都有迹可循，以便于后续的调试、审计和根因分析 [13, 34]。
- 实施严格的评估流程与安全加固 ：高质量的 Agentic AI 源于持续的质量控制。技术团队应建立一套覆盖 Agent 全生命周期的评估流程，这不仅包括最终输出的准确性评估，还应监控其在整个工作流中的每一步表现 [13]。这需要结合自动化测试（如使用 NeuralTrust TrustTest 进行预部署的红队演练 [31]）和专家评审。在安全方面，必须积极应对 [OWASP LLM Top 10 2025 报告](https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg==&mid=2651037331&idx=1&sn=00c357ca89dff0982ad5579234d9c306&scene=21#wechat_redirect)和[OWASP Top 10 for Agentic Applications for 2026 报告](https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg==&mid=2651037350&idx=1&sn=01734545b18dedddced41279598ebfb0&scene=21#wechat_redirect)中列出的各种风险 [3]。具体措施包括：在感知层实施实时的提示注入检测；在行动层对工具调用施加严格的访问控制和沙箱环境；在记忆层保护向量数据库免受投毒攻击；并实施“身份优先”的安全架构，为每个 Agent 分配唯一身份和短时效凭证，以应对指数级增长的非人类身份 [3]。

### 面向管理者的实施路径

管理者是 Agentic AI 战略的制定者和推动者，他们的决策直接影响项目的资源配置、组织文化和最终成败。管理者应遵循一条务实、渐进且**以业务为中心**的实施路径：

- 战略定位与组织变革 ：CEO 和高管层必须回答三个根本性问题：我们追求什么样的 P&L 结果？谁拥有将技术决策转化为业务影响的权力和责任？哪些基础设施决策是不可逆的？ [43] 这有助于确保 Agentic AI 战略与公司整体战略紧密对齐。在组织层面，应打破部门壁垒，组建包含业务、技术、数据和法务人员的跨职能 AI Pod，以敏捷的方式推进项目 [62]。同时，必须将投资于人的技能提升（Reskilling/Upskilling）放在与技术同等重要的位置，因为人是 Agentic AI 价值实现的最终载体 [44]。
- 从小处着手，快速迭代，并建立三层治理框架 ：Agentic AI 项目不宜一开始就追求宏大叙事，而应 从具有明确 ROI 潜力的垂直应用场景入手 ，尽快交付可感知的价值，以建立信心和积累经验 [50]。在治理方面，建议建立一个如 Kyndryl 所倡导的三层框架：第一层是基础的技术安全合规（Tier 1），确保所有 Agent 都符合 ISO/IEC 42001 等标准；第二层是针对不同风险等级的应用程序的差异化管控（Tier 2），例如对金融或医疗领域的 Agent 施加更严格的控制；第三层是关乎社会伦理和公共政策的高层级治理（Tier 3），确保 AI 的应用符合更广泛的社会价值观 [2]。此外，必须明确问责制，指定高级管理人员对特定领域的 Agentic AI 系统负总责，即使出现故障也能找到责任人，这是建立信任和承担社会责任的体现 [79]。
- 投资于平台化建设与人机协作的最佳实践 ：为了实现规模化，管理者应投资于构建中央化的 Agent 开发平台或“Agent 工厂”，这可以标准化开发流程、共享可复用的组件和工具库，从而将开发效率提升 30-50% [13, 81]。在人机协作方面，管理者需要定义清晰的“人在环路”（HITL）机制。这不应是简单的手动审批，而应是基于预设阈值（如低置信度、高风险金额）的智能化介入 [9, 10]。同时，需要重新设计绩效管理体系，以奖励那些能够有效监督、指导和与 Agent 协作的团队和个人，并调整 HR 系统以跟踪和评估人与 Agent 团队的混合绩效 [27]。

总而言之，McKinsey 的“六个经验”为企业开启了一场关于 Agentic AI 的深刻反思之旅。这条路并非坦途，它要求企业从根本上转变思维，从关注“是什么”转向关注“怎么做”和“为什么”。技术团队需要从单纯的开发者转变为系统架构师和质量保障者；管理者则必须从投资者转变为变革的推动者和组织的重塑者。最终，那些能够最有效地将技术的无限可能性与人类智慧的有限边界相结合的企业，将在 Agentic AI 的时代中脱颖而出。

## 参考文献

- [2] AI Governance in the Agentic Era :https://iapp.org/resources/article/ai-governance-in-the-agentic-era
- [3] Agentic AI Framework | Identity 101 :https://www.okta.com/identity-101/agentic-ai-framework/
- [4] Kyndryl announces Agentic AI Digital Trust support for governance of AI systems :https://investors.kyndryl.com/news-releases/news-release-details/kyndryl-announces-agentic-ai-digital-trust-support-governance-ai
- [5] Agentic AI: A Governance Wake-Up Call :https://www.nacdonline.org/all-governance/governance-resources/directorship-magazine/online-exclusives/2025/q3-2025/autonomous-artificial-intelligence-oversight/
- [6] What is Agentic AI Governance? :https://bigid.com/blog/what-is-agentic-ai-governance/
- [7] How Agentic AI Is Transforming Enterprise Platforms :https://www.bcg.com/publications/2025/how-agentic-ai-is-transforming-enterprise-platforms
- [8] AI Governance for the Agentic AI Era | KPMG US :https://kpmg.com/us/en/articles/2025/ai-governance-for-the-agentic-ai-era.html
- [9] Human-in-the-Loop (HITL) :https://orkes.io/blog/human-in-the-loop/
- [10] Human-in-the-loop Agentic Systems Explained :https://medium.com/@tahirbalarabe2/human-in-the-loop-agentic-systems-explained-db9805dbaa86
- [12] Human-in-the-loop for AI Agents: Best Practices, Frameworks, Use Cases, and Demo :https://www.permit.io/blog/human-in-the-loop-for-ai-agents-best-practices-frameworks-use-cases-and-demo
- [13] One year of Agentic AI: Six lessons from the people doing the work :https://www.mckinsey.com/capabilities/quantumblack/our-insights/one-year-of-agentic-ai-six-lessons-from-the-people-doing-the-work
- [17] AI Agentic Workflows: A Complete Guide :https://budibase.com/blog/ai-agents/ai-agentic-workflows/
- [18] Human-in-the-loop AI agent with LangGraph and watsonx.ai :https://www.ibm.com/think/tutorials/human-in-the-loop-ai-agent-langraph-watsonx-ai
- [19] Team of AI Agents: The Role of the Orchestrator Agent in Agentic AI Architecture :https://www.agentx.so/mcp/blog/team-of-ai-agents-the-role-of-the-orchestrator-agent-in-agentic-ai-architecture
- [27] The agentic organization: contours of the next paradigm for the AI era :https://www.mckinsey.com/capabilities/people-and-organizational-performance/our-insights/the-agentic-organization-contours-of-the-next-paradigm-for-the-ai-era
- [28] McKinsey & Company – Report emphasizes that successful agentic AI requires treating implementation as a comprehensive change program rather than a technology deployment :https://www.linkedin.com/posts/pawankohli13_mckinsey-company-%F0%9D%90%AB%F0%9D%90%9E%F0%9D%90%A9%F0%9D%90%A8%F0%9D%90%AB%F0%9D%90%AD-%F0%9D%90%9A%F0%9D%90%A7%F0%9D%90%9A%F0%9D%90%A5%F0%9D%90%B2%F0%9D%90%B3%F0%9D%90%9E%F0%9D%90%AC-activity-7374857093545172992-YDRd
- [29] McKinsey Reveals 6 Lessons from 50+ Agentic AI Deployments :https://enterpriseaiexecutive.ai/p/mckinsey-reveals-6-lessons-from-50-agentic-ai-deployments
- [31] Agentic AI Security Control Plane :https://neuraltrust.ai/blog/agentic-ai-security-control-plane
- [32] McKinsey just released its observations about... :https://www.linkedin.com/posts/peterghavami_mckinsey-just-released-its-observations-about-activity-7379139689200459777-STdC
- [33] Scaling Agentic AI: Best Practices for Enterprise-wide Deployment and Multi-Agent System Architecture :https://superagi.com/scaling-agentic-ai-best-practices-for-enterprise-wide-deployment-and-multi-agent-system-architecture/
- [34] The Future of Enterprise Transformation: From Digital Transformation 1.0 to the Age of Agentic AI :https://www.e-solutionsinc.com/blog/the-future-of-enterprise-transformation-from-digital-transformation-1-0-to-the-age-of-agentic-ai
- [35] Agents for growth: turning AI promise into impact :https://www.mckinsey.com/capabilities/growth-marketing-and-sales/our-insights/agents-for-growth-turning-ai-promise-into-impact
- [36] Superagency in the Workplace: Empowering people to unlock AI’s full potential at work :https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/superagency-in-the-workplace-empowering-people-to-unlock-ais-full-potential-at-work
- [43] New McKinsey Executive AI Insights :https://www.linkedin.com/posts/lewiswalkerai_new-mckinsey-executive-ai-insights-activity-7380934125186236416-QGK8
- [44] Six shifts to build the agentic organization of the future :https://www.mckinsey.com/capabilities/people-and-organizational-performance/our-insights/the-organization-blog/six-shifts-to-build-the-agentic-organization-of-the-future
- [47] Reconfiguring work: Change management in the age of Gen AI :https://www.mckinsey.com/capabilities/quantumblack/our-insights/reconfiguring-work-change-management-in-the-age-of-gen-ai
- [49] One year of Agentic AI — Six lessons from... :https://www.linkedin.com/posts/peiruteo_one-year-of-agentic-ai-six-lessons-from-activity-7384558781352984576-niQs
- [50] Agentic AI Challenges | Sendbird Blog :https://sendbird.com/blog/agentic-ai-challenges
- [53] Agentic AI: Introduction :https://medium.com/@ashpaklmulani/agentic-ai-introduction-e91ad0ff7c06
- [56] The Definitive Guide to Designing Effective Agentic AI Systems :https://medium.com/@manavg/the-definitive-guide-to-designing-effective-agentic-ai-systems-4c7c559c3ab3
- [58] Team of AI Agents: The Role of the Orchestrator Agent in Agentic AI Architecture :https://arxiv.org/html/2508.10146
- [62] 2024 was the year of generative AI, turning potential into real value... :https://www.facebook.com/McKinsey/posts/2024-was-the-year-of-generative-ai-turning-potential-into-real-value-from-digita/1105723901023632/
- [66] AI Agents in Enterprise: Market Survey of McKinsey, PwC, Deloitte, Gartner :https://www.klover.ai/ai-agents-in-enterprise-market-survey-mckinsey-pwc-deloitte-gartner/
- [69] AgentForce Case Studies :https://www.accelirate.com/agentforce-case-studies/
- [71] When Large Language Models Meet Vector Databases: A Survey :https://arxiv.org/html/2510.25445v1
- [75] Top Prompt Engineering Tools :https://www.sprintzeal.com/blog/prompt-engineering-tools
- [76] Top 5 Prompt Engineering Tools for Evaluating Prompts :https://blog.promptlayer.com/top-5-prompt-engineering-tools-for-evaluating-prompts/
- [77] OWASP LLM Top 10 2025 报告（中文解读） :https://mp.weixin.qq.com/s/Y2WuCEhUSkjX5nLwWK0fRA
- [78] OWASP Top 10 for Agentic Applications for 2026 报告（中文解读） :https://mp.weixin.qq.com/s/jbaxSiWUazVpTUprScpGjg
- [79] Agentic AI and the ethics of leadership :https://www.emerald.com/lodj/article/doi/10.1108/LODJ-05-2025-0319/1304601/Agentic-AI-and-the-ethics-of-leadership
- [80] One Year of Agentic AI — Six Lessons from the People Doing the Work | Quantum Black (AI by McKinsey) :https://www.brianheger.com/one-year-of-agentic-ai-six-lessons-from-the-people-doing-the-work-quantum-black-ai-by-mckinsey/
- [81] One year of Agentic AI — Six lessons from... :https://www.linkedin.com/posts/kuanhoong_one-year-of-agentic-ai-six-lessons-from-activity-7374002207635070976-NnzA
- [82] McKinsey wonders how to sell AI apps with no measurable benefits :https://www.theregister.com/2025/10/09/mckinsey_ai_monetization/
- [84] McKinsey wonders how to sell AI with no measurable... :https://www.linkedin.com/posts/stanchatman_mckinsey-wonders-how-to-sell-ai-with-no-measurable-activity-7382288847868522496-xHcT

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651037363&idx=1&sn=0c6b80bb8ed4b4a3727c83772cb2ecaf&chksm=81202a26b657a330e274c96fc72c71d75322c53e4410b9ed55932ace1e7021f34a1298cb107d
