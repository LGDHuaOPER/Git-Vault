---
source_url: "https://mp.weixin.qq.com/s?__biz=MzkwOTAxOTY4Nw%3D%3D&mid=2247485432&idx=1&sn=404f22098babdb4be9724b39e032e678&chksm=c0c058b0f7b7d1a63e41ddcc8d3d3dddd6bf8f16502199547e04407d968acef879732e4ee235"
title: "AI Agent 工程化指南：Planning & Reasoning（规划与推理）深度解读"
account: "Ai修行手记"
published_at: "2026-12-04 07:33:50"
saved_at: "2026-12-15 00:55:05"
sync_id: "art_6cf67956d5194e178957e4db903aa458"
parse_status: "ok"
---

# AI Agent 工程化指南：Planning & Reasoning（规划与推理）深度解读

## 概述

如果说前几部分解决的是 Agent「能做什么」（工具、记忆、上下文），那么第八部分「规划与推理（Planning & Reasoning）」要解决的，是 Agent **「怎么想、怎么做」的问题——也就是它的**大脑内部是如何运转的。

想象一下你交给一个工程师一句话：「把登录的 bug 修一下。」不同的人会有完全不同的反应：

- 有人 二话不说 直接打开代码开改，结果改到一半发现方向错了，推倒重来；
- 有人 先在脑子里过一遍 步骤：先定位代码 → 复现 bug → 找根因 → 改 → 测，然后才动手；
- 有人 先写一份方案给你看 ，等你点头了再干，干到一半发现情况不对还会 随时调整方案 ；
- 干完之后，高手还会 回头检查一遍 ：这样改对不对？有没有漏掉边界情况？

这四种反应，对应的正是本部分要讲的三件事：

- Planning（规划） ：动手之前，先在内部把步骤想清楚。要不要想？想多细？想错了怎么办？
- Reflection（反思） ：做完之后（或做的过程中），有没有一个「内心的审查者」来挑毛病、促改进。
- Plan/Act Separation（规划与执行分离） ：把「想」和「做」切成两个截然不同的模式，让 Agent 在没搞清楚状况前 根本碰不到代码 。

这一部分的核心洞察可以一句话概括：**决定 Agent 表现上限的，往往不是模型有多聪明，而是它愿不愿意、会不会「先想清楚再动手」，以及做完之后愿不愿意「回头再看一眼」。** 对简单任务，直接动手最快；对复杂任务，一份会自我演化的「活计划（living plan）」加上一道「内心审查（Inner Critic）」，才是靠谱工程 Agent 的标配。

## 摘要内容

### 一、Planning Strategies（规划策略）：从「莽」到「谋」的五种段位

手册把 Agent 的规划方式分成了**五个段位**，从最莽撞的「不规划」一直到最成熟的「自适应规划」。理解这条演进线，就能明白为什么有些 Agent 一遇到复杂任务就「原地打转」。

#### 策略 1：不规划（No Planning / Direct Execution）

```bash
User: "Fix the auth bug"          # 用户：把认证 bug 修一下
Agent: *immediately starts        # Agent：*立刻开始读代码、改文件*
       reading code, editing files*
```

- 什么时候管用 ：任务 简单、定义清晰 ——比如「把这个变量名改掉」「加一行日志」。这种情况下绕一圈去写计划反而是浪费时间。
- 什么时候翻车 ：一旦任务 复杂 ，Agent 就会 原地打转（goes in circles） ——改一下、发现不对、再改一下、又不对，始终找不到主线。

一句话：**简单任务靠直觉，复杂任务靠计划。**

#### 策略 2：隐式规划（Implicit Planning / Chain-of-Thought，思维链）

```makefile
User: "Fix the auth bug"
Agent: "Let me think about this...          # 让我想想……
1. First, I should find the auth-related code   # 1. 先得找到认证相关的代码
2. Then identify where the bug might be          # 2. 再判断 bug 可能在哪
3. Then create a fix                             # 3. 然后给出修复
4. Then test it                                  # 4. 最后测试
Let me start by searching for auth code..."     # 那我先去搜一下认证代码……
```

- 谁在用 ： 绝大多数带有良好系统提示词（system prompt）的 Agent 。
- 怎么做 ：在系统提示词里加入「 think step by step（一步步地思考） 」或结构化的推理指令，模型就会在输出里 自然地把步骤排列出来 ——规划发生在「思考」中，而不是单独产出一份计划文档。

这是目前**性价比最高**的规划方式：不增加额外的 API 往返，只靠提示词就能让模型「三思而后行」。

#### 策略 3：显式规划（Explicit Planning / Plan-then-Execute，先计划后执行）

这一次，规划被**单独拎出来**，分成泾渭分明的两个阶段：

