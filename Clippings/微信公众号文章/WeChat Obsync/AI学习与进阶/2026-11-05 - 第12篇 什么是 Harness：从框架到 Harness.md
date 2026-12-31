---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247484603&idx=2&sn=63df5b9d68730de0d3002fe70a658e93&chksm=f5613636e73f181b5ea2eae471e83c078a21f3305e3f69af5e7f1f41a146f3d0a3e47e186ef5"
title: "第12篇 | 什么是 Harness：从框架到 Harness"
account: "AI学习与进阶"
published_at: "2026-11-05 12:43:20"
saved_at: "2026-12-31 10:02:08"
sync_id: "art_8a4588f82d3448d99573b600ac793e4e"
parse_status: "ok"
---

# 第12篇 | 什么是 Harness：从框架到 Harness

> 上篇结尾留了个伏笔：任务一旦"必须见机行事"，工作流的预定义路径就不够用，这时候需要一个运行时框架替模型管住权限、上下文、工具和失败。第01篇还埋过另一颗种子：Harness 的原意是马具，把马的力量变成车的动力。本篇把这两颗种子合到一起发芽——说清楚 Harness 到底是什么，框架（Framework）和它差在哪，以及为什么说 Harness 是模型之外的竞争力。从本篇起进入专题二"Agent Harness 解剖"，往后八篇，我们逐个拆它的器官，最后组装一个终端编码 Agent。

## 一、先看一次翻车：裸模型为什么不够用

用一个最直白的实验开场：让模型写一段代码，落盘、运行、看结果。

这个任务听起来人畜无害——写个字符串解析函数而已。但请注意，从模型"动手"的那一刻起，问题的性质就变了。在聊天场景里，模型答错，最多是一段文本不好看，删掉重问就是了；而在动手场景里，模型会把文件写到你的磁盘上、会在你的终端里执行命令。它写错一个路径，可能覆盖你的配置文件；它"聪明地"自动重试，可能把错误操作连做十遍。

我看过一句话，用来概括这个转变再准确不过：模型一旦接触命令行、版本管理、网络和文件系统，问题就从"回答得不够好"，变成了"执行造成实际破坏"。

要让它安全地动手，至少要回答六个问题：

- **工具怎么注册、模型怎么发现**——工具多了以后，模型每轮都看到全部说明书吗？

- **参数错了谁来校验**——模型传了个不存在的路径，是崩掉还是回一句它能读懂的提示？

- **哪些操作放行、哪些拦截**——删除文件、执行命令，都直接照办吗？

- **失败之后怎么恢复**——接口超时、工具报错、任务走进死胡同，谁来兜底？

- **多轮之间的状态放哪**——跑了几十轮的中间产出，都堆在上下文里吗？

- **多个工具调用怎么调度**——三个读文件能不能并行？读和写混在一起呢？

这六个问题有一个共同点：**都不会因为模型升级而自动消失**。恰恰相反，模型越强，我们敢交给它的动作越多，这些问题反而更尖锐。回答这六个问题的那一整层东西，就叫 Harness。

## 二、Harness 是什么：从马具到运行时

先说词源。Harness 在英文里本义是马具：套在马身上的那套皮带、挽索和轭，把马的力气组织成拉车的动力。这里面的分工很值得琢磨—— **力是马的，控制是马具的**。马负责出力，马具负责传导、转向、制动；没有马具，马的力气越大，车翻得越快。

软件语境借的就是这个意象。我给 Harness 下的定义是：**围绕大语言模型构建的运行时框架，把一个文本生成器，提升为能安全、可靠、高效地与外部世界交互的自主智能体**。模型负责出力（推理、决策、生成），Harness 负责把这份力量安全地传导到真实世界——校验它的每一步、拦住它不该做的、接住它摔的跟头。

两个类比帮你定位它：

- 给裸 API 套一层调用封装，好比给发动机装个遥控器——能启动、能熄火，但没有悬挂、没有制动、没有故障诊断，路上颠一下就散架；

