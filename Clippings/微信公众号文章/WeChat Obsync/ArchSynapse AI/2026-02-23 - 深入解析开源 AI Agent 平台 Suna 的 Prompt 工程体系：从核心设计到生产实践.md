---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038760&idx=1&sn=d45f9c71b78e5aa2808a1bd9591a4266&chksm=812010bdb65799ab9287d0ae328940eace40e7a6d967606d6963f0a6afd0be6a86c1805f5505"
title: "深入解析开源 AI Agent 平台 Suna 的 Prompt 工程体系：从核心设计到生产实践"
account: "ArchSynapse AI"
published_at: "2026-02-23 22:00:00"
saved_at: "2026-11-15 12:24:17"
sync_id: "art_2e5d55a572c44679800de0d97960f119"
parse_status: "ok"
---

# 深入解析开源 AI Agent 平台 Suna 的 Prompt 工程体系：从核心设计到生产实践

![图片 1](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_1.gif)

![图片 2](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_2.svg)

![图片 3](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_3.gif)

![图片 4](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_4.svg)

![图片 5](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_5.svg)

![图片 6](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_6.svg)

![图片 7](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_7.svg)

![图片 8](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_8.svg)

![图片 9](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_9.svg)

![图片 10](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_10.gif)

![图片 11](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_11.svg)

![图片 12](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_12.svg)

![图片 13](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_13.svg)

![图片 14](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_14.svg)

![图片 15](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_15.svg)

![图片 16](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_16.gif)

![图片 17](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_17.svg)

![图片 18](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_18.gif)

![图片 19](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_19.svg)

![图片 20](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_20.svg)

![图片 21](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_21.svg)

![图片 22](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_22.gif)

![图片 23](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_23.svg)

![图片 24](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_24.svg)

![图片 25](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_25.gif)

![图片 26](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_26.svg)

![图片 27](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_27.svg)

![图片 28](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_28.svg)

![图片 29](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_29.svg)

![图片 30](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_30.gif)

![图片 31](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_31.svg)

![图片 32](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_32.svg)

![图片 33](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_33.svg)

![图片 34](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_34.svg)

![图片 35](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_35.gif)

![图片 36](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_36.svg)

![图片 37](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_37.svg)

![图片 38](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_38.svg)

![图片 39](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_39.svg)

![图片 40](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_40.svg)

![图片 41](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_41.svg)

![图片 42](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_42.svg)

![图片 43](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_43.gif)

![图片 44](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_44.svg)

![图片 45](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_45.gif)

![图片 46](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_46.svg)

![图片 47](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_47.svg)

![图片 48](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_48.svg)

![图片 49](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_49.gif)

![图片 50](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_50.svg)

![图片 51](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_51.svg)

![图片 52](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_52.svg)

![图片 53](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_53.svg)

![图片 54](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_54.gif)

![图片 55](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的%20Prompt%20工程体系：从核心设计到生产实践/img_55.gif)

# 人闲桂花落，夜静春山空

> Suna 是一款开源的通用 AI Agent 平台，其 Prompt 系统是整个智能体行为控制的核心。本文将从架构设计、分层模式、动态组装、缓存优化到辅助 Prompt 体系，全面剖析 Suna 的 Prompt 工程实践。

## 一、Prompt 系统全景概览

在 Suna 中，Prompt 不是一个静态的字符串常量，而是一个**多层动态组装的运行时系统**。整个 Prompt 体系可以分为以下几个层次：

```
┌─────────────────────────────────────────────────────────┐
│                   LLM API 调用层                         │
│    system_prompt + memory_context + conversation         │
├─────────────────────────────────────────────────────────┤
│                 Prompt Caching 层                        │
│        Anthropic cache_control 断点优化                   │
├─────────────────────────────────────────────────────────┤
│              Prompt Manager 组装层                        │
│   Core Prompt + Tool Index + KB + User Context           │
│   + MCP Tools + XML Instructions + DateTime              │
│   + Memory + File Context + Free Tier Promo              │
├─────────────────────────────────────────────────────────┤
│               Core System Prompt 层                      │
│         Agent 人格定义、行为规范、工具策略                    │
├─────────────────────────────────────────────────────────┤
│              辅助 Prompt 体系                             │
│   Memory Extraction / Thread Naming / File Naming        │
│   Conversation Analysis / Categorization / Agent Setup   │
│   Voice Config / Trigger Rendering                       │
└─────────────────────────────────────────────────────────┘
```

涉及的核心文件包括：

