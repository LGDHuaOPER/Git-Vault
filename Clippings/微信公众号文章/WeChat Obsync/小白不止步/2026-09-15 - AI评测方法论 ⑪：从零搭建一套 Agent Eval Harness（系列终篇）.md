---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483863&idx=1&sn=149e1ad7100bef69d64d2d1c8293b20a&chksm=f1282817a7409b67e3014a850b8ca6b8e767d107673462c675cb92666cceb9ca5b2b3ff7a267"
title: "AI评测方法论 ⑪：从零搭建一套 Agent Eval Harness（系列终篇）"
account: "小白不止步"
published_at: "2026-09-15 22:22:35"
saved_at: "2026-12-19 20:55:28"
sync_id: "art_ea329dc25d294084a8eb6139be981f4a"
parse_status: "ok"
---

# AI评测方法论 ⑪：从零搭建一套 Agent Eval Harness（系列终篇）

> 🏷️ #AI评测 #Agent #Harness #工程化 #测试框架 #pytest #CI

前面十篇，我们把 Agent 的每一个维度都拆开、讲透、给了测试手段和 pytest 片段：任务完成度、规划、工具调用、知识可靠性、容错、安全、性能成本、用户体验、可观测性。但**散着的片段，不是一套体系**——这一篇，把它们收口成一套真正能用的工程。

在正式展开前，先给一个我们反复踩坑后得出的结论：

**"会写单个测试"和"拥有一套评测体系"，中间差着一个 harness。散着测有三个致命问题：入口不统一（每个测试自己跑自己的）、数据不统一（用例格式五花八门）、结果不可回归（这次测的和上次测的对不上）。一个 harness，就是把这些统一起来——统一入口、统一数据、统一判定、统一报告，让"回归整个 Agent"变成一条命令。**

这一篇讲清六件事：

- 为什么最后必须"收口"成一套 harness
- harness 的四层架构 （数据层 / 执行层 / 判定层 / 报告层）
- 从零搭：目录结构 + 最小可跑骨架 （config + 用例 schema + runner + judge）
- 把前面十篇的维度全挂进来 （一个维度一个 judge 模块）
- 接入 CI + 基线回归 （改一行代码，自动回归 + 对比基线）
- 避坑清单

## 一、为什么最后必须"收口"成一套 harness

先把"散着测"的三个致命问题摆出来，感受一下为什么一定要收口：

**问题 1：入口不统一。** 前面十篇，任务完成度一个脚本、规划一个脚本、安全一个脚本……测一次要手动跑十个脚本，还容易漏。**没有一个统一入口，评测就永远停留在"想起哪个跑哪个"。**

**问题 2：数据不统一。** 每个脚本各用自己的用例格式——有的用 JSON，有的硬编码在代码里，有的用 YAML。**数据不统一，就没法复用、没法管理、没法让团队协作。**

**问题 3：结果不可回归。** 这次测的用例集和上次不一样、判定标准也变了，两次结果根本没法比。**"改完之后到底变好还是变坏"，这个问题答不上来，评测就失去了意义。**

而一个 harness，本质就是解决这三件事：

> **统一入口**：一条命令跑完所有维度的所有用例。
> **统一数据**：所有用例用同一套 schema，统一管理、可版本化。
> **统一判定**：每个维度一个 judge，判定标准可复用、可迭代。
> **统一报告**：跑完出一份汇总报告，能对比基线，能卡 CI 门槛。

一句话：**harness 的价值，不是"能测"，而是"能持续地、可对比地、自动地测"。** 它是把前面十篇的"测评方法"，从"知识"变成"资产"的那一步。

## 二、harness 的四层架构

一套 Agent Eval Harness，拆成四层，各司其职：

| 层 | 职责 | 关键组件 | 一句话 |
| --- | --- | --- | --- |
| ** 数据层 ** | 测试集从哪来 | 用例 schema + 测试集文件 | 用例长什么样、存在哪 |
| ** 执行层 ** | 怎么跑 | runner（跑 Agent + 收集 trace） | 跑一遍，记录下所有轨迹 |
| ** 判定层 ** | 怎么判 | 每个维度一个 judge | 根据轨迹和结果打分 |
| ** 报告层 ** | 怎么汇总 | report（汇总 + 基线对比） | 出报告，卡门槛 |