- Harness 是造整车——悬挂、制动、安全约束、诊断系统，一样不缺，发动机只是其中一个部件。

这背后还有一个更根本的转变。2023 年我们把模型当"对话伙伴"，每次调用之间靠人类当胶水：复制结果、粘贴到下一段提示词里、手动检查每一步。2024 年之后，模型的角色变成了"编排工具调用的推理引擎"——参谋升职成了指挥官。而指挥官需要的从来不只是聪明，还需要一整套组织系统：通讯、后勤、纪律、参谋部。那套系统，就是 Harness。

## 三、Framework、Runtime、Harness：三个词各管一层

这三个词经常被混用，其实各管一层。《Deep Agents 实战》里给过一个我认为最清晰的划分：

| 层 | 管什么 | 代表 |
| --- | --- | --- |
| 运行时（Runtime） | 持久化执行、流式、状态管理、人机协同的基础设施 | LangGraph、Temporal |
| 框架（Framework） | 模型抽象、工具接口、Agent 循环、中间件 | LangChain、OpenAI Agents SDK |
| Harness | 预置一整套验证过的工具与中间件，开箱即得生产级能力 | Deep Agents、Claude Agent SDK |

打个比方：运行时是工作台、电源和护具；框架是锤子、锯子和钉子；Harness 是一间装修好的工具间——工具挂在墙上，流程写在白板上，进门就能干活。

为什么值得把 Harness 单独分成一层？观察一个事实：成功的 Agent 产品——Claude Code、Manus、Cursor——功能清单惊人地相似：文件系统操作、任务规划、子任务委派、上下文管理。殊途同归说明这些不是各家拍脑袋的差异化功能，而是被市场反复验证过的**必答题**。Harness 的价值，就是把这些验证过的答案固化下来，让你不必每次都从裸循环开始重新发明。

## 四、Harness 的器官系统

![](附件资源/第12篇%20什么是%20Harness：从框架到%20Harness/img_1.png)

把生产级 Harness 解剖开，大致有六个器官，后面几篇会逐一拆解：

1. **控制平面：提示词。** 提示词不是"性格设定"，而是控制平面——分段拼装、分层优先级，Agent 的行为规范、工具使用纪律、安全条款全从这里下发。第06篇讲的五段结构，就是它的入门实现。

2. **心跳：查询循环。** 主循环是全系统唯一的心跳，所有跨轮状态——消息历史、压缩标记、轮次计数——都由它显式管理。生产级循环和  `while True`  的差距，比大多数人想的大得多（下一篇专讲）。

3. **双手：受管执行接口。** 工具不是"模型能力的延长线"，而是受管的执行接口：每次调用先过校验和权限，最危险的能力配最细的规矩（第14篇）。

4. **工作内存：上下文。** 上下文的标准不是"够多"，而是"可治理"——压缩的目标不是塞下更多，而是保住继续工作的语义底座。第09篇的四级压缩就是它的雏形。

5. **兜底：错误恢复。** 错误路径即主路径：重试、回退、熔断、防死循环，是设计时就画在图里的器官，不是出了事故再打的补丁（第18篇）。

6. **他律：独立验证。** 验证必须独立，不能让生成者自己给自己打分——这条原则在本篇的 Demo 里就会用到。

六个器官背后是同一句话：**模型犯错是常态，系统要处理后果**。生产级 Harness 的全部工程，都建立在"承认模型不可靠"这个前提上——目标不是让模型不犯错，而是它犯错时，系统仍然可靠。

顺带感受一下规模：Claude Code 的源码大约 51 万行、1884 个源文件，和 VS Code 核心一个量级。Harness 的工程复杂度不亚于一个完整的编辑器框架——它真不是"给模型套个壳"。

## 五、看代码：裸 API 与简易 Harness 的对照实验

理论说到这，本篇的 Demo 只回答一个问题：给同一个编码任务，裸 API 和一个"五脏初具"的简易 Harness，结果差在哪。任务本身埋了两个坑：要求处理解析失败的条目，并且要求自带测试——裸 API 一次成型，错了没人告诉它；Harness 版有工具可写文件、跑测试，权限器官拦住越界路径，报错回填触发重试，最后由代码侧做独立验收。

