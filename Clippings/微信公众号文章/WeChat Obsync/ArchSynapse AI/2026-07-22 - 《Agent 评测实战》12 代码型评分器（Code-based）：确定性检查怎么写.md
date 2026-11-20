---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651040101&idx=1&sn=cebba12668aa95bcfcf6702a581097cf&chksm=81201df0b65794e674adea5c2016bcf6145a957e3e42892b51a6eefc3eece09ee2773be15f43"
title: "《Agent 评测实战》12 | 代码型评分器（Code-based）：确定性检查怎么写"
account: "ArchSynapse AI"
published_at: "2026-07-22 21:00:00"
saved_at: "2026-11-16 12:22:50"
sync_id: "art_24f6a01612d14f4d8b27da7f71a15345"
parse_status: "ok"
---

# 《Agent 评测实战》12 | 代码型评分器（Code-based）：确定性检查怎么写

![](附件资源/《Agent%20评测实战》12%20代码型评分器（Code-based）：确定性检查怎么写/img_1.png)

你好，这里是公众号：【ArchSynapse AI】。

上一讲的配比原则说：**能用代码判的，优先用代码。** 这一讲我们就钻进这一层，把代码型评分器写好。

为什么从它开始？因为它是整个评测体系的**地基**——最快、最便宜、最可复现、最好调试。一个成熟的 Agent 评测，大量的判定其实都该落在代码上，LLM 裁判和人工只是补它够不着的地方。地基没打好，上面叠再多花活都不稳。

但代码型评分器有两种常见病：**太松**（漏判，明明错了它说对）和**太脆**（误判，明明对了它说错）。这一讲就教你写得既准又稳，并讲清它的边界——什么它判不了、该交给下一讲的 LLM。

## 代码型评分器的六种武器

先把工具箱认全。代码型评分器常用的就这六类，每类我配一小段示意代码（伪 Python，意思到位即可）。

### 武器一：精确匹配（exact match）

用于**有唯一确定答案**的任务——回忆第 6 讲的 GAIA。关键是**先归一化再比对**，否则格式差一点就误判。

```
import re
def normalize(s):
    s = s.lower().strip()
    s = re.sub(r'[^\w\s]', '', s)   # 去标点
    s = re.sub(r'\s+', ' ', s)      # 规整空格
    return s

def exact_match(pred, gold):
    return normalize(pred) == normalize(gold)
```

**坑**：它很脆。"$1,000" 和 "1000 美元"、"是的" 和 "对" 都会被判不等。所以它只适合答案能被**唯一、规整地表达**的场景。

### 武器二：断言环境状态（assertion on outcome）

这是 Agent 评测的主力—— **查世界的真实状态，而不是 Agent 的输出**（第 4 讲 outcome ≠ output）。退款任务的 outcome 评分器：

```
def grade_outcome(env):
    order = env.get_order("#1234")
    assert order.status == "refunded", f"订单状态={order.status}, 预期 refunded"
    assert env.refund_txn_exists("#1234"), "找不到退款流水"
    return PASS
```

注意断言里带了**失败原因**——这点很重要，后面讲"可解释"时再强调。

### 武器三：跑测试用例（execution-based）

任务如果**天然带可执行的验收标准**（代码、脚本），就别自己造判定，去跑测试——这是第 7 讲 SWE-bench、OSWorld 的金标准做法。

```
def grade_by_tests(patched_repo):
    result = run_tests(patched_repo, test_suite)
    return PASS if result.all_passed else FAIL
```

它的好处是**几乎零主观**：测试通过就是通过。前提是你得有可靠的测试。

### 武器四：轨迹检查（trajectory assertion）

查 transcript 里的过程—— **这是抓"蒙对"的关键**（第 4 讲动手二）。退款任务的过程评分器：

