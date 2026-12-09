---
source_url: "https://mp.weixin.qq.com/s?__biz=MzkzOTM0NjIwMA%3D%3D&mid=2247491779&idx=1&sn=45b5a2bb1e8f05a0a09d62c030cce6b3&chksm=c2f0f0b4f58779a23f6b12a3e39669257f18016cf2c30cc8ee6fc8c8bf06d79998370507ad7f"
title: "AI Coding 工程化实战：构建自己的 AI 软件研发工作流"
account: "AI代码蜂巢x"
published_at: "2026-12-01 14:00:00"
saved_at: "2026-12-08 12:36:18"
sync_id: "art_16261cfc295d4003998ca62c7a39f1ed"
parse_status: "ok"
---

# AI Coding 工程化实战：构建自己的 AI 软件研发工作流

**AI代码蜂巢X**

探索编程的无限可能

编辑：嘉禾

QUOTE

从零开发一款软件产品，并不是简单地让 AI 编写代码，而是 一套完整的软件研发生命周期 。

![](附件资源/AI%20Coding%20工程化实战：构建自己的%20AI%20软件研发工作流/img_1.png)

随着 Claude Code、Codex 等 AI Coding 工具的发展，越来越多的开发者开始探索如何利用 AI 独立完成一个软件项目。

然而，从零开发一款软件产品，并不是简单地让 AI 编写代码。

从产品构想、PRD 设计、系统架构分析，到模块拆解、任务排期、代码开发、测试发布和后续迭代，整个过程实际上涉及一套完整的软件研发生命周期（SDLC）。

目前 GitHub 上已经出现了大量优秀的 AI Coding 工程化项目，例如 BMAD Method、Spec Kit、Superpowers、OpenSpec 等。

这些项目分别解决了软件研发过程中的不同问题。

那么，是否可以直接利用这些现有的开源项目，将它们组合成一套完整的 AI Native 软件研发工作流，而不需要重新开发大量 Skills、Agent 和 Harness？

本文重点介绍这套工作流如何构建，以及每个研发环节具体应该使用哪些开源项目、Skills 和 Commands。

本文看点

01

五层 AI Coding 研发体系架构

02

十个开源项目的阶段分工与产物交接

03

从 Vibe Coding 到 Harness Engineering

01

ARCHITECTURE

### 整体架构：构建五层 AI Coding 研发体系

首先，将完整的软件研发体系划分为五个层次。

| 架构层级 | 核心职责 | 使用项目 |
| --- | --- | --- |
| L1 产品工程层 | 产品分析、PRD、UX、MVP | BMAD、GStack、Matt Pocock Skills |
| L2 架构与规范层 | 系统架构、领域建模、接口契约 | BMAD、Spec Kit、Agent Skills |
| L3 项目管理层 | 任务拆解、依赖管理、研发排期 | Task Master AI、BMAD、GitHub Projects |
| L4 工程执行层 | 编码、测试、调试、上下文管理 | Superpowers、GSD Core、Agent Skills |
| L5 交付与持续改进层 | QA、发布、需求变更、经验沉淀 | GStack、OpenSpec、Compound Engineering |

整个研发工作流如下：

...workflow

产品构想

↓

需求澄清与产品分析

↓

PRD 与 UX 设计

↓

系统架构与技术选型

↓

功能规格与接口设计

↓

任务拆解与研发排期

↓

AI Coding 工程开发

↓

测试、审查与发布

↓

工程经验沉淀

↓

增量需求与持续迭代

底层统一使用 Claude Code 或 Codex 作为执行环境，并结合 Git、MCP、GitHub Actions 等基础设施。

需要强调的是，我们并不是将十套完整的工作流全部叠加，而是将这些开源项目作为不同的能力组件，在特定研发阶段调用相应的 Skills。

02

PHASE 01 · DISCOVERY

### 第一阶段：产品构想、需求分析与 PRD 设计

使用项目：**Matt Pocock Skills + GStack + BMAD Method**

很多 AI Coding 项目出现返工，并不是因为 AI 编写代码的能力不足，而是因为开发前没有充分明确产品需求。

因此，第一个阶段不是生成代码，而是将模糊的产品构想转换为明确、可验证的产品需求。

**STEP 01****对产品构想进行深度追问**

使用 Matt Pocock Skills：

·grill-me

·grill-with-docs

其中，grill-me 用于对初始构想进行深度追问。

例如，当我们提出：

EXAMPLE

我想开发一个 AI Agent 工作流编排平台。

Agent 不应该直接生成项目代码，而是继续分析：

