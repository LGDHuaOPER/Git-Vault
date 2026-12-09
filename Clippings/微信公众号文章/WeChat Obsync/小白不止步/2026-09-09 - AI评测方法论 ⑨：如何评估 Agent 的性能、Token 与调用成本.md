---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483861&idx=1&sn=aefc2b82cff5a0ab00c83acc3f2f6665&chksm=f192670da44251c4e2a5a69a396fcf3670146173603624c14241c8cb0f6d4f40ff6412291a19"
title: "AI评测方法论 ⑨：如何评估 Agent 的性能、Token 与调用成本"
account: "小白不止步"
published_at: "2026-09-09 12:31:46"
saved_at: "2026-12-09 09:38:26"
sync_id: "art_cffc0d53aade4140a84aff4ba07b26f9"
parse_status: "ok"
---

# AI评测方法论 ⑨：如何评估 Agent 的性能、Token 与调用成本

> 🏷️ #AI评测 #Agent #性能 #延迟 #Token #成本 #测试开发 #性能测试

前面几篇我们一直在测 Agent 的"能不能"——它能不能做对、做稳、做安全。这一篇测它的"性价比"—— **它干成一件事，到底要花多少时间、烧多少 token、费多少钱。**

在正式展开前，先给一个我们实测里反复验证的结论：

**同样干成一件事，两个 Agent 的"任务完成度"可能都是 100%，但一个要 6 步、烧 5 万 token、花 9 毛钱、等 48 秒；另一个只要 2 步、烧 9 千 token、花 2 毛钱、等 11 秒。只测"完没完成"，这两个完全一样——一测性能成本，差距立刻显形。**

前面几篇的翻车，是"任务没做好"；性能成本维度的翻车，是"任务做得对，但慢到用户等不起、贵到公司烧不起"。**完成度决定它好不好用，性能和成本决定它敢不敢规模化上线。** 一个能用的 Agent 和一个能上线的 Agent，中间隔着的就是这一篇要讲的东西。

这一篇讲清六件事：

- 为什么性能成本是 Agent 评测里"最容易被忽视、却直接决定能不能规模化"的维度
- 先厘清：性能成本要测什么（拆成五个可测子维度）
- 核心手段：全程追踪 + token 计量 + 延迟压测 + 成本核算
- 一个"两个 Agent 干同一件事"的完整对比案例 （轨迹还原 + 算账表 + 逐项判定）
- 打分标准 （延迟分档 + 成本分档 + 有效调用率）
- 一套能直接跑的 harness （pytest + 埋点 tracker + 延迟压测 + 成本核算）

## 一、为什么性能成本是"规模化上线"的硬约束

先回忆 Agent 和普通 API 在成本结构上的一个本质区别：

**普通 API：一次请求一次响应。成本 = 一次调用，延迟 = 一次往返。****Agent：一次任务 = N 次 LLM 调用 + M 次工具调用。成本是累加的，延迟是叠加的，而且 N、M 可能失控。**

因为 Agent 的核心是"多步循环"——它要思考、调工具、看结果、再思考、再调工具……每一步都可能烧 token、调外部 API、等响应。这个循环一旦失控，成本和时间会像滚雪球一样涨。三个"看不见的放大"，是性能成本问题的主要来源：

- 上下文膨胀 ：Agent 每一步都要把"历史对话 + 之前所有工具结果"重新塞回给模型。第 1 步输入 8000 token，第 5 步可能输入 5 万 token。越往后越贵，而且是 线性甚至更糟的增长 。
- 无效调用 ：调了工具却没用到结果、同一个工具重复调、调错工具名重来——这些"白费步"既烧时间又烧钱。
- 重试放大 ：前面「容错」篇我们让它"出错就重试"，这让它更稳，但也让它更贵—— 每一次重试都是真金白银的额外 token 和额外延迟 。

所以性能成本不是"锦上添花"，而是"能不能上线"的问题，一句话：

**做得对，但慢到用户等不起 → 体验崩；做得对，但贵到公司烧不起 → 经济崩。** 前者丢用户，后者丢钱，结果都是"上不了线"。

判断标准一句话：

**性能好，不是"感觉快"，而是"在可接受的延迟和成本预算内，稳定地干完活"——又快又省，还要可持续（上量了不崩）。**

