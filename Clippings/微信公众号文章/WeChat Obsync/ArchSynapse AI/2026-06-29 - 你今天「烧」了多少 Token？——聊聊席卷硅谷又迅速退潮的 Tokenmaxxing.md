---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039904&idx=1&sn=2862aa2ba526ff145d51d1b14f715c97&chksm=80b4717a8c3a590befec2357d478f09d82d7afb4a27a2ca80d59430e3efd77b6d87796005083"
title: "你今天「烧」了多少 Token？——聊聊席卷硅谷又迅速退潮的 Tokenmaxxing"
account: "ArchSynapse AI"
published_at: "2026-06-29 19:00:00"
saved_at: "2026-11-16 10:27:00"
sync_id: "art_774f7ad701e846f5bbe6c76c7cd58167"
parse_status: "ok"
---

# 你今天「烧」了多少 Token？——聊聊席卷硅谷又迅速退潮的 Tokenmaxxing

# 平芜尽处是春山，行人更在春山外

上周和一位在大厂做后端的朋友吃饭，他半开玩笑地说：「我现在每天上班第一件事，不是看需求，是看我昨天烧了多少 Token。」

我愣了一下：「这跟绩效有关系？」

「当然有。」他喝了口咖啡，「我们组有个内部榜单，按 Token 用量排名。排在前面的人，被默认为『更会用 AI』『更 AI native』。所以现在大家都在比谁烧得多——开多个 Agent 并行跑、把 Prompt 写得又臭又长、能让 AI 干的活绝不自己动手。」

我问他：「那这些 Token 真的都产出了价值吗？」

他沉默了两秒，笑了：「这个……就不好说了。」

这个让无数工程师又上头又心虚的游戏，有个专门的名字—— **Tokenmaxxing（烧 Token 攀比 / Token 最大化）**。它在 2026 年初席卷硅谷，几个月内冲上《纽约时报》《财富》《福布斯》头条，又几乎以同样的速度开始退潮。它表面是个职场段子，底下却藏着一整套关于「AI 时代我们到底该怎么衡量生产力」的深层焦虑。

今天这篇，我们不停留在玩梗，把它彻底讲透：它从哪来、大厂到底怎么玩的、背后是谁在推动、为什么注定翻车、以及它退潮之后，真正靠谱的衡量方式是什么。

## 一、先说清楚：Tokenmaxxing 到底是什么？

一句话定义：**Tokenmaxxing 就是刻意把自己消耗的 AI Token 量做大，并把「烧得多」当成「干得多、更先进」的标志。**

要理解它，得先理解 Token。Token 是 AI 模型处理文本的最小单位——大约相当于一个英文单词的「一个半」，中文里一个汉字大致对应 1–2 个 Token。你跟 AI 说的每句话、它回的每句话，都在消耗 Token。而 OpenAI、Anthropic 这些公司的商业模式几乎完全建立在 Token 之上：免费用户有 Token 限额，企业走 API 则按 Token 计费。**用得越多，AI 公司赚得越多——这一点请先记住，后面会反复用到。**

Tokenmaxxing 的逻辑链条非常简单，简单到很有迷惑性：

用 AI → 消耗 Token → Token 越多 = 越会用 AI = 越高产、越「AI native」

于是「Token 用量」摇身一变，成了一个可以排名、可以攀比、可以写进绩效的指标。维基百科已经专门为它建了词条（Token maxxing），把它定义为「一种试图追踪职场生产力的指标」。

听起来似乎有点道理？但魔鬼藏在那个等号里—— **「消耗 Token」和「创造价值」之间，真的能划等号吗？**这正是整个故事的裂缝所在。

## 二、大厂真实剧本：从 Meta「Claudeonomics」到 60 万亿 Token

如果只是个别人玩梗，不会闹这么大。真正把 Tokenmaxxing 推上风口的，是硅谷头部公司一个接一个的真实操作。

