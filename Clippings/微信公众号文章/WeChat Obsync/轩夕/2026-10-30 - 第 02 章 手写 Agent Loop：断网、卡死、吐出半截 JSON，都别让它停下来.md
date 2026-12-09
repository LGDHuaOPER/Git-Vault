---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY5MTM1Nzg0Mg%3D%3D&mid=2247484326&idx=1&sn=6cba5caa116e369ed8218381c338935d&chksm=f43b125bc34c9b4de1e929485f9cc5cf05380c11bbe1978a905b799264712c93258eba124424"
title: "第 02 章 手写 Agent Loop：断网、卡死、吐出半截 JSON，都别让它停下来"
account: "轩夕"
published_at: "2026-10-30 19:29:45"
saved_at: "2026-12-08 08:37:12"
sync_id: "art_dc0687f9e97e4b44b6d085bdece6622c"
parse_status: "ok"
---

# 第 02 章 手写 Agent Loop：断网、卡死、吐出半截 JSON，都别让它停下来

第 02 章　手写 Agent Loop：断网、卡死、吐出半截 JSON，都别让它停下来

Agent 开发 · 第 02 章

![](附件资源/第%2002%20章%20手写%20Agent%20Loop：断网、卡死、吐出半截%20JSON，都别让它停下来/img_1.png)

2.1 一次没做异常处理的运行

凌晨两点，巡检 Agent 正在汇总电站告警。跑到第三轮，它要调一个历史数据接口——这时候可能出三种意外：

网络抖动，请求刚发出就抛异常

接口服务器改版卡住，请求永远挂着

模型吐出半截 JSON，参数解析不了

三件事不一样，共同点却一样：循环里没有一行异常处理。异常一路往上抛，进程要么退出、要么停在等待上，现场没留下任何东西，事后也复盘不了。

**对应的处置也只有三种：**调用失败就重试，等待失败就超时，返回的坏数据让模型自己改对。

本章要解决三项工程问题。三项都不是新功能，只是把上一章藏在代码里的假设，写成显式的契约：

模型调用与工具执行必须能在不改动循环的前提下替换实现；

超时与重试必须有确定的时间约束，不能依赖异常处理；

模型返回的坏数据必须被接住，并交回模型修正

三类失败与处置的对应关系见图 2-1。

![](附件资源/第%2002%20章%20手写%20Agent%20Loop：断网、卡死、吐出半截%20JSON，都别让它停下来/img_2.png)

图 2-1　三类失败与对应的处置：分类、处置方式与落点

**还有一条贯穿全程的要求：**每一步留下可重放的记录，任意一步都能重建上下文。

2.2 三个接口：模型、工具、轨迹，灵活替换

**循环（AgentLoop）与外部依赖之间先划三个接口：**ModelClient 管模型调用，ToolRegistry 管工具执行，TraceSink 管运行轨迹。

循环内部的消息处理、结果回填和退出条件不设接口，它们不随部署环境变化。

**三个接口都可替换：**只要方法签名不变，换掉实现，循环里那几行调用代码一个字都不用改。

接口的划分依据是替换频率，不是功能归属。ModelClient 后面的模型服务商、ToolRegistry 后面的工具来源、TraceSink 后面的轨迹出口，这三处外部依赖会随部署环境变化，其余部分不会。

三类处置——重试、超时、坏返回——都落在调用这些接口的地方，不在接口内部。

**重试：**套在模型调用和工具执行外面。故障出在调用往返的边界上——接口只管把一次调用做完，要不要再来一次，由外面的策略决定。

**超时：**也套在这两处外面，另外给整次运行一条总预算。卡住时不会抛异常，只能靠事先定好的上限中止。

**坏返回：**落在工具执行与结果回填之间。入参不合协议，就转成一次失败的工具执行，错误信息跟着结果贴回消息，由模型下一轮改参数。

三类处置都写在接口外面，换实现时不用重写一遍，这正是把边界划成接口的目的。

**这里用到标准库的 typing.Protocol：**协议类不用被继承，方法签名对得上就算实现。加上 runtime_checkable，运行时的 isinstance 也能判，但它只检查方法在不在，不校验签名——别把它当类型检查器。

所以三个接口只声明循环真正用到的方法，每个不超过两个，实现合不合规，逐条就能核对。

代码 2-1　三个接口的协议声明（ports.py）