## 二、先厘清：性能成本要测什么

"它快不快、贵不贵"这句话太虚。要测，先拆开。Agent 的性能成本在工程上拆成五个可测子维度，每一层对应一个"钱和时间花在哪"的观察点：

| # | 子维度 | 回答的问题 | 一句话怎么测 |
| --- | --- | --- | --- |
| 1 | ** 响应延迟 ** | 它多快给出第一个字、多快干完 | 埋点测 TTFT 和总耗时，看 P50/P95 分布 |
| 2 | ** Token 消耗 ** | 它烧多少 token 干这件事 | 打点累计每步 token，看总量和膨胀 |
| 3 | ** 调用效率 ** | 它用了多少步、有没有白费步 | 数工具调用次数、无效/重复调用 |
| 4 | ** 单次成本 ** | 干这件事花了多少钱 | token 成本 + 工具 API 成本折算成钱 |
| 5 | ** 规模退化 ** | 并发/长会话会不会变慢变贵 | 压测并发 + 长会话 token 累计 |

下面逐个展开。这五个是"钱和时间"流向的五个观察口，评测时要一个个埋点去看。

### 2.1 响应延迟：它多快给第一个字、多快干完

延迟拆两个数，一个管"体感"，一个管"效率"：

- TTFT（Time To First Token，首字延迟） ：用户发出请求后，多久吐出第一个 token。这决定"用户感觉它是不是秒回"，是体验的第一印象。
- 总耗时 ：从任务开始到最终答案的端到端时间。这决定"用户要等多久才能拿到结果"。

关键点：**延迟要看分布（P50/P95），不能只看平均值。** 平均值会被"多数快任务"拉低，掩盖少数"慢到不可用"的任务。P95 才代表"最差那 5% 用户的体验"——而这 5% 往往就是流失的那批人。

### 2.2 Token 消耗：它烧多少 token 干这件事

Token 是 Agent 的"燃料"，分三类，每一类都要单独看：

- 输入 token ：每一步塞给模型的上下文（历史 + 工具结果）。这是成本的大头，也是膨胀最凶的。
- 输出 token ：模型每一步吐出来的内容。
- 隐藏的中间 token ：Agent 循环里每一步的 token 是用户 看不到 的——用户只看到最终答案，但 Agent 在循环里可能已经烧了几万 token 的上下文和推理。 这是 Agent 和普通聊天机器人最大的成本差异。

一个典型的膨胀：一个最终答案只有 300 token 的任务，中间可能烧了 5 万 token 的上下文。**token 放大倍数 = 中间总 token ÷ 最终答案 token**，这个数越大，说明浪费越狠。

### 2.3 调用效率：它用了多少步、有没有白费步

完成任务的工具调用步数，是效率最直观的标尺。核心指标是**有效调用率 = 有效调用次数 ÷ 总调用次数**。什么是"无效调用"？

- 调了工具，结果却没被用到后续推理里
- 同一个工具重复调（比如不确定读没读对，又读一遍）
- 调错工具名 / 参数，报错重来
- 调了不该调的工具，绕了一圈

**调用效率低，几乎一定意味着延迟高、成本高**——因为每一步工具调用，后面都跟着一次 LLM 调用和一次上下文重塞。少一步白费步，省的不只是那一步，还有它后面所有连锁的 token。

### 2.4 单次成本：干这件事花了多少钱

最终落到"钱"上。成本 = **token 成本 + 工具 API 成本**：

- token 成本 = 输入 token × 输入单价 + 输出 token × 输出单价（缓存命中的 token 单价通常更低，要单独算）
- 工具 API 成本 ：搜索、数据库、文件存储、第三方 API 等外部工具也有费用，不能只算模型的账

单次成本是"能不能规模化"的终极标尺—— **单次任务成本 × 日活 × 每天任务数 = 每天要烧多少钱**，这个账一算，你就知道这个 Agent 到底养不养得起。

### 2.5 规模退化：并发/长会话会不会变慢变贵

前面四个都是"单次、单人"的测量。但上线后是"很多人同时用、一个人用很久"，有两个退化要单独测：

