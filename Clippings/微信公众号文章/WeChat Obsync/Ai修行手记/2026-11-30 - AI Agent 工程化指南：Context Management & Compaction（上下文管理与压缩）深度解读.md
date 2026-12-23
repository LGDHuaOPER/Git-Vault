---
source_url: "https://mp.weixin.qq.com/s?__biz=MzkwOTAxOTY4Nw%3D%3D&mid=2247485420&idx=1&sn=0b2083ef295b4b52ec95415f09f8be8c&chksm=c0c058a4f7b7d1b2361f02de9774e5f226678ce9b8f2b6a3e43f3a58acdbf288c53855a57b81"
title: "AI Agent 工程化指南：Context Management & Compaction（上下文管理与压缩）深度解读"
account: "Ai修行手记"
published_at: "2026-11-30 07:23:00"
saved_at: "2026-12-15 00:39:56"
sync_id: "art_e120734fe8374da4a61ac6780be9f391"
parse_status: "ok"
---

# AI Agent 工程化指南：Context Management & Compaction（上下文管理与压缩）深度解读

## 概述

任何一个 LLM（大语言模型）都有一个硬性限制：它的**Context Window（上下文窗口）**是有限的。你可以把 Context Window 理解成模型"这一次能记住并处理的内容总量"。即便是 Claude 的 20 万 token、Gemini 的 100 万 + token 窗口，只要 Agent（智能体）运行的时间足够长、处理的任务足够复杂，这个窗口终究会被填满。

**Compaction（压缩）**就是解决这个问题的核心技术——当上下文快满时，把历史对话"浓缩"成一份精炼的摘要，用更少的 token 保留最关键的信息，从而让 Agent 能继续长时间工作。

本部分原文（ `# Part IV: Context Management & Compaction` ）围绕五个小节展开，层层递进地讲清楚了"为什么要压缩、怎么压缩、用什么提示词压缩、何时触发压缩、压缩后哪些内容必须留下"这五个关键问题：

- 第 13 节 The Context Window Problem ：用一笔账说明窗口为何必然被填满，Compaction 为何是"必需品"而非"可选项"。
- 第 14 节 Compaction Strategies ：从最蠢的暴力截断到业界最佳实践，逐一分析 6 种策略的优劣。
- 第 15 节 Compaction Prompts: Real Examples ：给出 Claude Code、OpenClaw、Hermes 等真实框架的压缩提示词。
- 第 16 节 When and How to Trigger Compaction ：对比 6 种触发策略，并给出"混合式"最佳实践的代码。
- 第 17 节 What Survives Compaction ：揭示压缩中最关键的设计决策——哪些内容必须存活、哪些可以丢弃，以及 CLAUDE.md 重新注入模式。

下面逐节深入解读。

## 摘要内容

### 13. The Context Window Problem（上下文窗口问题）

每个 LLM 的 Context Window 都是有限的。哪怕窗口再大，长时间运行的 Agent 也一定会把它撑满。原文直接列了一笔账，让我们看清楚"每一轮对话到底会消耗多少 token"。

一个典型的 Agent 循环（agent loop，即"接收消息 → 调用工具 → 得到结果 → 再回复"的一轮迭代）大致消耗：

```sql
典型 Agent 循环单轮迭代：
  系统提示词（System prompt）：  约 10,000 tokens
  工具描述（Tool descriptions）：约  5,000 tokens
  每条用户消息：                 约    200 tokens
  每条模型回复：                 约    500 tokens
  每条工具结果：                 约  1,000 tokens
一轮循环迭代 ≈ 新增 1,700 tokens
```

> 说明：系统提示词和工具描述是"固定开销"，约 15,000 token 一直占着窗口。真正随对话增长的是用户消息、模型回复和工具结果，平均每轮约 1,700 token。

有了这个数字，就能算出不同窗口下 Agent 最多能撑多少轮：

```
200k 窗口 ÷ 1,700 ≈ 112 轮
但扣除固定的系统提示词 + 工具（15k）后：185k ÷ 1,700 ≈ 108 轮
128k 窗口：约 66 轮
32k 窗口：约 10 轮
```

**结论非常直接**：一个编码 Agent 处理复杂任务时，跑 50–100 轮迭代是很常见的。也就是说，即使有 20 万 token 的大窗口，也撑不过一个真正的复杂任务。因此原文用加粗强调了一句核心判断：