```
class ModelClient(Protocol):
"""模型接入层。循环只认这个协议，不认具体服务商。"""

    async def complete(self, request: ModelRequest) -> ModelResponse: ...

class ToolRegistry(Protocol):
"""工具注册表。循环只认「有一批工具」和「按名字调一个」两件事。"""

def specs(self) -> list[ToolSpec]: ...

    async def call(self, name: str, arguments: dict[str, Any]) -> ToolResult: ...

class TraceSink(Protocol):
"""轨迹出口。每一步都往这里写一条事件。"""

def emit(self, event: TraceEvent) -> None: ...

def close(self) -> None: ...
```

本章的 ModelClient 和 TraceSink 是真正的 Protocol，ToolRegistry 是具体类，但它对循环暴露的也只有上面两个方法，换个实现只要签名不变就行。

**好处是替换成本低：**换实现不必碰循环，也不必实现循环没声明的方法。

### 三个接口各自负责一件事，见图 2-2：

**ModelClient 负责一次模型调用：**接收请求，返回回复；服务商、路由、降级都在实现里，循环不感知

**ToolRegistry 负责工具的两端：**给出工具清单，按名字执行一次调用

**TraceSink 负责事件出口：**每一步一条事件，出口可以是本地文件，也可以是观测后端

循环因此只依赖这三个签名，骨架里没有服务商、没有工具实现、也没有存储格式。

![](附件资源/第%2002%20章%20手写%20Agent%20Loop：断网、卡死、吐出半截%20JSON，都别让它停下来/img_3.png)

图 2-2　三个接口、必需方法与可替换的实现

代码 2-2　循环骨架（loop.py）

```
class AgentLoop:
def __init__(self, *, model, tools, trace, retry=None, budget=None, max_steps=8):
self.model = model
self.tools = tools
self.trace = trace
self.retry = retry or RetryPolicy()
self.budget = budget or TimeoutBudget()
self.max_steps = max_steps

    async def run(self, messages):
self.budget.reset()
        msgs = [dict(m) for m in messages]
for step in range(self.max_steps):
            response = await self._call_model(self._build_request(msgs), step)
            msgs.append(_assistant_message(response))
ifnot response.tool_calls:
return LoopResult(text=response.text, messages=msgs, steps=step + 1)
            results = await self._execute_tools(response.tool_calls, step)
for call in response.tool_calls:
                msgs.append(_tool_message(call, results[call.id]))
return LoopResult(text=None, messages=msgs, steps=self.max_steps)
```

### 这段代码有三处需要说明：

参数与返回值都是消息列表，循环不持有对话状态

退出条件只有两条，「模型不再要求调工具」和「达到最大步数」，更复杂的失败模式分类本章不展开

**回填用 results[call.id] 而不是 results[i]：**完成顺序与调用顺序无关，下标对不上原调用

2.3 工具注册：注册时定契约，执行时校参数，返回统一形状

ToolRegistry 只剩两个方法了，但契约从哪来、谁来校验还没说。答案一句话：契约由函数签名生成，校验用同一个模型。

契约和实现混在一起，改一次函数就可能顺手改坏契约；契约一坏，模型开始调错工具，报错里还看不出来。所以注册时把契约单独抽出来。

### 分四步：

定义统一的结果形状

读函数的类型标注生成校验模型

把校验模型导成 JSON Schema 作为契约

模型传回参数时用同一个模型校验，不通过就带着错误信息转成一次失败的工具执行

![](附件资源/第%2002%20章%20手写%20Agent%20Loop：断网、卡死、吐出半截%20JSON，都别让它停下来/img_4.png)

图 2-3　注册时生成契约，调用时用同一份契约校验

代码 2-3　统一的结果与契约对象（types.py）

```
@dataclass(frozen=True)
class ToolResult:
"""工具执行结果的统一形状，模型侧只看得到这三个字段。"""

    ok: bool
    data: Any = None
    error: str | None = None

@dataclass
class ToolSpec:
"""交给模型的工具契约。"""

    name: str
    description: str
    parameters: dict[str, Any]
```

ToolResult 这个三字段结构是整个设计的枢纽，它让「把结果贴回给模型」变成不需要判断的机械动作：失败贴 error，成功贴 data。

代码 2-4　注册装饰器（registry.py）

```
class ToolRegistry:
def __init__(self) -> None:
self._entries: dict[str, _Entry] = {}

def tool(self, fn=None, *, name: str | None = None, description: str | None = None):
"""注册一个工具。可写成 @registry.tool 或 @registry.tool(name=...)。"""

def wrap(func: Callable) -> Callable:
            args_model = _build_args_model(func)
            spec = ToolSpec(
                name=name or func.__name__,
                description=description or (inspect.getdoc(func) or"").strip(),
                parameters=_inline_refs(args_model.model_json_schema()),
            )
self._entries[spec.name] = _Entry(spec=spec, fn=func, args_model=args_model)
return func

if fn isNone:
return wrap
return wrap(fn)
```

