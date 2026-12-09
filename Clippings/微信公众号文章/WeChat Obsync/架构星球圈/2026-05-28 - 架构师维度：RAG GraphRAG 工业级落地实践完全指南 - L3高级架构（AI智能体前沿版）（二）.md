---
source_url: "https://mp.weixin.qq.com/s?__biz=MzIwMTI1MDU3MQ%3D%3D&mid=2247484498&idx=1&sn=90e7d8b4f9798a81f1f10d6f491e7525&chksm=96f18636a1860f206bdba815ee3381b42d7bbb63a48fc5c3d519f6c65f6f0737a6dbe034f4f2"
title: "架构师维度：RAG GraphRAG 工业级落地实践完全指南 - L3高级架构（AI智能体前沿版）（二）"
account: "架构星球圈"
published_at: "2026-05-28 07:00:00"
saved_at: "2026-12-02 14:33:46"
sync_id: "art_f03962c9e5f1484d8814ac73902b55f2"
parse_status: "ok"
---

# 架构师维度：RAG GraphRAG 工业级落地实践完全指南 - L3高级架构（AI智能体前沿版）（二）

## 📖 目录

- 第一章：L3前沿架构总览与AI范式变革
- 1.1 核心定位：AI Native知识中枢
- 1.2 L2→L3能力跃迁矩阵
- 1.3 GraphRAG底层原理深度剖析
- 1.4 技术栈选型与前沿对比
- 1.5 架构演进路线图

- 第二章：GraphRAG混合检索引擎
- 2.1 知识图谱自动构建
- 2.2 实体关系抽取与消歧
- 2.3 图遍历检索算法
- 2.4 图向量融合策略

- 第三章：多模态深度理解系统
- 3.1 表格智能解析
- 3.2 图表视觉理解
- 3.3 版面分析与结构化
- 3.4 多模态嵌入对齐

- 第四章：AI Agent自主推理引擎
- 4.1 Agent架构设计模式
- 4.2 任务编排与工作流
- 4.3 工具调用与执行
- 4.4 自主规划与反思

- 第五章：知识价值量化与智能治理
- 5.1 使用统计分析体系
- 5.2 知识质量评估模型
- 5.3 智能推荐与冷启动
- 5.4 成本核算与ROI追踪

- 第六章：分布式模型服务化
- 6.1 模型推理优化
- 6.2 GPU集群调度
- 6.3 模型热更新与AB测试
- 6.4 多模型协作框架

- 第七章：生产级高可用部署
- 7.1 Kubernetes GPU调度
- 7.2 多活容灾架构
- 7.3 可观测性体系
- 7.4 安全合规增强

- 第八章：性能调优与前沿故障排查
- 8.1 分布式系统性能基线
- 8.2 GraphRAG专项调优
- 8.3 Agent系统稳定性保障
- 8.4 前沿故障案例库

- 附录：OpenAI/Microsoft/Google业界对标

## 第一章：L3前沿架构总览与AI范式变革

### 1.1 核心定位：AI Native知识中枢

#### 1.1.1 L3 vs L2 范式跃迁

```
┌─────────────────────────────────────────────────────────────────────┐
│                    RAG架构三代演进 (L1 → L2 → L3)                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  L1: 工具化 (Tool)          L2: 平台化 (Platform)     L3: 智能体    │
│  ┌─────────┐               ┌─────────┐              (Agent)        │
│  │ 被动问答  │    ────►      │ 企业就绪  │   ────►      ┌─────────┐  │
│  │ 单路检索  │               │ 权限隔离  │              │ 自主推理  │  │
│  │ 手动运维  │               │ 审计日志  │              │ 多模态   │  │
│  └─────────┘               └─────────┘              │ 知识自治  │  │
│                                                     └─────────┘  │
│                                                                     │
│  核心变化：                                                          │
│  • 检索方式: 向量相似度 ──► 混合检索 ──► GraphRAG(图+向量+语义)      │
│  • 数据形态: 纯文本 ──► 结构化文档 ──► 多模态(图/表/音/视频)         │
│  • 交互模式: 一问一答 ──► 对话式 ──► Agent任务驱动                   │
│  • 治理方式: 人工审核 ──► 工作流审批 ──► AI自治+人机协同             │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### 1.1.2 L3核心价值主张

| 维度 | L2 企业版 | ** L3 AI智能体版 ** | 业务价值 |
| --- | --- | --- | --- |
| ** 检索准确率 ** | 85% (混合检索) | ** 92%+ (GraphRAG) ** | 复杂问题回答提升40% |
| ** 多模态支持 ** | 文本为主 | ** 图文表全支持 ** | 财务报表/技术图纸可直接查询 |
| ** 交互体验 ** | 被动问答 | ** Agent主动服务 ** | 从"搜答案"到"解决问题" |
| ** 知识治理 ** | 人工审核流 | ** AI辅助+自动化 ** | 运维成本降低60% |
| ** 决策支持 ** | 信息检索 | ** 推理+建议+行动 ** | 支撑战略决策场景 |
| ** 创新场景 ** | FAQ/制度查询 | ** 代码生成/方案设计/风险预警 ** | 开拓高价值AI应用 |

### 1.2 L2→L3 能力跃迁矩阵

| 能力域 | L2 成熟度 | ** L3 目标状态 ** | 关键技术突破 |
| --- | --- | --- | --- |
| ** 检索架构 ** | BM25+Vector双路 | ** GraphRAG三路融合 ** | 知识图谱+社区发现+图遍历 |
| ** 数据理解 ** | 文本切片 | ** 多模态语义理解 ** | LayoutLMv3 + Table Transformer + CLIP |
| ** 推理能力 ** | Prompt模板 | ** Agent自主规划 ** | ReAct + Plan-and-Execute + Tool Use |
| ** 知识治理 ** | 人工审核 | ** AI辅助治理 ** | 质量评分 + 自动标记 + 异常检测 |
| ** 价值度量 ** | 基础统计 | ** 全链路量化 ** | 使用热度 + 成本追踪 + ROI建模 |
| ** 模型服务 ** | 单模型部署 | ** 多模型编排 ** | vLLM + Triton + Model Router |
| ** 扩展性 ** | 垂直扩展 | ** 水平弹性 ** | K8s GPU池化 + Serverless推理 |

### 1.3 GraphRAG 底层原理深度剖析

#### 1.3.1 为什么需要GraphRAG？

**传统RAG的根本缺陷：**

```
# 问题示例：跨文档复杂推理
用户问题："张三在2024年Q1负责的项目中，
         涉及哪些供应商？这些供应商的合同金额总和是多少？"

传统RAG失败原因：
❌问题涉及多个实体（张三、项目、供应商、合同）
❌需要跨多个文档关联（项目文档 + 供应商列表 + 合同记录）
❌要求多跳推理（人→项目→供应商→合同→金额）
❌向量相似度无法捕捉这种结构性关系

GraphRAG解决方案：
✅实体识别：提取[张三]、[项目A/B/C]、[供应商X/Y/Z]、[合同123]
✅关系构建：(张三)-[负责]->(项目A)-[采购自]->(供应商X)-[签订]->(合同001)
✅图遍历：从"张三"出发，沿关系路径遍历到目标实体
✅结构化答案：返回完整的实体关系子图 + 数值聚合结果
```

#### 1.3.2 GraphRAG核心原理

```
┌─────────────────────────────────────────────────────────────────┐
│                    GraphRAG 工作流程                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  输入文档集                  知识图谱                     检索增强  │
│  ┌──────┐                 ┌───────┐                    ┌─────┐  │
│  │ Doc1 │───►            │       │                    │     │  │
│  │ Doc2 │   知识抽取     │  KG   │──图遍历──►         │LLM  │  │
│  │ Doc3 │───►            │       │         子图        │     │  │
│  └──────┘                 └───────┘                    └─────┘  │
│     │                         │                          │     │
│     ▼                         ▼                          ▼     │
│  向量索引                  图索引                     融合上下文  │
│                                                                 │
│  三路召回：                                                       │
│  1️⃣ 向量检索：语义相似片段（传统RAG）                             │
│  2️⃣ 图检索：结构化实体关系路径                                    │
│  3️⃣ 社区发现：Leiden/Louvain主题聚类                             │
│                                                                 │
│  融合输出：向量上下文 + 图结构化信息 → LLM生成精准答案            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

#### 1.3.3 Microsoft GraphRAG官方实现解析

**核心技术组件：**

```
# Microsoft GraphRAG Index Pipeline (简化版)
from graphrag.index import Pipeline
from graphrag.query import LocalSearch, GlobalSearch

# Stage 1: 文本→实体/关系/声明抽取
pipeline = Pipeline(
    steps=[
        "text_splitting",           # 智能分块
        "entity_extraction",        # LLM抽取实体 (GPT-4o)
        "relationship_extraction",  # LLM抽取关系
        "claim_extraction",        # 抽取事实声明
        "community_detection",      # Leiden社区发现
        "summarization",            # 社区摘要生成
    ]
)

# Stage 2: 检索时两种模式
# Local Search: 针对性检索（类似传统RAG但增强）
local_search = LocalSearch(
    index_path="./output/ragtest",
    model="gpt-4o",
    response_type="Multiple Paragraphs"
)

# Global Search: 全局搜索（利用社区摘要）
global_search = GlobalSearch(
    index_path="./output/ragtest",
    model="gpt-4o",
    community_level=2  # 搜索层级深度
)

# 使用示例
result = local_search.search("公司的核心竞争优势是什么？")
# 返回：
# {
#   "response": "基于知识图谱分析...",
#   "context_data": { "entities": [...], "relationships": [...] },
#   "context_text": "相关实体: [竞争对手A], 关系: [市场份额30%]..."
# }
```

**关键参数解读：**

| 参数 | 推荐值 | 影响因素 |
| --- | --- | --- |
|  `chunk_size`  | 600-1200 tokens | 文档类型（技术文档偏大） |
|  `chunk_overlap`  | 100 tokens | 保证语义连续性 |
|  `entity_types`  | 组织/人员/地点/产品/事件 | 业务领域定制 |
|  `max_gleanings`  | 1 (生产环境) | LLM抽取轮次（成本vs质量权衡） |
|  `community_level`  | 0-2 | 检索范围（0=本地，2=全局） |
|  `leiden_resolution`  | 0.8-1.2 | 社区粒度（越小社区越多） |

### 1.4 技术栈选型与前沿对比

#### 1.4.1 L3完整技术栈

```
# l3-tech-stack.yaml
version: "3.0"

graph_construction:
  # 方案A: Microsoft GraphRAG (推荐生产环境)
  microsoft_graphrag:
    version: "0.4.0"
    llm_backend: "azure_openai_gpt4o"  # 或本地部署
    embedding_model: "text-embedding-3-large"
    database: "lancedb"  # 轻量级图存储

  # 方案B: LightKGI (轻量级替代)
  lightkgi:
    entity_extraction: "GLM-4-Flash"  # 国产免费
    relation_extraction: "Rule-based + LLM"
    storage: "Neo4j Community"

multimodal_understanding:
  table_parsing:
    primary: "Table Transformer (Microsoft)"  # 表格结构识别
    fallback: "Camelot + PDFPlumber"  # 传统方法

  layout_analysis:
    primary: "LayoutLMv3 (Microsoft)"  # 版面分析SOTA
    alternative: "PaddleOCR PP-StructureV2"  # 国产替代

  chart_understanding:
    primary: "Deplot (Google)"  # 图表转文本
    custom: "Matplotlib + GPT-4V"  # 渲染后视觉理解

  vision_embedding:
    primary: "CLIP ViT-L/14 (OpenAI)"  # 图文对齐嵌入
    chinese_optimized: "Chinese-CLIP"  # 中文优化

agent_framework:
  orchestration:
    primary: "LangGraph (LangChain)"  # 有状态工作流
    alternative: "CrewAI"  # 多Agent协作

  reasoning:
    pattern: "ReAct + Plan-and-Execute"  # 推理模式
    reflection: "Self-Reflection with Critic"  # 自我反思

  tool_use:
    framework: "LangChain Tools + Custom Tools"
    examples:
      - knowledge_retrieval_tool
      - data_query_tool
      - code_execution_tool
      - web_search_tool

model_serving:
  inference_server:
    primary: "vLLM (Continuous Batching)"  # LLM推理加速
    multimodal: "Triton Inference Server"  # 多模型服务

  gpu_scheduling:
    orchestrator: "Kubernetes + NVIDIA GPU Operator"
    pooling: "TGI (Text Generation Inference)"  # GPU共享

knowledge_quantification:
  analytics:
    backend: "ClickHouse + Grafana"  # 时序分析
    tracking: "OpenTelemetry + Jaeger"  # 全链路追踪

  ml_pipeline:
    quality_scoring: "LightGBM"  # 知识质量预测
    recommendation: "Collaborative Filtering + Content-based"

infrastructure:
  container: "Docker + Kubernetes (K3s for edge)"
  message_queue: "Apache Kafka (事件驱动)"
  cache: "Redis Cluster + Dragonfly"  # 高性能缓存
  vector_db: "Milvus Distributed (已从L2继承)"
  graph_db: "Neo4j / NebulaGraph (国产)"
  monitoring: "Prometheus + Grafana + Alertmanager"
```

#### 1.4.2 关键技术决策对比

| 技术选型 | 方案A (国际主流) | 方案B (国产替代) | 推荐场景 |
| --- | --- | --- | --- |
| ** 知识图谱构建 ** | MS GraphRAG + Azure OpenAI | LightKGI + GLM-4/DeepSeek | 数据安全要求高选B |
| ** 表格解析 ** | Table Transformer | PaddleOCR PP-Structure | 中文表格选B |
| ** 版面分析 ** | LayoutLMv3 | PaddleOCR Layout | 国内部署选B |
| ** Agent框架 ** | LangGraph | AutoGen (微软) | 复杂工作流选A |
| ** LLM推理 ** | vLLM + Llama3-70B | DeepSeek-V2 + TensorRT-LLM | 成本敏感选B |
| ** 图数据库 ** | Neo4j | NebulaGraph | 大规模选B |
| ** 时序分析 ** | ClickHouse | Doris | OLAP需求强选B |

### 1.5 架构演进路线图

#### 1.5.1 L2→L3 分阶段迁移计划