**Meta：8.5 万人同台竞技的「Claudeonomics」榜单。**据《The Information》和《财富》报道，Meta 一名员工在公司内网搭了一个排行榜，戏称「Claudeonomics」（致敬 Anthropic 的 Claude 模型），把全公司 8.5 万多名员工按 Token 消耗量排名，还配上了游戏化的称号——「Cache Wizard（缓存巫师）」「Model Connoisseur（模型鉴赏家）」「Token Legend（Token 传奇）」。

数字有多夸张？据《务实工程师》（The Pragmatic Engineer）Gergely Orosz 援引的数据：**Meta 员工在 30 天内总共烧掉了 60.2 万亿个 Token。**如果按 Anthropic 的 API 标价，这相当于约 **9 亿美元**；即便 Meta 拿到大额折扣，实际成本也可能在 1 亿美元以上——其中很大一部分，来自「为了排名而烧」的无效消耗。榜单上排名第一的个人，月均 **2810 亿 Token**，单人成本可能就高达数千美元。有意思的是，扎克伯格本人没进前 250 名。

**这不是孤例。**据多家媒体报道：

- 一位 OpenAI 工程师单周烧掉 2100 亿 Token ，约等于整个维基百科文本量的 33 倍；
- 一位 Anthropic 开发者光是 Claude Code 一项，月账单就到 15 万美元 ；
- Uber、Amazon、Shopify 也都建了正式或非正式的 Token 排行榜，鼓励工程师比拼用量；
- 英伟达 CEO 黄仁勋公开放话，畅想未来科技公司给员工配「六位数的 Token 预算」，作为招聘筹码。

短短几个月，「烧 Token」从一个小圈子的暗号，变成了整个硅谷的显学。它甚至有了一个精准的社会学标签—— **「炫耀性消费（conspicuous consumption）」的 AI 版本**：就像有人靠豪车名表彰显财力，硅谷工程师开始靠「我这个月烧了多少 Token」彰显自己有多「AI 先进」。

## 三、背后的经济引擎：这场狂热，谁在偷着乐？

要看懂一个趋势为什么能烧这么旺，最好的办法是问一句老话：**Cui bono——谁受益？**

答案相当直白：**Token 烧得越多，AI 厂商和算力链条赚得越多。**

- 对 OpenAI、Anthropic 而言，营收几乎直接正比于 Token 消耗。鼓励客户「多烧」，就是鼓励客户「多付钱」。
- 对英伟达而言更妙——目前约 80% 的 Token 都跑在英伟达的芯片上 。所以当黄仁勋热情鼓吹「按薪资水平配 Token 预算」时，《对话》（The Conversation）的评论一针见血：他的热情「完全说得通」，因为他直接从处理量里获利。

这就形成了一个微妙的利益结构：**真正鼓吹「烧得越多越好」的人，往往正是从「烧」里赚钱的人。**而买单的企业，却未必能从这些 Token 里换回等量的价值。

为什么企业还是一头扎进去？《商业内幕》引述创业者 Oded Tahori 的话，点破了根本动机—— **FOMO（错失恐惧）**。在「AI 会颠覆一切」的叙事下，没有哪个高管敢承认自己「用得不够」。于是「Token 用量」成了一种廉价的安全感：账面上烧得多，至少证明「我们在认真拥抱 AI」。

这一幕，老江湖们觉得似曾相识。LinkedIn 上一位高管 Marcelo De Santis 的评论广为流传：**「庆祝 Tokenmaxxing 的公司，让我想起十年前那些庆祝『数字化转型预算』的公司——钱花了一大笔，结果啥也没变。」**

## 四、古德哈特定律：为什么这个指标注定被玩坏？

如果说有一条规律能预言 Tokenmaxxing 的结局，那一定是**古德哈特定律（Goodhart's Law）**：

「当一个指标变成目标，它就不再是一个好指标。」

When a measure becomes a target, it ceases to be a good measure.

这条定律的精髓在于：人是会优化的。任何被拿来考核的数字，聪明人都会想方设法把它做大——哪怕做大的方式与最初的目的毫无关系，甚至背道而驰。而工程师，恰恰是这个星球上最擅长「优化指标」的一群人。于是 Tokenmaxxing 几乎是教科书级地复刻了古德哈特定律的全过程：

