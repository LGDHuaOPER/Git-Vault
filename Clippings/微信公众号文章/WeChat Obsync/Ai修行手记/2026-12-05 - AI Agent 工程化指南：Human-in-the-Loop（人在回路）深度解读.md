---
source_url: "https://mp.weixin.qq.com/s?__biz=MzkwOTAxOTY4Nw%3D%3D&mid=2247485436&idx=1&sn=2b5d15bc3038ffc314966916d3548268&chksm=c0c058b4f7b7d1a2d5393384ab54975631c649cf08dbbb0d453dce29dbdad8ccf4e92ca6e08b"
title: "AI Agent 工程化指南：Human-in-the-Loop（人在回路）深度解读"
account: "Ai修行手记"
published_at: "2026-12-05 10:27:35"
saved_at: "2026-12-15 00:56:03"
sync_id: "art_377835bac9554e27812d632b7400a5cd"
parse_status: "ok"
---

# AI Agent 工程化指南：Human-in-the-Loop（人在回路）深度解读

## 概述

如果说前面的部分一直在想办法让 Agent「更聪明、更独立地干活」，那么第九部分「人在回路（Human-in-the-Loop，简称 HITL）」恰恰踩下了一个**必要的刹车**：无论 Agent 多能干，总有一些时刻，必须停下来，让人类介入、拍板、负责。

这部分要回答的，是 Agent 工程里关于「控制权」的三组核心问题：

- Agent 每次想调用工具时，谁说了算？（ 权限模型 Permission Models ）
- 人类以什么方式、在什么环节介入审批？（ 审批工作流 Approval Workflows ）
- Agent 遇到什么情况就该「知难而退」、主动上报求助？（ 升级模式 Escalation Patterns ）

这三个问题背后其实是一条主线：**如何在「让 Agent 自主提效」和「让人类守住底线」之间找到平衡点。** 管得太死，Agent 每走一步都要问，效率归零；放得太松，一个  `rm -rf`  就能毁掉整个项目。

这一部分的核心洞察可以一句话概括：**好的 HITL 不是「处处设卡」，而是「该放手时放手，该拦截时拦截」——把人类的注意力，精准地投放在真正高风险、高价值、Agent 拿不准的少数决策上。**

## 摘要内容

### 一、权限模型（Permission Models）：谁有权决定 Agent 能不能动手

「权限模型」解决的是一个最基础的问题：**当 Agent 想要执行某个操作（比如编辑文件、跑一条命令、调一个 API）时，系统依据什么规则来决定「放行」还是「拦截」？** 手册一口气给出了四种模型，从最保守到最实用，各有取舍。

#### 模型 1：每次都问（Ask Every Time，Cline 模式）

最原始、也最安全的一种：**Agent 的每一次工具调用，都必须经过用户明确批准。**

```cs
Agent wants to: Edit file src/auth.py
[Allow] [Deny] [Allow All for this file]
```

翻译成大白话就是：Agent 想改  `src/auth.py`  这个文件，立刻弹出一个对话框，让你选「允许 / 拒绝 / 对本文件一律允许」。

- 优点（Pros） ：安全性最高，用户始终牢牢掌握控制权，Agent 做的每一步都在你眼皮底下。
- 缺点（Cons） ：对于重复性任务非常慢，会不断打断工作流（interrupts flow）。想象一下改 10 个文件要弹 10 次窗，人会被烦死。

> 适用场景：处理高度敏感、不可逆的操作，或者你完全不信任 Agent 的陌生任务。

#### 模型 2：允许清单（Allow-List，Claude Code 模式）

不再逐个问，而是**预先配置好哪些工具可以「自动放行」**，把权限分成三档：

```json
{
  "permissions": {
    "allow": ["Read", "Glob", "Grep"],
    "ask": ["Edit", "Write", "Bash"],
    "deny": ["dangerous_tool"]
  }
}
```

