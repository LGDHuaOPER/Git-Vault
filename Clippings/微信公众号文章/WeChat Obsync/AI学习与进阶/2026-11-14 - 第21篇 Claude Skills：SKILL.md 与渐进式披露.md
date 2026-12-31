---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247484686&idx=1&sn=c1fb4855552a3ed06332d383c6bb9d42&chksm=f5ee0ac06ad1902d1333e753ba35889fad9adf0629bbd6bb9f7fd8a26ca553e13a8084b56d0d"
title: "第21篇 | Claude Skills：SKILL.md 与渐进式披露"
account: "AI学习与进阶"
published_at: "2026-11-14 18:21:16"
saved_at: "2026-12-25 08:40:22"
sync_id: "art_2507c74d550f422a85445cb61e425998"
parse_status: "ok"
---

# 第21篇 | Claude Skills：SKILL.md 与渐进式披露

> 上篇把 MCP 插座装上了，模型能即插即用地"动手"了。但还有一类扩展是"说明书"：一套做 PDF 周报的完整流程、一个团队的代码规范——它们不是函数，是"这件事该怎么做"的知识。全文塞进系统提示词，上下文立刻爆炸；不塞，模型又不知道有这回事。Claude Skills 用一个 Markdown 文件加"渐进式披露"解开了这个死结，本篇把它拆开看，再手写一个不到一百行的技能加载器。

## 一、另一类扩展：不是函数，是说明书

先把问题摆清楚。做周报有一套固定流程：取数据、算环比、按模板组织、生成文件；团队代码评审有一套规范：先看什么、再查什么、怎么给意见。这类知识有三个共同点：**它是一段流程而不是一次函数调用**——MCP 的工具装不下它；**它只在特定任务出现时才需要**——塞进系统提示词，百分之九十九的时间都在白白占用上下文；**它需要显式编写、可分享、可版本管理**——第09篇的记忆系统是模型自己提炼的，管不了"团队沉淀"这种事。

两种朴素方案都不好。方案一：全塞进 system prompt。五十个技能、每个两千字，还没开始干活先烧十万字上下文——第02篇讲过，上下文是 Agent 的第一资源，这么烧法等于开着手电筒照天花板。方案二：不塞。模型不知道有这套方法，每次都自己瞎摸索，质量随缘。

Claude Skills（Agent Skills）是 Anthropic 为这个问题给出的答案，机制朴素到令人发笑：**把每套流程写成一个 Markdown 文件放在硬盘上，在上下文里只留一行"这里有什么"，模型判断需要时自己去读。**目录放说明书，用时才翻页——就这么一件事。但它的效果取决于几个设计细节，值得逐层拆开。

## 二、SKILL.md 的结构：frontmatter 与正文

一个技能就是一个文件夹，文件夹里必须有一个 SKILL.md。这个文件分两段：

**文件头部是元数据（frontmatter）**——一段 YAML 格式的声明块，最关键的两个字段是 name（技能名）和 description（什么时候用）。注意 description 的定位：它不是简介，是**路由依据**——模型全靠这一句话判断"当前任务要不要用这个技能"。写它的心法是把"用户会怎么提这个需求"写进去：写"当用户要求生成周报、导出 PDF 报告、总结本周数据时使用"，而不是写"一个很方便的报告工具"。

**正文是操作说明**：步骤、规范、模板、注意事项，想到哪写到哪，几百到几千字都行——反正正文不常驻上下文。

进阶的技能包还可以带"行李"：文件夹里放配套的脚本（生成 PDF 的 Python 文件）、模板（报告的固定结构）、参考文档（常见问题解答）。正文里写清楚什么时候动用哪件行李。这一下就从"一页说明书"升级成了"一个工具箱"——而且你会发现，行李越重，渐进式披露越值钱。

## 三、渐进式披露：三级加载解决上下文膨胀

渐进式披露（Progressive Disclosure）把技能内容分成三级，加载时机各不相同：

**第一级：索引常驻。**只有 name 和 description 进入系统提示词，每个技能几十个 token。五十个技能也就一页目录——图书馆再大，索引卡片就一抽屉。

**第二级：命中才加载正文。**模型看到任务，翻目录判断哪个技能匹配，主动发起读取，SKILL.md 正文此时才进入上下文。没被命中的技能，正文零消耗。

**第三级：行李按需动用。**正文里链接的脚本和文档，执行到那一步才打开；更妙的是脚本——它的文本从头到尾不进上下文，被"执行"，执行结果才回来。说明书教你用工具，不用把工具的图纸背下来。