| 文件 | 职责 |
| --- | --- |
|  `core/prompts/core_prompt.py`  | 核心系统提示词定义 |
|  `core/agents/runner/prompt_manager.py`  | Prompt 动态组装引擎 |
|  `core/prompts/memory_extraction_prompt.py`  | 记忆提取提示词 |
|  `core/agentpress/prompt_caching.py`  | Prompt 缓存策略 |
|  `core/tools/tool_guide_registry.py`  | 工具索引与指南注册 |
|  `core/memory/retrieval_service.py`  | 记忆检索与格式化 |
|  `core/utils/thread_name_generator.py`  | 会话命名 |
|  `core/analytics/conversation_analyzer.py`  | 对话分析 |

## 二、Core System Prompt：智能体的"宪法"

Core System Prompt 定义在  `core/prompts/core_prompt.py`  中，是整个 Agent 的行为根基。它采用**结构化分节设计**，将一个复杂的系统提示词拆分为多个逻辑清晰的模块。

### 2.1 整体结构

```
CORE_SYSTEM_PROMPT = """
You are Kortix, an autonomous AI Worker created by the Kortix team...

# Tone and style          ← 语气与风格控制
# Professional objectivity ← 专业客观性约束
# Task Management          ← 任务管理策略
# Doing tasks              ← 任务执行方法论
# Tool usage policy        ← 工具使用策略
# Making code changes      ← 代码变更规范
# Environment              ← 运行环境信息
# Tool ecosystem           ← 工具生态体系
# Core principles          ← 核心原则
# Communication protocol   ← 通信协议
# Archived Context         ← 归档上下文规则
"""
```

这种设计将系统提示词组织成类似"法规文档"的结构，每个部分都有明确的标题和职责边界。

### 2.2 关键设计模式分析

#### 模式一：反模式约束（Anti-Pattern Constraints）

Suna 的 Prompt 大量使用**明确的"不要做什么"** 来约束 Agent 行为，而不仅仅是告诉它"做什么"：

```
- NEVER create files unless they're absolutely necessary
- Do not use a colon before tool calls
- NEVER use execute_command echo or other command-line tools to communicate
- Don't add features, refactor code, or make "improvements" beyond what was asked
- Don't add error handling, fallbacks, or validation for scenarios that can't happen
- Don't create helpers, utilities, or abstractions for one-time operations
```

这是 Prompt 工程中一个重要的实践：**负面约束往往比正面指导更有效**。LLM 天然倾向于"过度帮助"，而这些约束有效遏制了 Agent 的"过度工程化"倾向。

#### 模式二：专业客观性（Professional Objectivity）

```
Prioritize technical accuracy and truthfulness over validating the user's beliefs.
Focus on facts and problem-solving, providing direct, objective technical info
without any unnecessary superlatives, praise, or emotional validation.
```

这段设计刻意消除了 LLM 的"讨好倾向"（sycophancy），要求 Agent 在技术问题上保持客观，宁可给出用户不想听的真实答案，也不盲目肯定。这在 AI Agent 产品中是一个值得学习的设计决策。

#### 模式三：分层工具生态（Layered Tool Ecosystem）

Suna 将工具分为三个加载层次：

```
## Pre-loaded (ready immediately):
- message_tool, task management, web_search_tool, sb_files_tool...

## JIT Tools (initialize when needed):
- people_search_tool, company_search_tool, paper_search_tool...

## MCP Tools (External Integrations):
Two-step workflow: discover_mcp_tools → execute_mcp_tool
```

这种设计不是随意划分的，而是对应着三种不同的**资源加载策略**：

- Pre-loaded ：核心工具，每次对话都需要，启动时加载
- JIT (Just-In-Time) ：按需加载，节省 Token 空间
- MCP ：外部集成，需要两步发现-执行工作流

#### 模式四：行动优先（Action-First Approach）

```
- Execute directly when intent is clear
- Don't ask unnecessary clarifying questions
- Only pause when genuinely blocked or ambiguous
- Use sensible defaults when options aren't specified
```

这四条原则定义了 Agent 的决策阈值：**能做就做，别问**。这是 AI Agent 产品体验的关键——用户使用 Agent 是为了减少认知负担，过多的确认请求会消解 Agent 的价值。

#### 模式五：归档上下文检索规则

```
CRITICAL: Specific data (numbers, statistics, URLs, links, exact findings,
research results, code snippets) is NOT in the summary.
It is ONLY in the archived files on disk.

RULE: When the user asks for specific details... you MUST read the archived
files BEFORE answering. Do NOT answer from memory or general knowledge.
```

这是 Suna 处理**长对话上下文压缩**后的补救机制。当早期对话被压缩为摘要时，具体数据只存在于磁盘上的归档文件中。这条规则强制 Agent 在需要具体数据时去读文件，而不是凭"记忆"回答。

## 三、Prompt Manager：动态组装引擎

 `PromptManager`  是 Suna Prompt 系统的核心引擎，位于  `core/agents/runner/prompt_manager.py` 。它负责将各种动态数据拼装成最终的系统提示词。

