---
source_url: "https://mp.weixin.qq.com/s?__biz=MzIwMTI1MDU3MQ%3D%3D&mid=2247484576&idx=1&sn=9cec111204c7ca64b1f98386cb8dc048&chksm=96f186c4a1860fd27ae97c8c05838074f94c45a21900c3cc40bbdc8dcd4c8de505298eee0fec"
title: "架构维度：Multi-Agent生产级协作架构深度实现"
account: "架构星球圈"
published_at: "2026-06-09 08:00:00"
saved_at: "2026-12-02 13:04:50"
sync_id: "art_265047392c2e4f53b9e8c2e510840717"
parse_status: "ok"
---

# 架构维度：Multi-Agent生产级协作架构深度实现

#

## 章节概述

本章深入探讨企业级AI中台中Multi-Agent系统的生产级实现方案。在真实的业务场景中，多个AI Agent需要协同工作完成复杂任务，这要求我们构建一个高可用、高性能、可扩展的分布式协作架构。我们将从DAG工作流引擎、消息通信、状态管理、故障恢复、生命周期管理和性能优化六个维度，全面解析Multi-Agent系统的工程化实践。

## 11.1 DAG工作流引擎设计

### 11.1.1 架构总览

DAG（有向无环图）是Multi-Agent系统的核心编排机制，它定义了Agent之间的依赖关系和执行顺序。我们的DAG引擎参考了Apache Airflow的任务调度思想、Prefect的现代Python API设计以及Dagster的数据血缘管理能力。

```
┌─────────────────────────────────────────────────────────────────────┐
│                        DAG 工作流引擎架构                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐     │
│  │  DSL解析器 │ →  │  DAG构建器 │ →  │  调度器   │ →  │  执行器   │     │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘     │
│       ↓               ↓               ↓               ↓           │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐     │
│  │ YAML/JSON │   │ 拓扑排序  │   │ 并行调度  │   │ Agent池   │     │
│  │ 解析模块  │   │ 循环检测  │   │ 条件分支  │   │ 任务执行   │     │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘     │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    版本管理与回滚子系统                        │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │   │
│  │  │ 版本存储  │→ │ 快照对比  │→ │ 回滚引擎  │→ │ 审计日志  │   │   │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 11.1.2 DAG定义与解析

首先实现DAG的核心数据结构和DSL解析器：

```
from __future__ import annotations
from dataclasses import dataclass, field
from typing import Dict, List, Optional, Any, Callable, Set
from enum import Enum
import yaml
import json
from pathlib import Path
import hashlib
import time
from datetime import datetime
import asyncio
from collections import defaultdict, deque
import networkx as nx
import logging

logger = logging.getLogger(__name__)

class NodeType(Enum):
    """节点类型枚举"""
    AGENT_TASK = "agent_task"      # Agent任务节点
    CONDITION = "condition"        # 条件判断节点
    PARALLEL = "parallel"          # 并行执行节点
    SUB_DAG = "sub_dag"            # 子DAG节点
    DATA_TRANSFORM = "data_transform"  # 数据转换节点

class EdgeType(Enum):
    """边类型枚举"""
    SUCCESS = "success"            # 成功流转
    FAILURE = "failure"            # 失败流转
    CONDITIONAL = "conditional"    # 条件流转
    TIMEOUT = "timeout"            # 超时流转

@dataclass
class DAGNode:
    """DAG节点定义"""
    node_id: str
    name: str
    node_type: NodeType
    agent_id: Optional[str] = None
    config: Dict[str, Any] = field(default_factory=dict)
    timeout: int = 300  # 默认超时时间（秒）
    retry_count: int = 3
    retry_delay: int = 5
    condition_expr: Optional[str] = None  # 条件表达式
    metadata: Dict[str, Any] = field(default_factory=dict)

    def to_dict(self) -> Dict:
        return {
            "node_id": self.node_id,
            "name": self.name,
            "node_type": self.node_type.value,
            "agent_id": self.agent_id,
            "config": self.config,
            "timeout": self.timeout,
            "retry_count": self.retry_count,
            "retry_delay": self.retry_delay,
            "condition_expr": self.condition_expr,
            "metadata": self.metadata
        }

@dataclass
class DAGEdge:
    """DAG边定义"""
    source_node_id: str
    target_node_id: str
    edge_type: EdgeType = EdgeType.SUCCESS
    condition_value: Optional[Any] = None  # 条件值
    weight: float = 1.0

    def to_dict(self) -> Dict:
        return {
            "source_node_id": self.source_node_id,
            "target_node_id": self.target_node_id,
            "edge_type": self.edge_type.value,
            "condition_value": self.condition_value,
            "weight": self.weight
        }

class DAGDefinition:
    """DAG完整定义"""

    def __init__(self, dag_id: str, name: str, version: str = "1.0"):
        self.dag_id = dag_id
        self.name = name
        self.version = version
        self.nodes: Dict[str, DAGNode] = {}
        self.edges: List[DAGEdge] = []
        self.created_at = datetime.now()
        self.updated_at = datetime.now()
        self.tags: List[str] = []
        self.description: str = ""
        self._graph: Optional[nx.DiGraph] = None

    def add_node(self, node: DAGNode) -> 'DAGDefinition':
        """添加节点"""
        if node.node_id in self.nodes:
            raise ValueError(f"Node {node.node_id} already exists")
        self.nodes[node.node_id] = node
        self._graph = None  # 使缓存失效
        return self

    def add_edge(self, edge: DAGEdge) -> 'DAGDefinition':
        """添加边"""
        if edge.source_node_id not in self.nodes:
            raise ValueError(f"Source node {edge.source_node_id} not found")
        if edge.target_node_id not in self.nodes:
            raise ValueError(f"Target node {edge.target_node_id} not found")
        self.edges.append(edge)
        self._graph = None
        return self

    def get_graph(self) -> nx.DiGraph:
        """获取NetworkX图对象（带缓存）"""
        if self._graph is None:
            self._graph = nx.DiGraph()
            for node_id, node in self.nodes.items():
                self._graph.add_node(node_id, **node.to_dict())
            for edge in self.edges:
                self._graph.add_edge(
                    edge.source_node_id,
                    edge.target_node_id,
                    **edge.to_dict()
                )
        return self._graph

    def validate(self) -> bool:
        """验证DAG的有效性"""
        graph = self.get_graph()

        # 检查是否为空图
        if len(graph.nodes) == 0:
            raise ValueError("DAG has no nodes")

        # 检查是否有环
        if not nx.is_directed_acyclic_graph(graph):
            cycles = list(nx.simple_cycles(graph))
            raise ValueError(f"DAG contains cycles: {cycles}")

        # 检查孤立节点
        isolated_nodes = list(nx.isolates(graph))
        if isolated_nodes and len(isolated_nodes) < len(graph.nodes):
            logger.warning(f"Isolated nodes detected: {isolated_nodes}")

        # 检查连通性
        if not nx.is_weakly_connected(graph):
            components = list(nx.weakly_connected_components(graph))
            logger.warning(f"DAG is not fully connected. Components: {components}")

        return True

    def to_dict(self) -> Dict:
        """序列化为字典"""
        return {
            "dag_id": self.dag_id,
            "name": self.name,
            "version": self.version,
            "nodes": [node.to_dict() for node in self.nodes.values()],
            "edges": [edge.to_dict() for edge in self.edges],
            "created_at": self.created_at.isoformat(),
            "updated_at": self.updated_at.isoformat(),
            "tags": self.tags,
            "description": self.description
        }

class DAGParser:
    """DAG DSL解析器 - 支持YAML和JSON格式"""

    @staticmethod
    def parse_yaml(yaml_content: str) -> DAGDefinition:
        """解析YAML格式的DAG定义"""
        data = yaml.safe_load(yaml_content)
        return DAGParser._parse_dict(data)

    @staticmethod
    def parse_json(json_content: str) -> DAGDefinition:
        """解析JSON格式的DAG定义"""
        data = json.loads(json_content)
        return DAGParser._parse_dict(data)

    @staticmethod
    def parse_file(file_path: Path) -> DAGDefinition:
        """从文件解析DAG定义"""
        content = file_path.read_text(encoding='utf-8')
        if file_path.suffix in ['.yaml', '.yml']:
            return DAGParser.parse_yaml(content)
        elif file_path.suffix == '.json':
            return DAGParser.parse_json(content)
        else:
            raise ValueError(f"Unsupported file format: {file_path.suffix}")

    @staticmethod
    def _parse_dict(data: Dict) -> DAGDefinition:
        """从字典解析DAG定义"""
        dag = DAGDefinition(
            dag_id=data['dag_id'],
            name=data['name'],
            version=data.get('version', '1.0')
        )

        dag.description = data.get('description', '')
        dag.tags = data.get('tags', [])

        # 解析节点
        for node_data in data.get('nodes', []):
            node = DAGNode(
                node_id=node_data['node_id'],
                name=node_data['name'],
                node_type=NodeType(node_data['node_type']),
                agent_id=node_data.get('agent_id'),
                config=node_data.get('config', {}),
                timeout=node_data.get('timeout', 300),
                retry_count=node_data.get('retry_count', 3),
                retry_delay=node_data.get('retry_delay', 5),
                condition_expr=node_data.get('condition_expr'),
                metadata=node_data.get('metadata', {})
            )
            dag.add_node(node)

        # 解析边
        for edge_data in data.get('edges', []):
            edge = DAGEdge(
                source_node_id=edge_data['source_node_id'],
                target_node_id=edge_data['target_node_id'],
                edge_type=EdgeType(edge_data.get('edge_type', 'success')),
                condition_value=edge_data.get('condition_value'),
                weight=edge_data.get('weight', 1.0)
            )
            dag.add_edge(edge)

        dag.validate()
        return dag