这就是"渐进式"三个字的含义：越常需要的越靠近模型，越偶然需要的藏得越深。三级成本分别是"几十 token 常驻"、"命中后几百到几千 token"、"执行结果一笔"。第16篇讲上下文治理时说过"外置加指针"，第17篇的子智能体省上下文靠"隔离"——Skills 是同一思想在知识层面的落法：**索引在外，内容按需，结果回填。**

![](附件资源/第21篇%20Claude%20Skills：SKILL.md%20与渐进式披露/img_1.png)

## 四、技能从哪来：多源优先级与继承规则

技能目录不止一个来源，分层存放各管各的：**个人级**放在用户主目录下，跨项目通用，存个人习惯；**项目级**放在代码仓库里，随 Git 走，全团队共享，存"这个项目做某类事的规矩"；**插件级**是第三方发布的技能包，装了就用。同名冲突时，越靠近当前项目的优先——项目级覆盖个人级。道理很直白：离现场越近的约定，越符合眼前的上下文。

子智能体（第17篇）默认继承技能目录——它看到的是同一份索引。但注意继承的粒度：**继承的是目录，不是书**。子智能体同样遵守渐进式披露，要读正文照样自己发起加载。这一点对上下文隔离至关重要：如果继承的是全文，子智能体省上下文的优点当场报废。

## 五、Skills、Memory、MCP 的分工

三套机制都往 Agent 里"加东西"，边界经常被问混。给一个判断口诀：**换台机器还成立吗？**关于这个用户、这个项目的事实——他的偏好、项目的来龙去脉——离开这台机器就没了积累，那是 Memory（第09篇）的事。外部的动作——查数据库、发消息、调接口——那是 MCP（第20篇）的事。做某类事的完整流程和规范——写在纸上换台机器照样成立、值得团队共享——那才是 Skills。

三者不互斥，生产级 Agent 往往三个都有，而且互相咬合：技能正文的某一步，调用的可能正是 MCP 工具；技能执行中发现的项目惯例，又该沉淀回记忆。分工记成一句话：Memory 管"知道什么"，MCP 管"能做什么"，Skills 管"怎么做"。

## 六、看代码：手写 SkillLoader

Demo 放在  `skills_demo/`  目录：一个完整的  `pdf-report`  技能包（SKILL.md 加一个配套脚本），再垫两个占位技能让索引更真实； `skill_loader.py`  是本篇的主角——不到一百行实现三级披露； `skill_agent.py`  把加载器挂上最小 Agent，算清渐进式披露的上下文账。

先看技能包长什么样：

```
<!-- skills_demo/pdf-report/SKILL.md -->
---
name: pdf-report
description: 把一周的运营数据整理成 PDF 周报。当用户要求"生成周报""导出 PDF 报告""总结本周数据"时使用。
---

# PDF 周报技能

## 步骤
1. 调用 load_skill 已经完成（你正在读的就是全文）。
2. 用 read_file 读取 data/week3.csv，列：日期, 访问量, 转化率, 客诉数。
3. 计算总访问量、平均转化率、客诉总数，并与上周对比得出环比。
4. 按固定结构写报告：标题 → 核心指标表 → 环比解读（两条）→ 风险提示（一条），
   用 write_file 存为 reports/周报_第3周.md。
5. 调用 run_script 执行 pdf-report/make_pdf.py，把报告转成 PDF。

## 规范
- 环比下降超过 10% 的指标必须写进风险提示。
- 报告正文不超过 500 字，表格不计入。
- 对用户只报核心指标与结论，不贴原始数据。
```

再看加载器——三级披露的完整实现：

```
# skill_loader.py —— 手写最小 SkillLoader：索引常驻、命中加载、按需执行
import os, glob

def parse_frontmatter(text):
    """解析 --- 包裹的文件头，只认 name 与 description 两个字段"""
    meta, body = {}, text
    if text.startswith("---"):
        head, _, body = text[3:].partition("---")
        for line in head.strip().splitlines():
            if ":" in line:
                k, v = line.split(":", 1)
                meta[k.strip()] = v.strip().strip('"')
    return meta, body.strip()

class SkillLoader:
    def __init__(self, root):         # 启动时扫一遍目录，只留元数据
        self.skills = {}
        for path in glob.glob(os.path.join(root, "*", "SKILL.md")):
            with open(path, encoding="utf-8") as f:
                meta, body = parse_frontmatter(f.read())
            name = meta.get("name") or os.path.basename(os.path.dirname(path))
            self.skills[name] = {"path": path, "description":
                                 meta.get("description", ""), "body_len": len(body)}

    def index_prompt(self):           # 第一级：只有 name + description 常驻
        lines = [f"- {n}：{s['description']}" for n, s in self.skills.items()]
        return "可用技能（判断命中后调用 load_skill 加载全文）：\n" + "\n".join(lines)

    def load(self, name):             # 第二级：命中才读全文（此刻才碰文件内容）
        if name not in self.skills:
            return f"未找到技能 {name}。可用：{list(self.skills)}"
        with open(self.skills[name]["path"], encoding="utf-8") as f:
            return f.read()

    def cost_report(self, used):
        full = sum(s["body_len"] for s in self.skills.values())
        index = len(self.index_prompt())
        print(f"[对比] 全文常驻 {full} 字符 vs 索引常驻 {index} 字符")
        print(f"[账单] 本次注入：索引 {index} + 命中技能全文 "
              f"{sum(c for n, c in used if n == '技能全文')} 字符，"
              f"未命中技能零消耗")
```