> **Compaction is not optional.（压缩不是可选项，而是必需品。）**

这就是为什么我们需要认真设计压缩策略——它直接决定了一个 Agent 能连续工作多久、能处理多复杂的任务。

### 14. Compaction Strategies（压缩策略）

原文逐一介绍了 6 种压缩策略，从"绝对不能用"到"业界最佳实践"，清晰地标出了每种策略的成熟度。

#### 策略一：Naive Truncation（暴力截断）

最粗暴的做法：上下文满了，就把最旧的消息一条条删掉，只保留系统提示词。

```python
def truncate(messages, max_tokens):
    while count_tokens(messages) > max_tokens:
        messages.pop(1)  # 删除最旧的（保留 [0] 处的系统提示词）
    return messages
```

- 问题 ：会丢掉早期的重要决策、丢掉"已经试过什么"的上下文， 甚至可能把最初的任务描述都删掉！
- 结论（Verdict） ： 永远不要在生成环境（production）中使用。

#### 策略二：Sliding Window（滑动窗口）

稍微聪明一点：只保留系统提示词和最近 N 轮对话，中间的统统不要。

```cpp
def sliding_window(messages, keep_last_n=20):
    system = messages[0]
    recent = messages[-keep_last_n:]
    return [system] + recent
```

- 问题 ：仍然会丢失早期上下文；  `keep_last_n`  （保留最近多少轮）这个值是拍脑袋定的，很随意；对"什么重要"没有任何判断力。
- 结论 ：比暴力截断略好，但 仍然达不到生产级要求 。

#### 策略三：Summary Replacement（摘要替换）—— 行业标准

这是目前最主流的做法，被 Claude Code、OpenClaw、Hermes Agent 以及大多数生产级 Agent 采用。核心思路是：**不直接删，而是用一个 LLM 把旧对话总结成一段摘要，用摘要替换掉大段历史。**

```ruby
def compact_with_summary(messages, summarizer_llm):
    system = messages[0]
    recent = messages[-10:]  # 保留最近 10 轮
    old = messages[1:-10]     # 其余所有历史
    summary = summarizer_llm.generate(
        system="Summarize the following conversation history. Preserve:\n"
               "1. The original task/goal\n"          # 1. 原始任务/目标
               "2. Key decisions made and their rationale\n"  # 2. 关键决策及理由
               "3. Files/resources modified\n"        # 3. 修改过的文件/资源
               "4. Current state of the work\n"       # 4. 工作当前状态
               "5. Any errors encountered and how they were resolved\n"  # 5. 遇到的错误及解决方式
               "6. Open questions or pending items",  # 6. 未决问题或待办
        user=format_messages(old)
    )
    # ...把 summary 包装成一条 system 消息，拼回上下文
```

- 关键点 ：摘要不是随便写的，而是要 结构化地保留 6 类关键信息 （任务、决策、改动的文件、当前状态、错误与修复、待办问题）。
- 地位 ： Industry Standard（行业标准） 。

#### 策略四：Structured Sectioned Summary（结构化分节摘要）—— 最佳实践

这是 Factory.ai 提出的更精细的做法，被原文评为**Best Practice（最佳实践）**。

它的核心洞察非常关键：**不要每次都把整段对话重新总结一遍**。只需要总结"本次新被截断的那一段"，然后把它**合并（merge）**进已有的结构化摘要里。这样既保留了更早的决策，又不必重复处理它们。

```python
def structured_compact(messages, existing_summary=None):
    # 维护一份带明确分节的、持久化的结构化摘要
    sections = {
        "session_intent": "",      # 我们想达成什么
        "files_modified": [],      # 改了哪些文件、为什么
        "decisions_made": [],      # 关键决策及其理由
        "errors_encountered": [],  # 出了什么错、如何修复
        "open_questions": [],      # 未解决的问题
        "next_steps": []           # 后续计划
    }
    if existing_summary:
        sections = merge(sections, existing_summary)  # 先加载已有摘要
    new_messages = get_newly_truncated_span(messages)  # 只取"新被截断的那一段"
    new_summary = summarizer_llm.generate(
        system=STRUCTURED_SUMMARY_PROMPT,
        user=format_messages(new_messages)
    )
    sections = merge(sections, new_summary)  # 把新摘要合并进去
    return format_sections(sections)
```

- 关键洞察（Key insight） ：只总结新产生的那一段，再与已有摘要合并。这样既省钱（不用重复总结），又能长期保留早期决策。