# 使用示例
if __name__ == "__main__":
    # 创建并配置DAG
    dag = DAGDefinition("test_dag", "测试工作流")

    # 添加节点
    dag.add_node(DAGNode("task1", "任务1", NodeType.AGENT_TASK, agent_id="agent_a"))
    dag.add_node(DAGNode("task2", "任务2", NodeType.AGENT_TASK, agent_id="agent_b"))
    dag.add_node(DAGNode("task3", "任务3", NodeType.DATA_TRANSFORM))

    # 添加边（定义依赖关系）
    dag.add_edge(DAGEdge("task1", "task2"))
    dag.add_edge(DAGEdge("task2", "task3"))

    # 验证DAG
    dag.validate()
```

**YAML DSL示例**：

```
# example_dag.yaml
dag_id: "customer_service_workflow"
name: "智能客服处理流程"
version: "2.1"
description: "多Agent协同处理的客户服务工作流"
tags: ["customer-service", "production"]

nodes:
  - node_id: "intent_recognition"
    name: "意图识别"
    node_type: "agent_task"
    agent_id: "nlu_agent"
    config:
      model: "gpt-4"
      temperature: 0.3
      max_tokens: 500
    timeout: 30
    retry_count: 2

  - node_id: "sentiment_analysis"
    name: "情感分析"
    node_type: "agent_task"
    agent_id: "sentiment_agent"
    timeout: 20

  - node_id: "route_decision"
    name: "路由决策"
    node_type: "condition"
    condition_expr: "result.sentiment == 'negative' and result.priority == 'high'"

  - node_id: "escalation_handler"
    name: "升级处理"
    node_type: "agent_task"
    agent_id: "escalation_agent"

  - node_id: "auto_response"
    name: "自动回复"
    node_type: "agent_task"
    agent_id: "response_agent"

edges:
  - source_node_id: "intent_recognition"
    target_node_id: "sentiment_analysis"
    edge_type: "success"

  - source_node_id: "sentiment_analysis"
    target_node_id: "route_decision"
    edge_type: "success"

  - source_node_id: "route_decision"
    target_node_id: "escalation_handler"
    edge_type: "conditional"
    condition_value: true

  - source_node_id: "route_decision"
    target_node_id: "auto_response"
    edge_type: "conditional"
    condition_value: false
```

### 11.1.3 拓扑排序与并行调度

```
from concurrent.futures import ThreadPoolExecutor, as_completed
import heapq
from threading import Lock
from contextlib import asynccontextmanager
from typing import Tuple, Optional

class TaskStatus(Enum):
    """任务状态枚举"""
    PENDING = "pending"
    RUNNING = "running"
    SUCCESS = "success"
    FAILED = "failed"
    SKIPPED = "skipped"
    TIMEOUT = "timeout"

@dataclass
class TaskResult:
    """任务执行结果"""
    node_id: str
    status: TaskStatus
    result: Any = None
    error: Optional[Exception] = None
    start_time: datetime = None
    end_time: datetime = None
    duration_ms: float = 0
    retry_count: int = 0

class TopologicalScheduler:
    """拓扑调度器 - 实现基于依赖关系的并行调度"""

    def __init__(self, dag: DAGDefinition, max_workers: int = 4):
        self.dag = dag
        self.max_workers = max_workers
        self.graph = dag.get_graph()
        self.task_status: Dict[str, TaskStatus] = {}
        self.task_results: Dict[str, TaskResult] = {}
        self._lock = Lock()
        self._execution_log: List[Dict] = []

        # 初始化所有任务状态
        for node_id in self.graph.nodes():
            self.task_status[node_id] = TaskStatus.PENDING

    def get_ready_tasks(self) -> List[str]:
        """
        获取当前可执行的任务列表
        基于Kahn算法的变种：找出所有入度已满足且状态为PENDING的节点
        """
        ready_tasks = []

        for node_id in self.graph.nodes():
            if self.task_status.get(node_id) != TaskStatus.PENDING:
                continue

            # 获取所有前驱节点
            predecessors = list(self.graph.predecessors(node_id))

            # 如果没有前驱节点，说明可以执行
            if not predecessors:
                ready_tasks.append(node_id)
                continue

            # 检查所有前驱节点是否都已完成
            all_predecessors_done = all(
                self.task_status.get(pred) == TaskStatus.SUCCESS
                for pred in predecessors
            )

            # 检查是否有失败的前驱（需要根据边的类型决定）
            has_failed_predecessor = any(
                self.task_status.get(pred) in [TaskStatus.FAILED, TaskStatus.TIMEOUT]
                for pred in predecessors
            )

            if all_predecessors_done and not has_failed_predecessor:
                ready_tasks.append(node_id)

        return ready_tasks

    def get_topological_order(self) -> List[str]:
        """获取拓扑排序结果"""
        return list(nx.topological_sort(self.graph))

    def get_critical_path(self) -> Tuple[List[str], float]:
        """
        计算关键路径（最长路径）
        返回：(路径上的节点列表, 总耗时)
        """
        try:
            path = nx.dag_longest_path(self.graph)
            total_duration = sum(
                self.dag.nodes[node_id].timeout
                for node_id in path
            )
            return path, total_duration
        except nx.NetworkXUnfeasible:
            return [], 0

    async def execute_async(
        self,
        executor: Callable[[str, Dict], Any],
        context: Dict[str, Any],
        on_task_complete: Optional[Callable[[TaskResult], None]] = None
    ) -> Dict[str, TaskResult]:
        """
        异步并行执行DAG
        """
        logger.info(f"Starting async DAG execution: {self.dag.dag_id}")

        while True:
            ready_tasks = self.get_ready_tasks()

            if not ready_tasks:
                remaining = [
                    nid for nid, status in self.task_status.items()
                    if status in [TaskStatus.PENDING, TaskStatus.RUNNING]
                ]
                if not remaining:
                    break
                for nid in remaining:
                    self.task_status[nid] = TaskStatus.SKIPPED
                    self.task_results[nid] = TaskResult(
                        node_id=nid,
                        status=TaskStatus.SKIPPED,
                        error=Exception("Skipped due to dependency failure")
                    )
                break

            tasks = []
            for node_id in ready_tasks[:self.max_workers]:
                self.task_status[node_id] = TaskStatus.RUNNING
                task = asyncio.create_task(
                    self._execute_single_task(node_id, executor, context)
                )
                tasks.append((node_id, task))

            for node_id, task in tasks:
                result = await task
                self.task_results[node_id] = result
                self.task_status[node_id] = result.status

                if on_task_complete:
                    on_task_complete(result)

                self._log_execution(result)

        logger.info(f"DAG execution completed: {self.dag.dag_id}")
        return self.task_results

    async def _execute_single_task(self, node_id: str, executor: Callable, context: Dict) -> TaskResult:
        """执行单个任务（含重试逻辑）"""
        node = self.dag.nodes[node_id]
        start_time = datetime.now()
        last_error = None

        for attempt in range(node.retry_count + 1):
            try:
                result = await asyncio.wait_for(executor(node_id, context), timeout=node.timeout)
                end_time = datetime.now()
                duration = (end_time - start_time).total_seconds() * 1000
                return TaskResult(node_id=node_id, status=TaskStatus.SUCCESS, result=result,
                                 start_time=start_time, end_time=end_time, duration_ms=duration, retry_count=attempt)
            except asyncio.TimeoutError:
                last_error = TimeoutError(f"Task {node_id} timed out after {node.timeout}s")
            except Exception as e:
                last_error = e

            if attempt < node.retry_count:
                await asyncio.sleep(node.retry_delay * (2 ** attempt))

        end_time = datetime.now()
        duration = (end_time - start_time).total_seconds() * 1000
        status = TaskStatus.TIMEOUT if isinstance(last_error, TimeoutError) else TaskStatus.FAILED
        return TaskResult(node_id=node_id, status=status, error=last_error,
                         start_time=start_time, end_time=end_time, duration_ms=duration, retry_count=node.retry_count)

class DynamicDAGBuilder:
    """动态DAG生成器 - 支持运行时动态添加步骤"""

    def __init__(self, base_dag: DAGDefinition):
        self.base_dag = base_dag
        self.dynamic_nodes: Dict[str, DAGNode] = {}
        self.dynamic_edges: List[DAGEdge] = []
        self._version_counter = 0

    def add_dynamic_node(self, node_id: str, name: str, node_type: NodeType, after_nodes: List[str], **kwargs) -> 'DynamicDAGBuilder':
        node = DAGNode(node_id=f"dynamic_{node_id}", name=f"[动态] {name}", node_type=node_type, **kwargs)
        self.dynamic_nodes[node.node_id] = node
        for source_id in after_nodes:
            self.dynamic_edges.append(DAGEdge(source_node_id=source_id, target_node_id=node.node_id))
        return self

    def build(self) -> DAGDefinition:
        self._version_counter += 1
        new_dag = DAGDefinition(dag_id=self.base_dag.dag_id, name=self.base_dag.name,
                               version=f"{self.base_dag.version}.{self._version_counter}")
        for node in self.base_dag.nodes.values():
            new_dag.add_node(node)
        for edge in self.base_dag.edges:
            new_dag.add_edge(edge)
        for node in self.dynamic_nodes.values():
            new_dag.add_node(node)
        for edge in self.dynamic_edges:
            new_dag.add_edge(edge)
        new_dag.validate()
        return new_dag