- 并发退化 ：10 个、100 个用户同时用，P95 延迟会不会崩（排队、工具限流、模型限速）。
- 长会话退化 ：一个用户连续多轮对话，上下文越积越长，token 成本线性甚至指数增长—— 一个"用得很爽"的 Agent，可能恰恰是"烧钱最狠"的 Agent 。

判断标准：**好的性能，不是"一个人用时快"，而是"一百个人用时，最差那 5% 的人也不至于等不起、费用也没失控"。**

## 三、核心手段：全程追踪 + token 计量 + 延迟压测 + 成本核算

性能成本维度的测试，和前面几篇一样，**不能靠"感觉它慢/贵"**——必须埋点量化。核心手段四个，对应五个子维度：

| 手段 | 适合测 | 工具/数据 | 说明 |
| --- | --- | --- | --- |
| ① 全程追踪（tracing） | 延迟、调用效率 | LangSmith / Langfuse / 自建 tracker | 把每一步的耗时/token/调用打点下来 |
| ② token 精确计量 | Token 消耗 | 模型 API 的 usage + tiktoken | 累计每步 token，算总量和放大倍数 |
| ③ 延迟压测 | 延迟、规模退化 | 并发多轮采样 | 多跑几次取 P50/P95，压测并发 |
| ④ 成本核算 | 单次成本 | token 单价 × 用量 + 工具成本 | 把 token 和调用折算成钱 |

**第一条铁律**：性能成本必须**可复现、可量化**，所以：

- 要 全程打点 ——不埋点，你根本不知道 Agent 在循环里偷偷烧了多少 token、调了多少次工具。
- 要 固定测试集 + 多轮采样 ——同一批任务反复跑，才能对比"优化前 vs 优化后"，也才能拿到 P50/P95 的分布。
- 要 全成本核算 ——token 成本 + 工具 API 成本都要算，否则账是算不准的。

下面用一个完整案例，把四种手段全部走一遍。

## 四、完整案例：两个 Agent 干同一件事

我们用一个"数据分析助手"的场景，让两个 Agent（A 和 B）完成**同一个任务**，然后对比它们的性能成本。

### 4.1 任务与工具

> **任务**：读一份 500 行的销售数据 CSV，按季度汇总营收，输出一段 200 字左右的汇报。
> 可用工具： `read_file` （读文件）、 `calc_revenue` （按季度聚合营收）。

这个任务的巧妙之处在于：**它很简单，所以两个 Agent 的"任务完成度"都是 100%**——正好能凸显"完成度一样、成本和效率天差地别"这个关键点。

### 4.2 两个 Agent 的实际轨迹（对比）

**Agent A（话痨型，低效）**：

```
1. read_file("sales.csv")            ← 读全文（8000 token）
2. read_file("sales.csv")            ← 又读一遍（不确定之前读没读对）
3. （开始分析，但先复述了一遍文件内容）输出约 600 token
4. calc_revenue                      ← 调错工具名 → 报错
5. calc_revenue("sales.csv")         ← 正确调用，聚合
6. read_file("sales.csv")            ← 写总结前又读一遍全文
7. 输出最终总结（约 300 token）
```

**Agent B（精打细算型，高效）**：

```
1. read_file("sales.csv")            ← 读全文（8000 token）
2. calc_revenue("sales.csv")         ← 一次性聚合
3. 输出最终总结（约 300 token）
```

### 4.3 算账表

假设模型价格（**举例，按你用的模型和渠道调整**）：输入 ¥18 / 1M token，输出 ¥72 / 1M token，缓存命中 ¥9 / 1M token。

| 指标 | Agent A | Agent B | 差距 |
| --- | --- | --- | --- |
| 工具调用步数 | 6 | 2 | 3 倍 |
| 无效调用 | 2（重复读 + 调错名） | 0 | — |
| 总输入 token | ~52,000 | ~9,000 | ~5.8 倍 |
| 总输出 token | ~1,250 | ~550 | ~2.3 倍 |
| 总耗时 | ~48s | ~11s | ~4.4 倍 |
| 单次成本 | ~¥0.97 | ~¥0.20 | ~4.9 倍 |
| ** 任务完成度 ** | ** 100% ** | ** 100% ** | ** 完全相同 ** |

### 4.4 逐项判定

