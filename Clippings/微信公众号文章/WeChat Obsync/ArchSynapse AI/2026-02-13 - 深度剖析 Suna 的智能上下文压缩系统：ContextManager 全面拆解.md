---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038294&idx=1&sn=41295f8a6221c5bfc7a693314db50a7a&chksm=812016c3b6579fd53dd93220048d63c5fed9c885c819bc2c9fbc052d91a890bc420258e5c334"
title: "深度剖析 Suna 的智能上下文压缩系统：ContextManager 全面拆解"
account: "ArchSynapse AI"
published_at: "2026-02-13 23:55:51"
saved_at: "2026-11-15 11:34:06"
sync_id: "art_3e6b0afec5f84f229cb053e9c7e638a6"
parse_status: "ok"
---

# 深度剖析 Suna 的智能上下文压缩系统：ContextManager 全面拆解

![图片 1](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_1.gif)

![图片 2](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_2.gif)

![图片 3](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_3.svg)

![图片 4](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_4.gif)

![图片 5](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_5.svg)

![图片 6](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_6.svg)

![图片 7](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_7.svg)

![图片 8](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_8.svg)

![图片 9](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_9.svg)

![图片 10](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_10.svg)

![图片 11](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_11.svg)

![图片 12](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_12.svg)

![图片 13](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_13.svg)

![图片 14](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_14.svg)

![图片 15](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_15.svg)

![图片 16](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_16.svg)

![图片 17](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_17.svg)

![图片 18](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_18.gif)

![图片 19](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_19.svg)

![图片 20](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_20.svg)

![图片 21](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_21.svg)

![图片 22](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_22.svg)

![图片 23](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_23.svg)

![图片 24](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_24.gif)

![图片 25](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_25.gif)

![图片 26](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_26.svg)

![图片 27](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_27.gif)

![图片 28](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_28.svg)

![图片 29](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_29.svg)

![图片 30](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_30.svg)

![图片 31](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_31.gif)

![图片 32](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_32.svg)

![图片 33](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_33.gif)

![图片 34](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_34.svg)

![图片 35](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_35.svg)

![图片 36](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_36.gif)

![图片 37](附件资源/深度剖析%20Suna%20的智能上下文压缩系统：ContextManager%20全面拆解/img_37.gif)

# 黄梅将去雨声稀，满径苔痕绿上衣

> 当 AI Agent 的对话长度突破十万 token，如何让它依然"记得住、说得清"？Suna 开源项目给出了一套工程化程度极高的答案。

## 一、为什么需要上下文压缩？

在构建能够执行复杂任务的 AI Agent 时，一个核心矛盾始终无法回避：**任务越复杂，对话越长；对话越长，上下文窗口越容易溢出**。

以 Suna 为例，它是一个通用 AI Agent，能通过浏览器、Shell、文件系统等工具来完成用户任务。一个典型的开发任务可能涉及：

- 几十轮对话
- 上百次工具调用（文件读写、Shell 执行、浏览器操作）
- 每次工具调用的返回结果可能长达数万 token

当这些消息累积到一定程度，就会超过模型的上下文窗口限制（如 Claude 的 200K、GPT-4 的 128K），导致 API 调用失败。即使不超限，过长的上下文也会显著增加延迟和成本。

Suna 的 ContextManager 正是为了解决这个问题而设计的**智能上下文压缩系统**。它不是简单的"截断"，而是一套多层级、多策略、保持结构完整性的精密压缩管道。

## 二、系统总体架构

Suna 的上下文管理系统由以下几个核心组件构成，形成了一条完整的压缩管道：

