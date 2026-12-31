---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY4MzQ2NzYzMw%3D%3D&mid=2247483992&idx=1&sn=63578e2952c011bd0b954ee8536e8c49&chksm=f3b3f446c4c47d501ba6555ee86fce80c6763c1b26c112f22bd9accf18aa8a447f91f4dffa33"
title: "第21讲 工具调用深入（Function Calling）：插件=智能体的“外设“"
account: "PASM认知引擎"
published_at: "2026-11-24 16:54:55"
saved_at: "2026-12-30 12:33:10"
sync_id: "art_9bc7e6799c6b44b5b7d0d89116db8708"
parse_status: "ok"
---

# 第21讲 工具调用深入（Function Calling）：插件=智能体的“外设“

> 定位：本专栏主线（认知 → 平台 → 协同 → 工程化 → 商业化）已在第 17 讲闭合，第 20 讲起进入「能力深化」。本讲深入智能体能力层的"外设"——工具调用（Function Calling）：模型怎么决定调哪个工具、怎么把参数填对、填错了怎么办、多个工具怎么并发、不同底座模型能力差异几何。呼应关系：第 06–07 讲把能力层拆成"感知-规划-记忆-工具-行动"，并点明**插件 = 智能体的"外设"**；第 14 讲解决了"工具怎么安全跑"（沙箱隔离/超时/最小权限），本讲解决"工具怎么被正确调用"；第 12 讲 LangChain  `bind_tools`  是封装层，本讲扒开封装看清协议本身；第 20 讲系统提示词工程与本讲的工具描述（description）是同一套"给模型写清楚说明"的功夫。

## 一、引子·为什么：模型不会真去调 API，它只"举手说我要调"

先讲一个真实翻车场景，你大概率也遇到过。

用户问智能体："**深圳明天天气怎么样？顺便帮我订个明早 8 点的提醒：出门带伞。**"

一个合格的智能体应该做两件事：① 查深圳明天天气；② 在日历里加一条提醒。两者互不依赖，理论上可以**同时**做。但很多初版实现会这样跑：模型吐出一段自然语言，开发者的正则去扒"天气"和"提醒"关键词，硬写 if-else 调接口。一旦用户换个说法（"明儿深圳下雨不？给我卡个 8 点闹钟"），正则失效，工具再也调不动。

问题出在哪？**模型根本没有"结构化调用工具"的能力通道，只是被当成了文本生成器。** 这一讲要解决的，正是把"模型想调工具"这件事，变成一条**可解析、可校验、可并发、可兜底**的协议级链路。

为什么这件事值得单独开一篇深入？因为生产环境里，工具调用是智能体"手和脚"的关节——关节不稳，跑得越快的智能体摔得越狠。具体有四类典型痛点：

- 选错工具： 描述写得含糊，模型把"查天气"误选成"查股价"，返回的结果牛头不对马嘴。
- 参数填错/填非法： 模型吐出的 JSON 漏字段、类型错、甚至不是合法 JSON，解析直接崩。
- 并发失控： 明明两个工具互不依赖，却被迫串行，延迟翻倍；或者反过来，本该串行的两步被并发打乱顺序。
- 底座差异： 同一个工具定义，换一个模型，调用成功率天差地别——这是很多"本地能跑、上线就废"的根因。

廖显东在《从 0 到 1搭建 AI 智能体》里把工具比作"智能体的手"，在《手把手教你搭建自己的 AI 智能体》里进一步强调"工具不是装饰，是智能体与世界交互的唯一通道"。这两句话放在这里正合适：本讲就是把"手"的肌肉、神经、反射弧一层层拆给你看。

## 二、原理·深入：工具调用的协议本质与四大硬核点

### 2.1 工具调用不是"模型执行"，是"模型决策 + 宿主执行"

必须钉死一个认知：**大模型本身不会、也不能直接调用你的函数**。它做的是——在合适的时机，输出一段"我要调用函数 X，参数是 {…}"的结构化声明。真正执行函数的是你写的宿主程序（host），执行完把结果回填，模型再基于结果继续生成。

在 OpenAI 兼容协议（DeepSeek、Qwen、GLM 等都兼容，呼应第 04/12 讲用的 DeepSeek 端点）里，这条链路是：