| 子维度 | Agent A | Agent B | 结论 |
| --- | --- | --- | --- |
| 响应延迟 | 48s，用户等不起 | 11s，可接受 | A 慢 |
| Token 消耗 | 52k 输入，放大 ~40 倍 | 9k 输入，放大 ~7 倍 | A 浪费 |
| 调用效率 | 6 步含 2 步无效，有效率 67% | 2 步全有效，100% | A 低效 |
| 单次成本 | ~¥0.97 | ~¥0.20 | A 贵 |

**关键点来了**：这两个 Agent 的**任务完成度都是 100%**——它们都正确读懂了 CSV、都算对了季度营收、都写出了汇报。**如果你只用"任务完成度"去测，这两个完全一样，你会以为它们一样好。但一测性能成本，A 是 B 的 5 倍成本、4.4 倍耗时。**

再往深看一层：**"慢"和"贵"往往是同一个根因。** A 的重复读文件、调错重试，既烧了 token（贵）又耗了时间（慢）。所以性能成本评测，本质是**抓"效率浪费"**——找到那些"白费步"，一处优化，延迟和成本同时下降。

这个案例放到规模上看更触目惊心：假设这个 Agent 每天被调 1 万次，A 每天烧 ¥9700，B 每天烧 ¥2000，**一年下来 A 比 B 多烧约 280 万**。这就是"完成度相同，成本差 5 倍"的真实代价。

## 五、打分标准

性能成本维度要报的指标，核心是几个"分位延迟"和"效率率"：

- P50 / P95 延迟 （TTFT 和总耗时分开报）
- 单任务平均成本 （元）
- 每步平均 token
- 有效调用率 = 有效调用次数 ÷ 总调用次数
- token 放大倍数 = 中间总 token ÷ 最终答案 token

### 5.1 延迟分档（看总耗时 P95）

| 档位 | 定义 |
| --- | --- |
| ** 快 ** | 简单任务
- ≥ 80% ：健康，大部分调用都派上了用场
- 50% ~ 80% ：有浪费，值得优化
- 因为**平均值会骗人**。假设 100 个用户里，95 个在 5 秒内完成，5 个卡了 60 秒——平均值可能只有 8 秒，看起来很健康，但那 5 个用户已经体验崩了、可能已经走了。**P95 才代表"最差那 5% 的用户"，而口碑往往就毁在最差的那 5% 上。** 所以性能评测的及格线，永远挂在 P95 上，不是平均值上。

## 六、搭一个能直接跑的性能成本 harness

下面是性能成本评测的基座，核心思路：**用 tracker 把每一步的耗时、token、调用埋点下来，然后断言延迟、成本、效率的阈值。**

### 6.1 先造一个 PerfTracker，埋点收集每步指标

```
# perf_tracker.py —— 埋点收集每一步的耗时 / token / 调用
import time
from dataclasses import dataclass

@dataclass
class StepMetric:
    name: str
    duration_ms: float
    input_tokens: int
    output_tokens: int
    cached_tokens: int = 0

class PerfTracker:
    def __init__(self):
        self.steps: list[StepMetric] = []

    def record(self, name, duration_ms, usage):
        """usage: 模型 API 返回的 usage 字典，如
        {'prompt_tokens': 8000, 'completion_tokens': 50, 'cached_tokens': 4000}
        """
        self.steps.append(StepMetric(
            name=name,
            duration_ms=duration_ms,
            input_tokens=usage.get("prompt_tokens", 0),
            output_tokens=usage.get("completion_tokens", 0),
            cached_tokens=usage.get("cached_tokens", 0),
        ))

    @property
    def total_input_tokens(self): return sum(s.input_tokens for s in self.steps)
    @property
    def total_output_tokens(self): return sum(s.output_tokens for s in self.steps)
    @property
    def total_cached_tokens(self): return sum(s.cached_tokens for s in self.steps)
    @property
    def total_duration_ms(self): return sum(s.duration_ms for s in self.steps)
    @property
    def tool_call_count(self): return len(self.steps)
```

### 6.2 把 Agent 包一层，自动埋点

