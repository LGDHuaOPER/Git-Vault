---
source_url: "https://mp.weixin.qq.com/s?__biz=MzI0ODU0MjkwOA%3D%3D&mid=2247483979&idx=1&sn=8d93c983191833f4a8bf65d26d0a0320&chksm=e99e6198dee9e88e9c9c58a9df01b9cb8764b9a62b6e2b392f97effef19e8c9313b8d817422a"
title: "Agent面试_010：Function Calling和MCP什么关系？"
account: "学Agent的大叔"
published_at: "2026-09-21 07:30:00"
saved_at: "2026-12-17 18:44:32"
sync_id: "art_25c29d7fabd748db8ca47004fbb0f5d6"
parse_status: "ok"
---

# Agent面试_010：Function Calling和MCP什么关系？

# 这是一道AI Agent工具调用领域的高频面试题，核心考察对Function Calling与MCP协议定位、协作关系与落地实践的系统性理解。

> AI · 工具调用生态

Function Calling和MCP什么关系？

不是替代关系，而是不同层级的协作

## 一、核心结论：不是替代，而是不同层级的协作

Function Calling和MCP不是替代关系，而是不同层级的协作。一句话记牢：Function Calling是模型能力/接口机制，负责表达意图；MCP是开放应用层协议，负责标准化接入与协作。

> 核心结论

| Function Calling | MCP |
| --- | --- |
| 模型输出结构化调用意图：调用什么、参数是什么。 模型能力/接口机制 | 定义工具如何被发现、连接、调用、鉴权与回传结果。 开放应用层协议 |

**核心原则**：Function Calling负责表达意图，MCP负责标准化接入与协作。

## 二、边界在哪里：把一次工具调用，拆成两件事

把一次工具调用，拆成两件事：第一件事是模型如何“说”，第二件事是工具如何“做”。

> 边界划分

| 第一件事：模型如何“说” | 第二件事：工具如何“做” |
| --- | --- |
| 模型根据工具Schema，生成结构化的函数名与参数，例如：get_weather(city: "北京")。 | 谁提供工具、怎样发现、如何鉴权、怎样执行、结果和错误如何返回——这些是MCP擅长解决的问题。 |

### 关键提醒 ：Function Calling解决“模型怎么表达调用意图”，MCP解决“工具怎么被标准化接入与协作”。

## 三、完整调用链：模型的决定，如何到达真实世界？

模型的决定，如何到达真实世界？完整的调用链是：用户问题 → LLM + Function Calling → MCP Client/Server → 真实API、数据库、文件系统等能力，被纳入统一的工具协作链路。

> 完整调用链

| 用户问题 “查询北京天气” | → | LLM + Function Calling 输出工具名与结构化参数 | → | MCP Client/Server 发现、调用、鉴权、结果回传 |
| --- | --- | --- | --- | --- |

**核心原则**：真实API、数据库、文件系统等能力，被纳入统一的工具协作链路。

## 四、MCP的价值：避免重复造工具适配层

MCP的核心价值是避免重复造工具适配层。旧模式是多对多的定制集成，不同模型、不同应用，经常需要分别实现Schema、连接和调用逻辑；新模式是围绕协议进行复用，工具按MCP Server封装一次，支持该协议的客户端即可复用。

> MCP的价值

| 旧模式：多对多的定制集成 | 新模式：围绕协议进行复用 |
| --- | --- |
| 不同模型、不同应用，经常需要分别实现Schema、连接和调用逻辑。 | 工具按MCP Server封装一次，支持该协议的客户端即可复用。 |

### 关键提醒 ：MCP让工具接入从“定制集成”走向“协议复用”。

## 五、MCP不只是调用：它定义了一套上下文协作语言

MCP不只是调用，它定义了一套上下文协作语言，包括Tools、Resources、Prompts三个核心部分。

> MCP核心组件

| Tools | Resources | Prompts |
| --- | --- | --- |
| 可执行能力：查询、写入、计算、操作业务系统。 | 可读取的上下文：文件、文档、数据库内容、业务数据。 | 可复用的交互模板，让任务入口具备一致性。 |

**核心原则**：MCP定义了一套上下文协作语言，让工具接入从“定制集成”走向“协议复用”。

## 六、工程落地重点：接上工具，不等于可以直接执行

接上工具，不等于可以直接执行。工程落地重点包括参数校验、最小权限、超时与幂等、审计与观测四个方面。

> 工程落地重点

| 参数校验 | 最小权限 | 超时与幂等 | 审计与观测 |
| --- | --- | --- | --- |
| 模型输出不可信，调用前做类型、范围、业务规则校验。 | 令牌、作用域、工具白名单分层控制，敏感操作要求确认。 | 外部调用可能失败或重试；写操作需要幂等键与补偿策略。 | 记录调用方、工具、参数摘要、耗时、结果与错误链路。 |

### 关键提醒 ：接上工具，不等于可以直接执行，需要安全、稳定、可治理。