```makefile
# 阶段一：计划（Plan）—— 不产生任何副作用（no side effects）
plan = planner.generate(
    system="Analyze the task and create a step-by-step plan. "
           "Do NOT execute any actions. Only plan.",   # 只分析、只写计划，绝不执行
    user=task
)
# 人类审查计划（可选）
approved_plan = human_review(plan)
# 阶段二：执行（Execute）
for step in approved_plan.steps:
    executor.execute(step)
```

- 谁在用 ： Cline 的 Plan 模式（Plan mode） 、 OpenHands 。
- 关键点 ：
- 第一阶段 只读、只想、不改 ，纯粹产出一份计划；
- 中间可以插入**人类审查（human review）**这一步——这也是后面「Plan/Act 分离」的雏形；
- 第二阶段才真正按步骤执行。

#### 策略 4：分层规划（Hierarchical Planning）

当任务很大时，一份「扁平」的计划不够用，需要**分层**：高层管方向，底层管落地。

```
高层计划（High-level plan）：
  1. 修复认证 bug
  2. 补充单元测试
  3. 更新文档
针对第 1 步的详细计划（Detailed plan for step 1）：
  1.1 找到认证模块
  1.2 复现这个 bug
  1.3 定位根本原因
  1.4 实现修复
  1.5 本地测试修复
```

- 谁在用 ： MetaGPT ——它用「产品经理（PM）→ 架构师（Architect）→ 再由 PM 做任务拆解」的角色分工来实现这种分层。
- 核心思想 ： 先定大目标，再把大目标逐层拆成可执行的小步骤 ，像公司的组织架构一样层层下钻。

#### 策略 5：自适应规划（Adaptive Planning / Plan-Revise-Execute，计划-修订-执行）

这是手册点名的**「最佳实践」**：计划不是一次写死、刻在石头上的，而是一份**会随执行反馈不断演化的「活文档（living document）」**。

```bash
plan = create_initial_plan(task)          # 先生成初始计划
while not task_complete:                  # 任务没完成就一直循环
    step = plan.next_step()               # 取出计划的下一步
    result = execute(step)                # 执行它
    # 根据执行结果重新评估计划
    if result.unexpected:                 # 如果出现意外情况
        plan = revise_plan(plan, result)  # 修订计划
        # 计划据此刻的新信息自我调整（Plan adapts to new information）
```

手册对这一条的评价原话是：**「This is what the best agents do in practice. Plans are living documents that evolve.」（这正是最优秀的 Agent 在实际中所做的——计划是会演化的活文档。）**

- 关键转变 ：从「计划 → 执行」的单向流水线，升级成「计划 → 执行 → 观察 → 修订计划 → 再执行」的 闭环 。真实世界里 bug 的根因、依赖的状态常常和预想不同， 能根据反馈调整计划的 Agent，才扛得住复杂任务。

#### 五种策略横向对比

| 策略 | 规划方式 | 有无独立计划 | 能否纠偏 | 适合场景 |
| --- | --- | --- | --- | --- |
| 1. 不规划 | 直接动手 | 无 | 否 | 简单、定义清晰的任务 |
| 2. 隐式规划（思维链） | 提示词触发「一步步想」 | 无（想完即做） | 弱 | 大多数带良好 system prompt 的 Agent |
| 3. 显式规划 | 先计划、后执行 | 有（可人工审） | 中 | Cline Plan 模式、OpenHands |
| 4. 分层规划 | 高层→底层逐层拆解 | 有（多层） | 中 | MetaGPT 等多角色协作 |
| 5. 自适应规划 | 计划-修订-执行闭环 | 有（会演化） | ** 强 ** | 复杂、充满未知的真实任务 |

### 二、Reflection and Self-Correction（反思与自我纠正）：给 Agent 装一个「内心审查者」

规划解决的是「动手前怎么想」，反思解决的是**「做完（或做了一半）之后，怎么自己给自己挑毛病、自己改」。** 手册给出了两种典型模式。

#### 模式 1：内心审查者（Inner Critic）

这是最经典、也最通用的反思循环：**用一个专门的「审查模型（critic_llm）」去给产出打分，不合格就打回重写，最多循环若干次。**

```python
def reflect_and_correct(output, task, max_iterations=3):
    for i in range(max_iterations):                 # 最多循环 3 次
        critique = critic_llm.generate(
            system="You are a code reviewer. Evaluate this output for:\n"
                   "1. Correctness - does it solve the task?\n"      # 正确性：解决任务了吗？
                   "2. Completeness - is anything missing?\n"        # 完整性：有没有遗漏？
                   "3. Quality - is it well-written?\n"              # 质量：写得好不好？
                   "4. Edge cases - are they handled?\n",            # 边界情况：处理了吗？
            user=f"Task: {task}\n\nOutput:\n{output}"
        )
        if "APPROVED" in critique:                  # 审查通过就直接返回
            return output
        output = improve_llm.generate(              # 否则交给改进模型按意见重写
            system="Improve this output based on the review feedback.",
            user=f"Original output:\n{output}\n\nFeedback:\n{critique}"
        )
    return output
```

