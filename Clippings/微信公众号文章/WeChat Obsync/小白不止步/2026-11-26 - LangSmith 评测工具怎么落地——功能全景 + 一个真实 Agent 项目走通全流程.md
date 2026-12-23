---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483949&idx=1&sn=a095d012a2f02f7d930dc14ad6d18b15&chksm=f19f5e261b046c84f68f2226b98b3405537c0ffae9754f25c121f7ddd6e6e8ada2eb31c849e5"
title: "LangSmith 评测工具怎么落地——功能全景 + 一个真实 Agent 项目走通全流程"
account: "小白不止步"
published_at: "2026-11-26 10:20:50"
saved_at: "2026-12-19 21:35:59"
sync_id: "art_735061a0816e4e02aee3e4aa51ad00de"
parse_status: "ok"
---

# LangSmith 评测工具怎么落地——功能全景 + 一个真实 Agent 项目走通全流程

🏷️ 标签：#LangSmith #Agent评测 #LLMOps #测试开发 #AI评测

前面我们聊 DeepEval、promptfoo 的时候，LangSmith 一直是被拿来当「配角」对比的。但真要在一个真实项目里把 Agent 的评测做扎实，LangSmith 的评测（Evaluation）能力其实是绕不开的一块——它不只是「看 trace 的观测工具」，评测才是它最值钱、也最被低估的部分。

这一篇我们专门把 LangSmith 的评测工具拆开：**先看什么样的项目会用、它有哪些功能、解决什么问题，再在一个真实的 Agent 项目里一步步落地**。全程给最小可跑代码，读完能直接照抄着用。

## 一、什么样的项目会用 LangSmith 做评测

先建立一个直觉：LangSmith 不是给所有软件用的，它是专门给 **LLM 应用**做评测的工具。哪些项目会用到它，大致能归成四类：

**① RAG 问答类（最主流）** 客服知识库、企业文档搜索、内部问答机器人。特点是：答案不能瞎编，得能从检索到的文档里「找到依据」。评测重点是**检索准不准 + 回答有没有幻觉**。

**② Agent 类（本篇主角）** 能自己拆任务、调工具、多步推理的应用，比如自动写测试用例的 agent、自动处理工单的 agent。特点是：不只看最终答案，还要看「过程」——它选了哪个工具、参数对不对、有没有绕弯路。评测重点是**工具调用准确率 + 任务完成率 + 执行轨迹**。

**③ Chatbot / 对话类** 品牌客服、陪伴式助手、销售 bot。特点是：没有标准答案，好坏看语气、看有没有解决用户意图、看是否符合品牌调性。评测重点是**语义质量 + 语气 + 是否跑题**。

**④ 结构化输出 / 内容生成类** 信息抽取、文本分类、摘要、翻译、代码生成。特点是：输出有格式要求（比如必须返回 JSON），部分有明确对错。评测重点是**格式合法性 + 准确性**——这两类用规则评估器就能判掉一大半。

这四类项目有几个共同点，也正是「为什么它们尤其需要 LangSmith」：

- 输出不确定 ：同一个问题每次答案可能不一样，不能只靠单元测试的  `assert`  来验。
- 质量是「语义」的，不是「对错」的 ：需要 LLM-as-judge 这类裁判来打分。
- 有中间过程 ：检索了哪些文档、调了哪些工具，光看最终输出定位不到问题，需要 trace。
- 上线后还会退化 ：prompt 没改，但底下的模型、数据变了，质量可能悄悄变差，需要在线监控。

一句话判断：**只要产品里有一个「输出没法靠 if-else 断言」的 LLM 环节，LangSmith 评测就适用**；反过来，如果你的产品是纯确定性逻辑（普通 CRUD 后端），那它帮不上忙，也没必要上。

下面这篇，我们聚焦第二类——Agent，因为它是最能体现 LangSmith 评测价值、也最复杂的一类。