```
Phase 1: GraphRAG基础 (Week 1-4) ████████████░░░░░░░░░░░░░░ 40%
├── 知识图谱构建Pipeline上线
├── 实体/关系抽取调优（准确率>85%）
└── Local Search集成验证

Phase 2: 多模态增强 (Week 5-8) ░░░░░░░░░░░░░░░░░░░░░░░░░ 0%
├── 表格/图表解析器接入
├── 版面分析Pipeline集成
└── 多模态嵌入索引构建

Phase 3: Agent智能化 (Week 9-12) ░░░░░░░░░░░░░░░░░░░░░░░░░ 0%
├── ReAct Agent基础框架搭建
├── 工具链开发（检索/查询/代码执行）
└── 自主规划与反思机制实现

Phase 4: 治理与优化 (Week 13-16) ░░░░░░░░░░░░░░░░░░░░░░░░░ 0%
├── 知识价值量化系统上线
├── A/B测试框架搭建
└── 全链路监控告警完善
```

#### 1.5.2 投入产出预期

| 阶段 | 投入成本 | 核心收益 | ROI周期 |
| --- | --- | --- | --- |
| Phase 1 | 2人月 + API费用$5000 | 复杂问题准确率+25% | 2个月 |
| Phase 2 | 3人月 + GPU服务器 | 新增文档类型支持 | 3个月 |
| Phase 3 | 4人月 | 自动化率+50%，人力节省 | 4个月 |
| Phase 4 | 2人月 | 决策数据支撑 | 持续 |

## 第二章：GraphRAG 混合检索引擎

### 2.1 知识图谱自动构建

#### 2.1.1 架构设计

```
"""
GraphRAG知识图谱构建Pipeline
生产级实现：支持增量更新、并行处理、质量校验
"""

import asyncio
from dataclasses import dataclass, field
from typing import List, Dict, Optional, AsyncGenerator
from enum import Enum
import hashlib
import json
from datetime import datetime

# 第三方库
import networkx as nx
from neo4j import AsyncGraphDatabase
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from tqdm.asyncio import tqdm

class EntityType(Enum):
    """业务领域实体类型（可定制）"""
    PERSON = "person"           # 人员
    ORGANIZATION = "organization"  # 组织
    PRODUCT = "product"         # 产品
    PROJECT = "project"         # 项目
    TECHNOLOGY = "technology"   # 技术
    LOCATION = "location"       # 地点
    EVENT = "event"             # 事件
    CONCEPT = "concept"         # 概念
    DOCUMENT = "document"       # 文档（特殊节点）

@dataclass
class Entity:
    """知识图谱实体节点"""
    id: str                      # 唯一标识 (hash)
    name: str                    # 显示名称
    type: EntityType             # 实体类型
    description: str = ""        # 描述
    source_document: str = ""    # 来源文档ID
    confidence: float = 1.0      # 置信度 (0-1)
    metadata: Dict = field(default_factory=dict)

    def to_dict(self) -> Dict:
        return {
            "id": self.id,
            "name": self.name,
            "type": self.type.value,
            "description": self.description,
            "source_document": self.source_document,
            "confidence": self.confidence,
            "metadata": self.metadata,
            "created_at": datetime.now().isoformat()
        }

@dataclass
class Relationship:
    """知识图谱关系边"""
    source: str                  # 起始实体ID
    target: str                  # 目标实体ID
    relation_type: str           # 关系类型
    description: str = ""        # 关系描述
    weight: float = 1.0          # 关系权重
    source_document: str = ""    # 来源文档
    confidence: float = 1.0      # 置信度

    def to_dict(self) -> Dict:
        return {
            "source": self.source,
            "target": self.target,
            "relation_type": self.relation_type,
            "description": self.description,
            "weight": self.weight,
            "source_document": self.source_document,
            "confidence": self.confidence,
            "created_at": datetime.now().isoformat()
        }

class KnowledgeGraphBuilder:
    """
    生产级知识图谱构建器
    特性：
    - 并行文档处理
    - 增量更新（基于文档hash）
    - 实体消歧（同名实体合并）
    - 质量过滤（低置信度剔除）
    """

    def __init__(
        self,
        neo4j_uri: str = "bolt://localhost:7687",
        neo4j_user: str = "neo4j",
        neo4j_password: str = "password",
        openai_api_key: str = None,
        model_name: str = "gpt-4o-mini",  # 生产用gpt-4o，成本控制用mini
        batch_size: int = 10,  # 并行批处理大小
        min_confidence: float = 0.6,  # 最低置信度阈值
    ):
        self.driver = AsyncGraphDatabase.driver(
            neo4j_uri, auth=(neo4j_user, neo4j_password)
        )

        self.llm = ChatOpenAI(
            api_key=openai_api_key,
            model=model_name,
            temperature=0,  # 确保抽取确定性
            max_tokens=2000
        )

        self.batch_size = batch_size
        self.min_confidence = min_confidence

        # 缓存已处理文档（用于增量更新）
        self.processed_docs_cache: Dict[str, str] = {}  # doc_id -> hash

    async def initialize_schema(self):
        """初始化Neo4j图数据库Schema（约束+索引）"""
        async with self.driver.session() as session:
            # 创建唯一约束
            await session.run("""
                CREATE CONSTRAINT entity_id IF NOT EXISTS
                FOR (e:Entity) REQUIRE e.id IS UNIQUE
            """)

            await session.run("""
                CREATE CONSTRAINT document_id IF NOT EXISTS
                FOR (d:Document) REQUIRE d.id IS UNIQUE
            """)

            # 创建索引加速查询
            await session.run("""
                CREATE INDEX entity_name_idx IF NOT EXISTS
                FOR (e:Entity) ON (e.name)
            """)

            await session.run("""
                CREATE INDEX entity_type_idx IF NOT EXISTS
                FOR (e:Entity) ON (e.type)
            """)

            print("✅ Neo4j Schema初始化完成")

    async def _extract_entities_and_relations(
        self,
        text: str,
        document_id: str
    ) -> tuple[List[Entity], List[Relationship]]:
        """
        使用LLM从文本中抽取实体和关系
        采用Few-Shot Prompting提高准确性
        """

        extraction_prompt = ChatPromptTemplate.from_messages([
            ("system", """你是一个专业的知识抽取专家。请从给定的中文文本中：

1. 提取所有重要实体（人员、组织、产品、项目、技术、地点、事件、概念）
2. 识别实体之间的关系

要求：
- 只提取明确提及的实体，不要推测
- 关系必须有文本依据
- 为每个实体和关系提供置信度（0.0-1.0）
- 实体名称使用原文中的确切表述

输出JSON格式：
{
  "entities": [
    {"name": "实体名", "type": "类型", "description": "简短描述", "confidence": 0.95}
  ],
  "relationships": [
    {"source": "源实体名", "target": "目标实体名", "relation_type": "关系类型", "description": "描述", "confidence": 0.9}
  ]
}"""),
            ("user", "文档内容：\n{text}\n\n请进行知识抽取：")
        ])

        chain = extraction_prompt | self.llm

        try:
            response = await chain.ainvoke({"text": text})

            # 解析LLM响应
            content = response.content.strip()
            if content.startswith("```"):
                content = content.split("\n", 1)[1].rsplit("```", 1)[0]

            data = json.loads(content)

            entities = []
            for e in data.get("entities", []):
                entity = Entity(
                    id=self._generate_entity_id(e["name"], e["type"]),
                    name=e["name"],
                    type=EntityType(e["type"]),
                    description=e.get("description", ""),
                    source_document=document_id,
                    confidence=float(e.get("confidence", 0.8))
                )
                if entity.confidence >= self.min_confidence:
                    entities.append(entity)

            relationships = []
            for r in data.get("relationships", []):
                rel = Relationship(
                    source=self._generate_entity_id(r["source"], ""),  # 后续匹配
                    target=self._generate_entity_id(r["target"], ""),
                    relation_type=r["relation_type"],
                    description=r.get("description", ""),
                    source_document=document_id,
                    confidence=float(r.get("confidence", 0.8))
                )
                if rel.confidence >= self.min_confidence:
                    relationships.append(rel)

            return entities, relationships

        except Exception as e:
            print(f"❌ LLM抽取失败: {e}")
            return [], []

    def _generate_entity_id(self, name: str, type_hint: str = "") -> str:
        """生成确定性的实体ID（基于名称hash）"""
        raw = f"{name}:{type_hint}".lower().strip()
        return hashlib.md5(raw.encode()).hexdigest()[:16]

    async def process_documents(
        self,
        documents: List[Dict[str, str]],  # [{"id": "...", "text": "..."}]
        show_progress: bool = True
    ) -> Dict[str, any]:
        """
        批量处理文档并构建知识图谱
        支持增量更新：跳过未变更文档
        """
        stats = {
            "total_docs": len(documents),
            "processed": 0,
            "skipped_unchanged": 0,
            "total_entities": 0,
            "total_relationships": 0,
            "errors": []
        }

        # 过滤出需要处理的文档（增量更新）
        docs_to_process = []
        for doc in documents:
            doc_hash = hashlib.sha256(doc["text"].encode()).hexdigest()
            cached_hash = self.processed_docs_cache.get(doc["id"])

            if cached_hash == doc_hash:
                stats["skipped_unchanged"] += 1
                continue

            docs_to_process.append((doc, doc_hash))

        # 并行处理
        iterator = tqdm(docs_to_process, desc="构建知识图谱") if show_progress else docs_to_process

        for result in asyncio.as_completed([self._process_single(doc_tuple) for doc_tuple in docs_to_process]):
            try:
                doc, entities, relations = await result
                stats["processed"] += 1
                stats["total_entities"] += len(entities)
                stats["total_relationships"] += len(relations)

                # 写入Neo4j
                await self._persist_to_neo4j(entities, relations, doc["id"])

                # 更新缓存
                self.processed_docs_cache[doc["id"]] = doc_hash

            except Exception as e:
                stats["errors"].append(str(e))

        print(f"\n📊知识图谱构建统计:")
        print(f"   总文档: {stats['total_docs']}")
        print(f"   已处理: {stats['processed']} (新增/更新)")
        print(f"   跳过未变: {stats['skipped_unchanged']}")
        print(f"   实体数: {stats['total_entities']}")
        print(f"   关系数: {stats['total_relationships']}")
        print(f"   错误数: {len(stats['errors'])}")

        return stats

    async def _process_single(self, doc_tuple):
        """处理单个文档"""
        doc, doc_hash = doc_tuple
        entities, rels = await self._extract_entities_and_relations(doc["text"], doc["id"])
        return (doc, entities, rels)

    async def _persist_to_neo4j(
        self,
        entities: List[Entity],
        relationships: List[Relationship],
        document_id: str
    ):
        """持久化到Neo4j（使用MERGE实现Upsert）"""
        async with self.driver.session() as session:
            # 创建/更新文档节点
            await session.run("""
                MERGE (d:Document {id: $doc_id})
                SET d.last_updated = datetime()
            """, doc_id=document_id)

            # 批量创建实体（MERGE避免重复）
            for entity in entities:
                await session.run("""
                    MERGE (e:Entity {id: $id})
                    SET e.name = $name,
                        e.type = $type,
                        e.description = $description,
                        e.confidence = $confidence,
                        e.last_seen = datetime()
                    WITH e
                    MATCH (d:Document {id: $doc_id})
                    MERGE (e)-[:FROM_DOCUMENT]->(d)
                """, id=entity.id, name=entity.name, type=entity.type.value,
                    description=entity.description, confidence=entity.confidence,
                    doc_id=document_id)

            # 创建关系（通过名称匹配实体ID）
            for rel in relationships:
                await session.run("""
                    MATCH (s:Entity {id: $source})
                    MATCH (t:Entity {id: $target})
                    MERGE (s)-[r:`'+rel.relation_type.replace(' ', '_').upper()+`']->(t)
                    SET r.description = $description,
                        r.weight = $weight,
                        r.confidence = $confidence,
                        r.source_doc = $doc_id,
                        r.updated_at = datetime()
                """, source=rel.source, target=rel.target,
                    description=rel.description, weight=rel.weight,
                    confidence=rel.confidence, doc_id=document_id)

    async def get_graph_statistics(self) -> Dict:
        """获取图谱统计信息"""
        async with self.driver.session() as session:
            result = await session.run("""
                CALL db.info() YIELD nodeCount, relationshipCount
                RETURN nodeCount, relationshipCount
            """)
            record = await record.single()
            return {
                "node_count": record["nodeCount"],
                "edge_count": record["relationshipCount"]
            }

    async def close(self):
        """关闭连接"""
        await self.driver.close()

# ==================== 使用示例 ====================

async def main():
    builder = KnowledgeGraphBuilder(
        neo4j_uri="bolt://neo4j:7687",
        neo4j_user="neo4j",
        neo4j_password="your_password",
        openai_api_key="sk-xxx",
        model_name="gpt-4o-mini",  # 成本优化
        batch_size=5
    )

    try:
        # 初始化Schema
        await builder.initialize_schema()

        # 示例文档集
        documents = [
            {
                "id": "doc_001",
                "text": """阿里巴巴集团成立于1999年，由马云创立。公司总部位于杭州。
                         张勇于2019年接任阿里巴巴集团CEO职务。公司核心业务包括淘宝、天猫、阿里云等。
                         阿里云是亚太地区领先的云计算服务商，市场份额超过30%。"""
            },
            {
                "id": "doc_002",
                "text": """腾讯公司成立于1998年，总部位于深圳。马化腾是腾讯的创始人兼CEO。
                        腾讯的核心产品包括微信、QQ、腾讯游戏等。微信月活跃用户超过13亿。
                        腾讯云在国内云计算市场排名第二，仅次于阿里云。"""
            }
        ]

        # 构建知识图谱
        stats = await builder.process_documents(documents)

        # 查询统计
        graph_stats = await builder.get_graph_statistics()
        print(f"\n📈图谱规模: {graph_stats['node_count']} 节点, {graph_stats['edge_count']} 条边")

    finally:
        await builder.close()

if __name__ == "__main__":
    asyncio.run(main())
```

#### 2.1.2 关键工程要点

**1. 实体消歧策略**

```
class EntityResolver:
    """实体消歧：解决同名实体问题"""

    def __init__(self, similarity_threshold: float = 0.85):
        self.threshold = similarity_threshold
        self.entity_cache: Dict[str, Entity] = {}

    def resolve(self, new_entity: Entity) -> Entity:
        """
        消歧逻辑：
        1. 精确匹配：相同名称+相同类型→同一实体
        2. 模糊匹配：编辑距离/语义相似度 > 阈值→合并
        3. 上下文约束：同一文档内的同名实体倾向合并
        """
        candidates = [
            e for e in self.entity_cache.values()
            if e.type == new_entity.type and
               self._name_similarity(e.name, new_entity.name) > self.threshold
        ]

        if candidates:
            # 选择最相似的候选实体
            best_match = max(candidates, key=lambda e: self._name_similarity(e.name, new_entity.name))
            # 更新描述（取更详细的）
            if len(new_entity.description) > len(best_match.description):
                best_match.description = new_entity.description
            return best_match

        # 新实体，加入缓存
        self.entity_cache[new_entity.id] = new_entity
        return new_entity

    @staticmethod
    def _name_similarity(name1: str, name2: str) -> float:
        """简单的字符级相似度（生产环境建议用Embedding）"""
        from difflib import SequenceMatcher
        return SequenceMatcher(None, name1.lower(), name2.lower()).ratio()
