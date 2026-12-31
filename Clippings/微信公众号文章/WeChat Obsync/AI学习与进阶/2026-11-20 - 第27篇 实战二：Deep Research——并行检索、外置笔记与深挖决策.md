---
source_url: "https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247484768&idx=1&sn=61c37015450cf5007abd48a5b78cd907&chksm=f58daa408582857ea2ae50dbf2218fa9f6e36883cfa11cfafb2578273012840b0d0d857b3f41"
title: "第27篇 | 实战二：Deep Research——并行检索、外置笔记与深挖决策"
account: "AI学习与进阶"
published_at: "2026-11-20 08:18:52"
saved_at: "2026-12-25 08:43:37"
sync_id: "art_ccb5dc7298cf47d792e4f57412599c6e"
parse_status: "ok"
---

# 第27篇 | 实战二：Deep Research——并行检索、外置笔记与深挖决策

> 上一篇把检索做成了工具，模型最多跳四次。但调研类任务的跳数是事先不知道的：查得越深，中间结论越多，上下文装不下。这一篇解决的不是「查不查」，而是「查到的怎么组织」。

## 一、调研任务和问答任务的三个差别

上一篇的 Agentic RAG 回答的是「11 月 5 日故障的负责人是谁」这类问题。这类问题的特征是：**答案存在、位置固定、跳数有限**。检索员查两三次就能收敛。

调研任务不是这样。比如「评估一下国内三家云厂商的模型推理服务，从计费方式、上下文长度、合规资质三个维度做对比」——这个问题：

**第一，答案不在任何一份文档里。** 它需要从十几个来源各取一块，再拼接、去重、判断矛盾。任何单次检索都只能拿到碎片。

**第二，跳数不可预知。** 第一个维度的资料很充分，第二个维度查到的全是营销页，第三个维度可能需要换三轮关键词。事先写  `MAX_HOPS = 4`  没有意义，因为四个子问题各自的深度不同。

**第三，中间产物会撑爆上下文。** 假设每个子问题读了 5 份资料、每份 800 字，四路下来就是一万六千字。再加上主流程的对话历史，还没开始写报告，上下文已经满了。

这三个差别对应三个设计决策，也是这一篇的全部内容。

## 二、三个决策：并行、外置、评分

**决策一：按角度拆分子任务，并行检索。**

不要用一个检索员串行查四个维度。拆成独立的调研员，每个负责一个角度，各自有独立上下文，并行跑。这直接复用了第17篇的子 Agent 机制：**独立上下文，只回摘要**。

并行的收益不只是快。串行时后一个调研员会看到前一个的全部中间过程，容易被带偏；并行时各自只看自己的角度，结论更独立，后面的交叉验证才有意义。

**决策二：中间产物写文件，主流程只读索引。**

每个调研员把「结论 + 来源 + 置信度」写成结构化的笔记文件，主流程不读全文，只读一份索引。这和专题二的虚拟文件系统是同一个思路：**上下文里只留指针，内容放在外面**。

好处很实际：写报告时按需回读某个笔记；发现矛盾时能定位到是哪个来源说的；成本上，主流程的上下文长度不再随调研深度线性增长。

**决策三：用量规决定是否深挖，而不是固定轮数。**

第一轮跑完，让评审按量规打分：覆盖了几个子问题、每个结论有没有来源、是否存在互相矛盾的结论。分数低于阈值，就把缺口描述出来，发起第二轮定向补充；分数够了就写报告。

这个「量规 + 阈值」的做法来自第23篇的验证分离：**不要让干活的角色自己判断干得好不好**。

![](附件资源/第27篇%20实战二：Deep%20Research——并行检索、外置笔记与深挖决策/img_1.png)

## 三、看代码

下面的实现包含三个调研员并行、笔记落盘、评分与二次深挖。为了可运行，语料用内置字典模拟检索后端，替换成真实检索接口即可。

