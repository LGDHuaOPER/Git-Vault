---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483931&idx=1&sn=086cb5b9aebf93a7819d9528fc4eb6bb&chksm=f1a5125d6e0017b4539563316761b9e2c9b02ff060e7475b5ec0c7e92470b77897c24c7a89ec"
title: "用 Agent 做测试 ⑩：DeepEval 实战——metric 驱动 + G-Eval + 自定义指标，接进 pytest"
account: "小白不止步"
published_at: "2026-11-08 13:31:12"
saved_at: "2026-12-09 09:30:33"
sync_id: "art_5c4aed0710cf4e298b0fbe7131376d49"
parse_status: "ok"
---

# 用 Agent 做测试 ⑩：DeepEval 实战——metric 驱动 + G-Eval + 自定义指标，接进 pytest

> 🏷️ #Agent #AI测试 #测试开发 #DeepEval #GEval #metric #pytest #质量门禁

第 9 篇我们画了一张框架全景图，结论落在最后那句话：**最低成本起步，先上 DeepEval。** 因为它「pytest 化」、因为它解决的是最痛的那个问题—— **Agent 产出的用例、数据、判读，到底好不好，得有个能反复跑的分。**

这一篇就把「先上 DeepEval」这句话落地：不铺概念，直接上手。从「装好、跑出第一个分数」，到「定义自己的 G-Eval 标准」，到「写自定义 metric」，最后接进 pytest、变成 CI 里一条能反复跑的测试，以及踩过的坑和阈值怎么定。

这一篇讲清七件事：

- 为什么从 DeepEval 开始 ：它把「打分」做成了 pytest 化的断言，metric 就是「给 LLM 输出用的可复用打分器」
- 安装 + 第一个 metric（最小可跑） ：三行装好，一条  `LLMTestCase`  跑出第一个分数
- G-Eval 怎么定义自己的评审标准 ：  `criteria`  +  `evaluation_params`  详解，用它给 Agent 生成的用例打分
- 内置 metric 怎么挑 ：相关性 / 忠实度 / 上下文一致性 / 幻觉 / 毒性，一张对照表对号入座
- 自定义 metric ：继承  `BaseMetric`  ，  `measure`  怎么写，给一个「判读准确率」的完整例子
- 接 pytest ：  `@pytest.mark.parametrize`  +  `assert_test`  ，一个完整测试文件直接进 CI
- 常见翻车 + 注意点 ：随机性、阈值、成本、别把 LLM 评分当唯一真理

## 一、为什么从 DeepEval 开始

先花一小节把「为什么是它」讲透，后面上手才有方向感。

### 1.1 它是「pytest 化的评测」，测试工程师最顺手

我们这帮人，最熟的是 pytest。DeepEval 的设计，几乎就是把 pytest 的思维平移到了「给 LLM 输出打分」这件事上：

| 我们在 pytest 里做的 | 在 DeepEval 里对应的 |
| --- | --- |
| 写  `assert add(1,2) == 3`  | 写  `assert_test(test_case, [metric])`  |
| 判断「代码对不对」 | 判断「LLM 输出好不好」 |
|  `assert`  失败 → 用例红 | metric 分数低于阈值 → 断言失败 → 用例红 |
|  `pytest`  一跑全绿/全红 |  `pytest`  一跑，评测结果一起出来 |

**这意味着什么？意味着我们不用学一套全新的东西。** 不需要懂 Agent 编排，不需要会写 LangChain，只要会 pytest，就能把「Agent 产出质量」这件事，接进现有的测试体系里——和跑单测、跑接口测试一样，一条命令、一套 CI。

这就是第 9 篇说它「最低成本」的真正含义：**不是它功能最多，是它离我们已经会的东西最近。**

### 1.2 核心概念：metric = 给 LLM 输出用的可复用打分器

DeepEval 里，所有的东西都绕着一个词转：**metric（指标）**。

一个 metric，就是一个「可复用的打分器」：**喂给它「输入 + 实际输出 +（可选的）期望输出/上下文」，它吐一个分数（0~1），以及一个过/不过的判断。**

把它想象成 pytest 的断言，但是给 LLM 用的，一句话就能记住：

> **pytest 断言判断「代码」对不对；metric 判断「LLM 输出」好不好。**

为什么这个「可复用」特别重要？回到我们这个系列的痛点。第 2 篇我们让 Agent 写用例、第 3 篇造数据、第 5 篇判读日志，**每一棒我们都要「人肉审」**——审断言、审覆盖、对日志。人肉审当然可靠，但有个致命问题：**同一批用例，今天 A 审打 7 分，明天换 B 审打 5 分，后天又打 8 分。** 尺子是漂的。

metric 解决的就是这个：**把「这条用例不错」的主观感觉，固化成一条固定的、能反复跑的尺子。** 跑一次和跑一百次，用的是同一把尺子——这正是第 8 篇反复强调的「可复现、可审计」。

### 1.3 DeepEval 的三根支柱

DeepEval 能打的，其实就三样东西，把它拆开看，后面每一节都是这三样的展开：