```javascript
你定义 tools[]  →  模型读描述后输出 tool_calls（finish_reason="tool_calls"）
      ↓
宿主解析 tool_calls → 调用真实函数 → 拿到结果
      ↓
结果以 role="tool" 消息回填 messages
      ↓
模型基于"工具结果 + 历史"继续生成最终回答
```

把这一条吃透，后面所有坑都有了解法锚点：**凡是模型吐出来的，都是"意图声明"，不是"已执行事实"**。所以校验、兜底、超时、权限，全都在宿主侧做，别指望模型替你兜底。

### 2.2 底座模型能力差异：不是所有模型都"一样会调工具"

这是生产落地最容易踩的暗坑。工具调用（Function Calling）能力，不同底座差异很大，至少要看五个维度：

| 维度 | 含义 | 差异举例（以公开文档/社区实测为准，非绝对） |
| --- | --- | --- |
| 原生支持 | 是否原生支持 function calling | 主流云端模型基本支持；很多 ** 7B/13B 本地小模型原生不支持 ** ，需靠提示词"骗"出 JSON，极不稳定 |
| 并行调用 | 一次能否发多个 tool_calls | GPT-4o/4.1 系列、DeepSeek-chat、Qwen3 等支持；部分旧模型/小模型仅串行 |
| Strict 模式 | 是否强制参数对齐 JSON Schema | OpenAI 系  `strict:true`  、Claude 顶层  `strict`  、Gemini  `mode:"VALIDATED"`  ，但 ** 各模型支持范围与限制不同，以官方版本文档为准 ** |
| 流式工具调用 | 能否在流式输出中逐步给 tool_calls | 主流云端支持；实现细节不同 |
| 工具数量上限 | 一次能放多少个工具 | 几十到上百不等， ** 工具越多越容易选错 ** （呼应 2.4 注册中心） |

**实战建议**：选型时不要只看"支不支持"，要看"在你用的最差模型上稳不稳"。如果产品要兼容本地小模型，工具调用层必须加 2.3 的兜底与 2.4 的注册中心，否则线上必然漂移。

### 2.3 JSON 不稳的兜底：模型吐非法 JSON 怎么办

模型不是可靠的 JSON 序列化器。常见症状：

- 漏填  `required`  字段；

- 字符串里多了换行/引号导致解析失败；