#### 策略五：Agent-Triggered / Self-Compaction（Agent 触发的自压缩）

让 Agent 自己决定何时压缩，而不是只盯着 token 数。LangGraph 就用这种方式实现"自主上下文压缩"。

```python
@tool
def compact_context(reason: str):
    """压缩对话上下文以释放空间。
    当你发现对话越来越长，或即将开始一个新阶段的工作时调用它。
    请给出压缩的理由。
    """
    summary = create_structured_summary(current_messages)
    replace_old_messages_with_summary(summary)
    return f"Context compacted. Summary preserved: {summary.sections}"
```

- 为什么强大 ：Agent 可以基于"任务意识"来决定压缩时机——比如在切换到新子任务 之前 主动压缩，把上一个子任务浓缩成摘要保存下来。这比冷冰冰的 token 阈值更符合实际工作节奏。

#### 策略六：Observational Memory（观察式记忆，Mastra）

这一种思路最不一样：它**根本不总结对话，而是从对话里抽取一条条独立的"事实/观察（observations）"**。

```python
def extract_observations(messages):
    """从对话中抽取离散的事实，而不是摘要。"""
    observations = llm.generate(
        system="Extract key facts from this conversation as discrete, "
               "standalone observations. Each should be independently useful.",  # 每条都应独立有用
        user=format_messages(messages)
    )
    # 返回的类似这样的事实：
    # - "用户偏好 TypeScript 而非 Python"
    # - "认证服务使用 RS256 的 JWT"
    # - "API 限流为 100 次/分钟"
    # - "部署目标是 AWS ECS"
    return observations
```

- 省 token 效果惊人 ：相比"把整段对话当记忆"的做法，能节省 4–10 倍 的 token。因为每条观察只有约 20 token，却替代了生成它所需的整段对话上下文。

### 15. Compaction Prompts: Real Examples（压缩提示词实例）

压缩质量好不好，"提示词（prompt）"是关键。原文给出了 4 个真实可用的提示词范例。

#### Claude Code 的压缩提示词（重构版）

这是行业标杆 Claude Code 的做法，要求摘要覆盖 6 个方面：

```markdown
总结目前的对话。摘要应当：
1. 记录原始任务或请求
2. 列出所有被创建或修改过的文件，并简述改动内容
3. 描述工作的当前状态（哪些完成了、哪些进行中）
4. 记录任何关键决策及其原因
5. 记录遇到的错误或问题，以及如何解决
6. 列出剩余任务或待决问题
要详尽但简洁。这份摘要将替换掉整段对话历史，
因此请包含继续工作所需的全部信息。
```

#### OpenClaw 的"活摘要（Living Summary）"做法

OpenClaw 不重写整份摘要，而是**增量更新**：把新消息合并进已有摘要，并定下几条合并规则。

```diff
用新信息更新已有的对话摘要。
已有摘要（EXISTING SUMMARY）：
{existing_summary}
待合并的新消息（NEW MESSAGES TO INCORPORATE）：
{new_messages}
规则：
- 把新信息合并进已有各节，不要重复
- 若新信息与旧信息冲突，保留较新的版本
- 删除已不再相关的细节
- 将摘要控制在 2000 token 以内
```

- 亮点 ：这正是第 14 节"策略四"思想的体现——增量合并、去重、冲突时以新为准、设上限。

#### Hermes Agent 的"情景式（Episodic）压缩"

Hermes 在压缩前，先为每个重要动作抽取"情景记忆（episodic records）"，类似人类的经验复盘：

```markdown
压缩之前，先抽取情景记录：
对对话中每个重要动作，记录：
1. 任务是什么？
2. 采取了什么方法？
3. 结果如何（成功/失败）？
4. 下次你会怎么做得不一样？
把这些存为情景记忆，然后再压缩其余内容。
```

- 亮点 ：它不仅记"发生了什么"，还记"下次如何改进"，把压缩变成了 Agent 的学习过程。

#### 一个综合性的压缩提示词模板

原文综合各家最佳实践，给出了一份可直接套用的模板。它把摘要拆成 7 个**强制分节（Mandatory Sections）**，并附上几条硬性规则：