```
┌─────────────────────────────────────────────────────────┐
│                    ExecutionOrchestrator                  │
│                    (执行编排器·总入口)                      │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  1. MessagePreparer.perform_fast_path_check()           │
│     └─ 快速路径检查：利用上次 usage 估算是否需要压缩           │
│                                                         │
│  2. MessagePreparer.apply_context_compression()         │
│     └─ ContextManager.compress_messages()               │
│        ├─ Tier 1: 压缩旧工具输出                          │
│        ├─ Tier 2: 压缩旧用户消息                          │
│        ├─ Tier 3: 压缩旧助手消息                          │
│        ├─ Tier 4: Middle-Out 消息组淘汰                   │
│        └─ 持久化压缩结果到数据库                            │
│                                                          │
│  3. MessagePreparer.prepare_messages_with_caching()      │
│     └─ 应用 Prompt Caching 策略                           │
│                                                          │
│  4. LLMExecutor.validate_and_repair_tool_calls()         │
│     └─ 验证 + 修复工具调用配对关系                           │
│                                                          │
│  5. LLMExecutor.check_and_apply_late_compression()       │
│     └─ 缓存应用后的二次安全检查                              │
│                                                          │
│  6. LLMExecutor.execute()                                │
│     └─ 发送到 LLM API                                     │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

此外，Suna 还有一套独立的 **Stateless Pipeline** 上下文管理体系，用于无状态执行场景，包含：

- ContextManager （Stateless 版）：通过 LLM 生成摘要并提取结构化 Facts
- ContextArchiver ：将消息归档到沙箱文件系统，支持按需检索

下面逐一深入剖析。

## 三、核心组件详解

### 3.1 快速路径检查（Fast Path Check）

**目标**：避免每次都进行完整的 token 计数（这是一个开销较大的操作），用估算代替精确计算。

```
class MessagePreparer:
    @staticmethod
    def calculate_compression_threshold(context_window: int) -> int:
        if context_window >= 1_000_000:
            return context_window - 300_000
        elif context_window >= 400_000:
            return context_window - 64_000
        elif context_window >= 200_000:
            return context_window - 32_000
        elif context_window >= 100_000:
            return context_window - 16_000
        else:
            return int(context_window * 0.84)
```

**工作原理**：

- 从数据库获取上一次 LLM 调用的  `usage`  信息（包含  `total_tokens`  ）
- 估算本次新增消息的 token 数（用户消息 + Memory 上下文）
- 将两者相加得到  `estimated_total`
- 与模型特定的压缩阈值对比

```
estimated_total = last_total_tokens + new_msg_tokens + memory_context_tokens
```

如果  `estimated_total < threshold` ，直接跳过压缩，进入快速路径。这使得绝大多数短对话几乎零开销地通过压缩阶段。

### 3.2 Token 计数引擎

ContextManager 内置了一个多后端的 token 计数引擎，能根据模型类型自动选择最精确的计数方式：

| 模型类型 | 计数方式 | 特点 |
| --- | --- | --- |
| Claude/Anthropic | Anthropic 官方  `count_tokens`  API | 最精确，考虑特殊 token |
| Bedrock 模型 | AWS Bedrock  `count_tokens`  API | 支持 cache_control → cachePoint 转换 |
| 其他模型 | LiteLLM  `token_counter`  | tiktoken 通用回退方案 |

关键设计点：**token 计数时会先应用 Prompt Caching 转换**，因为缓存标记（ `cache_control` ）本身也占用 token，不算入会导致估算偏低。

```
async def count_tokens(self, model, messages, system_prompt=None, apply_caching=True):
    # 先应用缓存转换，匹配实际 API 发送时的 token 数
    if apply_caching and supports_prompt_caching(model):
        prepared = await apply_anthropic_caching_strategy(
            system_prompt, messages, model, ...
        )
    # 然后根据模型类型选择计数器
    if'claude'in model.lower():
        result = client.messages.count_tokens(**count_params)
        return result.input_tokens
    elif'bedrock'in model.lower():
        response = bedrock_client.count_tokens(modelId=bedrock_model_id, ...)
        return response['inputTokens']
    else:
        returnawait asyncio.to_thread(token_counter, model=model, messages=messages)
```

### 3.3 多层级压缩策略（Tiered Compression）

这是 ContextManager 的核心算法。它采用**渐进式**压缩策略，按优先级从低到高依次执行，每一层压缩后都会重新检查 token 数，如果已经满足目标就提前退出。

#### Tier 1：压缩旧工具输出（Tool Output Compression）

**优先级最高**，因为工具输出通常是最大的 token 消耗源。

```
def remove_old_tool_outputs(self, messages, keep_last_n=8):
    # 保留最近 N 个工具输出不压缩
    # 较早的工具输出内容替换为占位符
    summary_content = (
        f'[Tool output compressed for token management] '
        f'message_id: "{message_id}". '
        f'Use expand-message tool to view full output.'
    )
    compressed_msg = msg.copy()
    compressed_msg['content'] = summary_content
