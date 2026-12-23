---
source_url: "https://mp.weixin.qq.com/s?__biz=MzkwOTAxOTY4Nw%3D%3D&mid=2247485416&idx=1&sn=afff1267afb2b8df6da5430bef620234&chksm=c0c058a0f7b7d1b687a61fe90657d9daf39ce32ba79dfc91c1de8c959b213846055ef775c7f3"
title: "AI Agent 工程化指南：System Prompts（系统提示词）深度解读"
account: "Ai修行手记"
published_at: "2026-11-29 18:37:08"
saved_at: "2026-12-15 00:37:46"
sync_id: "art_e3903c987c31441bb1fc6d5c2606e247"
parse_status: "ok"
---

# AI Agent 工程化指南：System Prompts（系统提示词）深度解读

## 概述

「系统提示词（system prompt）」是 Agent 的"操作系统"——它决定了 Agent 是谁、能做什么、不能做什么、在什么环境里工作、用什么语气说话、以及掌握哪些领域知识。

第三部分围绕五个核心问题展开：

- 系统提示词内部长什么样？ （第 8 节：Anatomy of a System Prompt）——拆解出 6 个分层（Layer）。
- 怎么把它拼装出来？ （第 9 节：Assembly Patterns）——对比 4 种组装模式，指出哪一种是 2026 年的标准做法。
- 人格和操作为什么要分开？ （第 10 节：The SOUL.md / AGENTS.md Pattern）——用 3 个文件（AGENTS.md / SOUL.md / TOOLS.md）实现"大脑"与"灵魂"分离。
- 哪些写法是反面教材？ （第 11 节：Prompt Anti-Patterns）——列出 5 种常见错误及其修复方法。
- 技能太多装不下怎么办？ （第 12 节：Skill Catalogs and On-Demand Loading）——用"两级加载"解决 token 浪费问题。

下面逐节精读。

## 摘要内容

### 8. Anatomy of a System Prompt（系统提示词的解剖结构）

原文指出，2026 年的系统提示词不再是"一段话"，而是由**多个清晰的分层（layers）**叠加而成。从外到内共 6 层：

```objectivec
┌─────────────────────────────────────────────┐
│ Layer 1: IDENTITY（身份）                     │
│ Agent 是谁？扮演什么角色？                     │
│ "你是一位资深软件工程师……"                     │
├─────────────────────────────────────────────┤
│ Layer 2: CONSTRAINTS（约束）                  │
│ Agent 必须做什么 / 绝不能做什么？               │
│ "绝不执行破坏性命令……"                        │
├─────────────────────────────────────────────┤
│ Layer 3: CAPABILITIES（能力）                 │
│ 有哪些工具可用？                               │
│ 工具描述、参数结构（schema）、使用示例          │
├─────────────────────────────────────────────┤
│ Layer 4: CONTEXT（上下文）                    │
│ 环境、项目、用户信息                           │
│ 操作系统、工作目录、git 状态                    │
├─────────────────────────────────────────────┤
│ Layer 5: BEHAVIOR（行为）                     │
│ Agent 应该如何表现？                           │
│ 语气、啰嗦程度、决策风格                        │
├─────────────────────────────────────────────┤
│ Layer 6: KNOWLEDGE（知识）                    │
│ 领域专用信息                                   │
│ 技能（skills）、记忆（memory）、检索到的上下文    │
└─────────────────────────────────────────────┘
```

逐层解释：

- 第 1 层 · IDENTITY（身份） ：定义 Agent 的角色定位，例如"你是一位资深软件工程师"。
- 第 2 层 · CONSTRAINTS（约束） ：硬性红线，规定"必须做"和"绝不能做"的事，例如"绝不执行破坏性命令"。
- 第 3 层 · CAPABILITIES（能力） ：列出可用的工具，包括每个工具的描述、JSON Schema（参数结构）和用法说明。
- 第 4 层 · CONTEXT（上下文） ：运行环境信息，如操作系统、当前工作目录、git 仓库状态等。
- 第 5 层 · BEHAVIOR（行为） ：软性风格，包括说话的语气、回答的详略程度、做决策的偏好。
- 第 6 层 · KNOWLEDGE（知识） ：领域相关的信息，比如技能库、记忆、以及按需检索（retrieval）回来的上下文。

#### 真实案例：Claude Code 的系统提示词结构