## 二、先搞清楚：LangSmith 评测解决什么问题

LLM 的输出是不确定的。同一个 prompt、同一个输入，问三遍可能得到三个答案。这带来的直接后果是：**我们没法靠「感觉」判断一个 Agent 改完之后是不是变好了。**

LangSmith 把这件事拆成两块能力：

- 观测（Observability） ：把 Agent 每一步的调用、工具选择、中间结果都记成 trace，能回放、能排查。
- 评测（Evaluation） ：给「好」下一个可度量的定义，然后自动打分。

这一篇只讲评测。评测又分两种场景，对应 Agent 生命周期的两个阶段：

- 离线评测 （上线前）：拿一份「题库」跑 Agent，看它在标准题上答得对不对。用于选模型、改 prompt、做回归。
- 在线评测 （上线后）：生产流量实时采样打分，看线上质量有没有悄悄变差。

理解了这个前提，下面看功能就顺了。

## 三、功能全景：LangSmith 评测工具到底有哪些功能

### 3.1 数据集 Datasets —— 评测的「题库」

数据集是离线评测的地基。它是一堆「例子（example）」的集合，每条例子由三部分组成：

- inputs ：喂给 Agent 的输入（比如一条需求描述）。
- reference outputs （参考输出，可选）：我们认为「标准答案」长什么样。它 不会 传给 Agent，只给评估器当参照。
- metadata （元数据，可选）：额外标签，用来筛数据、分组统计。

数据集可以从 CSV 导入、手动录入、用 SDK 造，也能**把线上跑过的真实 trace 一键抓下来**变成数据集——这是 LangSmith 最实用的能力之一，后面落地会讲。

### 3.2 实验 Experiments —— 跑一次评测的记录

拿「某个版本的 Agent」在「某个数据集」上跑一遍，就叫一次实验（experiment）。每次实验会记下：

- 每条例子 Agent 的实际输出；
- 每个评估器打的分；
- 完整的执行 trace。

同一个数据集可以跑多个实验（不同 prompt、不同模型、不同参数），然后在界面上**左右并排对比**，谁更好一目了然。

### 3.3 评估器 Evaluators —— 四种打分方式

这是评测的核心。LangSmith 支持四类评估器，按「需不需要大模型」和「要不要人」来分：

**① LLM-as-judge（大模型当裁判）** 让一个大模型按我们给的标准给输出打分。适合评「语义层面」的东西，比如：

- 这条回答正不正确、完不完整；
- 有没有漏掉关键信息；
- 语气是否符合品牌调性。

优点是能评抽象的东西，缺点是**有随机性、有成本**，而且裁判自己也会犯错。

**② 启发式 / 规则评估器（不用大模型）** 确定性、零成本、可重复。典型的有：

-  `exact_match`  ：输出和参考输出完全一致；
- 正则匹配：有没有匹配某个模式；
- JSON 合法性：输出是不是合法 JSON；
- 长度、contains 等。

适合评「有明确对错」的东西，比如脚本语法对不对、输出格式对不对。

**③ 自定义代码评估器** 写一个 Python 函数，接收这次运行的输入输出，返回一个 score（0~1）+ 一个可选的解释。想怎么判就怎么判，灵活度最高，也是实际项目里用得最多的。

**④ 成对对比 Pairwise（两个模型 PK）** 把两个模型的输出放在一起，让裁判（大模型或人）判断「A 更好还是 B 更好」。适合选模型这种「只要知道谁赢」的场景。

### 3.4 人工标注队列 Annotation Queues

有些 case 机器判不准，或者需要「金标准」来训练/校准评估器。LangSmith 提供了人工标注队列：把拿不准的例子丢进去，让人在界面上逐条打标签。打完的数据又回到数据集，形成闭环。

### 3.5 在线评估器 Online Evaluators