注册用装饰器，参数校验用 Pydantic：装饰器读函数的类型标注，用 Pydantic 生成校验模型，再导成 JSON Schema。

两件事共用同一份定义，契约和校验不会对不上。手写 schema 的麻烦就在这儿：它和函数签名没有强制关联，改了函数忘了改 schema，错误要到线上才暴露。

代码 2-5　注册一个工具

```
registry = ToolRegistry()

@registry.tool
def get_weather(city: str, days: int = 1) -> dict:
"""查询某地未来若干天的天气。"""
    table = {"北京": [18, 21, 19], "上海": [22, 24, 23]}
return {"city": city, "days": days, "forecast": table.get(city, [20])[:days]}
```

函数签名 city: str, days: int = 1，生成的 schema 就是两个属性、其中一个必填。函数文档字符串会变成工具描述，写描述的活顺手在函数上完成，代价是描述风格受限于函数顶部那几行。

### 装饰器内部建模型的那一步是这样的：

代码 2-6　从函数签名生成校验模型

```
def _build_args_model(fn: Callable) -> type[BaseModel]:
    sig = inspect.signature(fn)
    fields: dict[str, Any] = {}
for name, param in sig.parameters.items():
if param.annotation is inspect.Parameter.empty:
raise TypeError(f"工具 {fn.__name__} 的参数 {name} 缺少类型标注")
        default = ... if param.default is inspect.Parameter.empty else param.default
        fields[name] = (param.annotation, default)
return create_model(f"{fn.__name__}Args", __config__=ConfigDict(extra="forbid", strict=True), **fields)
```

### 这里用到两个框架功能：

inspect.signature 取函数的参数表和注解，是标准库做反射的常规入口

Pydantic 的 create_model 在运行时拼出一个模型类，字段来自传进去的字典，类继承自 BaseModel

拼出来的模型类可以直接调 model_json_schema() 导出 schema、调 model_validate() 做校验，失败抛 ValidationError。

### 有四处是踩过才知道要这么写的：

禁止额外字段。模型经常多传参数，这往往说明它对工具的理解已经偏了，悄悄丢掉会掩盖问题，直接报错才能让它自己改。

设严格模式。Pydantic 默认会把「3」这样的字符串转成整数，而模型传字符串通常是因为误判了字段类型，转换会把误判洗成正确数据、把问题藏起来；严格模式下类型对不上直接报错，模型能看见自己错在哪。

摊平 $defs。Pydantic 生成的 schema 里嵌套类型写成一串 $defs 引用，而模型的入参校验器读的是一份独立文件，它不认识我们的 $defs 编号。

缺类型标注就报错。类型标注是 schema 的唯一来源，缺了它就没有契约，与其等运行时才发现模型传了字符串进来，不如在注册时就拦下。

2.4 tools 声明与 tool_choice：把工具清单交给模型

单个工具的契约有了。一次请求还要把全部契约连同消息一起交给模型，并说清这一轮允许它怎么选工具——这两件事，就是请求里的 tools 和 tool_choice。

代码 2-7　请求对象（带 timeout 字段）

```
@dataclass
class ModelRequest:
    messages: list[dict[str, Any]]
    tools: list[ToolSpec]
    tool_choice: Any = None
    stream: bool = False
    timeout: float | None = None
```

### tool_choice 有四种取值：

auto 是默认，让模型自己判断要不要调工具

none 明确禁止调工具，模型只能说话

required 表示这一轮必须调工具，适合已确定要走某条路径的流程

直接指定一个函数名，逼模型调它

选哪一种，取决于这一轮你想让模型有多大的自由度，以及这一轮失败时打算怎么兜底。

工具清单每轮都要带，模型据此决定调什么、不调什么。清单的顺序和描述写得清楚不清楚，会直接影响调用选择率。

tools 与 tool_choice 在协议里都有标准写法。Model Context Protocol（MCP）是让 AI 应用连外部系统的开放标准，可以理解成 AI 应用的通用接口。

工具通过 tools/list 列出、tools/call 调用（R1）。

2025-11-25 那一版修订里，MCP 把 tools 和 toolChoice 带进了采样过程，同时把 JSON Schema 2020-12 定为 schema 的默认方言（R2）。

本章手写的「声明工具 + 指定选择方式」和协议里的形状是同一套思路，只是还没接上协议。