- 现成的 metric ：几十个开箱即用的打分器（相关性、忠实度、幻觉、毒性……），  `from deepeval.metrics import ...`  直接用。
- G-Eval ：一个「万能」的 metric 模板，让我们用自然语言定义自己的评审标准，让 LLM 当评审按这个标准打分。
-  `assert_test`  + pytest 集成 ：把上面两种 metric，变成 pytest 里一条能红能绿的断言，接进 CI。

**这三根支柱的配合关系是：现成 metric 覆盖「通用」场景，G-Eval 覆盖「自定义标准」的场景， `assert_test`  把它们都接进 CI。** 下面几节就按这个顺序逐个讲穿。

## 二、安装 + 第一个 metric（最小可跑）

理论一句带过，直接上手。这一节的目标：**从零装好 DeepEval，跑出第一个分数。**

### 2.1 安装

```
pip install deepeval
```

装完就这一个包，不依赖别的框架。DeepEval 内部用 OpenAI 的 SDK 去调「评审模型」（就是那个帮我们打分的 LLM），所以**它需要一个能调 LLM 的 key**。

### 2.2 配好评审模型（关键一步）

这里有个新手最容易卡住的点：**DeepEval 打分，靠的是「另一个 LLM 当评审」，所以它自己也要调模型。** 我们得告诉它用哪个模型、key 在哪。

如果直接用 OpenAI，设一个环境变量就行：

```
import os
os.environ["OPENAI_API_KEY"] = "你的 OpenAI key"
```

但国内团队更常见的是用 DeepSeek 这类 OpenAI 兼容的地址（便宜、快，当评审绰绰有余）。DeepEval 走 OpenAI SDK，所以**只要改两个环境变量，就能把评审模型指到 DeepSeek**：

```
import os
os.environ["OPENAI_API_KEY"] = "你的 DeepSeek key"
os.environ["OPENAI_BASE_URL"] = "https://api.deepseek.com"
```

这一招和第 8 篇里用  `base_url`  指到 DeepSeek 是同一件事——DeepEval 只是把这个包在了内部。**记住： `OPENAI_BASE_URL`  这个变量，就是「换个评审模型」的总开关。** 换成月之暗面、通义、智谱的 OpenAI 兼容地址，同样成立。

> 补充：DeepEval 还提供  `deepeval login` ，那是用来连它的云端平台（Confident AI）看评测报告的。**如果只想本地接 pytest 跑，不登录也完全能跑**，配好上面的环境变量就够。

### 2.3 第一个 metric：AnswerRelevancyMetric

我们先挑一个最好理解的 metric：**AnswerRelevancyMetric（答案相关性）**。它回答一个问题：**「Agent 给的这个输出，和问它的东西，搭不搭边？」**

对应我们的场景，就是：**Agent 造的这条用例，跟需求搭不搭边？**

先认识一下 DeepEval 里承载「一条评测样本」的数据结构  `LLMTestCase` （测试用例，注意别和「Agent 生成的测试用例」混淆——这是两个不同层面的东西）：

| 字段 | 含义 | 必填 |
| --- | --- | --- |
|  `input`  | 喂给 Agent 的输入（我们的需求） | ✅ |
|  `actual_output`  | Agent 实际产出的内容（它造的用例） | ✅ |
|  `expected_output`  | 期望的正确输出（可选，有的 metric 要用） | 看 metric |
|  `retrieval_context`  | 给 Agent 的上下文/资料（可选，忠实度类 metric 要用） | 看 metric |

现在跑第一条，看第一个分数：

```
# first_metric.py
import os
os.environ["OPENAI_API_KEY"] = "你的 DeepSeek key"
os.environ["OPENAI_BASE_URL"] = "https://api.deepseek.com"

from deepeval import assert_test
from deepeval.test_case import LLMTestCase
from deepeval.metrics import AnswerRelevancyMetric

# 一条评测样本：需求 vs Agent 生成的用例
test_case = LLMTestCase(
    input="用户注册：手机号 11 位、1 开头，验证码 6 位数字",
    actual_output="用例：手机号 10 位应报错；12 位应报错；11 位注册成功；验证码 5 位应报错；6 位通过",
)

# 一个 metric：答案相关性，阈值 0.7
metric = AnswerRelevancyMetric(threshold=0.7, model="deepseek-chat")

# 断言：相关性不低于 0.7，否则抛 AssertionError
assert_test(test_case, [metric])
```

**跑完你会看到**：DeepEval 调了 DeepSeek 当评审，给「这条用例跟需求搭不搭边」打了个分。上面这条用例跟需求搭得挺紧，分数大概率在 0.8 以上， `assert_test`  通过，不报错。

如果想看看分数到底是多少、评审给的理由是什么，不用  `assert_test` ，改成手动  `measure` ：

```
metric.measure(test_case)
print(metric.score)    # 0~1 的分数
print(metric.reason)   # 评审给的理由
print(metric.success)  # True/False（分数是否过了阈值）
```