·产品面向个人开发者还是企业用户？

·核心使用场景是什么？

·是否需要支持多 Agent 协作？

·是否需要可视化工作流？

·是否需要支持 MCP 工具？

·是否需要支持本地模型？

·第一版产品必须具备哪些能力？

如果已经存在需求文档，则可以使用 grill-with-docs，结合已有文档澄清需求和业务术语。

**STEP 02****分析产品方向与机会**

使用 GStack：

...bash

/office-hours

重点分析产品定位、用户痛点、核心价值、产品机会以及 MVP 范围。

这一环节主要解决产品方向是否合理的问题，而不是软件应该如何实现的问题。

**STEP 03****生成正式的产品需求文档**

使用 BMAD Method：

| Skill | 作用 |
| --- | --- |
| bmad-product-brief | 生成产品简报 |
| bmad-prd | 生成与验证产品需求文档 |
| bmad-ux | 设计用户体验与交互流程 |

通过 BMAD 将前面讨论的产品信息转化为正式的工程文档。

PRD 应该包含：

·产品背景与目标；

·目标用户与使用场景；

·功能需求；

·非功能需求；

·用户故事；

·MVP 范围；

·功能优先级；

·验收标准。

**STEP 04****产品方案评审**

使用 GStack：

...bash

/plan-ceo-review

从产品负责人视角，对已经生成的 PRD 进行评审。

重点检查产品价值、功能范围、需求优先级，以及是否存在不必要的复杂设计。

第一阶段完整工作流

...workflow

Human：输入产品构想

↓

grill-me / grill-with-docs

↓

/office-hours

↓

bmad-product-brief

↓

bmad-prd

↓

bmad-ux

↓

/plan-ceo-review

↓

Human：确认 PRD

最终产物：

...output

docs/product/

├── product-brief.md

├── PRD.md

├── ux-design.md

└── product-review.md

阶段门禁：产品目标、MVP 范围与核心需求经过人工确认后，才能进入系统架构设计。

03

PHASE 02 · ARCHITECTURE

### 第二阶段：系统架构设计与功能规格定义

使用项目：**BMAD Method + Spec Kit + Matt Pocock Skills + Agent Skills + GStack**

产品需求明确之后，需要将业务需求转化为可以实际实现的软件架构。

这个阶段需要区分三个设计粒度：

| 设计粒度 | 使用项目 |
| --- | --- |
| 整个软件系统的宏观架构 | BMAD Method |
| 业务领域与模块内部设计 | Matt Pocock Skills |
| 单个功能的规格与技术方案 | Spec Kit |

**STEP 01****领域建模与业务术语统一**

使用 Matt Pocock Skills：

...bash

domain-modeling

例如，开发 AI Agent 编排平台时，需要明确：

·Agent；

·Workflow；

·Node；

·Execution；

·Tool；

·Checkpoint；

·Knowledge Base。

这些概念分别承担什么职责？相互之间是什么关系？

提前统一领域模型，能够减少后续不同 Agent 对同一业务概念产生不同理解的问题。

**STEP 02****设计整体系统架构**

使用 BMAD：

...bash

bmad-architecture

根据 PRD 完成：

·系统整体架构；

·前后端技术选型；

·数据库与中间件选型；

·核心模块划分；

·数据流与控制流；

·部署架构；

·安全、性能与扩展性设计；

·关键架构决策记录（ADR）。

**STEP 03****设计模块边界与接口契约**

使用以下 Skills：

| 项目 | Skill | 作用 |
| --- | --- | --- |
| Matt Pocock | codebase-design | 模块职责、代码结构与依赖边界 |
| Agent Skills | api-and-interface-design | API 与接口契约设计 |

例如，需要提前明确 Workflow Editor 和 Agent Runtime 之间如何进行通信、执行引擎如何调用 MCP 工具，以及不同模块如何交换数据。

通过接口契约，让多个 Agent 可以在明确的边界下并行开发。

**STEP 04****建立规范驱动开发机制**

使用 GitHub Spec Kit。

首先定义项目的全局工程原则：

...bash

/speckit.constitution

然后针对具体功能执行：

...bash

/speckit.specify

/speckit.clarify

/speckit.plan

| Command | 作用 |
| --- | --- |
| speckit.constitution | 定义项目架构与开发原则 |
| speckit.specify | 生成功能规格 |
| speckit.clarify | 发现并澄清规格中的歧义 |
| speckit.plan | 生成功能级技术实现方案 |
| speckit.tasks | 生成实施任务 |
| speckit.analyze | 检查规格、方案和任务之间的一致性 |