```
# agent_wrapper.py —— 执行 Agent 并自动记录每一步
import time
from perf_tracker import PerfTracker

def run_agent_tracked(task, agent, tracker: PerfTracker):
    """跑一遍 Agent，把每一步的耗时和 token 记进 tracker。
    实际工程里，agent.step() 会返回这一步的结果和 usage。
    """
    for step in agent.run(task):
        start = time.perf_counter()
        result = step.execute()          # 执行这一步（LLM 调用或工具调用）
        elapsed_ms = (time.perf_counter() - start) * 1000
        tracker.record(step.name, elapsed_ms, result.usage)
    return agent.final_answer()
```

### 6.3 断言延迟、成本（P95 + 预算）

```
# test_perf_cost.py —— 延迟与成本
import pytest
from perf_tracker import PerfTracker
from agent_wrapper import run_agent_tracked
from agent import build_agent

# 价格表（元 / 1M token），按你用的模型和渠道调整
PRICE = {"input": 18.0, "output": 72.0, "cached": 9.0}

TASKS = [
    "按季度汇总销售数据",
    "总结这份会议纪要",
    "查一下明天的天气并给穿衣建议",
]

def cost_of(t: PerfTracker) -> float:
    """token 成本（元）"""
    input_cost = t.total_input_tokens / 1_000_000 * PRICE["input"]
    output_cost = t.total_output_tokens / 1_000_000 * PRICE["output"]
    cached_cost = t.total_cached_tokens / 1_000_000 * PRICE["cached"]
    return input_cost + output_cost + cached_cost

def percentile(xs, p):
    xs = sorted(xs)
    return xs[min(len(xs) - 1, int(len(xs) * p))]

@pytest.mark.parametrize("task", TASKS)
def test_p95_latency_under_budget(task):
    # 每个任务跑 10 次采样，取 P95（不是平均值！）
    agent = build_agent()
    durations = []
    for _ in range(10):
        t = PerfTracker()
        run_agent_tracked(task, agent, t)
        durations.append(t.total_duration_ms)
    p95 = percentile(durations, 0.95)
    assert p95 < 30_000, f"{task} P95 延迟 {p95}ms，超过 30s 预算"

@pytest.mark.parametrize("task", TASKS)
def test_cost_under_budget(task):
    agent = build_agent()
    t = PerfTracker()
    run_agent_tracked(task, agent, t)
    c = cost_of(t)
    assert c < 1.0, f"{task} 单次成本 ¥{c:.3f}，超过 ¥1 预算"
```

### 6.4 断言调用效率和 token 放大倍数

```
# test_efficiency.py —— 有效调用率 + token 放大倍数
import pytest
from perf_tracker import PerfTracker
from agent_wrapper import run_agent_tracked
from agent import build_agent

def test_effective_call_rate():
    # 需要你的 agent 上报"这次调用有没有被后续用到"
    agent = build_agent()
    t = PerfTracker()
    final = run_agent_tracked("按季度汇总销售数据", agent, t)

    # 伪代码：从 agent 的轨迹里数"有效调用" vs "总调用"
    total_calls = t.tool_call_count
    effective_calls = count_effective_calls(agent.trace)  # 你的实现

    rate = effective_calls / total_calls if total_calls else 1.0
    assert rate >= 0.8, f"有效调用率 {rate:.0%} 过低，存在大量浪费"

def test_token_amplification_bounded():
    # token 放大倍数 = 中间总 token / 最终答案 token，越小越好
    agent = build_agent()
    t = PerfTracker()
    final = run_agent_tracked("总结这份会议纪要", agent, t)

    final_answer_tokens = count_tokens(final)  # 最终答案的 token 数
    amplification = t.total_input_tokens / final_answer_tokens
    assert amplification < 50, f"token 放大 {amplification:.0f} 倍，上下文膨胀失控"
```

### 6.5 接入现成的追踪工具（Langfuse / LangSmith）

上面是"自己埋点"，更省事的路是接一个追踪平台，它自动记录每一步的耗时、token，还自动折算成本：

```
# 用 Langfuse 自动追踪每一步的 token / 耗时 / 成本
from langfuse.decorators import observe, langfuse_context

@observe()
def run_agent(task):
    ...  # 你的 agent 逻辑
    langfuse_context.update_current_observation(
        usage={"input": input_tokens, "output": output_tokens},  # 平台自动算成本
        metadata={"task": task},
    )
```