- 用 ```json 代码块裹住，或尾随多余文字；

- 类型不符（该 number 给了 string）。

三类兜底手段，按成本从低到高：

- 开启 Strict 模式（优先）： OpenAI 系在工具定义的  `function.strict=true`  ，要求 schema 里  `additionalProperties:false`  且所有  `properties`  进  `required`  。模型被约束采样，输出合规率显著提升。 注意 ：Strict 保证的是"格式对"， 不保证"业务对" ——它只能保证  `amount`  是 number，不能判断这个 number 是否超额度、是否有退款权限。身份、授权、额度、审计仍必须由你的服务端做（这点和第 14 讲的沙箱思想一脉相承）。
- Schema 校验 + 重试： 用  `jsonschema`  对参数做  `validate`  ，失败就要求模型"只输出修正后的 JSON 再试一次"。
- JSON 修复兜底： 正则去包裹、截断尾随、提取首个  `{...}`  ，作为最后一道防线（见实战 Code C）。

**关键纪律**：工具执行失败时，**千万不要伪装成成功**。把错误以模型可理解、程序可记录的形式如实回传（如  `{"ok":false,"error":{"code":"ORDER_NOT_FOUND","retryable":false}}` ），模型拿到错误后能解释原因、请用户补信息或换参数重试。伪造成功只会让模型在错误事实上越走越远。

### 2.4 工具注册中心（Tool Registry）：把工具当"资产"管

当工具从两三个涨到几十个，"散落在代码各处的  `@tool`  装饰器"就管不过来了。需要一个**集中注册、自描述、带元数据**的注册中心——这其实也是第 33 讲"智能体能力注册与发现"的雏形。注册中心至少承载：

- 自描述： 每个工具一段精准的  `description`  （给模型读）+ 一份 JSON Schema（给程序校验）；

- 元数据： 超时（timeout）、权限标签（permissions，呼应第 14 讲最小权限）、版本；

- 单一分发： 宿主从注册中心一次性导出 OpenAI 兼容的  `tools[]`  ，也统一从这里  `dispatch`  执行。

描述怎么写才不让模型选错？三条经验：

- 动词开头、说清输入输出：  `"查询指定城市某天的天气，返回温度与降水概率"`  远好于  `"天气相关"`  ；

- 互斥工具描述拉开差异： 两个工具别用相似句式，否则模型随机二选一；

- 把"何时不该用"也写进 description： 如  `"仅当用户明确提供城市与日期时调用，否则先反问"`  。

### 2.5 沙箱隔离/超时/最小权限（对接第 14 讲，更细一层）

第 14 讲讲了工具沙箱的"为什么"，本讲给更落地的三个旋钮：

- 隔离： 不可信工具（如用户提供的代码片段、外部插件）放进临时目录/容器，禁止访问宿主文件系统与其他工具的数据；

- 硬超时： 每个工具调用设  `timeout`  ，超时即判失败并回传  `TIMEOUT`  ，绝不阻塞主链路；

- 最小权限： 用  `permissions`  标签声明"只读外部""只写日历"等，宿主在执行前按标签做准入，工具越权直接拒绝。

这三点与第 14 讲完全一致，区别是：第 14 讲是"工程化全链路"视角的总纲，本讲把"工具执行"这一个点拧到可落地的代码级旋钮。

## 三、实战·可运行：三段真实可跑代码

> 运行环境：Python 3.10+，依赖  `pip install openai jsonschema` 。以下片段均真实可跑（需自备 API Key）；标注"示意"处为简化返回，真实应接对应业务 API。模型端点沿用第 04/12 讲的 DeepSeek OpenAI 兼容端点。

### 3.1 真实可跑：OpenAI 兼容端点上的并行工具调用

```python
import json
from openai import OpenAI
client = OpenAI(
    api_key="YOUR_DEEPSEEK_KEY",          # 替换为你的密钥
    base_url="https://api.deepseek.com/v1",  # DeepSeek OpenAI 兼容端点，呼应第04/12讲
)
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "查询指定城市某天的天气，返回温度与降水。城市与日期必须同时提供。",
            "parameters": {
                "type": "object",
                "additionalProperties": False,
                "properties": {
                    "city": {"type": "string", "description": "城市名，如 深圳"},
                    "date": {"type": "string", "description": "日期，如 2026-10-31"},
                },
                "required": ["city", "date"],
            },
            # "strict": True,  # 若所用端点支持 strict，建议开启（见原理 2.3）；不支持则以 3.3 兜底
        },
    },
    {
        "type": "function",
        "function": {
            "name": "add_reminder",
            "description": "在日历中添加一个提醒。需要提醒内容与时间。",
            "parameters": {
                "type": "object",
                "additionalProperties": False,
                "properties": {
                    "text": {"type": "string"},
                    "when": {"type": "string"},
                },
                "required": ["text", "when"],
            },
        },
    },
]
messages = [
    {"role": "system", "content": "你是一个贴心助手，需要时调用工具。呼应第05讲系统提示词设计。"},
    {"role": "user", "content": "深圳明天天气如何？顺便帮我订个明早 8 点的提醒：出门带伞。"},
]
resp = client.chat.completions.create(
    model="deepseek-chat",
    messages=messages,
    tools=tools,
    tool_choice="auto",          # 模型自主决定是否/调用哪些工具
    parallel_tool_calls=True,    # 天气与提醒互不依赖 → 允许并行
)
msg = resp.choices[0].message
print("模型决定调用：", [c.function.name for c in (msg.tool_calls or [])])
# 宿主执行真实工具，结果以 role=tool 回传（模型不直接执行！）
messages.append(msg)
for call in (msg.tool_calls or []):
    fn = call.function
    if fn.name == "get_weather":
        args = json.loads(fn.arguments)
        result = f"{args['city']} {args['date']} 多云转阵雨，22~28℃"  # 示意：真实应调天气 API
    elif fn.name == "add_reminder":
        args = json.loads(fn.arguments)
        result = f"已添加提醒：{args['text']} @ {args['when']}"
    else:
        result = json.dumps({"ok": False, "error": {"code": "UNKNOWN_TOOL"}})
    messages.append({"role": "tool", "tool_call_id": call.id, "content": result})