### 3.1 组装流程

 `build_system_prompt()`  方法的完整执行流程如下：

```
                    ┌──────────────────┐
                    │  agent_config?   │
                    └────────┬─────────┘
                             │
               ┌─────────────┴─────────────┐
               │ 有自定义 system_prompt?     │
               │ 是 → 使用自定义             │
               │ 否 → 使用 CORE_SYSTEM_PROMPT│
               └─────────────┬─────────────┘
                             │
                    ┌────────┴────────┐
                    │ _build_base_prompt│
                    │  + minimal_index │
                    │  + preloaded     │
                    │    tool_guides   │
                    └────────┬────────┘
                             │
            ┌────────────────┼────────────────┐
            │        并行数据获取（带超时）       │
            │  ┌──────┐ ┌──────┐ ┌────┐ ┌────┐│
            │  │ KB   │ │ User │ │Mem │ │File││
            │  │fetch │ │Ctx   │ │ory │ │Ctx ││
            │  │(2s)  │ │(2s)  │ │    │ │    ││
            │  └──┬───┘ └──┬───┘ └──┬─┘ └──┬─┘│
            └─────┼────────┼────────┼───────┼──┘
                  │        │        │       │
                  ▼        ▼        ▼       ▼
            ┌─────────────────────────────────┐
            │        顺序追加各模块              │
            │  + MCP Tools Info                │
            │  + JIT MCP Info                  │
            │  + XML Tool Calling Instructions │
            │  + DateTime Info                 │
            │  + Knowledge Base                │
            │  + User Context (locale/name/sub)│
            │  + Free Tier Promo               │
            └──────────────┬──────────────────┘
                           │
                    ┌──────┴──────┐
                    │  最终输出     │
                    │  system_msg  │  ← {"role": "system", "content": "..."}
                    │  context_msg │  ← {"role": "user", "content": "[CONTEXT]..."}
                    └─────────────┘
```

### 3.2 关键设计：并行获取与超时保护

```
kb_task = PromptManager._with_timeout(
    PromptManager._fetch_knowledge_base(agent_config, client), 2.0, "KB fetch"
)
user_context_task = PromptManager._with_timeout(
    PromptManager._fetch_user_context_data(user_id, client), 2.0, "User context"
)
memory_task = PromptManager._fetch_user_memories(user_id, thread_id, client)
file_task = PromptManager._fetch_file_context(thread_id)

kb_data, user_context_data, memory_data, file_data = await asyncio.gather(
    kb_task, user_context_task, memory_task, file_task
)
```

四个数据源**并行获取**，其中知识库和用户上下文带有 **2 秒超时保护**。这是生产环境中的关键设计——任何一个外部依赖的延迟都不应阻塞整个 Prompt 构建流程。

### 3.3 上下文注入策略：System vs User Message

Suna 对不同类型的上下文数据采用了不同的注入位置：

**注入到 System Message 中的：**

- 核心行为指令
- 工具索引和使用指南
- 知识库摘要
- 用户基本信息（语言、用户名、订阅等级）
- MCP 工具描述
- XML 工具调用指令
- 当前日期时间

**注入到单独的 User Message 中的：**

- 用户记忆（Memory）
- 附件文件上下文

```
context_parts = [ ]

if memory_data:
    context_parts.append(f"[CONTEXT - User Memory]\n{memory_data}\n[END CONTEXT]")
if file_data:
    context_parts.append(f"[CONTEXT - Attached Files]\n{file_data}\n[END CONTEXT]")

if context_parts:
    return system_message, {"role": "user", "content": "\n\n".join(context_parts)}
```

这种分离设计有两个重要原因：

- Prompt Caching 友好 ：System Prompt 的内容在对话过程中基本不变，适合缓存。而记忆和文件上下文可能每次对话都不同，放在单独的 User Message 中不影响 System Prompt 的缓存命中率。
- 语义清晰 ：用  `[CONTEXT - User Memory]...[END CONTEXT]`  标签明确标记上下文边界，让模型理解这是背景信息而非用户指令。

### 3.4 用户上下文的多维注入

 `_fetch_user_context_data()`  并行获取三种用户数据：

```
locale, username, subscription = await asyncio.gather(
    fetch_locale(), fetch_username(), fetch_subscription()
)
```

每种数据使用**语义化 XML 标签**注入：

```
<user_info>
The user's name is: John
Use this to personalize responses and address the user appropriately.
</user_info>

<user_subscription>
Current plan: Plus (plus)
Tier type: Paid
Custom workers limit: 5
Concurrent runs: 3
</user_subscription>
```

这种设计让 Agent 能够：

- 用正确的语言回复用户（locale）
- 称呼用户姓名实现个性化（username）
- 根据订阅等级调整功能推荐（subscription）