```markdown
# 上下文压缩指令
你正在压缩对话历史以释放上下文空间。
## 强制分节
### 1. 当前目标（Active Goal）
用户现在想达成什么？最多一段话。
### 2. 关键决策（Key Decisions）
列出本次对话中的决策，每条包含：
- 决定了什么
- 为什么（理由）
- 被否决的备选方案
### 3. 修改的产物（Artifacts Modified）
对每个被修改的文件/资源：
- 路径
- 改了什么（1–2 句）
- 为什么改
### 4. 当前状态（Current State）
工作现在处于什么状态？
- 已完成
- 进行中
- 受阻
### 5. 错误与解决（Errors & Resolutions）
遇到的错误及其解决方式。
### 6. 下一步（Next Steps）
接下来该做什么？有序列表。
### 7. 关键上下文（Critical Context）
任何一旦丢失就会影响继续工作的信息。
## 规则
- 只陈述事实，不要对话式寒暄
- 摘要总量必须控制在 {max_tokens} token 以内
- 优先用列表，不要用大段散文
- 包含具体的文件路径、函数名、错误信息
- 不要包含客套话、元评论或对话流程
```

- 要点 ：这份模板几乎就是前面几种策略的"集大成者"——结构化分节、只留事实、带具体细节、设 token 上限。是实际工程中最值得直接参考的范本。

### 16. When and How to Trigger Compaction（何时以及如何触发压缩）

光有压缩方法还不够，**什么时候触发**同样关键。原文先给了一张 6 种触发策略的对比表，再给出被推崇的"混合式"最佳实践。

#### 触发策略对比表

| 策略 | 触发点 | 使用者 | 优点 | 缺点 |
| --- | --- | --- | --- | --- |
| ** Threshold（阈值） ** | 上下文用到某个百分比 | Claude Code（92%） | 简单、可靠 | 无法预测输出还会涨多少 |
| ** Token Count（Token 数） ** | 达到绝对 token 数 | LangGraph | 可预测 | 不随模型自适应 |
| ** Turn Count（轮数） ** | 每 N 轮 | n8n | 非常简单 | 不考虑每轮的大小 |
| ** Agent-Initiated（Agent 发起） ** | Agent 主动调用工具 | LangGraph | 有上下文意识 | Agent 可能忘记调用 |
| ** Pre-Task（任务前） ** | 开始新子任务前 | Composio | 为新工作提供干净上下文 | 实现复杂 |
| ** Hybrid（混合） ** | 阈值 + Agent 可选 | Claude Code | 两者兼顾 | 代码更多 |

#### 最佳实践：Hybrid Approach（混合方式）

原文推荐把"阈值触发"和"Agent 自主决定"结合起来，并给出一个  `CompactionManager`  的实现：

```python
class CompactionManager:
    def __init__(self, threshold=0.85, hard_limit=0.95):
        self.threshold = threshold   # 软阈值：85%
        self.hard_limit = hard_limit # 硬阈值：95%
    def check_and_compact(self, messages, context_window_size):
        usage = count_tokens(messages) / context_window_size  # 计算占用比例
        if usage > self.hard_limit:
            # 必须立刻压缩
            return self.compact(messages, urgent=True)
        if usage > self.threshold:
            # 快要满了——给 Agent 一个"建议压缩"的提示
            return self.suggest_compaction(messages)
        return messages  # 无需处理
    def compact(self, messages, urgent=False):
        # 1. 先归档完整对话记录
        self.archive(messages)
        # 2. 运行压缩前钩子（用户自定义）
        self.run_hooks("pre_compact", messages)
        # 3. 生成结构化摘要
        summary = self.create_summary(messages)
        # 4. 重建上下文
        system = messages[0]
        persistent_config = self.load_persistent_config()  # CLAUDE.md 等
        recent = messages[-self.keep_recent:]
        compacted = [system, persistent_config, summary] + recent
        # 5. 打一个"压缩边界"标记，提醒模型上下文被压缩过
        compacted.append({
            "role": "system",
            "subtype": "compact_boundary",
            "content": "Context was compacted. Summary above contains prior history."
        })
        return compacted
```

- 双层阈值设计 ：  `hard_limit`  （95%）是红线，一超就 强制压缩 ；  `threshold`  （85%）是预警线，到了就 提示 Agent ，让它有机会自主决定。这正是"混合式"的精髓。
- 压缩时做对了三件事 ：先 归档 完整记录（以防丢失）、跑 自定义钩子 、重建时把"系统提示词 + 持久配置 + 摘要 + 最近对话"按正确顺序拼好，并打上 边界标记 让模型知道"上面的摘要是之前的历史"。

