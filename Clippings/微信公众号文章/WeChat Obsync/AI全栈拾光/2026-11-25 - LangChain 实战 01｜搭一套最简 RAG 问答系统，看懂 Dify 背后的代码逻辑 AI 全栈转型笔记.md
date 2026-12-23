---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484256&idx=1&sn=0a2d931d5a0b216f56598cadac63cabd&chksm=f0cbbc53c7bc354563956078538c36f53c557daebc829fa9503107035a9e9195d643fa6ac2c3"
title: "LangChain 实战 01｜搭一套最简 RAG 问答系统，看懂 Dify 背后的代码逻辑 | AI 全栈转型笔记"
account: "AI全栈拾光"
published_at: "2026-11-25 12:17:27"
saved_at: "2026-12-16 09:08:27"
sync_id: "art_ee7b29c58aff497cb67ee9d6fe2d1757"
parse_status: "ok"
---

# LangChain 实战 01｜搭一套最简 RAG 问答系统，看懂 Dify 背后的代码逻辑 | AI 全栈转型笔记

AI 全栈转型·框架篇｜上回咱们把 LangChain 的发展脉络、核心模块、整个生态都梳理了一遍，让我们终于理清了它到底是干嘛的，但光看理论不过瘾，想上手写点东西试试。

今天咱们就直接进入实战，从最经典的 RAG 问答入手。之前咱们在 Dify 里点几下就能搭好一个知识库问答，今天咱们用代码从零写一遍。一来练练 LCEL 的写法，二来也能搞懂那些可视化按钮背后，到底在执行什么逻辑。

## 一、先问个问题：有 Dify 了，为什么还要手写 RAG ？

我刚开始学的时候也有这个疑问：可视化平台拖拖拽拽就搞定了，写代码又麻烦又容易出 bug，图啥？

后来做项目做多了就发现，这俩的关系，和低代码平台与原生开发的关系一模一样：

- Dify 这类可视化工具胜在快：快速验证原型、运营可维护、标准化场景效率极高，80% 的常规需求用它都能搞定；
- 手写代码胜在灵活：需要自定义分段逻辑、定制化检索策略、和公司现有系统深度集成、做极致性能优化的时候，可视化平台的自由度就不够用了。

而且我最大的感受是：懂了底层代码怎么实现，再回去调 Dify 的参数，心里完全不一样。以前是“这块改改试试，说不定效果好”，现在是“这个参数对应的是拆分粒度，我这个文档场景应该调大一点”，知其然也知其所以然。

## 二、前置准备：环境与依赖

咱们用最轻量化的方案来做，不用装复杂的向量数据库服务，本地就能跑。

我踩过的第一个坑就是版本问题，LangChain 生态包很多，版本不匹配特别容易出现导入报错。建议大家直接用最新稳定版，尽量统一大版本。

需要安装的核心依赖：

```nginx
pip install langchain langchain-openai langchain-community
pip install chromadb pypdf
```

-  `chromadb：轻量本地向量库，不用单独部署服务，入门首选；`
-  `pypdf：用来加载 PDF 文档，如果你是纯文本可以不用装。`

模型我用的是通用的 OpenAI 格式，你换成 DeepSeek、Qwen 或者本地模型都可以，只改初始化那一行就行，这就是封装层的好处。

![](附件资源/LangChain%20实战%2001｜搭一套最简%20RAG%20问答系统，看懂%20Dify%20背后的代码逻辑%20AI%20全栈转型笔记/img_1.png)

## 三、五步搭出最简 RAG，每一步都对应 Dify 里的操作

咱们一步步来，每一步我都会标出来对应 Dify 里的哪个操作，你对照着看就行。

### 第 1 步：加载文档 → 对应 Dify「上传文档到知识库」

第一步就是把本地文档读进来，对应你往 Dify 知识库里拖文件的操作。

LangChain 支持上百种文档格式的加载器，PDF、Word、Markdown、网页都有，咱们用 PDF 举例子。

```python
from langchain_community.document_loaders import PyPDFLoader

# 加载本地 PDF 文档
loader = PyPDFLoader("电商售后政策.pdf")
documents = loader.load()

print(f”加载完成，共 {len(documents)} 页文档”)
```

这一步很简单，但有个坑我踩过：如果是扫描版PDF，纯文本加载器是读不出来内容的，需要额外接 OCR。普通文字版PDF都没问题。

### 第 2 步：文档拆分 → 对应 Dify「分段设置」

这一步就是 Dify 里的分段功能，把长文档切成一小块一小块的，方便后面检索。

咱们用最常用的递归字符拆分器，对应 Dify 的「通用分段」模式，参数也是对应的：

-  `chunk_size：块长，每段多少字符；`
-  `chunk_overlap：重叠长度，防止一句话刚好被切断。`

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

# 配置拆分规则，和 Dify 通用分段参数对应
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=600,
    chunk_overlap=60,
    separators=["\n\n", "\n", "。", " ", ""]
)

# 执行拆分
split_docs = text_splitter.split_documents(documents)
print(f”拆分完成，共 {len(split_docs)} 个分段”)
```

我自己试下来，中文场景 500-1000 的块长是比较均衡的，太小了语义不完整，太大了噪音多。和咱们之前在 Dify 里调的经验值完全一致。

### 第 3 步：向量化 + 存入向量库 → 对应 Dify「构建索引」

拆分好的文本，要通过嵌入模型转成向量，存到向量数据库里，对应 Dify 里点击「创建」之后后台在做的事。

咱们用 Chroma 本地向量库，数据存在本地文件夹，不用装服务，最适合入门练手。

```python
from langchain_openai import OpenAIEmbeddings
from langchain_chroma import Chroma