上线之后，Agent 跑的是真实流量，没有参考输出。在线评估器就是**挂在线上 trace 上、按采样率自动打分**的一套规则：可以是 LLM-as-judge，也可以是自定义代码。用途是实时监控质量、发现异常、把「翻车样本」抓回来补进离线数据集。

### 3.6 反馈 Feedback

在 Agent 产品里加「点赞 / 点踩 / 星级」这类用户反馈，LangSmith 会自动把它关联到对应的那条 trace 上。这是最便宜、最真实的评测信号——用户用脚投票。

### 3.7 回归测试 + CI 集成

换 prompt、换模型、升级依赖之前，在数据集上重跑一遍，跟上一版对比。LangSmith 能把这一步塞进 CI，设定阈值，**分数没过线就不让发版**。

## 四、落地实战：一个多工具「测试 Agent」的工业级评测

先说清楚前面那个例子为什么不够：一个真实的测试 Agent，绝不只是「需求进、用例出」的单步函数。它是**多工具、多步执行**的——拿到需求后要查历史用例、查接口文档、规划用例、造数据、写脚本、跑脚本、判读失败，一次任务调 46 次工具、走 58 步、烧几万 token。

这种复杂度的 Agent，光评「最终输出的用例像不像」远远不够。它的翻车点藏在**过程**里：工具选错、绕弯路、脚本跑不绿、成本失控。所以工业级的评测，要同时盯住**任务、轨迹、产物、成本**四个层面。

下面我们就把这套评测完整搭起来。

### 4.1 被测对象：一个真实的多工具 Agent

我们用 LangGraph 搭一个控制流真实的测试 Agent。工具内部用 mock 占位（聚焦评测，不在工具实现上耗篇幅），但**工具的选择、编排、多步推理都是真实的**：

```
# agent_under_test.py
import os
from langgraph.prebuilt import create_react_agent
from langchain_openai import ChatOpenAI
from langchain_core.tools import tool

@tool
def retrieve_similar_cases(requirement: str) -> str:
    """根据需求检索历史相似需求与已有测试用例。"""
    return f"「{requirement}」相关历史用例：登录态 2 条、边界值 2 条、异常输入 2 条"

@tool
def query_api_spec(endpoint: str) -> str:
    """查询接口入参、字段约束、错误码。"""
    return f"{endpoint}：入参 amount(int, 必填, >0)、status(str, 枚举)、错误码 400/403/1000"

@tool
def plan_test_cases(requirement: str, context: str) -> str:
    """基于需求 + 检索上下文，规划结构化测试用例（正常/边界/异常三类）。"""
    return f"用例规划（{requirement}）：正常 2、边界 2、异常 2"

@tool
def generate_test_data(cases: str) -> str:
    """按用例约束批量生成测试数据（有效/无效/边界/脏数据）。"""
    return "数据：valid=100, invalid=20, boundary=10, dirty=5"

@tool
def write_pytest(cases: str) -> str:
    """把用例转成 pytest 脚本。"""
    return "def test_demo():\n    assert 1 + 1 == 2\n"

@tool
def execute_tests(script: str) -> str:
    """在沙箱跑 pytest，返回 exit code 与输出。"""
    return "pytest: 3 passed in 0.2s"

@tool
def triage_failure(log: str) -> str:
    """判读失败日志，区分 bug / 环境问题 / 脚本问题。"""
    return "failure_triage: 脚本问题（断言写死）"

llm = ChatOpenAI(model=os.getenv("AGENT_MODEL", "gpt-4o"), temperature=0)
agent = create_react_agent(
    llm,
    [retrieve_similar_cases, query_api_spec, plan_test_cases,
     generate_test_data, write_pytest, execute_tests, triage_failure],
)
```

被测目标，就是把这个 agent 包一层，让 LangSmith 的  `evaluate`  能调它：