BMAD 负责整体系统架构，Spec Kit 负责单个功能的详细规格，两者不应该重复设计整个系统。

其中，完整的 speckit.analyze 应在实施任务生成之后执行。

**STEP 05****进行技术方案评审**

使用 GStack：

...bash

/plan-eng-review

重点检查：

·架构是否存在明显缺陷；

·技术选型是否合理；

·模块职责是否清晰；

·是否存在不必要的耦合；

·是否存在性能与安全风险；

·方案是否具备可测试性。

第二阶段完整工作流

...workflow

已确认的 PRD

↓

domain-modeling

↓

bmad-architecture

↓

codebase-design

↓

api-and-interface-design

↓

speckit.constitution

↓

speckit.specify

↓

speckit.clarify

↓

speckit.plan

↓

/plan-eng-review

↓

Human：确认架构设计

最终产物：

...output

docs/architecture/

├── system-architecture.md

├── module-design.md

├── tech-stack.md

├── domain-model.md

├── api-contracts/

└── adr/

.specify/

└── memory/

└── constitution.md

specs/

├── 001-user-system/

│　├── spec.md

│　└── plan.md

└── 002-agent-runtime/

├── spec.md

└── plan.md

阶段门禁：核心模块边界、接口契约和关键架构决策已经明确。

04

PHASE 03 · PLANNING

### 第三阶段：项目任务拆解与研发排期

使用项目：**BMAD Method + Spec Kit + Task Master AI + GitHub Projects**

完成架构设计之后，需要将技术方案转换为可以具体执行的研发任务。

这个阶段建议建立三种粒度的任务管理机制。

| 层级 | 管理内容 | 使用项目 |
| --- | --- | --- |
| Product Roadmap | 产品版本、Epic、用户故事 | BMAD |
| Project Backlog | 工程任务、依赖、复杂度、状态 | Task Master AI |
| Implementation Plan | 文件修改、实现步骤、测试方案 | Spec Kit、Superpowers |

**STEP 01****生成 Epic 与用户故事**

使用 BMAD：

...bash

bmad-create-epics-and-stories

将 PRD 和系统架构转化为业务功能规划。

以 AI Agent Studio 为例：

...epics

AI Agent Studio

├── Epic 1：用户与权限系统

├── Epic 2：Workflow 可视化编排

├── Epic 3：Agent Runtime

├── Epic 4：MCP 工具管理

├── Epic 5：RAG 知识库

└── Epic 6：测试与系统交付

每个 Epic 继续拆分为 Story 和具体研发任务。

**STEP 02****生成功能实施任务**

使用 Spec Kit：

...bash

/speckit.tasks

/speckit.analyze

根据前面生成的功能规格和技术方案，输出具体的 tasks.md，然后进行跨文档一致性检查。

**STEP 03****建立统一的项目任务管理体系**

使用 Task Master AI。

| Tool / Command | 作用 |
| --- | --- |
| parse_prd | 根据需求生成初始任务 |
| analyze_project_complexity | 分析任务复杂度 |
| expand_task | 将复杂任务拆解为子任务 |
| validate-dependencies | 验证任务依赖关系（CLI） |
| next_task | 获取下一项可执行任务 |
| set_task_status | 更新任务状态 |

如果已经通过 BMAD 和 Spec Kit 生成任务，应优先将现有任务整理到 Task Master，而不是让三个框架独立生成三套任务列表。

建议将 Task Master 作为工程任务执行状态的唯一权威来源。

每个任务应该包含：

...yaml

id: TASK-003

title: 实现工作流执行引擎

requirement: FR-012

epic: EPIC-003

module: agent-runtime

priority: P0

status: pending

dependencies:

- TASK-001

- TASK-002

acceptance_criteria:

- 支持 DAG 拓扑排序

- 支持节点顺序执行

- 支持失败状态记录

这是建议统一的任务数据结构，并非 Task Master 的原生数据格式。

**STEP 04****制定研发排期**

...bash

bmad-sprint-planning

再结合 GitHub Projects 管理：

·项目里程碑；

·Sprint；

·负责人；

·开始与结束时间；

·Roadmap；

·项目进度。

如果需要进一步优化多个 Agent 的并行开发，可以研究 Spec Kit 社区扩展中的 Spec Kit Schedule，参考其基于任务依赖、关键路径和文件冲突的执行规划机制。

需要区分：Agent 并行执行规划不等于真实的项目日历排期。

实际排期仍然需要考虑人员产能、任务复杂度、评审时间、测试成本和风险缓冲。

第三阶段完整工作流

...workflow