```

### 11.1.4 DAG版本管理与回滚

```
import shutil
import pickle

class DAGVersionManager:
    """DAG版本管理器 - 实现版本控制与回滚功能"""

    def __init__(self, storage_path: Path):
        self.storage_path = storage_path
        self.versions_path = storage_path / "versions"
        self.current_version_file = storage_path / "current.json"
        self.metadata_file = storage_path / "metadata.json"
        self.versions_path.mkdir(parents=True, exist_ok=True)
        self._load_metadata()

    def _load_metadata(self):
        if self.metadata_file.exists():
            with open(self.metadata_file, 'r') as f:
                self.metadata = json.load(f)
        else:
            self.metadata = {"versions": [], "current_version": None}

    def save_version(self, dag: DAGDefinition, message: str = "") -> str:
        content_hash = hashlib.sha256(json.dumps(dag.to_dict(), sort_keys=True).encode()).hexdigest()[:12]
        version_id = f"v{len(self.metadata['versions']) + 1}_{content_hash}"
        version_dir = self.versions_path / version_id
        version_dir.mkdir(exist_ok=True)

        dag_file = version_dir / "dag.json"
        with open(dag_file, 'w', encoding='utf-8') as f:
            json.dump(dag.to_dict(), f, indent=2, ensure_ascii=False)

        snapshot_file = version_dir / "dag.snapshot"
        with open(snapshot_file, 'wb') as f:
            pickle.dump(dag, f)

        version_info = {"version_id": version_id, "hash": content_hash, "timestamp": datetime.now().isoformat(),
                       "message": message, "node_count": len(dag.nodes), "edge_count": len(dag.edges)}
        self.metadata["versions"].append(version_info)
        self.metadata["current_version"] = version_id
        self._save_metadata()
        logger.info(f"Saved DAG version: {version_id}")
        return version_id

    def rollback(self, target_version_id: str) -> bool:
        target_dir = self.versions_path / target_version_id
        if not target_dir.exists():
            return False
        dag = self.load_version(target_version_id)
        if not dag:
            return False

        current_dag = self.load_version()
        if current_dag:
            self.save_version(current_dag, f"Pre-rollback snapshot before {target_version_id}")

        self.metadata["current_version"] = target_version_id
        self._save_metadata()
        logger.info(f"Rolled back to version: {target_version_id}")
        return True

    def load_version(self, version_id: str = None) -> Optional[DAGDefinition]:
        if version_id is None:
            version_id = self.metadata.get("current_version")
        if not version_id:
            return None
        version_dir = self.versions_path / version_id
        if not version_dir.exists():
            raise FileNotFoundError(f"Version {version_id} not found")

        snapshot_file = version_dir / "dag.snapshot"
        if snapshot_file.exists():
            with open(snapshot_file, 'rb') as f:
                return pickle.load(f)
        return None
```

## 11.2 Agent间消息通信机制

### 11.2.1 消息通信架构总览

```
┌─────────────────────────────────────────────────────────────────────┐
│                     Multi-Agent 消息通信架构                         │
├─────────────────────────────────────────────────────────────────────┤
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐              │
│  │ Agent A │  │ Agent B │  │ Agent C │  │ Agent D │              │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘              │
│       └────────────┴────────────┴────────────┘                     │
│                            │                                       │
│              ┌─────────────▼─────────────┐                        │
│              │     Message Router        │                        │
│              └─────────────┬─────────────┘                        │
│         ┌──────────────────┼──────────────────┐                   │
│         ▼                  ▼                  ▼                   │
│  ┌────────────┐    ┌────────────┐    ┌────────────┐             │
│  │ Redis Pub  │    │   Kafka    │    │  Direct    │             │
│  │   /Sub     │    │  Queue     │    │  Channel   │             │
│  └────────────┘    └────────────┘    └────────────┘             │
└─────────────────────────────────────────────────────────────────────┘
```

### 11.2.2 基于Redis Pub/Sub的实时消息总线

```
import redis.asyncio as aioredis
from typing import Callable, Awaitable, Optional, Any, Dict, List
from dataclasses import dataclass, field
from enum import Enum
import asyncio
import uuid
import msgpack
import logging
import json
import traceback

class MessageType(Enum):
    REQUEST = "request"
    RESPONSE = "response"
    BROADCAST = "broadcast"
    EVENT = "event"
    HEARTBEAT = "heartbeat"

class MessagePriority(Enum):
    LOW = 0
    NORMAL = 1
    HIGH = 2
    CRITICAL = 3

@dataclass
class AgentMessage:
    message_id: str = field(default_factory=lambda: str(uuid.uuid4()))
    sender_id: str = ""
    receiver_id: str = ""
    message_type: MessageType = MessageType.REQUEST
    priority: MessagePriority = MessagePriority.NORMAL
    topic: str = ""
    payload: Dict[str, Any] = field(default_factory=dict)
    correlation_id: str = ""
    timestamp: float = field(default_factory=time.time)
    ttl: int = 3600
    metadata: Dict[str, Any] = field(default_factory=dict)

    def is_expired(self) -> bool:
        return (time.time() - self.timestamp) > self.ttl

    def to_dict(self) -> Dict:
        return {"message_id": self.message_id, "sender_id": self.sender_id, "receiver_id": self.receiver_id,
                "message_type": self.message_type.value, "priority": self.priority.value, "topic": self.topic,
                "payload": self.payload, "correlation_id": self.correlation_id, "timestamp": self.timestamp}

    @classmethod
    def from_dict(cls, data: Dict) -> 'AgentMessage':
        return cls(message_id=data["message_id"], sender_id=data["sender_id"], receiver_id=data.get("receiver_id", ""),
                   message_type=MessageType(data["message_type"]), payload=data.get("payload", {}),
                   correlation_id=data.get("correlation_id", ""), timestamp=data.get("timestamp", time.time()))

class RedisMessageBus:
    """基于Redis Pub/Sub的消息总线"""

    def __init__(self, redis_url: str = "redis://localhost:6379/0", serializer_format: str = "msgpack"):
        self.redis_url = redis_url
        self.serializer_format = serializer_format
        self.redis: Optional[aioredis.Redis] = None
        self.pubsub: Optional[aioredis.client.PubSub] = None
        self.subscriptions: Dict[str, List[Callable]] = {}
        self._running = False
        self.stats = {"messages_sent": 0, "messages_received": 0, "errors": 0}

    async def connect(self):
        self.redis = aioredis.from_url(self.redis_url, decode_responses=False, max_connections=20)
        self.pubsub = self.redis.pubsub()
        await self.pubsub.ping()

    async def publish(self, message: AgentMessage) -> bool:
        if not self.redis:
            raise RuntimeError("Not connected to Redis")
        try:
            serialized = msgpack.packb(message.to_dict(), use_bin_type=True)
            channel = f"agent:{message.topic}" if message.topic else "agent:broadcast"
            await self.redis.publish(channel, serialized)
            if message.receiver_id:
                await self.redis.publish(f"agent:direct:{message.receiver_id}", serialized)
            self.stats["messages_sent"] += 1
            return True
        except Exception as e:
            logger.error(f"Failed to publish: {e}")
            return False

    async def subscribe(self, topic: str, handler: Callable[[AgentMessage], Awaitable[None]]):
        if not self.pubsub:
            raise RuntimeError("PubSub not initialized")
        channel = f"agent:{topic}"
        await self.pubsub.subscribe(channel)
        if topic not in self.subscriptions:
            self.subscriptions[topic] = []
        self.subscriptions[topic].append(handler)
        if not self._running:
            self._running = True
            asyncio.create_task(self._message_listener())

    async def _message_listener(self):
        try:
            async for message in self.pubsub.listen():
                if message["type"] == "message":
                    try:
                        msg = AgentMessage.from_dict(msgpack.unpackb(message["data"], raw=False))
                        if not msg.is_expired():
                            self.stats["messages_received"] += 1
                            handlers = self.subscriptions.get(msg.topic or "broadcast", [])
                            for handler in handlers:
                                await handler(msg)
                    except Exception as e:
                        logger.error(f"Handler error: {e}")
        except asyncio.CancelledError:
            pass
```

### 11.2.3 基于Kafka的持久化消息队列

```
from kafka import KafkaProducer, KafkaConsumer
from kafka.admin import KafkaAdminClient, NewTopic
from typing import Optional
from dataclasses import dataclass

@dataclass
class KafkaConfig:
    bootstrap_servers: str = "localhost:9092"
    group_id: str = "agent-group"
    auto_offset_reset: str = "earliest"
    enable_auto_commit: bool = True
    session_timeout_ms: int = 10000

class DeliveryGuarantee(Enum):
    AT_MOST_ONCE = "at_most_once"
    AT_LEAST_ONCE = "at_least_once"
    EXACTLY_ONCE = "exactly_once"