```
# target.py —— evaluate 需要「输入 dict → 输出 dict」的函数
from langsmith import traceable
from agent_under_test import agent

@traceable(run_type="chain", name="test-agent")
def test_agent(inputs: dict) -> dict:
    result = agent.invoke({"messages": [("user", inputs["requirement"])]})
    return {"final_output": result["messages"][-1].content}
```

### 4.2 数据集：从生产 trace 抓，而不是手写

工业级的第一条分水岭：**题库不是手写的，是从生产 trace 里长出来的**。每条例子除了输入，还带三样东西——golden 用例（标准答案）、golden 工具序列（该走的正确轨迹）、成本预算（烧 token / 延迟的上限）：

```
from langsmith import Client

client = Client()

examples = [
    {
        "requirement": "订单金额超过 1000 元需转人工审核后才能发货",
        "reference_cases": "正常 2 条（含 1000 边界）、异常 3 条（负值/空/非数字）",
        "golden_tools": ["retrieve_similar_cases", "query_api_spec",
                         "plan_test_cases", "generate_test_data", "write_pytest"],
        "token_budget": 30000,
        "latency_budget_s": 30,
    },
    # ……从生产 trace 抽出来的真实需求，几十到上百条
]

ds = client.create_dataset(dataset_name="test-agent-prod")
client.create_examples(
    inputs=[{"requirement": e["requirement"]} for e in examples],
    outputs=[{k: e[k] for k in ("reference_cases", "golden_tools",
                                "token_budget", "latency_budget_s")} for e in examples],
    dataset_id=ds.id,
)
```

> **从 trace 抓数据**：Agent 上线后，用  `client.list_runs(project_name=...)`  把线上真实需求拉下来，挑出「人工点过赞」的高质量 run，反推它的工具序列当 golden——这样题库永远跟着真实业务走，不会「评测满分、上线翻车」。

### 4.3 评估器：六个维度，盯住任务 / 轨迹 / 产物 / 成本

工业级评测不会只有一个「像不像」，我们挂六个评估器，正好覆盖四个层面。

**① 任务完成度（LLM-as-judge，先校准再用）**

```
from langchain_openai import ChatOpenAI
from langsmith.evaluation import LangChainStringEvaluator

judge = ChatOpenAI(model="gpt-4o", temperature=0)
task_completion = LangChainStringEvaluator(
    "labeled_criteria",
    config={"llm": judge, "criteria": {
        "completeness": "最终输出是否覆盖了正常/边界/异常三类用例，且不遗漏 reference_cases 里的关键场景？只打 0 或 1。"}},
    prepare_data=lambda run, example: {
        "prediction": run.outputs["final_output"],
        "input": example.inputs["requirement"],
        "reference": example.outputs["reference_cases"],
    },
)
```

**② 工具选择准确率（自定义，对比真实轨迹）**

这一条评的是「过程对不对」，只有靠 trace 才能判：

```
def tool_selection_accuracy(run, example):
    actual = [r.name for r in run.child_runs if r.run_type == "tool"]
    golden = example.outputs.get("golden_tools", [])
    # 以 golden 为基准，按顺序数命中了几个（近似最长公共子序列）
    matches, i = 0, 0
    for g in golden:
        if g in actual[i:]:
            matches += 1
            i = actual.index(g, i) + 1
    score = matches / len(golden) if golden else 0.0
    return {"key": "tool_selection", "score": score,
            "comment": f"实际轨迹 {actual} vs 期望 {golden}"}
```

**③ 轨迹效率（自定义，抓冗余调用）**

同一个工具被反复调用、或调用远超必要次数，就是「绕路」：

```
def trajectory_efficiency(run, example):
    actual = [r.name for r in run.child_runs if r.run_type == "tool"]
    golden = example.outputs.get("golden_tools", [])
    redundant = len(actual) - len(set(actual))          # 重复调用
    extra = max(0, len(actual) - len(golden))           # 超额调用
    score = 1.0 if (redundant == 0 and extra <= 1) else 0.5 if extra <= 2 else 0.0
    return {"key": "trajectory_efficiency", "score": score,
            "comment": f"调用 {len(actual)} 次，重复 {redundant}，超额 {extra}"}
```