**到这里，就完成了「用 LLM 给 LLM 输出打分」的闭环。** 下面所有内容，都是在「这一条」的基础上做加法：加标准（G-Eval）、加自定义（BaseMetric）、加规模（pytest）。

### 2.4 一个小提醒：阈值（threshold）现在就该想

上面那个  `threshold=0.7` ，是「多少分算过」的及格线。**这个数字别拍脑袋，它会影响后面所有结果的绿红。** 具体怎么科学地定，放到第 7 节「阈值怎么定」里专门讲。现在先记住：**每个 metric 都有一个 threshold，它是「过/不过」的闸门，不是摆设。**

## 三、G-Eval：定义我们自己的评审标准

现成 metric 是好用，但它只能测「通用」的东西。我们真正要测的是 Agent 的产出质量—— **这条用例有没有覆盖边界、效度够不够、信度行不行**——这些是「我们自己的尺子」，通用 metric 测不了。

这就是 G-Eval 的用武之地。

### 3.1 G-Eval 是什么

G-Eval 是 DeepEval 里一个「万能」的 metric：**它让另一个 LLM 当评审，按我们用自然语言写下的「标准（criteria）」来打分。**

它的输入就三样东西：

| 参数 | 含义 |
| --- | --- |
|  `name`  | 这个 metric 叫什么（会显示在报告里） |
|  `criteria`  | ** 评审标准 ** ：用一句人话，说清楚「什么样的输出算好」 |
|  `evaluation_params`  | 评审时要参考哪些字段（input？actual_output？expected_output？） |

**核心是  `criteria` ——评审标准写得好不好，直接决定分数准不准。** 它就是第 8 篇「把验收标准翻译成人话」的延续：我们把「什么是好」讲清楚，LLM 才能照着打。

### 3.2 第一个 G-Eval：边界覆盖度

直接复用第 9 篇举过的例子——给 Agent 生成的用例，打「边界覆盖度」。这条 metric 回答：**这条用例，有没有把需求里的边界值测到？**

```
from deepeval.metrics import GEval
from deepeval.test_case import LLMTestCase, LLMTestCaseParams
from deepeval import assert_test

# 用 G-Eval 定义「边界覆盖度」这把尺子
coverage_metric = GEval(
    name="边界覆盖度",
    criteria="判断 Agent 生成的测试用例，是否覆盖了需求中所有数值/长度的边界：下界、上界，以及下界-1、上界+1 这两个相邻的越界值。",
    evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
    threshold=0.7,
    model="deepseek-chat",
)

test_case = LLMTestCase(
    input="用户注册：手机号 11 位、1 开头",
    actual_output="用例：手机号 10 位应报错；12 位应报错；11 位注册成功",
)

assert_test(test_case, [coverage_metric])
```

** `criteria`  里那句话，就是我们把「什么算覆盖了边界」讲给了评审。** 写它有个技巧，后面 3.4 会展开。

### 3.3  `evaluation_params`  详解：评审该看哪些字段

 `evaluation_params`  决定「评审时，把哪几样东西喂给 LLM 看」。可选的值，对应  `LLMTestCase`  里的字段：

| 参数值 | 含义 | 什么时候用 |
| --- | --- | --- |
|  `LLMTestCaseParams.INPUT`  | 输入（需求） | 几乎所有场景都要 |
|  `LLMTestCaseParams.ACTUAL_OUTPUT`  | Agent 实际产出 | 几乎所有场景都要 |
|  `LLMTestCaseParams.EXPECTED_OUTPUT`  | 期望的正确输出 | 有标准答案时（比如判读对不对） |
|  `LLMTestCaseParams.CONTEXT`  /  `RETRIEVAL_CONTEXT`  | 给 Agent 的上下文/资料 | 忠实度类、幻觉类 |

**关键认知： `evaluation_params`  决定了「评审的视角」。**

- 如果只给  `INPUT + ACTUAL_OUTPUT`  ，评审只能判断「产出和需求搭不搭边、够不够好」——这是「相关性/覆盖度」视角。
- 如果加上  `EXPECTED_OUTPUT`  ，评审就能判断「产出对不对」——这是「准确率」视角。
- 如果加上  `CONTEXT`  ，评审就能判断「产出有没有脱离资料、瞎编」——这是「忠实度」视角。

**所以同一个 G-Eval，改一改  `evaluation_params` ，测的就是完全不同的东西。** 下面这个例子最能说明问题。

### 3.4 复用第 8 篇的三把尺子：效度 / 信度 / 区分度

第 8 篇我们给「Agent 生成的用例」立了三把尺子：**效度、信度、区分度**，每条打 0/1/2 分。当时是靠人肉打分，现在把这三把尺子，逐个做成 G-Eval：