PRD + Architecture + Feature Specs

↓

bmad-create-epics-and-stories

↓

speckit.tasks

↓

speckit.analyze

↓

Task Master：建立任务列表

↓

analyze_project_complexity

↓

expand_task

↓

validate-dependencies

↓

bmad-sprint-planning

↓

GitHub Projects：项目排期

↓

next_task

这一阶段不需要重新开发一个项目管理系统，直接组合现有工具即可。

05

PHASE 04 · DEVELOPMENT

### 第四阶段：AI Coding 工程开发工作流

使用项目：**Superpowers + Agent Skills + GSD Core**

前面的工作都是在解决开发什么、如何设计、按照什么顺序开发的问题。

现在才正式进入代码开发阶段。

这里可以根据任务复杂度选择两套执行模式。

模式 A：常规功能开发

对于普通功能开发、Bug 修复、模块优化等任务，使用 Superpowers 作为主工作流。

具体使用以下 Skills：

| Skill | 作用 |
| --- | --- |
| writing-plans | 将研发任务转化为详细实施计划 |
| using-git-worktrees | 创建隔离的开发环境 |
| subagent-driven-development | 使用子 Agent 执行开发任务 |
| test-driven-development | 测试驱动开发 |
| systematic-debugging | 系统化定位和修复问题 |
| requesting-code-review | 发起代码审查 |
| verification-before-completion | 开发完成前进行验证 |

完整执行过程：

...workflow

Task Master：next_task

↓

读取需求、技术方案与验收标准

↓

writing-plans

↓

using-git-worktrees

↓

subagent-driven-development

↓

test-driven-development

↓

功能实现

↓

requesting-code-review

↓

verification-before-completion

↓

Git Commit / Pull Request

其中，systematic-debugging 在出现测试失败、异常行为或复杂 Bug 时按需调用。

模式 B：长周期复杂任务开发

对于持续时间较长、需要跨多个 Session、涉及多个模块的研发任务，可以使用 GSD Core 作为主编排器。

GSD Core 重点解决：

·上下文隔离；

·阶段化开发；

·子 Agent 编排；

·长周期任务执行；

·项目状态持久化。

可使用的工作流入口包括：

| Command | 作用 |
| --- | --- |
| gsd-plan-phase | 当前研发阶段规划 |
| gsd-execute-phase | 执行阶段开发任务 |
| gsd-verify-work | 验证开发结果 |

整体执行过程：

...workflow

导入需求与技术方案

↓

Discuss Phase

↓

Plan Phase

↓

Execute Phase

↓

Fresh Context

↓

Verify Phase

↓

Ship Phase

GSD Core 可以结合其他项目的专项 Skills，增强具体任务的执行能力。

但对于同一个任务，不建议同时启动 GSD Core 和 Superpowers 的完整开发工作流。

一个任务只应该有一个主执行编排器。

否则容易出现重复规划、重复任务拆解和执行状态冲突。

在开发过程中加载专项工程 Skills

无论使用哪种执行模式，都可以按需加载 Agent Skills 和 Matt Pocock Skills。

| Skill | 调用场景 |
| --- | --- |
| git-workflow-and-versioning | Git 提交与版本管理 |
| api-and-interface-design | 开发 API 或修改接口 |
| context-engineering | 复杂任务的上下文组织 |
| codebase-design | 模块重构与代码边界调整 |
| domain-modeling | 复杂业务逻辑设计 |
| test-driven-development | 业务功能实现 |
| systematic-debugging | Bug 与异常排查 |

这样，开发 Agent 不需要在每次执行任务时加载所有工程规范，而是根据任务类型按需加载相应的能力。

06

PHASE 05 · DELIVERY

### 第五阶段：测试、代码审查与产品交付

使用项目：**Superpowers + GStack + Agent Skills + GitHub Actions**

代码编写完成，并不代表研发任务已经完成。

还需要经过代码质量检查、需求验收、功能测试与部署发布。

Step 1：开发结果验证

使用 Superpowers：

...bash

verification-before-completion

根据任务验收标准执行必要的测试，确认实现是否符合预期。

Step 2：代码审查

使用以下任意一种主审查流程：

...bash

Superpowers：requesting-code-review

或者：

GStack：/review

检查代码逻辑、潜在 Bug、接口兼容性、架构边界和安全风险。

Step 3：浏览器与真实用户路径测试

使用 GStack：

...bash

/qa

对于 Web 软件，可以通过浏览器测试验证真实用户操作流程，而不仅仅依靠单元测试判断功能是否正确。

例如：

·用户能否正常注册与登录；