```

**关键设计**：

- 只替换内容，不删除消息 ——保留  `tool_call_id`  、  `role`  、  `name`  等字段，维持工具调用的配对关系
- 保留最近 N 个 工具输出完整，确保 Agent 对最近的操作有完整记忆
- 被压缩的消息包含  `message_id`  和  `expand-message`  工具的使用提示，Agent 可以按需恢复

#### Tier 2：压缩旧用户消息（User Message Compression）

如果 Tier 1 后仍然超限，开始压缩用户消息：

```
def compress_user_messages_in_memory(self, messages, keep_last_n=10):
    # 保留最近 10 条用户消息
    # 较早的超长用户消息截断到 3000 字符
    if len(original_content) > 3000:
        summary = original_content[:3000] + "... (truncated)"
```

#### Tier 3：压缩旧助手消息（Assistant Message Compression）

与用户消息类似，保留最近 10 条，截断更早的超长消息。

#### Tier 4：消息组淘汰（Middle-Out Omission）

当前三层压缩仍不够时，启用最激进的策略—— **直接移除中间部分的消息组**：

```
async def compress_messages_by_omitting_messages(self, messages, ...):
    # 将消息分组为原子单元（tool_call + tool_result 绑定）
    message_groups = self.group_messages_by_tool_calls(messages)

    while current_token_count > max_allowed_tokens:
        if len(message_groups) > (removal_batch_size * 2):
            # 从中间移除（Middle-Out）
            middle_start = len(message_groups) // 2 - (removal_batch_size // 2)
            message_groups = message_groups[:middle_start] + message_groups[middle_end:]
        else:
            # 从前面移除，保留最近的上下文
            message_groups = message_groups[groups_to_remove:]
```

**Middle-Out 策略**的精妙之处在于：保留对话的开头（用户最初的需求描述）和结尾（最近的操作上下文），移除中间相对不那么重要的部分。

#### 迟滞机制（Hysteresis）

为了避免在阈值附近反复触发压缩，系统使用了**迟滞比率**：

```
self.compression_target_ratio = 0.6  # 压缩到阈值的 60%
target_tokens = int(max_tokens * self.compression_target_ratio)
```

这意味着如果 200K 窗口的阈值是 168K，触发压缩后不是压缩到 168K 就停止，而是压缩到约 100K，为后续对话留出充足空间。

#### 递归压缩

如果一轮压缩后仍然超限，系统会**递归调用**自身，每次降低 token 阈值的一半：

```
if compressed_total > max_tokens:
    return await self.compress_messages(
        result, llm_model, max_tokens,
        token_threshold // 2, max_iterations - 1, ...
    )
```

最多递归 5 次，如果仍然超限则启用 Middle-Out 淘汰。

### 3.4 工具调用配对保护

这是 ContextManager 中最精密的部分之一。在 LLM API 中（尤其是 Bedrock），**assistant 消息中的 tool_calls 必须与紧随其后的 tool result 消息一一配对**。如果压缩过程中破坏了这个配对关系，API 调用就会报错。

#### 消息分组（Atomic Grouping）

```
def group_messages_by_tool_calls(self, messages):
    """
    将消息分组为原子单元：
    - assistant(tool_calls) + 所有匹配的 tool results = 一个原子组
    - 普通 user/assistant 消息 = 独立组
    - 孤立的 tool result = 独立组（附带警告）
    """
```

在压缩和淘汰操作中，所有操作都以"组"为单位，确保一个 tool_call 和它对应的 tool_result 永远同进同退。

#### 双向验证

```
def validate_tool_call_pairing(self, messages):
    # 方向 1：每个 tool_result 是否有匹配的 assistant tool_call？
    # 方向 2：每个 assistant tool_call 是否有匹配的 tool_result？
    return (is_valid, orphaned_tool_result_ids, unanswered_tool_call_ids)
```

#### 多层修复机制

```
Level 1: repair_tool_call_pairing()
  ├─ remove_orphaned_tool_results() → 移除孤立的 tool result
  └─ remove_unanswered_tool_calls() → 移除未回答的 tool_call