```

**2. 增量更新机制**

```
class IncrementalKGUpdater:
    """知识图谱增量更新管理器"""

    def __init__(self, state_file: str = "kg_state.json"):
        self.state_file = state_file
        self.state = self._load_state()

    def _load_state(self) -> Dict:
        """加载处理状态"""
        import os
        if os.path.exists(self.state_file):
            with open(self.state_file, 'r') as f:
                return json.load(f)
        return {"documents": {}, "last_run": None}

    def _save_state(self):
        """持久化状态"""
        self.state["last_run"] = datetime.now().isoformat()
        with open(self.state_file, 'w') as f:
            json.dump(self.state, f, indent=2, ensure_ascii=False)

    def needs_processing(self, doc_id: str, content_hash: str) -> bool:
        """判断文档是否需要重新处理"""
        last_hash = self.state["documents"].get(doc_id)
        return last_hash != content_hash

    def mark_processed(self, doc_id: str, content_hash: str):
        """标记文档已处理"""
        self.state["documents"][doc_id] = content_hash
        self._save_state()
```

### 2.2 实体关系抽取与消歧

#### 2.2.1 高质量Prompt模板

```
# prompts/kg_extraction_prompts.py

ENTITY_EXTRACTION_PROMPT = """你是一个专业的中文知识图谱构建专家。

## 任务
从给定文本中抽取结构化的实体和关系信息。

## 实体类型定义
{entity_type_definitions}

## 抽取规则
1. **完整性**：只抽取文本中明确提及的实体，禁止推断不存在的信息
2. **准确性**：实体名称必须与原文完全一致（包括括号注释）
3. **层次性**：优先抽取具体实体（如"张三"而非"某员工"）
4. **置信度**：明确表达时的置信度高，推测性表述时置信度低

## 输出格式（严格JSON）
```json
{
  "entities": [
    {
      "name": "实体原始名称",
      "type": "PERSON|ORGANIZATION|PRODUCT|PROJECT|TECHNOLOGY|LOCATION|EVENT|CONCEPT",
      "description": "基于原文的一句话描述（不超过50字）",
      "confidence": 0.0-1.0,
      "mentions": ["原文中出现的位置或上下文片段"]
    }
  ],
  "relationships": [
    {
      "source": "源实体名称（必须在entities中存在）",
      "target": "目标实体名称（必须在entities中存在）",
      "relation_type": "标准化的关系类型（如：WORKS_FOR、MANAGES、LOCATED_IN）",
      "description": "关系的详细说明（引用原文证据）",
      "confidence": 0.0-1.0,
      "temporal_scope": "时间范围（如有明确时间信息）"
    }
  ],
  "claims": [
    {
      "subject": "主体实体",
      "claim": "事实声明（完整句子）",
      "evidence": "原文证据片段",
      "confidence": 0.0-1.0
    }
  ]
}
```

## 待处理文本

## {text}

请严格按照上述格式输出JSON，不要添加任何额外解释。"""

RELATION_NORMALIZATION_RULES = {
# 职务关系
"担任.*(?:CEO|总经理|总监|负责人)": "HOLDS_POSITION",
"(?:接任|继任|升任)": "SUCCEEDS",
"负责|主管|牵头": "MANAGES",

```
# 组织关系
"属于|隶属于|是.*的一部分": "PART_OF",
"子公司|分公司": "SUBSIDIARY_OF",
"合作伙伴|战略合作": "PARTNERS_WITH",
"竞争对手": "COMPETES_WITH",

# 地理关系
"位于|坐落于|总部在": "LOCATED_IN",
"覆盖|服务范围包括": "OPERATES_IN",

# 产品关系
"推出|发布|上线": "PRODUCES",
"使用|采用|基于": "USES_TECHNOLOGY",
"替代|取代": "REPLACES",

# 时间关系
"成立于|创建于": "FOUNDED_ON",
"截至|截止到": "VALID_UNTIL",
```

}

# Few-Shot Examples（提升抽取准确性）

FEW_SHOT_EXAMPLE = """

## 示例

输入：马云于1999年在杭州创立了阿里巴巴集团，目前担任董事局主席。

输出：
{
"entities": [
{"name": "马云", "type": "PERSON", "description": "阿里巴巴创始人", "confidence": 0.99},
{"name": "阿里巴巴集团", "type": "ORGANIZATION", "description": "中国电商巨头", "confidence": 0.99},
{"name": "杭州", "type": "LOCATION", "description": "浙江省省会城市", "confidence": 0.98}
],
"relationships": [
{
"source": "马云",
"target": "阿里巴巴集团",
"relation_type": "FOUNDED",
"description": "于1999年创立该公司",
"confidence": 0.99,
"temporal_scope": "1999年至今"
},
{
"source": "阿里巴巴集团",
"target": "杭州",
"relation_type": "LOCATED_IN",
"description": "总部位于杭州",
"confidence": 0.97
}
]
}
"""

```
---

### 2.3 图遍历检索算法

#### 2.3.1 多跳检索实现

```python
# retrieval/graph_retriever.py

from typing import List, Dict, Optional, Tuple
from dataclasses import dataclass
from enum import Enum
import asyncio

from neo4j import AsyncGraphDatabase

class TraversalStrategy(Enum):
    """图遍历策略"""
    BFS = "bfs"                    # 广度优先（适合查找直接关联）
    DFS = "dfs"                    # 深度优先（适合深层关系链）
    PAGERANK = "pagerank"          # PageRank排序（找重要实体）
    COMMUNITY = "community"        # 社区发现（找主题聚类）
    SHORTEST_PATH = "shortest_path" # 最短路径（找两实体关系）

@dataclass
class GraphQueryResult:
    """图检索结果"""
    entities: List[Dict]
    relationships: List[Dict]
    paths: List[List[Dict]]        # 遍历路径
    subgraph: Dict                 # 子图结构
    relevance_score: float         # 相关性得分
    traversal_depth: int           # 实际遍历深度

class GraphRetriever:
    """
    知识图谱检索引擎
    支持多种遍历策略 + 多跳推理
    """

    def __init__(
        self,
        neo4j_uri: str = "bolt://localhost:7687",
        neo4j_user: str = "neo4j",
        neo4j_password: str = "password",
        default_max_depth: int = 3,  # 默认最大跳数
        default_top_k: int = 10,     # 默认返回实体数
    ):
        self.driver = AsyncGraphDatabase.driver(
            neo4j_uri, auth=(neo4j_user, neo4j_password)
        )
        self.default_max_depth = default_max_depth
        self.default_top_k = default_top_k

    async def query_by_entity_name(
        self,
        entity_name: str,
        strategy: TraversalStrategy = TraversalStrategy.BFS,
        max_depth: int = None,
        top_k: int = None,
        relation_filter: List[str] = None  # 关系类型过滤
    ) -> GraphQueryResult:
        """
        基于实体名称的图检索
        最常用的入口：用户提问中的关键词匹配实体
        """
        depth = max_depth or self.default_max_depth
        k = top_k or self.default_top_k

        async with self.driver.session() as session:
            # Step 1: 模糊匹配起始实体
            entity_result = await session.run("""
                MATCH (e:Entity)
                WHERE e.name CONTAINS $name
                RETURN e.id AS id, e.name AS name, e.type AS type,
                       e.description AS desc
                ORDER BY size($name) / size(e.name) DESC
                LIMIT 5
            """, name=entity_name)

            seed_entities = [record.data() for record in await entity_result.fetchall()]

            if not seed_entities:
                return GraphQueryResult(
                    entities=[], relationships=[], paths=[],
                    subgraph={}, relevance_score=0.0, traversal_depth=0
                )

            # Step 2: 根据策略选择遍历算法
            if strategy == TraversalStrategy.BFS:
                result = await self._bfs_traversal(
                    session, seed_entities[0]["id"], depth, k, relation_filter
                )
            elif strategy == TraversalStrategy.SHORTEST_PATH:
                result = await self._shortest_path_search(
                    session, entity_name, depth
                )
            elif strategy == TraversalStrategy.PAGERANK:
                result = await self._pagerank_search(
                    session, seed_entities, k
                )
            else:
                result = await self._bfs_traversal(
                    session, seed_entities[0]["id"], depth, k, relation_filter
                )

            return result

    async def _bfs_traversal(
        self,
        session,
        start_node_id: str,
        max_depth: int,
        top_k: int,
        relation_filter: List[str] = None
    ) -> GraphQueryResult:
        """
        广度优先遍历（BFS）
        适用场景：找到与起始实体相关的所有邻居
        """
        filter_clause = ""
        if relation_filter:
            types = "|".join(relation_filter)
            filter_clause = f"[r:{types}]"

        query = f"""
            MATCH path = (start:Entity {{id: $start_id}})-[{filter_clause}*1..$max_depth]-(neighbor)
            WITH neighbor, path, length(path) AS depth
            ORDER BY depth ASC, neighbor.confidence DESC
            LIMIT $top_k
            OPTIONAL MATCH (neighbor)-[r2]-(connected)
            WITH COLLECT(DISTINCT neighbor) AS entities,
                 COLLECT(DISTINCT r2) AS relationships,
                 COLLECT(path) AS paths
            RETURN entities, relationships, paths
        """

        result = await session.run(query, start_id=start_node_id,
                                   max_depth=max_depth, top_k=top_k)
        record = await record.single()

        entities = [dict(e) for e in record["entities"]]
        relationships = [dict(r) for r in record["relationships"]]
        paths = [dict(p) for p in record["paths"]]

        # 计算相关性得分（基于深度和置信度）
        relevance = self._calculate_relevance_score(entities, paths, max_depth)

        return GraphQueryResult(
            entities=entities,
            relationships=relationships,
            paths=paths,
            subgraph={"nodes": entities, "edges": relationships},
            relevance_score=relevance,
            traversal_depth=max(d["depth"] for d in paths) if paths else 0
        )

    async def multi_hop_reasoning(
        self,
        question: str,
        entities: List[str],  # 问题中提到的实体列表
        max_hops: int = 4
    ) -> Dict:
        """
        多跳推理：解决复杂的多步问题
        示例："张三负责的项目中，使用了哪些技术？这些技术的供应商是谁？"
        """
        async with self.driver.session() as session:
            results = {}

            for entity in entities:
                # 多跳路径查询
                hop_result = await session.run("""
                    MATCH path = (start:Entity)-[*1..$max_hops]-(end:Entity)
                    WHERE start.name CONTAINS $entity
                    UNWIND nodes(path) AS node
                    WITH DISTINCT node
                    WHERE node:Entity
                    RETURN node.name AS name, node.type AS type,
                           node.description AS description
                    ORDER BY node.confidence DESC
                    LIMIT 20
                """, entity=entity, max_hops=max_hops)

                hops = [record.data() for record in await hop_result.fetchall()]
                results[entity] = hops

            # 合并结果并去重
            all_entities = []
            seen = set()
            for entity_list in results.values():
                for e in entity_list:
                    if e["name"] not in seen:
                        seen.add(e["name"])
                        all_entities.append(e)

            return {
                "reasoning_paths": results,
                "merged_entities": all_entities[:15],
                "hop_count": max_hops
            }

    @staticmethod
    def _calculate_relevance_score(
        entities: List[Dict],
        paths: List[Dict],
        max_depth: int
    ) -> float:
        """
        综合相关性评分算法
        因素：
        - 平均遍历深度（越浅越相关）
        - 实体平均置信度
        - 路径多样性
        """
        if not entities:
            return 0.0

        avg_depth = sum(p.get("depth", 0) for p in paths) / len(paths) if paths else max_depth
        avg_confidence = sum(e.get("confidence", 0) for e in entities) / len(entities)
        path_diversity = len(set(tuple(sorted(p.get("nodes", []))) for p in paths)) / max(len(paths), 1)

        # 加权计算（深度权重更高）
        depth_score = 1 - (avg_depth / max_depth) * 0.5
        confidence_score = avg_confidence
        diversity_score = path_diversity

        final_score = (
            depth_score * 0.4 +
            confidence_score * 0.4 +
            diversity_score * 0.2
        )

        return round(final_score, 4)

    async def close(self):
        await self.driver.close()

# ==================== 使用示例 ====================

async def example_usage():
    retriever = GraphRetriever(
        neo4j_uri="bolt://localhost:7687",
        default_max_depth=3
    )

    try:
        # 场景1：查找"阿里巴巴"相关信息
        result = await retriever.query_by_entity_name(
            entity_name="阿里巴巴",
            strategy=TraversalStrategy.BFS,
            max_depth=2,
            top_k=10
        )

        print(f"找到 {len(result.entities)} 个相关实体")
        for entity in result.entities[:5]:
            print(f"  📌 [{entity['type']}] {entity['name']}: {entity.get('desc', '')}")

        # 场景2：多跳推理
        reasoning = await retriever.multi_hop_reasoning(
            question="张勇在阿里巴巴的角色是什么？他负责的业务有哪些？",
            entities=["张勇", "阿里巴巴"],
            max_hops=3
        )

        print(f"\n🔗 多跳推理结果:")
        for entity, hops in reasoning["reasoning_paths"].items():
            print(f"  从 '{entity}' 可到达 {len(hops)} 个实体")

    finally:
        await retriever.close()
```

#### 2.3.2 社区发现算法应用

```
# retrieval/community_detector.py

"""
Leiden/Louvain社区发现
用途：将知识图谱划分为主题社区，支持Global Search
"""

import networkx as nx
from typing import List, Dict, Tuple
import community as community_louvain  # python-louvain库