·Workflow 节点能否正常拖拽；

·工作流能否正常保存与运行；

·执行状态能否实时更新；

·异常状态是否得到正确处理。

Step 4：确定性工程质量检查

使用 Git Hooks 和 GitHub Actions 执行强制验证：

·ESLint；

·Prettier；

·TypeScript 类型检查；

·单元测试；

·集成测试；

·模块依赖检查；

·安全检查；

·Build 检查。

这里应该建立一个原则：能够通过程序强制执行的规则，不应该只通过 Skills 或 Prompt 约束 AI。

Skills 负责指导 Agent 如何工作，CI/CD 负责判断其输出是否满足工程要求。

Step 5：发布与交付

使用 GStack：

...bash

/gstack-ship

结合 GitHub Actions、项目自身的发布流程和人工审批，完成 PR、合并与部署。

第五阶段完整工作流

...workflow

代码开发完成

↓

verification-before-completion

↓

/review

↓

/qa

↓

GitHub Actions

↓

PRD / Spec 验收

↓

/gstack-ship

↓

Task Master：set_task_status

只有满足验收标准、通过测试和必要审批后，才允许将任务标记为完成。

07

PHASE 06 · ITERATION

### 第六阶段：软件后续迭代与需求变更管理

使用项目：**OpenSpec**

前面介绍的工作流主要用于从零开发软件。

当软件已经完成第一个版本之后，后续的需求通常表现为增量变更，而不需要重新执行整个产品设计与系统架构流程。

这时可以引入 OpenSpec。

OpenSpec 的核心工作流

| Command | 作用 |
| --- | --- |
| /opsx:explore | 探索新需求与技术方案 |
| /opsx:propose | 生成变更提案、设计、规格与任务 |
| /opsx:apply | 实施具体变更 |
| Verify | 测试并验证变更 |
| /opsx:sync | 同步正式功能规范 |
| /opsx:archive | 归档已经完成的变更 |

部分命令需要根据安装版本启用对应的扩展工作流。

例如，已经开发完成一个 AI Agent 平台，现在希望增加 MCP Server 管理功能。

可以执行：

...workflow

/opsx:explore

↓

分析 MCP Server 管理需求

↓

/opsx:propose

↓

生成变更提案、设计与任务

↓

Human：确认变更

↓

/opsx:apply

↓

加载 Superpowers 专项开发 Skills

↓

测试与代码审查

↓

/opsx:sync

↓

/opsx:archive

Spec Kit 与 OpenSpec 如何分工？

| 开发场景 | 推荐项目 |
| --- | --- |
| 从零构建大型软件 | BMAD + Spec Kit |
| 复杂功能的初始设计 | Spec Kit |
| 已交付软件的功能新增 | OpenSpec |
| 已有软件的需求变更 | OpenSpec |
| 已有功能规范的持续维护 | OpenSpec |

这是一种推荐的职责划分，并非两个项目自身的能力限制。

如果已经使用 Spec Kit 管理整个项目，还可以研究 spec-kit-openspec 社区扩展，将 OpenSpec 风格的变更管理引入现有体系。

关键是明确哪一套文档属于当前权威规范，避免两个框架分别维护内容冲突的规格文件。

08

PHASE 07 · KNOWLEDGE

### 第七阶段：工程经验沉淀与工作流持续优化

使用项目：**Compound Engineering**

软件工程不应该在功能发布之后结束。

在开发过程中，会产生大量值得复用的经验：

·复杂 Bug 的解决方案；

·技术选型经验；

·性能优化方法；

·架构设计问题；

·常见开发错误；

·有效的调试流程。

这些经验如果只存在于 Coding Agent 的聊天记录中，在切换 Session 后就很难被有效复用。

可以使用 Compound Engineering：

...bash

/ce-compound

将经过验证的工程经验持久化到：

...output

docs/solutions/

├── performance-issues/

├── architecture-decisions/

├── debugging/

├── security-issues/

└── best-practices/

具体目录分类可以根据项目实际需要配置。

例如，Agent 在修复一次 SSE 流式响应中断问题后，不应该只提交修改后的代码，还应该记录：

·问题现象；

·产生原因；

·无效的解决方案；

·最终有效方案；

·验证方法；

·如何避免类似问题再次发生。

进一步将这些经验转化为：

...workflow

工程问题

↓

问题根因分析

↓

/ce-compound

↓

持久化工程知识

↓

更新 CLAUDE.md / AGENTS.md

↓

优化 Skills

↓

补充自动化测试

↓

增加 CI 质量门禁

↓

下一轮研发