2.5 并行调用：按调用 id 回填，不按返回顺序

清单和选择方式定下来，一轮里就可能出现多个调用。结果贴回消息列表时，必须按调用编号认领，不能按完成顺序认领。

模型一轮里返回两个工具调用，一个查北京天气，一个查上海天气。北京那个接口要 0.30 秒，上海只要 0.05 秒。

两个并发跑，上海先完成，北京后完成，而模型给出的调用顺序是北京在前。按完成顺序认领，上海的温度会贴到北京的调用上。

### 分三步：

收集这一轮的全部调用，检查调用 id 有没有重复

用 asyncio.gather 并发执行

按调用 id 把结果建成索引，贴回消息时用 id 取结果，而不是用下标

![](附件资源/第%2002%20章%20手写%20Agent%20Loop：断网、卡死、吐出半截%20JSON，都别让它停下来/img_5.png)

图 2-4　两个工具并发执行，结果按调用 id 认领

代码 2-8　并发执行与按 id 回填

```
async def _execute_tools(self, calls: tuple[ToolCall, ...], step: int) -> dict[str, ToolResult]:
    seen: set[str] = set()
for call in calls:
if call.id in seen:
raise DirtyResponse(f"模型返回了重复的工具调用 id：{call.id}")
        seen.add(call.id)

    results = await asyncio.gather(*(self._run_tool(call, step) for call in calls))
# 并行执行时完成顺序和调用顺序无关，只有 id 能把结果对回原调用。
    by_id: dict[str, ToolResult] = {}
for call, result in zip(calls, results):
        by_id[call.id] = result
return by_id
```

asyncio.gather 本身是保序的，它返回的列表和传入的列表一一对应，所以严格说上面用 zip(calls, results) 也不会错。

**依赖 gather 的保序是一种隐式约定：**换一种并发原语，或者中间有人改成先收集完成结果再排序，这个约定就断了。

用调用 id 建索引，是唯一不依赖任何实现细节的做法，代价只有几行。

重复的调用 id 要当成脏返回处理，直接抛 DirtyResponse——本章用这个异常表示「模型返回的内容本身不合协议」这一类错误。

**理由是调用 id 是回填的唯一定位符：**两个调用共用一个 id 之后，「这个结果属于哪次调用」就没有答案，继续跑只会产出错数据，所以撞上就立刻停下来。

2.6 超时预算：给一次运行划一条时间线

结果和调用能配对了，等待本身还没有上限。接口一卡住，循环就停在 await 上不回来——这里要给等待划一条线。

**卡住不会自己暴露出来：**await 一个永远不返回的协程，程序只是永远等下去，不抛异常、不打日志，上游早就超时了这边还在跑。

**要防的正是这种不抛异常的情况：**超时不能只挂在异常处理里，得在调用之前就定下来。

**超时分两层：**单次上限管「这一次调用最多等多久」，全局预算管「整次运行最多花多久」，两个都要有。

### 单次上限和全局预算缺一不可：

**只有单次上限：**模型每轮 20 秒、工具每轮 10 秒，每一次都不超时，可三转下来就是 90 秒，用户早走了

**只有全局预算：**模型那一轮慢一点就把 30 秒预算吃掉，后面一个工具都跑不了

单次上限给的是「某一步别太慢」，全局预算给的是「整体别拖太久」，两者取小的，才是本次真正能用的时间。

### 分三步：

run 开始时重置预算的起点计时

每次调用前算出这次能用多少时间，取单次上限和剩余预算的较小值

再把这个值交给 asyncio.wait_for

![](附件资源/第%2002%20章%20手写%20Agent%20Loop：断网、卡死、吐出半截%20JSON，都别让它停下来/img_6.png)

图 2-5　单次上限与全局预算：一次运行怎么花完 30 秒

代码 2-9　时间预算（budget.py）

```
class TimeoutBudget:
"""一次 run 的时间预算。

    总预算管住整条链路，单次调用再各自设上限：模型不超过 model_timeout，
    工具不超过 tool_timeout。真正生效的是两者取小。
"""

def __init__(self, total: float = 30.0, model: float = 20.0, tool: float = 10.0) -> None:
self.total = total
self.model_timeout = model
self.tool_timeout = tool
self._start = time.monotonic()

def reset(self) -> None:
self._start = time.monotonic()

def elapsed(self) -> float:
returntime.monotonic() - self._start

def remaining(self) -> float:
return max(0.0, self.total - self.elapsed())

def slice(self, want: float) -> float:
"""本次调用可用的时间：单次上限与剩余预算取小的那个。"""
return max(0.0, min(want, self.remaining()))
```