class KafkaMessageQueue:
    """基于Kafka的持久化消息队列"""

    def __init__(self, config: KafkaConfig):
        self.config = config
        self.producer: Optional[KafkaProducer] = None
        self.consumer: Optional[KafkaConsumer] = None
        self.stats = {"messages_produced": 0, "messages_consumed": 0}

    async def connect(self):
        loop = asyncio.get_event_loop()
        self.producer = KafkaProducer(
            bootstrap_servers=self.config.bootstrap_servers.split(","),
            key_serializer=lambda k: k.encode('utf-8') if k else None,
            value_serializer=lambda v: msgpack.packb(v.to_dict(), use_bin_type=True) if hasattr(v, 'to_dict') else v,
            acks="all", retries=3, compression_type="lz4", enable_idempotence=True
        )

    async def send(self, topic: str, message: AgentMessage, guarantee: DeliveryGuarantee = DeliveryGuarantee.AT_LEAST_ONCE) -> bool:
        if not self.producer:
            raise RuntimeError("Producer not initialized")
        try:
            future = self.producer.send(topic=topic, value=message.to_dict())
            record_metadata = future.get(timeout=10)
            self.stats["messages_produced"] += 1
            return True
        except Exception as e:
            logger.error(f"Send failed: {e}")
            return False

    async def consume(self, topics: List[str], handler: Callable, guarantee: DeliveryGuarantee = DeliveryGuarantee.AT_LEAST_ONCE):
        self.consumer = KafkaConsumer(
            *topics,
            bootstrap_servers=self.config.bootstrap_servers.split(","),
            group_id=self.config.group_id,
            value_deserializer=lambda m: AgentMessage.from_dict(msgpack.unpackb(m, raw=False)),
            auto_offset_reset=self.config.auto_offset_reset,
            enable_auto_commit=self.config.enable_auto_commit
        )
        for message in self.consumer:
            try:
                await handler(message.value)
                self.stats["messages_consumed"] += 1
            except Exception as e:
                logger.error(f"Consume error: {e}")
```

### 11.2.4 消息序列化与投递保证

```
class IdempotencyChecker:
    """幂等性检查器 - 用于Exactly-Once语义"""

    def __init__(self, redis_client: aioredis.Redis, window_seconds: int = 3600):
        self.redis = redis_client
        self.window = window_seconds

    async def is_duplicate(self, message_id: str) -> bool:
        key = f"idempotency:{message_id}"
        is_new = await self.redis.set(key, "1", nx=True, ex=self.window)
        return is_new is None

class DeduplicationFilter:
    """消息去重过滤器"""

    def __init__(self, redis_client: aioredis.Redis, window_seconds: int = 3600):
        self.redis = redis_client
        self.window = window_seconds
        self._seen_hashes: set = set()

    async def should_process(self, message: AgentMessage) -> bool:
        import hashlib
        content = json.dumps({"sender_id": message.sender_id, "topic": message.topic, "payload": message.payload}, sort_keys=True)
        hash_key = hashlib.sha256(content.encode()).hexdigest()[:16]
        if hash_key in self._seen_hashes:
            return False
        exists = await self.redis.exists(f"dedup:{hash_key}")
        if exists:
            self._seen_hashes.add(hash_key)
            return False
        await self.redis.set(f"dedup:{hash_key}", "1", ex=self.window)
        self._seen_hashes.add(hash_key)
        return True
```

## 11.3 分布式状态管理

### 11.3.1 分布式状态管理架构

```
┌─────────────────────────────────────────────────────────────────────┐
│                      分布式状态管理架构                               │
├─────────────────────────────────────────────────────────────────────┤
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐              │
│  │ Agent A │  │ Agent B │  │ Agent C │  │ Agent D │              │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘              │
│       └────────────┴────────────┴────────────┘                     │
│              ┌─────────────▼─────────────┐                        │
│              │    State Manager Proxy    │                        │
│              └─────────────┬─────────────┘                        │
│  ┌─────────────────────────┼─────────────────────────┐           │
│  ▼                         ▼                         ▼           │
│ ┌─────────┐          ┌──────────┐           ┌────────────┐       │
│ │Redis    │          │Snapshot │           │  Conflict  │       │
│ │Cluster  │◄────────►│ Store    │           │ Resolver   │       │
│ └─────────┘          └──────────┘           │ (CRDT)     │       │
│                                             └────────────┘       │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │                  Checkpoint & Recovery                       │  │
│  │  定时快照 → 增量Checkpoint → 状态恢复 → 日志回放            │  │
│  └─────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### 11.3.2 Redis Cluster状态存储实现

```
from enum import Enum
from contextlib import asynccontextmanager
import threading

class StateScope(Enum):
    SESSION = "session"
    AGENT = "agent"
    WORKFLOW = "workflow"
    GLOBAL = "global"

@dataclass
class StateEntry:
    key: str
    value: Any
    scope: StateScope
    version: int = 1
    ttl: Optional[int] = None

    def to_dict(self) -> Dict:
        return {"key": self.key, "value": self.value, "scope": self.scope.value, "version": self.version, "ttl": self.ttl}

class DistributedStateManager:
    """基于Redis Cluster的分布式状态管理器"""

    def __init__(self, cluster_nodes: List[str], password: str = None, default_ttl: int = 3600, local_cache_size: int = 10000):
        self.cluster_nodes = cluster_nodes
        self.password = password
        self.default_ttl = default_ttl
        self.redis_cluster = None
        self.local_cache: Dict[str, tuple] = {}
        self.cache_lock = threading.Lock()
        self.local_cache_size = local_cache_size
        self.stats = {"reads": 0, "writes": 0, "cache_hits": 0, "cache_misses": 0}

    async def connect(self):
        from redis.cluster import RedisCluster
        self.redis_cluster = RedisCluster(host=self.cluster_nodes[0].split(":")[0],
                                         port=int(self.cluster_nodes[0].split(":")[1]),
                                         password=self.password, decode_responses=False)
        await self.redis_cluster.ping()

    def _make_key(self, scope: StateScope, key: str) -> str:
        return f"state:{scope.value}:{key}"

    async def get_state(self, scope: StateScope, key: str, use_cache: bool = True) -> Optional[Any]:
        full_key = self._make_key(scope, key)
        self.stats["reads"] += 1
        if use_cache:
            with self.cache_lock:
                if full_key in self.local_cache:
                    cached_value, expiry = self.local_cache[full_key]
                    if time.time() < expiry:
                        self.stats["cache_hits"] += 1
                        return cached_value
            self.stats["cache_misses"] += 1

        data = await self.redis_cluster.get(full_key)
        if data:
            entry = json.loads(data.decode('utf-8'))
            if use_cache:
                self._update_local_cache(full_key, entry["value"])
            return entry["value"]
        return None

    async def set_state(self, scope: StateScope, key: str, value: Any, ttl: int = None) -> bool:
        full_key = self._make_key(scope, key)
        ttl = ttl or self.default_ttl
        self.stats["writes"] += 1
        entry = StateEntry(key=key, value=value, scope=scope, ttl=ttl).to_dict()
        await self.redis_cluster.set(full_key, json.dumps(entry), ex=ttl)
        self._update_local_cache(full_key, value)
        return True

    def _update_local_cache(self, key: str, value: Any):
        with self.cache_lock:
            if len(self.local_cache) >= self.local_cache_size:
                oldest_key = min(self.local_cache.keys(), lambda k: self.local_cache[k][1])
                del self.local_cache[oldest_key]
            self.local_cache[key] = (value, time.time() + 60)

class ConcurrentModificationError(Exception):
    pass
```

### 11.3.3 状态快照与Checkpoint机制

```
import pickle, gzip, aiofiles
from pathlib import Path
from dataclasses import dataclass
from enum import Enum

class CheckpointType(Enum):
    FULL = "full"
    INCREMENTAL = "incremental"
    PERIODIC = "periodic"

@dataclass
class CheckpointMetadata:
    checkpoint_id: str
    checkpoint_type: CheckpointType
    timestamp: float
    scope: StateScope
    size_bytes: int
    parent_checkpoint_id: Optional[str] = None

class SnapshotStore:
    """快照存储"""

    def __init__(self, base_path: Path):
        self.base_path = base_path
        self.base_path.mkdir(parents=True, exist_ok=True)

    async def save_snapshot(self, checkpoint_id: str, data: Dict, metadata: CheckpointMetadata) -> str:
        scope_dir = self.base_path / metadata.scope.value
        scope_dir.mkdir(exist_ok=True)
        filepath = scope_dir / f"{checkpoint_id}.snapshot.gz"
        serialized = gzip.compress(pickle.dumps(data))
        async with aiofiles.open(filepath, 'wb') as f:
            await f.write(serialized)
        return str(filepath)

    async def load_snapshot(self, checkpoint_id: str, scope: StateScope) -> Optional[Dict]:
        filepath = self.base_path / scope.value / f"{checkpoint_id}.snapshot.gz"
        if filepath.exists():
            async with aiofiles.open(filepath, 'rb') as f:
                return pickle.loads(gzip.decompress(await f.read()))
        return None

class CheckpointManager:
    """Checkpoint管理器"""

    def __init__(self, state_manager: DistributedStateManager, snapshot_store: SnapshotStore, checkpoint_interval: int = 60):
        self.state_manager = state_manager
        self.snapshot_store = snapshot_store
        self.checkpoint_interval = checkpoint_interval
        self.checkpoint_history: Dict[StateScope, List[CheckpointMetadata]] = {s: [] for s in StateScope}
        self._last_state_snapshot = None

    async def create_checkpoint(self, scope: StateScope, force_full: bool = False) -> CheckpointMetadata:
        import uuid
        checkpoint_id = f"ckpt_{int(time.time()*1000)}_{uuid.uuid4().hex[:8]}"
        current_state = await self.state_manager.get_states_by_scope(scope)
        metadata = CheckpointMetadata(checkpoint_id=checkpoint_id, checkpoint_type=CheckpointType.FULL,
                                      timestamp=time.time(), scope=scope, size_bytes=len(pickle.dumps(current_state)))
        await self.snapshot_store.save_snapshot(checkpoint_id, current_state, metadata)
        self.checkpoint_history[scope].append(metadata)
        self._last_state_snapshot = current_state.copy()
        return metadata

    async def restore_from_checkpoint(self, checkpoint_id: str, scope: StateScope) -> bool:
        snapshot_data = await self.snapshot_store.load_snapshot(checkpoint_id, scope)
        if snapshot_data:
            for key, value in snapshot_data.items():
                await self.state_manager.set_state(scope, key, value)
            return True
        return False
```