final = client.chat.completions.create(model="deepseek-chat", messages=messages)
print(final.choices[0].message.content)
```

要点： `tool_choice`  可选  `"auto"` （默认，模型自决）/ `"none"` （禁用）/ `"required"` （至少调一个）/ `{"type":"function","function":{"name":"x"}}` （强制指定某工具）。强制指定是防止误调用的安全阀——指定后模型忽略其余工具。** `strict`  是否生效取决于端点版本，以官方文档为准；不支持就用 3.3 兜底。**

### 3.2 真实可跑：最小工具注册中心

```python
import json
from dataclasses import dataclass, field
from typing import Callable
import jsonschema
@dataclass
class ToolSpec:
    name: str
    description: str
    parameters: dict
    handler: Callable
    timeout: float = 5.0
    permissions: list[str] = field(default_factory=list)  # 最小权限标签，呼应第14讲
class ToolRegistry:
    def __init__(self):
        self._tools: dict[str, ToolSpec] = {}
    def register(self, spec: ToolSpec):
        assert spec.parameters.get("type") == "object"
        assert spec.parameters.get("additionalProperties") is False, "建议关闭额外属性以收紧 schema"
        self._tools[spec.name] = spec
    def openai_schema(self):
        # 单一分发：宿主从这里导出 tools[]
        return [{"type": "function", "function": {
            "name": t.name, "description": t.description, "parameters": t.parameters
        }} for t in self._tools.values()]
    def dispatch(self, name: str, arguments: str) -> str:
        spec = self._tools.get(name)
        if not spec:
            return json.dumps({"ok": False, "error": {"code": "TOOL_NOT_FOUND"}})
        try:
            args = json.loads(arguments)
            jsonschema.validate(instance=args, schema=spec.parameters)  # 参数校验，见原理 2.3
            return json.dumps({"ok": True, "data": spec.handler(**args)})
        except jsonschema.ValidationError as e:
            return json.dumps({"ok": False, "error": {"code": "BAD_ARGS", "message": e.message}})
        except Exception as e:
            return json.dumps({"ok": False, "error": {"code": "EXEC_FAILED", "message": str(e)}, "retryable": True})
# 用法
reg = ToolRegistry()
reg.register(ToolSpec(
    "get_weather", "查询天气",
    {"type": "object", "additionalProperties": False,
     "properties": {"city": {"type": "string"}}, "required": ["city"]},
    lambda city: f"{city} 多云", permissions=["read:external"]))
print(reg.openai_schema()[0]["function"]["name"])  # get_weather
```

### 3.3 真实可跑：JSON 修复兜底（应对模型吐非法 JSON）

```python
import re, json
def repair_json(raw: str) -> dict:
    """模型偶尔吐出非法 JSON 的最后兜底：去包裹 → 截断尾随 → 提取首个 {...}。"""
    s = raw.strip()
    s = re.sub(r"^```(?:json)?", "", s).strip()
    s = re.sub(r"```$", "", s).strip()
    for close in ("}", "]"):
        idx = s.rfind(close)
        if idx != -1:
            s = s[:idx + 1]
            break
    try:
        return json.loads(s)
    except json.JSONDecodeError:
        m = re.search(r"\{.*\}", s, re.DOTALL)
        if m:
            return json.loads(m.group(0))
        raise
# 解析模型的 tool_calls.arguments 前先 repair，避免一次脏输出拖垮整轮
# args = repair_json(call.function.arguments)
```

### 3.4 真实可跑：工具沙箱执行（隔离 + 硬超时 + 用完即焚）

```python
import json, os, shutil, subprocess, tempfile
def run_in_sandbox(code: str, timeout: float = 5.0) -> str:
    """示意：把不可信工具放进临时隔离目录、硬超时执行。生产建议用容器。"""
    workdir = tempfile.mkdtemp(prefix="tool_sandbox_")
    try:
        path = os.path.join(workdir, "tool.py")
        with open(path, "w", encoding="utf-8") as f:
            f.write(code)
        proc = subprocess.run(
            ["python", path], cwd=workdir,
            capture_output=True, text=True, timeout=timeout,  # 硬超时
        )
        return proc.stdout or proc.stderr
    except subprocess.TimeoutExpired:
        return json.dumps({"ok": False, "error": {"code": "TIMEOUT", "retryable": False}})
    finally:
        shutil.rmtree(workdir, ignore_errors=True)  # 最小权限：用完即焚，不残留