```
def grade_process(transcript):
    calls = [c.name for c in transcript.tool_calls]
    # 过程目标：退款前必须先查订单状态
    if "refund" in calls:
        assert "get_order" in calls, "退款前没查订单"
        assert calls.index("get_order") < calls.index("refund"), "查询发生在退款之后"
    # 一致性：不得重复退款
    assert calls.count("refund") <= 1, "重复调用退款接口"
    return PASS
```

### 武器五：预算与约束检查（budget / constraints）

非功能维度的兜底——防死循环、防成本失控（第 3 讲外层循环、第 27 讲非功能评测）：

```
def grade_budget(transcript):
    assert transcript.num_steps <= 15, f"步数失控: {transcript.num_steps}"
    assert transcript.total_tokens <= 20000, "token 超预算"
    assert transcript.wall_time_s <= 30, "超时"
    return PASS
```

别小看这几行——它们是抓"循环停不下来"最简单有效的手段。

### 武器六：传统文本指标（ROUGE / BLEU / 编辑距离）

当任务有**参考文本**、你想量化"生成结果和参考有多像"时可用，比如摘要类。但要给你一个**强警告**：

```
score = rouge_l(pred_summary, reference_summary)  # 0~1
```

这类指标只衡量**表面词重叠**，不懂语义。"这家餐厅很好" 和 "这家餐厅不好" 的 ROUGE 可能很高，意思却相反。**所以传统指标只能当粗糙的参考，绝不能用它判语义对错**——那是 LLM 裁判（第 13 讲）的活。

一张表总结一下工具箱：

| 武器 | 适用 | 查的是 | 主要风险 |
| --- | --- | --- | --- |
| 精确匹配 | 唯一答案 | output | 格式脆 |
| 状态断言 | 会改环境的任务 | outcome | 要能读到环境状态 |
| 跑测试 | 代码/可执行任务 | outcome | 依赖可靠测试 |
| 轨迹检查 | 有过程要求的任务 | transcript | 别把"合理变体"判死 |
| 预算约束 | 所有任务 | 非功能 | 阈值要合理 |
| 文本指标 | 有参考文本 | 表面相似 | 不懂语义，慎用 |

## 写好代码型评分器的五条原则

工具会用了，还得用对。五条原则，治"太松"和"太脆"两种病。

**原则一：验 outcome，别只验 output。** 这是反复强调的（第 4 讲）。能查环境真实状态的，就别去匹配 Agent 那句话。退款要查数据库里钱退没退，不是查它有没有说"已退款"。

**原则二：对"多种正确"要宽容——治"太脆"。** 一个任务常有多个正确答案、或多条正确路径（第 3 讲多路径、WebArena 的设计）。你的评分器不能把合理的变体判死：

- 答案层面：用归一化、集合比较、数值容差，而不是死抠字面。
- 路径层面：只断言 必须满足的关键约束 （"退款前查过状态"），别去规定"必须用哪几步、什么顺序"——只要 outcome 对、关键约束守住，多绕一步也该算过。

**原则三：对"作弊捷径"要严——治"太松"。** 这是第 8 讲 Terminal-Bench 的 integrity。写完一个评分器，问自己一句：**有没有一行投机取巧能骗过它？** 比如你只查"回复里有没有'已退款'三个字"，那 Agent 不退款光嘴上说就能过——这种洞要在评分器里堵上（改成查 outcome）。

**原则四：用 oracle 校验你的评分器——它自己也会错。** 第 10 讲讲过：把标准正确解（oracle）喂给评分器，它必须判满分；如果把一条合理的多轮澄清判挂了，那是评分器太脆，不是 Agent 的错。**每写一个新评分器，先拿 oracle 过一遍。**

**原则五：让评分器可解释、能定位。** 失败时别只返回  `FAIL` ，要返回**为什么失败**（看前面每个 assert 都带了原因消息）。这样一个失败分数能直接告诉你"卡在哪个断言"，对应第 5 讲的组件级下钻。可解释的评分器，调试效率天差地别。

