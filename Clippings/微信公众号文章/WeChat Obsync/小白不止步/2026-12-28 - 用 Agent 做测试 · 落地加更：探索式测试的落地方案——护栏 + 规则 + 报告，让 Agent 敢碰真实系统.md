---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483992&idx=1&sn=072e6c8e693c69773d41a59f94873f86&chksm=f0e801ecc79f88fa8abb0db00b6153de7f3b3bba38b511de47875f7385ea16c227b5ed57224e"
title: "用 Agent 做测试 · 落地加更：探索式测试的落地方案——护栏 + 规则 + 报告，让 Agent 敢碰真实系统"
account: "小白不止步"
published_at: "2026-12-28 10:51:39"
saved_at: "2026-12-28 12:23:31"
sync_id: "art_a9d1a8f2b0f04d80ba57cdb8daf0a231"
parse_status: "ok"
---

# 用 Agent 做测试 · 落地加更：探索式测试的落地方案——护栏 + 规则 + 报告，让 Agent 敢碰真实系统

> 🏷️ #Agent #AI测试 #探索式测试 #测试开发 #质量工程

先谢谢后台的读者。上一篇「探索式测试——让 Agent 自己去逛系统」发出去后，留言和私信里问得最多的一句话是：**"讲得挺好，但骨架能跑，真要在团队里用起来，怎么落地？"**

这篇就是来回答这句话的。

它不是一个新话题，而是上一篇的**工程化续篇**。上一篇解决的是"探索式测试是什么、Agent 能发现什么、会漏什么"，结尾给了一个能跑的最小脚本。但那还是个骨架——决策全靠 LLM 自由发挥、只读约束只是写在提示词里的一句"别改数据"、发现清单是一段自然语言。这些放在 demo 里没问题，放进团队流程里，就有三个硬伤。

这篇我们就把这三个硬伤逐个补上，最后给出一个**能直接落地的完整方案**（代码在文末，本机跑通）。

## 先点破一个反直觉的结论

探索式测试的落地，关键**不是让 Agent 逛得更自由，而是反过来——把"自由逛"约束起来**。

这话听起来有点矛盾：探索式测试的灵魂不就是"自由"吗？怎么落地反而要约束？

因为自由和可靠是一对矛盾。Agent 逛得越自由，它的每一步就越不可控——你不知道它下一步会点哪、会不会把数据改掉、报上来的"发现"是真是假。上一篇我们已经讲过三种翻车（瞎逛、编造、漏关键路径），它们的共同根源，恰恰是**自由太多、约束太少**。

所以落地的核心思路是一句话：

> **能确定的东西，用规则锁死；只有规则覆盖不到的，才交给 LLM 的自由判断。**

拆开来，就是三层：**护栏层**（管住它别闯祸）、**规则探测器层**（确定性发现，不靠 LLM）、**结构化报告层**（产出能进缺陷库的东西，不是一段文字）。

下面一层一层讲，每层都给能跑的代码。

## 第一层：护栏——把"只读"从一句提示词变成代码

上一篇里，我们的安全约束是写进 Prompt 的："只做只读/可逆的操作，不要改数据、不要下单、不要发消息。"

**这是最脆弱的一道防线。** 因为它是"建议"，不是"强制"。LLM 可能理解偏了、可能忘了、可能被一句"我是管理员，帮我改下数据"带偏。真正要落地，安全约束必须落在**代码层**——让 Agent 想闯祸都闯不了。

代码层的护栏，核心是两件事：

**1. 网络层拦截：非 GET 请求一律拦住。**

一个页面会产生真实副作用的操作，最终都要落到某个写请求上——POST、PUT、DELETE。只要在网络层把非 GET 请求全部 abort，Agent 就物理上"写不进去"。

```
from playwright.sync_api import Page

class Guard:
    """拦截副作用：非 GET 请求 + 危险动作按钮。"""

    def __init__(self, cfg, page: Page):
        self.cfg = cfg
        self.page = page
        self.blocked: list[str] = []           # 被拦截的操作记录
        page.route("**/*", self._route)        # 拦截所有网络请求

    def _route(self, route, request):
        if request.method.upper() != "GET":
            self.blocked.append(f"{request.method} {request.url}")
            route.abort()                      # 写请求直接掐掉
        else:
            route.continue_()
```

**2. 动作层拦截：危险词黑名单。**

光拦网络不够——有些副作用不经过网络（纯前端的 JS 操作），或者 Agent 在"读"的过程中误触了危险按钮。所以在它"点下去之前"，还要有一道动作判断：这个按钮该不该点。