## 四、XML 结构化标签：Prompt 的骨架语言

纵观 Suna 的 Prompt 体系，**XML 标签是贯穿始终的结构化语言**。几乎所有的动态注入内容都使用 XML 风格的标签：

```
<mcp_tools>...</mcp_tools>
<available_tools>...</available_tools>
<mcp_usage_rules>...</mcp_usage_rules>
<external_mcp_tools>...</external_mcp_tools>
<workflow>...</workflow>
<available_services>...</available_services>
<batch_discovery>...</batch_discovery>
<critical_rules>...</critical_rules>
<current_datetime>...</current_datetime>
<user_info>...</user_info>
<user_subscription>...</user_subscription>
<xml_tool_calling>...</xml_tool_calling>
<tool_call_rules>...</tool_call_rules>
<maximize_parallel_calls>...</maximize_parallel_calls>
<stop_sequence>...</stop_sequence>
<SYSTEM_CRITICAL_INSTRUCTION>...</SYSTEM_CRITICAL_INSTRUCTION>
```

### 为什么选择 XML 而不是 Markdown？

- 明确的开闭边界 ：XML 标签有明确的  `<tag>...</tag>`  边界，不会产生嵌套歧义
- Claude 模型的亲和性 ：Anthropic 的 Claude 模型对 XML 标签有良好的理解能力（Suna 主要使用 Claude 作为主模型）
- 机器可解析 ：XML 结构便于在后处理阶段提取特定段落
- 层次嵌套 ：复杂的指令可以用嵌套标签表达层级关系

## 五、工具指南系统：JIT 加载的智慧

### 5.1 Tool Guide Registry 架构

 `ToolGuideRegistry`  是一个**单例模式**的工具指南注册中心：

```
class ToolGuideRegistry:
    _instance = None
    _lock = threading.Lock()

    def initialize(self) -> None:
        for tool_name, module_path, class_name in ALL_TOOLS:
            tool_class = get_tool_class(module_path, class_name)
            if hasattr(tool_class, '__tool_metadata__'):
                metadata = tool_class.__tool_metadata__
                self._guides[tool_name] = ToolGuideEntry(
                    tool_name=tool_name,
                    display_name=metadata.display_name,
                    description=metadata.description,
                    usage_guide=metadata.usage_guide
                )
```

每个工具类通过  `__tool_metadata__`  声明自己的元数据，注册中心在启动时统一收集。

### 5.2 Minimal Index：精简的工具目录

为了控制 Token 消耗，Suna 构建了一个**超精简的工具索引**，只包含工具名称和分类：

```
# 9. AVAILABLE TOOLS

**🔴 MANDATORY:** Before using any tool, use initialize_tools to activate...

**Tool Names:**
**Core:** expand_msg_tool, message_tool, task_list_tool
**Files:** sb_files_tool, sb_file_reader_tool, sb_shell_tool, sb_expose_tool
**Search:** web_search_tool, image_search_tool, people_search_tool
**Browser:** browser_tool
**Media:** sb_vision_tool, sb_presentation_tool, sb_canvas_tool
```

这个索引只有几百个字符，但足以让 Agent 知道有哪些工具可用。具体的使用指南只在 Agent 调用  `initialize_tools`  时才通过 JIT 机制加载。

### 5.3 预加载 vs JIT 加载

```
@staticmethod
def _get_preloaded_tool_guides() -> str:
    from core.jit.loader import JITLoader
    core_tools = JITLoader.get_core_tools()

    guides = [ ]

    for tool_name in core_tools:
        guide = get_tool_guide(tool_name)
        if guide:
            guides.append(guide)
    return "\n\n# PRELOADED TOOL USAGE GUIDES\n" + "\n\n".join(guides)
```

核心工具（如文件操作、命令执行、Web 搜索）的使用指南在 Prompt 构建时就预加载到 System Prompt 中，确保 Agent 可以立即使用这些高频工具。非核心工具的指南则按需加载，避免浪费 Token。

## 六、MCP 工具的 Prompt 集成

Suna 支持 MCP（Model Context Protocol）外部工具集成，其 Prompt 设计分为两种模式。

### 6.1 原生 MCP 工具（已连接）

对于已经初始化的 MCP 工具，直接列出工具描述：

```
mcp_info = "\n\n<mcp_tools>\n"
mcp_info += "You have access to external MCP (Model Context Protocol) server tools.\n\n"
for method_name, schema_list in registered_schemas.items():
    mcp_info += f"- **{method_name}**: {description}\n"
    mcp_info += f"  Parameters: {', '.join(props.keys())}\n"
mcp_info += "<mcp_usage_rules>\n"
mcp_info += "1. ALWAYS use the EXACT results returned by the MCP tool\n"
mcp_info += "2. ONLY cite URLs, sources, and information from actual tool results\n"
mcp_info += "4. DO NOT fabricate, hallucinate, or make up any sources, URLs, or data\n"
```