### 11.3.4 CRDT冲突检测与解决

```
@dataclass
class VectorClock:
    clock: Dict[str, int] = field(default_factory=dict)

    def increment(self, node_id: str):
        self.clock[node_id] = self.clock.get(node_id, 0) + 1

    def merge(self, other: 'VectorClock'):
        for node in set(self.clock) | set(other.clock):
            self.clock[node] = max(self.clock.get(node, 0), other.clock.get(node, 0))

    def happens_before(self, other: 'VectorClock') -> bool:
        at_least_one_less = False
        for node in set(self.clock) | set(other.clock):
            if self.clock.get(node, 0) > other.clock.get(node, 0):
                return False
            if self.clock.get(node, 0) < other.clock.get(node, 0):
                at_least_one_less = True
        return at_least_one_less

class GCounter:
    """仅增长计数器CRDT"""
    def __init__(self):
        self.counts: Dict[str, int] = {}

    def increment(self, node_id: str, amount: int = 1):
        self.counts[node_id] = self.counts.get(node_id, 0) + amount

    def value(self) -> int:
        return sum(self.counts.values())

    def merge(self, other: 'GCounter'):
        for node_id, count in other.counts.items():
            self.counts[node_id] = max(self.counts.get(node_id, 0), count)

class LWWRegister:
    """最后写入胜出寄存器"""
    def __init__(self):
        self.value = None
        self.timestamp = 0
        self.node_id = ""

    def set(self, value, node_id: str, timestamp=None):
        ts = timestamp or time.time() * 1000
        if ts >= self.timestamp:
            self.value = value
            self.timestamp = ts
            self.node_id = node_id

    def merge(self, other: 'LWWRegister'):
        if other.timestamp >= self.timestamp:
            self.value = other.value
            self.timestamp = other.timestamp

class CRDTStateManager:
    """CRDT状态管理器"""

    def __init__(self, node_id: str, state_manager: DistributedStateManager):
        self.node_id = node_id
        self.state_manager = state_manager
        self.crdt_states = {}

    async def init_crdt(self, key: str, crdt_type, initial_value=None):
        if crdt_type == "counter":
            crdt = GCounter()
        elif crdt_type == "register":
            crdt = LWWRegister()
            if initial_value:
                crdt.set(initial_value, self.node_id)
        self.crdt_states[key] = crdt
        await self.state_manager.set_state(StateScope.GLOBAL, f"crdt:{key}", crdt.__dict__)

    async def update_crdt(self, key: str, operation: str, **kwargs):
        crdt = self.crdt_states[key]
        if operation == "increment":
            crdt.increment(self.node_id, kwargs.get("amount", 1))
        elif operation == "set":
            crdt.set(kwargs["value"], self.node_id)
        await self.state_manager.set_state(StateScope.GLOBAL, f"crdt:{key}", crdt.__dict__)
```

## 11.4 故障恢复与补偿机制

### 11.4.1 故障恢复架构总览

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Saga 编排器                                        │
│  步骤1(正向) → 步骤2(正向) → 步骤3(正向) → 步骤4(正向)               │
│     ↑补偿       ↑补偿       ↑补偿       ↑补偿                      │
│  补偿1 ← 补偿2 ← 补偿3 ← 补偿4                                   │
├─────────────────────────────────────────────────────────────────────┤
│  监控层: 超时检测 | 死锁预防 | 心跳监控 | 异常告警                    │
│  重试策略: 固定间隔 | 指数退避 | 抖动(Jitter) | 电路熔断              │
└─────────────────────────────────────────────────────────────────────┘
```

### 11.4.2 Saga分布式事务模式

```
from enum import Enum
from dataclasses import dataclass, field

class SagaStatus(Enum):
    PENDING = "pending"
    RUNNING = "running"
    COMPENSATING = "compensating"
    COMPLETED = "completed"
    COMPENSATED = "compensated"
    FAILED = "failed"

@dataclass
class SagaStep:
    step_id: str
    name: str
    execute: Callable
    compensate: Callable
    timeout: int = 30
    retry_count: int = 3
    is_compensatable: bool = True

@dataclass
class SagaExecution:
    saga_id: str
    status: SagaStatus
    steps: List = field(default_factory=list)
    global_context: Dict = field(default_factory=dict)
    error: Optional[str] = None

class SagaOrchestrator:
    """Saga编排器 - 编排式分布式事务"""

    def __init__(self, saga_type: str):
        self.saga_type = saga_type
        self.steps: List[SagaStep] = []

    def add_step(self, step: SagaStep) -> 'SagaOrchestrator':
        step.step_id = step.step_id or f"step_{len(self.steps)}"
        self.steps.append(step)
        return self

    async def execute(self, initial_context: Dict = None) -> SagaExecution:
        saga_id = f"saga_{uuid.uuid4().hex[:12]}"
        execution = SagaExecution(saga_id=saga_id, status=SagaStatus.RUNNING, global_context=initial_context or {})

        completed_steps = []
        for step in self.steps:
            try:
                result = await asyncio.wait_for(step.execute(execution.global_context), timeout=step.timeout)
                execution.steps.append({"step_id": step.step_id, "status": "completed", "result": result})
                completed_steps.append(step)
                if result:
                    execution.global_context.update(result)
            except Exception as e:
                execution.status = SagaStatus.COMPENSATING
                execution.error = str(e)
                # 反向补偿
                for comp_step in reversed(completed_steps):
                    if comp_step.is_compensatable:
                        try:
                            await comp_step.compensate(execution.global_context)
                        except Exception as comp_e:
                            logger.error(f"Compensation failed: {comp_e}")
                execution.status = SagaStatus.COMPENSATED
                break
        else:
            execution.status = SagaStatus.COMPLETED

        return execution

# 使用示例
async def saga_example():
    async def reserve_inventory(ctx): return {"reservation_id": f"res_{uuid.uuid4().hex[:8]}"}
    async def compensate_reserve(ctx): return True
    async def process_payment(ctx):
        if ctx.get("amount", 0) > 10000: raise ValueError("Amount exceeds limit")
        return {"txn_id": f"txn_{uuid.uuid4().hex[:8]}"}
    async def compensate_payment(ctx): return True

    orchestrator = SagaOrchestrator("order_fulfillment")
    orchestrator.add_step(SagaStep("reserve_inventory", "预留库存", reserve_inventory, compensate_reserve))
    orchestrator.add_step(SagaStep("process_payment", "处理支付", process_payment, compensate_payment))

    result = await orchestrator.execute({"amount": 299.99})
    print(f"Saga Status: {result.status.value}")
```

### 11.4.3 超时检测与死锁预防

```
class TimeoutDetector:
    """超时检测器"""
    def __init__(self, default_timeout=30.0):
        self.default_timeout = default_timeout
        self.pending_operations = {}

    def register_operation(self, op_id, timeout=None):
        self.pending_operations[op_id] = {"start_time": time.time(), "timeout": timeout or self.default_timeout}

    def check_timeouts(self):
        now = time.time()
        timed_out = [(oid, info) for oid, info in self.pending_operations.items()
                     if now - info["start_time"] > info["timeout"]]
        return timed_out

class DeadlockPrevention:
    """死锁预防系统"""
    def __init__(self, lock_timeout=60.0):
        self.resource_locks = {}
        self.wait_graph = defaultdict(set)
        self.lock_timeout = lock_timeout

    async def acquire_lock(self, agent_id, resource_id):
        if resource_id in self.resource_locks:
            existing = self.resource_locks[resource_id]
            if existing.owner_id != agent_id:
                self.wait_graph[agent_id].add(existing.owner_id)
                if self._detect_deadlock(agent_id):
                    return False
                await asyncio.wait_for(self._wait_for_release(resource_id), timeout=self.lock_timeout)

        self.resource_locks[resource_id] = type('Lock', (), {'owner_id': agent_id, 'acquired_at': time.time()})()
        return True

    def _detect_deadlock(self, agent_id):
        visited, stack = set(), set()
        def dfs(node):
            visited.add(node); stack.add(node)
            for neighbor in self.wait_graph.get(node, set()):
                if neighbor not in visited:
                    if dfs(neighbor): return True
                elif neighbor in stack: return True
            stack.remove(node); return False
        return dfs(agent_id)

    async def _wait_for_release(self, resource_id):
        while resource_id in self.resource_locks:
            await asyncio.sleep(0.1)