class CommunityDetector:
    """基于图聚类的社区发现"""

    def __init__(self, graph: nx.Graph):
        self.graph = graph
        self.partition = None
        self.community_summaries = {}

    def detect_communities(self, resolution: float = 1.0) -> Dict[int, List[str]]:
        """
        Leiden算法（优于Louvain，保证连通性）
        resolution: 分辨率参数（越大社区越小越多）
        """
        try:
            import leidenalg as la
            partition = la.find_partition(
                self.graph,
                la.ModularityVertexPartition,
                resolution_parameter=resolution
            )
            self.partition = {i: c for i, c in enumerate(partition)}
        except ImportError:
            # Fallback to Louvain
            print("⚠️ leidenalg未安装，回退到Louvain算法")
            self.partition = community_louvain.best_partition(
                self.graph, resolution=resolution
            )

        # 反转：community_id -> [node_ids]
        communities = {}
        for node, comm_id in self.partition.items():
            communities.setdefault(comm_id, []).append(node)

        return communities

    def get_community_summary(
        self,
        community_id: int,
        llm_client  # 用于生成社区摘要
    ) -> str:
        """获取社区的文本摘要（用于Global Search）"""
        if community_id in self.community_summaries:
            return self.community_summaries[community_id]

        # 获取社区内所有实体的信息
        nodes = [n for n, c in self.partition.items() if c == community_id]
        node_info = "\n".join([
            f"- {self.graph.nodes[n].get('name', n)} ({self.graph.nodes[n].get('type', 'unknown')})"
            for n in nodes[:20]  # 限制数量避免token超限
        ])

        prompt = f"""以下是一个知识图谱社区中的实体列表：
{node_info}

请用一句话概括这个社区的主题（不超过30字）："""

        summary = llm_client.generate(prompt)
        self.community_summaries[community_id] = summary
        return summary
```

### 2.4 图向量融合策略

#### 2.4.1 三路召回 + RRF融合

```
# retrieval/hybrid_fusion_v2.py

"""
L3级混合检索：向量 + 图 + 关键词三路召回
升级点：
- 加入图检索作为第三路
- 动态权重调整（基于查询类型）
- 结果去重（实体级别）
"""

from typing import List, Dict, Optional
from dataclasses import dataclass
from enum import Enum
import numpy as np

class QueryType(Enum):
    """查询类型自动分类"""
    FACTUAL = "factual"           # 事实性问题（"XXX是什么？"）
    RELATIONAL = "relational"     # 关系性问题（"XXX和YYY的关系？"）
    ANALYTICAL = "analytical"     # 分析性问题（"为什么...？"）
    PROCEDURAL = "procedural"     # 流程性问题（"如何...？"）
    EXPLORATORY = "exploratory"   # 探索性问题（"给我介绍..."）

@dataclass
class FusionResult:
    """融合后的最终结果"""
    items: List[Dict]             # 融合后的结果列表
    sources: Dict[str, float]     # 各路来源贡献度
    query_type: QueryType         # 检测到的查询类型
    fusion_method: str            # 使用的融合算法
    total_latency_ms: float       # 总耗时

class TripleFusionEngine:
    """
    三路融合检索引擎
    召回源：
    1. Vector Retrieval (Milvus) - 语义相似
    2. Keyword Retrieval (BM25) - 关键词精确
    3. Graph Retrieval (Neo4j) - 结构化关系
    """

    def __init__(
        self,
        vector_retriever,         # MilvusRetriever实例
        keyword_retriever,        # BM25Retriever实例
        graph_retriever,          # GraphRetriever实例
        reranker,                 # CrossEncoderReranker实例
        default_weights: Dict[str, float] = None
    ):
        self.vector = vector_retriever
        self.keyword = keyword_retriever
        self.graph = graph_retriever
        self.reranker = reranker

        # 不同查询类型的默认权重配置
        self.weights_config = {
            QueryType.FACTUAL: {"vector": 0.35, "keyword": 0.35, "graph": 0.30},
            QueryType.RELATIONAL: {"vector": 0.20, "keyword": 0.20, "graph": 0.60},
            QueryType.ANALYTICAL: {"vector": 0.45, "keyword": 0.25, "graph": 0.30},
            QueryType.PROCEDURAL: {"vector": 0.40, "keyword": 0.40, "graph": 0.20},
            QueryType.EXPLORATORY: {"vector": 0.50, "keyword": 0.25, "graph": 0.25},
        }

        self.default_weights = default_weights or {
            "vector": 0.4, "keyword": 0.3, "graph": 0.3
        }

    def classify_query(self, query: str) -> QueryType:
        """
        基于规则的查询类型分类
        （生产环境建议用轻量级分类模型）
        """
        factual_patterns = ["什么是", "谁是", "哪个", "多少", "定义"]
        relational_patterns = ["关系", "区别", "联系", "对比", "差异"]
        analytical_patterns = ["为什么", "原因", "影响", "趋势", "分析"]
        procedural_patterns = ["如何", "怎么", "步骤", "流程", "方法"]

        query_lower = query.lower()

        for pattern in relational_patterns:
            if pattern in query_lower:
                return QueryType.RELATIONAL

        for pattern in analytical_patterns:
            if pattern in query_lower:
                return QueryType.ANALYTICAL

        for pattern in procedural_patterns:
            if pattern in query_lower:
                return QueryType.PROCEDURAL

        for pattern in factual_patterns:
            if pattern in query_lower:
                return QueryType.FACTUAL

        return QueryType.EXPLORATORY

    async def search(
        self,
        query: str,
        top_k: int = 10,
        weights_override: Dict[str, float] = None
    ) -> FusionResult:
        """
        执行三路融合检索
        流程：
        1. 查询类型检测→动态调整权重
        2. 三路并行召回
        3. RRF融合 + 去重
        4. 重排序精排
        """
        import time
        start_time = time.time()

        # Step 1: 查询类型分类
        query_type = self.classify_query(query)
        weights = weights_override or self.weights_config.get(query_type, self.default_weights)

        print(f"🔍查询类型: {query_type.value}, 权重: {weights}")

        # Step 2: 三路并行召回
        vector_task = self.vector.search(query, top_k=top_k*2)
        keyword_task = self.keyword.search(query, top_k=top_k*2)
        graph_task = self._graph_search_wrapper(query, top_k=top_k*2)

        vec_results, kw_results, graph_results = await asyncio.gather(
            vector_task, keyword_task, graph_task, return_exceptions=True
        )

        # Step 3: RRF融合
        fused = self._rrf_fusion(
            vec_results if not isinstance(vec_results, Exception) else [],
            kw_results if not isinstance(kw_results, Exception) else [],
            graph_results if not isinstance(graph_results, Exception) else [],
            weights=weights,
            k=60  # RRF常数
        )

        # Step 4: 重排序（可选，耗时较大）
        if self.reranker and len(fused) > top_k:
            final_items = self.reranker.rerank(fused[:top_k*2], query, top_k=top_k)
        else:
            final_items = fused[:top_k]

        latency = (time.time() - start_time) * 1000

        return FusionResult(
            items=final_items,
            sources={
                "vector": len(vec_results) if not isinstance(vec_results, Exception) else 0,
                "keyword": len(kw_results) if not isinstance(kw_results, Exception) else 0,
                "graph": len(graph_results) if not isinstance(graph_results, Exception) else 0
            },
            query_type=query_type,
            fusion_method="RRF+Reranker",
            total_latency_ms=round(latency, 2)
        )

    async def _graph_search_wrapper(self, query: str, top_k: int) -> List[Dict]:
        """包装图检索为统一格式"""
        result = await self.graph.query_by_entity_name(
            entity_name=query.split()[0] if query else "",  # 取首词作为实体提示
            top_k=top_k
        )
        # 转换为统一格式
        return [
            {
                "content": f"{e['name']}: {e.get('desc', '')}",
                "metadata": {"source": "graph", "entity_type": e.get('type')},
                "score": result.relevance_score
            }
            for e in result.entities
        ]

    def _rrf_fusion(
        self,
        vec_results: List[Dict],
        kw_results: List[Dict],
        graph_results: List[Dict],
        weights: Dict[str, float],
        k: int = 60
    ) -> List[Dict]:
        """
        Reciprocal Rank Fusion（倒数排名融合）
        公式：score(d) = Σ w_i / (k + rank_i(d))
        """
        scores = {}
        all_results = []

        # 为每路结果计算RRF分数
        for idx, (results, source_key) in enumerate([
            (vec_results, "vector"),
            (kw_results, "keyword"),
            (graph_results, "graph")
        ]):
            weight = weights.get(source_key, 0.33)
            for rank, item in enumerate(results, 1):
                # 使用内容前缀去重
                dedup_key = item.get("content", "")[:100]
                if dedup_key not in scores:
                    scores[dedup_key] = {"item": item, "score": 0.0, "sources": set()}

                rrf_score = weight / (k + rank)
                scores[dedup_key]["score"] += rrf_score
                scores[dedup_key]["sources"].add(source_key)

        # 排序返回
        sorted_results = sorted(
            scores.values(),
            key=lambda x: x["score"],
            reverse=True
        )

        enriched = []
        for entry in sorted_results:
            item = entry["item"].copy()
            item["fusion_score"] = round(entry["score"], 4)
            item["matched_sources"] = list(entry["sources"])
            enriched.append(item)

        return enriched
```

## 第三章：多模态深度理解系统

### 3.1 表格智能解析

#### 3.1.1 Table Transformer集成

```
# multimodal/table_parser.py

"""
生产级表格解析引擎
支持：
- PDF表格检测与结构识别
- Excel/.csv直接读取
- HTML表格转换
- 表格语义理解（表头、数据类型推断）
"""

import pandas as pd
import numpy as np
from typing import List, Dict, Optional, Tuple
from dataclasses import dataclass
from pathlib import Path
import io
import json

# PDF表格提取
import pdfplumber
from camelot import read_pdf as camelot_read_pdf

# AI表格理解（可选）
try:
    from transformers import pipeline as tf_pipeline
    TABLE_TRANSFORMER_AVAILABLE = True
except ImportError:
    TABLE_TRANSFORMER_AVAILABLE = False

@dataclass
class TableCell:
    """单元格"""
    row: int
    col: int
    value: str
    cell_type: str = "data"  # header | data | merged | empty
    confidence: float = 1.0
    bbox: Tuple[float, float, float, float] = None  # 边界框 (x1,y1,x2,y2)

@dataclass
class ParsedTable:
    """解析后的表格对象"""
    table_id: str
    title: str = ""
    headers: List[str] = None
    data: pd.DataFrame = None
    rows: int = 0
    cols: int = 0
    metadata: Dict = None
    markdown: str = ""  # Markdown表示
    semantic_description: str = ""  # AI生成的表格摘要
    source_page: int = None

class AdvancedTableParser:
    """
    高级表格解析器
    策略模式：根据文件类型选择最优解析方案
    """

    def __init__(
        self,
        use_ai_enhancement: bool = False,  # 是否启用AI理解
        model_name: str = "microsoft/table-transformer-detection",
        ocr_language: str = "ch_sim"  # OCR语言
    ):
        self.use_ai = use_ai_enhancement

        if use_ai_enhancement and TABLE_TRANSFORMER_AVAILABLE:
            self.detection_pipe = tf_pipeline(
                "object-detection",
                model="microsoft/table-transformer-detection",
                device=-1  # CPU
            )
            self.recognition_pipe = tf_pipeline(
                "table-recognition",
                model="microsoft/table-transformer-structure-recognition-v1-all-public",
                device=-1
            )
        else:
            self.detection_pipe = None
            self.recognition_pipe = None

    def parse_from_pdf(
        self,
        pdf_path: str,
        pages: str = "all",  # "all" 或 "1,2,3"
        flavor: str = "stream"  # stream | lattice
    ) -> List[ParsedTable]:
        """
        PDF表格解析
        双引擎策略：pdfplumber(快速) + camelot(精确)
        """
        tables = []

        # Strategy 1: pdfplumber（速度快，适合简单表格）
        try:
            with pdfplumber.open(pdf_path) as pdf:
                page_nums = self._parse_pages(pages, len(pdf.pages))

                for page_num in page_nums:
                    page = pdf.pages[page_num]
                    extracted_tables = page.extract_tables(table_settings={
                        "vertical_strategy": "text",
                        "horizontal_strategy": "text",
                        "snap_tolerance": 3,
                    })

                    for idx, table_data in enumerate(extracted_tables):
                        parsed = self._convert_to_parsed_table(
                            table_data,
                            f"table_p{page_num}_{idx}",
                            source_page=page_num + 1
                        )
                        tables.append(parsed)

        except Exception as e:
            print(f"⚠️ pdfplumber解析失败: {e}，尝试camelot...")

        # Strategy 2: Camelot（精度高，适合复杂表格）
        if not tables or flavor == "lattice":
            try:
                camelot_tables = camelot_read_pdf(
                    pdf_path,
                    pages=pages,
                    flavor=flavor
                )

                for idx, ct_table in enumerate(camelot_tables):
                    df = ct_table.df
                    parsed = ParsedTable(
                        table_id=f"table_camelot_{idx}",
                        headers=df.iloc[0].tolist(),
                        data=df.iloc[1:].reset_index(drop=True),
                        rows=len(df) - 1,
                        cols=len(df.columns),
                        metadata={
                            "accuracy": ct_table.accuracy,
                            "whitespace": ct_table.whitespace,
                            "method": "camelot"
                        },
                        markdown=df.to_markdown(index=False),
                        source_page=ct_table.page if hasattr(ct_table, 'page') else None
                    )
                    tables.append(parsed)

            except Exception as e:
                print(f"⚠️ Camelot解析也失败: {e}")

        # AI增强：表格语义理解
        if self.use_ai and tables:
            tables = self._enhance_with_ai(tables)

        return tables

    def parse_from_excel(
        self,
        excel_path: str,
        sheet_name: str = None
    ) -> List[ParsedTable]:
        """Excel文件解析（最可靠的数据源）"""
        tables = []

        xl = pd.ExcelFile(excel_path)
        sheets = [sheet_name] if sheet_name else xl.sheet_names

        for sheet in sheets:
            df = pd.read_excel(excel_path, sheet_name=sheet)

            # 清洗数据
            df = self._clean_dataframe(df)

            parsed = ParsedTable(
                table_id=f"excel_{sheet}",
                title=sheet,
                headers=df.columns.tolist(),
                data=df,
                rows=len(df),
                cols=len(df.columns),
                metadata={
                    "file_type": "excel",
                    "sheet_name": sheet,
                    "original_columns": len(pd.read_excel(excel_path, sheet_name=sheet).columns)
                },
                markdown=df.to_markdown(index=False)
            )
            tables.append(parsed)

        return tables

    def _convert_to_parsed_table(
        self,
        table_data: List[List],
        table_id: str,
        source_page: int = None
    ) -> ParsedTable:
        """将二维数组转换为ParsedTable"""
        if not table_data or not table_data[0]:
            return ParsedTable(table_id=table_id, data=pd.DataFrame())

        headers = [str(h) if h else f"col_{i}" for i, h in enumerate(table_data[0])]
        data_rows = []

        for row in table_data[1:]:
            if row:  # 跳过空行
                cleaned_row = [str(cell) if cell is not None else "" for cell in row]
                data_rows.append(cleaned_row)

        df = pd.DataFrame(data_rows, columns=headers) if data_rows else pd.DataFrame(columns=headers)

        return ParsedTable(
            table_id=table_id,
            headers=headers,
            data=df,
            rows=len(df),
            cols=len(headers),
            markdown=df.to_markdown(index=False) if not df.empty else "",
            source_page=source_page
        )

    def _clean_dataframe(self, df: pd.DataFrame) -> pd.DataFrame:
        """数据清洗"""
        # 删除全空行/列
        df = df.dropna(how='all').dropna(axis=1, how='all')

        # 删除表头为空的列
        df = df.loc[:, df.columns.notna()]

        # 前后空格清洗
        df = df.applymap(lambda x: x.strip() if isinstance(x, str) else x)

        return df.reset_index(drop=True)

    def _parse_pages(self, pages_spec: str, total_pages: int) -> List[int]:
        """解析页码规格"""
        if pages_spec == "all":
            return list(range(total_pages))

        pages = []
        for part in pages_spec.split(","):
            part = part.strip()
            if "-" in part:
                start, end = map(int, part.split("-"))
                pages.extend(range(start-1, end))  # 转为0-indexed
            else:
                pages.append(int(part) - 1)

        return [p for p in pages if 0 <= p < total_pages]

    def _enhance_with_ai(self, tables: List[ParsedTable]) -> List[ParsedTable]:
        """AI增强：生成表格语义描述"""
        # TODO: 集成GPT-4V或多模态模型进行表格理解
        # 这里仅作占位，实际实现需调用Vision LLM
        for table in tables:
            if not table.data.empty:
                table.semantic_description = f"表格包含{table.rows}行{table.cols}列数据，" \
                                            f"字段包括：{', '.join(table.headers[:5])}..."
        return tables

    def export_to_structured_data(
        self,
        table: ParsedTable,
        format: str = "json"
    ) -> str:
        """导出为结构化数据（便于向量化和检索）"""
        if table.data.empty:
            return "[]"

        if format == "json":
            records = table.data.to_dict(orient="records")
            return json.dumps(records, ensure_ascii=False, indent=2)

        elif format == "markdown":
            return table.markdown

        elif format == "natural_language":
            # 转换为自然语言描述（适合Embedding）
            descriptions = []
            for _, row in table.data.head(10).iterrows():  # 最多前10行
                desc_parts = []
                for col in table.headers[:5]:  # 最多前5列
                    val = row.get(col, "")
                    if val and str(val).strip() and str(val).strip() != 'nan':
                        desc_parts.append(f"{col}为{val}")
                if desc_parts:
                    descriptions.append("，".join(desc_parts))

            title_prefix = f"《{table.title}》" if table.title else "该表格"
            return f"{title_prefix}显示：{'；'.join(descriptions)}"

        return table.data.to_csv(index=False)