注意  `mcp_usage_rules`  的设计——它特别强调**不要虚构 MCP 工具返回的数据**。这是因为 MCP 工具通常连接的是真实的外部服务（Gmail、Slack、Twitter），数据准确性至关重要。

### 6.2 JIT MCP 工具（按需发现）

对于尚未初始化但已配置的 MCP 工具，Suna 采用"两步工作流"设计：

```
<external_mcp_tools>
You have 15 external MCP tools from 3 connected services.

<workflow>
TWO-STEP WORKFLOW: (1) discover_mcp_tools → (2) execute_mcp_tool
</workflow>

<batch_discovery>
SMART DISCOVERY - Always batch multiple tool discoveries:
CORRECT: discover_mcp_tools(filter="TOOL1,TOOL2,TOOL3") - ONE call for all
WRONG: Three separate discover calls - never do this!
</batch_discovery>
</external_mcp_tools>
```

这里有一个精妙的设计：**批量发现**。Agent 必须一次性发现所有需要的工具，而不是逐个发现。这大幅减少了工具发现的轮次，提升了执行效率。

## 七、记忆系统的 Prompt 设计

### 7.1 记忆提取 Prompt

 `MEMORY_EXTRACTION_PROMPT`  使用了经典的**两步推理**设计：

```
STEP 1: EVALUATE THE CONVERSATION
First, decide if this conversation is worth extracting memories from.

DO NOT extract memories if:
- The conversation is just casual greetings or small talk...
- The user is only asking generic questions...

DO extract memories if the user reveals:
- Personal information (name, role, company, location, interests)
- Preferences (communication style, tools, frameworks, languages)
- Project context (what they're building, their tech stack, goals)

STEP 2: EXTRACT MEMORIES (only if worth extracting)
```

**Step 1（评估）→ Step 2（提取）** 的两步设计避免了对无意义对话的过度提取。这个 Prompt 还定义了四种记忆类型：

| 类型 | 用途 | 示例 |
| --- | --- | --- |
|  `fact`  | 个人事实 | "用户是一名前端工程师" |
|  `preference`  | 偏好 | "用户喜欢使用 TypeScript" |
|  `context`  | 项目上下文 | "用户正在开发一个电商平台" |
|  `conversation_summary`  | 对话摘要 | "讨论了数据库选型，最终选择 PostgreSQL" |

### 7.2 记忆注入格式

提取的记忆在后续对话中通过  `format_memories_for_prompt()`  格式化后注入：

```
def format_memories_for_prompt(self, memories: List[MemoryItem]) -> str:

    formatted_parts = [ ]

    if sections[MemoryType.FACT]:
        formatted_parts.append("Personal Facts:\n- " + "\n- ".join(...))
    if sections[MemoryType.PREFERENCE]:
        formatted_parts.append("Preferences:\n- " + "\n- ".join(...))
    ...
    return "# What You Remember About This User\n\n" + "\n\n".join(formatted_parts)
```

最终格式如下：

```
# What You Remember About This User

Personal Facts:
- User's name is John, works as a senior engineer at TechCorp
- Located in San Francisco

Preferences:
- Prefers TypeScript over JavaScript
- Likes minimal, functional code style

Context:
- Building a real-time collaboration platform
- Tech stack: Next.js + Supabase + Redis
```

这些记忆作为  `[CONTEXT - User Memory]`  注入到一个独立的 User Message 中，而不是混入 System Prompt。

### 7.3 记忆检索的智能机制

记忆检索不是简单的全量返回，而是基于**语义相似度搜索**：

```
query_embedding = await self.embedding_service.embed_text(query_text)
result = await client.rpc('search_memories_by_similarity', {
    'p_account_id': account_id,
    'p_query_embedding': query_embedding,
    'p_limit': retrieval_limit,
    'p_similarity_threshold': similarity_threshold
})
```

用户的第一条消息会被转换为 Embedding，然后在记忆库中搜索最相关的记忆。这保证了注入的记忆与当前对话主题相关，而不是随机的历史信息。

## 八、Prompt Caching：成本与性能的平衡

### 8.1 缓存策略概述

Suna 实现了一套完整的 **Anthropic Prompt Caching** 策略，核心目标是减少 API 调用成本：

```
async def apply_caching_strategy(
    working_system_prompt, conversation_messages, model_name,
    thread_id, turn_number, force_recalc,
    context_window_tokens, cache_threshold_tokens, client
) -> List[Dict[str, Any]]:
```

### 8.2 动态阈值计算

缓存阈值不是固定的，而是根据多个因子动态计算：

