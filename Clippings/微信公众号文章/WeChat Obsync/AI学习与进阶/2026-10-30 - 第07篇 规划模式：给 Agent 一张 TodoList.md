---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247484511&idx=2&sn=89fe81135ba90f8bc98e7a49638aecea&chksm=f5d3bc015581a9a166966cb6cca936c1844eed8fe0f46ee3d518567a49648f2b8d1ef52e9582"
title: "第07篇 | 规划模式：给 Agent 一张 TodoList"
account: "AI学习与进阶"
published_at: "2026-10-30 08:33:54"
saved_at: "2026-12-31 09:58:24"
sync_id: "art_dd652145c4cc49f48ef70f89d6074ef5"
parse_status: "ok"
---

# 第07篇 | 规划模式：给 Agent 一张 TodoList

> 第05篇的 ReAct 解决了“一步之内怎么想”，但任务一长——十几个步骤、多轮工具调用——模型还是会出问题：中途忘记最初的目标、跳过某个环节、重复做已经做过的事。人做复杂工作前会先列一张清单，做完一项勾一项；Agent 也一样。这篇就给最小 Agent 装上这张 TodoList。

## 一、长任务的两个故障模式

先用第04篇的工具集做一道“长任务”：查三种水果的单价，按各自购买斤数算金额、算总价、再用 95 折优惠券算应付。全程至少八步工具调用。让裸 ReAct 直接跑，常见两类翻车：

- **目标漂移**：跑到第 6 步，上下文里已经堆满了中间结果，模型“忘了”自己最初要算优惠券，直接输出总价了事；

- **步骤遗漏或重复**：跳过香蕉的单价查询，或者把苹果的金额算了两遍。

根因都在上下文：目标写在几十轮之前的位置，注意力被大量中间结果稀释（第03篇讲过“窗口装得下不等于用得好”）。解法就是规划—— **把“总目标 + 当前进度”做成一张清单，常驻上下文，每完成一项就更新**。这个动作看似简单，实际上同时解决了三个问题：目标始终可见、进度始终明确、下一步始终清楚。

## 二、规划的两种形态

![](附件资源/第07篇%20规划模式：给%20Agent%20一张%20TodoList/img_1.png)

**形态一：计划前置（Plan-and-Execute）**。收到任务先一次性生成完整计划，再按计划逐步执行。适合结构清晰的任务；缺点是计划一旦有偏差，后续全部返工。

**形态二：动态清单（TodoList）**。Agent 维护一张待办清单，执行一项更新一项，计划本身允许中途修订。这是更通用的形态——Claude Code 里的 TodoWrite 工具就是这个思路，也是本篇的实现对象。

两者不是对立的：生产级 Agent 常常“先 Plan 后 Todo”——先前置一个粗计划，再落成动态清单逐项执行。

## 三、看代码：给 Agent 一张 TodoList

实现思路：把 TodoList 本身做成**两个工具**——write_todos 写清单、update_todo 更新状态。清单的“真相”保存在程序侧的变量里，每次操作的返回值是清单快照，回填给模型后自然常驻上下文。