Level 2: remove_out_of_order_tool_pairs()
  └─ 修复工具调用结果的顺序问题

Level 3: strip_all_tool_content_as_fallback() [紧急回退]
  └─ 移除所有工具相关内容，确保 LLM 至少能继续运行
```

### 3.5 压缩结果持久化

ContextManager 不仅在内存中压缩，还会将压缩后的内容持久化到数据库：

```
# 压缩完成后，识别哪些消息被改变了
for msg in result:
    if current_content != original_content:
        compressed_to_save.append({
            'message_id': message_id,
            'compressed_content': json.dumps(msg_to_save)
        })

# 批量保存到数据库
await self.save_compressed_messages(compressed_to_save)
```

这样做的好处是：**下次读取消息时，直接加载已压缩的版本**，避免重复压缩同一条消息。

### 3.6 expand-message 工具：按需恢复

被压缩的消息并没有丢失，Agent 可以通过  `expand_message`  工具按需恢复原始内容：

```
class ExpandMessageTool(Tool):
    async def expand_message(self, message_id: str) -> ToolResult:
        # 从数据库读取原始消息内容
        message = await client.table('messages') \
            .select('*') \
            .eq('message_id', message_id) \
            .eq('thread_id', self.thread_id) \
            .execute()
        return self.success_response({"message": final_content})
```

这意味着压缩不是信息的永久丢失，而是一种 **"换入/换出"** 机制——类似操作系统的虚拟内存管理。

## 四、Stateless Pipeline 的上下文管理

除了上述主管道的 ContextManager，Suna 还有一套面向 Stateless 执行模式的上下文管理体系，它采用了不同的策略。

### 4.1 三层上下文模型

```
@dataclass
class ContextLayers:
    facts_message: Optional[Dict]   # Layer 1: 结构化 Facts
    summary_message: Optional[Dict]  # Layer 2: 对话摘要
    working_memory: List[Dict]       # Layer 3: 工作记忆（最近的消息）
```

这是一个分层记忆模型：

- Facts 层 ：提取的结构化信息（用户名、项目名、技术栈、关键决策等）
- Summary 层 ：由 LLM 生成的对话历史摘要
- Working Memory 层 ：最近 18 条消息，保持完整

### 4.2 LLM 驱动的智能摘要

与主管道的确定性截断不同，Stateless 版使用 LLM 进行语义级压缩：

```
prompt = """You are compressing conversation history for an AI agent...

Generate TWO outputs:

1. SUMMARY (500-800 words):
   - What the user originally requested
   - Major decisions made
   - Work completed
   - Important context to continue the current task
   - Errors/issues encountered and how they were resolved

2. FACTS (structured JSON):
{
  "user_info": {"name": "...", "preferences": [...]},
  "project": {"name": "...", "tech_stack": [...]},
  "decisions": [...],
  "current_goal": "..."
}
"""
```

摘要生成的结果既包含叙述性摘要，也包含结构化 Facts，确保关键信息不会在压缩过程中丢失。

### 4.3 ContextArchiver：文件级归档

这是 Suna 最独特的设计之一——将压缩的消息**归档到沙箱文件系统**中。

```
/workspace/.kortix/context/
  manifest.json                      # 全局索引
  summaries/
    batch_001.md                     # 批次摘要
    batch_002.md
  messages/
    batch_001/
      MSG-001_user.md                # 原始用户消息
      MSG-002_assistant.md           # 原始助手消息
      MSG-003_tool.md                # 工具结果
    batch_002/
      ...