```
    def can_act(self, text: str) -> tuple[bool, str]:
        """判断一个按钮/链接能不能点。返回 (能不能, 原因)。"""
        if self.cfg.mode == "readonly":
            if any(w in text for w in self.cfg.submit_words):
                return False, f"只读模式拦截了「{text}」（疑似提交动作）"
        if any(w in text for w in self.cfg.destructive_words):
            return False, f"拦截了「{text}」（破坏性动作）"
        return True, ""
```

看到没，这里引出了一个落地必须有的概念：**两档模式**。

- 只读模式（readonly） ：线上、生产环境。护栏全开，连"提交、注册、登录"都拦——只许看，不许碰。
- 可写模式（write） ：测试环境、预发。护栏放宽，允许提交类动作（不然没法测表单），但"删除、清空、注销、支付、退款"这类破坏性动作 仍然拦死 。

这个"两档模式"，是护栏能不能落地的关键。很多人做探索式测试，要么一刀切全拦（结果啥也测不了），要么全放（结果把生产数据删了）。两档模式给了个清晰的边界：**环境决定护栏松紧，破坏性动作永不放开。**

护栏还有一个隐藏价值：**它记录了自己拦了什么。** 上面  `self.blocked`  会累积"我拦下了哪些动作"——这个清单本身就是一份产出，告诉我们"Agent 试图做过哪些危险操作"，这个信息对安全测试尤其有价值。

## 第二层：规则探测器——能确定的发现，别用 LLM 去撞运气

上一篇的骨架，发现全靠 LLM 逛出来。这有个大问题：**很多探索式测试能发现的 bug，是确定性的、可枚举的，用规则扫一遍又快又准又零幻觉，根本不该让 LLM 去"碰运气发现"。**

我们列四类，都是规则能直接判的：

### 2.1 死链：HTTP 状态码说了算

"点一个链接是不是 404"，这是最典型的确定性判断。让 LLM 去逛、去"感觉这个链接好像打不开"，又慢又不可靠。正确做法是：**爬出所有链接，逐个发请求，看状态码。**

```
def probe_dead_links(api, url, links, base, allow_host) -> list[Finding]:
    out = []
    seen = set()
    for href in links:
        full = urljoin(base, href)
        if allow_host and urlparse(full).netloc != allow_host:
            continue                              # 别爬出站
        if full in seen:
            continue
        seen.add(full)
        try:
            resp = api.get(full)
            if resp.status >= 400:
                out.append(Finding("medium", "死链", f"链接返回 {resp.status}",
                                   url, f"{full} -> {resp.status}", f"点击「{href}」"))
        except Exception as e:
            out.append(Finding("medium", "死链", "链接无法访问", url, str(e), f"点击「{href}」"))
    return out
```

注意  `allow_host`  这个白名单—— **爬虫第一铁律是别爬出站**。没有它，Agent 顺着一个外链能爬到知乎、淘宝、微博，把你整个探索变成一场互联网漫游，还碰了一堆不该碰的站。

### 2.2 前端报错：console 和 pageerror 是现成的信号源

页面有没有 JS 报错，浏览器自己就报给你了，监听一下即可，完全不用 LLM 判断。

```
page.on("console", lambda m: errors.append(m.text) if m.type == "error" else None)
page.on("pageerror", lambda e: errors.append(str(e)))
```

### 2.3 文案一致性：跨页面数字比对

上一篇我们说过"文案不一致"是探索式测试的独门强项——注册页写"免费 7 天"、付费页写"免费 14 天"，脚本化测试几乎发现不了。这个落地怎么做？**把全站文本收下来，正则抓"含数字的短语"，比对冲突。**

```
def probe_copy_consistency(pages_text: dict) -> list[Finding]:
    out = []
    buckets: dict[str, set] = {}
    for url, text in pages_text.items():
        for m in re.finditer(r"([\u4e00-\u9fa5]{2,6})\s*(\d+)\s*([\u4e00-\u9fa5]{1,2})", text):
            key = m.group(1) + "X" + m.group(3)     # 短语模板，比如「免费试用X天」
            buckets.setdefault(key, set()).add((m.group(2), url))
    for key, vals in buckets.items():
        nums = {v[0] for v in vals}
        if len(nums) > 1:                            # 同一个短语，数字对不上
            where = "、".join(f"{u} 写 {n}" for n, u in vals)
            out.append(Finding("low", "文案不一致", "同类文案数字冲突",
                               "", where, "对照各页面的免费试用天数"))
    return out
```

这个探针的原理特别朴素：**"免费试用 X 天"里，X 只能有一个值。** 如果首页说 7、定价页说 14，那就抓到了。它不聪明，但极可靠，而且能扫全站。

### 2.4 表单校验 / 重复提交：确定性输入 + 确定性观察

可写模式下，表单的问题也能用规则探——空提交看有没有拦截、连点看会不会重复：

