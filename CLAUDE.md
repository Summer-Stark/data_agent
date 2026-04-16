# CLAUDE.md

本文件为 Claude Code（claude.ai/code）在此代码仓库中工作时提供指导。

## 项目简介

Data Agent 是一个基于 AI 的自然语言转 SQL 系统。用户通过聊天界面提交自然语言问题（支持中文），后端运行多步骤 LangGraph 工作流，依次完成元数据检索、LLM 生成 SQL、校验/修正、在数据仓库执行，并通过 SSE 将结果实时流式返回前端。

## 常用命令

### 后端
```bash
# 安装依赖（使用 uv 包管理器）
uv sync

# 启动后端服务（uvicorn，端口 8000）
python main.py
```

### 前端（`data-agent-fronted/`）
```bash
npm install
npm run dev      # 开发服务器，端口 5173，/api 代理至 localhost:8000
npm run build    # 生产构建
```

## 架构说明

### 请求流程
```
用户提问 → POST /api/query → QueryService → LangGraph 工作流 → SSE 流 → 前端
```

### LangGraph 处理管道（`app/agent/`）
核心工作流在 `graph.py` 中定义为顺序状态机，`app/agent/nodes/` 中的节点按顺序执行：

1. `extract_keywords` — 使用 jieba 进行中文分词
2. `recall_column` — Qdrant 向量搜索，召回相关列
3. `recall_value` — Elasticsearch 全文搜索，召回列值
4. `recall_metric` — Qdrant 搜索，召回业务指标
5. `merge_retrieved_info` — 合并检索结果
6. `filter_table` / `filter_metric` — LLM 筛选相关表/指标
7. `add_extra_context` — 补充上下文信息
8. `generate_sql` — LLM 根据 Prompt 模板生成 SQL
9. `validate_sql` — 校验 SQL 语法
10. `correct_sql` — LLM 修正无效 SQL（条件分支）
11. `execute_sql` — 在数据仓库 MySQL 执行 SQL

### 核心分层
- **API 层：** `app/api/routers/query_router.py` — 单一端点 `POST /api/query`，返回 SSE 流
- **服务层：** `app/services/query_service.py` — 调用 LangGraph，逐步流式返回结果
- **Agent 状态：** `app/agent/state.py` — 贯穿所有节点的 `TypedDict` 类型状态
- **数据仓库层：** `app/repositories/` — 异步访问 MySQL（元数据库 + 数仓）、Qdrant、Elasticsearch
- **客户端管理：** `app/clients/` — 单例模式，FastAPI 启动时初始化（`app/core/lifespan.py`）
- **Prompt 模板：** `prompts/*.prompt` — LLM 调用模板（SQL 生成、修正、过滤）

### 配置文件
- `conf/app_config.yaml` — 所有服务的连接信息和参数（MySQL、Qdrant、Elasticsearch、Embedding 模型、LLM）
- `conf/meta_config.yaml` — 表/列/指标的元数据定义，用于初始化向量库
- 配置通过 OmegaConf 在 `app/conf/app_config.py` 中加载

### 数据模型
数据仓库采用星型模型：
- 事实表：`fact_order`（order_id、customer_id、product_id、date_id、region_id、order_quantity、order_amount）
- 维度表：`dim_region`、`dim_customer`、`dim_product`、`dim_date`
- 业务指标（如 GMV、AOV）定义在 `meta_config.yaml` 中

### 可观测性
- 使用 Loguru（`app/core/log.py`），通过 asyncio 上下文变量（`app/core/context.py`）为每个请求注入 `request_id`
- 日志写入 `logs/` 目录，轮转和保留策略在 `app_config.yaml` 中配置

## 技术栈
- **后端：** Python 3.12、FastAPI、LangChain + LangGraph、SQLAlchemy（异步）、asyncmy
- **向量数据库：** Qdrant，使用 BAAI/bge-large-zh-v1.5 Embedding 模型（1024 维，中文优化）
- **全文检索：** Elasticsearch（列值召回）
- **LLM：** OpenAI 兼容 API，在 `app_config.yaml` 的 `llm:` 节点下配置
- **前端：** Vue 3 + Vite（`<script setup>` 单文件组件风格）