这段配置的含义是：

-  `allow`  （允许）：  `Read`  （读文件）、  `Glob`  （文件名匹配）、  `Grep`  （文本搜索）这类 只读、无副作用 的操作，直接自动放行，不再打扰你。
-  `ask`  （询问）：  `Edit`  （编辑）、  `Write`  （写入）、  `Bash`  （执行 shell 命令）这类 会改动系统 的操作，每次都要问你。
-  `deny`  （拒绝）：  `dangerous_tool`  这类 危险工具 ，直接禁止，想都别想。
- 优点 ：在安全和速度之间取得了很好的平衡——低风险操作全自动，高风险操作仍受控。
- 缺点 ：有配置成本（Configuration overhead），你得花心思去设计这份清单。

> 这是目前最主流的个人开发者方案：一次配置，长期受益。

#### 模型 3：信任升级（Trust Escalation）

这个模型引入了一个很聪明的思路：**信任是可以「挣」来的。** Agent 的权限会随着它过往的「良好表现」逐步放开：

```apache
New session    → Ask for everything
After 5 safe actions → Auto-approve reads
After 20 safe actions → Auto-approve safe writes
Destructive actions → Always ask
```

翻译成中文：

- 新会话开始：什么都不信， 所有操作都要问 。
- 连续安全执行 5 次后：自动放行 读取类 操作。
- 连续安全执行 20 次后：自动放行 安全的写入类 操作。
- 破坏性操作（destructive actions）： 永远都要问 ，永不自动放行。

这是一种「基于信誉（track record）」的动态授权：Agent 用得越多、越稳，获得的自由度就越高；但一旦触及破坏性红线，立刻回到「每次必问」。

#### 模型 4：基于作用域（Scope-Based，对团队最实用）

手册明确指出，这是**对团队来说最实用（Most Practical for Teams）** 的模型。它不再看「是什么工具」，而是看「操作发生在什么范围 / 作用域内」：

```sql
Within project directory → Auto-approve reads and writes
Outside project directory → Always ask
Shell commands matching allowlist → Auto-approve
Shell commands with side effects → Always ask
API calls → Always ask first time, then remember
```

逐条解释：

- 在项目目录内 ：自动放行读取和写入——反正改的是自己项目里的文件，风险可控。
- 在项目目录外 ：一律询问——Agent 想动项目以外的地方，必须警惕。
- 匹配允许清单的 shell 命令 ：自动放行——比如  `git status`  、  `npm test`  这类已知安全命令。
- 带有副作用的 shell 命令 ：一律询问——可能改变系统状态的命令必须人工把关。
- API 调用 ：第一次询问，之后记住（Remember）——首次需要你点头，之后同类调用就不再打扰。

> **为什么它对团队最实用？** 因为它贴合真实协作场景：团队成员共享同一套「作用域规则」，既保证了「在项目里放手干」的效率，又用「项目外 / 有副作用 / 首次 API」三道闸门守住了边界，还不用像 Allow-List 那样为每个工具逐个配置。

#### 四种模型横向对比

| 模型 | 控制权 | 效率 | 配置成本 | 最适合 |
| --- | --- | --- | --- | --- |
| 每次都问（Cline） | 最高 | 最低 | 无 | 高敏感、不可逆操作 |
| 允许清单（Claude Code） | 高 | 中 | 中 | 个人开发者日常 |
| 信任升级 | 动态 | 高 | 低 | 长时运行、可积累信誉的 Agent |
| 基于作用域 | 中高 | 高 | 低 | 团队 / 多 Agent 协作 |

### 二、审批工作流（Approval Workflows）：人类在哪个环节签字

权限模型解决的是「单个操作放不放行」，而**审批工作流**解决的是「在一整段工作流程里，人类在哪些节点介入、以什么形式签字确认」。手册区分了两种典型场景：个人开发者 vs. 团队协作。

#### 面向个人开发者：同步、在 IDE 里完成