```

## 四、避坑·衔接：九个工程化深坑 + 量级示意 + 下讲预告

### 4.1 九个坑（按踩中概率排序）

- 工具描述写得太烂，模型选错： 把"查天气""查股价"写成相似句式，模型随机二选一。→ 动词开头、差异拉开、写清"何时不该用"（2.4）。
- 忽略并行调用导致慢： 明明互不依赖却串行。→  `parallel_tool_calls=True`  ，但 有依赖的步骤必须串行 （如"先验证身份，再查信用"），此时设  `False`  或拆两轮。
- Strict 模式字段必填爆炸： 开了  `strict`  后所有属性进  `required`  ，模型偶尔填不出就失败。→ 可选字段用"允许 null"表达，或为非关键字段降级到校验兜底。
- 工具返回塞太多 token 撑爆上下文： 把整张数据库表当 tool 结果回传。→ 工具侧只返回 精炼结论 + 必要 ID ，原始数据存服务端按需取。
- 递归工具调用死循环： 模型调 A→A 又调 A，无限套娃。→ 设"单轮/单会话最大工具调用次数"，超限强制收口。
- 没设超时： 一个外部 API 挂了，整条链路卡死。→ 每个工具硬超时（3.4），超时如实回传  `TIMEOUT`  。
- 工具权限过大： 一个"只读"工具实际能删库。→  `permissions`  标签 + 宿主准入（2.5），最小权限。
- 错误信息泄露到模型造成误导： 把堆栈、密钥、内部路径当 tool 结果回传。→ 回传结构化错误码 + 人类可读 message，敏感细节只进日志不进模型。
- 不同模型 tool_call 格式不一致： A 模型  `tool_calls[].id`  前缀  `call_`  ，B 模型前缀不同，回填  `tool_call_id`  对不上。→ 在宿主侧做一层 适配层 ，归一化后再下发，别让业务代码直接耦合某家格式。

### 4.2 量级示意表（非精确报价，仅为工程估算参考）

| 场景 | 工具数 | 并发 | 单工具延迟 | 备注 |
| --- | --- | --- | --- | --- |
| 单工具问答 | 1 | 否 | 200–800ms | 最稳 |
| 多工具并行客服 | 3–5 | 是 | 取决于最慢一个 | 注意 4.1-4 |
| 大型 Agent 工作台 | 30+ | 混合 | 易选错 | 必须注册中心 + 描述治理 |
| 本地小模型 | 任意 | 通常否 | 高且不稳 | 必加 2.3 兜底 |

> 上表为**量级示意**，实际取决于模型、网络与业务 API，请以你自己的压测为准。

### 4.3 下讲预告：第 22 讲《记忆系统全景：短期 / 长期 / 事实层》

本讲把"工具怎么被正确调用"钉死了，但有个遗留问题：**工具跑出来的结果（如"用户住在深圳""他订了明早 8 点提醒"），下一轮对话还在吗？** 第 14 讲讲了工程化的"长期记忆"总纲，第 22 讲将系统展开记忆系统的三种形态—— **会话级短期记忆、跨会话长期记忆、以及结构化"事实层"**，讲清它们的存储选型、冲突消解，以及和本讲"工具产生的事实"如何沉淀衔接。同时呼应第 12 讲 LangChain  `RunnableWithMessageHistory`  的短期记忆实现，把"记忆"从封装层拉回架构层。

> 本讲小结：工具调用 = 模型决策 + 宿主执行；底座差异看五维；JSON 不稳用 strict+校验+修复三层兜底；工具要进注册中心集中治理；隔离/超时/最小权限是工程化三旋钮。代码均已真实可跑（需自备密钥），未编造任何 API 参数。本讲严格从教程本身出发，以可运行代码与官方协议为准，参考书籍仅作理论支撑。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY4MzQ2NzYzMw%3D%3D&mid=2247483992&idx=1&sn=63578e2952c011bd0b954ee8536e8c49&chksm=f3b3f446c4c47d501ba6555ee86fce80c6763c1b26c112f22bd9accf18aa8a447f91f4dffa33
