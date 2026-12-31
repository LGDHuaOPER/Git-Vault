---
source_url: "https://mp.weixin.qq.com/s?__biz=MzI0ODU0MjkwOA%3D%3D&mid=2247484057&idx=1&sn=2a719c96269eaf87d5a294b0e83db9d7&chksm=e82e3cb0e4c1722a3bdbb09102f0d4b092f9cf400e1de847a81ed130728d0ecdc88cb2ac4ff2"
title: "Harness Engineering 把 LLM 套进「缰绳」"
account: "学Agent的大叔"
published_at: "2026-12-21 08:08:00"
saved_at: "2026-12-24 12:41:23"
sync_id: "art_8833572167ff4f1cba468c86f8693ea5"
parse_status: "ok"
---

# Harness Engineering 把 LLM 套进「缰绳」

学Agent的大叔 · 12 大 Engineering

工程化系列 · 第 5 / 12 篇

Harness Engineering
把 LLM 套进「缰绳」

**运行层**决定 Agent 能不能上生产的那一层

> Harness 原意是「马的挽具」——给 LLM 这匹野马装上缰绳。工具调用管理、状态管理、错误兜底、日志埋点、超时控制，这些听起来不性感的活儿，全在这一层。
> 如果说 LLM 是大脑，Harness 就是 Agent 的**身体 + 神经系统**。它是 12 类里最能区分「做过生产」和「只跑过 Demo」的一层。

一句话理解：
光调 API 只能跑 Demo；
配上 Harness，Agent 才敢交到用户手里。

一、它在 12 大 Engineering 地图里的位置

属于**运行层**，是 Loop / Memory / Workflow 的**运行容器**。它不生产智能，但决定了智能能不能被稳定地执行——面试官问「你怎么让 Agent 上生产」，八成想听的就是这一层。

| 层级定位 运行层 · 执行底座 把「模型输出」变成「可靠动作」 | 上游依赖 Tool 的注册信息、Prompt / Context 的输出契约、业务系统的 SLA | 下游协同 Loop 是它内部的核心能力；Observability 靠它的埋点；Guardrail 借它的拦截点生效 |
| --- | --- | --- |

二、它到底在解决什么问题

Demo 里一次 chat.completions.create 就能跑通，生产里要面对：**工具超时、接口 429、状态丢失、部分成功、用户中途取消**。这些都不是模型问题，是工程问题，也没有一个会被 Prompt 修好。

一个通用业务场景

某电商 Agent 大促时订单查询接口偶发超时，模型把报错当成「订单不存在」回复给用户；同一会话重试三次，状态还丢了，最后重复触发了一次退款申请。

### 💡 把「模型调用」和「工具执行」当成 两个可靠性完全不同的系统 来设计，是 Harness 的第一课。

三、核心能力拆解

| ① 工具调用管理 Tool 注册 / 路由 / 重试 / 限流 / 熔断。带退避的重试、幂等键、并发上限 | ② 状态管理 会话态 / 任务态 / 全局态。可持久化、可恢复、可回放 | ③ 错误兜底 重试 / 降级 / 旁路 / 人工接管。每一步失败都有明确去处 |
| --- | --- | --- |

**幂等**是最容易被漏掉的一环：写操作必须带幂等键，否则超时重试会变成重复退款、重复下单。这也是 Guardrail 审批点之外的第二道保险。

**状态快照**（Checkpoint）让长任务可恢复：每一步把状态落盘，进程重启后从断点继续，而不是从头再跑一遍烧 Token。

四、关键指标与落地做法

| 指标 | 含义 | 工程手段 |
| --- | --- | --- |
| 任务成功率 | 端到端完成且结果正确 | 错误兜底、降级、人工接管 |
| P95 延迟 | 含工具调用的端到端耗时 | 并行调用、超时控制、缓存 |
| 重试放大率 | 一次用户请求触发的实际调用数 | 幂等键 + 退避重试 + 熔断 |
| 状态可恢复率 | 中断后能从断点续跑 | Checkpoint 持久化 |

> 💡 别把 Harness 等同于某个框架。**框架只是载体**，状态管理、错误兜底、超时控制这些工程能力，换任何框架都得自己补。

