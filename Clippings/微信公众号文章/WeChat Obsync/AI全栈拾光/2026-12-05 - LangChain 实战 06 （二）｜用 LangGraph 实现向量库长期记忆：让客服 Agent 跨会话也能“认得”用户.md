---
source_url: "https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484462&idx=1&sn=4be3616e62b7590341ca4417754976f3&chksm=f0cbbb1dc7bc320baa95c21a950d6faaac6b9ae2ed2673a598cf5fd3524a6b861642b11566c9"
title: "LangChain 实战 06 （二）｜用 LangGraph 实现向量库长期记忆：让客服 Agent 跨会话也能“认得”用户"
account: "AI全栈拾光"
published_at: "2026-12-05 09:06:00"
saved_at: "2026-12-16 09:19:02"
sync_id: "art_76b911192454446696d5569661682751"
parse_status: "ok"
---

# LangChain 实战 06 （二）｜用 LangGraph 实现向量库长期记忆：让客服 Agent 跨会话也能“认得”用户

AI全栈转型·核心能力进阶篇·长短记忆落地

接上篇，咱们讲了滑动窗口短期记忆，解决了单次对话里上下文太长的问题。但它有个硬伤：对话一关，记忆就清零了。用户下次再来，又得从头介绍一遍自己的情况，体验特别差。

继续讲第二层：向量库长期记忆。让用户的历史信息跨会话保留，下次再来，Agent 一查就知道他之前问过什么、有什么偏好。

## 一、为什么需要长期记忆？

先讲个真实场景：

用户上周咨询过 A 商品的退换货政策，这周再来问“我上次看的那个商品现在能下单了吗”。

如果只有短期记忆，Agent 完全懵，不知道“上次看的”是哪个；

如果有长期记忆，它能检索到用户的历史对话，知道指的是 A 商品，直接就能接上话题。

这就是长期记忆的价值：跨会话保留用户信息，让对话有延续感，而不是每次都从零开始。

## 二、核心思路：记忆版的 RAG

说穿了一点都不玄乎，本质就是记忆版的 RAG。

咱们之前讲知识库 RAG，是从文档库里搜相关内容；长期记忆，就是从历史对话库里搜相关内容。

完整流程四步走：

- 存 ：每轮对话结束后，把关键信息提取出来，存入向量库；
- 检 ：用户新提问时，先去向量库检索和当前问题相关的历史记忆；
- 注 ：把检索到的历史记忆，拼到上下文里一起给模型；
- 更 ：本轮对话结束后，再把新的关键信息更新回记忆库。

和知识库 RAG 唯一的区别就是：存的不是文档，是用户的历史对话和关键信息。检索的时候也会按用户 ID 过滤，只搜当前用户自己的记忆。

![](附件资源/LangChain%20实战%2006%20（二）｜用%20LangGraph%20实现向量库长期记忆：让客服%20Agent%20跨会话也能“认得”用户/img_1.png)

## 三、怎么落地？两个节点就搞定

在咱们的 LangGraph 流程里，加两个节点就行：一个开头的记忆检索节点，一个结尾的记忆写入节点。

### 第一步：准备用户记忆向量库

还是用咱们之前 RAG 用过的 Chroma，单独建一个用户记忆库，每条记忆都带上 user_id 元数据。

```javascript
from langchain_chroma importChroma
from langchain_openai importOpenAIEmbeddings

memory_store = Chroma(
    collection_name="user_memory",
    embedding_function=OpenAIEmbeddings(),
    persist_directory="./user_memory_db"
)
```

### 第二步：对话开头——检索历史记忆

在入口节点后面加一个记忆检索节点，根据用户 ID 和当前问题，召回相关历史：

```python
def memory_retrieve_node(state: CustomerServiceState):
    """检索用户历史记忆"""
    user_id = state.get("user_id", "default")
    query = state["user_question"]

    # 只在当前用户的记忆里检索，取最相关的3条
    docs = memory_store.similarity_search(
        query,
        k=3,
        filter={"user_id": user_id}
    )

    memory_text = "\n".join([doc.page_content for doc in docs])
    return {"user_memory": memory_text}
```

然后把召回的记忆拼到提示词里，模型就能看到历史信息了。

### 第三步：对话结束——写入新记忆

在结束节点前加一个记忆提取+写入节点，别整段存，先提取关键信息再存：

```python
def memory_save_node(state: CustomerServiceState):
    """提取关键信息，存入记忆库"""
    user_id = state.get("user_id", "default")

    # 让模型从本轮对话里提取关键记忆点
    prompt = ChatPromptTemplate.from_template("""
    从下面对话中提取3条以内关键信息，简洁记录。
    用户问题：{question}
    回答：{answer}
    """)

    chain = prompt | llm
    memory_content = chain.invoke({
        "question": state["user_question"],
        "answer": state["final_answer"]
    }).content

    # 存入向量库，带上用户ID
    memory_store.add_texts(
        [memory_content],
        metadatas=[{"user_id": user_id}]
    )

    return {}
```

## 四、重点：不是什么都要存

很多人做长期记忆的误区：把每一句对话都原封不动存进去。

结果就是记忆库里噪音特别多，检索出来一堆没用的闲聊内容，反而干扰正常回答。

我的原则：只存事实，不存废话。

- 值得存：用户偏好、订单信息、历史约定、特殊诉求；
- 不用存：寒暄闲聊、临时问题、重复内容。

存之前让模型提取一遍关键信息再存，比原封不动存整段对话效果好得多。

## 五、踩坑提醒

- 一定要按用户ID过滤 ：不然会把别人的记忆搜出来，串台就尴尬了；
- 召回条数别太多 ：3条左右足够，太多反而稀释当前问题；
- 定期清理过期记忆 ：过时的信息、失效的订单信息，该清就清，不然老信息会捣乱。

## 结尾

到这里，短期记忆 + 长期记忆的组合就搭好了。单次对话靠滑动窗口控长度，跨会话靠向量库召回历史。

但还有一类信息特别重要——比如用户的身份、核心偏好、固定规则，它们不能被挤走，也不能靠检索碰运气。

下一篇咱们就讲第三层：用户画像置顶。把最核心的信息钉死在系统提示最前面，永远不会丢，记忆体系就完整了。

我会持续分享 AI 转型相关学习内容，如果感兴趣，可以点赞 + 关注我。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzYzOTkzNzExNg%3D%3D&mid=2247484462&idx=1&sn=4be3616e62b7590341ca4417754976f3&chksm=f0cbbb1dc7bc320baa95c21a950d6faaac6b9ae2ed2673a598cf5fd3524a6b861642b11566c9