最后挂上 Agent，观察模型怎么用目录：

```
# skill_agent.py —— 挂上技能索引的最小 Agent：算清渐进式披露的账
import json, os, subprocess, sys
from openai import OpenAI
from skill_loader import SkillLoader

client = OpenAI(api_key="你的API Key", base_url="https://api.openai.com/v1")
MODEL = "gpt-4o-mini"
loader = SkillLoader("skills_demo")
USED = []                              # 记录每段注入上下文的内容，最后算账

def t_load_skill(name):
    body = loader.load(name)
    USED.append(("技能全文", len(body)))
    return body

def t_read_file(path):
    with open(path, encoding="utf-8") as f: return f.read()

def t_write_file(path, content):
    os.makedirs(os.path.dirname(path) or ".", exist_ok=True)
    with open(path, "w", encoding="utf-8") as f: f.write(content)
    return f"已写入 {path}（{len(content)} 字符）"

def t_run_script(path):                # 第三级：脚本文本不进上下文，结果才进
    root = os.path.abspath("skills_demo")
    real = os.path.abspath(os.path.join("skills_demo", path))
    if not real.startswith(root):      # 白名单：只许跑技能目录里的脚本
        return "拒绝：脚本必须在技能目录内"
    out = subprocess.run([sys.executable, real], capture_output=True, text=True)
    return (out.stdout or out.stderr)[:400]

TOOLS = [{
    "type": "function", "function": {"name": "load_skill",
    "description": "加载技能全文。先看系统提示里的技能索引，命中再调。",
    "parameters": {"type": "object", "properties": {"name": {"type": "string"}},
                   "required": ["name"]}}}, {
    "type": "function", "function": {"name": "read_file", "description": "读文件。",
    "parameters": {"type": "object", "properties": {"path": {"type": "string"}},
                   "required": ["path"]}}}, {
    "type": "function", "function": {"name": "write_file", "description": "写文件。",
    "parameters": {"type": "object", "properties": {
        "path": {"type": "string"}, "content": {"type": "string"}},
        "required": ["path", "content"]}}}, {
    "type": "function", "function": {"name": "run_script",
    "description": "执行技能目录下的脚本。",
    "parameters": {"type": "object", "properties": {"path": {"type": "string"}},
                   "required": ["path"]}}}]

FUNCS = {"load_skill": t_load_skill, "read_file": t_read_file,
         "write_file": t_write_file, "run_script": t_run_script}

def agent(task):
    index = loader.index_prompt()
    USED.append(("技能索引", len(index)))
    messages = [{"role": "system", "content": f"你是运营助理。{index}"},
                {"role": "user", "content": task}]
    for _ in range(8):
        resp = client.chat.completions.create(model=MODEL, temperature=0,
                                              messages=messages, tools=TOOLS)
        m = resp.choices[0].message
        messages.append(m)
        if not m.tool_calls: return m.content
        for tc in m.tool_calls:
            args = json.loads(tc.function.arguments or "{}")
            print(f"  调用 {tc.function.name}({str(args)[:46]})")
            result = FUNCS[tc.function.name](**args)
            messages.append({"role": "tool", "tool_call_id": tc.id,
                             "content": str(result)[:2000]})
    return "达到轮数上限"

if __name__ == "__main__":
    answer = agent("帮我生成本周（第3周）的运营周报，导出成 PDF。")
    print("\n最终答复：", answer[:160])
    loader.cost_report(USED)
```

## 七、逐段拆解

**启动时扫描，但只扫元数据。** `SkillLoader.__init__`  遍历所有 SKILL.md，却只留下 name 和 description——文件正文此刻根本没被消费。这是第一级披露的实现要点：扫描是廉价的，因为只读文件头几十行； `body_len`  存个长度做统计用，内容本身留在硬盘上。