```
# deep_research.py —— 并行调研 + 笔记外置 + 量规深挖
import asyncio
import json
import os
from openai import AsyncOpenAI

client = AsyncOpenAI(api_key="你的API Key", base_url="https://api.openai.com/v1")
MODEL = "gpt-4o-mini"
NOTES_DIR = "notes"
MAX_ROUNDS = 2        # 最多两轮：首轮全量 + 一轮定向补漏
PASS_SCORE = 6        # 量规总分 10，低于 6 分进入补漏

CORPUS = {
    "计费": ["按 token 计费，输入 0.004 元/千 token，输出 0.012 元/千 token，"
             "缓存命中部分按 0.001 元/千 token 计费。",
             "支持预付费资源包，1 亿 token 起售，有效期 12 个月，未用完不退。",
             "按小时计费的独占实例，单卡 8.6 元/小时，适合稳定高负载。"],
    "上下文": ["对话接口上下文窗口 128K，超出后按截断策略处理。",
               "长文本接口支持 1M 上下文，但输出上限仍为 8K。",
               "上下文长度与计费无关，只按实际 token 结算。"],
    "合规": ["已通过等保三级测评，证书编号可在官网查询。",
             "提供数据不出省的部署方案，需单独签约。",
             "日志留存 180 天，支持审计导出。"],
}

def retrieve(angle: str) -> list[str]:
    """模拟检索：真实项目里换成向量库或搜索 API。"""
    return CORPUS.get(angle, [])

async def research_worker(topic: str, angle: str, gaps: list[str]) -> dict:
    """一个调研员：独立上下文，只回结构化结论。"""
    materials = retrieve(angle)
    prompt = (
        f"调研主题：{topic}\n你负责的角度：{angle}\n"
        f"已知材料：\n" + "\n".join(f"- {m}" for m in materials) +
        (f"\n需要重点补充的缺口：{gaps}" if gaps else "")
    )
    resp = await client.chat.completions.create(
        model=MODEL, temperature=0,
        messages=[
            {"role": "system", "content":
             "你是调研员。只依据给定材料归纳，不要补充材料之外的信息。"
             "输出 JSON：{\"angle\":角度,\"findings\":[结论],\"sources\":[依据原文片段],"
             "\"confidence\":0到1,\"gaps\":[材料没覆盖的点]}"},
            {"role": "user", "content": prompt},
        ],
        response_format={"type": "json_object"},
    )
    return json.loads(resp.choices[0].message.content)

async def reviewer(topic: str, notes: list[dict]) -> dict:
    """评审：按量规打分，不合格给出缺口。"""
    resp = await client.chat.completions.create(
        model=MODEL, temperature=0,
        messages=[
            {"role": "system", "content":
             "你是评审。按三条量规各 0-4、0-3、0-3 打分（总分 10）："
             "覆盖度（子问题是否都有结论）、可追溯（每条结论是否附来源）、"
             "一致性（是否存在互相矛盾的结论）。"
             "输出 JSON：{\"score\":总分,\"gaps\":[\"缺口描述\"],\"conflicts\":[\"矛盾点\"]}"},
            {"role": "user", "content":
             f"主题：{topic}\n调研笔记：{json.dumps(notes, ensure_ascii=False)}"},
        ],
        response_format={"type": "json_object"},
    )
    return json.loads(resp.choices[0].message.content)

def save_note(index: int, note: dict) -> str:
    os.makedirs(NOTES_DIR, exist_ok=True)
    path = os.path.join(NOTES_DIR, f"{index:02d}-{note['angle']}.md")
    with open(path, "w", encoding="utf-8") as f:
        f.write(f"# {note['angle']}\n\n置信度：{note['confidence']}\n\n")
        for item in note["findings"]:
            f.write(f"- {item}\n")
        f.write("\n## 来源\n")
        for src in note["sources"]:
            f.write(f"- {src}\n")
        if note["gaps"]:
            f.write("\n## 缺口\n")
            for gap in note["gaps"]:
                f.write(f"- {gap}\n")
    return path

async def write_report(topic: str, notes: list[dict], verdict: dict) -> str:
    """主 Agent 只读笔记摘要，不读原始材料。"""
    digest = [
        {"angle": n["angle"], "findings": n["findings"], "confidence": n["confidence"]}
        for n in notes
    ]
    resp = await client.chat.completions.create(
        model=MODEL, temperature=0,
        messages=[
            {"role": "system", "content":
             "你是报告撰写者。按角度分小节，每条结论后用（来源：角度/序号）标注出处。"
             "评审指出的矛盾要单独列出并说明两种说法，不要自行裁定。结尾给一段总体判断。"},
            {"role": "user", "content":
             f"主题：{topic}\n笔记：{json.dumps(digest, ensure_ascii=False)}\n"
             f"评审意见：{json.dumps(verdict, ensure_ascii=False)}"},
        ],
    )
    return resp.choices[0].message.content or ""

async def deep_research(topic: str, angles: list[str]) -> str:
    notes, gaps = [], []
    for round_no in range(1, MAX_ROUNDS + 1):
        print(f"[第{round_no}轮] 并行调研 {len(angles)} 个角度")
        results = await asyncio.gather(
            *[research_worker(topic, a, gaps) for a in angles])
        for note in results:
            save_note(len(notes) + 1, note)
        notes.extend(results)
        verdict = await reviewer(topic, notes)
        print(f"[评审] 得分 {verdict.get('score')}，缺口 {verdict.get('gaps')}")
        if verdict.get("score", 0) >= PASS_SCORE:
            break
        gaps = verdict.get("gaps", [])
        if not gaps:
            break
    report = await write_report(topic, notes, verdict)
    return report

if __name__ == "__main__":
    task = "对比某云厂商模型推理服务的计费方式、上下文长度与合规资质"
    print(asyncio.run(deep_research(task, ["计费", "上下文", "合规"])))
```

## 四、逐段拆解

### 调研员：输出结构先定，内容才有边界