- 四个审查维度 （原文照搬）： 正确性（Correctness）、完整性（Completeness）、质量（Quality）、边界情况（Edge cases） 。
- 工作机制 ：审查模型回复「 APPROVED（通过） 」就放行；否则把**批评意见（critique）**喂回给改进模型重写，如此往复，最多  `max_iterations=3`  轮。
- 本质 ：这就是把一个「资深代码审查员」请进循环里，让 Agent 的输出 在被交付给用户之前，先被自己人狠狠挑一遍刺 。

#### 模式 2：Hermes 的情景式反思（Episodic Reflection）

Inner Critic 是「就事论事」地审查当前产出；而 Hermes 走的是另一条路—— **从过去的经验里学习**。它在**任务开始之前**，先去「情景记忆（episodic memory）」里翻一翻：以前有没有做过类似的活儿？

```python
# 在开始一个任务之前
similar_episodes = episodic_memory.search(task_description)   # 搜索相似的历史经历
if similar_episodes:
    reflection = f"""
    I've attempted similar tasks before:          # 我以前做过类似的任务：
{format_episodes(similar_episodes)}
    Based on past experience, I should:           # 基于过去的经验，我应该：
    - {lessons_learned}                            #   - 记住这些教训
    - Avoid: {past_mistakes}                       #   - 避免：过去犯过的错
    - Try: {successful_approaches}                 #   - 尝试：过去成功的方法
    """
    context += reflection                          # 把这段反思拼进上下文
```

- 核心思想 ： 与其每次从零反思，不如把「过去的成败」直接变成「当下的行动指南」。
- 三个关键产出 ：应该 记住什么（lessons learned） 、应该 避免什么（past mistakes） 、应该 尝试什么（successful approaches） 。
- 与 Inner Critic 的分工 ：Inner Critic 是 事后 把关质量；Hermes 的情景反思是 事前 规避老路。两者一个向「过去的自己」取经，一个对「当前的产出」把关，合起来就是 Agent 的自我进化闭环。

### 三、Plan/Act Separation（规划与执行分离）：让 Agent「没想清楚前碰不到代码」

前面策略 3 提到了「先计划、后执行」。把这一思想做到极致，就是 **Cline 的 Plan/Act 双模式**——手册称它为**「黄金标准（Gold Standard）」**。

#### Cline 的实现（黄金标准）

```
┌──
```

```sql
┌─────────────────────────────────────────┐
│  PLAN MODE（计划模式）                    │
│  ✅ 读取文件（Read files）                │
│  ✅ 搜索代码库（Search codebase）         │
│  ✅ 分析依赖（Analyze dependencies）      │
│  ✅ 生成逐步计划（Generate step-by-step） │
│  ❌ 编辑文件（Edit files）                │
│  ❌ 运行命令（Run commands）              │
│  ❌ 创建/删除文件（Create/delete files）  │
│                                          │
│  输出：一份供用户审查的详细计划            │
└──────────────────┬──────────────────────┘
                   │ 用户批准计划（User approves plan）
┌──────────────────▼──────────────────────┐
│  ACT MODE（执行模式）                     │
│  ✅ 编辑文件（Edit files）                │
│  ✅ 运行命令（Run commands）              │
│  ✅ 创建/删除文件（Create/delete files）  │
│  ✅ 所有工具可用（All tools available）   │
│                                          │
│  每一步都需要人类批准（Human approval    │
│  required at each step）                 │
└─────────────────────────────────────────┘
```

- AN MODE（计划模式） ：Agent 只能 读、搜、分析、写计划 —— 四项只读能力 ；编辑、跑命令、增删文件被 明确禁止（❌） 。它的产出只有一份 给人看的计划 。
- ACT MODE（执行模式） ：用户批准计划后才进入。此时 所有工具开放 ，但 每一步都要人类点头 才能执行。
- 中间的闸门 ： 「用户批准计划（User approves plan）」 这一箭，是整个设计的灵魂——它把「想」和「做」用一道 人类可控的闸门 隔开。

#### 为什么这样有效（Why This Works）

手册给出了五条理由：

- 防止过早行动（Prevents premature action） ——Agent 在改动之前，先把情况彻底搞清楚。
- 用户掌控（User control） ——用户可以审查、甚至修改计划，再放行。
- 减少错误（Reduced errors） ——规划阶段就能发现问题，不让它们变成真正的代码。
- 更好的代码质量（Better code quality） ——更多思考被投入到「怎么做」上。
- 可审计的轨迹（Audit trail） ——那份计划本身就是「为什么这么干」的推理记录。