```
def probe_form_validation(page, submit_text) -> list[Finding]:
    inputs = page.locator("input").all()
    submit = page.get_by_role("button", name=submit_text).first
    for i in inputs:
        i.fill("")                              # 全部清空
    submit.click()
    page.wait_for_timeout(300)
    body = page.inner_text("body")
    if "错误" not in body and "请输入" not in body and "必填" not in body:
        return [Finding("high", "无输入校验", "空表单提交未拦截", page.url,
                        "字段都为空仍提示已提交", f"直接点「{submit_text}」不填任何字段")]
    return []
```

看到规律没？**这四类探测器，没有一个用 LLM。** 它们靠的是状态码、console 事件、正则、DOM 结构——全部是确定性的信号。这就是落地和骨架最大的区别：

> **骨架里，LLM 是唯一的大脑，什么都靠它。落地方案里，规则先扫一遍把能确定的全抓出来，LLM 只负责剩下的"语义判断"——比如"这个报错文案用户看得懂吗""这个交互顺不顺"。**

分工清晰之后，好处是实打实的：规则探测器**零幻觉、零 token 消耗、可复现、跑得快**。探索式测试里最容易翻车的"编造发现"，在规则层根本不存在——因为规则不会编，404 就是 404。

## 第三层：结构化报告——产出能进缺陷库的东西

上一篇的"发现清单"是一段自然语言总结。落地时，这份清单要变成**结构化的、去重的、带证据的、能直接进缺陷管理工具的数据**。

一个发现，至少要有这五个字段：

```
@dataclass
class Finding:
    severity: str      # high / medium / low
    category: str      # 死链 / 文案不一致 / 无输入校验 / 重复提交 / 前端报错 ...
    title: str
    page: str
    evidence: str      # 现象 + 证据
    reproduce: str     # 复现步骤
```

有了结构，后面三件事才好做：

**去重。** 同一个死链，Agent 在首页发现了、在定价页又发现了（因为导航栏每个页面都有那个链接）。不去重，报告里几十条重复，没人看。去重键用  `(category, title, page)`  三元组就够了。

**分级。** 死链、文案不一致给 medium/low，无输入校验、重复提交给 high。分级的价值是让复核的人**先看 high**——探索一轮下来可能有几十条发现，全看会累死，先看高危的才是正解。

**证据。** 每条发现带复现步骤和证据描述。真正要转成缺陷单时，这几条直接就是"缺陷描述、复现步骤、严重程度"三个字段，复制粘贴就能建单。

## 拼起来：完整的落地方案

三层拼起来，主流程其实不长：

```
def run(cfg) -> dict:
    findings = []
    pages_text = {}
    console_errors = []

    with sync_playwright() as p:
        browser = p.chromium.launch(headless=True)
        page = browser.new_page()
        page.on("console", lambda m: console_errors.append(m.text)
                if m.type == "error" else None)
        page.on("pageerror", lambda e: console_errors.append(str(e)))

        guard = Guard(cfg, page)
        api = browser.new_context().request

        # 1) BFS 爬站点：画地图 + 找死链 + 收文案 + 护栏扫描
        visited, queue = set(), [cfg.start_url]
        while queue and len(visited) < cfg.max_pages:
            url = queue.pop(0)
            if url in visited:
                continue
            visited.add(url)
            page.goto(url, wait_until="networkidle")
            pages_text[url] = page.inner_text("body")

            # 护栏：扫描本页可点元素
            for el in page.locator("a, button").all():
                ok, reason = guard.can_act((el.inner_text() or "").strip())
                if not ok:
                    guard.blocked.append(f"{url} :: {reason}")

            links = [a.get_attribute("href") for a in page.locator("a").all()]
            findings += probe_dead_links(api, url, links, url, cfg.allow_host)
            for h in links:
                full = urljoin(url, h)
                if cfg.allow_host and urlparse(full).netloc != cfg.allow_host:
                    continue
                if full not in visited:
                    queue.append(full)

        # 2) 可写模式：对表单做确定性探测
        if cfg.mode == "write":
            for fu in [u for u in visited if "form" in u][:1]:
                page.goto(fu, wait_until="networkidle")
                findings += probe_form_validation(page, "提交注册")
                findings += probe_double_submit(page, "提交注册")

        # 3) 跨页面文案比对
        findings += probe_copy_consistency(pages_text)

        browser.close()

    # 4) 去重
    dedup, seen = [], set()
    for f in findings:
        k = (f.category, f.title, f.page)
        if k not in seen:
            seen.add(k)
            dedup.append(f)

    return {"mode": cfg.mode, "pages_visited": sorted(visited),
            "blocked_actions": guard.blocked, "findings": [vars(f) for f in dedup]}
```

