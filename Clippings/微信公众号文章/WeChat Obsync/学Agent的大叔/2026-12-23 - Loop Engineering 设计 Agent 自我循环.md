---
source_url: "https://mp.weixin.qq.com/s?__biz=MzI0ODU0MjkwOA%3D%3D&mid=2247484058&idx=1&sn=a55d7844396e02a39fc4bebe02546b8d&chksm=e8991e8eeb7072769230fbd91059adc40db05a9bd45b48659367fca35a1093ec7d5e87921bed"
title: "Loop Engineering 设计 Agent 自我循环"
account: "学Agent的大叔"
published_at: "2026-12-23 08:08:00"
saved_at: "2026-12-24 12:41:36"
sync_id: "art_1d7f89a6abf14763a020d25f61b4db97"
parse_status: "ok"
---

# Loop Engineering 设计 Agent 自我循环

学Agent的大叔 · 12 大 Engineering

工程化系列 · 第 6 / 12 篇

Loop Engineering
设计 Agent 自我循环

**运行层**Agent 和聊天机器人的分水岭

> Agent 与普通 LLM 应用最大的区别：**它能自己决定下一步做什么，并循环执行直到任务完成**。这个「自我循环」就是 Agent 的心脏，Loop Engineering 负责把它设计好。
> 但循环本身不难，难的是**入口、出口、终止条件、预算**。这一篇讲三种主流 Loop 模式，以及三大保命 Budget。

一句话理解：
不设计终止条件的 Agent 一定会死循环；
Loop 的工程重点是「怎么停」，不是「怎么转」。

一、它在 12 大 Engineering 地图里的位置

属于**运行层**，是 Harness 内部的**核心能力**（Harness 包含 Loop）。它消费 Tool 的执行结果、依赖 Memory 维持上下文，同时受 Guardrail 与 Cost 的预算约束——是所有 Engineering 里最容易「一失控就烧钱」的一层。

| 层级定位 运行层 · 决策心脏 驱动「思考 → 行动 → 观察」循环 | 上游依赖 Harness（执行环境）+ Tool（动作）+ Memory / Context（历史观察） | 下游协同 Cost 与 Guardrail 给 Budget 兜底；Observability 记录每一轮；Evaluation 衡量收敛率 |
| --- | --- | --- |

二、它到底在解决什么问题

最常见的生产事故不是答错，是**停不下来**：工具返回报错 → 模型决定再试 → 又报错 → 再试……一晚上把 Token 烧光。其次是**过早收敛**（还没查完就给答案）和**原地打转**（重复调用同一工具）。

一个通用业务场景

某电商客服 Agent 遇到「查无此订单」时没设退出规则，连续 40 轮反复调 query_order，每轮都把同样的报错塞进 Context，最后上下文溢出、服务超时，用户只看到转圈。

### 💡 先写 退出条件 再写循环体。这是一个反直觉但极其有效的顺序。

三、核心能力拆解

| ① 三大模式 ReAct Loop（边想边做）/ Reflexion Loop（做完自评再改）/ Plan-Execute Loop（先规划再执行） | ② 终止条件 任务完成 / Step 用尽 / 超时 / 置信度达标。至少要同时有「成功出口」和「兜底出口」 | ③ 资源预算 Step Budget / Cost Budget / Time Budget——三者是 Loop 的保命三件套 |
| --- | --- | --- |

**ReAct**适合步骤不确定的探索型任务；**Plan-Execute**适合流程固定、可并行的任务；**Reflexion**多一层自评，效果更好但每轮多一次模型调用，成本要算清楚。

把**重复检测**加进 Loop：连续两轮调用同一个工具、参数一样、结果一样，就强制跳出并转人工。这一条能挡掉绝大多数空转。

四、关键指标与落地做法

| 指标 | 含义 | 优化手段 |
| --- | --- | --- |
| 任务收敛率 | 在预算内完成目标的比例 | 优化终止条件与规划质量 |
| 平均 Step 数 | 完成一个任务要走几轮 | 能并行的并行、减少无效观察 |
| 空转率 | 重复调用 / 无进展轮次占比 | 重复检测 + 强制跳出 |
| 单任务成本 | Token + 工具调用总花费 | 三大 Budget + 小模型分流 |