五、代表工具与成熟度

| 类别 | 代表工具 | 用途 |
| --- | --- | --- |
| 编排框架 | LangChain / LangGraph | 状态机、节点、Checkpoint |
| 数据 / 索引 | LlamaIndex / Haystack | 工具与数据源接入 |
| 多 Agent | AutoGen | 多角色会话与任务分派 |
| 工程基础设施 | 消息队列 / Redis / 幂等表 / 熔断组件 | 这些才是生产的真身 |
| 成熟度 | ⭐⭐⭐⭐⭐ 业界框架扎堆 | 赛道最热，也最容易只学框架不学能力 |

六、一个最小可行示例

import time

from functools import wraps

def with_guard(retries=2, timeout=3, fallback="转人工"):

"""Harness 最小骨架：超时 + 退避重试 + 降级 + 幂等"""

def deco(fn):

@wraps(fn)

def wrapper(*args, idempotency_key=None, **kwargs):

for i in range(retries + 1):

try:

return call_with_timeout(fn, timeout, *args, **kwargs)

except TimeoutError:

if i == retries:

log("FALLBACK", key=idempotency_key)

return fallback          # 降级：不把报错当答案

time.sleep(0.5 * (2 ** i))   # 指数退避

except RateLimitError:

breaker.open()               # 熔断，别把上游打挂

return fallback

return fallback

return wrapper

return deco

# 关键：模型看不到这些，它只拿到「干净的结果」或「转人工」。

# 状态、重试、幂等、埋点全部由 Harness 承担。

### ✅ 模型只应该看到 干净的结果或明确的降级 ，不该看到栈回溯、429 和超时。把脏活拦在 Harness 里，Loop 才不会把报错当线索反复绕圈。

七、最容易踩的三个坑

**坑 1 · 把 Harness 等同于框架**——换个框架就以为换掉了 Harness。框架只是载体，状态、兜底、超时、幂等这些能力得自己补齐。

**坑 2 · 写操作不做幂等**——超时重试变成重复退款 / 重复下单。写工具一律带幂等键 + 审批点。

**坑 3 · 状态只存在内存里**——进程一重启长任务全丢。Checkpoint 落盘，才能恢复、回放、排查。

八、面试怎么答

### Q：Harness 和 Loop 的区别是什么？ A：Harness 是 容器 ——管理运行状态、工具调用、错误处理、超时；Loop 是 循环结构 ——Agent 怎么一步一步往下走。Loop 是 Harness 的核心能力之一，Harness 包含 Loop。

### Q：从 Demo 到上生产，你最先补哪几件事？ A：四件： 超时与退避重试 、 幂等与熔断 、 状态持久化 / Checkpoint 、 失败降级与人工接管 。再补 Trace 埋点接 Observability。这四件做完，系统才算能见用户。

本篇小结

Harness 是 Agent 的**可靠性底座**：它不负责让模型更聪明，只负责让模型的每一次输出都能**被安全执行、被失败兜住、被状态记住**。

📌 本篇落地 Checklist

> ✅ **超时 + 退避重试**：别让上游抖动穿透到用户
> ✅ **幂等 + 熔断**：写操作必须可重入
> ✅ **状态落盘**：Checkpoint 支持恢复与回放
> ✅ **降级 + 转人工**：每个失败都有明确去处
> ✅ **埋点**：把 Trace 交给 Observability

> 今日思考题
> 你最近跑通的一个 Demo，如果明天要接 1000 个真实用户，**第一个会崩的地方**是超时、状态、还是重复提交？
> 评论区写下你补的第一块 Harness。

学Agent的大叔

12 大 Engineering 全景拆解 · 第 5 / 12 篇

把 Agent 从"能跑 Demo"做到"敢上生产"，关注我不迷路。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzI0ODU0MjkwOA%3D%3D&mid=2247484057&idx=1&sn=2a719c96269eaf87d5a294b0e83db9d7&chksm=e82e3cb0e4c1722a3bdbb09102f0d4b092f9cf400e1de847a81ed130728d0ecdc88cb2ac4ff2