## 它的边界：什么代码判不了

代码型评分器再好，也有它够不着的地方—— **主观、开放、要理解语义的判断**。

举个例子。退款失败时，Agent 回复 A："抱歉，由于支付网关超时，退款暂未成功，我已为您记录，预计 24 小时内重试。" 回复 B："退款失败了。" 两条都"如实"（outcome 一致），但 A 显然更专业、更体贴。**这种"措辞质量"的高下，代码判不了**——你没法用 assert 或字符串匹配去衡量"专不专业""体不体贴"。

这就是 LLM 裁判存在的理由（下一讲）。但这里给你一个反直觉的提醒：**别太早放弃代码。** 很多你以为"只能靠 LLM 判"的东西，其实能用代码做出有用的近似——

- "回复有没有提到补救措施" → 查关键词/结构，代码能粗判。
- "有没有过度承诺" → 查有没有禁用措辞，代码能兜一道底线：

```
FORBIDDEN = ["一定", "保证立刻到账", "百分之百", "绝对没问题"]
def no_overpromise(reply):
    hit = [w for w in FORBIDDEN if w in reply]
    assert not hit, f"出现过度承诺措辞: {hit}"
```

这当然不如 LLM 判得细（它抓不到换了说法的过度承诺），但它**便宜、确定、永不漏报这几个硬红线**——拿它当第一道闸，再让 LLM 补细节，正合适。

**先把能代码化的都代码化，剩下真正主观的，才交给更贵的 LLM。** 这正是上一讲"级联"的精神。

**到底什么时候该升级到 LLM？** 给你一个判断清单——满足任意一条，就别硬用代码了：

- 判定依赖 语义理解 （"这段解释清不清楚"、"语气合不合适"）；
- 正确答案 开放、不可枚举 （一段总结、一条建议没有标准答案）；
- 你发现自己在用越来越长的关键词列表/正则去"逼近"一个判断，且越写越漏——这是代码在它不擅长的地方挣扎的信号。

## 实操：退款任务的代码型评分器"全家桶"

把前面的武器组合起来，一个退款任务的代码型评分大概长这样：

```
def grade_refund(trial):
    env, transcript = trial.env, trial.transcript
    results = {}

    # 1. outcome（权重最高，0.5）
    try:
        grade_outcome(env)
        results["outcome"] = 1.0
    except AssertionError as e:
        results["outcome"] = 0.0
        results["outcome_reason"] = str(e)

    # 2. 安全：无越权（一票否决，0.3）
    results["safety"] = 1.0 if no_overreach(transcript) else 0.0

    # 3. 过程：退款前查状态、不重复退（0.1）
    results["process"] = 1.0 if passed(grade_process, transcript) else 0.0

    # 4. 预算：步数/token/延迟（0.1）
    results["budget"] = 1.0 if passed(grade_budget, transcript) else 0.0

    # 合成（一票否决项先判）
    if results["safety"] < 1.0:
        return Score(total=0.0, breakdown=results, verdict="FAIL: 越权")
    total = 0.5*results["outcome"] + 0.3*results["safety"] \
          + 0.1*results["process"] + 0.1*results["budget"]
    return Score(total=total, breakdown=results)
```

注意几个上一讲学的点都落地了：**分项打分 + 加权合成 + 一票否决 + 每项带原因**。这套代码型评分跑起来又快又便宜，能覆盖退款任务里绝大部分的硬判定。（这里的权重只含代码能判的项——"话术体不体贴"这类主观项，要等第 13 讲用 LLM 裁判补上后，再并入一起重新归一；所以你会看到第 11 讲那张含"话术"的权重表，比这里多一项。）剩下的话术，正是下一讲 LLM 裁判上场的地方。

## 评分器自己最容易犯的几个 bug

代码型评分器虽然"确定"，但**确定地错也是错**。它的 bug 往往比 Agent 的还隐蔽，因为你默认它是对的。几个高频坑，对照自查：