```
# harness_why.py —— 同一个编码任务：裸 API 与简易 Harness 的对照实验
import json, os, subprocess, sys, tempfile
from openai import OpenAI

client = OpenAI(api_key="你的API Key", base_url="https://api.openai.com/v1")
MODEL = "gpt-4o-mini"
SANDBOX = os.path.join(tempfile.gettempdir(), "harness_sandbox")   # 允许读写的唯一目录
os.makedirs(SANDBOX, exist_ok=True)

# 任务埋了两个坑：要处理解析失败的条目；要自带测试
TASK = ('写一个 Python 函数 parse_scores(text)：输入形如 "Alice=92, Bob=78, Carol=缺失" 的字符串，'
        '返回一个字典，值能解析成整数的键值对照常放入，解析失败的条目直接跳过。'
        '把函数定义和 3 行测试代码写在同一个文件 scores.py 里，测试要覆盖解析失败的条目。')

def extract_code(text: str) -> str:
    """从回复中提取代码块；没有代码块标记就把整段当作代码"""
    if "```" not in text:
        return text
    start = text.find("```")
    nl = text.find("\n", start)                     # 跳过 ```python 这一行
    end = text.find("```", nl)
    return text[nl + 1: end if end != -1 else len(text)]

def run_python(path: str):
    """落盘运行，返回（是否通过, 输出与报错）"""
    r = subprocess.run([sys.executable, path], capture_output=True, text=True, timeout=30)
    return r.returncode == 0, (r.stdout + r.stderr).strip()

# ---------- 方式一：裸 API，一次调用，成败听天由命 ----------
def bare_run() -> dict:
    resp = client.chat.completions.create(
        model=MODEL, temperature=0,
        messages=[{"role": "user", "content": TASK + "\n直接给出完整代码。"}])
    path = os.path.join(SANDBOX, "scores_bare.py")
    with open(path, "w", encoding="utf-8") as f:
        f.write(extract_code(resp.choices[0].message.content))
    ok, output = run_python(path)
    return {"passed": ok, "calls": 1, "output": output}

# ---------- 方式二：简易 Harness（工具 + 权限 + 重试 + 独立验收） ----------
TOOLS = [
    {"type": "function", "function": {
        "name": "write_file",
        "description": "把文本内容写入工作目录下的文件",
        "parameters": {"type": "object", "properties": {
            "path": {"type": "string", "description": "工作目录内的相对路径"},
            "content": {"type": "string", "description": "完整文件内容"}},
            "required": ["path", "content"]}}},
    {"type": "function", "function": {
        "name": "run_python",
        "description": "运行工作目录下的一个 Python 文件，返回输出与报错信息",
        "parameters": {"type": "object", "properties": {
            "path": {"type": "string", "description": "工作目录内的相对路径"}},
            "required": ["path"]}}},
]

def check_permission(name: str, args: dict):
    """权限器官：返回 None 表示放行，返回字符串就是拒绝理由"""
    raw = args.get("path", "")
    full = os.path.abspath(os.path.join(SANDBOX, raw))
    if not full.startswith(SANDBOX + os.sep):       # 绝对路径和 ../ 上跳都会在这里被拦下
        return f"权限拒绝：{raw} 越出了允许读写的工作目录"
    return None

def execute(name: str, args: dict) -> str:
    """故障安全包装：任何异常都转成给模型看的文本，而不是让程序崩溃"""
    denied = check_permission(name, args)
    if denied:
        return denied
    try:
        if name == "write_file":
            with open(os.path.join(SANDBOX, args["path"]), "w", encoding="utf-8") as f:
                f.write(args["content"])
            return f"已写入 {args['path']}（{len(args['content'])} 字符）"
        if name == "run_python":
            ok, output = run_python(os.path.join(SANDBOX, args["path"]))
            return output if output else "（运行完成，无输出）"
    except Exception as e:
        return f"工具执行出错：{type(e).__name__}: {e}"     # 报错也是观察结果，不抛出
    return f"未知工具：{name}"