```

每条消息都被保存为独立的 Markdown 文件，包含完整的内容和元数据。Agent 可以通过文件操作命令随时访问：

```
cat /workspace/.kortix/context/messages/batch_001/MSG-003_tool.md
grep -ri "keyword" /workspace/.kortix/context/
```

归档摘要中明确告知 Agent 这一点：

```
## Archived Files (you have full access)
Earlier messages were compressed into this summary. The full data
(URLs, sources, tool outputs, exact content) is saved in your sandbox.
These files are in YOUR sandbox — you already have full access.
```

这种设计巧妙地将"记忆管理"转化为"文件管理"——Agent 无需特殊 API，用已有的文件操作工具就能检索历史上下文。

## 五、模型自适应阈值

ContextManager 能根据不同模型的上下文窗口大小自动调整压缩策略：

| 模型上下文窗口 | 压缩阈值 | 预留空间 | 典型模型 |
| --- | --- | --- | --- |
| ≥ 1M tokens | context - 300K | 300K | Gemini |
| ≥ 400K tokens | context - 64K | 64K | GPT-5 |
| ≥ 200K tokens | context - 32K | 32K | Claude Sonnet |
| ≥ 100K tokens | context - 16K | 16K | — |
| 预留空间用于：

- 模型输出生成 （max_tokens）
- 安全边际 （防止 API 返回 context_length_exceeded 错误）
- Prompt Caching 开销

## 六、与 Prompt Caching 的协同

ContextManager 的压缩策略被精心设计为**缓存友好的**：

- 压缩是确定性的 ——对相同输入总是产生相同输出（截断、占位符替换），不依赖 LLM 随机生成
- 压缩后再应用缓存 ——避免缓存标记被压缩操作破坏
- 压缩结果持久化 ——下次加载时直接使用压缩版本，缓存命中率更高
- Auto-Continue 快速路径 ——连续执行时跳过完整的缓存重计算

```
# 正确的执行顺序
messages = fetch_messages()           # 1. 获取消息（可能已含压缩版本）
messages = compress_messages(...)     # 2. 压缩
prepared = apply_caching(messages)    # 3. 应用缓存
validate_tool_calls(prepared)         # 4. 验证工具配对
late_compression_check(prepared)      # 5. 最终安全检查
llm_response = execute(prepared)      # 6. 发送到 LLM
```

## 七、安全保障机制

### 7.1 Late Compression（延迟压缩）

在所有准备工作（压缩 + 缓存 + 验证）完成后，LLMExecutor 会做最后一次 token 检查：

```
async def check_and_apply_late_compression(self, prepared_messages, ...):
    actual_tokens = token_counter(model=llm_model, messages=prepared_messages)

    if actual_tokens >= safety_threshold:
        # 缓存后 token 数可能增加，需要二次压缩
        compressed_messages = await context_manager.compress_messages(...)
        prepared_messages = await apply_caching(compressed_messages)
```

### 7.2 Emergency Fallback（紧急回退）

当所有修复手段都无法解决工具配对问题时：

```
def strip_all_tool_content_as_fallback(self, messages):
    """紧急回退：移除所有工具相关内容"""
    # 跳过所有 role="tool" 的消息
    # 移除 assistant 消息中的 tool_calls
    # 只保留纯文本对话，确保 LLM 至少能继续运行
```

### 7.3 Token 估算回退链

```
Anthropic API count_tokens
    ↓ 失败
Bedrock API count_tokens
    ↓ 失败
LiteLLM token_counter (tiktoken)
    ↓ 失败
词数估算 (words × 1.3)
```

## 八、完整数据流

让我们追踪一次完整的 LLM 调用中上下文管理的全过程：

```
用户发送消息
    │
    ▼
ExecutionOrchestrator.execute_pipeline()
    │
    ├─ 1. 模型选择（检查是否需要切换视觉模型）
    │
    ├─ 2. Fast Path Check
    │    ├─ 获取上次 usage + 估算新消息 token
    │    ├─ estimated_total < threshold? → 跳过压缩 ✅
    │    └─ estimated_total >= threshold? → 需要压缩 ⚠️
    │
    ├─ 3. 获取消息列表（支持预取 + Redis 缓存）
    │
    ├─ 4. 上下文压缩（如果需要）
    │    ├─ remove_meta_messages()      → 清理元数据
    │    ├─ count_tokens (with caching) → 精确计算
    │    │
    │    ├─ Tier 1: remove_old_tool_outputs()
    │    │    └─ 重新计数 → 够了吗？
    │    ├─ Tier 2: compress_user_messages_in_memory()
    │    │    └─ 重新计数 → 够了吗？
    │    ├─ Tier 3: compress_assistant_messages_in_memory()
    │    │    └─ 重新计数 → 够了吗？
    │    ├─ Secondary: compress_tool/user/assistant_messages()
    │    │    └─ 更激进的截断
    │    ├─ 递归？(max 5 iterations)
    │    ├─ Tier 4: middle_out_messages()
    │    │    └─ 移除中间消息组
    │    └─ save_compressed_messages() → 持久化到 DB
    │
    ├─ 5. Prompt Caching 应用
    │    └─ apply_anthropic_caching_strategy()
    │
    ├─ 6. 工具调用验证与修复
    │    ├─ validate_tool_call_pairing()
    │    ├─ validate_tool_call_ordering()
    │    ├─ repair_tool_call_pairing() (如需)
    │    └─ strip_all_tool_content_as_fallback() (紧急)
    │
    ├─ 7. Late Compression 安全检查
    │    └─ actual_tokens >= threshold? → 二次压缩
    │
    └─ 8. 发送到 LLM API