> 💡 三大 Budget 建议**硬编码在循环外层**，不要指望模型「自觉停下来」。模型没有成本概念，工程师必须有。

五、代表工具与成熟度

| 类别 | 代表实现 | 说明 |
| --- | --- | --- |
| 状态图循环 | LangGraph Loop | 用图节点显式定义入口 / 出口 / 条件边 |
| 多角色会话 | AutoGen GroupChat | 多个 Agent 轮流发言形成循环 |
| 流程编排 | CrewAI Process | 顺序 / 层级式任务推进 |
| 自定义 | 手写 while + Budget 计数 | 最可控，也最该先跑通 |
| 成熟度 | ⭐⭐⭐⭐ Loop 已成 Agent 标配 | 模式成熟，难点在预算与退出设计 |

六、一个最小可行示例

def agent_loop(user_msg, max_steps=8, max_cost=0.30, max_seconds=30):

ctx = init_context(user_msg)

started, spent = time.time(), 0.0

last_call = None

for step in range(max_steps):                 # Step Budget

if time.time() - started > max_seconds:   # Time Budget

return fallback("处理超时，已转人工")

if spent > max_cost:                      # Cost Budget

return fallback("本轮预算用尽，已转人工")

action = llm_decide(ctx)                  # 思考：下一步做什么

if action.type == "final":                # 成功出口

return action.answer

if (action.tool, action.args) == last_call:

return fallback("检测到重复调用，已转人工")   # 空转检测

last_call = (action.tool, action.args)

result = harness.execute(action)          # 行动：交给 Harness

spent += result.token_cost                # 记账

ctx.append({"action": action, "observation": result})  # 观察回灌

return fallback("已达最大步数，已转人工")       # 兜底出口

### ✅ 注意 成功出口、兜底出口、空转检测、三大 Budget 都在循环骨架里，与模型能力无关。这才是 Loop Engineering 该写的代码。

七、最容易踩的三个坑

**坑 1 · 不设终止条件**——一定会死循环。max_steps + max_cost + max_time 三件套，缺一不可。

**坑 2 · 把报错当观察原样回灌**——模型会不断重试同一个失败动作。工具返回先由 Harness 归一化，再进 Context。

**坑 3 · 每轮都调最贵模型**——一个任务十几轮，成本翻十几倍。简单决策用小模型 / 规则，复杂推理才上大模型。

八、面试怎么答

### Q：Agent 系统最大的坑是什么？ A： Loop 没设计终止条件 → 死循环 → Token 烧光 → 服务崩溃 。必修三件套：max_steps + max_cost + max_time，再加重复检测与人工接管兜底。

### Q：ReAct、Plan-Execute、Reflexion 怎么选？ A：步骤不确定、需要边查边定的探索型任务用 ReAct ；流程固定、可并行的用 Plan-Execute ；对质量要求高且愿意多付一次模型调用用 Reflexion （做完自评再改）。三者可组合，不是三选一。

本篇小结

Loop Engineering 的功夫全在**出口**上：**什么时候算完成、什么时候该认输、什么时候必须停**。把这三件事写死，Agent 才不会从「自主」滑向「失控」。

📌 本篇落地 Checklist

> ✅ **三大 Budget**：max_steps / max_cost / max_time 硬编码
> ✅ **双出口**：成功出口 + 兜底出口
> ✅ **空转检测**：重复调用强制跳出
> ✅ **观察归一化**：报错先由 Harness 处理再回灌
> ✅ **模型分级**：简单决策别用最贵模型

> 今日思考题
> 给你手头一个多步任务画循环：它的**成功出口**是什么？**兜底出口**是什么？如果第 5 步还没结论，你希望它停在哪？
> 评论区写下你的三大 Budget 数值。

学Agent的大叔

12 大 Engineering 全景拆解 · 第 6 / 12 篇

把 Agent 从"能跑 Demo"做到"敢上生产"，关注我不迷路。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzI0ODU0MjkwOA%3D%3D&mid=2247484058&idx=1&sn=a55d7844396e02a39fc4bebe02546b8d&chksm=e8991e8eeb7072769230fbd91059adc40db05a9bd45b48659367fca35a1093ec7d5e87921bed