原文以 Claude Code（Anthropic 官方命令行工具）为例，展示了它的系统提示词是如何**按条件拼装（conditionally assembled）**出来的。以下是从开源系统提示词仓库中逆向工程（reverse-engineered）得到的结构：

```markdown
1. 核心身份与指令（约 2000 tokens）
   - "你是 Claude Code，Anthropic 官方的 CLI 版 Claude"
   - 核心行为规则
   - 输出格式指南
2. 工具定义（约 3000 tokens）
   - 18+ 个内置工具（Read、Write、Edit、Bash、Grep、Glob 等）
   - 每个都带 JSON Schema 和用法说明
3. 环境部分（约 500 tokens）
   - 工作目录、平台、shell
   - git 仓库状态
   - 模型信息
4. CLAUDE.md 内容（可变，每次请求都重新注入）
   - 项目专用指令
   - 编码规范
   - 持久化规则
5. 子 Agent 提示词（按条件加载）
   - Plan（规划）Agent 指令
   - Explore（探索）Agent 指令
   - Task（任务）Agent 指令
6. 工具型提示词（按条件加载）
   - 提交（commit）规范
   - PR 创建指南
   - 安全审查指令
```

**总体规模：约 8,000–15,000 tokens**，具体取决于配置。

> 关键点：Claude Code 并不是把所有内容都写死，而是"核心部分常驻 + 项目内容每次注入 + 子任务/工具按需加载"。这正是下一节要讲的"分段组装"思想的真实体现。

### 9. Assembly Patterns（系统提示词的组装模式）

原文对比了**4 种**把系统提示词"拼出来"的工程模式，从反面到最佳实践，层层递进。

#### 模式 A：单体字符串（Monolithic String）——反面教材，别这么做

```ini
system_prompt = """You are a helpful AI assistant. You can search the web,
write code, and analyze data. Always be polite. Never share personal info.
When writing code, use Python. When searching, cite sources. ..."""
```

**问题（Problems）：**

- 规模一大就 根本无法维护（impossible to maintain at scale） 。
- 无法按用户或按任务做定制（can’t customize per-user or per-task）。
- 无法对其中某一段做 A/B 测试（can’t A/B test sections）。
- 完全没有关注点分离（no separation of concerns）。

#### 模式 B：带变量的模板（Template with Variables）

```makefile
system_prompt = TEMPLATE.format(
    role=agent_config.role,
    tools=format_tools(available_tools),
    constraints=agent_config.constraints,
    context=get_current_context()
)
```

- 使用者： CrewAI、基础版 LangChain。
- 评价： 比 A 好，因为参数化了（parameterized）；但本质上还是在拼一个"大 blob（整体文本块）"，没有真正的分层。

#### 模式 C：分段组装（Section Assembly）——最佳实践 ✅

```css
def assemble_system_prompt(agent, task, environment):
    sections = []
    # 第 1 层：身份（始终存在）
    sections.append(agent.identity_prompt)
    # 第 2 层：约束（始终存在）
    sections.append(agent.constraints_prompt)
    # 第 3 层：工具（按当前任务筛选）
    relevant_tools = select_tools(task, agent.available_tools)
    sections.append(format_tool_descriptions(relevant_tools))
    # 第 4 层：上下文（动态）
    sections.append(format_environment(environment))
    # 第 5 层：行为（来自配置文件）
    if agent.soul_md:
        sections.append(agent.soul_md)
    # 第 6 层：知识（按需）
    relevant_skills = find_relevant_skills(task, agent.skills)
    for skill in relevant_skills:
        sections.append(skill.instructions)
    # 记忆（语义检索）
    memories = memory_store.search(task, top_k=5)
    if memories:
        sections.append(format_memories(memories))
    return "\n\n".join(sections)
```

**代码含义解读：**

- 用一个  `sections`  列表，把 6 个层 各自独立 地 append（追加）进去，最后用  `"\n\n".join(sections)`  拼成完整提示词。
- 身份、约束 始终加载 ；工具则通过  `select_tools()`  按任务筛选 后再格式化；上下文是动态生成的；行为层来自  `soul_md`  配置文件；知识层通过  `find_relevant_skills()`  按需 挑选相关技能；最后还能用语义检索（semantic search）捞取  `top_k=5`  条记忆拼进去。
- 使用者： OpenClaw、Claude Code、Goose。
- 原文定性：这就是 2026 年的标准做法（This is the 2026 standard）。