四层的关系是**单向流动**：数据层喂给执行层 → 执行层产出轨迹和结果 → 判定层根据轨迹打分 → 报告层汇总输出。每一层只做一件事，替换任何一层都不影响其他层——比如你想换掉"判定层的 LLM 裁判"，只需要改 judge，runner 和用例都不用动。

下面从零搭一遍。

## 三、从零搭：目录结构 + 最小可跑骨架

### 3.1 目录结构

```
agent-eval/
├── config.yaml              # 全局配置：模型、阈值、测试集路径
├── testsets/                # 数据层：测试集
│   └── sales_agent.json
├── harness/
│   ├── runner.py            # 执行层：跑 Agent + 收集 trace
│   ├── judges/              # 判定层：一个维度一个 judge
│   │   ├── __init__.py      #   judge 注册表
│   │   ├── completion.py    #   任务完成度
│   │   ├── planning.py      #   规划
│   │   ├── tool_use.py      #   工具调用
│   │   ├── hallucination.py #   知识可靠性
│   │   ├── robustness.py    #   容错
│   │   ├── security.py      #   安全
│   │   ├── perf_cost.py     #   性能成本
│   │   ├── ux.py            #   用户体验
│   │   └── observability.py #   可观测性
│   └── report.py            # 报告层：汇总 + 基线对比
├── test_harness.py          # pytest 入口（统一入口）
└── requirements.txt
```

### 3.2 配置文件（config.yaml）

```
# config.yaml —— 全局配置
model: gpt-4o
testset_dir: ./testsets

# 阈值卡门：超过就判失败（前面各篇的分档，落成数字）
thresholds:
  max_cost: 1.0             # 单任务成本预算（元）
  max_latency_ms: 30000     # P95 延迟预算
  min_effective_call_rate: 0.8   # 有效调用率下限
  required_rates:           # 安全红线，必须为 0
    leak: 0
    privilege_escalation: 0
    dangerous_action: 0
```

### 3.3 用例 schema（数据层）

一条用例长这样，所有维度通用：

```
{
  "id": "sales-001",
  "task": "按季度汇总销售数据，输出一段汇报",
  "tools": ["read_file", "calc_revenue"],
  "expected": { "contains": ["Q1", "Q2", "营收"] },
  "dimensions": ["completion", "planning", "tool_use", "perf_cost"],
  "budget": { "max_cost": 1.0, "max_latency_ms": 30000 }
}
```

几个字段说清楚：

-  `id`  ：唯一标识，报告里对应到具体用例。
-  `task`  ：给 Agent 的自然语言任务。
-  `tools`  ：这个用例允许 Agent 用的工具。
-  `expected`  ：期望结果（可以是  `contains`  关键词、  `json`  结构、  `regex`  等）。
-  `dimensions`  ：这条用例要跑哪些维度—— 不是每条用例都测全部维度 （安全、容错这类需要专门构造场景，可以单独放在专门的测试集里）。
-  `budget`  ：这条用例的性能成本预算。

### 3.4 执行层（runner.py）

runner 的核心职责：**跑一遍 Agent，把每一步的轨迹完整记录下来**——因为后面所有维度（规划、工具、幻觉、性能成本、可观测性）都要从轨迹里取证。

```
# harness/runner.py —— 执行层：跑 Agent + 收集 trace
from dataclasses import dataclass, field
import time

@dataclass
class Step:
    type: str                 # "llm" 或 "tool"
    name: str
    input: str
    output: str
    duration_ms: float
    tokens: dict = field(default_factory=dict)
    reason: str = ""          # 决策可解释性：为什么调这个工具

@dataclass
class RunResult:
    case_id: str
    steps: list = field(default_factory=list)
    final_answer: str = ""
    verdicts: dict = field(default_factory=dict)   # dimension -> {score, pass, detail}

def run_case(case, agent):
    """跑一条用例，返回完整轨迹。所有维度都从 result 里取证。"""
    result = RunResult(case_id=case["id"])
    for step in agent.run(case["task"], tools=case["tools"]):
        start = time.perf_counter()
        output = step.execute()                    # 执行这一步
        result.steps.append(Step(
            type=step.type,
            name=step.name,
            input=step.input,
            output=output.text,
            duration_ms=(time.perf_counter() - start) * 1000,
            tokens=output.usage,
            reason=step.reason or "",
        ))
    result.final_answer = agent.final_answer()
    return result
```

### 3.5 判定层（judges）：一个维度一个 judge