- 在 Amazon ，据《金融时报》报道，一些员工干脆 启动 AI Agent 去做毫无意义、纯属凑数的任务 ，只为把 Token 统计撑上去——因为这个数字已经被管理者用来评估绩效了；
- 在 Meta，有人 写脚本空烧 Token ，产出为零，纯粹刷榜；
- 更普遍的做法是：把 Prompt 故意写长、无脑开多个 Agent 并行、能用高推理档位就绝不用低档位。

结果呢？**Token 账单暴涨，代码却更臃肿、质量更差，工程师还更累。**这正是批评者最担心的三件事：成本失控、质量下降、职业倦怠。

《Engineer's Codex》把它和谷歌臭名昭著的「Promomaxxing（刷晋升）」相提并论——当年谷歌工程师为了晋升，把项目做得没必要地复杂、文档写得没必要地长。**形式不同，病根一样：指标错位，逼着聪明人把才华用在「做大数字」而非「创造价值」上。**

还有一个更尖锐的视角。哲学家 C. Thi Nguyen 在《The Score》一书中提出「**价值捕获（value capture）**」概念：当我们不加批判地让外部指标来定义自己的目标和行为，我们就被指标「捕获」了。《对话》的评论顺着这个思路调侃：如果 Token 是衡量「AI 活动」的指标，那不如直接数**耗电量**好了——「Energymaxxing」听起来就更像是赤裸裸的浪费，而不是什么「高产」。**数 Token，本质上是在用一个『活动量』指标，去冒充一个『价值』指标，而完全跳过了最关键的问题：你到底产出了什么？**

而这一切，硅谷早就有人见过同款剧本。20 世纪 90 年代，行业曾用「**代码行数（lines of code）**」衡量程序员生产力，结果催生出一堆又长又烂的代码，最终被整个行业抛弃。工程智能平台 Faros AI 一语道破：**Tokenmaxxing 就是「代码行数」错误在 AI 时代的翻版**——同样易于测量，同样诱人，也同样危险。

## 五、退潮：当账单寄到，「烧 Token」迅速变成「省 Token」

故事最戏剧性的地方在于：从狂热到退潮，前后不过几个月。转折点来自最朴素的东西—— **账单**。

Uber：四个月烧光全年 AI 预算。

Uber 在 2025 年 R&D 总支出达 34 亿美元，但其 2026 年的「Token 预算」在头四个月就被烧光，主因是 Claude Code 用量过猛。CTO 公开承认「要回到白板，重新审视假设」。COO 则更直接：如果「无法把 Token 成本和你给用户交付的有用功能直接连起来，这笔钱就很难 justify」。

Meta：发现成本「指数级增长」后准备限制 AI 使用，并撤下了那个引发风波的榜单。

Amazon 在员工被曝刷榜后，也关闭了内部 Token 看板。

微软 & 沃尔玛：开始收紧。

据《The Verge》报道，微软已为多个核心产品部门取消了 Claude Code 订阅；沃尔玛则对不同 AI 工具设定了使用上限。

媒体的措辞也跟着变了。《财富》在 5 月底直接发文宣布：**「Tokenmaxxing 已死——它没能带来企业想看到的 AI ROI。」**《纽约时报》6 月的报道标题更妙：科技工人「Maxed Out」之后，开始反向操作——业内出现了新词 **「Tokenminning / Tokenminimizing（Token 最小化）」**：能省则省。《商业内幕》则总结为：「先是 Tokenmaxxing，现在是 Efficiency-maxxing（效率最大化）。」

退潮还和供给侧的变化叠加在一起。Anthropic 在 5 月宣布，付费 Claude 订阅用户使用 Agent 工具和第三方工具时，将另计一个按完整 API 价格计费的月度额度——连「不限量」的 Max 套餐都开始限制推理 Token 用量。**「不限量」的真相，第一次被摆上台面。**正如 OpenAI 的 Nick Turley 所言：固定费率的 AI 定价，就像「不限量的电费套餐」——根本算不过来账。

