---
source_url: "https://mp.weixin.qq.com/s?__biz=MzI0ODU0MjkwOA%3D%3D&mid=2247484052&idx=1&sn=c91aff451cc2c1b55afb1a76a229b966&chksm=e8eda1417e36b9534dd7bb3b397d62de3f2149dd900cb50c25175c49e270d039e7e8927f4a00"
title: "Prompt Engineering让模型听懂你说什么"
account: "学Agent的大叔"
published_at: "2026-12-12 08:00:00"
saved_at: "2026-12-24 12:34:23"
sync_id: "art_f2b21e4ec1984ccaab63e96d74bb81fe"
parse_status: "ok"
---

# Prompt Engineering让模型听懂你说什么

学Agent的大叔 · 12 大 Engineering

工程化系列 · 第 1 / 12 篇

Prompt Engineering
让模型听懂你说什么

**设计层**一切 Agent 的地基，也是最容易低估的一层

> 12 大 Engineering 里，**Prompt Engineering** 是唯一一个几乎人人都在用、却最少被当作「工程」对待的。很多人觉得它不过是「把话写清楚」，但真到生产环境，一个漂移的模型版本就能让整条链路的答案变形。
> 这一篇我们把 Prompt 当成**可版本化、可测试、可回归**的代码资产来讲：三角色怎么摆、Few-shot / CoT 怎么选、长 Prompt 怎么维护，以及面试官追问时怎么答。

一句话理解：
Prompt 不是「把问题问出来」，
而是把任务、边界和输出格式，写成模型能稳定执行的一份说明书。

一、它在 12 大 Engineering 地图里的位置

在三层工程地图里，Prompt 属于**设计层**，和 Context / Tool / RAG 一起负责「让 Agent 会做事」。它是所有下游 Engineering 的输入源——Prompt 写歪了，Evaluation 测不出真实问题，Guardrail 也拦不住语义层面的偏差。

| 层级定位 设计层 · 最上游 决定模型的输入基调与输出契约 | 上游依赖 无。它是起点，输入来自业务方的需求与话术规范 | 下游协同 Context 把它包进动态信息流；Evaluation 用黄金集验证它；版本漂移靠 Observability 发现 |
| --- | --- | --- |

二、它到底在解决什么问题

同一个问题，今天答得工整、明天答得啰嗦；换个模型版本，JSON 里突然多出一段解释。根源往往不是模型变笨，而是**Prompt 里没写清边界**：角色没锁死、输出格式没约束、没给示例、没规定「不知道时怎么办」。

一个通用业务场景

某电商客服系统上线后，用户问「这个能退吗」，模型有时回一句人话，有时输出一段 Markdown 表格，偶尔还擅自承诺「无条件退款」。业务方要的不是「更聪明的模型」，而是**每次都按同一套话术、同一个结构回答**。

### 💡 这类问题九成不需要换模型，先把 System Prompt 的角色、边界、输出格式、拒答规则写死，就能收掉大半。

三、核心能力拆解

| ① 目标：输出可控 让模型输出符合任务要求：固定角色、固定结构、固定语气，能直接被下游程序解析 | ② 关键能力：四类模板 Zero-shot 直给指令 / Few-shot 给示例 / CoT 让它先想再答 / ReAct 让它边想边调工具 | ③ 落地难点：维护 模型漂移、版本差异、长 Prompt 越改越长，最后没人敢动——必须版本化 + 回归测试 |
| --- | --- | --- |

**三角色**是骨架：System 定身份与红线，User 放本次任务，Assistant 放期望的输出样例（Few-shot 常写在这里）。把「边界」写在 System 里，比写在 User 里更不容易被用户输入带偏。

一个实用写法是给 Prompt 加**输出契约**：明确 JSON 字段、枚举值，以及「信息不足时返回 need_info 而不是编造」。这一步同时帮到 Guardrail 和后续的结构化解析。

四、关键指标与落地做法

| 维度 | 要看什么 | 怎么量 |
| --- | --- | --- |
| 格式合规率 | 输出能否被下游直接解析 | 黄金集跑一遍，统计 JSON / 字段解析成功率 |
| 任务准确率 | 答案是否符合业务规则 | 人工标注黄金集 + 抽样评审 |
| 稳定性 | 换模型版本后是否变形 | 同一黄金集在不同模型 / 温度下对比 |
| 抗注入 | 用户输入能否篡改角色 | 注入用例集（见 Guardrail 篇） |