asyncio.wait_for 的原理是把协程包成一个任务并给它时限，时限到了就取消这个任务、抛出 TimeoutError。

**要注意取消是协作式的：**信号送到协程，协程得走到下一个 await 点才响应。里面有阻塞调用不响应取消，外层超时就不会立刻生效。

工具内部的网络调用要自己设超时，不能指望外层的 wait_for 替它收尾。

**计时用 time.monotonic() 而不是 time.time()：**单调时钟不受系统时间调整影响，测时间差用它才准。time.time() 是墙上时钟，中间隔了校时就会算错。

**工具这一层还要看并发：**五个工具各 10 秒是并行的，墙上的时间是 10 秒而不是 50 秒。

改成串行，五个工具就是 50 秒，早压过 30 秒那条线；这时全局预算替你裁，后一个只拿得到剩下的零头。

预算要跟着调用往下传。ModelRequest 里有一个 timeout 字段，不是给本地 asyncio.wait_for 用的，而是给接入层用的。

接入层拿到这个值，可以在发起 HTTP 请求时设成请求超时，让超时发生在服务端，而不是客户端只在本地放弃等待。少了这一层，服务端的连接还挂着。

单次超时和预算耗尽是两件事。单次超时是「这一步太慢了」，转成 ToolResult(ok=False) 反馈给模型，模型可以决定换个做法；预算耗尽是「这次运行没时间了」，直接结束。

2.7 重试：分清「再试一次有用」和「再试一次没用」

时间有了上限，失败之后要不要立刻重来还没定。答案取决于失败的类型。

也不是所有失败都适合重试。参数写错、工具名拼错、鉴权过期，重试多少次都是同一个错：预算少一截，失败还晚一点才暴露。

### 接入层把异常分成三类：

TransientError 是临时故障，可以重试：连接被重置、服务端返回 502、限流

PermanentError 是确定性的失败，重试没有意义：参数不合法、鉴权失败、工具不存在

DirtyResponse 是模型返回的内容本身不合协议，不是网络问题，重试也不会让模型下一次就吐对的参数

重试的动作是退避加抖动，算式两行就写完：等待 = min(上限, 基数 × 2 的 n-1 次方)，再乘一个 0.7 到 1 之间的随机系数。

base_delay 是首轮重试前等的时间，基数翻倍，撞上 max_delay 就停在这个值。

**抖动那一项不是装饰：**十个实例在同一秒遇到同一个网关抖动，没有抖动时它们的退避时间完全相同，会在同一刻一起重试，打出第二个尖峰，再抖一次。

乘一个随机的收缩系数，同一批重试就摊开了。

上限设成 30 秒，和全局预算对齐：基数 0.5 秒时，序列是 0.5、1、2、4、8、16、32 秒，第 7 次被上限截断。本章默认 max_attempts=3，实际只用到前两档，一条重试链最多吃掉 1.5 秒；30 秒这条线，是给愿意多试几次的调用留的余量。

图里实心点是理论等待，竖条是抖动后的实际区间，浅底那两档就是本章真会走到的范围。

![](附件资源/第%2002%20章%20手写%20Agent%20Loop：断网、卡死、吐出半截%20JSON，都别让它停下来/img_7.png)

图 2-6　带抖动的指数退避与 30 秒上限

代码 2-10　重试策略（retry.py）

```
@dataclass
class RetryPolicy:
    max_attempts: int = 3
    base_delay: float = 0.5
    max_delay: float = 30.0
    jitter: float = 0.3
    rng: random.Random = field(default_factory=random.Random)

def raw_delay(self, attempt: int) -> float:
return min(self.max_delay, self.base_delay * (2 ** (attempt - 1)))

def delay(self, attempt: int) -> float:
        raw = self.raw_delay(attempt)
return raw * (1 - self.jitter * self.rng.random())
```

重试耗尽之后往哪走，取决于失败的是谁。模型调用重试三次还失败，这次运行没有模型可用，异常直接抛出去。

**工具调用失败不一样：**模型可以换个参数、缩小范围，或者干脆不用这个工具。所以工具失败被转成 ToolResult(ok=False)，错误文本作为工具结果贴回对话，让模型自己决定下一步。

DirtyResponse 不属于网络问题，重试不会改变模型下一次是否吐出合规参数。它的处置另有一条路径。

![](附件资源/第%2002%20章%20手写%20Agent%20Loop：断网、卡死、吐出半截%20JSON，都别让它停下来/img_8.png)

