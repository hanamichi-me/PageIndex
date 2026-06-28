# 企业级知识库系统 — 基于 PageIndex 的非向量 RAG 平台

## 项目背景
我们要基于开源项目 PageIndex（树形层级索引 + LLM推理检索）构建一个企业级知识库平台，
替代传统的向量数据库方案。PageIndex 的核心优势是：不做 embedding、不做 chunking，
而是将文档构建为层级树结构，由 LLM Agent 推理导航到相关页面后生成答案。

现有开源代码仅支持 PDF/Markdown 两种格式，没有 Web 服务、没有前端、没有用户体系、
没有异步任务处理，架构上不具备企业级扩展性。

## 核心需求

### 1. 技术架构
- 后端框架：FastAPI（Python）
- 前端：简洁实用的 Web UI（可用 Vue/React 或轻量方案如 Jinja2+HTMX）
- 异步任务：Celery + Redis（或类似方案）处理文档解析
- 数据库：PostgreSQL（元数据、用户、文档记录）+ 文件存储（文档原件和索引JSON）
- 架构模式：分层架构（API层 → Service层 → Pipeline层 → Storage层）
- 可观测性：日志、任务状态追踪

### 2. 文档处理 Pipeline（核心重点）
设计可扩展的文档解析 Pipeline，支持以下文件类型：

| 文件类型 | 解析策略 |
|---------|---------|
| 文本型 PDF | PyPDF2/PyMuPDF 提取文本 → PageIndex 树构建 |
| 图片型/扫描型 PDF | LLM Vision API（如 GPT-4o/Qwen-VL）逐页识别 → 转为结构化文本 → PageIndex 树构建 |
| Markdown (.md) | 现有 PageIndex md_to_tree 直接使用 |
| Word (.doc/.docx) | python-docx 解析，处理规则：忽略批注/注释、忽略删除线文字、提取附件单独处理 |
| Excel (.xlsx/.xls) | openpyxl 解析，处理：多sheet、sheet内多表格检测、嵌入图片用 LLM Vision 识别、不规范表格智能识别 |
| 纯文本 (.txt/.csv/.log) | 直接读取，按段落/行结构化 |
| HTML/网页 | BeautifulSoup 提取正文 |
| JIRA 链接 | 通过 JIRA REST API（或 MCP 协议）拉取 issue 内容，含描述、评论、附件 |

Pipeline 架构要求：
- 策略模式：每种文件类型一个 Parser，统一接口
- 预处理 → 文本提取 → 结构化 → PageIndex 树构建 → 存储
- 每个 Parser 可独立迭代，后续可针对复杂场景增强（如Excel图片、Word附件）
- 解析状态追踪：pending → processing → completed / failed

### 3. Web 前端功能

**知识库管理页面：**
- 文档列表（上传时间、状态、文件类型、大小）
- 上传文档（拖拽上传，支持多文件）
- 异步解析状态显示（进度条或状态标签）
- 删除文档

**Chatbot 对话页面：**
- 输入问题，基于知识库检索并生成答案
- 展示引用来源（文档名 + 页码/章节）
- 对话历史管理
- 支持选择知识库范围

**批量问答页面：**
- 下载 Excel 模板（含 question / answer 两列）
- 用户上传填好问题的 Excel
- 点击"批量生成答案"，后台异步逐条生成
- 完成后下载包含答案的 Excel 文件
- 显示处理进度

### 4. 企业级架构考量（先设计好扩展点，当前可简化实现）
- **多租户/多用户**：用户注册登录、每个用户拥有独立知识库
- **权限控制**：知识库级别的访问权限（RBAC）
- **API 认证**：JWT Token
- **可扩展性**：后续可加 Worker 节点水平扩展解析能力
- **审计日志**：关键操作记录

### 5. LLM 集成
- 通过 LiteLLM 支持多模型（OpenAI、Qwen、Claude 等）
- 可配置不同环节使用不同模型：
  - 文档结构解析：较便宜的模型（qwen-plus）
  - 图片识别：视觉模型（GPT-4o / Qwen-VL）
  - 问答生成：较强的模型（GPT-4o / qwen-max / Claude）
- 模型配置通过环境变量或管理页面设置

### 6. 项目结构建议
enterprise-kb/
├── backend/
│   ├── app/
│   │   ├── main.py              # FastAPI 入口
│   │   ├── api/                  # 路由层
│   │   ├── services/             # 业务逻辑层
│   │   ├── pipeline/             # 文档解析 Pipeline
│   │   │   ├── base.py           # Parser 基类
│   │   │   ├── pdf_parser.py
│   │   │   ├── vision_pdf_parser.py
│   │   │   ├── word_parser.py
│   │   │   ├── excel_parser.py
│   │   │   ├── markdown_parser.py
│   │   │   └── jira_parser.py
│   │   ├── core/                 # PageIndex 核心（封装原始库）
│   │   ├── models/               # 数据库 ORM
│   │   ├── schemas/              # Pydantic 模型
│   │   ├── tasks/                # Celery 异步任务
│   │   └── config.py             # 配置管理
│   ├── requirements.txt
│   └── alembic/                  # 数据库迁移
├── frontend/
│   ├── ...                       # 前端代码
├── docker-compose.yml
└── README.md

### 7. 实施优先级（分阶段）
- **Phase 1（MVP）**：FastAPI + 文本PDF/MD解析 + 简单前端 + 单用户 Chatbot
- **Phase 2**：Word/Excel解析 + 图片PDF(Vision) + 批量问答 + 异步任务
- **Phase 3**：多用户 + 权限 + JIRA集成 + 复杂文档场景增强
- **Phase 4**：性能优化 + 监控 + 部署方案 + 水平扩展

## 请求
请基于以上需求，进行完整的架构设计和实施规划：
1. 确认技术选型（前端方案、数据库、任务队列、文件存储）
2. 设计详细的系统架构图（模块关系、数据流）
3. 设计文档处理 Pipeline 的接口和扩展机制
4. 设计数据库表结构
5. 规划 API 接口设计
6. 给出 Phase 1 的详细实现计划
7. 对每个复杂文档场景给出处理策略建议