### 17. What Survives Compaction（压缩后哪些内容能存活）

原文开宗明义：**这是上下文管理中最重要（the most important）的设计决策。** 核心问题是——压缩之后，到底哪些东西必须留下、哪些可以丢？原文用三张表给出了清晰答案。

#### Must Survive（必须存活，每次重新注入）

| 内容 | 原因 | 示例 |
| --- | --- | --- |
| 系统提示词（System prompt） | 核心身份与约束 | Agent 角色、规则 |
| 持久化配置（Persistent config） | 用户定义的长期规则 | CLAUDE.md、AGENTS.md、SOUL.md |
| 工具描述（Tool descriptions） | Agent 需要知道自己的能力 | 可用工具及其 schema |
| 压缩摘要（Compaction summary） | 之前发生了什么的记录 | 结构化摘要各节 |
| 最近消息（Recent messages） | 即时上下文 | 最近 5–10 轮 |

#### Should Survive（应该存活，放进摘要里）

| 内容 | 原因 |
| --- | --- |
| 原始任务（Original task） | Agent 需要知道目标 |
| 关键决策（Key decisions） | 不要对已定的事反复重定 |
| 修改过的文件（Files modified） | 不要重复修改或忘记改动 |
| 错误 + 修复（Errors + fixes） | 不要重蹈失败覆辙 |
| 未决问题（Open questions） | 不要丢掉悬而未决的问题 |

#### Can Be Lost（可以安全丢弃）

| 内容 | 原因 |
| --- | --- |
| 中间推理过程（Intermediate reasoning） | 重要的是决策本身，不是得出它的路径 |
| 冗长的工具输出（Verbose tool outputs） | 有结果摘要就够了 |
| 社交寒暄（Social pleasantries） | “谢谢”"好的！"之类 |
| 重试尝试（Retry attempts） | 保留最终结果，丢掉失败尝试 |

#### The CLAUDE.md Pattern（CLAUDE.md 模式：保证存活）

这是 Claude Code 最重要的模式，值得单独强调：**CLAUDE.md 的内容会在每一次请求时重新注入，包括压缩之后。**

这意味着：

- 编码规范永远生效；
- 项目专属规则永远不会丢失；
- 持久化的行为指令能扛过任何一次压缩；
- 用户不必反复重复自己的要求。

实现方式非常直观——压缩重建上下文时，**重新读取一次文件**：

```python
def rebuild_after_compaction(messages, compaction_summary):
    return [
        messages[0],              # 原始系统提示词
        load_file("CLAUDE.md"),   # ← 重新注入！压缩后依然存活！
        compaction_summary,       # 之前发生过什么
        *messages[-keep_recent:]  # 最近的上下文
    ]
```

- 核心规则（Rule） ： 如果一条指令需要在整个会话期间持续生效，就把它放进持久化配置文件（CLAUDE.md、AGENTS.md、SOUL.md），而不要写进某条对话消息里。 因为对话消息会被压缩掉，而配置文件每次都会被重新读取。这是保证"重要规则永不丢失"的根本方法。

## 总结

本部分（ `Part IV: Context Management & Compaction` ）把 Agent 工程化中最容易被忽视、却直接决定"Agent 能干多久、多可靠"的上下文管理讲透了。核心要点如下：

- 压缩是必需品，不是可选项。 一个复杂任务的编码 Agent 动辄 50–100 轮迭代，每轮约 1,700 token；即便 20 万 token 窗口也只能撑约 108 轮。不压缩，Agent 很快就会"失忆"。
- 6 种压缩策略成熟度分明。 暴力截断（永远别用）一句话概括本部分精髓：**好的上下文管理 = 对的压缩策略 + 对的提示词 + 对的触发时机 + 对的存活分级，再配上"持久规则走文件、历史事实走摘要"的清晰边界。**

## 参考 URL

- 主链接：https://github.com/vasilyevdm/ai-agent-handbook/blob/main/COMPREHENSIVE_AGENT_ENGINEERING_GUIDE_2026.md

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzkwOTAxOTY4Nw%3D%3D&mid=2247485420&idx=1&sn=0b2083ef295b4b52ec95415f09f8be8c&chksm=c0c058a4f7b7d1b2361f02de9774e5f226678ce9b8f2b6a3e43f3a58acdbf288c53855a57b81