## 六、更深一层：它动摇的是大模型的经济模型本身

Tokenmaxxing 的退潮，不只是几家公司勒紧裤腰带，它戳破了一个更大的问题：**当前大模型「按 Token 计费」的经济模型，和企业财务的运作逻辑根本对不上。**

福布斯在分析 Uber 事件时说得很透：**Token 消费式定价，行为方式完全不像 CFO 们熟悉的软件订阅项目。**传统软件是固定的 license 费用，可预测、好建模；而 Token 是浮动的、由一线工程师的每一次调用实时决定的——「工程师消耗的」和「财务预期的」之间，裂口越来越大，而且不再是假设，是已经发生的现实。

调研数据更扎心：据 Uber 事件相关报道，**只有 43% 的组织有正式的 AI 治理政策，只有 21% 在 Agent 治理上算得上成熟。**大多数企业还没把它们对云计算早已驾轻就熟的那套管控——按人头设额度、实时监控消耗、超支前预警——搬到 AI 工具上来。Uber 就是在没有这些控制的情况下全公司铺开 Claude Code，结果一个季度就出事了。

这也解释了为什么 Ramp 这样的财务工具会火速推出「企业级 AI Token 消费追踪」产品——其卖点直白得近乎扎心：**「你的 CFO 根本看不见 AI 的钱花到哪去了。」**据 Ramp 数据，其客户的月均 AI Token 支出，一年之内涨了 **13 倍**。

一句话：Tokenmaxxing 退潮的本质，是企业财务对一种全新的、难以预测的成本结构，开始了一次迟到但必要的「祛魅」。

## 七、退潮之后：真正靠谱的，是一整套「以结果为锚」的指标体系

批判一个坏指标不难，难的是给出更好的替代方案。好在这次行业的反思，没有停留在「别数 Token 了」，而是给出了相对系统的答案。

核心思路只有一句：**Token 不是要消灭的敌人，而是要『挂钩结果』的输入项。**衡量的锚点，必须从「烧了多少」转向「换回了什么」。

**第一，把分母从『人』换成『成果』。**Fintech Brainfood 给出了一张广为流传的「好指标 vs. 坏指标」对照表，思路非常清晰：

![](附件资源/你今天「烧」了多少%20Token？——聊聊席卷硅谷又迅速退潮的%20Tokenmaxxing/img_1.jpg)

**第二，回归经过验证的工程效能框架，并为 AI 时代打补丁。**业界正在重新拥抱 **DORA 四大指标**——部署频率、变更前置时间、变更失败率、故障恢复时间（MTTR）——它们的共同特点是「以结果为导向」，天然抗刷。在此基础上，针对 AI 再补充两个关键指标：

- 返工率（Rework Rate） ：衡量有多少是 AI 生成后又被紧急修补的代码。当 AI 大规模产出代码时，这是原版 DORA 四指标看不见的盲区。
- 单任务成本（Cost-per-Task） ：把 AI 的总花费分摊到每一次实际交付的变更上，直接算出「每一份成果花了多少 Token / 多少钱」。

Google Cloud 的 DORA 团队在 2026 年初的报告《The ROI of AI-Assisted Software Development》里更进一步，给出了把工程指标翻译成商业价值的结构化模型——核心就是**把每一块 AI 美元，追溯到它最终交付的成果上**。

**第三，制度设计跟上。**已经有公司给出了正面样本：

- Canva 反其道而行，搞的不是「烧得最多」榜，而是「 成本观察（cost watch） 」榜，并在某个模型突然涨价或变笨时，自动降级切换到别的模型；
- Visa 用内部「积分」奖励那些「用 AI 把活干得更漂亮」的团队，积分能换咖啡机之类的实物——奖励的是 结果 ，不是 用量 ；
- 更聪明的预算逻辑是： 给那些『用 AI 创造价值』的人更高的 Token 预算，给那些『在浪费』的人砍预算 ——让额度跟着成果走，而不是跟着排名走。