```bash
Agent proposes → Developer approves/modifies → Agent executes
```

这是最简单直接的模式，翻译过来就是：**Agent 先提出方案（proposes）→ 开发者审核并可以修改（approves/modifies）→ Agent 再执行（executes）。**

- 同步（synchronous） ：人就坐在旁边，实时参与每一轮。
- 在 IDE 里（in the IDE） ：审批弹窗直接嵌在开发者的编辑器里，无需切换工具。

> 这是「每次都问」模型在工作流层面的自然延伸：每一步都等你点头，你甚至能顺手改一改它的方案。

#### 面向团队：Composio 模式（把 Agent 纳入标准研发流程）

团队协作时，不可能让一群人围着屏幕逐个点「允许」。手册给出的方案是 **Composio 模式**——让 Agent 融入团队既有的、标准化的开发流程：

```nginx
Agent creates PR → CI runs → Team reviews → Agent addresses comments → Merge
```

拆成标准的五步：

- Agent 创建 PR（Pull Request，拉取请求），而不是直接提交（not a direct commit）。 这是关键设计：Agent 不直接把代码怼进主分支，而是提一个「建议」，等人审。
- CI 自动跑起来（CI runs），发现问题。 持续集成（CI）会自动跑测试、lint、构建，把问题拦下来——然后由 Agent 自己修复（agent fixes them） 。
- 团队成员审查代码（Team reviews code）。 真人来把关代码质量、设计合理性——然后由 Agent 来回应并修改（agent addresses comments） 。
- 最终合并（Merge）必须由人类批准。 无论前面自动化到什么程度，最后那一下「合并进主分支」的权力，始终握在人手里。

> **这个模式的精髓**：Agent 不再是「流程之外的黑箱」，而是**作为一个参与者（participates）嵌入到正常的研发流程中**。它负责干脏活累活（写代码、修 CI、改评论），人类负责关键节点的判断与授权。CI 挡自动化能发现的问题，人审挡设计与意图层面的问题，最后一道合并闸门兜底——层层设防，又层层有人。

#### 两种工作流对比

| 维度 | 个人开发者 | 团队（Composio 模式） |
| --- | --- | --- |
| 介入方式 | 同步、逐轮审批 | 异步、节点审批 |
| 发生位置 | IDE 内弹窗 | PR / CI / 代码审查 |
| 人类角色 | 每一步都点头 | 只在关键节点签字（合并） |
| Agent 自主度 | 低 | 高（在流程框架内自由干活） |
| 适合场景 | 单人快速迭代 | 多人协作、生产级交付 |

### 三、升级模式（Escalation Patterns）：Agent 什么时候该「知难而退」

前面两个小节讲的是「人类如何管住 Agent」，这一节反过来问一个更主动的问题：**Agent 自己什么时候应该停下来说「这个我搞不定 / 不该由我搞」，然后主动上报求助？** 这就是**升级（Escalation）**——把决策权主动交还给人类。

手册用一段  `EscalationPolicy` （升级策略）代码，给出了五条「必须升级」的黄金法则：

```python
class EscalationPolicy:
    def should_escalate(self, situation) -> bool:
        # Always escalate on:
        if situation.is_destructive:
            return True  # rm -rf, DROP TABLE, force push
        if situation.affects_production:
            return True  # Deploy, config change
        if situation.cost > self.cost_threshold:
            return True  # Expensive operations
        if situation.attempts > 3:
            return True  # Agent is stuck
        if situation.confidence < 0.5:
            return True  # Agent is uncertain
        return False
```

 `should_escalate`  方法接收当前处境（situation），返回「是否该上报」。逐条拆解这五个触发条件：