```
{"angle": ..., "findings": [...], "sources": [...], "confidence": 0.8, "gaps": [...]}
```

五个字段里， `sources`  和  `gaps`  是关键的。没有  `sources` ，后面的报告无法标注出处，评审的「可追溯」一栏必然丢分；没有  `gaps` ，评审就不知道是该补材料还是该判定为不可得，只能笼统说「覆盖不足」。

 `confidence`  不是让模型表达情绪，而是给报告撰写者一个排序依据：结论冲突时，优先看置信度高的那份，但仍然要把另一种说法列出来。

### 并行：gather 的不是函数，是独立的上下文

```
results = await asyncio.gather(*[research_worker(topic, a, gaps) for a in angles])
```

每个  `research_worker`  自己构造 messages，不共享任何历史。这是第17篇那条原则的直接应用：**上下文隔离不是优化，是正确性要求**。共享上下文时，第二个调研员会看到第一个的结论，容易顺着说，交叉验证就失效了。

实际项目里要设并发上限。三个并发没问题，三十个并发会把接口打满，也会触发限流。用  `asyncio.Semaphore`  控制即可。

### 外置：笔记文件 + 只读索引

```
digest = [{"angle": n["angle"], "findings": n["findings"], "confidence": n["confidence"]}
          for n in notes]
```

写报告时传的是  `digest` ，不是原始材料。原始材料留在  `notes/`  目录里，需要核对时按文件名回读。

这里有个容易忽略的点：**笔记文件名带序号和角度**。 `01-计费.md`  这种命名让回读可以靠  `ls`  完成，不需要维护一张映射表。文件系统本身就是索引。

### 评分：三栏量规，阈值是策略

```
PASS_SCORE = 6
```

量规拆成三栏（覆盖率 4 分、可追溯 3 分、一致性 3 分）而不是给一个笼统的 0-10，是为了让评审的分数可解释。全 6 分意味着什么？大概率是覆盖率拿了 3 分、可追溯 2 分、一致性 1 分——缺口明确：来源不足且有矛盾。

阈值 6 是策略选择，不是真理。调高会多跑一轮、多花钱；调低会带着缺口出报告。建议先在评估集上跑一遍，看不同阈值下的报告质量曲线，再定。

### 深挖：只补缺口，不重跑全量

第二轮用的是  `gaps` ，传给调研员时作为「需要重点补充的点」。注意  `notes`  是累加的，评审看的是全部轮次的笔记，不是单轮结果——否则第一轮明明合格的维度会因为第二轮分数低被误判。

## 五、运行结果

以下为示意输出：

```
[第1轮] 并行调研 3 个角度
[评审] 得分 5，缺口 ['缺少合规资质的有效期与适用地域', '计费部分未覆盖缓存写入费用']
[第2轮] 并行调研 3 个角度
[评审] 得分 8，缺口 []
...
（报告正文，按三个角度分节，每条结论后标注来源）
```

两轮之后收敛，总调用次数：3 次调研 + 1 次评审 + 3 次补漏 + 1 次评审 + 1 次写报告 = 9 次，而串行版跑同样的覆盖度大约需要 12 到 15 次，且主流程上下文长度会翻倍。

## 六、延伸思考

**冲突结论不要自动裁定。** 两份材料说法不一致时，让报告把两种说法都列出来并标注来源，比让模型「综合判断」要安全。真实调研里，矛盾往往意味着两边都对，只是口径不同（比如一个说 128K，一个说 1M，其实是两个接口）。

**并发上限和超时都要设。** `gather`  默认是「全部成功才返回」，一路超时会拖住整轮。生产里给每个调研员单独设超时，超时的那个降级成「该角度未完成」，而不是让整轮失败。

**笔记要能被复用。** 同一个主题的第二轮调研，应该先看  `notes/`  里有没有可用的旧笔记，而不是从零开始。这要求笔记带主题标识和生成时间，否则目录很快就乱了。

**成本随轮次线性增长，但收益不。** 第一轮通常能拿到 70% 的信息，第二轮补的是长尾。阈值调到 9 分意味着为了最后 10% 的信息多花一倍钱。这条曲线要自己测，别默认「越全越好」。

## 七、下一篇预告

这一篇的调研流程是人工设计的：三个角度、两轮、阈值 6 分。这些数字是拍出来的，不是测出来的。

问题在于，同样的问题每周都会有人问，每次都要重新拍一遍参数。下一篇做的是让 Agent 从失败里自己长规则：把评估失败的轨迹收集起来，归因、提炼成可复用的约束，写回提示词或技能包，再用回归集验证改对了没有、有没有改坏别的。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzY5NzM3ODU3Mg%3D%3D&mid=2247484768&idx=1&sn=61c37015450cf5007abd48a5b78cd907&chksm=f58daa408582857ea2ae50dbf2218fa9f6e36883cfa11cfafb2578273012840b0d0d857b3f41