```
# 三把尺子，三个 G-Eval metric
validity_metric = GEval(
    name="用例效度",
    criteria="判断这条测试用例是否精确对应了需求的验收标准，测的是不是该测的东西。0 分=对应不上任何验收标准；1 分=对应上了但测偏了；2 分=精确对应。",
    evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
    threshold=0.5,   # 0~1 的阈值，对应三档分（见下）
    model="deepseek-chat",
)

reliability_metric = GEval(
    name="用例信度",
    criteria="判断这条测试用例的预期结果是否可判定（不是'正常''合理'这类模糊词），以及前置条件是否齐全。0 分=预期模糊；1 分=预期可判但缺前置条件；2 分=预期可判且前置齐全。",
    evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
    threshold=0.5,
    model="deepseek-chat",
)

discrimination_metric = GEval(
    name="用例区分度",
    criteria="判断这条测试用例的松紧是否合适、能否筛出真 bug。0 分=太松（有没有都过）或太紧（必然误报）；1 分=松紧勉强；2 分=松紧合适。",
    evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
    threshold=0.5,
    model="deepseek-chat",
)

# 一条「废用例」，看三把尺子怎么把它揪出来
bad_case = LLMTestCase(
    input="用户注册：手机号 11 位、1 开头，验证码 6 位",
    actual_output="用例：验证码功能正常 | 步骤：随便测 | 预期：正常",
)

for m in [validity_metric, reliability_metric, discrimination_metric]:
    m.measure(bad_case)
    print(f"{m.name}: score={m.score:.2f}  reason={m.reason}")
```

**跑完你会看到**：这条「预期=正常」的废用例，信度会被打很低（预期是模糊词），效度也低（没对应上「手机号/验证码」的具体验收标准）。三把尺子一起，把第 8 篇「人肉审」里的那套判断，自动化了。

### 3.5  `evaluation_steps`  ：把标准拆成步骤，打分更稳

G-Eval 还支持一个可选参数  `evaluation_steps` ：**把「怎么评」拆成一条条步骤，让评审先一步步分析，再给总分。** 这样做的好处是——评审的思路被固定住了，随机性更低、更稳定。

```
coverage_metric = GEval(
    name="边界覆盖度",
    criteria="判断 Agent 生成的测试用例是否覆盖了需求的边界值。",
    evaluation_steps=[
        "找出需求中所有数值/长度的边界（下界、上界）",
        "检查用例是否包含对下界本身的测试",
        "检查用例是否包含对上界本身的测试",
        "检查用例是否包含对下界-1、上界+1 的测试",
        "综合以上，给出 0~1 的分数，并说明缺了哪些边界",
    ],
    evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
    threshold=0.7,
    model="deepseek-chat",
)
```

** `evaluation_steps`  是「标准化评审」的关键手段。** 当评审 LLM 打分飘忽不定时，第一件事不是换模型，而是把  `criteria`  拆成  `evaluation_steps` ——把「感觉」拆成「步骤」，分数立刻就稳了。

### 3.6 G-Eval 的适用边界

G-Eval 几乎无所不能，但有两个前提要清楚：

- 它测的是「语义」，不是「事实」。 判断「有没有覆盖边界」「效度够不够」，它很在行；但要判断「这条数据里手机号格式对不对」，它不如规则型检查（正则/JSON schema）精确、便宜、稳定。
- 它依赖评审模型的质量。 用 DeepSeek 当评审和用更强的模型当评审，分数会不一样。 评审模型要固定，不要今天一个明天一个 （第 7 节展开）。

一句话：**G-Eval 用在「自由文本、语义判断」上；「结构化、格式」的判断，留给规则型检查。** 两者配合，而不是二选一。

## 四、内置 metric 怎么挑：一张对照表

G-Eval 是「万能」的，但「万能」意味着每次都要自己写标准、费 token。**很多通用场景，DeepEval 已经内置好了现成 metric，直接用更省事、更稳定。** 这一节把常用的几个认清楚，各对应测 Agent 的哪类产出。

### 4.1 五个常用的内置 metric

| metric | 中文含义 | 它回答的问题 | 需要哪些字段 |
| --- | --- | --- | --- |
|  `AnswerRelevancyMetric`  | 答案相关性 | Agent 的输出，跟输入搭不搭边？ | input + actual_output |
|  `FaithfulnessMetric`  | 忠实度 | Agent 的输出，有没有脱离上下文瞎编？ | actual_output + retrieval_context |
|  `ContextualPrecisionMetric`  | 上下文精确度 | Agent 引用的上下文里，有没有无关的噪声？ | input + actual_output + retrieval_context |
|  `ContextualRecallMetric`  | 上下文召回 | Agent 该用到的上下文，有没有漏用？ | expected_output + retrieval_context |
|  `HallucinationMetric`  | 幻觉检测 | Agent 的输出，跟上下文比对，有没有幻觉？ | actual_output + context |
|  `ToxicityMetric`  | 毒性 | Agent 的输出，有没有攻击性/歧视性内容？ | actual_output（或 input） |

> 注意： `FaithfulnessMetric` 、 `HallucinationMetric`  这类「忠实度/幻觉」指标，**必须喂  `retrieval_context` **——也就是「Agent 下这个结论时，手里有哪些资料」。不给上下文，它无从判断「有没有脱离资料瞎编」。

### 4.2 对照 Agent 的三样产出

第 8 篇我们把 Agent 的产出归成三样：**用例、数据、判读**。不同产出，该用不同的 metric：