**④ 脚本可跑性（规则，真的去跑）**

不用大模型猜，直接把产物丢进沙箱  `pytest`  跑一遍：

```
import subprocess, tempfile, os

def script_runnable(run, example):
    # 生产里从 final_output 抽脚本；示例先落一个占位脚本演示判定逻辑
    with tempfile.NamedTemporaryFile("w", suffix=".py", delete=False) as f:
        f.write("def test_placeholder():\n    assert 1 == 1\n")
        path = f.name
    try:
        r = subprocess.run(["python", "-m", "pytest", path, "-q"],
                           capture_output=True, timeout=30)
        return {"key": "script_runnable", "score": 1.0 if r.returncode == 0 else 0.0,
                "comment": r.stdout.decode()[:200]}
    finally:
        os.unlink(path)
```

**⑤ 数据有效性（自定义，评造数据的质量）**

造的数据对不对，看四类占比是否合理：

```
def data_validity(run, example):
    out = run.outputs.get("final_output", "")
    ok = all(k in out for k in ("valid", "invalid", "boundary"))
    return {"key": "data_validity", "score": 1.0 if ok else 0.0,
            "comment": "有效/无效/边界/脏 四类数据是否齐全"}
```

**⑥ 成本与延迟（自定义，工业级必看）**

token 和延迟不是免费的，这是工业级和玩具级最直观的差别：

```
def cost_latency(run, example):
    tokens = getattr(run, "total_tokens", None) or 0
    latency = (run.end_time - run.start_time).total_seconds() if run.end_time else 0.0
    tok_ok = tokens <= example.outputs.get("token_budget", 999999)
    lat_ok = latency <= example.outputs.get("latency_budget_s", 999)
    score = 1.0 if (tok_ok and lat_ok) else 0.5 if tok_ok else 0.0
    return {"key": "cost_latency", "score": score,
            "comment": f"{tokens} token / {latency:.1f}s"}
```

### 4.4 先校准裁判，再跑实验

LLM-as-judge 不能直接信。先拿 10~20 条「人判过」的金标准校准它，看和人的一致率；一致率上了 90% 才放开用。这一步通常在界面上做：把  `task_completion`  的裁判结果和人工标注并排对比，对齐判据。校准通过后，正式跑实验，六个评估器一起上：

```
from langsmith.evaluation import evaluate

evaluators = [task_completion, tool_selection_accuracy, trajectory_efficiency,
              script_runnable, data_validity, cost_latency]

results = evaluate(
    test_agent,
    data="test-agent-prod",
    evaluators=evaluators,
    experiment_prefix="test-agent-gpt4o-v1",
)
df = results.to_pandas()
print(df[["feedback.tool_selection", "feedback.script_runnable",
         "feedback.cost_latency"]].mean())
```

### 4.5 选型用 Pairwise，回归靠基线

换模型（比如 GPT-4o → 更便宜的开源模型），先并排 PK，再跑回归：

```
# ① Pairwise 选型：两个模型同题 PK，看谁整体更优
from langsmith.evaluation import evaluate_comparative

results_pk = evaluate_comparative(
    [test_agent_gpt4o, test_agent_deepseek],   # 两个包了不同模型的 target
    data="test-agent-prod",
    evaluators=[pairwise_evaluator],            # "A 更好 / B 更好 / 平手"
    experiment_prefix="gpt4o-vs-deepseek",
)

# ② 回归：新版本跑完，和上一版基线对比，分数退化就报警
experiments = list(client.list_experiments(dataset_id=ds.id))
baseline = [e for e in experiments if "v1" in e.name]
```

### 4.6 上线：在线评估器 + 反馈回流

Agent 上线后，在线评估器按采样率挂生产流量，重点盯**成本有没有失控、工具选择有没有漂移**：