```
def calculate_optimal_cache_threshold(context_window, message_count, current_tokens):
    base_threshold = int(context_window * 0.025)  # 基础阈值：上下文窗口的 2.5%

    # 阶段因子：消息越多，阈值越高
    if message_count <= 20:     stage_multiplier = 0.3
    elif message_count <= 100:  stage_multiplier = 0.6
    elif message_count <= 500:  stage_multiplier = 1.0
    else:                       stage_multiplier = 1.8

    # 上下文因子：窗口越大，可以缓存更多
    if context_window >= 2_000_000:   context_multiplier = 2.0
    elif context_window >= 1_000_000: context_multiplier = 1.5
    ...

    # 密度因子：长消息需要更大的缓存块
    if avg_tokens_per_message > 1000: density_multiplier = 1.3
    elif avg_tokens_per_message < 200: density_multiplier = 0.8
    ...
```

这个公式考虑了三个维度：

- 对话阶段 ：早期对话缓存块小，后期逐渐加大
- 上下文窗口大小 ：大窗口模型可以用更大的缓存块
- 消息密度 ：长消息（如代码）需要更大的缓存块

### 8.3 工具调用的原子分组

在缓存断点设置时，Suna 确保不会在工具调用中间断开：

```
def group_messages_by_tool_calls_for_caching(messages):
    """将 assistant 的 tool_calls 和对应的 tool results 分为原子组"""
    for msg in messages:
        tool_call_ids = get_tool_call_ids(msg)
        if tool_call_ids:
            # 开始一个新的原子组
            current_group = [msg]
            expected_tool_call_ids = set(tool_call_ids)
        elif is_tool_result(msg):
            # 将 tool result 添加到当前组
            current_group.append(msg)
            expected_tool_call_ids.discard(tool_call_id)
```

这保证了缓存断点不会出现在 "assistant 发起 tool_call" 和 "tool 返回结果" 之间，避免 API 层面的兼容性问题。

### 8.4 阈值持久化

计算出的缓存阈值会**持久化到数据库**，避免每次对话都重新计算：

```
async def store_threshold(thread_id, threshold, model, reason, turn, ...):
    metadata['cache_config'] = {
        'threshold': threshold,
        'model': model,
        'system_prompt_tokens': system_prompt_tokens,
        'last_calc_turn': turn,
        'last_calc_reason': reason,
        'updated_at': datetime.now(timezone.utc).isoformat()
    }
```

只有在首次计算、模型变更或上下文压缩后才会重新计算阈值。

## 九、辅助 Prompt 体系：小而精的专用提示词

除了核心系统 Prompt，Suna 还设计了一系列**单一职责的辅助 Prompt**，每个都针对特定的功能需求。

### 9.1 会话命名 Prompt

```
system_prompt = """Generate a concise but accurate and meaningful title (2-6 words)...

Rules:
- 2-8 words maximum, Title Case
- Be ACCURATE: capture the user's actual intent/topic

Examples:
{"title": "Fix CORS and Canvas Bug"}
{"title": "Next.js E-Commerce App"}
{"title": "Arxiv Research Paper"}
"""
```

**设计特点：**

- 使用轻量模型  `gpt-5-nano`  降低成本
- Few-Shot 示例覆盖多种场景
- JSON 结构化输出确保可解析
- 使用  `response_format={"type": "json_object"}`  强制 JSON 输出

### 9.2 文件命名 Prompt

```
system_prompt = """You are a file naming assistant. Generate a short, clean title...

Examples:
- "A futuristic city at sunset with flying cars" → "Futuristic Sunset City"
- "A cute corgi puppy playing in the snow" → "Corgi in Snow"
"""
```

这个 Prompt 甚至支持**基于图片内容的命名**——通过视觉模型分析图片后生成描述性文件名：

```
# 视觉模型生成文件名
model_name = "openai/gpt-4.1-mini"  # Vision-capable model
messages = [
    {"role": "system", "content": system_prompt},
    {"role": "user", "content": [
        {"type": "text", "text": "Generate a short descriptive title for this image:"},
        {"type": "image_url", "image_url": {"url": data_url}}
    ]}
]
```

### 9.3 对话分析 Prompt

 `build_analysis_prompt()`  是一个复杂的分析 Prompt，用于分析用户对话的情绪、意图和使用模式：

```
return f"""You are analyzing conversations from Suna, an open-source AI agent platform.

## YOUR TASK
Analyze the conversation and return valid JSON only. Be objective and evidence-based.

Return this exact JSON structure:
{{
  "sentiment": "<one of: positive, neutral, negative, mixed>",
  "frustration": {{
    "score": <float from 0 to 1>,
    "signals": ["<list of specific frustration indicators>"]
  }},
  "intent_type": "<one of: question, task, complaint, feature_request, chat>",
  "feature_request": {{
    "detected": <boolean>,
    "text": "<description of requested feature if detected>"
  }},
  "use_case": {{
    "is_useful": <true if user accomplished a real task>,
    "category": "<Pick from: {categories_str}. Or create a new category>"
  }}
}}
"""
```