其他开发框架可以通过项目全局规则读取 docs/solutions/ 中的相关知识。

这样，AI Coding 体系就不再是一个固定的工作流，而是能够随着项目开发持续积累经验和改进工程能力的研发体系。

09

INTEGRATION

### 如何将十个开源项目组合到同一个项目中？

推荐第一版使用 Claude Code 作为统一执行环境，因为上述多数开源项目已经提供面向 Claude Code 的 Skills、插件或命令集成。

这不意味着 Claude Code 的模型能力一定更强，而是可以优先复用现有工具的集成能力。

9.1 开源项目清单

| 项目 | GitHub 地址 |
| --- | --- |
| BMAD Method | github.com/bmad-code-org/BMAD-METHOD |
| GStack | github.com/garrytan/gstack |
| Matt Pocock Skills | github.com/mattpocock/skills |
| Spec Kit | github.com/github/spec-kit |
| Task Master AI | github.com/eyaltoledano/claude-task-master |
| GSD Core | github.com/open-gsd/gsd-core |
| Superpowers | github.com/obra/superpowers |
| Agent Skills | github.com/addyosmani/agent-skills |
| OpenSpec | github.com/Fission-AI/OpenSpec |
| Compound Engineering | github.com/EveryInc/compound-engineering-plugin |

安装时直接使用各项目 README 提供的安装方式。

需要注意，有些项目不仅包含 SKILL.md，还依赖 CLI、MCP Server、插件配置、Hooks 或运行时脚本。因此不能简单地将所有 Skill 文件复制到 .claude/skills/ 下，就认为完成了全部集成。

9.2 统一项目目录结构

可以参考以下目录结构组织整个项目：

...tree

my-software-project/

├── AGENTS.md

├── CLAUDE.md

├── .claude/

│　├── skills/

│　├── rules/

│　├── agents/

│　└── settings.json

├── _bmad/

├── _bmad-output/

├── .specify/

├── .taskmaster/

├── .planning/

├── openspec/

├── docs/

│　├── product/

│　├── architecture/

│　├── planning/

│　├── superpowers/

│　└── solutions/

├── specs/

├── src/

├── tests/

└── .github/

└── workflows/

其中：

| 目录 | 核心职责 |
| --- | --- |
| _bmad/ | BMAD 配置与工作流 |
| _bmad-output/ | BMAD 研发产物 |
| .specify/ | Spec Kit 配置与工程原则 |
| .taskmaster/ | Task Master 项目任务 |
| .planning/ | GSD Core 阶段规划与状态 |
| openspec/ | 增量需求与规格变更 |
| docs/solutions/ | Compound Engineering 工程经验 |
| specs/ | 功能规格与技术方案 |

这是一份逻辑目录设计，具体路径应保留各个框架安装版本所要求的原生结构。

10

ROUTING

### 整个体系最重要的部分：全局工作流路由规则

安装所有项目并不意味着已经构建完成自己的 AI Coding 体系。

真正需要解决的是：

如何让 Coding Agent 知道当前处于什么研发阶段、应该调用哪个 Skill，以及不同框架之间如何交接工程产物。

第一版不需要自行开发 Skill Router 或 Agent Runtime，可以先通过 CLAUDE.md 或 AGENTS.md 建立全局工作流路由规则。

以下是一份可以直接参考的初始模板。

...markdown

# AI Software Engineering Workflow

## 1. 产品需求阶段

- 使用 grill-me 或 grill-with-docs 澄清需求。

- 使用 GStack office-hours 分析产品机会。

- 使用 BMAD 生成 Product Brief、PRD 和 UX。

- 使用 GStack plan-ceo-review 评审产品方案。

- PRD 未经人工确认，不进入架构设计。

## 2. 架构设计阶段

- 使用 domain-modeling 建立领域模型。

- 使用 BMAD 完成系统整体架构设计。

- 使用 codebase-design 完成模块边界设计。

- 使用 api-and-interface-design 设计接口契约。

- 使用 Spec Kit 生成功能规格与技术方案。

- 使用 GStack plan-eng-review 评审技术方案。

## 3. 项目规划阶段

- 使用 BMAD 生成 Epic 和 Story。

- 使用 Spec Kit 生成实施任务。

- 使用 speckit.analyze 检查文档一致性。

- 使用 Task Master 管理任务依赖和执行状态。

- 使用 GitHub Projects 管理项目排期。

- 不得重复维护相互冲突的任务列表。

## 4. 工程开发阶段

- 使用 Task Master 获取下一项可执行任务。

- 常规开发使用 Superpowers。