- 界面进入项目 → Online Evaluators；
- 采样率设 5%，挂  `tool_selection_accuracy`  和  `cost_latency`  两个自定义评估器；
- 用户反馈：产品里加「这组用例有没有用」点踩，写回 trace：

```
client.create_feedback(run_id=run_id, key="human_useful", score=0,
                       comment="用例没覆盖退款场景")
```

攒够「点踩」样本后，把它们的 trace 抓回数据集当负样本，喂给下一轮优化——闭环。

### 4.7 CI 门禁：多阈值卡门，不是单一分数

工业级的「没过线不发版」不是卡一个总分，是**多个维度各自卡阈值**，任何一条不过都拦：

```
# eval_gate.py
import sys
from langsmith.evaluation import evaluate

results = evaluate(test_agent, data="test-agent-prod", evaluators=evaluators)
df = results.to_pandas()

gates = {
    "feedback.tool_selection": 0.9,        # 工具选择准确率 ≥ 90%
    "feedback.script_runnable": 1.0,       # 脚本必须 100% 跑绿
    "feedback.trajectory_efficiency": 0.8,
    "feedback.cost_latency": 0.8,
    "feedback.task_completion": 0.85,
}
failed = []
for col, threshold in gates.items():
    v = df[col].mean()
    print(f"{'✅' if v >= threshold else '❌'} {col}: {v:.2f} (阈值 {threshold})")
    if v < threshold:
        failed.append(col)

if failed:
    print(f"没过线：{failed}")
    sys.exit(1)
```

## 五、落地时的特殊手段与注意点（坑）

- LLM-as-judge 有随机性 ：  `temperature`  一定设成 0，而且关键结论别只信一次，可以跑 3 次取多数，或者配合规则评估器兜底。
- 裁判也会犯错，别把 LLM 打分当真理 ：先拿 10~20 条「人判过」的金标准去校准你的评估器，看它和人判的一致率够不够，再放开用它。
- 离线满分 ≠ 上线不翻车 ：离线题库再全，也覆盖不了线上的长尾。一定要配在线评估器 + 用户反馈，把线上翻车样本回流成新的离线用例。
- 成本控制 ：LLM-as-judge 每一分都是 token 成本。规则能判的（语法、格式、JSON 合法性）就别用大模型；在线采样率别设太高，5% 往往够用。
- 数据集要持续养 ：一份「题库」建完放半年，业务早变了，评测就失去意义。养成习惯：每次上线后，把翻车样本和点踩样本补进数据集。
- trace 要关对范围 ：评测会自动开 trace，注意别把生产敏感数据也一起记进 LangSmith，必要时在  `@traceable`  里对输入做脱敏。
- golden 轨迹跟工具实现强绑定 ：工具名、参数一改，golden 工具序列就全失效。所以 golden 轨迹要跟 agent 版本一起管理、一起升级，别建完就放着。
- 成本评测别只看均值 ：平均 token / 延迟会掩盖长尾——极少数任务一次烧掉几十倍 token，也能把均值拉得挺好看。要盯 P95、P99，卡长尾。

## 六、一句话总结

LangSmith 的评测工具，本质是给「Agent 好不好」**下一个可度量的定义**：用数据集当题库、用四类评估器当尺子、再补上轨迹和成本两把工业级标尺、用实验做对比、用在线评测和用户反馈兜住上线后的真实世界，最后用 CI 的多阈值门禁把「没过线不发版」焊死——一套下来，Agent 的每次改动到底变好还是变坏，不再靠感觉，而是一张能看的表。

最近后台有私信需要交流agent开发相关内容，如果有需要的话，我可以考虑建个群大家一起交流～

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483949&idx=1&sn=a095d012a2f02f7d930dc14ad6d18b15&chksm=f19f5e261b046c84f68f2226b98b3405537c0ffae9754f25c121f7ddd6e6e8ada2eb31c849e5