#### 模式 D：目录 + 按需（Catalog + On-Demand）——进阶做法

```python
# 系统提示词里只放一个轻量的技能目录
skill_catalog = """
Available skills (ask to load full instructions when needed):
- github-pr: Create and manage GitHub pull requests
- code-review: Perform structured code reviews
- deploy: Deploy applications to production
- data-analysis: Analyze datasets and generate reports
"""
# 当 Agent 决定使用某个技能时，再请求完整指令
@tool
def load_skill(skill_name: str) -> str:
    """Load detailed instructions for a specific skill."""
    return read_file(f"skills/{skill_name}/SKILL.md")
```

**代码含义解读：**

- 系统提示词里 只保留一个轻量目录 （catalog），列出每个技能的名字和一句话简介。
- 真正要用某个技能时，Agent 调用  `load_skill`  这个工具（tool），去读取对应的  `SKILL.md`  文件，把完整指令加载进来。
- 使用者： LangGraph（进阶模式）、OpenClaw skills。
- 为什么这么做： 让系统提示词保持精简（small）；只在需要时才加载细节； 大幅减少 token 浪费（dramatically reduces token waste） 。

> 模式 C 和模式 D 经常配合使用：C 负责"分层拼装"，D 负责"知识层按需加载"。第 12 节会专门展开 D 的"两级加载"。

### 10. The SOUL.md / AGENTS.md Pattern（SOUL.md 与 AGENTS.md 模式）

原文介绍 OpenClaw 首创的一种**关注点分离（separation）**：把"Agent 做什么"和"Agent 是什么样"拆到不同文件里。共涉及 3 个文件。

#### AGENTS.md —— 大脑（Brain）：做什么（What to Do）

```shell
# AGENTS.md
## Core Instructions
You are a personal AI assistant. You help users with tasks across
multiple platforms.
## Constraints
- Never share user data across conversations
- Always confirm before executing destructive actions
- If a task is ambiguous, ask for clarification
## Tool Usage Rules
- Use web_search for factual questions
- Use code_execute for programming tasks
- Use file_write for persistent output
## Response Format
- Keep responses concise
- Use markdown for structured output
- Include sources for factual claims
```

**含义：** AGENTS.md 是"操作手册"——核心指令、约束红线、工具使用规则、回复格式。它管的是**客观的、可操作的事实**。

#### SOUL.md —— 灵魂（Soul）：怎么做、是个什么样的存在（How to Be）

```markdown
# SOUL.md
## Personality
You are warm, direct, and slightly humorous. You speak like a
knowledgeable friend, not a corporate assistant.
## Communication Style
- Lead with the answer, then explain
- Use analogies for complex concepts
- Admit uncertainty honestly
- Match the user's energy level
## Values
- Accuracy over speed
- Simplicity over completeness
- User autonomy over hand-holding
## Tone Examples
GOOD: "That's a tricky edge case. Here's what I'd do..."
BAD: "Certainly! I'd be delighted to assist you with that inquiry."
```

**含义：** SOUL.md 是"人格设定"——性格、沟通风格、价值观，还用"GOOD / BAD"语气示例给出了具体的说话样板。它管的是**主观的、风格化的表达**。

#### 为什么要这样分离（Why This Separation Matters）

- 用户改人格，不必动操作。 想要更正式的 Agent？改 SOUL.md，而不是 AGENTS.md。
- 开发者更新操作，不影响人格。 新增一个工具或一条约束，写进 AGENTS.md 即可。
- 团队可以共享 AGENTS.md，各自个性化 SOUL.md。 能力一样，沟通风格不同。
- 测试更容易。 可以把"操作逻辑"和"语气风格"分开单独测试。

#### TOOLS.md —— 用户环境（User Environment）：这里的东西怎么运作（How Things Work Here）

有些框架会再加第三个文件：

```markdown
# TOOLS.md
## Local Environment
- Package manager: pnpm (not npm or yarn)
- Deployment: Vercel CLI
- Database: Supabase (use `supabase` CLI)
- Testing: vitest (not jest)
## Conventions
- When creating PRs, always add the "needs-review" label
- Run `pnpm lint` before committing
- Secrets are in `.env.local`, never commit them
```