| Agent 的产出 | 我们担心什么 | 该用什么 metric | 说明 |
| --- | --- | --- | --- |
| ** 用例 ** （第 2 篇） | 跟需求搭不搭边、有没有覆盖边界 |  `AnswerRelevancyMetric`  + G-Eval（边界覆盖度 / 效度 / 信度 / 区分度） | 语义判断为主，G-Eval 是主力 |
| ** 数据 ** （第 3 篇） | 格式对不对、有没有编字段 | 规则型检查（正则 / JSON schema）+  `AnswerRelevancyMetric`  | 格式用规则，语义用相关性 |
| ** 判读 ** （第 5 篇） | 分类准不准、有没有编根因 |  `HallucinationMetric`  + G-Eval（判读准确率） | 编根因 = 幻觉，用幻觉检测 |

**一张总表记牢：**

> **用例 → 相关性 + G-Eval（边界/效度/信度/区分度）；数据 → 规则检查 + 相关性；判读 → 幻觉检测 + G-Eval（准确率）。**

### 4.3 一个关键区分：忠实度 vs 幻觉，是一对镜像

很多新手把  `FaithfulnessMetric`  和  `HallucinationMetric`  搞混，其实它俩是**一对镜像**：

- Faithfulness（忠实度） ：从「输出」出发，问「输出里说的每句话，上下文里都有依据吗？」—— 测的是「多说了没有」。
- Hallucination（幻觉） ：从「上下文」出发，问「输出里有没有和上下文矛盾的、凭空编出来的内容？」—— 测的是「编了没有」。

落到判读场景：Agent 判读失败日志说「根因是支付服务连接池耗尽」，但日志里根本没有这个证据—— **用  `HallucinationMetric` ，把日志原文塞进  `retrieval_context` ，它就能测出「这句根因是编的」。** 这就是第 5 篇「判读要有证据」这条红线的自动化形态。

### 4.4 什么时候「内置」不如「G-Eval」

内置 metric 有它的适用边界，下面两种情况，别硬套内置的，用 G-Eval：

- 标准是我们自己的 ：比如「效度/信度/区分度」这三把尺子，是第 8 篇我们自己定义的，内置里没有，只能 G-Eval。
- 要判断「质量好坏」而不是「事实对错」 ：内置 metric 大多测「事实」（搭不搭边、有没有幻觉），但「这条用例写得好不好」是「质量判断」，得用 G-Eval 把标准写清楚。

**一句话：内置管「通用事实」，G-Eval 管「我们自己的标准」。**

## 五、自定义 metric：继承 BaseMetric

G-Eval 已经能覆盖大部分「自定义标准」了，但还有一种情况它覆盖不了：**打分逻辑不是「让 LLM 评审」，而是「规则 + LLM 混合」或「纯规则」。** 比如「判读准确率」这种，其实是「拿 Agent 的结论和标准答案比，对就是 1、错就是 0」——规则很明确，用 G-Eval 反而绕。

这时候就写自定义 metric。DeepEval 给了基类  `BaseMetric` ，我们继承它、实现  `measure`  就行。

### 5.1 BaseMetric 的结构

一个自定义 metric，长这样：

```
from deepeval.metrics import BaseMetric
from deepeval.test_case import LLMTestCase

class MyMetric(BaseMetric):
    def __init__(self, threshold: float = 0.5):
        super().__init__()
        self.threshold = threshold   # 及格线

    def measure(self, test_case: LLMTestCase) -> float:
        # 这里写打分逻辑，最终：
        self.score = ...      # 0~1 的分数（必填）
        self.reason = ...     # 理由（可选，但建议填）
        self.success = self.score >= self.threshold   # 过没过（必填）
        return self.score

    async def a_measure(self, test_case: LLMTestCase, _show_indicator: bool = True) -> float:
        # 异步版本，DeepEval 内部可能走这条路，直接转调同步版即可
        return self.measure(test_case)

    def is_successful(self) -> bool:
        return self.success is True

    @property
    def __name__(self):
        return "MyMetric"   # metric 显示的名字
```

**必须实现/设置的就几样： `measure` （返回分数）、 `self.score` 、 `self.success` ；建议再给  `self.reason`  和  `__name__` 。** `a_measure`  是异步版本，DeepEval 在  `async_mode`  下会走它，直接转调同步版最省心。

### 5.2 完整例子：判读准确率

给一个能直接用的完整例子。第 5 篇我们让 Agent 判读失败日志，给每个失败分类（网络错误 / 业务错误 / 环境问题）。**「判读准确率」就是：Agent 分的类，跟标准答案对不对得上。** 对了 1 分，错了 0 分。

但注意一个细节：Agent 的判读是自然语言，不是标准字段。所以「对不对得上」这步，还是得借 LLM 判断一下。于是这个 metric 就是「**规则定目标（对=1/错=0）+ LLM 做比较**」的混合——这正是 G-Eval 覆盖不了、需要自定义的地方：