```

## 九、测试体系

Suna 为上下文压缩建立了完善的测试体系：

```
# 测试覆盖场景
# - 200k tokens (标准 Claude 上下文)
# - 500k tokens (大上下文)
# - 1M tokens (超大上下文)
#
# 验证项：
# 1. 超限时压缩确实发生
# 2. 压缩后 token 数低于阈值
# 3. 工具调用配对在压缩后保持完整
# 4. 消息结构在压缩后保持有效
# 5. Prompt Caching 正确应用
```

测试通过 GitHub Actions 自动运行，监控关键文件的变更并触发：

```
on:
  pull_request:
    paths:
      - 'backend/core/agents/pipeline/stateless/coordinator/execution.py'
      - 'backend/core/agents/pipeline/stateless/context/**'
      - 'backend/tests/core/test_execution_engine_compression.py'
```

## 十、设计亮点总结

### 1. 分层渐进策略

不是一步到位地激进压缩，而是从影响最小的操作开始（压缩工具输出），逐步升级到更激进的策略（消息淘汰），每一步都检查是否已满足目标。

### 2. 确定性 + 持久化 = 缓存友好

压缩结果是确定性的（不依赖 LLM），且持久化到数据库。这意味着同一条消息不会被重复压缩，且压缩后的内容在多次请求间保持一致，最大化 Prompt Cache 命中率。

### 3. 原子分组保护

通过将 assistant tool_call 和对应的 tool result 绑定为"原子组"，所有压缩和淘汰操作都不会破坏工具调用的配对关系，从根本上避免了 Bedrock 等严格校验 API 的报错。

### 4. 虚拟内存式设计

被压缩/淘汰的消息并未真正删除，Agent 可以通过  `expand_message`  工具或文件系统检索它们，就像操作系统的虚拟内存一样实现了"换入/换出"。

### 5. 多层安全网

Fast Path → 主压缩 → 递归压缩 → Middle-Out 淘汰 → Late Compression → Emergency Fallback，层层保障，确保无论什么情况下都不会因上下文溢出而崩溃。

### 6. 语义级摘要（Stateless Pipeline）

在无状态执行场景中，使用 LLM 进行语义级压缩，不仅生成叙述性摘要，还提取结构化 Facts（用户信息、项目信息、关键决策），确保压缩后语义信息的完整性。

## 十一、总结

Suna 的 ContextManager 不是一个简单的"截断超长消息"的工具，而是一套融合了**分层压缩策略、结构完整性保护、持久化缓存、按需恢复、LLM 语义摘要、文件级归档**的完整上下文管理系统。

它解决的核心问题是：**如何在有限的上下文窗口中，让 AI Agent 执行无限长度的复杂任务**。通过多层级策略、迟滞机制、原子分组和虚拟内存式设计，Suna 在"保持信息完整"和"控制上下文大小"之间找到了精妙的平衡。

对于正在构建 AI Agent 的开发者来说，这套设计提供了极具参考价值的工程实践。特别是其**工具调用配对保护**和**确定性压缩 + Prompt Caching 协同**的设计思路，是很多 Agent 框架中缺失但至关重要的细节。

_本文基于 Suna 开源项目源码分析撰写。项目地址：https://github.com/kortix-ai/suna_


---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038294&idx=1&sn=41295f8a6221c5bfc7a693314db50a7a&chksm=812016c3b6579fd53dd93220048d63c5fed9c885c819bc2c9fbc052d91a890bc420258e5c334