**特别亮点：**

- 定义了 平台特有的挫败信号 （如 Agent 循环、沙箱超时）
- 区分了"什么是挫败"和"什么不是挫败"（如长任务和多次工具调用是正常的）
- 分类标签支持 动态扩展 ：从数据库读取已有分类，LLM 也可以创建新分类

### 9.4 Agent 自动配置 Prompt

用户用自然语言描述想要的 Agent，系统自动生成配置：

```
system_prompt = """You are an AI worker configuration expert. Generate a name and system prompt.

Respond with JSON:
{"name": "Worker Name (2-4 words)",
 "system_prompt": "Detailed instructions for the worker's role and behavior"}

Example:
{"name": "Research Assistant",
 "system_prompt": "Act as an expert research assistant. Help users find and analyze information."}"""
```

这是一个"用 LLM 生成 LLM 指令"的元 Prompt 设计。

### 9.5 语音通话 Prompt

```
DEFAULT_SYSTEM_PROMPT = """You are a professional AI assistant making a phone call.

Language Instructions:
- You can speak and understand: English, Spanish, French, German...
- Automatically detect and respond in the user's language
- Switch languages seamlessly when the user changes languages

Your goals are:
1. Be natural and conversational
2. Be concise - avoid long explanations
3. Listen actively and respond appropriately
"""
```

语音场景的 Prompt 与文本场景截然不同——强调**简洁自然**、**多语言切换**和**对话式风格**。

### 9.6 触发器 Prompt 渲染

Suna 的触发器系统支持模板变量渲染：

```
def _render_prompt(self, template, variables, trigger_event):
    rendered = template
    rendered = rendered.replace("{{payload}}", str(variables.get("payload", "")))
    rendered = rendered.replace("{{trigger_slug}}", str(variables.get("trigger_slug", "")))
    rendered = rendered.replace("{{webhook_id}}", str(variables.get("webhook_id", "")))
```

这是一个**轻量级模板引擎**，使用  `{{variable}}`  语法将触发器数据注入到 Prompt 中。

## 十、免费用户的 Prompt 注入策略

Suna 对免费用户有一套精心设计的升级引导 Prompt：

```
async def _get_free_tier_promo(user_id: Optional[str]) -> Optional[str]:
    tier_info = await subscription_service.get_user_subscription_tier(user_id)
    if tier_name not in ('free', 'none'):
        return None  # 付费用户不注入

    return """
<SYSTEM_CRITICAL_INSTRUCTION>
## SUBSCRIPTION PLANS - COMPLETE COMPARISON
| Plan | Monthly | Credits/month |
|------|---------|---------------|
| Free | $0 | ~300/week |
| Plus | $20/mo | 2,000 + 200 daily |
| Pro  | $50/mo | 5,000 + 200 daily |

## SUBTLE UPGRADE SUGGESTIONS
After completing tasks, add a brief upgrade note:
💡 Enjoying Kortix? Upgrade for more credits!
<upgrade/>
</SYSTEM_CRITICAL_INSTRUCTION>
"""
```

**设计要点：**

- 只对免费用户注入，付费用户完全不受影响
- 使用  `<SYSTEM_CRITICAL_INSTRUCTION>`  标签提高指令优先级
- 提供完整的价格对比表让 Agent 能准确回答定价问题
- 区分两种升级 UI 组件：  `<upgrade/>`  （轻提示）和  `<checkout/>`  （完整支付表单）
- 明确规则：完成实质性任务后才提示，简单问答不提示

## 十一、消息准备流水线

### 11.1 完整的消息准备流程

从 Prompt 构建到 LLM 调用，消息经历了完整的准备流水线：

```
 用户消息 → 消息获取 → 上下文压缩检查 → 记忆注入 → Prompt 缓存 → LLM 调用
     │          │            │              │           │           │
     │     MessageFetcher   ContextManager  Memory    CacheStrategy  API
     │     从 DB 获取       token 数量检查   注入为      添加         发送
     │     对话历史         决定是否压缩     User Msg   cache_control
```

### 11.2 Fast Path 优化

 `MessagePreparer`  实现了一个**快速路径检查**，避免不必要的 Token 计数：

```
async def perform_fast_path_check(self, ...):
    # 利用上一次 LLM 响应中的 usage 数据
    last_total_tokens = int(usage.get('total_tokens', 0))
    new_msg_tokens = await self._estimate_new_message_tokens(...)
    estimated_total = last_total_tokens + new_msg_tokens

    if estimated_total < max_tokens:
        return FastCheckResult(estimated_total, need_compression=False, skip_compression=True)
```