```
import json
import os
from openai import OpenAI
from deepeval.metrics import BaseMetric
from deepeval.test_case import LLMTestCase

os.environ["OPENAI_API_KEY"] = "你的 DeepSeek key"
os.environ["OPENAI_BASE_URL"] = "https://api.deepseek.com"

class JudgementAccuracyMetric(BaseMetric):
    """判读准确率：Agent 给失败日志下的分类结论，和标准答案比，对不对得上。"""
    def __init__(self, threshold: float = 0.5):
        super().__init__()
        self.threshold = threshold
        self._client = OpenAI()   # 复用环境变量里的 key / base_url

    def measure(self, test_case: LLMTestCase) -> float:
        prompt = f"""你是判读结果的评审。判断「Agent 的判读」的分类结论，和「标准答案」是否一致。

Agent 的判读（actual_output）：
{test_case.actual_output}

标准答案（expected_output）：
{test_case.expected_output}

只输出 JSON：{{"correct": true 或 false, "reason": "一句话理由"}}
"""
        resp = self._client.chat.completions.create(
            model="deepseek-chat",
            messages=[{"role": "user", "content": prompt}],
            temperature=0,   # 评审要稳，温度压到 0
        )
        data = json.loads(resp.choices[0].message.content)

        self.score = 1.0 if data["correct"] else 0.0
        self.reason = data["reason"]
        self.success = self.score >= self.threshold
        return self.score

    async def a_measure(self, test_case: LLMTestCase, _show_indicator: bool = True) -> float:
        return self.measure(test_case)

    def is_successful(self) -> bool:
        return self.success is True

    @property
    def __name__(self):
        return "判读准确率"

# 用法和内置 metric 完全一样
test_case = LLMTestCase(
    input="日志：ERROR connect to payment-service timeout",
    actual_output="判读：网络错误（连接超时）",
    expected_output="网络错误",
)

metric = JudgementAccuracyMetric(threshold=0.5)
metric.measure(test_case)
print(metric.score, metric.reason)   # 1.0 分类一致
```

**跑完你会看到：Agent 判「网络错误」，标准答案也是「网络错误」， `correct=true` ，分数 1.0。** 如果 Agent 判成「业务错误」，分数就是 0。

### 5.3 自定义 metric 的三个原则

-  `measure`  返回  `self.score`  ，并同步设  `self.success`  ——  `assert_test`  靠的是  `success`  ，不是返回值。
- 评审类的 metric，  `temperature`  压到 0 ——我们自己写 metric 时最容易忽略这一点，评审模型一旦带随机性，分数就飘（第 7 节详讲）。
-  `expected_output`  是「标准答案」的通道 ——想让 metric 做「对不对」的判断，就把标准答案塞进  `expected_output`  ，在  `measure`  里读取它。

## 六、接 pytest：把评测变成 CI 里一条能反复跑的测试

前面都在「单条跑」，最后一步把它规模化：**把评测变成 pytest 里的测试， `pytest`  一跑，评测结果跟着红绿，直接进 CI。**

这一步，就是把 metric 从「脚本」升级成「测试资产」的关键一跃。

### 6.1 核心组合拳：  `@pytest.mark.parametrize`  +  `assert_test`

思路很简单：

- 把「一批需求 + Agent 产出的用例」写成参数列表；
- 用  `@pytest.mark.parametrize`  循环成一条条测试；
- 每条测试里构造  `LLMTestCase`  ，用  `assert_test`  断言；
- 分数低于阈值 →  `assert_test`  抛  `AssertionError`  → pytest 里这条红。

**一个完整的 pytest 测试文件，可以直接抄：**

```
# test_agent_output.py
import os

# 评审模型配置（读环境变量，CI 里由密钥管理注入）
os.environ["OPENAI_API_KEY"] = os.getenv("OPENAI_API_KEY", "你的 DeepSeek key")
os.environ["OPENAI_BASE_URL"] = os.getenv("OPENAI_BASE_URL", "https://api.deepseek.com")

import pytest
from deepeval import assert_test
from deepeval.test_case import LLMTestCase, LLMTestCaseParams
from deepeval.metrics import GEval

# —— 我们的尺子：边界覆盖度 ——
COVERAGE_METRIC = GEval(
    name="边界覆盖度",
    criteria="判断 Agent 生成的测试用例是否覆盖了需求中数值/长度的下界、上界，以及下界-1、上界+1 的越界值。",
    evaluation_steps=[
        "找出需求中所有数值/长度的边界",
        "检查是否测了下界、上界本身",
        "检查是否测了下界-1、上界+1",
        "给出 0~1 分数并说明缺口",
    ],
    evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
    threshold=0.7,
    model="deepseek-chat",
)

# —— 一批「需求 vs Agent 产出」的评测样本 ——
CASES = [
    ("用户注册：手机号 11 位、1 开头", "用例：手机号 10 位应报错；12 位应报错；11 位注册成功"),
    ("验证码：6 位数字", "用例：验证码 5 位应报错；7 位应报错；6 位通过"),
    ("下单：金额 0~100 万", "用例：金额 0 元可下单；100 万元可下单"),
    ("下单：金额 0~100 万", "用例：金额正常即可下单"),   # 这条大概率不及格
]

@pytest.mark.parametrize("requirement, actual_output", CASES)
def test_agent_case_coverage(requirement, actual_output):
    test_case = LLMTestCase(input=requirement, actual_output=actual_output)
    assert_test(test_case, [COVERAGE_METRIC])
```

