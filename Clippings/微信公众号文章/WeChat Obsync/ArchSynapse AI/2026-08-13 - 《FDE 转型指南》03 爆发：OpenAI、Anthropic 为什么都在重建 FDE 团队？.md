---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651040205&idx=1&sn=b7a36409343b6148b248fb8237a16b72&chksm=81201d58b657944e9264dc896a7657358f70d3d23c085402fd308f35866e74f4a95c9313e022"
title: "《FDE 转型指南》03 | 爆发：OpenAI、Anthropic 为什么都在重建 FDE 团队？"
account: "ArchSynapse AI"
published_at: "2026-08-13 20:00:00"
saved_at: "2026-11-17 15:57:19"
sync_id: "art_7373fee44bd84dff9a77590b6739fcdd"
parse_status: "ok"
---

# 《FDE 转型指南》03 | 爆发：OpenAI、Anthropic 为什么都在重建 FDE 团队？

![](附件资源/《FDE%20转型指南》03%20爆发：OpenAI、Anthropic%20为什么都在重建%20FDE%20团队？/img_1.png)

你好，这里是公众号：【ArchSynapse AI】。

前两讲我们把 FDE 的起源和本质讲清楚了：一个 2011 年诞生于 Palantir、被嘲笑了十几年的模式。这一讲回答第三个问题：**为什么偏偏是现在爆发？**

先看 2026 年 5 月那两个星期发生了什么。

## 一周之内，两笔大钱砸向同一个方向

2026 年 5 月 4 日，Anthropic 宣布与 Blackstone、Hellman & Friedman、Goldman Sachs 等机构共同出资约 **15 亿美元**，成立企业 AI 服务公司「Ode with Anthropic」——一家把 Anthropic 工程师和模型直接嵌进企业核心业务的独立公司，官方通稿明说这个结构「镜像 Palantir 的前沿部署模式」。Goldman Sachs 高管 Marc Nachmann 给这笔投资的注解是：让那些请不起顶级人才、付不起咨询费的公司，也能「**民主化地获得 forward-deployed engineers**」。

七天之后，5 月 11 日，OpenAI 宣布成立 **OpenAI Deployment Company（ODC）**——由 TPG 领投、Advent、Bain Capital、Brookfield 等 19 家全球投资机构和咨询巨头参与，初始承诺资金超过 **40 亿美元**。同一天 OpenAI 宣布收购应用 AI 咨询公司 Tomoro，让 ODC 从第一天起就拥有约 150 名有经验的 FDE。

请注意这两件事的反常之处。OpenAI 和 Anthropic 是这个星球上最不缺「模型故事」的两家公司，融资叙事从来都是算力、参数、AGI。但在 2026 年 5 月，它们几乎同时把数十亿美元级别的赌注押在了一个「人力密集」的方向上：**派工程师进驻客户，把 AI 做进生产环境**。TechCrunch 给这个转向的定性很直接：这两家公司在赌，AI 的下一个万亿美元生意是实施（implementation），不是模型。

要理解这个赌注，得先理解它们各自踩过的坑。

## 问题的规模：95% 的项目死在哪里？

MIT 的 NANDA 项目在 2025 年研究了 300 个公开的企业 AI 项目，结论是那个我们在开篇词就引用过的数字：**95% 的企业 AI 试点，对损益表（P&L）几乎没有产生可衡量的影响**。注意这个研究的度量标准——不是「demo 是否惊艳」，不是「技术是否先进」，而是「财报数字有没有变化」。按这个标准，绝大多数企业 AI 项目等于没做。

问题出在模型吗？NANDA 报告的判断恰恰相反：**问题不在模型，在于模型被使用的方式**。

The New Stack 的分析把这个「使用方式」的问题拆得很透，核心是一个传统软件行业不存在的结构性风险：**传统软件的风险在前端，AI 系统的风险在后端。**传统软件的风险集中在开发阶段——设计、集成、测试，一旦通过验收，它通常会持续正常工作；坏了也容易定位和修复。而 AI 系统是概率性的：模型在测试中表现良好，上了生产、接触真实数据和真实用户之后，可能不是「坏掉」，而是慢慢变得不可靠——返回不一致、不相关的结果，一点点侵蚀用户信任，直到某天业务方宣布「这东西不能用」。

现有的两种交付角色，恰好都接不住这种风险。企业内部团队的组织方式是「交付功能」，没有人被授权长期守着一个会漂移的系统；外部咨询顾问按固定范围和工期干活，交付即离场。**两者的所有权都在 AI 系统最需要人盯着的时刻消失了。**

这就是 FDE 在 AI 时代的结构性必要性：一个驻在客户环境里、在问题出现时当场调整、以「系统持续产生价值」而非「按时交付」为度量的工程师角色。FDE 与咨询顾问的关键区别之一就是这种长期负责（下一讲会系统辨析这两个角色），而你现在可以看到，这个区别在 AI 时代从「商业模式偏好」升级成了「技术特性的刚性要求」—— **AI 的概率性本质，决定了它需要 FDE 式的守护**。

## OpenAI 的路径：从解决方案架构师到 FDE 团队