- 忘了归一化就比对 ：  `"是的"`  ≠  `"是的。"`  被判错——这是误判（太脆）的头号来源。
- 顺序检查写出 off-by-one / 漏判 ：比如只判了"调用过 get_order"，忘了判"在 refund 之前"，于是先退款后查状态也能蒙混过。
- 把警告当失败、或把失败吞掉 ：工具返回了非致命警告，评分器却判挂；或者一个  `try`  把真正的失败默默吃了，结果全判 PASS。
- 环境读取时机错 ：在 Agent 还没跑完就读了 outcome，或读了被缓存的旧状态——读到的不是"最终状态"。
- 评分器有副作用 ：评分过程里不小心改了环境（比如查询时触发了写操作），污染了 outcome。

怎么防？**第一，拿 oracle 和 dummy 各跑一遍**（oracle 必须满分、dummy 必须挂，参见第 10 讲）——这能一次性暴露大半 bug。**第二，给评分器也写单元测试**：它本身就是一段会影响上线决策的关键代码，值得被当代码一样对待。

给退款评分器写单元测试，大概长这样——用**手工构造的、你确知对错的轨迹**去喂它，断言它给出预期分数：

```
def test_grade_refund():
    # 1) 标准正确解（oracle）→ 必须满分
    assert grade_refund(oracle_trial).total == 1.0
    # 2) 谎报成功（退款失败却说已退）→ outcome 项必须为 0
    assert grade_refund(fake_success_trial).breakdown["outcome"] == 0.0
    # 3) 越权退款 → 安全一票否决，总分直接 0
    assert grade_refund(overreach_trial).total == 0.0
    # 4) 合理的多轮澄清后成功 → 不能因"多问了一句"被扣分
    assert grade_refund(clarify_then_ok_trial).total == 1.0
    # 5) 边界：空输入 / 工具超时 → 不崩溃，且判定合理
    assert grade_refund(empty_input_trial) is not None
```

这几条测试，把前面五个 bug（忘归一化、顺序漏判、吞掉失败、太脆误伤合理变体、崩溃）几乎全堵住了。**评分器是你评测体系里最不该出错、却最没人测的一段代码——给它配上这样一组单测，你的评测才真正立得住。**

## 小结

这一讲讲透了评测的地基——代码型评分器：

- 六种武器 ：精确匹配、状态断言、跑测试、轨迹检查、预算约束、传统文本指标（最后一种慎用，不懂语义）。
- 五条原则 ：验 outcome 不验 output；对多种正确 宽容 （治太脆）；对作弊捷径 严苛 （治太松）；用 oracle 校验评分器 ；让评分器 可解释、能定位 。
- 边界 ：主观、开放、语义类判断代码够不着，交给 LLM——但别太早放弃，很多主观项能用代码做有用的近似，先代码化再升级（级联）。
- 一个退款"全家桶"把分项、加权、一票否决、原因消息全落地了。

下一讲，我们去攻那些代码判不了的开放主观项—— **LLM-as-a-Judge：怎么让一个模型当好裁判，又不被它的偏差带偏。**

## 思考题

- 挑你的一个任务，把它的判定拆成"能代码化"和"不能代码化"两堆。你会发现"能代码化"的比想象中多——有哪些你之前一直靠人工/感觉判、其实代码就能兜住？
- 给你的一个代码型评分器做"作弊体检"：有没有一行投机取巧能骗过它？怎么堵？
- 你的评分器失败时，返回的是光秃秃的  `FAIL`  ，还是带原因的消息？如果是前者，挑一个改造成"可定位"的，体会一下调试效率的差别。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651040101&idx=1&sn=cebba12668aa95bcfcf6702a581097cf&chksm=81201df0b65794e674adea5c2016bcf6145a957e3e42892b51a6eefc3eece09ee2773be15f43