# ==================== 使用示例 ====================

def example_usage():
    parser = AdvancedTableParser(use_ai_enhancement=False)

    # 解析PDF中的表格
    pdf_tables = parser.parse_from_pdf(
        "/path/to/report.pdf",
        pages="1-5",
        flavor="lattice"  # 精确模式
    )

    for table in pdf_tables:
        print(f"\n📊表格 {table.table_id}:")
        print(f"   尺寸: {table.rows}行× {table.cols}列")
        print(f"   字段: {', '.join(table.headers[:5])}")
        print(f"\n   Markdown预览:\n{table.markdown[:200]}...")

        # 导出为自然语言（用于向量化）
        nl_desc = parser.export_to_structured_data(table, format="natural_language")
        print(f"\n   自然语言描述:\n{nl_desc[:300]}...")
```

### 3.2 图表视觉理解

#### 3.2.1 Deplot图表转文本

```
# multimodal/chart_parser.py

"""
图表理解引擎
功能：
- 检测图表类型（柱状图/折线图/饼图/散点图）
- 提取数据序列
- 生成自然语言描述（使用Deplot/GPT-4V）
"""

import base64
from typing import List, Dict, Optional, Tuple
from dataclasses import dataclass
from enum import Enum
import matplotlib.pyplot as plt
import io

class ChartType(Enum):
    BAR_CHART = "bar_chart"
    LINE_CHART = "line_chart"
    PIE_CHART = "pie_chart"
    SCATTER_PLOT = "scatter_plot"
    AREA_CHART = "area_chart"
    TABLE = "table"  # 数据表格形式

@dataclass
class ChartData:
    """结构化图表数据"""
    chart_type: ChartType
    title: str = ""
    x_label: str = ""
    y_label: str = ""
    series: List[Dict] = None  # [{"name": "系列1", "values": [1,2,3], "labels": ["A","B","C"]}]
    data_points: int = 0
    raw_description: str = ""  # Vision LLM生成的原始描述
    structured_summary: str = ""  # 结构化摘要
    image_base64: str = None  # 原始图像（base64）

class ChartUnderstandingEngine:
    """
    图表理解引擎
    策略：
    1. 传统CV方法检测图表区域和类型
    2. Vision LLM (GPT-4V/Deplot) 进行数据提取
    3. 结构化存储 + 自然语言描述生成
    """

    def __init__(
        self,
        vision_llm_client=None,  # OpenAI/Anthropic客户端
        use_deplot: bool = False  # Google Deplot模型
    ):
        self.vision_llm = vision_llm_client
        self.use_deplot = use_deplot

        # 如果可用，加载Deplot
        if use_deplot:
            try:
                from transformers import Pix2StructProcessor, Pix2StructForConditionalGeneration
                self.deplot_processor = Pix2StructProcessor.from_pretrained("google/deplot")
                self.deplot_model = Pix2StructForConditionalGeneration.from_pretrained("google/deplot")
                print("✅ Google Deplot模型加载成功")
            except Exception as e:
                print(f"⚠️ Deplot加载失败: {e}，回退到Vision LLM")
                self.use_deplot = False

    def understand_chart(
        self,
        image_path: str = None,
        image_base64: str = None,
        context: str = ""  # 周围文本上下文
    ) -> ChartData:
        """
        理解图表并提取数据
        """
        # 读取图像
        if image_path and not image_base64:
            with open(image_path, "rb") as f:
                image_base64 = base64.b64encode(f.read()).decode()

        # Step 1: 图表类型检测（规则+ML）
        chart_type = self._detect_chart_type(image_base64)

        # Step 2: 数据提取
        if self.use_deplot and self.deplot_model:
            raw_output = self._extract_with_deplot(image_base64)
        elif self.vision_llm:
            raw_output = self._extract_with_vision_llm(image_base64, context)
        else:
            raw_output = "图表显示了一些数据分布情况"

        # Step 3: 结构化解析
        structured_data = self._parse_chart_output(raw_output, chart_type)

        return ChartData(
            chart_type=chart_type,
            raw_description=raw_output,
            structured_summary=self._generate_summary(structured_data),
            series=structured_data.get("series", []),
            image_base64=image_base64
        )

    def _detect_chart_type(self, image_base64: str) -> ChartType:
        """
        图表类型检测
        生产环境建议用轻量CNN分类器
        这里用启发式规则（简化版）
        """
        # TODO: 集成图像分类模型
        # 目前默认返回通用类型
        return ChartType.BAR_CHART

    def _extract_with_deplot(self, image_base64: str) -> str:
        """使用Google Deplot提取数据"""
        from PIL import Image
        image = Image.open(io.BytesIO(base64.b64decode(image_base64)))
        inputs = self.deplot_processor(images=image, return_tensors="pt")
        outputs = self.deplot_model.generate(**inputs, max_new_tokens=512)
        return self.deplot_processor.decode(outputs[0], skip_special_tokens=True)

    def _extract_with_vision_llm(
        self,
        image_base64: str,
        context: str
    ) -> str:
        """使用Vision LLM（GPT-4V/Qwen-VL）提取"""
        # TODO: 调用OpenAI/Anthropic API
        # 这里返回模拟数据
        return f"图表显示了各季度的营收数据：Q1为100万，Q2为150万，Q3为180万，Q4为210万"

    def _parse_chart_output(
        self,
        raw_output: str,
        chart_type: ChartType
    ) -> Dict:
        """解析原始输出为结构化数据"""
        # TODO: 正则/NLP解析
        return {
            "chart_type": chart_type,
            "series": [
                {"name": "营收", "values": [100, 150, 180, 210], "labels": ["Q1", "Q2", "Q3", "Q4"]}
            ]
        }

    def _generate_summary(self, structured_data: Dict) -> str:
        """生成结构化摘要"""
        if not structured_data.get("series"):
            return "无法解析图表数据"

        series = structured_data["series"][0]
        values = series["values"]
        labels = series.get("labels", [])

        summary_parts = [f"该{structured_data['chart_type'].value}展示了"]
        if labels:
            summary_parts.append(f"{'、'.join(labels)}的数据")

        if values:
            max_val = max(values)
            min_val = min(values)
            summary_parts.append(f"，数值范围为{min_val}-{max_val}")

            if len(values) >= 2:
                trend = "上升" if values[-1] > values[0] else "下降"
                summary_parts.append(f"，整体呈{trend}趋势")

        return "".join(summary_parts)

    def render_chart_from_data(self, chart_data: ChartData, output_path: str = None):
        """从结构化数据重新渲染图表（用于验证/展示）"""
        if not chart_data.series:
            return

        fig, ax = plt.subplots(figsize=(10, 6))

        for series in chart_data.series:
            labels = series.get("labels", list(range(len(series["values"]))))
            values = series["values"]

            if chart_data.chart_type == ChartType.BAR_CHART:
                ax.bar(labels, values, label=series["name"])
            elif chart_data.chart_type == ChartType.LINE_CHART:
                ax.plot(labels, values, marker='o', label=series["name"])
            elif chart_data.chart_type == ChartType.PIE_CHART:
                ax.pie(values, labels=labels, autopct='%1.1f%%')

        ax.set_title(chart_data.title or "数据可视化")
        ax.legend()

        if output_path:
            plt.savefig(output_path, dpi=150, bbox_inches='tight')
            print(f"📊图表已保存至: {output_path}")
        else:
            buf = io.BytesIO()
            plt.savefig(buf, format='png', dpi=150, bbox_inches='tight')
            buf.seek(0)
            return buf
```

### 3.3 版面分析与结构化

#### 3.3.1 LayoutLMv3/PaddleOCR集成

```
# multimodal/layout_analyzer.py

"""
文档版面分析引擎
基于LayoutLMv3/PaddleOCR实现：
- 页面元素检测（标题、段落、表格、图片、公式）
- 阅读顺序恢复
- 层级结构重建
"""

from typing import List, Dict, Optional, Tuple
from dataclasses import dataclass
from enum import Enum
import json

class LayoutElementType(Enum):
    TITLE = "title"
    SECTION_HEADER = "section_header"
    TEXT = "text"
    FIGURE = "figure"
    TABLE = "table"
    FORMULA = "formula"
    FOOTNOTE = "footnote"
    LIST = "list"
    CAPTION = "caption"

@dataclass
class LayoutElement:
    """版面元素"""
    element_type: LayoutElementType
    bbox: Tuple[int, int, int, int]  # x1, y1, x2, y2
    text: str = ""
    confidence: float = 1.0
    level: int = 0  # 标题层级（H1/H2/H3）
    page_number: int = 1
    parent_index: int = None  # 父元素索引（用于构建树）
    children_indices: List[int] = None

@dataclass
class PageLayout:
    """单页版面分析结果"""
    page_num: int
    width: int
    height: int
    elements: List[LayoutElement]
    reading_order: List[int]  # 阅读顺序（元素索引列表）
    hierarchy_tree: Dict  # 层级树结构