两家公司里，OpenAI 的故事更完整，值得细讲——因为它是一次「内部创业」，主角 Colin Jarvis 向 Pragmatic Engineer 完整披露了过程。

Colin Jarvis 2022 年加入 OpenAI 时的职位是解决方案架构师（Solutions Architect），后来升任 SA 团队负责人。在服务企业客户的过程中，他看到了 SA 模式的天花板：SA 本质上是顾问型角色——给建议、用脱敏或离线数据做 PoC，**很少在客户的基础设施上写真正的代码**。而客户卡住的地方，恰恰在 SA 够不着的深水区。

2025 年初，他向公司提交了组建 FDE 团队的商业计划。团队从 2 个人起步；到 2025 年中 Pragmatic Engineer 采访时，已经扩张到 10 人以上，分布在三大洲八个城市：纽约、旧金山、都柏林、伦敦、慕尼黑、巴黎、东京、新加坡。到 2026 年，FDE 岗位挂满了 OpenAI 招聘页——从生命科学到政府事务，各个行业线都在招。

OpenAI 内部对 FDE 和 SA 的分工划分，是理解这个岗位的绝佳标本：SA 继续做建议和离线 PoC；FDE 直接在客户的基础设施上、用客户的工具链写代码，处理远高于 SA 的模糊性。更关键的是第三条：**FDE 与 OpenAI 的研究目标对齐**——他们优先服务那些「解决了它的问题，就能推进 OpenAI 研究方向」的客户。

这第三条不是空话，有一个已经跑完闭环的案例。OpenAI 和一家语音客户合作做呼叫中心自动化，FDE 团队为语音模型构建了 evals（评估体系），结果发现模型性能不达标，客户不愿意上生产。传统交付角色到这里就该写「风险报告」了，但 FDE 团队带着评估数据回到 OpenAI 研究部门，推动模型针对语音场景改进，最终这家客户成了第一个把改进后方案部署到生产的公司——而这次改进同时反哺了 OpenAI 的 Realtime API，变成了所有客户可用的产品能力。

看到了吗？这就是第 1 讲讲的 Palantir 双引擎（FDE 发现问题 → 产品团队泛化），只不过「产品团队」换成了「研究团队」，「Foundry」换成了「模型本身」。**FDE 在 AI Lab 的终极价值，是把客户现场变成模型改进的传感器网络。**OpenAI 的 Agents SDK 也是这条通道的产物——它的前身 Swarm 框架，就是解决方案架构团队在无数次帮客户搭 Agent 时被逼出来的。

## Anthropic 的路径：JD 里的交付物清单

Anthropic 没有披露过 Colin Jarvis 式的内部故事，但它的 FDE 招聘 JD（岗位名为 Forward Deployed Engineer, Applied AI）本身就是一份高信息量的文本。几个值得划线的细节：

它要求 3 年以上「技术型客户面对经验」（明确欢迎有咨询经验的软件工程师和前技术创始人），并且列出了 FDE 的交付物：**在客户系统内用 Claude 模型构建生产级应用，交付 MCP server、sub-agents 和 agent skills 这样的技术工件**，为企业环境提供「白手套式」的部署支持。出差要求约 25%，飞往客户现场「和客户当面一起构建」。技能要求里最扎眼的一条是「LLM 的生产经验」，具体展开为：高级 prompt engineering、Agent 开发、评估框架、规模化部署——注意，**每一项都带着「生产」前缀**，demo 级的玩票经验不算数。申请表里甚至有两道硬筛选题：「你是否把 Agent 部署到过生产环境？」「你有没有售后实施经验？」——答不上来，简历都递不进去。

对比 OpenAI 和 Anthropic 的岗位设计，你会发现一个共同点：两家都没有把 FDE 当成「售后支持」或「客户成功」的变体，而是当成**离模型最近的应用层研发力量**。Anthropic 的 JD 里甚至要求 FDE「与客户建立长期关系，持续发现新的 AI 部署机会」——这是典型的 Palantir 式「一个客户，多种能力」。

## 资本的确认：FDE 从岗位变成产业

回到开头那两笔钱。如果说 2025 年 FDE 的爆发还可以解释为「AI Lab 的组织实验」，那 2026 年 5 月的 Ode 和 ODC 标志着一次质变：**FDE 从一个岗位，变成了一个可以独立融资、独立运营的产业。**

看两家新公司的结构就明白了。Ode 建立在 Anthropic 五月收购的应用 AI 服务公司 Fractional AI 之上，CEO 和 CTO 都来自这家公司；ODC 靠收购 Tomoro 拿到 150 名现成的 FDE。两家都不是从零招人，而是**成建制地收购已经验证过的 FDE 团队**——这说明市场上已经形成了「FDE 作坊」这个物种，而且它们值得被数亿美元收购。

再看出资方名单：Blackstone、Goldman Sachs、Apollo、GIC、红杉（Ode）；TPG、Advent、Bain Capital、Brookfield（ODC）。这些不是风投基金在赌赛道，是全球最大的私募资本在给自己的被投企业组「AI 施工队」——CNBC 直接点破，Ode 的目标客户就是 PE 持有的中型企业。私募资本旗下有成千上万家公司需要 AI 改造，而市场上没有足够的人会干这个活。