- 长周期复杂任务可使用 GSD Core。

- 同一个任务只允许一个主执行编排器。

- 根据任务类型按需加载专项 Skills。

- 开发前确认需求、依赖和验收标准。

- 优先使用 Git Worktree 隔离开发环境。

## 5. 测试与交付阶段

- 使用 Superpowers 验证开发结果。

- 使用 GStack 进行代码审查和浏览器 QA。

- 使用 GitHub Actions 执行强制质量检查。

- CI 未通过时不得合并代码。

- 验收通过后更新 Task Master 任务状态。

## 6. 增量需求阶段

- 使用 OpenSpec 管理已交付软件的需求变更。

- 修改正式规格前必须确认变更方案。

- 变更完成后同步规格并归档。

- 同步更新 Task Master 中的关联任务。

## 7. 工程经验沉淀

- 使用 ce-compound 沉淀重要工程经验。

- 开发前读取相关 docs/solutions/ 文档。

- 可自动验证的经验应转化为测试或 CI 规则。

## 8. 工程产物所有权

- BMAD：产品需求与系统整体架构。

- Spec Kit：初始功能规格与技术方案。

- Task Master：工程任务与执行状态。

- GitHub Projects：项目时间与里程碑。

- OpenSpec：正式交付后的增量变更。

- Compound Engineering：工程知识与历史经验。

其他 Skills 不得擅自创建与上述产物

相互冲突的权威记录。

这份全局规则的作用，是建立各个工具之间的协作协议。

需要注意，它仍然属于软约束，并不会自动保证任务同步和工作流执行正确。后续可以将关键门禁逐步转化为 Hooks、脚本和 CI 校验机制。

11

CHEAT SHEET

### 完整 AI Coding 工作流速查表

将以上内容汇总，可以得到一份从产品构想到软件交付的 Skills 调用清单。

| 步骤 | 研发工作 | Skill / Command | 所属项目 |
| --- | --- | --- | --- |
| 01 | 深度澄清需求 | grill-me | Matt Pocock |
| 02 | 已有文档分析 | grill-with-docs | Matt Pocock |
| 03 | 产品机会分析 | /office-hours | GStack |
| 04 | 产品简报 | bmad-product-brief | BMAD |
| 05 | PRD 设计 | bmad-prd | BMAD |
| 06 | UX 设计 | bmad-ux | BMAD |
| 07 | 产品评审 | /plan-ceo-review | GStack |
| 08 | 领域建模 | domain-modeling | Matt Pocock |
| 09 | 系统架构 | bmad-architecture | BMAD |
| 10 | 模块设计 | codebase-design | Matt Pocock |
| 11 | 接口设计 | api-and-interface-design | Agent Skills |
| 12 | 工程原则 | speckit.constitution | Spec Kit |
| 13 | 功能规格 | speckit.specify | Spec Kit |
| 14 | 需求澄清 | speckit.clarify | Spec Kit |
| 15 | 技术方案 | speckit.plan | Spec Kit |
| 16 | 架构评审 | /plan-eng-review | GStack |
| 17 | 业务任务拆解 | bmad-create-epics-and-stories | BMAD |
| 18 | 实施任务生成 | speckit.tasks | Spec Kit |
| 19 | 文档一致性检查 | speckit.analyze | Spec Kit |
| 20 | 任务复杂度分析 | analyze_project_complexity | Task Master |
| 21 | 任务细化 | expand_task | Task Master |
| 22 | 依赖验证 | validate-dependencies | Task Master |
| 23 | 迭代规划 | bmad-sprint-planning | BMAD |
| 24 | 项目排期 | Roadmap / Sprint | GitHub Projects |
| 25 | 获取开发任务 | next_task | Task Master |
| 26 | 实施计划 | writing-plans | Superpowers |
| 27 | 开发环境隔离 | using-git-worktrees | Superpowers |
| 28 | 子 Agent 开发 | subagent-driven-development | Superpowers |
| 29 | 测试驱动开发 | test-driven-development | Superpowers |
| 30 | 长周期阶段执行 | gsd-execute-phase | GSD Core（替代主执行流程） |
| 31 | 系统化调试 | systematic-debugging | Superpowers |
| 32 | Git 版本规范 | git-workflow-and-versioning | Agent Skills |
| 33 | 代码审查 | /review | GStack |
| 34 | 完成前验证 | verification-before-completion | Superpowers |
| 35 | 浏览器测试 | /qa | GStack |
| 36 | 软件交付 | /gstack-ship | GStack |
| 37 | 任务状态更新 | set_task_status | Task Master |
| 38 | 工程经验沉淀 | /ce-compound | Compound Engineering |
| 39 | 新需求探索 | /opsx:explore | OpenSpec |
| 40 | 变更提案 | /opsx:propose | OpenSpec |
| 41 | 执行变更 | /opsx:apply | OpenSpec |
| 42 | 规范同步 | /opsx:sync | OpenSpec |
| 43 | 变更归档 | /opsx:archive | OpenSpec |