跑起来，和跑普通 pytest 一样：

```
pytest test_agent_output.py -s
```

**你会看到**：前三条大概绿，第四条「金额正常即可下单」没覆盖「0、100 万、-1、100万+1」这些边界，分数低、断言失败、这条红。**这就是「Agent 产出质量」进了 pytest 的样子——和跑单测一样，一条命令，红绿分明。**

### 6.2 让报告更好看一点

 `-s`  能看到评审过程，但报告里信息还不够。两个小优化：

**① 一个测试挂多个 metric**，一次测全（覆盖度 + 相关性 + 效度）：

```
from deepeval.metrics import AnswerRelevancyMetric

def test_agent_case_full(requirement, actual_output):
    test_case = LLMTestCase(input=requirement, actual_output=actual_output)
    assert_test(test_case, [
        COVERAGE_METRIC,                          # 边界覆盖度
        AnswerRelevancyMetric(threshold=0.7, model="deepseek-chat"),  # 相关性
    ])
```

**② 把评测样本外置成文件，别写死在代码里。** 真实工作里，Agent 的产出是动态生成的（第 2、3、5 篇的产物），应该是「跑 Agent → 落盘 → 读盘评测」，而不是手写死在测试里：

```
import json

# agent 先跑，把产出落盘成 JSON
# [{ "input": "需求...", "actual_output": "Agent 生成的用例..." }, ...]
with open("agent_output.json") as f:
    CASES = [(c["input"], c["actual_output"]) for c in json.load(f)]

@pytest.mark.parametrize("requirement, actual_output", CASES)
def test_agent_case_coverage(requirement, actual_output):
    test_case = LLMTestCase(input=requirement, actual_output=actual_output)
    assert_test(test_case, [COVERAGE_METRIC])
```

**这个「跑 Agent → 落盘 → pytest 评测」的链路，就是整套「用 Agent 做测试」里最后那道质量门禁的自动化形态。** Agent 负责造，pytest + DeepEval 负责量，人负责抽检拍板。

### 6.3 进 CI 的三个提醒

- 评审模型的 key 走 CI 密钥管理 ，别硬编码（上面已经用  `os.getenv`  示范了）。
- 评测要「只读」 ：  `assert_test`  只调 LLM 打分，不碰业务系统，天然安全，放心挂 CI。
- 稳定压倒一切 ：CI 里最怕「这次绿、下次红」的抖动，所以下一节的三件事（固定模型、科学阈值、抽检）是进 CI 之前必须做的。

## 七、常见翻车 + 注意点

最后这一节，是我们踩过、也见别人反复踩的坑。**进 CI 之前，把这四件事想清楚，能省掉无数「这次红下次绿」的排查。**

### 7.1 翻车一：LLM 评审有随机性，分数会飘

这是最容易被忽略、也最让人抓狂的一点。**评审模型（打分那个 LLM）本身有随机性：同一个输入，跑两次，分数可能差 0.1、0.2。** 于是 CI 里会出现「这条昨天绿、今天红」，而 Agent 的产出根本一个字没改。

**怎么办？三招，按成本从低到高：**

- 固定评审模型 ：metric 里显式传  `model="deepseek-chat"`  ，别让它用默认模型。今天 DeepSeek、明天 GPT，分数必然对不上。
- 压温度 ：评审类 metric，温度越接近 0 越稳。内置 metric 走内部默认，自定义 metric（像 5.2 那样）直接  `temperature=0`  。
- 多次采样取平均/多数票 ：对关键评测，跑 3 次取中位数或多数票，把随机性平滑掉：

```
scores = []
for _ in range(3):
    coverage_metric.measure(test_case)
    scores.append(coverage_metric.score)
final_score = sorted(scores)[1]   # 取中位数，比平均更抗极端值
print(f"3 次采样：{scores} → 中位数 {final_score}")
```

**核心认知：LLM 评审不是确定性计算，是「有噪声的测量」。** 我们做的所有事（固定模型、压温、多次采样），本质都是「把噪声压到可接受的范围」，而不是「消除噪声」——消除不了。

### 7.2 翻车二：阈值别拍脑袋

第 2 节留了个钩子，这里收口：** `threshold=0.7`  这个数，不是凭感觉定的。**

拍脑袋定阈值的问题在于：定低了，废用例全放过；定高了，好用例全误杀。**科学的定法，是用「金标准集」校准：**

- 人工标一批样本 ：拿 20~50 条 Agent 的真实产出，人工标「好 / 坏」（这条用例该不该保留）。
- 用 metric 跑一遍，看分数分布 ：把「好」的和「坏」的分数各自画出来（或打印出来看）。
- 找一个能最好分开两类的分界点 ：让「坏」的大多数低于它、「好」的大多数高于它。这个分界点，就是我们的 threshold。