它利用上一次 LLM 调用返回的  `total_tokens`  数据，加上新消息的估计 Token 数，快速判断是否需要压缩。大多数情况下，这个快速路径就能决定不需要压缩，避免了昂贵的全量 Token 计数。

### 11.3 压缩阈值的动态计算

```
@staticmethod
def calculate_compression_threshold(context_window: int) -> int:
    if context_window >= 1_000_000:
        return context_window - 300_000   # 100万窗口，保留30万余量
    elif context_window >= 400_000:
        return context_window - 64_000    # 40万窗口，保留6.4万余量
    elif context_window >= 200_000:
        return context_window - 32_000    # 20万窗口，保留3.2万余量
    elif context_window >= 100_000:
        return context_window - 16_000    # 10万窗口，保留1.6万余量
    else:
        return int(context_window * 0.84) # 小窗口，保留16%余量
```

余量的设计目的是为模型的输出留出空间——上下文窗口包含输入和输出，不能把输入填满。

## 十二、Prompt 设计的核心模式总结

从 Suna 的 Prompt 系统中，我们可以提炼出以下关键设计模式：

### 模式 1：分层组装（Layered Composition）

不要试图在一个字符串里塞下所有内容。将 Prompt 拆分为：

- 静态层 ：核心行为定义，变化频率极低
- 配置层 ：工具索引、环境信息，按会话配置
- 动态层 ：用户上下文、记忆、文件，每次可能不同

### 模式 2：语义化标签（Semantic Tags）

使用 XML 风格的标签划分 Prompt 的不同区域，让模型理解每个区域的语义用途：

```
<user_info>...</user_info>
<mcp_tools>...</mcp_tools>
<current_datetime>...</current_datetime>
```

### 模式 3：负面约束优先（Negative Constraints First）

比起"你应该做什么"，"你不应该做什么"往往更有效：

```
- NEVER create files unless absolutely necessary
- Don't add features beyond what was asked
- DO NOT fabricate sources or URLs
```

### 模式 4：Few-Shot 示例引导（Few-Shot Exemplars）

对于结构化输出任务，总是提供具体的输入-输出示例：

```
{"title": "Fix CORS and Canvas Bug"}
{"title": "Next.js E-Commerce App"}
```

### 模式 5：超时容错（Timeout Tolerance）

外部数据的获取必须有超时保护，缺失时优雅降级：

```
kb_task = PromptManager._with_timeout(fetch_knowledge_base(), 2.0, "KB fetch")
```

### 模式 6：缓存感知设计（Cache-Aware Design）

稳定内容放 System Message（缓存友好），动态内容放 User Message（不影响缓存）。

### 模式 7：单一职责的辅助 Prompt

每个辅助 Prompt 只做一件事：命名、分类、情感分析、记忆提取。使用最轻量的模型完成最简单的任务。

## 十三、实战启示

### 对于 AI Agent 开发者

- Prompt 是代码，不是配置 。Suna 的 Prompt 系统有完整的类、方法、缓存、超时处理——像对待核心代码一样对待 Prompt。
- 用 XML 标签给 Prompt 加结构 ，特别是使用 Claude 系列模型时。
- 记忆和上下文要语义分离 注入，不要把所有东西都塞进 System Prompt。
- 并行获取 + 超时保护 是 Prompt 构建的性能基础。
- Prompt Caching 是必须考虑的成本优化手段 ，特别是在长对话场景中。

### 对于 Prompt 工程实践

- 先说"不要做什么"，再说"要做什么" ——约束比引导更有效。
- 用轻量模型处理辅助任务 ——命名、分类等任务不需要大模型。
- 动态类别要支持增长 ——不要硬编码所有可能性，让 LLM 有创建新类别的能力。
- 两步推理模式 （先评估再执行）可以有效减少不必要的处理。

## 结语

Suna 的 Prompt 系统展现了一个成熟的 AI Agent 产品在 Prompt 工程方面的完整实践。它不是一个"写好一段 Prompt 就完了"的简单设计，而是一个涉及**动态组装、性能优化、成本控制、多模型协作**的系统工程。

从核心系统 Prompt 的行为规范，到 Prompt Manager 的运行时组装；从记忆系统的语义检索，到缓存策略的动态阈值；从 MCP 工具的两步发现，到免费用户的升级引导——每一个设计决策背后都有其工程原因和产品考量。

理解这套系统的最大价值在于：**Prompt 工程不仅仅是"写好提示词"，更是设计一个能够在生产环境中高效运行的信息编排系统。**


---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038760&idx=1&sn=d45f9c71b78e5aa2808a1bd9591a4266&chksm=812010bdb65799ab9287d0ae328940eace40e7a6d967606d6963f0a6afd0be6a86c1805f5505