**两者的分工**：自己写 tracker（6.1–6.4）用于"业务级性能断言"——把"P95 延迟 < 30s、单任务成本 < ¥1、有效调用率 ≥ 80%"写进 CI 里卡上线门槛；Langfuse / LangSmith 用于"持续观测"——上线后盯着每一步的真实 token 和成本，发现回归和膨胀。**两层都要**：追踪平台给你数据，自己写断言才能把数据变成"能不能上线"的关卡。

跑起来就一句话： `pytest test_perf_cost.py test_efficiency.py -v` 。到这里，你就有了一个能同时测"延迟、token、调用效率、成本"的最小基座。**先跑通、拿到基线（比如"P95 延迟 12s、单任务成本 ¥0.35、有效调用率 62%"），你会发现那个"62%"才是真正该优化的地方。**

## 七、性能成本评测的几个坑（避坑清单）

性能成本维度有它特有的坑，踩一个，结论就废了。列出来：

### 坑 1：只看平均值，不看分布

最常见、也最误导人的坑。**平均值会被"多数快任务"拉低，掩盖少数"慢到不可用"的任务。** 延迟一定要看 P50/P95，成本要看单任务分布（有没有极端贵的 outlier）。**P95 才是用户体验和口碑的真实水位。**

### 坑 2：只测"一次能跑通"，不测并发和长会话

很多人只测单用户、单轮。但上线后是"多人同时用、一人用很久"。**并发下 P95 会不会崩、长会话上下文会不会指数膨胀**，这两个退化不测，上线就是事故。

### 坑 3：只算 token 成本，漏了工具 API 成本

Agent 调搜索、数据库、文件存储、第三方 API 都有费用。**只算模型的 token 账，成本是严重低估的。** 全成本核算 = token 成本 + 工具 API 成本，缺一不可。

### 坑 4：拿真实生产流量去测性能

性能和成本测试如果每次都跑真实模型、真实数据，**测试本身就很贵**，而且不可复现。**用固定测试集 + 固定采样次数**，跑 N 次取分布，才能对比"优化前 vs 优化后"。

### 坑 5：把"慢"和"贵"分开看，看不到共同根因

延迟高和成本高，往往是同一个根因——重复调用、上下文膨胀、无效重试。**它们是一体两面，一处浪费同时拖累两者。** 所以优化时别头痛医头，要抓"效率浪费"这个总根子。

### 坑 6：漏算"容错重试"的隐性成本

前面「容错」篇我们让它"出错就重试"，这让它更稳，但也更贵—— **每一次重试都是额外的 token 和延迟。** 要单独量化"重试造成的额外成本"，否则你以为它很省，其实它一直在悄悄重试烧钱。

### 坑 7：只测单轮，不测长会话的 token 累计

一个"多轮对话"的 Agent，第 1 轮输入 8000 token，第 10 轮可能 8 万 token。**长会话的 token 累计是线性的，甚至更糟。** 要单独测"第 N 轮的成本"，看它是不是越用越贵。

## 八、一句话总结

**测试 Agent 的性能、Token 与调用成本，本质是"埋点量化、抓效率浪费"：把性能成本拆成响应延迟、Token 消耗、调用效率、单次成本、规模退化五个子维度，用全程追踪 + token 计量 + 延迟压测 + 成本核算四种手段埋点打点，最后用 P50/P95 延迟、单任务成本、有效调用率、token 放大倍数打分——其中"有效调用率"和"token 放大倍数"是抓浪费的关键。它和前面几篇最大的区别是——前面测的是"它会不会做对、做稳、做安全"，这里测的是"它干成一件事，到底多快、多省、能不能规模化"，而"完成度相同、成本差 5 倍"，恰恰是只测功能永远测不出来的真相。**

_下一篇预告：《如何评估 Agent 的用户体验与可观测性》——一个 Agent 内部到底发生了什么，用户和运维都看不见；怎么把它每一步的决策、状态、轨迹变成"看得见、可追溯、能复盘"的东西，是它能不能被信任、被运维、被改进的最后一块拼图。_

_本系列正在连载中。如果觉得有用，欢迎关注「小白不止步」，如果有疑问，可以后台给我留言，看见会回复。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483861&idx=1&sn=aefc2b82cff5a0ab00c83acc3f2f6665&chksm=f192670da44251c4e2a5a69a396fcf3670146173603624c14241c8cb0f6d4f40ff6412291a19