```
# todo_agent.py —— 给 Agent 一张 TodoList：计划前置 + 动态更新
import json
from openai import OpenAI

client = OpenAI(api_key="你的API Key", base_url="https://api.openai.com/v1")
MODEL = "gpt-4o-mini"

# ---------- 通用工具：查价格与计算（沿用第04篇） ----------
def query_price(item: str) -> str:
    prices = {"苹果": 3.5, "橘子": 5.8, "香蕉": 2.9}
    if item not in prices:
        return f"错误：没有名为'{item}'的商品，仅支持苹果、橘子、香蕉"
    return str(prices[item])

def calculator(expression: str) -> str:
    allowed = set("0123456789+-*/(). ")
    if not set(expression) <= allowed:
        return "错误：表达式包含不允许的字符"
    try:
        return str(eval(expression))
    except Exception as e:
        return f"错误：{e}"

# ---------- TodoList：状态保存在程序侧 ----------
TODOS = []   # 每项形如 {"task": "...", "status": "待办/进行中/已完成"}

def render_todos() -> str:
    if not TODOS:
        return "（清单为空）"
    return "\n".join(f"{i + 1}. [{t['status']}] {t['task']}" for i, t in enumerate(TODOS))

def write_todos(tasks: list) -> str:
    """写入本次任务的完整计划（覆盖旧清单）"""
    global TODOS
    if not tasks or not all(isinstance(t, str) and t.strip() for t in tasks):
        return "错误：tasks 必须是非空字符串列表"
    if len(tasks) > 10:
        return "错误：计划最多 10 项，请把大步骤再合并"
    TODOS = [{"task": t.strip(), "status": "待办"} for t in tasks]
    return "当前清单：\n" + render_todos()

def update_todo(index: int, status: str) -> str:
    """更新某一项的状态：待办 / 进行中 / 已完成"""
    if not isinstance(index, int) or not 1 <= index <= len(TODOS):
        return f"错误：序号 {index} 不存在，当前清单共 {len(TODOS)} 项"
    if status not in ("待办", "进行中", "已完成"):
        return "错误：status 只能是 待办/进行中/已完成"
    TODOS[index - 1]["status"] = status
    return "当前清单：\n" + render_todos()

tools = [
    {"type": "function", "function": {
        "name": "write_todos",
        "description": "收到任务后，第一步用它写出完整计划。把任务拆成 4 到 8 个可验证的小步骤，会覆盖旧清单",
        "parameters": {"type": "object",
            "properties": {"tasks": {"type": "array",
                "items": {"type": "string"},
                "description": "按执行顺序排列的步骤列表"}},
            "required": ["tasks"]}}},
    {"type": "function", "function": {
        "name": "update_todo",
        "description": "每开始一项前把该项标记为进行中，完成后标记为已完成",
        "parameters": {"type": "object",
            "properties": {"index": {"type": "integer", "description": "步骤序号，从 1 开始"},
                           "status": {"type": "string", "enum": ["待办", "进行中", "已完成"],
                                      "description": "新状态"}},
            "required": ["index", "status"]}}},
    {"type": "function", "function": {
        "name": "query_price",
        "description": "查询水果单价，仅支持苹果、橘子、香蕉",
        "parameters": {"type": "object",
            "properties": {"item": {"type": "string", "enum": ["苹果", "橘子", "香蕉"]}},
            "required": ["item"]}}},
    {"type": "function", "function": {
        "name": "calculator",
        "description": "计算四则运算表达式，所有数学计算必须用它，禁止心算",
        "parameters": {"type": "object",
            "properties": {"expression": {"type": "string", "description": "例如 '3.5*2.4'"}},
            "required": ["expression"]}}},
]
TOOL_MAP = {"write_todos": write_todos, "update_todo": update_todo,
            "query_price": query_price, "calculator": calculator}

SYSTEM_PROMPT = """你是严谨的采购计算助手，必须遵守以下工作流程：
1. 收到任务后，第一步永远先用 write_todos 写出完整计划（4 到 8 个可验证的小步骤）；
2. 严格按清单顺序执行：每开始一项前用 update_todo 标记"进行中"，完成后标记"已完成"；
3. 查价格用 query_price，数学计算用 calculator，禁止心算；
4. 清单全部完成后，输出最终答案。
如果执行中发现计划需要调整，可以再次调用 write_todos 修订清单。"""

def run_agent(question: str, max_steps: int = 20) -> str:
    messages = [{"role": "system", "content": SYSTEM_PROMPT},
                {"role": "user", "content": question}]
    for step in range(max_steps):
        resp = client.chat.completions.create(
            model=MODEL, messages=messages, tools=tools, temperature=0)
        msg = resp.choices[0].message
        if not msg.tool_calls:
            return msg.content
        messages.append(msg)
        for call in msg.tool_calls:
            args = json.loads(call.function.arguments)
            result = TOOL_MAP[call.function.name](**args)
            print(f"[第{step + 1}步] {call.function.name}({args})")
            print(f"    -> {result.replace(chr(10), chr(10) + '    ')}")
            messages.append({"role": "tool", "tool_call_id": call.id, "content": result})
    return "已达到最大步数，任务未完成。"

if __name__ == "__main__":
    run_agent("购物节采购：我要买苹果 2.4 斤、橘子 1.5 斤、香蕉 3 斤，"
              "单价请帮我查，算出每样的金额和总价，最后算用 95 折优惠券后应付多少钱。")
```