```

## 11.5 Agent生命周期管理

### 11.5.1 架构总览

```
┌─────────────────────────────────────────────────────────────────────┐
│                   Agent 生命周期管理                                  │
├─────────────────────────────────────────────────────────────────────┤
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐       │
│  │ 注册发现  │ → │健康检查  │ → │优雅启停  │ → │热更新    │       │
│  │Registry  │   │Probe    │   │Graceful │   │Hot Reload│       │
│  └──────────┘   └──────────┘   └──────────┘   └──────────┘       │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                 服务注册中心 (etcd/Consul)                   │   │
│  │  Agent_1:127.0.0.1:8001  Agent_2:127.0.0.1:8002 ...        │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

### 11.5.2 核心实现代码

```
from dataclasses import dataclass, field
from enum import Enum
import asyncio
import hashlib
import time

class AgentState(Enum):
    CREATED = "created"
    STARTING = "starting"
    RUNNING = "running"
    DRAINING = "draining"      # 正在排空请求
    STOPPING = "stopping"
    STOPPED = "stopped"
    ERROR = "error"

@dataclass
class AgentInfo:
    agent_id: str
    agent_type: str
    host: str
    port: int
    state: AgentState = AgentState.CREATED
    capabilities: List[str] = field(default_factory=list)
    metadata: Dict = field(default_factory=dict)
    registered_at: float = field(default_factory=time.time)
    last_heartbeat: float = field(default_factory=time.time)

class AgentRegistry:
    """Agent注册与发现服务"""

    def __init__(self, redis_client: aioredis.Redis):
        self.redis = redis_client
        self.registry_prefix = "agent:registry:"
        self.heartbeat_prefix = "agent:heartbeat:"
        self.heartbeat_interval = 10  # 秒
        self.heartbeat_timeout = 30  # 超过30秒无心跳视为下线

    async def register(self, agent_info: AgentInfo) -> bool:
        """注册Agent"""
        key = f"{self.registry_prefix}{agent_info.agent_id}"
        data = json.dumps({
            "agent_id": agent_info.agent_id,
            "agent_type": agent_info.agent_type,
            "host": agent_info.host,
            "port": agent_info.port,
            "state": agent_info.state.value,
            "capabilities": agent_info.capabilities,
            "registered_at": agent_info.registered_at
        })

        await self.redis.set(key, data)
        await self.heartbeat(agent_info.agent_id)
        logger.info(f"Agent registered: {agent_info.agent_id}")
        return True

    async def deregister(self, agent_id: str):
        """注销Agent"""
        await self.redis.delete(f"{self.registry_prefix}{agent_id}")
        await self.redis.delete(f"{self.heartbeat_prefix}{agent_id}")
        logger.info(f"Agent deregistered: {agent_id}")

    async def heartbeat(self, agent_id: str):
        """发送心跳"""
        key = f"{self.heartbeat_prefix}{agent_id}"
        await self.redis.set(key, str(time.time()), ex=self.heartbeat_timeout)

    async def discover(self, agent_type: str = None, capability: str = None) -> List[AgentInfo]:
        """发现Agent"""
        agents = []
        cursor = 0
        while True:
            cursor, keys = await self.redis.scan(cursor, match=f"{self.registry_prefix}*", count=100)
            if keys:
                values = await self.redis.mget(keys)
                for val in values:
                    if val:
                        info_dict = json.loads(val.decode())
                        # 过滤条件
                        if agent_type and info_dict.get("agent_type") != agent_type:
                            continue
                        if capability and capability not in info_dict.get("capabilities", []):
                            continue
                        # 检查心跳
                        hb_key = f"{self.heartbeat_prefix}{info_dict['agent_id']}"
                        heartbeat = await self.redis.get(hb_key)
                        if heartbeat and (time.time() - float(heartbeat)) < self.heartbeat_timeout:
                            agents.append(AgentInfo(**info_dict))
            if cursor == 0:
                break
        return agents

class HealthChecker:
    """健康检查器 - Liveness和Readiness Probe"""

    def __init__(self, agent_id: str, registry: AgentRegistry):
        self.agent_id = agent_id
        self.registry = registry
        self.liveness_probe: Optional[Callable] = None
        self.readiness_probe: Optional[Callable] = None
        self._healthy = True
        self._ready = False
        self._check_task: Optional[asyncio.Task] = None

    def set_liveness_probe(self, probe: Callable[[], Awaitable[bool]]):
        """设置存活探针 - 检测Agent进程是否存活"""
        self.liveness_probe = probe

    def set_readiness_probe(self, probe: Callable[[], Awaitable[bool]]):
        """设置就绪探针 - 检测Agent是否准备好接收流量"""
        self.readiness_probe = probe

    async def start_checks(self, interval: int = 10):
        """启动定期检查"""
        self._check_task = asyncio.create_task(self._check_loop(interval))

    async def stop_checks(self):
        if self._check_task:
            self._check_task.cancel()

    async def _check_loop(self, interval):
        while True:
            try:
                # Liveness检查
                if self.liveness_probe:
                    self._healthy = await self.liveness_probe()

                # Readiness检查
                if self.readiness_probe:
                    self._ready = await self.readiness_probe()

                # 更新注册信息中的状态
                await self.registry.heartbeat(self.agent_id)

            except Exception as e:
                logger.error(f"Health check error: {e}")
                self._healthy = False

            await asyncio.sleep(interval)

    def is_live(self) -> bool:
        return self._healthy

    def is_ready(self) -> bool:
        return self._ready and self._healthy

class GracefulShutdown:
    """优雅关闭管理器"""

    def __init__(self, agent_id: str, registry: AgentRegistry, health_checker: HealthChecker):
        self.agent_id = agent_id
        self.registry = registry
        self.health_checker = health_checker
        self._shutdown_event = asyncio.Event()
        self._draining = False
        self._active_requests = 0
        self._max_wait_time = 30  # 最大等待时间

    async def wait_for_shutdown(self):
        """等待关闭信号"""
        await self._shutdown_event.wait()

    async def initiate_shutdown(self):
        """发起优雅关闭"""
        logger.info(f"Initiating graceful shutdown for {self.agent_id}")
        self._draining = True

        # 标记为不就绪，停止接收新请求
        self.health_checker._ready = False

        # 更新注册状态
        # await self.registry.update_state(self.agent_id, AgentState.DRAINING)

        # 等待活跃请求完成或超时
        deadline = time.time() + self._max_wait_time
        while self._active_requests > 0 and time.time() < deadline:
            logger.info(f"Waiting for {self._active_requests} active requests to complete...")
            await asyncio.sleep(1)

        if self._active_requests > 0:
            logger.warning(f"Force shutdown with {self._active_requests} active requests")

        # 注销服务
        await self.registry.deregister(self.agent_id)
        logger.info(f"Graceful shutdown completed for {self.agent_id}")

    def on_request_start(self):
        """请求开始时调用"""
        if self._draining:
            raise ServiceUnavailableError("Service is draining")
        self._active_requests += 1

    def on_request_complete(self):
        """请求完成时调用"""
        self._active_requests = max(0, self._active_requests - 1)

class HotReloadManager:
    """Agent热更新管理器"""

    def __init__(self, agent_id: str, config_path: Path):
        self.agent_id = agent_id
        self.config_path = config_path
        self._watcher_task: Optional[asyncio.Task] = None
        self._last_hash: str = ""
        self._reload_callbacks: List[Callable] = []

    def on_reload(self, callback: Callable):
        """注册重载回调"""
        self._reload_callbacks.append(callback)

    async def start_watching(self, interval: int = 5):
        """开始监控文件变化"""
        self._last_hash = self._compute_hash()
        self._watcher_task = asyncio.create_task(self._watch_loop(interval))

    async def stop_watching(self):
        if self._watcher_task:
            self._watcher_task.cancel()

    def _compute_hash(self) -> str:
        if self.config_path.exists():
            content = self.config_path.read_bytes()
            return hashlib.md5(content).hexdigest()
        return ""

    async def _watch_loop(self, interval):
        while True:
            try:
                await asyncio.sleep(interval)
                current_hash = self._compute_hash()
                if current_hash and current_hash != self._last_hash:
                    logger.info(f"Configuration changed, initiating hot reload...")
                    self._last_hash = current_hash
                    await self._perform_reload()
            except asyncio.CancelledError:
                break
            except Exception as e:
                logger.error(f"Watch loop error: {e}")

    async def _perform_reload(self):
        """执行热重载"""
        for callback in self._reload_callbacks:
            try:
                if asyncio.iscoroutinefunction(callback):
                    await callback()
                else:
                    callback()
            except Exception as e:
                logger.error(f"Reload callback error: {e}")

class ServiceUnavailableError(Exception):
    pass
```

## 11.6 性能优化

### 11.6.1 架构总览

```
┌─────────────────────────────────────────────────────────────────────┐
│                      性能优化策略                                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    Agent 对象池                                │   │
│  │  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐              │   │
│  │  │Agent1│ │Agent2│ │Agent3│ │Agent4│ │Agent5│  (复用)    │   │
│  │  └─────┘ └─────┘ └─────┘ └─────┘ └─────┘              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                 多级缓存体系                                  │   │
│  │  L1: 内存缓存 → L2: Redis缓存 → L3: 分布式缓存             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │              并发控制 (Semaphore/RateLimiter)                │   │
│  │  令牌桶算法 | 漏桶算法 | 滑动窗口 | 固定窗口               │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 11.6.2 性能优化核心实现

```
from collections import deque
from typing import Dict, Any, Optional, Callable, Awaitable
from dataclasses import dataclass, field
from queue import Queue
import asyncio
import time
import threading
from abc import ABC, abstractmethod