class DocumentLayoutAnalyzer:
    """
    文档版面分析器
    支持：
    - PDF扫描件（OCR + 版面分析）
    - 数字原生PDF（直接提取）
    - 图片（OCR + 分析）
    """

    def __init__(
        self,
        engine: str = "paddleocr",  # paddleocr | layoutlm
        ocr_lang: str = "ch",
        device: str = "cpu"  # cpu | cuda
    ):
        self.engine = engine
        self.device = device

        if engine == "paddleocr":
            self._init_paddleocr()
        elif engine == "layoutlm":
            self._init_layoutlm()

    def _init_paddleocr(self):
        """初始化PaddleOCR（国内首选）"""
        try:
            from paddleocr import PaddleOCR
            self.ocr = PaddleOCR(
                use_angle_cls=True,
                lang='ch',
                show_log=False,
                use_gpu=(self.device == "cuda"),
                structure_version="PP-StructureV2"  # 版面分析引擎
            )
            print("✅ PaddleOCR PP-StructureV2初始化成功")
        except ImportError:
            raise RuntimeError("请安装: pip install paddlepaddle paddleocr")

    def analyze_document(
        self,
        file_path: str = None,
        images: List[str] = None  # 图片路径列表
    ) -> List[PageLayout]:
        """
        分析整个文档的版面结构
        返回每一页的版面布局
        """
        results = []

        if file_path:
            if file_path.endswith('.pdf'):
                results = self._analyze_pdf(file_path)
            else:
                # 单张图片
                layout = self._analyze_image(file_path, page_num=1)
                results.append(layout)

        elif images:
            for idx, img_path in enumerate(images, 1):
                layout = self._analyze_image(img_path, page_num=idx)
                results.append(layout)

        return results

    def _analyze_pdf(self, pdf_path: str) -> List[PageLayout]:
        """PDF文档分析"""
        import fitz  # PyMuPDF

        doc = fitz.open(pdf_path)
        layouts = []

        for page_num, page in enumerate(doc, 1):
            # 将页面转为图像（用于OCR）
            mat = fitz.Matrix(2, 2)  # 2x缩放提高精度
            pix = page.get_pixmap(matrix=mat)
            img_bytes = pix.tobytes("png")

            # 版面分析
            layout = self._analyze_image_bytes(img_bytes, page_num, page.rect.width, page.rect.height)
            layouts.append(layout)

        doc.close()
        return layouts

    def _analyze_image(
        self,
        image_path: str,
        page_num: int = 1
    ) -> PageLayout:
        """单张图片分析"""
        from PIL import Image

        img = Image.open(image_path)
        width, height = img.size

        with open(image_path, 'rb') as f:
            img_bytes = f.read()

        return self._analyze_image_bytes(img_bytes, page_num, width, height)

    def _analyze_image_bytes(
        self,
        img_bytes: bytes,
        page_num: int,
        width: int,
        height: int
    ) -> PageLayout:
        """字节数据分析（核心方法）"""

        # PaddleOCR PP-StructureV2 分析
        result = self.ocr(
            img_bytes,
            cls=True,
            structure=True  # 启用版面分析
        )

        elements = []

        # 解析版面结果
        for res in result:
            region_type = res.get('type', 'text')

            # 映射类型
            type_mapping = {
                'title': LayoutElementType.TITLE,
                'text': LayoutElementType.TEXT,
                'figure': LayoutElementType.FIGURE,
                'table': LayoutElementType.TABLE,
                'formula': LayoutElementType.FORMULA,
                'header': LayoutElementType.SECTION_HEADER,
                'footer': LayoutElementType.FOOTNOTE
            }

            elem_type = type_mapping.get(region_type, LayoutElementType.TEXT)

            # 边界框 (PaddleOCR返回的是归一化坐标)
            bbox_data = res.get('bbox', [0, 0, 0, 0])
            bbox = (
                int(bbox_data[0] * width),
                int(bbox_data[1] * height),
                int(bbox_data[2] * width),
                int(bbox_data[3] * height)
            )

            # 文本内容
            text = res.get('text', res.get('res', ''), '')
            if isinstance(text, list):
                text = ' '.join([line[1][0] if line else '' for line in text])

            element = LayoutElement(
                element_type=elem_type,
                bbox=bbox,
                text=text,
                confidence=res.get('confidence', 0.9),
                page_number=page_num
            )
            elements.append(element)

        # 确定阅读顺序（从上到下，从左到右）
        reading_order = self._determine_reading_order(elements)

        # 构建层级结构
        hierarchy = self._build_hierarchy(elements, reading_order)

        return PageLayout(
            page_num=page_num,
            width=width,
            height=height,
            elements=elements,
            reading_order=reading_order,
            hierarchy_tree=hierarchy
        )

    def _determine_reading_order(self, elements: List[LayoutElement]) -> List[int]:
        """
        确定阅读顺序
        策略：先按Y坐标（从上到下），再按X坐标（从左到右）
        同时考虑元素类型（标题优先）
        """
        # 类型优先级（数字越小越优先）
        type_priority = {
            LayoutElementType.TITLE: 1,
            LayoutElementType.SECTION_HEADER: 2,
            LayoutElementType.CAPTION: 3,
            LayoutElementType.TEXT: 4,
            LayoutElementType.LIST: 4,
            LayoutElementType.TABLE: 5,
            LayoutElementType.FIGURE: 5,
            LayoutElementType.FORMULA: 6,
            LayoutElementType.FOOTNOTE: 7
        }

        sorted_indices = sorted(
            range(len(elements)),
            key=lambda i: (
                elements[i].bbox[1],  # Y坐标（上边界）
                type_priority.get(elements[i].element_type, 99),  # 类型优先级
                elements[i].bbox[0]  # X坐标（左边界）
            )
        )

        return sorted_indices

    def _build_hierarchy(
        self,
        elements: List[LayoutElement],
        reading_order: List[int]
    ) -> Dict:
        """
        构建文档层级树
        规则：
        - TITLE是根节点
        - SECTION_HEADER划分章节
        - TEXT/FIGURE/TABLE归属最近的SECTION_HEADER
        """
        tree = {"root": {"children": []}}
        current_section = None

        for idx in reading_order:
            elem = elements[idx]

            if elem.element_type == LayoutElementType.TITLE:
                elem.level = 1
                current_section = f"title_{idx}"
                tree["root"]["children"].append({
                    "index": idx,
                    "type": "title",
                    "children": []
                })

            elif elem.element_type == LayoutElementType.SECTION_HEADER:
                elem.level = 2
                section_node = {
                    "index": idx,
                    "type": "section_header",
                    "children": []
                }
                if tree["root"]["children"]:
                    tree["root"]["children"][-1]["children"].append(section_node)
                current_section = section_node

            else:
                elem.level = 3
                leaf_node = {"index": idx, "type": elem.element_type.value}
                if current_section and "children" in current_section:
                    current_section["children"].append(leaf_node)
                elif tree["root"]["children"]:
                    # 归属最后一个section或title
                    last_container = tree["root"]["children"][-1]
                    while last_container.get("children"):
                        last_container = last_container["children"][-1] if last_container["children"] else last_container
                    if isinstance(last_container, dict):
                        last_container.setdefault("children", []).append(leaf_node)

        return tree

    def export_structured_markdown(
        self,
        layouts: List[PageLayout],
        preserve_structure: bool = True
    ) -> str:
        """
        导出为结构化Markdown
        保留标题层级、表格、图片位置
        """
        md_lines = []

        for layout in layouts:
            md_lines.append(f"\n--- 第{layout.page_num}页 ---\n")

            for idx in layout.reading_order:
                elem = layout.elements[idx]

                if elem.element_type == LayoutElementType.TITLE:
                    md_lines.append(f"# {elem.text}\n")

                elif elem.element_type == LayoutElementType.SECTION_HEADER:
                    md_lines.append(f"## {elem.text}\n")

                elif elem.element_type == LayoutElementType.TEXT:
                    md_lines.append(f"{elem.text}\n\n")

                elif elem.element_type == LayoutElementType.TABLE:
                    md_lines.append(f"\n[表格区域 - 见单独解析]\n")

                elif elem.element_type == LayoutElementType.FIGURE:
                    md_lines.append(f"\n![图片](figure_p{layout.page_num}_{idx}.png)\n")

                elif elem.element_type == LayoutElementType.FORMULA:
                    md_lines.append(f"\n$$\n{elem.text}\n$$\n")

        return "\n".join(md_lines)
```

### 3.4 多模态嵌入对齐

#### 3.4.1 CLIP图文嵌入

```
# multimodal/multimodal_embedding.py

"""
多模态嵌入对齐
使用CLIP模型实现文本和图像的统一向量空间
应用：
- 以图搜文 / 以文搜图
- 图文混合检索
- 多模态RAG
"""

import torch
import torch.nn.functional as F
from typing import List, Dict, Optional, Union
from dataclasses import dataclass
import base64
import io
from PIL import Image

@dataclass
class MultimodalEmbedding:
    """多模态嵌入结果"""
    text_embedding: Optional[torch.Tensor] = None
    image_embedding: Optional[torch.Tensor] = None
    text_features: Optional[Dict] = None  # 文本特征
    image_features: Optional[Dict] = None  # 图像特征
    modality: str = "text"  # text | image | both

class CLIPEmbedder:
    """
    CLIP多模态嵌入器
    模型选择：
    - OpenAI ViT-L/14 (英文，效果好)
    - Chinese-CLIP (中文优化)
    - Taiyi-CLIP (中文，IDEA研究院)
    """

    def __init__(
        self,
        model_name: str = "OFA-Sys/chinese-clip-vit-base-patch16",  # 中文CLIP
        device: str = "cuda" if torch.cuda.is_available() else "cpu",
        batch_size: int = 32
    ):
        self.device = device
        self.batch_size = batch_size

        try:
            from transformers import CLIPModel, CLIPProcessor

            self.model = CLIPModel.from_pretrained(model_name).to(device)
            self.processor = CLIPProcessor.from_pretrained(model_name)
            self.model.eval()

            print(f"✅ CLIP模型加载成功: {model_name} on {device}")

        except Exception as e:
            print(f"❌ CLIP加载失败: {e}")
            raise

    @torch.no_grad()
    def encode_text(
        self,
        texts: List[str],
        normalize: bool = True
    ) -> torch.Tensor:
        """
        文本编码
        返回: (len(texts), embedding_dim) 的tensor
        """
        inputs = self.processor(
            text=texts,
            return_tensors="pt",
            padding=True,
            truncation=True,
            max_length=77
        ).to(self.device)

        text_embeddings = self.model.get_text_features(**inputs)

        if normalize:
            text_embeddings = F.normalize(text_embeddings, p=2, dim=-1)

        return text_embeddings

    @torch.no_grad()
    def encode_image(
        self,
        images: Union[List[Image.Image], List[str]],  # PIL.Image或base64字符串
        normalize: bool = True
    ) -> torch.Tensor:
        """
        图像编码
        """
        processed_images = []

        for img in images:
            if isinstance(img, str):
                # Base64解码
                img = Image.open(io.BytesIO(base64.b64decode(img)))
            processed_images.append(img)

        inputs = self.processor(
            images=processed_images,
            return_tensors="pt"
        ).to(self.device)

        image_embeddings = self.model.get_image_features(**inputs)

        if normalize:
            image_embeddings = F.normalize(image_embeddings, p=2, dim=-1)

        return image_embeddings

    def compute_similarity(
        self,
        query_embedding: torch.Tensor,
        candidate_embeddings: torch.Tensor,
        top_k: int = 10
    ) -> tuple:
        """
        计算相似度并返回Top-K
        返回: (scores, indices)
        """
        # 余弦相似度（因为已经normalize过，等价于点积）
        similarities = torch.matmul(query_embedding, candidate_embeddings.T)

        if similarities.dim() == 1:
            similarities = similarities.unsqueeze(0)

        top_scores, top_indices = torch.topk(similarities, min(top_k, similarities.size(1)))

        return top_scores.cpu().numpy(), top_indices.cpu().numpy()

    def encode_multimodal_chunk(
        self,
        text_content: str = "",
        image_base64: str = None,
        table_data: str = None,
        weight_text: float = 0.6,
        weight_image: float = 0.4
    ) -> torch.Tensor:
        """
        多模态Chunk编码
        将文本+图像+表格融合为单一向量
        策略：加权平均
        """
        embeddings = []
        weights = []

        if text_content:
            text_emb = self.encode_text([text_content])
            embeddings.append(text_emb.squeeze(0))
            weights.append(weight_text)

        if image_base64:
            img_emb = self.encode_image([image_base64])
            embeddings.append(img_emb.squeeze(0))
            weights.append(weight_image)

        if table_data:
            # 表格作为特殊文本处理
            table_emb = self.encode_text([f"[TABLE]{table_data}[/TABLE]"])
            embeddings.append(table_emb.squeeze(0))
            weights.append(weight_text * 0.8)  # 表格权重略低于纯文本

        if not embeddings:
            raise ValueError("至少需要提供一种模态内容")

        # 加权融合
        weights_tensor = torch.tensor(weights, device=self.device).unsqueeze(1)
        stacked = torch.stack(embeddings, dim=0)

        weighted_avg = (stacked * weights_tensor).sum(dim=0) / sum(weights)

        # 再次normalize
        weighted_avg = F.normalize(weighted_avg, p=2, dim=-1)

        return weighted_avg

# ==================== 使用示例 ====================

def example_clip_usage():
    embedder = CLIPEmbedder(
        model_name="OFA-Sys/chinese-clip-vit-base-patch16",
        device="cuda"
    )

    # 场景1：图文匹配
    text = "一张显示营收增长趋势的柱状图"
    image = Image.open("/path/to/chart.png")

    text_vec = embedder.encode_text([text])
    image_vec = embedder.encode_image([image])

    similarity = torch.matmul(text_vec, image_vec.T)
    print(f"图文相似度: {similarity.item():.4f}")

    # 场景2：多模态Chunk编码（用于RAG）
    chunk_embedding = embedder.encode_multimodal_chunk(
        text_content="本季度营收同比增长25%",
        image_base64=None,  # 可以传入base64图像
        table_data="Q1:100万, Q2:125万, Q3:150万"
    )

    print(f"多模态嵌入维度: {chunk_embedding.shape}")
```

## 第四章：AI Agent 自主推理引擎

### 4.1 ReAct模式实现

```
# agents/react_agent.py

"""
ReAct (Reasoning + Acting) Agent实现
论文：ReAct: Synergizing Reasoning and Acting in Language Models (2023)

核心思想：
- 交替进行"思考(Reasoning)"和"行动(Acting)"
- 思考：分析当前状态，制定下一步计划
- 行动：调用工具获取信息，推进任务进展
- 观察：接收工具返回的结果

优势：
- 可解释性强（能看到完整推理过程）
- 适应性强（可动态调整行动策略）
- 相比纯CoT（思维链），有更强的实际执行能力
"""

import asyncio
from typing import List, Dict, Optional, Any, Callable, AsyncIterator
from dataclasses import dataclass, field
from enum import Enum
from datetime import datetime
import json
import re

class ActionType(Enum):
    """Agent可执行的动作类型"""
    THINK = "thought"           # 思考（内部推理）
    ACTION = "action"           # 行动（调用工具）
    OBSERVATION = "observation" # 观察（工具返回结果）
    FINISH = "finish"           # 完成（给出最终答案）
    ERROR = "error"             # 错误（工具调用失败）

@dataclass
class AgentStep:
    """Agent单步执行记录"""
    step_id: int
    action_type: ActionType
    content: str
    tool_name: str = None       # 使用的工具名
    tool_input: Dict = None     # 工具输入
    tool_output: Any = None     # 工具输出
    timestamp: str = field(default_factory=lambda: datetime.now().isoformat())
    thinking_time_ms: float = 0  # 耗时

@dataclass
class AgentTrajectory:
    """Agent执行轨迹（完整推理过程）"""
    query: str
    steps: List[AgentStep] = field(default_factory=list)
    final_answer: str = None
    total_steps: int = 0
    total_time_ms: float = 0
    success: bool = False
    token_usage: Dict = field(default_factory=lambda: {"prompt": 0, "completion": 0})

class BaseTool:
    """工具基类"""

    name: str = "base_tool"
    description: str = "Base tool description"

    async def execute(self, **kwargs) -> Any:
        """执行工具逻辑"""
        raise NotImplementedError

    def get_schema(self) -> Dict:
        """返回工具的JSON Schema（供LLM理解）"""
        return {
            "type": "function",
            "function": {
                "name": self.name,
                "description": self.description,
                "parameters": {
                    "type": "object",
                    "properties": self._get_parameters(),
                    "required": self._get_required_params()
                }
            }
        }

class KnowledgeRetrievalTool(BaseTool):
    """知识库检索工具"""

    name = "knowledge_retrieval"
    description = "从企业知识库中检索相关信息。当需要查找公司制度、技术文档、流程规范等信息时使用此工具。"

    def __init__(self, rag_engine):
        self.rag_engine = rag_engine

    async def execute(self, query: str, top_k: int = 5) -> Dict:
        """执行检索"""
        result = await self.rag_engine.search(query, top_k=top_k)
        return {
            "results": result.items,
            "total_found": len(result.items),
            "query": query
        }

    def _get_parameters(self):
        return {
            "query": {
                "type": "string",
                "description": "检索查询语句"
            },
            "top_k": {
                "type": "integer",
                "description": "返回结果数量",
                "default": 5
            }
        }

    def _get_required_params(self):
        return ["query"]