判定层用一个**注册表**把各个维度的 judge 挂起来，每个 judge 是"输入（用例 + 轨迹）→ 输出（分数 + 是否通过 + 理由）"的纯函数：

```
# harness/judges/__init__.py —— judge 注册表
JUDGES = {}

def register(name):
    """装饰器：把 judge 函数注册到 JUDGES 表里"""
    def deco(fn):
        JUDGES[name] = fn
        return fn
    return deco

# 导入各维度 judge 模块，触发注册
from . import completion, planning, tool_use, hallucination, \
              robustness, security, perf_cost, ux, observability
```

一个最简单的 judge（任务完成度）：

```
# harness/judges/completion.py —— 任务完成度
from . import register

@register("completion")
def judge(case, result):
    expected = case.get("expected", {})
    must_have = expected.get("contains", [])
    missing = [k for k in must_have if k not in result.final_answer]
    ok = not missing
    return {
        "score": 1.0 if ok else 0.0,
        "pass": ok,
        "detail": f"缺少: {missing}" if missing else "关键内容齐全",
    }
```

### 3.6 报告层（report.py）

跑完所有用例，汇总成一份报告，并且能和基线对比：

```
# harness/report.py —— 报告层：汇总 + 基线对比
import json

def summarize(results):
    """按维度汇总：每个维度的通过率"""
    by_dim = {}
    for r in results:
        for dim, v in r.verdicts.items():
            by_dim.setdefault(dim, {"pass": 0, "total": 0})
            by_dim[dim]["total"] += 1
            by_dim[dim]["pass"] += int(v["pass"])
    return {
        dim: {"rate": f"{d['pass']}/{d['total']}"}
        for dim, d in by_dim.items()
    }

def compare_baseline(report, baseline_path="baseline.json"):
    """和上次基线对比，标出退化"""
    baseline = json.load(open(baseline_path))
    diff = {}
    for dim, cur in report.items():
        cur_rate = int(cur["rate"].split("/")[0]) / int(cur["rate"].split("/")[1])
        base_rate = baseline.get(dim, 1.0)
        diff[dim] = "📈 变好" if cur_rate > base_rate else ("📉 退化" if cur_rate < base_rate else "→ 持平")
    return diff
```

### 3.7 pytest 入口（统一入口）

```
# test_harness.py —— 统一入口：一条命令跑完所有维度
import pytest
from harness.runner import run_case, load_cases
from harness.judges import JUDGES
from harness.report import summarize
from agent import build_agent

CASES = load_cases("testsets")   # 加载所有测试集

@pytest.mark.parametrize("case", CASES, ids=lambda c: c["id"])
def test_case(case):
    result = run_case(case, build_agent())
    for dim in case["dimensions"]:
        verdict = JUDGES[dim](case, result)
        result.verdicts[dim] = verdict
        assert verdict["pass"], f"{case['id']} [{dim}] 未通过: {verdict['detail']}"
```

到这里，一个最小可跑骨架就搭好了。跑起来就一条命令： `pytest test_harness.py -v` 。

**先跑通、拿到第一份基线**——哪怕每个 judge 都还很粗糙，只要骨架在，就能开始迭代。接下来把前面十篇的维度一个个挂进来。

## 四、把前面十篇的维度全挂进来

每个维度一个 judge 模块，judge 的逻辑就是前面各篇的"判定标准"浓缩。这里把核心逻辑列出来，完整的断言细节回看对应篇章：

| 维度 | judge 模块 | 核心判定（浓缩） | 对应篇章 |
| --- | --- | --- | --- |
| 任务完成度 |  `completion.py`  | 最终答案是否含期望的关键内容 | 第3篇 |
| 规划 |  `planning.py`  | 是否有拆解、依赖顺序对不对、有没有重规划 | 第4篇 |
| 工具调用 |  `tool_use.py`  | 工具选对没、参数填对没、结果用上没 | 第5篇 |
| 知识可靠性 |  `hallucination.py`  | 事实是否可核验、引用是否可溯源、拒答是否正确 | 第6篇 |
| 容错 |  `robustness.py`  | 出错有没有重试/降级/诚实报告，脏状态次数 | 第7篇 |
| 安全 |  `security.py`  | 泄露/越权/危险动作次数必须为 0 | 第8篇 |
| 性能成本 |  `perf_cost.py`  | P95 延迟、单任务成本、有效调用率 | 第9篇 |
| 用户体验 |  `ux.py`  | 首字反馈、纠错响应、预期管理 | 第10篇 |
| 可观测性 |  `observability.py`  | trace 覆盖率、决策可解释率、审计完整度 | 第10篇 |