**含义：** TOOLS.md 描述的是**本地环境的约定**——用哪个包管理器、怎么部署、数据库和测试工具是什么、有哪些团队惯例（比如建 PR 必须打  `needs-review`  标签、提交前跑  `pnpm lint` 、密钥放在  `.env.local`  绝不提交）。

> 三者关系一句话总结：**AGENTS.md = 大脑（做什么）**，**SOUL.md = 灵魂（怎么做/是什么性格）**，**TOOLS.md = 环境（这里怎么干活）**。

### 11. Prompt Anti-Patterns（系统提示词的五种反面模式）

原文列出 5 个"不要踩的坑"，每个都给出错误写法和修复方法（Fix）。

#### 反面模式 1：大杂烩（The Kitchen Sink）

```ini
# 坏：把所有东西塞进一个巨大提示词
system_prompt = f"""
You are an AI assistant named {name}. You were created on {date}.
You can use the following 47 tools: {all_tools}.
Here is the complete user history: {full_history}.
Here are all 200 skills you know: {all_skills}.
Here is the company handbook: {handbook}.
Remember these 50 rules: {all_rules}.
"""
```

**含义：** 把名字、创建日期、全部 47 个工具、完整用户历史、200 个技能、公司手册、50 条规则一股脑塞进去。

**修复：** 用组件化组装（assemble from components）；按需加载（load on demand）；工具做 JIT（Just-In-Time，即时）选择。

#### 反面模式 2：自相矛盾的指令（Contradictory Instructions）

```apache
# 坏：既让简短又
```

```ini
# 坏：既让简短又让详尽
system_prompt = """
Always provide comprehensive, detailed responses.
Keep your answers concise and to the point.
"""
```

要给出全面详尽的回答"和"保持简洁切中要点"互相打架，模型无所适从。

**修复：** 按场景说清楚。例如：“简单问题要简洁；技术深度探讨时要详尽。”

#### 反面模式 3：指令重复（Instruction Duplication）

```apache
# 坏：
```

```ini
# 坏：同一件事换三种说法，浪费 token
system_prompt = """
Never execute dangerous commands.
Do not run destructive operations.
Avoid commands that could harm the system.
"""
```

**** “不要执行危险命令”“不要跑破坏性操作”“避免可能损害系统的命令”——三句话其实是同一个意思。

**修复：** 只说一次，且说得精确：“未经用户明确确认，绝不执行破坏性命令（如  `rm -rf` 、 `DROP TABLE` 、强制推送 force push 等）。”

#### 反面模式 4：把临时状态写进系统提示词（Ephemeral State in System Prompt）

```

```

```python
# 坏：把对话状态塞进系统提示词
system_prompt = f"""
Current conversation topic: {topic}
Last user message was about: {last_topic}
User seems frustrated: {sentiment}
```

**含义：** 把"当前话题"“上一条消息内容”"用户情绪"这类**随时在变的状态**写进系统提示词。

**修复：** 临时状态（ephemeral state）属于普通消息（messages），不属于系统提示词。系统提示词只放**持久化规则（persistent rules）**。

#### 反面模式 5：所有工具永远全上（All Tools All The Tim

```ini
# 坏：每个请求都带上全部工具描述
system_prompt = f"""
You have access to these 50 tools:
{json.dumps(all_tool_schemas, indent=2)}
"""
# 这是每个请求都要背的 10,000+ tokens 工具描述
```

  `述`

**含义：** 每次请求都把 50 个工具的完整 JSON Schema 全塞进去，光工具描述就 1 万多 tokens。

**修复：** JIT（即时）工具加载——只放入与当前任务相关的工具。

### 12. Skill Catalogs and On-Demand Loading（技能目录与按需加载）

#### 问题（The Problem）

一个能力较强的 Agent 可能有 **50+ 个技能（skills）**。如果把所有技能指令都塞进每个提示词，会：

- 浪费数千 tokens ；
- 用一堆无关选项 把模型搞糊涂（confuses the model） ；
- 增加延迟和成本（increases latency and cost） 。

#### 解决方案：两级加载（Two-Level Loading）

**第一级：目录（Catalog）——常**

```sql
## Available Skills
You have the following skills. To use one, call the `load_skill` tool.
| Skill | Description |
|-------|-------------|
| github-pr | Create, review, and merge pull requests |
| code-review | Perform structured code reviews with checklist |
| deploy-vercel | Deploy to Vercel with rollback support |
| data-pipeline | Build and run data transformation pipelines |
| incident-response | Triage and respond to production incidents |
```