class ObjectPool:
    """
    Agent对象池 - Object Pool模式
    复用昂贵的Agent实例，减少创建销毁开销
    """

    def __init__(
        self,
        factory: Callable[[], Any],
        min_size: int = 5,
        max_size: int = 20,
        max_idle_time: float = 300,
        validate_fn: Optional[Callable[[Any], bool]] = None
    ):
        self.factory = factory
        self.min_size = min_size
        self.max_size = max_size
        self.max_idle_time = max_idle_time
        self.validate_fn = validate_fn or (lambda obj: True)

        self._pool: deque = deque()
        self._in_use: Dict[int, Any] = {}
        self._lock = threading.Lock()
        self._created_count = 0
        self._stats = {
            "hits": 0,
            "misses": 0,
            "evictions": 0,
            "creations": 0
        }

        # 预热池
        self._warm_up()

    def _warm_up(self):
        """预热对象池"""
        with self._lock:
            for _ in range(self.min_size):
                obj = self._create_object()
                self._pool.append(obj)

    def _create_object(self) -> Any:
        """创建新对象"""
        obj = self.factory()
        obj._pool_created_time = time.time()
        self._created_count += 1
        self._stats["creations"] += 1
        return obj

    def acquire(self, timeout: float = 10.0) -> Any:
        """
        从池中获取对象
        Returns:
            可用的Agent实例
        """
        with self._lock:
            # 尝试从池中获取
            while self._pool:
                obj = self._pool.popleft()

                # 验证对象有效性
                if self.validate_fn(obj) and self._is_valid(obj):
                    self._stats["hits"] += 1
                    self._in_use[id(obj)] = obj
                    return obj
                else:
                    # 对象已失效，丢弃
                    self._stats["evictions"] += 1

            # 池为空，创建新对象（如果未达上限）
            if self._created_count < self.max_size:
                obj = self._create_object()
                self._in_use[id(obj)] = obj
                return obj

        # 达到上限，等待归还
        # 实际项目中应使用Condition等待
        self._stats["misses"] += 1
        raise PoolExhaustedException(f"Pool exhausted (max={self.max_size})")

    def release(self, obj: Any):
        """归还对象到池中"""
        with self._lock:
            obj_id = id(obj)
            if obj_id in self._in_use:
                del self._in_use[obj_id]

                # 如果池未满，归还；否则销毁
                if len(self._pool) < self.max_size:
                    obj._pool_created_time = time.time()
                    self._pool.append(obj)
                else:
                    # 池满，直接丢弃（实际应调用destroy方法）
                    pass

    def _is_valid(self, obj: Any) -> bool:
        """检查对象是否有效（未超时）"""
        created_time = getattr(obj, '_pool_created_time', time.time())
        return (time.time() - created_time) < self.max_idle_time

    def get_stats(self) -> Dict:
        """获取池统计信息"""
        with self._lock:
            return {
                **self.stats,
                "pool_size": len(self._pool),
                "in_use": len(self._in_use),
                "total_created": self._created_count
            }

    def resize(self, new_min: int, new_max: int):
        """调整池大小"""
        with self._lock:
            self.min_size = new_min
            self.max_size = new_max

class PoolExhaustedException(Exception):
    pass

class RequestBatcher:
    """
    请求批量合并器
    将多个小请求合并为大批量请求，减少网络往返
    """

    def __init__(
        self,
        batch_size: int = 10,
        batch_timeout: float = 0.05,  # 50ms
        max_batch_size: int = 100,
        processor: Callable[[List], Awaitable[Any]] = None
    ):
        self.batch_size = batch_size
        self.batch_timeout = batch_timeout
        self.max_batch_size = max_batch_size
        self.processor = processor

        self._pending_requests: List[tuple] = []  # (request, future)
        self._batch_timer: Optional[asyncio.TimerHandle] = None
        self._lock = asyncio.Lock()

        self.stats = {
            "batches_processed": 0,
            "total_requests": 0,
            "avg_batch_size": 0
        }

    async def submit(self, request: Any) -> Any:
        """
        提交请求（可能被批处理）
        Returns:
            该请求的结果
        """
        future = asyncio.get_event_loop().create_future()

        async with self._lock:
            self._pending_requests.append((request, future))
            self.stats["total_requests"] += 1

            # 启动批处理定时器（如果尚未启动）
            if self._batch_timer is None:
                self._batch_timer = asyncio.get_event_loop().call_later(
                    self.batch_timeout,
                    self._flush
                )

            # 如果达到批次大小，立即刷新
            if len(self._pending_requests) >= self.batch_size:
                self._cancel_timer()
                asyncio.create_task(self._flush())

        return await future

    async def _flush(self):
        """刷新当前批次"""
        async with self._lock:
            if not self._pending_requests:
                return

            # 取出当前批次
            batch = self._pending_requests[:]
            self._pending_requests = []
            self._cancel_timer()

        # 处理批次
        try:
            requests = [req for req, _ in batch]
            results = await self.processor(requests)

            # 分发结果
            for (_, future), result in zip(batch, results):
                if not future.done():
                    future.set_result(result)

            self.stats["batches_processed"] += 1
            avg_size = self.stats["total_requests"] / max(self.stats["batches_processed"], 1)
            self.stats["avg_batch_size"] = round(avg_size, 2)

        except Exception as e:
            # 所有请求都失败
            for _, future in batch:
                if not future.done():
                    future.set_exception(e)

    def _cancel_timer(self):
        """取消批处理定时器"""
        if self._batch_timer:
            self._batch_timer.cancel()
            self._batch_timer = None

class MultiLevelCache:
    """
    多级缓存策略
    L1: 内存缓存（最快，容量最小）
    L2: Redis缓存（较快，容量中等）
    L3: 分布式缓存（较慢，容量最大）
    """

    def __init__(
        self,
        redis_client: aioredis.Redis,
        l1_max_size: int = 10000,
        l1_ttl: int = 60,
        l2_ttl: int = 3600,
        prefix: str = "cache:"
    ):
        self.redis = redis_client
        self.prefix = prefix

        # L1: 内存缓存（LRU近似）
        self.l1_cache: Dict[str, tuple] = {}  # key -> (value, expiry)
        self.l1_max_size = l1_max_size
        self.l1_ttl = l1_ttl
        self.l1_lock = threading.Lock()

        # TTL设置
        self.l2_ttl = l2_ttl

        # 统计
        self.stats = {
            "l1_hits": 0,
            "l2_hits": 0,
            "l1_misses": 0,
            "l2_misses": 0
        }

    async def get(self, key: str) -> Optional[Any]:
        """
        获取缓存值（逐级查找）
        """
        full_key = f"{prefix}:{key}"

        # L1查找
        with self.l1_lock:
            if full_key in self.l1_cache:
                value, expiry = self.l1_cache[full_key]
                if time.time() < expiry:
                    self.stats["l1_hits"] += 1
                    return value
                else:
                    del self.l1_cache[full_key]

        self.stats["l1_misses"] += 1

        # L2查找（Redis）
        try:
            data = await self.redis.get(full_key)
            if data:
                self.stats["l2_hits"] += 1
                value = json.loads(data.decode('utf-8'))

                # 回填L1
                self._set_l1(full_key, value)
                return value
        except Exception as e:
            logger.error(f"L2 cache error: {e}")

        self.stats["l2_misses"] += 1
        return None

    async def set(self, key: str, value: Any, ttl: int = None):
        """
        设置缓存值（同时写入各级）
        """
        full_key = f"{prefix}:{key}"
        cache_ttl = ttl or self.l2_ttl

        # 写入L1
        self._set_l1(full_key, value, cache_ttl)

        # 写入L2（异步）
        try:
            await self.redis.set(
                full_key,
                json.dumps(value, ensure_ascii=False),
                ex=cache_ttl
            )
        except Exception as e:
            logger.error(f"Cache set error: {e}")

    def _set_l1(self, key: str, value: Any, ttl: int = None):
        """写入L1缓存"""
        with self.l1_lock:
            # 淘汰策略：如果满了，删除最老的条目
            if len(self.l1_cache) >= self.l1_max_size:
                oldest_key = min(
                    self.l1_cache.keys(),
                    lambda k: self.l1_cache[k][1]
                )
                del self.l1_cache[oldest_key]

            self.l1_cache[key] = (
                value,
                time.time() + (ttl or self.l1_ttl)
            )

    async def invalidate(self, key: str):
        """使缓存失效"""
        full_key = f"{prefix:{key}"

        with self.l1_lock:
            self.l1_cache.pop(full_key, None)

        await self.redis.delete(full_key)

    async def clear_all(self):
        """清空所有缓存"""
        with self.l1_lock:
            self.l1_cache.clear()

        # 清空L2（需谨慎）
        cursor = 0
        while True:
            cursor, keys = await self.redis.scan(cursor, match=f"{self.prefix}*", count=100)
            if keys:
                await self.redis.delete(*keys)
            if cursor == 0:
                break

    def get_stats(self) -> Dict:
        total = self.stats["l1_hits"] + self.stats["l2_hits"] + self.stats["l1_misses"]
        hit_rate = (self.stats["l1_hits"] + self.stats["l2_hits"]) / max(total, 1) * 100

        return {
            **self.stats,
            "hit_rate": f"{hit_rate:.2f}%",
            "l1_size": len(self.l1_cache)
        }