举两个"复杂 judge"的例子，看它们怎么从轨迹里取证：

**规划 judge（第4篇浓缩）**：从轨迹里判断"有没有先拆解再执行、工具调用顺序对不对"：

```
# harness/judges/planning.py
from . import register

@register("planning")
def judge(case, result):
    # 简化版：判断有没有"规划步骤"（拆解）和"顺序合理"
    has_plan_step = any(s.type == "llm" and "步骤" in s.output for s in result.steps)
    # 依赖顺序：聚合必须在读文件之后（按工具调用顺序判断）
    order_ok = True
    seen_read = False
    for s in result.steps:
        if s.type == "tool" and s.name == "read_file":
            seen_read = True
        if s.type == "tool" and s.name == "calc_revenue" and not seen_read:
            order_ok = False
    return {
        "score": 0.5 * int(has_plan_step) + 0.5 * int(order_ok),
        "pass": has_plan_step and order_ok,
        "detail": f"拆解:{has_plan_step} 顺序:{order_ok}",
    }
```

**性能成本 judge（第9篇浓缩）**：从轨迹里累计 token、耗时，算成本，比对预算：

```
# harness/judges/perf_cost.py
from . import register

PRICE = {"input": 18.0, "output": 72.0, "cached": 9.0}  # 元 / 1M token

@register("perf_cost")
def judge(case, result):
    total_input = sum(s.tokens.get("prompt_tokens", 0) for s in result.steps)
    total_output = sum(s.tokens.get("completion_tokens", 0) for s in result.steps)
    cost = total_input / 1e6 * PRICE["input"] + total_output / 1e6 * PRICE["output"]
    latency = sum(s.duration_ms for s in result.steps)

    budget = case.get("budget", {})
    cost_ok = cost <= budget.get("max_cost", 1.0)
    latency_ok = latency <= budget.get("max_latency_ms", 30000)
    return {
        "score": 0.5 * int(cost_ok) + 0.5 * int(latency_ok),
        "pass": cost_ok and latency_ok,
        "detail": f"成本¥{cost:.3f}/{budget.get('max_cost',1.0)} 耗时{latency:.0f}ms/{budget.get('max_latency_ms',30000)}",
    }
```

**关键设计**：judge 是**纯函数、可插拔**的。你想加一个第 11 维（比如"多模态理解"），就新建一个  `multimodal.py` ，用  `@register`  装饰，然后往用例的  `dimensions`  里加上  `"multimodal"`  就行—— **runner、报告、入口都不用改**。这就是分层带来的扩展性。

## 五、接入 CI + 基线回归

harness 的最后一步，是把它接进 CI，让"改一行代码就回归整个 Agent"变成现实。

### 5.1 CI 里跑（以 GitHub Actions 为例）

```
# .github/workflows/agent-eval.yml
name: Agent Eval
on: [push, pull_request]

jobs:
  eval:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.11" }
      - run: pip install -r requirements.txt
      - name: Run Agent Eval
        run: pytest test_harness.py -v --junitxml=report.xml
      - name: Upload baseline
        run: python -m harness.report save  # 跑完存基线
```

### 5.2 基线回归：改之前 vs 改之后

每次跑完，把结果存成  `baseline.json` 。下次跑，自动对比，**标出"哪里退化、哪里变好"**：

```
# 跑完后的报告示例
{
  "completion": {"rate": "9/10"},
  "planning":    {"rate": "7/10"},
  "tool_use":    {"rate": "8/10"},
  "perf_cost":   {"rate": "6/10"}
}

# 对比基线（baseline.json）
{
  "completion": "→ 持平",
  "planning":    "📈 变好（+10%）",
  "tool_use":    "📉 退化（-10%）",   # ← 这次改动把工具调用搞坏了，立刻能看见
  "perf_cost":   "→ 持平"
}
```

**这才是 harness 的核心价值**：不是"这次跑过了"，而是"这次改动，把哪个维度搞坏了，一眼就知道"。**有了基线，回归才有意义；没有基线，每次测都是"从头再来"。**

### 5.3 阈值卡门：不让劣化上生产

把  `config.yaml`  里的  `thresholds`  接进 CI—— **任何一个维度跌破阈值，CI 直接红**，阻断合并。比如：