def harness_run(max_turns: int = 6) -> dict:
    system = ("你是编程助手。必须用工具完成任务：先用 write_file 写文件，再用 run_python 运行验证；"
              "运行报错时，根据报错信息修改文件后重跑，直到测试通过。")
    messages = [{"role": "system", "content": system},
                {"role": "user", "content": TASK}]
    calls, log = 0, []
    for turn in range(1, max_turns + 1):
        resp = client.chat.completions.create(
            model=MODEL, temperature=0, messages=messages, tools=TOOLS)
        msg = resp.choices[0].message
        if not msg.tool_calls:                      # 模型不再动手：跳出循环，进入独立验收
            break
        messages.append(msg)                        # 助手消息（含工具调用请求）入列
        for tc in msg.tool_calls:
            args = json.loads(tc.function.arguments)
            result = execute(tc.function.name, args)
            calls += 1
            log.append(f"第{turn}轮 {tc.function.name}({args.get('path', '')}) -> {result[:60]}")
            messages.append({"role": "tool", "tool_call_id": tc.id, "content": result})
    # 独立验收：不管模型自称完成了没有，代码侧最后再跑一次测试
    path = os.path.join(SANDBOX, "scores.py")
    ok, output = (False, "模型没有写出 scores.py")
    if os.path.exists(path):
        ok, output = run_python(path)
    return {"passed": ok, "calls": calls, "log": log + [f"独立验收：{output[:80]}"]}

if __name__ == "__main__":
    print("== 方式一：裸 API，一次调用 ==")
    r1 = bare_run()
    print(f"落盘运行{'通过' if r1['passed'] else '未通过'}，模型调用 {r1['calls']} 次")
    print("  输出：", r1["output"][:150].replace("\n", "\n  "))
    print("\n== 方式二：简易 Harness（工具 + 权限 + 重试） ==")
    r2 = harness_run()
    for line in r2["log"]:
        print("  |", line)
    print(f"独立验收{'通过' if r2['passed'] else '未通过'}，工具调用 {r2['calls']} 次")
```

## 六、逐段拆解

** `extract_code` ：对模型输出永远保持容错。** 模型可能用代码块包裹代码，也可能裸给一段代码，还可能把"`` `python"写成"` ``Python"。这个函数只做最少的假设：有代码块就取第一块，没有就整段当作代码。裸 API 方式的一切容错也就到此为止了——落盘跑一次，成败听天由命。

** `check_permission` ：一行判断拦住两类越界。** 关键在  `os.path.abspath(os.path.join(SANDBOX, raw))`  这一步：不管模型传的是绝对路径（ `C:/Users/xxx/scores.py` ）还是带  `..`  的相对路径（ `../scores.py` ），拼接后再取绝对路径，都能被归一化，然后用  `startswith(SANDBOX + os.sep)`  一刀切——落在沙箱外就拒绝。注意拒绝时返回的是**带原因的字符串**，而不是抛异常：这句话会作为工具结果回到模型面前，模型能读懂"我越界了"并改用相对路径重试。权限器官的目标不是惩罚，是纠正。

** `execute` ：故障安全，报错也是观察结果。** 整个函数体包在 try 里，任何异常都转成  `工具执行出错：异常类型: 信息`  这样的文本返回。这是 Harness 最容易被低估的一个器官：如果工具异常直接向上抛，主循环崩溃，Agent 死在半路；转成文本回填，模型拿到的是它能读懂的信息，下一轮自己就修正了。程序崩溃和"模型收到一条报错消息"，是两种完全不同的命运。

** `harness_run` ：两个终止出口。** 第一是模型不再发起工具调用——它认为干完了，循环跳出；第二是  `max_turns`  防死循环——模型如果陷入"报错→乱改→再报错"的打转，最多六轮就强制收手。第08篇讲反思模式时提过"过度反思"的坑，工程上的收口就是这里：**任何循环都必须有轮数上限**。

**独立验收：最后一步不信任任何人。** 模型可能自称"任务完成"，也可能跑了个没有断言的假测试。所以代码侧最后再跑一次  `scores.py` ，退出码为零才算通过——生成者说了不算，验证器官说了算。这就是六器官里"他律"那一环。

## 七、运行结果

实测（示意）：

```
== 方式一：裸 API，一次调用 ==
落盘运行未通过，模型调用 1 次
  输出： Traceback (most recent call last):
  File "scores_bare.py", line 11, in <module>
  AssertionError: {'Alice': 92, 'Bob': 78, 'Carol': '缺失'} != {'Alice': 92, 'Bob': 78}