#### Roo Code 的扩展：多种模式（Multiple Modes）

Roo Code 在 Cline 的基础上更进一步，把「Plan/Act 二选一」扩展成**一套可按场景切换的模式**，每种模式绑定不同的能力和权限：

```css
Code Mode（编码模式）      → 完整的编码能力
Architect Mode（架构师模式）→ 只做规划，不编辑文件
Ask Mode（提问模式）        → 只给信息，不采取任何动作
Debug Mode（调试模式）      → 专注于错误诊断
Custom Mode（自定义模式）   → 用户自定义的人设 + 工具权限
```

每种模式都各自拥有三套配置：

- 系统提示词补充（System prompt additions） ——告诉 Agent「你现在是谁、该用什么口吻思考」；
- 工具权限（Tool permissions） ——规定「哪些工具此刻可用」；
- 行为约束（Behavioral constraints） ——圈定「哪些事绝对不能做」。

**设计精髓**：Plan/Act 分离的本质，是**用「模式」来约束「能力边界」**——在错误的时间不给危险的权限。Architect 模式就是「只会想、不会做」的规划者；Ask 模式就是「只动口、不动手」的顾问。这种「**按需授权、按模式收放**」的思路，正是控制 Agent 风险、提升输出质量的关键工程手段。

## 总结

第八部分「规划与推理」围绕一个核心命题展开：**一个靠谱的工程 Agent，必须同时具备「想清楚再动手」和「做完回头检查」两种能力。** 全文的论证链条可以归纳为三步：

- 规划有五种段位，越往后越能扛复杂任务。 从「不规划直接莽」（简单任务最快）→「思维链隐式规划」（提示词触发，性价比最高）→「先计划后执行」（Cline/OpenHands，可人工审）→「分层规划」（MetaGPT，大目标逐层下钻）→「自适应规划」（计划-修订-执行闭环，被手册点名为 最佳实践 ）。关键结论是： 最优秀的 Agent 把计划当作会随反馈演化的「活文档」，而不是刻死的脚本。
- 反思是给 Agent 装两道「质量闸门」。 一道是 事后 的 Inner Critic（内心审查者） ：用专门的审查模型，从正确性、完整性、质量、边界情况四个维度挑刺，不合格就打回重写（默认最多 3 轮）；另一道是 事前 的 Hermes 情景反思 ：动手前先翻「情景记忆」，把过去的教训（避免什么）、经验（尝试什么）直接变成当下的行动指南。
- 规划与执行必须分离。 Cline 的 Plan/Act 双模式 是「黄金标准」：计划模式只读不改、产出供人审查的计划；执行模式全工具开放但每步需人批。它靠五重好处立身——防止过早行动、用户掌控、减少错误、提升质量、留下可审计轨迹。 Roo Code 则把二选一扩展成 Code / Architect / Ask / Debug / Custom 多模式 ，每种模式绑定独立的提示词、工具权限与行为约束，把「按模式收放能力边界」这件事做到了极致。

贯穿始终的一条主线是：**Agent 的能力上限，不只由模型智商决定，更由它的「工作纪律」决定——愿不愿意先谋后动、能不能从反馈里调整计划、敢不敢在交付前自我否定。** 对工程师而言，最可落地的三条经验就是：**复杂任务用自适应规划、给产出配一道 Inner Critic、用 Plan/Act（或多模式）把「想」和「做」在权限层面隔开。**

## 参考 URL

- 主链接（本指南全文）：https://github.com/vasilyevdm/ai-agent-handbook/blob/main/COMPREHENSIVE_AGENT_ENGINEERING_GUIDE_2026.md
- 原文 Part VIII 锚点：https://github.com/vasilyevdm/ai-agent-handbook/blob/main/COMPREHENSIVE_AGENT_ENGINEERING_GUIDE_2026.md#part-viii-planning–reasoning
- 相关项目与框架：
- Cline（Plan/Act 模式）：https://cline.bot
- OpenHands：https://github.com/All-Hands-AI/OpenHands
- MetaGPT（分层规划 / 多角色协作）：https://github.com/geekan/MetaGPT
- Roo Code（多模式）：https://roocode.com
- Hermes Agent（情景式反思 / Episodic Reflection）

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzkwOTAxOTY4Nw%3D%3D&mid=2247485432&idx=1&sn=404f22098babdb4be9724b39e032e678&chksm=c0c058b0f7b7d1a63e41ddcc8d3d3dddd6bf8f16502199547e04407d968acef879732e4ee235