**index_prompt 是"一抽屉索引卡"。** 每个技能一行：名字加一句触发条件。把它拼进 system prompt 的末尾，模型每轮都看得到目录，但目录的成本不随正文长度增长——正文写五千字还是五百字，索引都只占一行。

**load 是按需翻书。** 模型判断命中后调用 load_skill，此刻才打开文件读全文，塞进 tool 消息回填。注意它对上下文的影响和普通工具结果一样：一次性进入、永久占位——所以"命中要准"，命中错了加载的是无用全文，白烧预算。

**run_script 体现了第三级的精髓。** 白名单检查（脚本必须在技能目录内，防止模型借技能之名跑任意代码——第15篇的路径收口思想原样搬来），然后执行，只把输出前 400 字符交回。 `make_pdf.py`  的一行代码都没进过上下文，进来的只有"已生成"三个字—— **知识外置的极致是连说明书附带的工具都不用背下来，会用就行。**

**description 的路由责任。** 整个机制里模型唯一能用来判断"用不用这个技能"的信息就是索引里的那句话。写得含糊，该触发的没触发；写得贪心，不该触发的乱触发，白白加载全文。调技能包，八成的时间应该花在打磨 description 上。

**诚实的简化。** 生产实现还有几件小事：frontmatter 里可以有更多字段（允许使用的工具白名单、版本号）；技能正文过长时的二次摘要；以及把"加载了什么"上报给可观测性层。骨架不变，都是边角。

## 八、运行结果

实测（示意）：

```
$ python skill_agent.py
  调用 load_skill({'name': 'pdf-report'})
  调用 read_file({'path': 'data/week3.csv'})
  调用 write_file({'path': 'reports/周报_第3周.md', 'content': '# 第3周运营周报…'})
  调用 run_script({'path': 'pdf-report/make_pdf.py'})
最终答复： 第3周周报已生成。核心指标：访问量 12400（环比 +8%），转化率 3.2%
          （环比 -0.4 个百分点），客诉 17 件。风险提示：转化率连续两周下滑，
          建议复查落地页改版。
[对比] 全文常驻 1821 字符 vs 索引常驻 288 字符
[账单] 本次注入：索引 288 + 命中技能全文 604 字符，未命中技能零消耗
```

四步走得很规矩：先翻目录命中技能，再按说明书读数据、写报告、跑脚本。账算下来更直观——三个技能的全文如果全部常驻要 1821 字符，实际常驻只有 288 字符的目录；本任务多花的只有命中那一个技能的 604 字符。技能越多，差距越大：五十个技能的场景下，全文常驻是十几万字，索引常驻不过几十行——省下的不只是钱，是模型有限的注意力。

## 九、延伸思考

- **Skills 与 MCP 的组合拳。** 两者不竞争，而是上下游：MCP 的工具是"原子动作"，技能是"动作编排加规范"。最佳实践是技能正文里调用 MCP 工具——"第 4 步：调用 mcp__filesystem__write_file 保存报告"。工具生态越丰富，技能写起来越短。

- **技能数量增长后的新问题。** 索引常驻不贵，但"目录页"本身也会拥挤：上百个技能时，模型在几十条 description 里做路由，误判率上升。解法还是渐进式披露——目录再分层（技能分类页），或者靠检索做路由（这正是下一篇的主题）。

- **技能包是团队知识工程的载体。** 新人踩过的坑、老手的心法，写成技能提交进仓库，全组受益、随代码一起版本化。它和 CLAUDE.md 的分工要摆正：项目级上下文文件管"这个项目的常识"，技能管"某类任务的完整流程"——一个回答"我们是谁"，一个回答"这类事怎么办"。

- **能用代码固化的，不要写成自然语言。** 流程里确定性的部分（算环比、排模板、转 PDF）应该沉淀成脚本让技能调用，说明书只负责"什么时候用、结果怎么判"——把判断留给模型，把计算交给代码。写成大段自然语言步骤让模型每次重新发挥，又慢又漂；这是设计技能包时最容易犯的错。

## 十、下一篇预告

说明书解决了"怎么做事"，但还有一类扩展是"事实本身"：公司的报销制度、产品手册、两年的历史工单——又多、又碎、还经常更新。写成技能是浪费，塞进上下文是爆炸，MCP 工具查不了语义模糊的问题。下一篇**第22篇《RAG 与知识检索：给 Agent 装上外脑》**，看检索增强生成怎么把外脑按需借给模型，以及 Agentic RAG 怎么让 Agent 自己决定查什么、查几次。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247484686&idx=1&sn=c1fb4855552a3ed06332d383c6bb9d42&chksm=f5ee0ac06ad1902d1333e753ba35889fad9adf0629bbd6bb9f7fd8a26ca553e13a8084b56d0d