# 初始化嵌入模型
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")

# 存入向量库
vector_store = Chroma.from_documents(
    documents=split_docs,
    embedding=embeddings,
    persist_directory="./chroma_db"  # 本地保存路径
)
```

这一步做完，你的本地知识库就建好了。和 Dify 里选「高质量索引模式」是一个原理，都是用嵌入模型生成向量做语义检索。

### 第 4 步：构建检索器 → 对应 Dify「检索配置」

向量库转成检索器，就可以用来做相似度搜索了。这里可以设置召回条数，对应 Dify 里的「召回分段数」。

```makefile
# 构建检索器，召回最相关的3条
retriever = vector_store.as_retriever(search_kwargs={"k": 3})

# 测试一下检索效果
query = "退换货的时效是多少天？"
related_docs = retriever.invoke(query)

print("检索到的相关分段：")
for doc in related_docs:
    print("-", doc.page_content[:100] + "...")
```

到这一步，RAG 的「R（Retrieval 检索）」就完成了。你可以先跑一下这步，看看搜出来的内容准不准，不准就回去调拆分粒度、调召回条数，和调 Dify 参数是一个思路。

### 第 5 步：拼接问答链 → 对应 Dify「RAG 生成回答」

最后一步，把检索、提示词、大模型串起来，形成完整的问答链。

这里用咱们上一篇讲的 LCEL 管道符写法，非常清爽。

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough

# 1. 定义提示词模板，告诉模型基于检索内容回答
prompt = ChatPromptTemplate.from_template("""
你是电商客服助手，请严格根据下面的参考内容回答用户问题。
不知道就说无法解答，不要编造内容。

参考内容：
{context}

用户问题：{question}
""")

# 2. 初始化大模型
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

# 3. 用 LCEL 串成完整的链
# 格式：检索得到上下文 → 填充提示词 → 调用模型 → 解析输出
rag_chain = (
    {"context": retriever, "question": RunnablePassthrough()}
    | prompt
    | llm
    | StrOutputParser()
)
```

到这里，一套完整的 RAG 问答系统就写完了。咱们来测试一下：

```bash
# 提问测试
answer = rag_chain.invoke(”退换货的时效是多少天？”)
print(answer)
```

运行之后，你就能看到模型基于检索到的知识库内容给出的回答。和 Dify 里的问答效果本质上是一模一样的，只是一个是可视化配置，一个是手写代码。

> 小拓展：想开流式输出也很简单，把  `invoke`  改成  `stream`  就行，和 Dify 里的流式回复是一个效果。

![](附件资源/LangChain%20实战%2001｜搭一套最简%20RAG%20问答系统，看懂%20Dify%20背后的代码逻辑%20AI%20全栈转型笔记/img_2.png)

## 四、整理新手容易踩的 3 个坑

### 1. 存和查用的不是同一个嵌入模型

这是新手最容易犯的低级错误，我也中招过。存向量的时候用的是 A 嵌入模型，检索的时候换成了 B 模型，向量空间都不一样，搜出来的结果全是乱的，效果特别差，还以为是拆分得不好。

记住：入库和检索必须用同一个嵌入模型，参数也要一致。

### 2. 块长设置极端，效果都不好

要么设得特别小，每段只有几十个字，语义不完整，模型看着碎片内容答不对；要么设得特别大，一段好几千字，噪音多，无关内容也一起被召回了。

还是那句话：没有万能值，匹配你的文档场景才最好，普通说明文档 500-1000 是比较稳妥的起点。

### 3. 提示词不加约束，模型自己瞎编

很多人写完链，发现回答还是会胡说八道，就觉得 RAG 没用。其实大概率是你提示词没写死约束。

一定要明确告诉模型：只能基于参考内容回答，不知道就说不知道。和咱们在 Dify 系统提示词里加的约束是一个道理，别指望模型自己会乖乖只看上下文。

## 五、进阶优化方向，对应 Dify 里的高阶功能

基础版跑通之后，想优化效果，这些方向都可以继续做，每一个都对应 Dify 里的功能，你可以对照着玩：

- 元数据过滤 ：给每个分段加上分类、时间、商品类型这类元数据，检索的时候先过滤再搜。对应 Dify 的元数据过滤功能，适合多品类、多业务的知识库。
- 混合检索 ：不只用向量语义检索，加上关键词检索，两路结果合并后再排序。对应 Dify 的「全文检索 + 语义检索」混合模式。
- 重排优化 ：先粗召回十几条，再用重排模型做一次精准排序，取前几条给模型。对应 Dify 里的重排开关，提升效果非常明显。
- 自定义拆分规则 ：比如按标题、按章节拆分，而不是纯按字数切。对应 Dify 的自定义知识流水线，适合格式规整的长文档。

## 最后说点感受

整套写下来你会发现，Dify 这类可视化工具，本质上就是把这些步骤都封装成了界面按钮，帮我们省掉了大量重复的样板代码，让不会写代码的人也能快速搭出 RAG 应用。

但底层逻辑完全是通的：文档加载、分段、向量化、检索、生成，五步走，一个都不少。

懂了代码实现，再回去用可视化工具，就不是瞎试参数了，而是知道每一项配置背后在做什么、改了会影响什么，调优效率高很多。

下一篇咱们就在这个 RAG 基础上，加上记忆模块，再升级成带工具调用的简单 Agent，一步步从单条链，走到真正的智能体。

我会持续分享 AI 转型相关学习内容，如果感兴趣，可以点赞 + 关注我。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484256&idx=1&sn=0a2d931d5a0b216f56598cadac63cabd&chksm=f0cbbc53c7bc354563956078538c36f53c557daebc829fa9503107035a9e9195d643fa6ac2c3