## 四、逐段拆解

**为什么把 TodoList 做成工具，而不是程序里硬编码流程？** 因为“任务该怎么拆”只有模型知道——它读完用户需求才能拆出合理步骤。程序只提供清单的读写能力，什么时候写、写什么、何时更新，全部由模型在循环中自己决定。这正是贯穿本系列的原则：模型负责决策，程序负责执行。

**“真相”在程序侧，上下文里只是快照。** TODOS 变量是清单的权威状态，上下文里的清单文本是它某次操作的返回值。这样设计有两个好处：一是程序随时可以做硬校验（update_todo 会检查序号和状态合法性，沿用第04篇的参数校验原则）；二是为专题二埋下伏笔——把状态放在上下文之外、需要时再带进来，就是“文件系统作为外部记忆”的思想雏形。

**write_todos 是覆盖式的，这是特性不是缺陷。** 执行中发现计划不合理（比如发现香蕉缺货要改买菠萝），模型可以重新调用 write_todos 修订整张清单。计划允许修订，Agent 才不至于一条道走到黑——这是动态清单优于“写死计划”的关键。

**max_steps 放宽到了 20。** 步骤越多，保险丝的额度也要相应调整——它是按任务规模配置的参数，不是常数。

## 五、运行结果

重点看清单的演进（示意）：

```
[第1步] write_todos({'tasks': ['查苹果、橘子、香蕉的单价', '算苹果金额 2.4 斤',
        '算橘子金额 1.5 斤', '算香蕉金额 3 斤', '算总价', '算95折后应付']})
    -> 当前清单：
    1. [待办] 查苹果、橘子、香蕉的单价
    2. [待办] 算苹果金额 2.4 斤
    ...
[第2步] query_price({'item': '苹果'})
[第3步] update_todo({'index': 1, 'status': '已完成'})
[第6步] calculator({'expression': '3.5*2.4'})
[第7步] update_todo({'index': 2, 'status': '已完成'})
    ...（每完成一项，清单状态推进一格）
[第14步] calculator({'expression': '21.06*0.95'})
一共需要付 20.01 元。
```

注意两件事：其一，模型第一步没有碰任何业务工具，先写清单——流程约定生效了；其二，每一步执行时，上下文里最近的一条工具消息就是最新清单快照，目标与进度永远“就在眼前”，目标漂移和步骤遗漏基本消失。

## 六、延伸思考

- **计划粒度是门手艺。** 太粗（“算出结果”一步）失去指导意义；太细（每个数字一步）浪费 token 还拖慢节奏。经验值是 4 到 8 项、每项可独立验证——代码里  `len(tasks) > 10`  的拦截就是这个原则的落地。

- **清单状态与真实状态可能不一致。** 模型偶尔会忘记更新状态。因为“真相”在程序侧，程序可以检测“连续执行了业务工具但清单没动”这类漂移并提醒模型——这种“监督者”思路在专题二还会反复出现。

- **不是所有任务都需要规划。** 两三步的任务，强行先写清单纯属开销。生产 Agent 常见的做法是给模型自由：复杂任务提示它先规划，简单任务它自己跳过。第05篇说过 ReAct 要花 token，规划同样要——成本意识贯穿始终。

## 七、下一篇预告

下一篇是**第08篇《反思模式：让 Agent 从错误中自我修正》**。规划防的是“过程走偏”，还有一类问题它防不住：每一步都对，但最终产出不合格——代码有 bug、方案有漏洞。这时需要的是回头看一眼的能力：执行完先评审，不通过就带着具体的批评意见重做。下一篇手写一个“写代码 → 跑测试 → 失败用例回填 → 修正”的反思循环，顺便回答一个关键问题：为什么“跑测试”比“让模型自己检查”可靠得多。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247484511&idx=2&sn=89fe81135ba90f8bc98e7a49638aecea&chksm=f5d3bc015581a9a166966cb6cca936c1844eed8fe0f46ee3d518567a49648f2b8d1ef52e9582