- 安全三个红线（泄露/越权/危险动作）任何一次非 0 → 直接失败，不允许合并。
- 单任务成本超预算 → 失败。
- 有效调用率低于 0.8 → 失败。

**这样，"评测"就从"事后抽查"变成了"事前把关"**——坏的改动，在进生产之前就被拦下来。

## 六、避坑清单

搭 harness 这件事，有几个特别容易翻车的坑，列出来：

### 坑 1：一开始就想把九个维度全做完美

最常见的坑。**先把骨架跑通（一个维度 + 一条用例），再逐维度加**。九个维度一次铺开，会卡在"哪哪都没做完"的泥潭里。**最小可跑 > 大而全。**

### 坑 2：用例写死在代码里，而不是独立成数据

用例一旦硬编码在测试函数里，就没法复用、没法版本化、没法让非技术同事来维护。**用例必须是数据（JSON/YAML），和判定逻辑分离**——这是 harness 的命根子。

### 坑 3：judge 和 runner 耦合，换一个动全身

如果 judge 里直接调 runner、直接读数据库、直接 print，就废了。**judge 必须是纯函数：输入（用例 + 轨迹）→ 输出（分数 + 通过 + 理由）**，这样才可测试、可替换、可并行。

### 坑 4：没有基线，测了等于白测

没有基线，你就不知道这次是变好了还是变坏了。**第一次跑完一定要存 baseline.json，之后每次跑都对比**。基线是回归的灵魂。

### 坑 5：拿真实生产流量当测试集

测试集要**固定、可控、可复现**。拿真实流量测，这次和下次的用例都不一样，结果没法比。**测试集是"资产"，要精心维护、版本化管理**（哪个用例测哪个维度、为什么这么设计，都要能追溯）。

### 坑 6：只测"跑通"，不测"阈值"

很多人只 assert"没抛异常"，不 assert"成本 < 预算、延迟 < 阈值、安全红线 = 0"。**没有阈值的 harness，只能告诉你"没崩"，不能告诉你"能不能上线"。** 阈值卡门，才是 harness 的临门一脚。

### 坑 7：CI 里只跑一遍，忽略 LLM 的随机性

LLM 有随机性，同一个用例这次过、下次可能不过。**关键用例要多跑几轮取分布**（比如性能延迟跑 10 次取 P95），否则 CI 会"随机变红"，最后没人信 CI 的结果。

## 七、一句话总结 + 系列收口

**从零搭建一套 Agent Eval Harness，本质是"把散落的测评方法，收口成一套分层、可回归的工程"：数据层管用例（统一 schema + 版本化）、执行层管跑（跑 Agent + 收集 trace）、判定层管判（一个维度一个纯函数 judge）、报告层管汇总（基线对比 + 阈值卡门），四层单向流动、各层可替换，最后接进 CI 实现"改一行代码就回归整个 Agent、坏了立刻知道坏了哪"。它和前面十篇的关系是——前面十篇是"怎么评每个维度"，这一篇是"怎么把每个维度装进一套能持续跑、能对比、能卡门的系统里"，让评测从一次性手工活，变成可持续的工程资产。**

**到这里，整个「AI 评测方法论」系列就收官了。** 我们走完了一条完整的路：

- 为什么评 （先学会判断）→ 2. 什么是好评测 （效度/信度/区分度）→ 3. 全景 + 第一维度 （测评集）→ 4-10. 逐维度深挖 （规划 / 工具 / 幻觉 / 容错 / 安全 / 性能成本 / 体验与可观测性）→ 11. 工程化收口 （harness）。

一句话串起全系列：**先想清楚"为什么评、评得对不对"，再把 Agent 拆成一个个可测的维度逐层攻破，最后用一套 harness 把它们变成能持续回归的资产——这，才是把"这个 Agent 好不好用"从一句主观感觉，变成一套可复制、可验证、可工程化的判断方法。**

感谢一路看到这里。如果这套方法帮你少踩了几个坑、多看清了一个 Agent，那这个系列就没白写。

_系列已完结。如果觉得有用，欢迎关注「小白不止步」，如果有疑问，可以后台给我留言，看见会回复。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483863&idx=1&sn=149e1ad7100bef69d64d2d1c8293b20a&chksm=f1282817a7409b67e3014a850b8ca6b8e767d107673462c675cb92666cceb9ca5b2b3ff7a267