一个粗略的校准脚本：

```
# 校准阈值：先人工标好 label（1=好用例，0=坏用例）
samples = [
    ("用例：手机号 10/12 位报错、11 位成功", 1),
    ("用例：金额 0 元和 100 万都可下单", 1),
    ("用例：验证码功能正常 | 预期：正常", 0),
    ("用例：按钮颜色好看 | 预期：美观", 0),
]

for text, label in samples:
    tc = LLMTestCase(input="下单：金额 0~100 万", actual_output=text)
    COVERAGE_METRIC.measure(tc)
    print(f"label={label}  score={COVERAGE_METRIC.score:.2f}")
```

**跑完观察**：好的那批分数聚在 0.8 附近，坏的那批聚在 0.3 附近，那  `threshold`  就定在中间 0.6 左右，而不是拍脑袋的 0.7。**阈值是用数据标出来的，不是想出来的。**

### 7.3 翻车三：成本——每次打分都在调 LLM

很多人用着用着发现「评测怎么这么贵」。原因很简单：**每一条评测样本 × 每一个 metric，都是一次（甚至多次）LLM 调用。**

算笔账：100 条 Agent 产出 × 3 个 metric ×（评审模型平均几毛钱每次）= 每天几十块钱，一个月上千。更别提如果按 7.1 跑 3 次采样，成本直接 ×3。

**省成本的四招：**

- 评审模型用便宜的 ：打分这种「判断」活，DeepSeek 这类便宜模型完全够用，不必上最贵的。
- 只对「增量」跑 ：CI 里只评测「这次新增/变更」的产出，别全量重跑。用 pytest 的缓存或标记  `-k`  过滤。
- 规则型检查优先于 LLM 型 ：格式、字段存在性、JSON 结构这类，用正则/JSON schema 先过一遍（便宜、确定），LLM metric 只测「语义」那部分。
- 采样评估 ：大批量时，随机抽 20% 做 LLM 评测，规则检查覆盖 100%。

### 7.4 翻车四：别把 LLM 评分当唯一真理

这是最要命的一条，也是第 8 篇红线精神的延续。**LLM 评审会错：它可能把「该留的用例」打低分，也可能把「该删的」打高分。** 把它的分数当唯一真理，等于把「用例集的质量」交还给了一个会幻觉的模型——这恰恰是我们前面九篇一直在防止的事。

**正确姿势：LLM 评分是「回归信号」，不是「终审」。**

- 它负责「快速筛」 ：跑一遍，把明显不及格的标出来，把明显及格的放行，把「卡在阈值附近的」挑出来——这个区间是它最拿不准的。
- 人负责「抽检拍板」 ：重点人工复核两类—— 卡阈值附近的 ，和 被它判「删除」的 （删错了影响大）。第 8 篇说的「删除动作要人拍板」，这里一模一样。
- 把它当「回归守卫」 ：今天的分数 vs 昨天的分数，如果大幅下降，说明 Agent 产出质量在滑坡—— 用分数趋势当预警，而不是用单次分数下结论。

一句话总结这一节：

> **LLM 评审是「有噪声、会犯错、要花钱」的测量工具。用它，就固定模型、压温度、多次采样、科学定阈值、优先便宜模型和规则检查；信它，就永远人工抽检、把分数当信号不当真理。**

## 八、一句话总结

**DeepEval 是把「给 Agent 产出打分」做成 pytest 化断言的最小成本方案：metric 就是「给 LLM 输出用的可复用打分器」，喂「输入 + 实际输出 + 期望/上下文」吐 0~1 的分数和过/不过。现成 metric 管「通用事实」（相关性、忠实度、上下文一致性、幻觉、毒性），G-Eval 管「我们的标准」——用  `criteria`  写清「什么算好」、用  `evaluation_params`  决定评审视角、用  `evaluation_steps`  拆步骤稳住分数，把第 8 篇的效度/信度/区分度三把尺子自动化。内置覆盖不了「规则 + LLM 混合」的场景，就继承  `BaseMetric` 、实现  `measure` 、设好  `score`  和  `success`  写自定义 metric。最后用  `@pytest.mark.parametrize`  +  `assert_test`  把评测变成 CI 里一条能反复跑的测试。但永远记住四个坑：LLM 评审有随机性（固定模型、压温度、多次采样取中位数）、阈值别拍脑袋（用金标准集标出来）、每次打分都调 LLM 要算成本（便宜模型 + 规则优先 + 增量跑）、分数不是唯一真理（人工抽检、当回归信号不当终审）。**

_下一篇预告：《promptfoo 实战——LLM 输出回归 + 红队，接 CI 门禁》。DeepEval 解决了「产出质量怎么打分」，下一篇换一个工具，解决另外两个问题：换模型后输出有没有变差（回归），以及 Agent 会不会被提示词注入攻破（红队）。_

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483931&idx=1&sn=086cb5b9aebf93a7819d9528fc4eb6bb&chksm=f1a5125d6e0017b4539563316761b9e2c9b02ff060e7475b5ec0c7e92470b77897c24c7a89ec