class DataQueryTool(BaseTool):
    """数据查询工具（SQL/API）"""

    name = "data_query"
    description = "查询企业数据库中的结构化数据。适用于查询销售数据、人员信息、项目进度等。"

    def __init__(self, db_connector):
        self.db = db_connector

    async def execute(self, sql: str, database: str = "main") -> Dict:
        """执行SQL查询（带安全检查）"""
        # SQL注入防护
        dangerous_keywords = ["DROP", "DELETE", "TRUNCATE", "INSERT", "UPDATE", "ALTER"]
        sql_upper = sql.upper()
        for kw in dangerous_keywords:
            if kw in sql_upper:
                return {"error": f"不允许的操作: {kw}", "results": []}

        try:
            results = await self.db.execute_query(sql)
            return {
                "results": results[:50],  # 限制返回数量
                "row_count": len(results),
                "sql": sql
            }
        except Exception as e:
            return {"error": str(e), "results": []}

class WebSearchTool(BaseTool):
    """网络搜索工具"""

    name = "web_search"
    description = "搜索互联网获取最新信息。当知识库中没有足够信息或需要最新数据时使用。"

    def __init__(self, search_engine_api):
        self.api = search_engine_api

    async def execute(self, query: str, num_results: int = 5) -> Dict:
        """执行网络搜索"""
        results = await self.api.search(query, num=num_results)
        return {
            "results": [
                {"title": r["title"], "url": r["url"], "snippet": r["snippet"]}
                for r in results[:num_results]
            ]
        }

class CodeExecutionTool(BaseTool):
    """代码执行工具（沙箱环境）"""

    name = "code_execution"
    description = "在安全的沙箱环境中执行Python代码。适用于数据计算、数据处理、数学运算等。"

    async def execute(self, code: str, timeout: int = 30) -> Dict:
        """执行Python代码（受限环境）"""
        import sys
        from io import StringIO
        import contextlib

        old_stdout = sys.stdout
        sys.stdout = StringIO()

        try:
            # 安全限制：禁止危险操作
            restricted_globals = {
                "__builtins__": {
                    "print": print, "len": len, "range": range, "list": list,
                    "dict": dict, "str": str, "int": int, "float": float,
                    "sum": sum, "max": max, "min": min, "abs": abs,
                    "sorted": sorted, "enumerate": enumerate, "zip": zip,
                    "map": map, "filter": filter
                },
                "pd": __import__("pandas"),  # 允许pandas
                "np": __import__("numpy"),   # 允许numpy
            }

            exec(code, restricted_globals)
            output = sys.stdout.getvalue()

            return {"output": output, "success": True}

        except Exception as e:
            return {"error": str(e), "success": False}
        finally:
            sys.stdout = old_stdout

class ReActAgent:
    """
    ReAct Agent主类
    特性：
    - 动态工具选择
    - 自适应推理循环
    - 可解释的执行轨迹
    - Token使用优化（早停机制）
    """

    def __init__(
        self,
        llm_client,  # LangChain LLM或自定义LLM封装
        tools: List[BaseTool],
        system_prompt: str = None,
        max_iterations: int = 10,  # 最大迭代次数
        max_thinking_time_s: int = 120,  # 最大思考时间（秒）
        verbose: bool = True  # 是否打印中间过程
    ):
        self.llm = llm_client
        self.tools = {tool.name: tool for tool in tools}
        self.max_iterations = max_iterations
        self.max_thinking_time = max_thinking_time_s
        self.verbose = verbose

        self.system_prompt = system_prompt or self._default_system_prompt()

        # 构建工具描述（注入到Prompt中）
        self.tools_description = self._build_tools_description()

    def _default_system_prompt(self) -> str:
        return """你是一个专业的企业知识助手，具备自主推理和多工具调用能力。

## 你的能力
你可以使用以下工具来帮助用户解决问题：
{tools_description}

## 工作方式 (ReAct模式)
你需要按照"思考→行动→观察"的循环来工作：

1. **思考 (Thought)**: 分析用户的问题，决定下一步该做什么
2. **行动 (Action)**: 选择一个合适的工具并调用它
3. **观察 (Observation)**: 查看工具返回的结果
4. **重复**: 基于观察结果继续思考和行动，直到能够回答用户的问题

## 输出格式
每次回复请严格按以下格式之一：

**思考:** [你的推理过程]

**行动:** {{ "tool_name": "工具名", "tool_input": {{ "参数": "值" }} }}

或者当你有足够信息时：

**最终答案:** [你的最终回答，基于所有收集到的信息]

## 重要规则
- 必须基于工具返回的事实信息回答，不要编造
- 如果工具返回错误，尝试其他方法或换个角度
- 最多进行{max_iterations}次迭代
- 如果无法找到答案，诚实告知用户""".replace(
            "{tools_description}", self.tools_description
        ).replace("{max_iterations}", str(self.max_iterations))

    def _build_tools_description(self) -> str:
        """构建工具描述文本"""
        descriptions = []
        for tool in self.tools.values():
            schema = tool.get_schema()
            descriptions.append(
                f"- **{tool.name}**: {tool.description}\n"
                f"  参数: {json.dumps(schema['function']['parameters']['properties'], ensure_ascii=False, indent=4)}"
            )
        return "\n\n".join(descriptions)

    async def run(
        self,
        query: str,
        chat_history: List[Dict] = None,
        stream: bool = False
    ) -> AgentTrajectory:
        """
        执行Agent推理循环
        """
        import time
        start_time = time.time()

        trajectory = AgentTrajectory(query=query)
        messages = [
            {"role": "system", "content": self.system_prompt}
        ]

        # 添加历史对话
        if chat_history:
            messages.extend(chat_history)

        messages.append({"role": "user", "content": query})

        iteration = 0

        while iteration < self.max_iterations:
            iteration += 1
            step_start = time.time()

            if time.time() - start_time > self.max_thinking_time:
                trajectory.steps.append(AgentStep(
                    step_id=iteration,
                    action_type=ActionType.ERROR,
                    content=f"超过最大思考时间({self.max_thinking_time}s)"
                ))
                break

            # 调用LLM进行推理
            try:
                response = await self.llm.ainvoke(messages)
                response_text = response.content if hasattr(response, 'content') else str(response)
            except Exception as e:
                trajectory.steps.append(AgentStep(
                    step_id=iteration,
                    action_type=ActionType.ERROR,
                    content=f"LLM调用失败: {str(e)}"
                ))
                break

            # 解析响应
            thinking_time = (time.time() - step_start) * 1000

            # 检查是否是最终答案
            if "**最终答案:**" in response_text or "**Final Answer:**" in response_text:
                answer = re.sub(r'\*\*(?:最终答案|Final Answer):\*\*', '', response_text).strip()

                trajectory.steps.append(AgentStep(
                    step_id=iteration,
                    action_type=ActionType.FINISH,
                    content=answer,
                    thinking_time_ms=thinking_time
                ))

                trajectory.final_answer = answer
                trajectory.success = True
                break

            # 解析思考和行动
            thought_match = re.search(r'\*\*思考:\*\*\s*(.+?)(?=\*\*行动:\*\*)', response_text, re.DOTALL)
            action_match = re.search(r'\*\*行动:\*\*\s*({.*?})', response_text, re.DOTALL)

            if thought_match:
                trajectory.steps.append(AgentStep(
                    step_id=iteration,
                    action_type=ActionType.THINK,
                    content=thought_match.group(1).strip(),
                    thinking_time_ms=thinking_time
                ))

            if action_match:
                try:
                    action_data = json.loads(action_match.group(1))
                    tool_name = action_data.get("tool_name")
                    tool_input = action_data.get("tool_input", {})

                    if tool_name not in self.tools:
                        observation = f"错误: 未知的工具 '{tool_name}'。可用工具: {list(self.tools.keys())}"
                    else:
                        # 执行工具
                        trajectory.steps.append(AgentStep(
                            step_id=iteration,
                            action_type=ActionType.ACTION,
                            content=f"调用工具: {tool_name}",
                            tool_name=tool_name,
                            tool_input=tool_input
                        ))

                        tool_instance = self.tools[tool_name]
                        tool_output = await tool_instance.execute(**tool_input)
                        observation = json.dumps(tool_output, ensure_ascii=False, indent=2)

                    # 记录观察结果
                    trajectory.steps.append(AgentStep(
                        step_id=iteration,
                        action_type=ActionType.OBSERVATION,
                        content=observation[:1000],  # 截断避免过长
                        tool_output=tool_output if 'tool_output' in dir() else None
                    ))

                    # 将观察结果添加到消息历史
                    messages.append({"role": "assistant", "content": response_text})
                    messages.append({
                        "role": "user",
                        "content": f"**观察结果:**\n{observation}\n\n请基于以上观察结果继续思考。"
                    })

                except json.JSONDecodeError:
                    trajectory.steps.append(AgentStep(
                        step_id=iteration,
                        action_type=ActionType.ERROR,
                        content=f"无法解析行动指令: {action_match.group(1)}"
                    ))
                    messages.append({
                        "role": "user",
                        "content": "格式错误，请严格按照要求的JSON格式输出行动指令。"
                    })
            else:
                # 没有行动指令，可能是纯思考
                trajectory.steps.append(AgentStep(
                    step_id=iteration,
                    action_type=ActionType.THINK,
                    content=response_text,
                    thinking_time_ms=thinking_time
                ))
                messages.append({"role": "assistant", "content": response_text})
                messages.append({"role": "user", "content": "请继续思考并采取行动。"})

        # 结束统计
        trajectory.total_steps = iteration
        trajectory.total_time_ms = (time.time() - start_time) * 1000

        if self.verbose:
            self._print_trajectory(trajectory)

        return trajectory

    def _print_trajectory(self, trajectory: AgentTrajectory):
        """打印执行轨迹（调试用）"""
        print(f"\n{'='*60}")
        print(f"🤖 Agent执行轨迹 (总步骤: {trajectory.total_steps}, 耗时: {trajectory.total_time_ms:.0f}ms)")
        print(f"{'='*60}")

        for step in trajectory.steps:
            icon = {
                ActionType.THINK: "💭",
                ActionType.ACTION: "🔧",
                ActionType.OBSERVATION: "👀",
                ActionType.FINISH: "✅",
                ActionType.ERROR: "❌"
            }.get(step.action_type, "❓")

            print(f"\n{icon} 步骤{step.step_id} [{step.action_type.value}] ({step.thinking_time_ms:.0f}ms):")
            content = step.content[:200] + "..." if len(step.content) > 200 else step.content
            print(f"   {content}")

            if step.tool_name:
                print(f"   🔧工具: {step.tool_name} | 输入: {step.tool_input}")

        if trajectory.final_answer:
            print(f"\n🎯最终答案:\n{trajectory.final_answer[:500]}")

# ==================== 使用示例 ====================

async def agent_example():
    """ReAct Agent使用示例"""
    from langchain_openai import ChatOpenAI

    # 初始化LLM
    llm = ChatOpenAI(
        model="gpt-4o",
        temperature=0,
        request_timeout=60
    )

    # 准备工具
    tools = [
        KnowledgeRetrievalTool(rag_engine=None),  # 需要实际的RAG引擎
        WebSearchTool(search_engine_api=None),    # 需要实际的搜索API
        CodeExecutionTool(),
    ]

    # 创建Agent
    agent = ReActAgent(
        llm_client=llm,
        tools=tools,
        max_iterations=8,
        verbose=True
    )

    # 执行复杂任务
    trajectory = await agent.run(
        query="帮我分析一下我们公司2024年Q3的销售业绩，并与去年同期对比，找出增长最快的产品线"
    )

    return trajectory
```

## 第五章：知识价值量化与智能治理 (节选)

### 5.1 使用统计分析体系

```
# analytics/knowledge_analytics.py

"""
知识使用分析与价值量化
维度：
- 使用频率（查询命中次数）
- 用户满意度（点赞/反馈）
- 业务影响力（支撑了多少决策）
- 时效性（最后更新时间 vs 内容半衰期）
- 覆盖度（覆盖了哪些业务领域）
"""

from typing import Dict, List, Optional
from dataclasses import dataclass, field
from datetime import datetime, timedelta
from enum import Enum
import statistics

@dataclass
class KnowledgeMetrics:
    """单条知识的指标"""
    knowledge_id: str

    # 使用指标
    query_count: int = 0              # 被查询次数
    click_count: int = 0              # 点击展开次数
    feedback_positive: int = 0        # 正面反馈
    feedback_negative: int = 0        # 负面反馈

    # 时间指标
    created_at: datetime = None
    last_queried: datetime = None     # 最后一次被查询
    last_updated: datetime = None

    # 质量指标
    accuracy_score: float = 0.0       # 准确性评分（来源验证）
    completeness_score: float = 0.0   # 完整性评分
    freshness_score: float = 0.0      # 新鲜度评分

    # 派生指标
    value_score: float = 0.0          # 综合价值分（加权计算）
    health_status: str = "healthy"    # healthy | stale | outdated | low_quality