这里补一个中国市场的对照：同样的逻辑正在国内展开，只是形态不同。腾讯云已经在招聘平台挂出「AI 前线部署工程师 FDE」岗位，字节、阿里云的同类岗位薪资开到了年薪百万级别；智谱这样的大模型公司，据财联社报道，服务央企和政府客户平均每单驻场 6-9 个月——这就是中国版的 forward deployment，只是还没有统一的名字。第一财经还报道了工业场景下「FDE+FDR（前沿部署研究员）」的双轮模式，把模型迭代周期从三个月压缩到一两周——你可以看到 OpenAI「现场反哺研究」的同款逻辑。

## 这对你意味着什么？

把这一讲的信息压缩成对转型者有用的三个判断。

第一，**需求侧的量级已经确认**。从 2025 年 1 月到 9 月，FDE 岗位发布量涨了 800%；两家头部 Lab 用 55 亿美元的真金白银确认了这个方向；私募资本正在为自己庞大的被投组合批量采购 FDE 能力。这不是一个岗位热词的生命周期，是一个产业的建设期。

第二，**供给侧还没有形成**。ODC 要靠收购才能凑齐 150 个 FDE，Goldman 高管公开说这种人才「请不起、也不够用」——这是需求端在替你喊话。一个需求爆发、供给断档的市场，就是转型者最好的进场时机。

第三，**技能门槛的具体形态已经清晰**。Anthropic 的 JD 就是你的学习大纲：生产级的 prompt/Agent/evals 经验、MCP 这样的具体交付物、在客户环境独立作战的能力。这份大纲我们会在第 5 讲逐条拆解，并在整个能力篇（第 5-11 讲）把它变成可执行的学习路径。

## 小结

- 2026 年 5 月，Anthropic（Ode，15 亿美元）和 OpenAI（ODC，40 亿美元+，收购 Tomoro 获 150 名 FDE）在一周内先后成立 FDE 公司——两家最有资格讲「模型故事」的公司，把大钱押给了「实施」；
- 根本原因是 MIT NANDA 揭示的落地断层：300 个项目中 95% 对损益表无可衡量影响，且问题不在模型而在使用方式；
- AI 的概率性带来了传统软件没有的「后端风险」：系统上线后慢慢变得不可靠，而内部团队和咨询顾问的所有权恰好在这个时刻消失——FDE 是为这种风险结构而生的角色；
- OpenAI 的 FDE 团队是 Colin Jarvis 从 SA 体系里长出来的内部创业：FDE 写生产代码、处理高模糊性、与研究目标对齐——语音客户案例跑通了「现场 → 研究 → 产品」的完整闭环；
- Anthropic 的 JD 把门槛写得很具体：生产级 LLM 经验、MCP server/sub-agents 交付物、约 25% 出差——这份 JD 就是转型者的学习大纲；
- 资本入场标志着 FDE 从岗位升级为产业：需求已确认、供给未形成，这是转型窗口最好的形态。

## 思考题

假设你现在所在的公司（或你熟悉的一家企业）要上一个 AI 项目：按照「传统软件风险在前端、AI 风险在后端」的框架，列一列这个项目上线三个月后最可能出现的三种「慢性失效」——然后想想，现有团队里有没有人的职责覆盖这些失效？如果没有，那个空位就是 FDE。

下一讲我们做一次彻底的辨析：FDE、解决方案架构师、售前、交付工程师、咨询顾问——这五个经常被混为一谈的角色，边界到底在哪里。

## 本讲参考资料

- CNBC: Anthropic teams with Goldman, Blackstone and others on $1.5 billion AI venture（2026-05-04）
- Blackstone 官方通稿: Anthropic Partners with Blackstone, Hellman & Friedman, and Goldman Sachs（Ode 结构与出资细节）
- OpenAI 官方: OpenAI launches the OpenAI Deployment Company（2026-05-11，ODC 与 Tomoro 收购）
- TechCrunch: Anthropic, Blackstone bet the next trillion-dollar AI business is implementation（2026-07-15）
- MIT NANDA: State of AI in Business 2025 Report（300 个项目、95% 无损益影响的原始出处）
- The New Stack: Why OpenAI and Anthropic are hiring forward deployed engineer teams（2026-05-28，概率性风险框架与 800% 增长数据）
- The Pragmatic Engineer: What are Forward Deployed Engineers?（2025-08，Colin Jarvis 访谈：FDE 团队立项、FDE vs SA、语音客户与 Realtime API 案例）
- Anthropic (Greenhouse): Forward Deployed Engineer, Applied AI JD（交付物与技能要求原文）
- 财联社：智谱、MiniMax、月之暗面角逐「大模型第一股」（智谱 6-9 个月驻场周期）
- 第一财经：FDE+FDR 破解工业 AI 落地难（国内双轮驱动实践）

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651040205&idx=1&sn=b7a36409343b6148b248fb8237a16b72&chksm=81201d58b657944e9264dc896a7657358f70d3d23c085402fd308f35866e74f4a95c9313e022