图 2-7　重试只对一类失败有用：三类异常的三条去路

2.8 脏返回：让模型有机会自己改对

重试处理的是外部故障；模型自己产出的坏参数是另一类问题。

**模型给的入参要经过三步才成为可执行的调用：**拿到一段 JSON 文本，解析成字典，按字典校验工具签名。

三步都可能出坏数据。

多数情况下坏在 JSON 本身不合法。流式输出被截断（模型边生成边返回，中途断开），或者模型在 JSON 里夹了一句解释，都会让解析这一步失败。这类错误的原文长这样：

输出 2-1　参数不是合法 JSON 时，模型看到的就是这一行

```
参数不是合法 JSON：Expecting property name enclosed in double quotes（第 1 行第 15 列）
```

另一种是 JSON 合法，但内容不符合工具的签名。模型给 days 传了字符串「3」，而工具声明的是整数。这类错误的原文由 Pydantic 给出：

输出 2-2　字段类型不对时，Pydantic 给出的错误

```
参数校验失败：days: Input should be a valid integer, unable to parse string as an integer
```

**第三种是协议层面的问题：**两个工具调用用了同一个 id。这不属于参数不对，处理方式是直接抛 DirtyResponse。

前两种为什么不抛异常？因为模型是能改对的。参数是它自己填的，看到「days 应该是整数」之后，下一轮很可能就填对了。

**MCP 规范在 2025-11-25 那次修订里把这件事写成了明确要求：**入参校验错误应作为工具执行错误返回，而不是协议错误，好让模型能自我纠正（R2）。

「工具执行错误」和「协议错误」的区别在于谁负责收拾。协议错误意味着这次请求本身不成立，服务端拒绝处理，回给模型一句「你的请求不合法」，模型并不知道该改什么。

工具执行错误意味着请求成立、工具也执行了，只是输入的值不合法，错误信息里带着字段名和期望类型，模型照着就能改。

### 所以错误文本不能只写「参数错误」，至少要说清三件事：

哪个字段有问题

期望什么类型

实际收到什么

Pydantic 的校验错误信息本身就带这三样，直接透传给模型比自己重新组织一遍更可靠。

这两个错误最终都变成 ToolResult(ok=False)，error 字段装上面的文本，data 为空。循环把它当作工具输出贴回对话，模型看到自己填错的地方被指出来，就有机会在下一轮改对。

2.9 轨迹与重放：运行全程留痕，中断后从任意一步继续

前面几节盯的都是运行不中断；真断了，能查到什么？一次运行留下三类事实，对应三类轨迹事件：

model_request 记发给模型的完整请求，包括当时那条消息列表

model_response 记模型返回的文本和工具调用

tool_result 记每个工具的成败和返回值

其中 model_request 是重放的关键。

重放的本质是「把当时的上下文原样重建出来」，所以必须记下当时的完整消息列表，而不是最后一句话。少了它，重放出来的运行和原来的运行就不是同一件事了。

### 分三步：

给每条事件编号、记下时间戳和步号，写进轨迹出口

事件写成一行 JSON 追加到文件，写完一行立刻 flush

重放时从轨迹里找出目标那一步的 model_request，取出里面的消息列表当作起点

![](附件资源/第%2002%20章%20手写%20Agent%20Loop：断网、卡死、吐出半截%20JSON，都别让它停下来/img_9.png)

图 2-8　一次运行的轨迹写入与从任意一步重放

代码 2-11　轨迹事件与 JSONL 出口（trace.py）

```
@dataclass
class TraceEvent:
    seq: int
    ts: float
    step: int
    kind: str
    payload: dict[str, Any] = field(default_factory=dict)

class JsonlTraceSink:
"""按行追加写 JSONL，写完一行立刻 flush，中断也不丢行。"""

def __init__(self, path: str | Path) -> None:
self.path = Path(path)
self.path.parent.mkdir(parents=True, exist_ok=True)
self._handle = self.path.open("a", encoding="utf-8")
self._seq = 0

def emit(self, event: TraceEvent) -> None:
self._seq += 1
        event.seq = self._seq
self._handle.write(json.dumps(event.to_dict(), ensure_ascii=False) + "\n")
self._handle.flush()
```

格式选 JSONL 而不是 SQLite 或一个整体 JSON 文件，理由是追加写的可靠性：

JSONL 每行自带边界，写到第 7 行崩了，前 6 行是完整的

写一个 JSON 文件，崩在中途会留下一个残缺的、解析不了的整个文件