这些 Skills 并不是每次开发都必须全部调用，而是可以根据项目阶段、任务复杂度和实际需求进行选择。

12

ROADMAP

### 推荐落地顺序：不要一次性安装所有项目

虽然上述工作流涉及十个开源项目，但实际落地时不建议一次性全部接入。

V1.0：建立核心研发闭环

优先安装四个项目：

·BMAD Method；

·Spec Kit；

·Task Master AI；

·Superpowers。

...workflow

产品需求 → 系统架构 → 功能规格

→ 任务拆解 → 代码开发 → 测试验证

这是整个体系的最小可用版本。

V2.0：增强专业工程能力

增加三个项目：

·Matt Pocock Skills；

·Agent Skills；

·GStack。

重点增强需求澄清、领域建模、模块设计、接口契约、产品评审、代码审查、QA 和软件交付能力。

V3.0：支持长周期项目与持续迭代

继续增加三个项目：

·GSD Core；

·OpenSpec；

·Compound Engineering。

重点解决长周期任务执行、上下文隔离、增量变更管理和工程经验沉淀。

| 版本 | 项目数量 | 建设目标 |
| --- | --- | --- |
| V1.0 | 4 | 核心研发流程 |
| V2.0 | 7 | 专业工程能力增强 |
| V3.0 | 10 | 长周期研发与持续改进 |

先验证核心工作流是否能够降低返工成本，再逐步增加自动化程度，而不是在开发第一个软件项目之前就花费大量时间建设研发平台。

∞

THE END

### 总结

利用现有开源项目构建自己的 AI Coding 体系，可以归纳为以下组合：

...summary

BMAD Method

产品需求与系统架构

+ Spec Kit

功能规格与技术方案

+ Task Master AI

项目任务管理

+ Superpowers / GSD Core

工程开发与执行控制

+ Agent Skills / Matt Pocock Skills

专项软件工程能力

+ GStack

产品评审、测试与交付

+ OpenSpec

增量需求与变更管理

+ Compound Engineering

工程经验沉淀

真正需要自己建设的，不是几十个甚至上百个新的 Skills，而是以下四个核心机制：

**第一，职责划分。**明确每个开源项目负责什么，不负责什么。

**第二，工程产物交接。**让 PRD、架构文档、功能规格、研发任务和测试结果成为 Agent 之间的持久化协作媒介。

**第三，工作流路由。**根据不同开发阶段和任务类型，调用对应的 Skills 和工作流。

**第四，工程质量门禁。**通过确定性程序、自动化测试与 CI/CD 保证关键工程规则得到执行。

需要说明的是，本文属于基于各开源项目公开设计提出的组合架构，而非已经完成联合安装和兼容性测试的工程方案。具体 Skills 名称、命令入口及安装路径可能随项目版本变化，应以对应仓库的实际版本为准。

如果实际集成过程中发现多个框架的 Hooks、状态管理或文档生成机制存在冲突，就应该减少重复工作流，保留一个主控框架，将其他项目作为专项能力组件使用。

「最终，AI Coding 的核心竞争力并不在于安装了多少 Skills，而在于能否将这些分散的能力组织成一套真正可执行、可验证、可持续改进的软件研发体系。」

从 Vibe Coding 到 Spec-Driven Development，再到 Harness Engineering，我们需要建设的不是更多的 AI Coding 工具，而是自己的 AI Native 软件工程工作流。

END

如果你觉得今天这篇有收获，欢迎 **点赞、在看、转发** 三连，我们下篇见。

****

**_“关注公众号__ _****_AI_****_代码蜂巢x _****_获取更多信息_

![](附件资源/AI%20Coding%20工程化实战：构建自己的%20AI%20软件研发工作流/img_2.png)

_”_**

![](附件资源/AI%20Coding%20工程化实战：构建自己的%20AI%20软件研发工作流/img_3.png)

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzkzOTM0NjIwMA%3D%3D&mid=2247491779&idx=1&sn=45b5a2bb1e8f05a0a09d62c030cce6b3&chksm=c2f0f0b4f58779a23f6b12a3e39669257f18016cf2c30cc8ee6fc8c8bf06d79998370507ad7f