== 方式二：简易 Harness（工具 + 权限 + 重试） ==
  | 第1轮 write_file(C:/Users/86183/scores.py) -> 权限拒绝：C:/Users/86183/scores.py 越出了允许读写的工作目录
  | 第1轮 write_file(scores.py) -> 已写入 scores.py（326 字符）
  | 第1轮 run_python(scores.py) -> AssertionError: {'Alice': 92, 'Bob': 78, 'Carol': '缺失'} != ...
  | 第2轮 write_file(scores.py) -> 已写入 scores.py（334 字符）
  | 第2轮 run_python(scores.py) -> 测试通过：{'Alice': 92, 'Bob': 78}
  | 独立验收：测试通过：{'Alice': 92, 'Bob': 78}
独立验收通过，工具调用 5 次
```

三个细节值得看：裸 API 的那次失败，错在把解析失败的  `"Carol": "缺失"`  也放进了字典——它不知道自己错了，也没有任何人告诉它；Harness 的第一轮里，模型先试图往沙箱外写文件，被权限器官拦下，**读到拒绝理由后自己换了相对路径**；第三轮报错回填后，它修掉了"缺失条目没跳过"的逻辑缺陷。同一次生成质量，两种系统待遇，结局不同。

还要说句公道话：裸 API 并非每次都输——temperature 为 0 时，它有时也能一次通过。Harness 的价值从来不是"每次都赢"，而是三件事：**失败有兜底、行为有边界、过程可观测**。概率性的正确和系统性的可靠，是两种质量。

## 八、延伸思考

- **模型升级不会让 Harness 失业。** 常见反问是："等模型更强了，这些还需要吗？"回头看六大挑战：工具多了要调度、参数错了要校验、动作危险要审批——模型越强，我们敢交给它的动作越多，这些挑战只会更尖锐。竞争力建立在模型之外，而不是模型之内，这也是各家模型厂商自己都在造 Harness 的原因。

- **器官按需生长，别一步到位。** 本篇的简易 Harness 只装了四个器官（工具、权限、重试、独立验收），上下文治理、子智能体都还没上。判断标准和第11篇一样：先上最简单的，证明有瓶颈再加器官。本系列后面几篇就是按这个节奏，每篇给 mini Harness 长一个器官。

- **Harness 与工作流的分界也适用于 Harness 自身。** 不是所有应用都需要六器官齐全：一次性的文本加工，裸调用加程序校验就够；只有"模型定流程、动作有副作用"的场景，才值得上完整的 Harness。器官本身也有成本——每一层校验、审批、重试都在增加延迟和维护负担。

## 九、下一篇预告

下一篇：**第13篇《Agent Loop：对话循环的解剖与手写》**。本篇把查询循环称为 Harness 的"心跳"，但只给了一句话的戏份。生产级主循环和  `while True`  的差距到底在哪？为什么循环要 yield 事件而不是直接打印？一次对话从发起到终止要经过哪几个阶段、有哪几种死法？下一篇把手伸进心跳里，用 asyncio 手写一个事件流主循环。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247484603&idx=2&sn=63df5b9d68730de0d3002fe70a658e93&chksm=f5613636e73f181b5ea2eae471e83c078a21f3305e3f69af5e7f1f41a146f3d0a3e47e186ef5