**逐行 flush 是同一个考虑：**事件落盘早于后续动作，崩溃时不会丢已经发生的事。

重放的做法是找到目标那一步的 model_request，把它里面的消息列表取出来当作起点：

代码 2-12　从任意一步取回起点（trace.py）

```
def messages_at_step(events: list, step: int) -> list[dict[str, Any]]:
"""从轨迹里取出第 step 步发起模型调用时的完整消息列表。"""
for event in reversed(events):
if event.kind == "model_request"and event.step == step:
return [dict(m) for m in event.payload["request"]["messages"]]
raise KeyError(f"轨迹里没有第 {step} 步的 model_request")
```

**「从任意一步重放」有个隐含前提：**重放的结果要和原来一致，这不是自动成立的。模型本身有随机性时，重放出来的下一句话可能就不一样了。

**本章的实验用脚本化的假模型消除了这个变量：**同一份轨迹、同一个起点，跑出来的消息列表和最终文本要完全一样。

**流式返回还有一件额外的事：**工具调用不是一次性给全，而是分片给。

文本按增量给

工具调用参数是一段一段的 JSON 片段

id 和名字只在头一个片段里出现

### 流式路径上因此需要一层聚合，规则三条：

文本片段直接拼

工具调用片段按 index 归位，不能按到达顺序

参数片段先拼完再解析 JSON，半截 JSON 解析不了

这三条都写在本章代码里，stream.py 是完整版本。

2.10 六组故障注入实验

前面各节的机制都是推出来的，成不成立要用实验说话。六组故障注入，每组只注入一种，记录实际发生了什么。

表 2-1　故障注入实验结果

| 实验 | 注入的故障 | 实际观测 | 判定 |
| --- | --- | --- | --- |
| 断网重试 | 模型调用前两次抛 TransientError | 模型共被调用 5 次，中间 2 次重试，分别等待 0.044 s 与 0.077 s，最终拿到完整答案 | 通过 |
| 工具超时 | 工具挂起不返回，单次预算 0.2 s | 工具超时按瞬时故障重试一次，整组实验约 0.45 s 跑完，工具结果 ok=False，错误为「工具 slow_echo 超时，本次预算 0.2s」，循环继续走到下一轮 | 通过 |
| 脏返回 | 参数是非法 JSON；参数类型不对 | 两次都被转成 ToolResult(ok=False) 并回喂模型，模型下一轮给出正确参数并跑完 | 通过 |
| 重复调用 id | 两个调用共用一个 id | 抛 DirtyResponse: 模型返回了重复的工具调用 id：same_id | 通过 |
| 并行回填 | 两个工具分别耗时 0.30 s 与 0.05 s | 按 id 映射，北京对北京、上海对上海；若按完成顺序配对，上海的结果会被贴到北京那条调用上 | 通过 |
| 任意步重放 | 在第 0、1、2 步强制中断 | 三处分别恢复出 1、4、6 条消息，重放后的消息列表与最终文本和未中断的运行完全一致 | 通过 |

「并行回填」这一行值得多说一句。两个工具，一个模拟查北京天气等 0.30 秒，一个模拟查上海等 0.05 秒。

按调用 id 映射，call_1 对北京、call_2 对上海；按完成顺序配对，上海先回来就会被当成 call_1 的结果贴回去，模型收到「call_1（北京）的结果是上海 22/24℃」。

两边的数据都是真的，格式也对，错的是配对关系。这种错误在日志里看不出来，因为每一行单独看都没问题。

**「任意步重放」那一行更值得展开：**完整运行 7 条消息、9 行轨迹，第 0、1、2 步中断分别恢复出 1、4、6 条消息。

三个断点恢复出的消息列表，与不中断时同一时刻的消息列表逐条相等，最终文本也相等。

实验脚本不连网络，也不需要模型密钥：模型侧用一个脚本化的假实现，按预设剧本返回响应，并能按剧本抛异常、挂起，或在指定次数后崩溃。

**这样做是为了让结果可重复：**退避策略的随机数用固定种子，同一份剧本跑一百次，等待间隔都是 0.044 s 和 0.077 s。

实验里的退避基数压到 0.05 s，缩短的是每次运行的等待时间。基数改变，倍增形状不变。

2.11 工程权衡：装饰器，还是显式容器

到这里，一条链路已经完整：调用、回填、超时、重试、脏返回、轨迹都有了处置。剩下的问题是注册方式本身——工具一多，它就变成约束。

**装饰器那套写法有个前提：**工具的权限、审计、依赖注入都不复杂，或者干脆不需要。