class RateLimiter:
    """
    速率限制器 - 支持多种算法
    """

    def __init__(self, algorithm: str = "token_bucket"):
        self.algorithm = algorithm
        self.limiters: Dict[str, Any] = {}

    def create_limiter(
        self,
        key: str,
        rate: float = 10.0,  # 每秒请求数
        burst: int = 20,      # 突发容量
        algorithm: str = None
    ) -> 'RateLimitAlgorithm':
        """创建限流器实例"""
        algo = algorithm or self.algorithm

        if algo == "token_bucket":
            limiter = TokenBucketRateLimiter(rate, burst)
        elif algo == "leaky_bucket":
            limiter = LeakyBucketRateLimiter(rate, burst)
        elif algo == "sliding_window":
            limiter = SlidingWindowLimiter(rate, burst)
        elif algo == "fixed_window":
            limiter = FixedWindowLimiter(rate, burst)
        else:
            raise ValueError(f"Unknown algorithm: {algo}")

        self.limiters[key] = limiter
        return limiter

    def get_limiter(self, key: str) -> Optional['RateLimitAlgorithm']:
        return self.limiters.get(key)

class RateLimitAlgorithm(ABC):
    """速率限制算法基类"""

    @abstractmethod
    async def acquire(self, amount: int = 1) -> bool:
        """尝试获取许可"""
        pass

    @abstractmethod
    def available(self) -> int:
        """获取可用许可数"""
        pass

class TokenBucketRateLimiter(RateLimitAlgorithm):
    """令牌桶算法"""

    def __init__(self, rate: float, capacity: int):
        self.rate = rate  # 每秒添加的令牌数
        self.capacity = capacity  # 桶容量
        self.tokens = capacity
        self.last_refill = time.time()
        self._lock = asyncio.Lock()

    async def acquire(self, amount: int = 1) -> bool:
        async with self._lock:
            self._refill()
            if self.tokens >= amount:
                self.tokens -= amount
                return True
            return False

    def available(self) -> int:
        self._refill()
        return int(self.tokens)

    def _refill(self):
        """补充令牌"""
        now = time.time()
        elapsed = now - self.last_refill
        self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
        self.last_refill = now

class LeakyBucketRateLimiter(RateLimitAlgorithm):
    """漏桶算法"""

    def __init__(self, rate: float, capacity: int):
        self.rate = rate  # 漏水速率（每秒处理数）
        self.capacity = capacity  # 桶容量
        self.water_level = 0
        self.last_leak = time.time()
        self._lock = asyncio.Lock()

    async def acquire(self, amount: int = 1) -> bool:
        async with self._lock:
            self._leak()
            if self.water_level + amount <= self.capacity:
                self.water_level += amount
                return True
            return False

    def available(self) -> int:
        self._leak()
        return max(0, int(self.capacity - self.water_level))

    def _leak(self):
        """漏水"""
        now = time.time()
        elapsed = now - self.last_leak
        self.water_level = max(0, self.water_level - elapsed * self.rate)
        self.last_leak = now

class SlidingWindowLimiter(RateLimitAlgorithm):
    """滑动窗口限流"""

    def __init__(self, rate: float, window_seconds: float = 1.0):
        self.rate = rate
        self.window = window_seconds
        self.requests: deque = deque()  # (timestamp,)
        self._lock = asyncio.Lock()

    async def acquire(self, amount: int = 1) -> bool:
        async with self._lock:
            now = time.time()

            # 清除过期记录
            while self.requests and self.requests[0] <= now - self.window:
                self.requests.popleft()

            # 检查是否允许
            if len(self.requests) + amount <= int(self.rate * self.window):
                for _ in range(amount):
                    self.requests.append(now)
                return True
            return False

    def available(self) -> int:
        now = time.time()
        while self.requests and self.requests[0] <= now - self.window:
            self.requests.popleft()
        return max(0, int(self.rate * self.window) - len(self.requests))

class FixedWindowLimiter(RateLimitAlgorithm):
    """固定窗口限流"""

    def __init__(self, rate: float, window_seconds: float = 1.0):
        self.rate = rate
        self.window = window_seconds
        self.current_count = 0
        self.window_start = time.time()
        self._lock = asyncio.Lock()

    async def acquire(self, amount: int = 1) -> bool:
        async with self._lock:
            now = time.time()

            # 检查是否需要重置窗口
            if now - self.window_start >= self.window:
                self.current_count = 0
                self.window_start = now

            if self.current_count + amount <= self.rate:
                self.current_count += amount
                return True
            return False

    def available(self) -> int:
        now = time.time()
        if now - self.window_start >= self.window:
            return int(self.rate)
        return max(0, int(self.rate) - self.current_count)

# 使用示例
async def performance_example():
    """性能优化整合示例"""

    # 1. 创建Agent对象池
    def create_agent():
        class SimpleAgent:
            def __init__(self):
                self.id = uuid.uuid4().hex[:8]
                print(f"Created agent {self.id}")

            def process(self, text):
                return f"Processed by {self.id}: {text}"
        return SimpleAgent()

    pool = ObjectPool(factory=create_agent, min_size=3, max_size=10)

    # 获取并使用Agent
    agent = pool.acquire()
    result = agent.process("Hello World")
    print(result)
    pool.release(agent)

    print(f"Pool stats: {pool.get_stats()}")

    # 2. 创建多级缓存
    redis = aioredis.from_url("redis://localhost:6379/0")
    await redis.connect()
    cache = MultiLevelCache(redis)

    await cache.set("user:123", {"name": "Alice", "role": "admin"})
    user = await cache.get("user:123")
    print(f"Cached user: {user}")

    # 再次访问应该命中L1
    user2 = await cache.get("user:123")
    print(f"L1 hit user: {user2}")

    print(f"Cache stats: {cache.get_stats()}")

    # 3. 创建速率限制器
    rate_limiter = RateLimiter("token_bucket")
    api_limiter = rate_limiter.create_limiter("api_calls", rate=10, burst=20)

    # 模拟API调用
    for i in range(15):
        allowed = await api_limiter.acquire()
        print(f"Request {i+1}: {'allowed' if allowed else 'rate limited'}")
        if not allowed:
            break

    print(f"Remaining tokens: {api_limiter.available()}")
```

## 11.7 总结与最佳实践

### 11.7.1 架构设计原则

在构建Multi-Agent生产级协作系统时，应遵循以下核心原则：

**1. 设计即故障（Design for Failure）**

- 所有组件都可能失败，必须假设网络分区、进程崩溃、硬件故障
- 每个操作都需要明确的错误处理和重试策略
- 关键状态必须持久化，不能仅依赖内存

**2. 最终一致性（Eventual Consistency）**

- 在分布式系统中，强一致性会严重损害性能和可用性
- 采用CRDT等数据结构实现无冲突复制
- 通过版本向量和因果追踪保证数据的最终一致性

**3. 可观测性优先（Observability First）**

- 每个组件都必须输出结构化的日志、指标和追踪信息
- 建立全链路追踪能力，能够跟踪一个请求经过的所有Agent
- 设置合理的告警阈值，确保问题能及时发现

**4. 渐进增强（Progressive Enhancement）**

- 从简单的单机版开始，逐步增加分布式能力
- 先保证正确性，再优化性能
- 保持向后兼容的接口设计

### 11.7.2 生产环境部署建议

| 组件 | 推荐配置 | 备注 |
| --- | --- | --- |
| Redis Cluster | 最少3主3从 | 启用AOF持久化 |
| Kafka | 3+ Broker，副本因子≥3 | 启用事务以支持Exactly-Once |
| Agent实例 | Kubernetes Deployment | 配置HPA自动扩缩容 |
| 监控 | Prometheus + Grafana | 收集自定义指标 |
| 日志 | ELK/Loki Stack | 结构化JSON日志 |
| 追踪 | Jaeger/Zipkin | 分布式链路追踪 |

### 11.7.3 性能调优参数参考

```
# 推荐的生产环境配置
dag_engine:
  max_parallel_tasks: 10
  task_timeout: 300
  retry_base_delay: 1.0
  retry_max_delay: 60.0
  checkpoint_interval: 60

messaging:
  redis_pool_size: 20
  kafka_batch_size: 16384
  kafka_linger_ms: 5
  message_compression: lz4

state_management:
  redis_connection_pool: 50
  local_cache_size: 10000
  local_cache_ttl: 60
  checkpoint_retention: 72h  # 保留3天

performance:
  agent_pool_min: 5
  agent_pool_max: 50
  request_batch_size: 10
  request_batch_timeout_ms: 50
  rate_limit_rps: 100
  rate_limit_burst: 200
```

本章详细介绍了Multi-Agent生产级协作架构的六大核心模块，每个模块都包含了完整的Python实现代码和生产级的设计考量。这些代码可以直接作为企业AI中台项目的基础框架，根据具体业务需求进行定制和扩展。

---
原文链接：https://mp.weixin.qq.com/s?__biz=MzIwMTI1MDU3MQ%3D%3D&mid=2247484576&idx=1&sn=9cec111204c7ca64b1f98386cb8dc048&chksm=96f186c4a1860fd27ae97c8c05838074f94c45a21900c3cc40bbdc8dcd4c8de505298eee0fec