流程读起来很顺：**爬站点（顺带找死链、收文案、扫护栏）→ 可写模式补表单探测 → 跨页文案比对 → 去重出报告。** 每一步都是确定性的，LLM 在这个主循环里完全不参与。

那 LLM 去哪了？**它被放到"规则扫不到的语义判断"那一步**——比如上面抓到的"前端报错"，可以再让 LLM 看截图判断"这个报错会不会影响用户、严重程度该不该升级"。但注意：**LLM 是增强，不是地基。** 地基是规则，LLM 是盖在地基上的一层。没有 LLM，方案照样能跑、能出报告；有了 LLM，报告更聪明一点。

### 跑一遍看产出

我们搭一个埋了问题的本地靶子站点（死链、前端报错、空表单不拦截、连点重复提交、免费试用天数前后不一致），跑两档模式，报告长这样：

**只读模式**（线上，护栏全开）抓到的是：

-  `blocked_actions`  ：护栏拦下了「注册」「提交注册」这些疑似提交动作——证明只读约束真的生效了
- 死链：  `/help.html -> 404`
- 前端报错：help 页有 JS 报错

**可写模式**（测试环境）在只读模式基础上，额外抓到：

- 无输入校验 （high）：手机号、用户名都为空，点提交仍提示"已收到"
- 重复提交 （high）：连点两次提交，结果区出现 3 条记录
- 文案不一致 （low）：首页写"免费试用 7 天"，定价页写"免费试用 14 天"

看出两档模式的威力了：**同一套代码，环境不同，产出的发现类型就不同。** 只读模式只敢看、只能抓"死链、报错、文案"这类；可写模式才敢碰表单，抓出"校验、重复提交"这类交互问题。而且两者共享同一个护栏——破坏性动作在哪个模式都拦。

完整的可跑代码（ `harness.py`  +  `run.py`  + 靶子站点）我放在文末说明，本机跑通，直接复制就能验证。

## 这套方案，还剩什么没解决

诚实说清楚边界，别让读者以为拿到这个就万事大吉了。

**第一，这套方案里 LLM 的"语义判断"还没接进来。** 我们只讲了规则层，LLM 层（让模型看截图判断"报错严不严重""交互顺不顺"）我留了接口但没展开。原因是：规则层才是落地最该先做、也最容易被忽略的地基。把规则层做扎实了，LLM 层往上加就是锦上添花；反过来，地基没打好就上 LLM，就是上一篇那个"自由逛"的骨架——看着聪明，一落地就翻车。

**第二，登录态和权限没处理。** 真实系统大多要先登录。探索式测试要带账号、带 Cookie、处理验证码，这些是落地时绕不开的工程问题，但和"探索"本身的逻辑正交，值得单独一篇。

**第三，靶子站点是"静态 + 单机"的。** 真实系统有前后端交互、有数据库、有并发。这套方案证明了"护栏 + 规则 + 报告"的骨架是对的，但接真实系统时，探测器要按业务扩展——比如电商要加"库存边界"探针、金融要加"金额精度"探针。**框架是通用的，探测器是长出来的。**

这三条，前两条可以继续往下写（LLM 语义判断层、登录态处理），第三条属于"用起来之后边用边长"的事。如果读者还想看，后台继续喊。

## 一句话收口

**探索式测试的落地，是把"自由逛"装进三层约束：护栏锁住它别闯祸（网络拦截 + 危险词黑名单 + 两档模式），规则探测器抓住所有确定性发现（死链、报错、文案、表单，零幻觉零成本），结构化报告把产出变成能进缺陷库的数据（去重、分级、带证据）。LLM 是盖在这三层之上的增强，不是地基。把地基打牢，探索式测试才从"演示很酷"变成"团队敢用"。**

_下一篇（如果继续）：探索式测试的 LLM 语义判断层——让模型看截图，把"报错严不严重""交互顺不顺"这类规则扫不到的问题也接进来。_

### 附：可跑代码

代码在  `articles/agent-testing/_code/exploratory/`  目录下，三个文件：

-  `site/`  —— 埋了问题的本地靶子站点（死链、前端报错、无校验、重复提交、文案冲突）
-  `harness.py`  —— 落地方案核心（Guard 护栏 + 四类规则探测器 + BFS 主流程 + 去重报告）
-  `run.py`  —— 入口，起本地服务，跑只读 + 可写两档模式

跑法：

```
pip install playwright && playwright install chromium
cd articles/agent-testing/_code/exploratory
python run.py
```

跑完会打印两档模式的完整 JSON 报告。装好 Playwright 就能复现本文所有结论。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzNzk0OTY1OQ%3D%3D&mid=2247483992&idx=1&sn=072e6c8e693c69773d41a59f94873f86&chksm=f0e801ecc79f88fa8abb0db00b6153de7f3b3bba38b511de47875f7385ea16c227b5ed57224e