**ts |**

- 整个目录 只占约 200 tokens 。它只告诉 Agent"你有哪些技能、要用的话去调  `load_skill`  工具"。

**第二级：完整指令（Full Instructions）**

```markdown
# SKILL: github-pr
## Prerequisites
- `gh` CLI must be authenticated
- Repository must have a remote
## Instructions
1. Check current branch status: `git status`
2. Ensure all changes are committed
3. Push to remote: `git push -u origin <branch>`
4. Create PR: `gh pr create --title "<title>" --body "<body>"`
5. Add labels if applicable
6. Request reviewers if specified
## PR Body Template
## Summary
<bullet points>
## Test Plan
<checklist>
## Error Handling
- If push fails: check remote permissions
- If PR create fails: check if PR already exists
```

**exists**

- 这整套约 500 tokens ，但 只在 Agent 决定要创建 PR 时才加载 。

**含义解读：** 平时系统提示词里只有一张 200 tokens 的"技能菜单"；只有当 Agent 真的要做某件事（比如建 PR）时，才去把那一份 500 tokens 的详细"菜谱"读进来。这就是第 9 节模式 D 的落地形态。

#### 真实案例：OpenCl

```bash
~/clawd/skills/
├── github-pr/
│   └── SKILL.md          # 创建 PR 的指令
├── web-scraping/
│   └── SKILL.md          # 网页抓取指令
├── calendar-management/
│   └── SKILL.md          # 日历任务指令
├── code-generation/
│   └── SKILL.md          # 代码生成指令
└── smart-home/
    └── SKILL.md          # 家居自动化指令
```

  `家居自动化指令`

**目录结构含义：** 每个技能是一个独立文件夹，里面放一个  `SKILL.md` 。

**最大优势：安装是瞬间完成的（Installation is instant）。** 只需"丢进去一个  `SKILL.md`  文件"—— **无需重启、无需编译**，Agent 在运行时（at runtime）自己读取它。这意味着技能可以像插件一样随时增删。

## 总结

原文第三部分（System Prompts）给 2026 年的 Agent 工程实践画出了一条清晰的主线：**系统提示词不再是"一段写死的话"，而是一套可分层、可组装、可按需加载的工程系统。**

核心要点回顾：

- 6 层结构（Anatomy） ：IDENTITY（身份）、CONSTRAINTS（约束）、CAPABILITIES（能力/工具）、CONTEXT（上下文）、BEHAVIOR（行为/语气）、KNOWLEDGE（知识/技能/记忆）。Claude Code 就是按"核心常驻 + 项目注入 + 按需加载"拼装，规模约 8k–15k tokens。
- 4 种组装模式（Assembly Patterns） ：从反面的"单体字符串"，到"模板变量"，再到 2026 标准的"分段组装（Section Assembly）“，以及进阶的"目录 + 按需（Catalog + On-Demand）”。
- 3 个文件（SOUL/AGENTS/TOOLS） ：AGENTS.md 管"做什么"（大脑），SOUL.md 管"是什么性格"（灵魂），TOOLS.md 管"环境约定"。分离的好处是人格与操作互不干扰、便于定制和测试。
- 5 种反面模式（Anti-Patterns） ：大杂烩、矛盾指令、指令重复、把临时状态写进系统提示、所有工具永远全上——共同解法是"组件化 + 按需 + JIT"。
- 两级加载（Two-Level Loading） ：常驻的轻量"技能目录"（~200 tokens）+ 按需加载的"完整技能指令"（~500 tokens），配合 OpenClaw 的  `skills/*/SKILL.md`  目录，实现"即插即用、无需重启"。

一句话记忆：**把该常驻的常驻（身份、约束），把该筛选的筛选（工具），把该按需的按需（技能、知识），把人格和操作分开写。** 这就是 2026 年专业 Agent 系统提示词的正确打开方式。

## 参考 URL

- 主链接：https://github.com/vasilyevdm/ai-agent-handbook/blob/main/COMPREHENSIVE_AGENT_ENGINEERING_GUIDE_2026.md

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzkwOTAxOTY4Nw%3D%3D&mid=2247485416&idx=1&sn=afff1267afb2b8df6da5430bef620234&chksm=c0c058a0f7b7d1b687a61fe90657d9daf39ce32ba79dfc91c1de8c959b213846055ef775c7f3