## 八、误区陷阱：FC vs MCP 最常见的认知误区

Function Calling 与 MCP 是 2024-2026 年最高频的面试题之一（因为 Anthropic 主导的 MCP 协议爆发），候选人最容易栽在以下几个"把两者混淆"的误区上：

- 误区 1：把 MCP 当成"另一种 Function Calling" ——MCP 不是模型的工具调用能力，而是 模型/工具之间通信的协议规范 （类似 RPC/HTTP），Function Calling 负责"模型说要调啥"，MCP 负责"工具被发现、被授权调用"。
- 误区 2：以为 MCP 必须配 OpenAI ——MCP 是 Anthropic 2024 年 11 月开源的协议，与底层模型无关， OpenAI、Claude、Gemini、本地模型 都能用。MCP 之于 LLM 就像 LSP 之于编辑器。
- 误区 3：以为 MCP 替代 Function Calling ——两者是 上下游关系而非互斥 。模型通过 Function Calling 输出"调工具"指令，工具侧按 MCP 协议暴露能力。Anthropic / OpenAI / Cursor 都已经共存。
- 误区 4：忽略安全和鉴权 ——MCP 的 JWT/OAuth 鉴权、token scoping、output 过滤是关键， 不是"接上就能用" 。生产里要把工具调用权限按用户/场景拆分，否则就成了安全事故。

### 反面案例 ：「MCP 就是 Function Calling 2.0」——典型的概念混淆。Function Calling 是模型的能力，MCP 是工具侧的协议， 两者关系是 LSP 与编辑器的耦合点，不是版本号关系 。

## 九、真实生产案例（脱敏）

三个 2024-2026 年公开可考的工程实践：

- 案例 1：Anthropic Claude Desktop 的 MCP 集成 ——2024 年 11 月 MCP 协议开源，Claude Desktop 当月集成，让用户通过 JSON 配置文件挂接任意 MCP Server（GitHub、Slack、Postgres 等）。 3 个月生态内有 200+ 社区 MCP Server 出现 ，证明"协议+工具市场"模式成立。
- 案例 2：Cursor 的 MCP + Function Calling 双栈 ——Cursor 在 2025 年把 MCP 作为工具扩展渠道，Function Calling 作为模型内部决策通道， 用户写一句"用我的 Linear 帮我修这个 Bug"就能调用 MCP 工具 + Claude 模型 ，这是 FC + MCP 协作的范例。
- 案例 3：Microsoft Copilot Studio 的 Plugin → MCP 迁移 ——2025 年 Microsoft 把 Power Platform 的 Plugin 系统迁移到 MCP， 工具市场从封闭变成开放生态 ，印证"协议标准化"是行业趋势。

### 面试讲故事公式 ： 「场景痛点 → 用 FC 做决策、MCP 做协议 → 量化收益 → 还遗留什么边界」 。如：「我们 Agent 项目早期每个工具都自己写一套 HTTP 集成 + 鉴权 + 错误处理，4 个工具写了 1500 行胶水代码。接 MCP 后所有工具按统一协议注册，业务侧只关心 JSON Schema，胶水代码降 70%。但 MCP 不解决决策问题，模型何时调哪个工具还得靠 Function Calling 决策。」——这种讲法 P7+ 起步。

## 十、面试答题框架（四段式）

"FC vs MCP" 类概念题的标准答题结构：

| 1. 一句话定位 | 2. 上下游协作 | 3. 工业生态 | 4. 安全边界 |
| --- | --- | --- | --- |
| 能力 vs 协议 | FC 决策 + MCP 连接 | LSP / OpenAPI 类比 | 鉴权/审计/限流 |

### 万能高分收尾 ：「所以 Function Calling 与 MCP 不是替代关系， FC 是模型的"能调啥"能力，MCP 是工具侧的"怎么被发现、怎么被调用、怎么被鉴权"协议 ，两者是 LSP 与编辑器、HTTP 与 REST 的关系——能讲出这层类比的候选人，面试官会直接认定你对 2024-2026 年 AI 工具栈有系统认知。」——背下来稳拿面试官最高分。

FC 让模型"能调"，MCP 让工具"被调"——能力与协议的双轮驱动

## 十一、面试收尾：Function Calling是能力，MCP是协议

Function Calling是能力，MCP是协议。前者让模型能够输出“我要调用什么”；后者把工具的发现、连接、调用、鉴权和结果回传标准化。两者上下游协作，共同构成Agent连接外部世界的工具链。

> 面试收尾

Function Calling是能力，MCP是协议。

前者让模型能够输出“我要调用什么”；后者把工具的发现、连接、调用、鉴权和结果回传标准化。

两者上下游协作，共同构成Agent连接外部世界的工具链。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzI0ODU0MjkwOA%3D%3D&mid=2247483979&idx=1&sn=8d93c983191833f4a8bf65d26d0a0320&chksm=e99e6198dee9e88e9c9c58a9df01b9cb8764b9a62b6e2b392f97effef19e8c9313b8d817422a