- 破坏性操作（is_destructive）→ 必须升级。 代码注释举了三个「一听就危险」的例子：  `rm -rf`  （递归强制删除）、  `DROP TABLE`  （删数据库表）、  `force push`  （强制推送，可能覆盖他人代码）。这类操作 不可逆、后果严重 ，Agent 绝不能擅自动手。
- 影响生产环境（affects_production）→ 必须升级。 比如部署（Deploy）、改配置（config change）。生产环境是「真枪实弹」的线上系统，一旦出问题就是真实事故，必须由人来拍板。
- 成本超阈值（cost > cost_threshold）→ 必须升级。 当某个操作预计花费过高（Expensive operations，可能是 API 调用费用、计算资源、云成本），超过预设的成本线时，停下来让人类确认「这钱花得值不值」。
- 尝试次数过多（attempts > 3）→ 必须升级。 同一个问题试了 3 次还没解决，说明 Agent 卡住了（Agent is stuck） 。继续硬试只会浪费时间 / token，不如及时上报：「我搞不定，来人看看。」
- 置信度太低（confidence 只有以上五条都不满足时， `return False` ——Agent 才继续自己干。

> **这段代码的设计哲学**：它把「何时该让人介入」从一种模糊的感觉，变成了一套**清晰、可执行、可审计的规则**。前两条（破坏性、生产）守住**安全底线**，第三条（成本）守住**经济底线**，后两条（卡住、没底）则是 Agent 的**自我认知底线**——知道自己能力的边界，恰恰是成熟 Agent 的标志。

## 总结

第九部分「人在回路（Human-in-the-Loop）」围绕一个核心命题展开：**如何在「让 Agent 自主提效」和「让人类守住底线」之间取得平衡。** 全文的论证可以分为三层：

- 权限模型决定「谁能动手」 ：从最保守的「每次都问（Cline）」，到「允许清单（Claude Code）」的三档分流，再到「信任升级」按信誉动态放权，最后落到「基于作用域（Scope-Based）」这个对团队最实用的方案——核心思路是 低风险操作放手、高风险操作受控、破坏性操作永远拦截 。
- 审批工作流决定「在哪签字」 ：个人开发者走「同步、IDE 内逐轮审批」；团队则采用「Composio 模式」，让 Agent 作为参与者嵌入标准研发流程——Agent 建 PR、修 CI、改评论，人类只在「代码审查」和「最终合并」这些关键节点把关。 Agent 融入流程，而非凌驾于流程之上。
- 升级模式决定「何时上报」 ：用一套  `EscalationPolicy`  把「何时该求助」规则化——破坏性、影响生产、成本超阈值、反复失败（卡住）、信心不足（置信度 贯穿始终的一条主线是：**好的 HITL 不是处处设卡、步步审批，而是把人类有限的注意力，精准投放到真正高风险、高价值、Agent 拿不准的少数决策上。** 正如本部分的实践所揭示的——安全的 Agent 系统，靠的不是「永远不放手」，而是「该放手时放手，该拦截时拦截，该上报时绝不自作主张」。

## 参考 URL

- 主链接（本指南全文）：https://github.com/vasilyevdm/ai-agent-handbook/blob/main/COMPREHENSIVE_AGENT_ENGINEERING_GUIDE_2026.md
- 本部分涉及的三个核心概念：
- §40 Permission Models（权限模型）：每次都问 / 允许清单 / 信任升级 / 基于作用域
- §41 Approval Workflows（审批工作流）：个人逐轮审批 / 团队 Composio 模式
- §42 Escalation Patterns（升级模式）：  `EscalationPolicy`  五类触发条件

- 相关项目 / 工具（原文提及）：
- Cline：https://cline.bot
- Claude Code：https://www.anthropic.com/claude-code
- Composio：https://composio.dev

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzkwOTAxOTY4Nw%3D%3D&mid=2247485436&idx=1&sn=2b5d15bc3038ffc314966916d3548268&chksm=c0c058b4f7b7d1a2d5393384ab54975631c649cf08dbbb0d453dce29dbdad8ccf4e92ca6e08b