连一向以「唱衰」著称的 AI 批评者 Gary Marcus 都专门写了一篇《Tokenmaxxing 退潮之后会发生什么？》，他的判断是：行业正在从「靠堆量制造繁荣」的幻觉，转向更有纪律的成本管控和更聚焦的应用。

## 八、写在最后：别把「忙」错当成「成」

回到开头那位朋友的故事。

其实 Tokenmaxxing 这件事，剥开 AI 的外壳，内核是个特别古老的职场寓言—— **我们太容易把「看起来很努力」当成「真的很有用」。**

加班时长、代码行数、PPT 页数、Token 用量……每个时代都有它的「面子指标」：好测量、好攀比、好写进汇报，唯独和「你到底创造了什么价值」关系不大。Tokenmaxxing 不过是这条老路在 AI 时代的最新一站，而它从爆火到退潮只用了几个月，恰恰说明：**市场对『假繁荣』的纠错，正在变快。**

所以下次再有人问你「这个月烧了多少 Token」，也许可以反问一句：

「那这些 Token，最后换来了什么？」

✦ 一句话总结

Token 烧得多，从来不等于干得好；真正值得比的，从来不是你花了多少，而是你交付了什么。

## 📚 资料来源

- Wikipedia — Token maxxing （词条定义、支持者与批评者观点、Sigrid Jin 案例）
- The Pragmatic Engineer（Gergely Orosz）— The Pulse: 'Tokenmaxxing' as a weird new trend （Meta 60.2 万亿 Token / 约 9 亿美元成本、撤榜确认）
- The Information / Inc. — What Is 'Tokenmaxxing'? （Claudeonomics 榜单、8.5 万员工、2810 亿 Token 榜首、撤榜时间线）
- Fortune — Tokenmaxxing is dead. It didn't produce the AI ROI companies wanted （行业退潮、古德哈特定律、Amazon 刷榜、Uber/微软/Salesforce 收紧）
- The New York Times（Eli Tan）— Tech Workers Maxed Out Their A.I. Use. Now They're Trying to Minimize It. （Tokenminning、Meta/Uber/沃尔玛限额、Kevin Roose 早期报道）
- Forbes（Janakiram MSV）— Uber Burns Its 2026 AI Budget In Four Months On Claude Code （34 亿美元 R&D、Token 定价与 CFO 建模错位、43%/21% 治理数据）
- Business Insider — Token Reckoning: Amazon and Uber Reassess AI Investments （Efficiency-maxxing、FOMO、Visa 积分、Canva 成本观察榜）
- The Conversation — Silicon Valley's AI 'tokenmaxxing' obsession has a big problem （C. Thi Nguyen《The Score》价值捕获、Energymaxxing、黄仁勋与英伟达 80% 算力份额）
- Faros AI — Tokenmaxxing: Why AI token consumption isn't engineering productivity （代码行数类比、2.2 万开发者数据、DORA 扩展、返工率/单任务成本）
- Engineer's Codex — Tokenmaxxing, Promomaxxing, and Misaligned Incentives in Tech （古德哈特定律、谷歌 Promomaxxing 类比、Coinbase 案例）
- Fintech Brainfood — The Token Economy: Tokenmaxxing Is Stupid Until It Isn't （好指标 vs. 坏指标对照表、"shipping is the new moat"、Anthropic 限流、Ramp 13 倍增长）
- Gary Marcus（Substack）— What happens next, after the decline of tokenmaxxing? （退潮后的行业走向、Canva 成本观察案例）
- Google Cloud DORA / InfoQ — The ROI of AI-Assisted Software Development (2026.01) （工程指标到商业价值的结构化 ROI 模型）
- mrprompts（Substack）— Tokenmaxxing （OpenAI 单周 2100 亿 Token、Anthropic 开发者月烧 15 万美元、Shopify 榜单）

本文为科普与行业观察，所涉公司数据均来自公开报道，引用口径以原报道为准。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651039904&idx=1&sn=2862aa2ba526ff145d51d1b14f715c97&chksm=80b4717a8c3a590befec2357d478f09d82d7afb4a27a2ca80d59430e3efd77b6d87796005083
