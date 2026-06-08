# Deep Research Agent

多智能体深度检索与报告生成平台。系统基于 DeepAgents、LangChain/LangGraph 和 FastAPI，将网络搜索、数据库查询、RAGFlow 知识库检索和文档生成能力编排为一个可流式监控的 AI 研究助手。

## 功能特性

- 多智能体编排：主 Agent 负责任务规划，按需调用网络搜索、数据库查询和知识库检索子 Agent。
- 联网检索：通过 Tavily 获取公开网页信息，并将结构化结果回传给主 Agent。
- 内部知识检索：对接 RAGFlow，支持从企业知识库中查询非公开资料。
- 数据库分析：封装 MySQL 表列表、表预览和 SQL 查询工具，用于结构化业务数据检索。
- 报告生成：支持生成 Markdown，并可转换为 PDF。
- 实时进度：FastAPI + WebSocket 推送子 Agent 调用、执行状态、输出文件目录和最终结果。

## 目录结构

```text
app/                       # 知识库导入/查询示例流程
deep_search_pro/
  agent/                   # 主 Agent、子 Agent 和提示词
  api/                     # FastAPI 服务、WebSocket 监控和上下文管理
  prompt/                  # YAML 形式的系统提示词配置
  rawflow/                 # RAGFlow 连接示例
  tools/                   # 搜索、数据库、RAGFlow、Markdown/PDF 工具
  utils/                   # 路径和文档转换工具
```

## 快速开始

```bash
cd deep_search_pro
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```

修改 `.env` 中的模型、搜索、知识库和数据库配置后启动服务：

```bash
python api/server.py
```

常用接口：

- `POST /api/task`：提交研究任务
- `POST /api/upload`：上传任务参考文件
- `GET /api/files`：查看生成文件
- `GET /api/download`：下载生成文件
- `WS /ws/{thread_id}`：订阅任务执行进度

## 环境变量

仓库只保留 `deep_search_pro/.env.example`。真实 API Key、RAGFlow 地址、Tavily Key、数据库密码等请放在本地 `.env`，不要提交到 Git。

## 安全说明

提交前已将示例 API Key、RAGFlow Key、Tavily Key、公网服务地址和课程品牌标识替换为占位符或中性描述，并通过 `.gitignore` 排除了 `.env`、运行输出、上传文件、IDE 配置和二进制文档。