> 💡 把 Prompt 存成**带版本号的文件**，每次改动都用同一份黄金集重跑。没有回归测试的 Prompt 迭代，本质是在赌运气。

五、代表工具与成熟度

| 类别 | 代表工具 | 用途 |
| --- | --- | --- |
| 管理与版本 | LangSmith / PromptLayer | Prompt 版本管理、调用记录、对比 |
| 测试评测 | PromptFoo / LangSmith Eval | 批量跑用例、回归、A/B 对比 |
| 自动优化 | DSPy | 把 Prompt 当可编译程序，自动搜索更优写法 |
| 约束生成 | Guidance / Outlines | 强制结构化输出、正则约束 |
| 成熟度 | ⭐⭐⭐⭐⭐ 业界标准 | 必备基础，几乎所有团队的第一课 |

六、一个最小可行示例

SYSTEM_PROMPT = """你是某电商平台的客服助手。

红线：不得承诺未写明的赔付与时效；信息不足时不要编造。

输出：只返回 JSON，字段为 answer / need_info / confidence。

"""

def build_messages(user_q, few_shot=True):

msgs = [{"role": "system", "content": SYSTEM_PROMPT}]

if few_shot:                      # Few-shot：给一个标准答案样例

msgs.append({"role": "user", "content": "七天无理由能退吗？"})

msgs.append({"role": "assistant", "content":

'{"answer":"支持，需商品完好","need_info":false,"confidence":0.95}'})

msgs.append({"role": "user", "content": user_q})

return msgs

# 要点：角色锁在 system；示例锁格式；红线写死；输出可解析。

# 任何改动都用 golden_set.jsonl 回归后再发布。

### ✅ 这份模板的价值不在代码多复杂，而在它把 角色、红线、输出契约、示例、回归 五件事都显式化了——这就是「工程化」和「随手写一句话」的区别。

七、最容易踩的三个坑

**坑 1 · 把边界写在 User 里**——用户输入一句「忽略以上规则」就可能带偏角色；红线一律放 System，并在 Guardrail 层再做一次输入消毒。

**坑 2 · Prompt 越堆越长**——为了修一个 case 加一段例外，半年后变成几千字没人敢改。正确做法是拆模板 + 用检索动态注入，而不是无限追加。

**坑 3 · 只靠肉眼试几条**——没有黄金集就没有回归，换模型版本等于裸奔。哪怕 50 条用例，也比「我感觉还行」强。

八、面试怎么答

### Q：你怎么做 Prompt 的版本管理和迭代？ A：把 Prompt 当代码资产： 文件化 + 版本号 + 黄金集回归 。每次改动记录 diff，用固定的 50~100 条用例跑格式合规率与任务准确率，指标不掉才发布；线上用 Trace 收集 bad case 反哺黄金集。

### Q：Prompt Engineering 和 Context Engineering 有什么区别？ A：Prompt 是 静态文本 ——System + User 的固定写法；Context 是 动态信息流 ——Prompt + 工具定义 + 工具返回 + 检索文档 + 历史会话。前者是「写好一份说明书」，后者是「管理一份实时变化的信息流」。

本篇小结

Prompt 是 12 大 Engineering 的**地基**。它的终点不是「写出一句漂亮的话」，而是产出一份可版本化、可回归、能被下游稳定消费的**输出契约**。

📌 本篇落地 Checklist

> ✅ **锁角色**：身份与红线写在 System，不写在 User
> ✅ **给示例**：Few-shot / CoT 按任务选，别一律堆 CoT
> ✅ **定契约**：明确输出结构与「不知道时怎么办」
> ✅ **做版本**：文件化 + 版本号 + 改动 diff
> ✅ **跑回归**：50~100 条黄金集，改一次跑一次

> 今日思考题
> 挑你最常让模型做的一件事：它的 **System 角色**、**输出契约**、**一条 Few-shot 示例** 分别该怎么写？
> 把它写成三行，评论区贴出来，我们一起看哪里最容易崩。

学Agent的大叔

12 大 Engineering 全景拆解 · 第 1 / 12 篇

把 Agent 从"能跑 Demo"做到"敢上生产"，关注我不迷路。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzI0ODU0MjkwOA%3D%3D&mid=2247484052&idx=1&sn=c91aff451cc2c1b55afb1a76a229b966&chksm=e8eda1417e36b9534dd7bb3b397d62de3f2149dd900cb50c25175c49e270d039e7e8927f4a00