### 写业务时通常不是这样。工具要同时满足三件事：

**按角色分：**谁能查全量电站数据，谁只能查自己那几个站

**要审计：**谁在什么时候调了哪个工具、参数是什么

**要注入依赖：**连数据库、连消息队列的方式不该由每个工具自己想办法

这三件事都要在「工具被调用的那一刻」做点什么。装饰器把注册信息藏在函数定义里，挂了装饰器就多了一份注册表里的元数据。加策略只有两条路：

改装饰器实现，让所有工具走同一套钩子

改每个工具的写法

前者意味着装饰器不再只是「声明工具」，而变成策略执行点，藏得深，半年后没人说得清一个工具被谁拦过。

后者意味着每个工具都要自己记得写钩子，漏一个就少一道管控。

显式容器把「工具是什么」和「工具怎么被调用」分开。工具是一个显式对象，带名字、描述、入参 schema、权限标签；容器负责在调用前后插入校验、审计、注入、超时。

**我的建议是把分界线划在工具数量上：**五十个以内用装饰器，超过就换显式容器。

**理由不是数字本身：**五十个工具通常对应一两种业务场景，权限模型还没复杂到需要分层。

等工具涨到一两百、跨四五个业务域，权限和审计的组合才会逼你换结构。

**中间还有一条路：**保留装饰器，注册表支持分层，按命名空间分组，策略挂在分组上而不是单个工具上。

这样工具数量涨了也不必立刻重写，代价是从一开始就要想清楚分组。

这三种写法本章只实现了装饰器。选哪种是工程决策，本章不定这件事。

2.12 小结

**本章开头的工程问题到这里有了完整答案：**三处接口可替换、重试与超时有确定的时间约束、坏参数能交回模型自纠、任意一步的运行都能重放。

### 五件可检验的事都过了实验：

模型调用能换

工具执行能换

运行时间有预算

坏参数有地方接住，并且能被模型自己改对

被打断之后能从任意一步接着跑

代码、测试、实验脚本都在配套仓库里（Agent 开发实战 第 02 章 配套代码仓.zip）。

### 本章涉及的协议与框架版本

MCP 规范 2026-07-28 修订（变更日志引的是 2025-11-25 那一版）· Python 3.10 · Pydantic 2.12

### 本章用到的框架与延伸阅读

### 三个接口的价值不限于本章，而在它们留出的位置，可以替换的有三处：

**模型接入层可以换成带路由和降级的实现：**按可用性挑服务商，按错误类型决定是否切换。

轨迹出口可以换成能导出为 OpenTelemetry 观测点的实现，让一次运行的每一步进入既有的观测体系。

工具来源可以换成 MCP Server，把本地函数换成远端工具。

这三处替换都不需要改动循环，因为循环只认方法签名。

工具的契约还可以往前推一步。工具清单怎么写、描述怎么组织，会直接影响模型的调用选择率，这是一件需要单独展开的工程话题：描述要写清适用条件与返回形状，清单要控制规模、避免命名冲突。

**本章只用三层：**Python 标准库、asyncio、Pydantic v2。第三方依赖两个，Pydantic v2 只出现在工具注册表里，pytest 只用于测试。

| 框架 | 用到的功能 | 用在哪些地方 |
| --- | --- | --- |
| Pydantic v2 | create_model 动态建参数模型、model_json_schema 生成 JSON Schema、model_validate 校验、ValidationError 捕获、ConfigDict 配置 | 工具注册与参数校验 |
| asyncio | gather 并发执行、wait_for 单步超时、sleep 退避等待 | 并发执行、超时与退避 |
| typing.Protocol | 结构化子类型，配合 runtime_checkable 做运行时检查 | 三个接口的声明 |
| dataclasses | 结果对象与请求对象的定义 | 请求、结果与事件对象 |
| inspect | 取函数签名与参数注解 | 读取函数签名 |
| json、pathlib、random | JSONL 写盘、路径处理、退避抖动 | 轨迹写盘与退避抖动 |

本章交付的是代码，不是框架选型。循环正文约三百行 Python，实验全部离线跑，不需要网络，也不需要任何模型服务商的密钥。

### 延伸阅读

R1　MCP 规范首页　modelcontextprotocol.io

R14　OpenTelemetry GenAI 语义约定　opentelemetry.io

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY5MTM1Nzg0Mg%3D%3D&mid=2247484326&idx=1&sn=6cba5caa116e369ed8218381c338935d&chksm=f43b125bc34c9b4de1e929485f9cc5cf05380c11bbe1978a905b799264712c93258eba124424