class KnowledgeAnalyticsEngine:
    """
    知识分析引擎
    功能：
    - 实时统计收集
    - 定期批量计算
    - 异常检测告警
    - 推荐冷启动数据
    """

    def __init__(
        self,
        storage_backend,  # ClickHouse/PostgreSQL
        half_life_days: int = 180  # 知识半衰期（天）
    ):
        self.db = storage_backend
        self.half_life = timedelta(days=half_life_days)

    async def record_query_event(
        self,
        knowledge_id: str,
        user_id: str,
        query: str,
        clicked: bool = False,
        feedback: Optional[int] = None  # -1 negative, 0 neutral, 1 positive
    ):
        """记录查询事件（实时写入）"""
        event = {
            "timestamp": datetime.now().isoformat(),
            "knowledge_id": knowledge_id,
            "user_id": user_id,
            "query": query,
            "clicked": clicked,
            "feedback": feedback
        }
        await self.db.insert("query_events", event)

    async def calculate_knowledge_metrics(
        self,
        knowledge_id: str,
        time_range_days: int = 90
    ) -> KnowledgeMetrics:
        """计算单条知识的综合指标"""

        # 1. 查询使用统计
        usage_stats = await self.db.query(f"""
            SELECT
                COUNT(*) as query_count,
                SUM(CASE WHEN clicked THEN 1 ELSE 0 END) as click_count,
                SUM(CASE WHEN feedback = 1 THEN 1 ELSE 0 END) as positive,
                SUM(CASE WHEN feedback = -1 THEN 1 ELSE 0 END) as negative,
                MAX(timestamp) as last_queried
            FROM query_events
            WHERE knowledge_id = %s
              AND timestamp >= NOW() - INTERVAL '%s days'
        """, (knowledge_id, time_range_days))

        # 2. 计算新鲜度
        knowledge_info = await self.db.query_one(
            "SELECT created_at, last_updated FROM knowledge WHERE id = %s",
            (knowledge_id,)
        )

        days_since_update = (datetime.now() - knowledge_info["last_updated"]).days
        freshness = max(0, 1 - (days_since_update / self.half_life.days))

        # 3. 综合价值评分（加权模型）
        value_score = self._calculate_value_score(usage_stats, freshness)

        # 4. 健康状态判定
        health = self._determine_health_status(value_score, freshness, usage_stats)

        return KnowledgeMetrics(
            knowledge_id=knowledge_id,
            query_count=usage_stats["query_count"],
            click_count=usage_stats["click_count"],
            feedback_positive=usage_stats["positive"],
            feedback_negative=usage_stats["negative"],
            last_queried=usage_stats["last_queried"],
            freshness_score=freshness,
            value_score=value_score,
            health_status=health
        )

    def _calculate_value_score(self, usage_stats: Dict, freshness: float) -> float:
        """
        综合价值评分算法
        公式：Value = w1*Usage + w2*Quality + w3*Freshness + w4*Impact
        """
        # 使用率（归一化到0-1）
        usage_normalized = min(1.0, usage_stats["query_count"] / 100)  # 假设100次为满分

        # 满意度（基于反馈）
        total_feedback = usage_stats["positive"] + usage_stats["negative"]
        satisfaction = (usage_stats["positive"] / total_feedback) if total_feedback > 0 else 0.5

        # 加权求和
        weights = {"usage": 0.3, "satisfaction": 0.25, "freshness": 0.25, "coverage": 0.2}

        value = (
            weights["usage"] * usage_normalized +
            weights["satisfaction"] * satisfaction +
            weights["freshness"] * freshness +
            weights["coverage"] * 0.7  # coverage暂用固定值
        )

        return round(value, 4)

    def _determine_health_status(
        self,
        value_score: float,
        freshness: float,
        usage_stats: Dict
    ) -> str:
        """判定知识健康状态"""
        if freshness < 0.3:
            return "outdated"
        elif value_score < 0.3:
            return "low_quality"
        elif usage_stats["query_count"] < 5 and freshness < 0.5:
            return "stale"
        else:
            return "healthy"

    async def generate_heatmap_report(self) -> Dict:
        """生成知识使用热力图报告"""
        # TODO: 实现热力图数据聚合
        pass

    async def detect_anomalies(self) -> List[Dict]:
        """
        异常检测
        检测场景：
        - 突然爆发的查询（可能是热点事件）
        - 长期无人问津的重要知识
        - 负面反馈激增的内容
        """
        anomalies = []

        # 检测长期未更新的高价值知识
        stale_important = await self.db.query("""
            SELECT k.id, k.title, k.last_updated, m.query_count
            FROM knowledge k
            LEFT JOIN knowledge_metrics m ON k.id = m.knowledge_id
            WHERE k.last_updated < NOW() - INTERVAL '90 days'
              AND k.importance = 'high'
              AND (m.query_count IS NULL OR m.query_count < 10)
        """)

        for item in stale_important:
            anomalies.append({
                "type": "stale_important_knowledge",
                "severity": "warning",
                "knowledge_id": item["id"],
                "message": f"重要知识'{item['title']}'已{item['last_updated']}未更新，近期使用率低"
            })

        return anomalies
```

## 第六章：分布式模型服务化 (节选)

### 6.1 vLLM高性能推理

```
# serving/vllm_inference_server.py

"""
基于vLLM的高性能LLM推理服务
特性：
- Continuous Batching（连续批处理）
- PagedAttention（分页注意力，显存优化）
- Tensor Parallelism（张量并行，多GPU）
- Dynamic Batching（动态批处理）
"""

from vllm import LLM, SamplingParams
from typing import List, Dict, Optional
import asyncio
import time
import json

class vLLMInferenceServer:
    """
    vLLM推理服务器封装
    支持模型：Llama3/Qwen2/DeepSeek-V2/Baichuan2 等
    """

    def __init__(
        self,
        model_name: str = "Qwen/Qwen2-7B-Instruct",
        tensor_parallel_size: int = 1,  # GPU数量
        gpu_memory_utilization: float = 0.9,
        max_model_len: int = 8192,
        dtype: str = "auto",  # auto | half | bfloat16
        enforce_eager: bool = False  # False使用CUDA Graph加速
    ):
        self.model_name = model_name
        self.tp_size = tensor_parallel_size

        print(f"🚀初始化vLLM推理服务器: {model_name}")
        print(f"   张量并行: {tensor_parallel_size} GPUs")
        print(f"   显存利用率: {gpu_memory_utilization * 100}%")

        self.llm = LLM(
            model=model_name,
            tensor_parallel_size=tensor_parallel_size,
            gpu_memory_utilization=gpu_memory_utilization,
            max_model_len=max_model_len,
            dtype=dtype,
            enforce_eager=enforce_eager,
            trust_remote_code=True  # 国产模型通常需要
        )

        self.sampling_params_default = SamplingParams(
            temperature=0.7,
            top_p=0.9,
            max_tokens=2048,
            stop=["<|im_end|>", "<|eot_id|>"]
        )

        print("✅ vLLM推理服务器就绪")

    async def generate(
        self,
        prompts: List[str],
        sampling_params: SamplingParams = None,
        use_tqdm: bool = False
    ) -> List[Dict]:
        """
        批量生成（异步包装）
        """
        params = sampling_params or self.sampling_params_default

        # 在线程池中运行（vLLM是同步的）
        loop = asyncio.get_event_loop()
        results = await loop.run_in_executor(
            None,
            lambda: self.llm.generate(prompts, params, use_tqdm=use_tqdm)
        )

        outputs = []
        for output in results:
            outputs.append({
                "text": output.outputs[0].text,
                "token_count": len(output.outputs[0].token_ids),
                "finish_reason": output.outputs[0].finish_reason,
                "prompt_tokens": len(output.prompt_token_ids)
            })

        return outputs

    async def chat_complete(
        self,
        messages: List[Dict[str, str]],  # [{role: "user"/"assistant", "content": "..."}]
        **sampling_kwargs
    ) -> Dict:
        """
        对话补全（自动应用Chat Template）
        """
        # 应用模型的Chat Template
        prompt = self.llm.get_tokenizer().apply_chat_template(
            messages,
            tokenize=False,
            add_generation_prompt=True
        )

        params = SamplingParams(**sampling_kwargs) if sampling_kwargs else self.sampling_params_default

        results = await self.generate([prompt], params)

        return {
            "content": results[0]["text"],
            "usage": {
                "prompt_tokens": results[0]["prompt_tokens"],
                "completion_tokens": results[0]["token_count"]
            }
        }

    def get_server_stats(self) -> Dict:
        """获取服务器统计信息"""
        return {
            "model": self.model_name,
            "tensor_parallel_size": self.tp_size,
            "status": "healthy"
        }

# ==================== 使用示例 ====================

async def vllm_example():
    server = vLLMInferenceServer(
        model_name="Qwen/Qwen2-7B-Instruct",
        tensor_parallel_size=1  # 单GPU
    )

    # 对话示例
    response = await server.chat_complete([
        {"role": "system", "content": "你是一个专业的知识助手"},
        {"role": "user", "content": "什么是GraphRAG？"}
    ])

    print(f"回复: {response['content']}")
    print(f"Token使用: {response['usage']}")
```

## 第七章：生产级高可用部署 (节选)

### 7.1 Kubernetes GPU调度

```
# k8s/l3-gpu-deployment.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: rag-l3-inference
  namespace: ai-platform
spec:
  replicas: 2
  selector:
    matchLabels:
      app: rag-inference
  template:
    metadata:
      labels:
        app: rag-inference
    spec:
      # GPU资源请求
      containers:
      - name: inference-server
        image: registry.example.com/rag-l3:v3.0
        resources:
          limits:
            nvidia.com/gpu: 1  # 每个Pod申请1个GPU
            memory: "32Gi"
            cpu: "8"
          requests:
            memory: "24Gi"
            cpu: "4"
        ports:
        - containerPort: 8000
        env:
        - name: MODEL_NAME
          value: "Qwen/Qwen2-7B-Instruct"
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: rag-secrets
              key: redis_url
        volumeMounts:
        - name: model-cache
          mountPath: /root/.cache/huggingface
        readinessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /health/deep
            port: 8000
          initialDelaySeconds: 60
          periodSeconds: 20
      volumes:
      - name: model-cache
        persistentVolumeClaim:
          claim-name: model-cache-pvc
      # 节点亲和性（只调度到GPU节点）
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: nvidia.com/gpu.present
                operator: In
                values:
                - "true"
      # Pod反亲和性（分散到不同节点）
      podAntiAffinity:
        preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            labelSelector:
              matchLabels:
                app: rag-inference
            topologyKey: kubernetes.io/hostname
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: rag-inference-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: rag-l3-inference
  minReplicas: 1
  maxReplicas: 6
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300  # 5分钟稳定窗口
      policies:
      - type: Percent
        value: 10  # 每次最多缩减10%
        periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
      - type: Percent
        value: 100  # 允许快速扩容
        periodSeconds: 30
```

## 第八章：性能调优与前沿故障排查 (节选)

### 8.1 分布式系统性能基线

| 指标 | L2基线 | ** L3目标 ** | 测量方法 |
| --- | --- | --- | --- |
| ** 端到端延迟(P50) ** | 85% ** | 任务成功率统计 |
| ** GPU利用率 ** | N/A | ** >70% ** | DCGM/NVIDIA SMI |
| ** 图查询延迟(P95) ** | N/A | ** **现象**: 知识图谱节点数从预期的1万暴涨到50万，Neo4j查询超时

**根因分析**:

- LLM实体抽取过于激进，连日期、数字都抽成了实体
- 缺少实体过滤策略（停用词、无意义实体）

**解决方案**:

```
# 在KnowledgeGraphBuilder中增加后过滤
def _filter_low_value_entities(self, entities: List[Entity]) -> List[Entity]:
    """过滤低价值实体"""
    STOP_WORDS = {"的", "是", "在", "和", "与", "等", "及", "或"}
    MIN_DESCRIPTION_LENGTH = 4

    filtered = []
    for e in entities:
        # 规则1: 过滤停用词
        if e.name.lower() in STOP_WORDS or len(e.name) < 2:
            continue

        # 规则2: 过滤纯数字/日期
        if e.name.replace("-", "").replace("/", "").isdigit():
            continue

        # 规则3: 过滤无描述实体
        if len(e.description) < MIN_DESCRIPTION_LENGTH:
            continue

        filtered.append(e)

    return filtered
```

#### 案例2: Agent死循环

**现象**: ReAct Agent反复调用同一个工具，直到达到最大迭代次数

**根因分析**:

- LLM陷入"思考→行动→观察→相同思考"的死循环
- 缺少进度检测和早停机制

**解决方案**:

```
# 在ReActAgent中加入重复检测
def _detect_loop(self, trajectory: AgentTrajectory) -> bool:
    """检测是否进入死循环"""
    if len(trajectory.steps) < 4:
        return False

    # 检查最近4步是否在重复相同的工具调用
    recent_tools = [
        s.tool_name for s in trajectory.steps[-4:]
        if s.action_type == ActionType.ACTION
    ]

    if len(set(recent_tools)) <= 1 and len(recent_tools) >= 3:
        return True

    # 检查观察结果是否没有新信息
    recent_obs = [
        s.content for s in trajectory.steps[-3:]
        if s.action_type == ActionType.OBSERVATION
    ]

    if len(set(recent_obs)) == 1 and len(recent_obs) >= 2:
        return True

    return False
```

## 附录：业界大厂实践参考

### Microsoft GraphRAG (官方)

**核心贡献**:

- 提出"Global Search"概念（利用社区摘要进行全局问答）
- 开源GraphRAG Index Pipeline + Query Pipeline
- Leiden社区发现算法应用于知识组织

**适用场景**: 企业内部知识库、科研文献分析、法律文档审查

**局限性**:

- 构建成本高（需GPT-4o大量API调用）
- 不适合实时更新（增量构建困难）
- 中文支持依赖底层LLM能力

### OpenAI GPTs + Retrieval

**特点**:

- 零代码知识库配置（上传文件即可）
- 内置RAG管道（无需自己搭建）
- 与ChatGPT生态无缝集成

**对比自建L3**:

| 维度 | OpenAI GPTs | 自建L3 |
| --- | --- | --- |
| 定制灵活性 | 低 | ** 高 ** |
| 数据隐私 | 云端处理 | ** 本地可控 ** |
| 成本 | 按用量付费 | ** 固定成本 ** |
| 多模态 | 基础 | ** 深度 ** |
| Agent能力 | GPTs | ** 自定义工具链 ** |

### Google Vertex AI Search

**优势**:

- 与Google Search同级的检索质量
- 原生支持Grounding（ grounding with Google Search）
- 多模态（图片、视频）原生支持

**适用**: 需要联网搜索增强的企业应用

### 阿里云通义百炼 + GraphRAG

**国产化最佳实践**:

- 底层LLM: 通义千问Max (Qwen-Max)
- 图数据库: NebulaGraph（阿里开源）
- 向量库: AnalyticDB向量检索版
- 部署: ACK（阿里云Kubernetes）

**落地案例**:

- 某银行合规知识库：500万文档，GraphRAG提升复杂问答准确率35%
- 某制造企业设备手册：多模态（图纸+手册）解析，维修问答效率提升60%

## 总结：L3落地Checklist

### ✅ GraphRAG能力

- 知识图谱构建Pipeline上线（实体/关系/声明抽取）
- Neo4j/NebulaGraph集群部署完成
- Local Search + Global Search双模式可用
- 实体消歧准确率>90%
- 社区发现算法调优完成（resolution参数确定）

### ✅ 多模态理解

- 表格解析器（PDF/Excel）准确率>90%
- 图表理解引擎（Deplot/GPT-4V）接入
- 版面分析（PaddleOCR/LayoutLM）Pipeline就绪
- CLIP多模态Embedding索引构建
- 图文混合检索验证通过

### ✅ Agent智能化

- ReAct Agent框架搭建完成
- 工具链开发≥3个（检索/查询/代码/搜索）
- LangGraph工作流编排可用
- 自我反思机制启用
- 死循环检测+早停生效

### ✅ 治理与运营

- 知识价值量化系统上线
- 异常检测告警配置
- A/B测试框架可用
- 全链路追踪（Jaeger）接入
- 成本核算Dashboard展示

### ✅ 基础设施

- K8s GPU调度正常（NVIDIA Operator）
- vLLM/Triton推理服务稳定
- 模型热更新流程验证
- 监控告警（Prometheus+Grafana）完善
- 灾备切换演练完成

> ** **

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzIwMTI1MDU3MQ%3D%3D&mid=2247484498&idx=1&sn=90e7d8b4f9798a81f1f10d6f491e7525&chksm=96f18636a1860f206bdba815ee3381b42d7bbb63a48fc5c3d519f6c65f6f0737a6dbe034f4f2
