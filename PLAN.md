# 企业级知识库系统 — 架构设计与实施计划

## Context

基于开源项目 PageIndex（非向量 RAG：树形层级索引 + LLM 推理检索）构建企业级知识库平台。  
现状：PageIndex 仅是 Python 库，支持文本 PDF/Markdown，无 Web 服务、前端、用户体系、异步任务。  
目标：完整的企业级平台，支持多文档类型、Chatbot 问答、批量问答、多用户扩展。

---

## 1. 技术选型

| 层面 | 选择 | 理由 |
|------|------|------|
| 后端框架 | FastAPI (Python 3.11+) | async-native，与 PageIndex asyncio 一致，自动 OpenAPI 文档 |
| 前端 | React 18 + Vite + Tailwind CSS + shadcn/ui | Chat UI 生态成熟，组件可定制，构建快 |
| 数据库 | PostgreSQL 16 + SQLAlchemy 2.0 (async) + Alembic | 关系型元数据，成熟可靠 |
| 任务队列 | Celery + Redis | 文档解析/批量问答为耗时任务，需独立 worker 处理 |
| 文件存储 | 本地文件系统 (Phase 1) → S3 兼容 (Phase 3+) | 渐进式，接口抽象好即可 |
| LLM 集成 | LiteLLM (复用 PageIndex 现有) | 统一接口调多厂商 (Qwen/OpenAI/Claude) |
| 消息流 | SSE (Server-Sent Events) | Chat 流式输出，比 WebSocket 简单 |

---

## 2. 系统架构

```
┌─────────────────────────────────────────────────────────┐
│                   React Frontend                         │
│  Documents Page │ Chat Page │ Batch Q&A Page            │
└────────────────────────┬────────────────────────────────┘
                         │ HTTP REST + SSE
                         ▼
┌─────────────────────────────────────────────────────────┐
│                   FastAPI Backend                         │
│                                                          │
│  ┌─── API Layer ───┐                                    │
│  │ Routes + Schemas │                                   │
│  └────────┬─────────┘                                   │
│           ▼                                              │
│  ┌─── Service Layer ───┐                                │
│  │ DocumentService      │                               │
│  │ ChatService          │                               │
│  │ ConversationService  │                               │
│  │ BatchService         │                               │
│  └────────┬─────────────┘                               │
│           ▼                                              │
│  ┌─── Pipeline Layer ───┐     ┌─── Core Layer ───┐     │
│  │ ParserRegistry        │────▶│ PageIndex 封装    │     │
│  │ TextPdfParser         │     │ (index/retrieve) │     │
│  │ VisionPdfParser       │     └──────────────────┘     │
│  │ MarkdownParser        │                               │
│  │ WordParser            │                               │
│  │ ExcelParser           │                               │
│  │ JiraParser            │                               │
│  └────────┬──────────────┘                               │
│           ▼                                              │
│  ┌─── Storage Layer ───┐                                │
│  │ DB Repositories      │                               │
│  │ FileStorage          │                               │
│  └──────────────────────┘                               │
└──────────┬──────────────────────────────────────────────┘
           │
     ┌─────┼─────────────────┐
     ▼     ▼                 ▼
┌────────┐ ┌──────────┐ ┌────────┐
│PostgreSQL│ │File System│ │Redis   │
│(metadata)│ │(docs/JSON)│ │(broker)│
└────────┘ └──────────┘ └───┬────┘
                             │
                    ┌────────▼────────┐
                    │  Celery Workers  │
                    │ (文档解析/批量QA) │
                    └─────────────────┘
                             │
                    ┌────────▼────────┐
                    │    LiteLLM      │
                    │ Qwen/OpenAI/... │
                    └─────────────────┘
```

### 数据流

```
文档上传流程：
  用户上传 → API 保存文件 → DB 记录(pending) → Celery task 启动
  → Parser 提取文本 → PageIndex 构建树 → 保存 index JSON → DB 更新(completed)

问答流程：
  用户提问 → API → ChatService → Retriever (LiteLLM tool-use loop)
  → 加载文档树结构 → LLM 推理选页 → 获取页面内容 → LLM 生成答案
  → SSE 流式返回 tokens + citations

批量问答流程：
  上传 Excel → 解析 questions → Celery task → 逐条 RAG 生成答案
  → 写入 Excel → 标记完成 → 用户下载
```

---

## 3. 文档处理 Pipeline 接口设计

```python
# pipeline/base.py

class FileType(str, Enum):
    PDF = "pdf"
    VISION_PDF = "vision_pdf"
    MARKDOWN = "markdown"
    DOCX = "docx"
    XLSX = "xlsx"
    TXT = "txt"
    HTML = "html"
    CSV = "csv"
    JIRA = "jira"

@dataclass
class ParseResult:
    """Parser 输出，统一格式送入 PageIndex 树构建"""
    file_type: FileType
    content_type: str                    # "pages" (PDF-like) 或 "markdown" (MD-like)
    page_texts: list[dict] | None        # [{"page": 1, "content": "..."}] for PDF-like
    markdown_text: str | None            # 完整 markdown 文本 for MD-like
    metadata: dict                       # title, author, page_count 等
    attachments: list[Path] | None       # Word附件、Excel嵌入图片等，需递归解析

class BaseParser(ABC):
    """所有 Parser 的统一接口"""

    @property
    @abstractmethod
    def supported_extensions(self) -> list[str]: ...

    @property
    @abstractmethod
    def file_type(self) -> FileType: ...

    @abstractmethod
    async def parse(self, file_path: Path, **kwargs) -> ParseResult: ...

    async def detect_subtype(self, file_path: Path) -> str:
        """子类型检测，如 PDF 区分文本型/图片型"""
        return "default"

class ParserRegistry:
    """注册表，文件扩展名 → Parser 实例"""
    def register(self, parser: BaseParser): ...
    def get_parser(self, file_path: Path) -> BaseParser: ...
    def supported_extensions(self) -> list[str]: ...

class DocumentIndexer:
    """编排器：Parser → PageIndex tree → Storage"""
    async def index_document(self, file_path: Path, doc_id: str) -> IndexResult:
        parser = self.registry.get_parser(file_path)
        result = await parser.parse(file_path)

        if result.content_type == "pages":
            # 转为 PageIndex 的 PDF 处理流程
            tree = await self.core.build_tree_from_pages(result.page_texts)
        elif result.content_type == "markdown":
            # 转为 PageIndex 的 Markdown 处理流程
            tree = await self.core.build_tree_from_markdown(result.markdown_text)

        # 处理附件（递归）
        if result.attachments:
            for attachment in result.attachments:
                await self.index_document(attachment, sub_doc_id)

        return IndexResult(doc_id=doc_id, structure=tree, ...)
```

### 扩展机制
- 新增文件类型：实现 `BaseParser` → 注册到 `ParserRegistry` → 完成
- 增强现有 Parser：修改对应 Parser 的 `parse()` 方法，不影响其他
- 子类型路由：如 PDF 通过 `detect_subtype()` 自动选择文本/Vision 解析

---

## 4. 数据库表结构

```sql
-- ==================== 文档管理 ====================

CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    original_filename VARCHAR(512) NOT NULL,
    stored_filename VARCHAR(512) NOT NULL,       -- {uuid}_{original}
    file_type VARCHAR(50) NOT NULL,              -- pdf/markdown/docx/xlsx/...
    file_size BIGINT NOT NULL,
    status VARCHAR(50) NOT NULL DEFAULT 'pending',  -- pending/processing/completed/failed
    progress INTEGER DEFAULT 0,                  -- 0-100 解析进度
    error_message TEXT,
    -- PageIndex 产出
    doc_name VARCHAR(512),
    doc_description TEXT,
    page_count INTEGER,
    line_count INTEGER,
    -- 存储路径
    upload_path VARCHAR(1024) NOT NULL,          -- 原件路径
    index_path VARCHAR(1024),                    -- 树索引 JSON 路径
    -- 扩展字段 (Phase 3: 多用户)
    -- user_id UUID REFERENCES users(id),
    -- knowledge_base_id UUID REFERENCES knowledge_bases(id),
    -- 时间戳
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ==================== 对话管理 ====================

CREATE TABLE conversations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title VARCHAR(512),                          -- 自动从首条消息生成
    -- user_id UUID REFERENCES users(id),        -- Phase 3
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    role VARCHAR(20) NOT NULL,                   -- 'user' / 'assistant'
    content TEXT NOT NULL,
    citations JSONB,                             -- [{doc_id, doc_name, pages, section_title}]
    -- 元数据
    tokens_used INTEGER,
    model_used VARCHAR(100),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ==================== 批量问答 ====================

CREATE TABLE batch_jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    original_filename VARCHAR(512) NOT NULL,
    upload_path VARCHAR(1024) NOT NULL,          -- 上传的 Excel
    result_path VARCHAR(1024),                   -- 生成的结果 Excel
    status VARCHAR(50) NOT NULL DEFAULT 'pending', -- pending/processing/completed/failed
    total_questions INTEGER DEFAULT 0,
    completed_questions INTEGER DEFAULT 0,
    failed_questions INTEGER DEFAULT 0,
    error_message TEXT,
    document_ids JSONB,                          -- 限定知识库范围 [uuid, ...]
    -- user_id UUID REFERENCES users(id),        -- Phase 3
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ==================== Phase 3: 用户与权限 ====================
-- CREATE TABLE users ( ... );
-- CREATE TABLE knowledge_bases ( ... );
-- CREATE TABLE kb_documents ( ... );  -- 知识库-文档关联
-- CREATE TABLE audit_logs ( ... );

-- ==================== 索引 ====================
CREATE INDEX idx_documents_status ON documents(status);
CREATE INDEX idx_documents_created ON documents(created_at DESC);
CREATE INDEX idx_messages_conv ON messages(conversation_id, created_at);
CREATE INDEX idx_batch_status ON batch_jobs(status);
```

---

## 5. API 接口设计

### Documents API
| Method | Path | 说明 |
|--------|------|------|
| POST | `/api/documents/upload` | 上传文件(multipart, 多文件), 返回 doc IDs, 触发异步解析 |
| GET | `/api/documents` | 文档列表(分页, 含状态/进度) |
| GET | `/api/documents/{id}` | 单文档详情 |
| DELETE | `/api/documents/{id}` | 删除文档(含文件和索引) |
| GET | `/api/documents/{id}/structure` | 获取树结构(调试/展示) |
| GET | `/api/documents/supported-types` | 返回支持的文件类型列表 |

### Chat API
| Method | Path | 说明 |
|--------|------|------|
| POST | `/api/chat` | 发消息, SSE 流式返回(token/citation/done events) |
| GET | `/api/conversations` | 对话列表 |
| GET | `/api/conversations/{id}` | 对话详情(含所有消息) |
| PUT | `/api/conversations/{id}` | 更新标题 |
| DELETE | `/api/conversations/{id}` | 删除对话 |

**POST /api/chat Request:**
```json
{
  "message": "年报中的关键发现是什么?",
  "conversation_id": "uuid | null",
  "document_ids": ["uuid1", "uuid2"]
}
```

**SSE Response Events:**
```
event: token
data: {"content": "根据"}

event: citation  
data: {"doc_id": "...", "doc_name": "年报.pdf", "pages": "5-7", "section": "关键发现"}

event: done
data: {"conversation_id": "uuid", "message_id": "uuid"}

event: error
data: {"message": "处理失败: ..."}
```

### Batch Q&A API
| Method | Path | 说明 |
|--------|------|------|
| GET | `/api/batch/template` | 下载 Excel 模板 |
| POST | `/api/batch/upload` | 上传问题 Excel, 触发批量生成 |
| GET | `/api/batch/jobs` | 批量任务列表 |
| GET | `/api/batch/jobs/{id}` | 任务详情(进度) |
| GET | `/api/batch/jobs/{id}/download` | 下载结果 Excel |
| DELETE | `/api/batch/jobs/{id}` | 取消/删除任务 |

### System API
| Method | Path | 说明 |
|--------|------|------|
| GET | `/api/health` | 健康检查 |
| GET | `/api/config` | 系统配置(支持类型, 模型信息) |

---

## 6. Phase 1 详细实现计划 (MVP)

### Phase 1 范围
- ✅ FastAPI 后端 + PostgreSQL
- ✅ 文本型 PDF 解析 (PageIndex)
- ✅ Markdown 解析 (PageIndex)
- ✅ Celery + Redis 异步任务
- ✅ React 前端: 文档管理 + Chatbot
- ✅ SSE 流式问答
- ✅ 对话历史
- ❌ 批量问答 (Phase 2)
- ❌ Word/Excel/Vision PDF (Phase 2)
- ❌ 多用户/权限 (Phase 3)

### 实现步骤

**Step 1: 项目脚手架 + 基础设施**
- 创建 `enterprise-kb/` 目录结构
- `docker-compose.yml`: PostgreSQL + Redis
- `backend/requirements.txt`
- `backend/app/config.py`: Settings (pydantic-settings)
- `backend/app/main.py`: FastAPI app (CORS, lifespan, routers)
- Celery 配置 (`backend/app/tasks/__init__.py`)

**Step 2: 数据库层**
- `backend/app/models/`: SQLAlchemy ORM (Document, Conversation, Message)
- `backend/app/db/session.py`: async engine
- Alembic 初始化 + 第一个 migration
- Repositories: document_repo, conversation_repo, message_repo

**Step 3: 文件存储 + Pipeline 基础**
- `backend/app/storage/file_storage.py`: save/read/delete
- `backend/app/pipeline/base.py`: BaseParser, ParserRegistry, ParseResult
- `backend/app/core/pageindex_wrapper.py`: 封装 PageIndex 调用
  - `build_tree_from_pdf(file_path)` → 调用 `page_index()`
  - `build_tree_from_markdown(file_path)` → 调用 `md_to_tree()`
  - `get_structure(doc_data)` → 调用 `get_document_structure()`
  - `get_pages(doc_data, pages)` → 调用 `get_page_content()`

**Step 4: PDF + Markdown Parsers**
- `backend/app/pipeline/parsers/pdf_parser.py`
- `backend/app/pipeline/parsers/markdown_parser.py`
- `backend/app/pipeline/indexer.py`: DocumentIndexer 编排

**Step 5: Celery 异步任务**
- `backend/app/tasks/document_tasks.py`: `index_document_task`
  - 更新状态 pending → processing
  - 调用 indexer
  - 保存结果, 更新状态 → completed / failed

**Step 6: Documents API**
- `backend/app/schemas/documents.py`: Pydantic 模型
- `backend/app/api/routes/documents.py`: CRUD endpoints
- `backend/app/services/document_service.py`: 业务逻辑

**Step 7: Chat / RAG**
- `backend/app/core/retriever.py`: LiteLLM tool-use loop (agentic retrieval)
  - 不依赖 openai-agents SDK，纯 LiteLLM function calling
  - Tools: get_document_info, get_structure, get_page_content
  - Loop: LLM 选 tool → 执行 → 回传 → 直到生成最终答案
- `backend/app/services/chat_service.py`: 管理检索 + 流式输出
- `backend/app/api/routes/chat.py`: SSE endpoint
- `backend/app/api/routes/conversations.py`: 对话 CRUD

**Step 8: 前端 - 文档管理**
- Vite + React + Tailwind + shadcn/ui 脚手架
- `UploadArea.tsx`: 拖拽上传 (react-dropzone)
- `DocumentList.tsx`: 表格 + 状态标签 + 轮询更新
- `DocumentsPage.tsx`: 组合

**Step 9: 前端 - Chat**
- `ChatInput.tsx`: 输入框 + 发送
- `MessageBubble.tsx`: 消息气泡 (react-markdown 渲染)
- `CitationBadge.tsx`: 引用标签 (文档名 + 页码)
- `ChatPanel.tsx`: 消息列表 + SSE 流式接收
- `Sidebar.tsx`: 对话列表
- `ChatPage.tsx`: 组合

**Step 10: 集成测试 + 部署**
- 端到端验证: 上传 PDF → 索引完成 → 提问 → 流式回答 + 引用
- 错误处理完善
- README 编写

---

## 7. 复杂文档场景处理策略

### 图片型/扫描型 PDF (Phase 2)
```
策略: LLM Vision 逐页识别
流程: PDF → 逐页转图片(pdf2image) → LLM Vision API 识别文字 → 拼接为页面文本
     → 与文本 PDF 相同流程进入 PageIndex 树构建
子类型检测: 提取首 N 页文字，若每页文字 < 50字符 → 判定为图片型
模型: GPT-4o / Qwen-VL-Max
成本控制: 仅对文字少的页面走 Vision，文字多的页面走常规提取
```

### Word 文档 (.doc/.docx) (Phase 2)
```
策略: python-docx 结构化提取
处理规则:
  - 忽略批注/注释: 过滤 comment 元素
  - 忽略删除线文字: 检查 run.font.strikethrough，为 True 则跳过
  - 提取标题层级: 利用 Heading 1/2/3 样式构建层级
  - 附件处理: 提取 embedded objects (OLE)，单独保存并递归解析
  - 表格: 转为 Markdown table 格式
  - 图片: 提取 inline images，用 Vision API 识别后作为文字插入
输出: 转为 Markdown 格式 → md_to_tree() 构建树
```

### Excel (.xlsx/.xls) (Phase 2)
```
策略: openpyxl 多层解析
处理规则:
  - 多 Sheet: 每个 Sheet 作为一级节点
  - 多表格检测: 扫描空行/空列分隔，识别 sheet 内独立表格区域
  - 不规范表格: LLM 辅助理解表格含义(取前几行让 LLM 判断表头和数据关系)
  - 嵌入图片: 提取 sheet.images → Vision API 识别 → 作为文字描述插入
  - 合并单元格: 正确展开 merged_cells
  - 公式: 取计算结果值，忽略公式本身
输出: 每个表格转为 Markdown table + 描述 → 拼接为完整 Markdown → 构建树
```

### HTML/网页 (Phase 2)
```
策略: BeautifulSoup + readability
流程: HTML → readability 提取正文 → 保留标题层级(h1-h6)
     → 转为 Markdown → md_to_tree()
处理: 去除导航栏/页脚/广告，保留正文结构
```

### JIRA 链接 (Phase 3)
```
策略: JIRA REST API 或 MCP 协议
流程: JIRA URL → 解析 issue key → API 拉取:
  - issue 标题 + 描述
  - 所有评论 (按时间排序)
  - 附件列表 (可选: 下载附件递归解析)
  - 关联 issues (epic/子任务)
输出: 组装为结构化 Markdown:
  # [PROJ-123] Issue Title
  ## Description
  ...
  ## Comments
  ### Comment 1 (Author, Date)
  ...
→ md_to_tree() 构建树
认证: JIRA API Token 配置在环境变量
```

### 纯文本 (.txt/.csv/.log) (Phase 2)
```
txt: 按双换行分段，每段作为一个节点
csv: pandas 读取 → 转 Markdown table → 构建树
log: 按时间戳或空行分段，每段作为节点
```

---

## 项目目录结构 (完整)

```
enterprise-kb/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py                    # FastAPI 入口, CORS, lifespan
│   │   ├── config.py                  # pydantic-settings 配置
│   │   ├── dependencies.py            # DI: get_db, get_services
│   │   ├── api/                       # 路由层
│   │   │   ├── __init__.py
│   │   │   ├── routes/
│   │   │   │   ├── documents.py
│   │   │   │   ├── chat.py
│   │   │   │   ├── conversations.py
│   │   │   │   ├── batch.py           # Phase 2
│   │   │   │   └── system.py
│   │   │   └── __init__.py
│   │   ├── schemas/                   # Pydantic 请求/响应模型
│   │   │   ├── documents.py
│   │   │   ├── chat.py
│   │   │   ├── conversations.py
│   │   │   └── batch.py
│   │   ├── services/                  # 业务逻辑层
│   │   │   ├── document_service.py
│   │   │   ├── chat_service.py
│   │   │   ├── conversation_service.py
│   │   │   └── batch_service.py       # Phase 2
│   │   ├── pipeline/                  # 文档解析 Pipeline
│   │   │   ├── __init__.py
│   │   │   ├── base.py               # BaseParser, ParserRegistry, ParseResult
│   │   │   ├── indexer.py            # DocumentIndexer 编排
│   │   │   └── parsers/
│   │   │       ├── __init__.py
│   │   │       ├── pdf_parser.py      # Phase 1
│   │   │       ├── markdown_parser.py # Phase 1
│   │   │       ├── vision_pdf_parser.py  # Phase 2
│   │   │       ├── word_parser.py     # Phase 2
│   │   │       ├── excel_parser.py    # Phase 2
│   │   │       └── jira_parser.py     # Phase 3
│   │   ├── core/                      # PageIndex 封装层
│   │   │   ├── __init__.py
│   │   │   ├── pageindex_wrapper.py   # 封装 index/retrieve 调用
│   │   │   └── retriever.py          # Agentic RAG (LiteLLM tool-use loop)
│   │   ├── models/                    # SQLAlchemy ORM
│   │   │   ├── __init__.py
│   │   │   ├── document.py
│   │   │   ├── conversation.py
│   │   │   ├── message.py
│   │   │   └── batch_job.py
│   │   ├── db/                        # 数据库会话 + Repositories
│   │   │   ├── __init__.py
│   │   │   ├── session.py
│   │   │   └── repositories/
│   │   │       ├── document_repo.py
│   │   │       ├── conversation_repo.py
│   │   │       └── message_repo.py
│   │   ├── tasks/                     # Celery 异步任务
│   │   │   ├── __init__.py            # celery app 配置
│   │   │   ├── document_tasks.py      # index_document_task
│   │   │   └── batch_tasks.py         # Phase 2
│   │   └── storage/                   # 文件存储抽象
│   │       ├── __init__.py
│   │       └── file_storage.py
│   ├── alembic/
│   │   ├── env.py
│   │   └── versions/
│   │       └── 001_initial.py
│   ├── alembic.ini
│   ├── requirements.txt
│   ├── Dockerfile
│   ├── celery_worker.py               # celery worker 启动入口
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   ├── api/
│   │   │   ├── client.ts             # base fetch + error handling
│   │   │   ├── documents.ts
│   │   │   ├── chat.ts               # SSE client
│   │   │   └── conversations.ts
│   │   ├── pages/
│   │   │   ├── DocumentsPage.tsx
│   │   │   ├── ChatPage.tsx
│   │   │   └── BatchPage.tsx          # Phase 2
│   │   ├── components/
│   │   │   ├── ui/                    # shadcn/ui 组件
│   │   │   ├── layout/
│   │   │   │   ├── Layout.tsx
│   │   │   │   └── Sidebar.tsx
│   │   │   ├── documents/
│   │   │   │   ├── UploadArea.tsx
│   │   │   │   ├── DocumentList.tsx
│   │   │   │   └── StatusBadge.tsx
│   │   │   └── chat/
│   │   │       ├── ChatPanel.tsx
│   │   │       ├── MessageBubble.tsx
│   │   │       ├── ChatInput.tsx
│   │   │       └── CitationBadge.tsx
│   │   ├── hooks/
│   │   │   ├── useDocuments.ts
│   │   │   ├── useChat.ts
│   │   │   └── useConversations.ts
│   │   └── lib/
│   │       └── utils.ts
│   ├── index.html
│   ├── package.json
│   ├── vite.config.ts
│   ├── tailwind.config.ts
│   ├── tsconfig.json
│   └── Dockerfile
├── pageindex -> ../PageIndex-main/pageindex  # symlink 或 pip install -e
├── storage/                            # runtime, gitignored
│   ├── uploads/
│   ├── indexes/
│   └── batch/
├── docker-compose.yml                  # PostgreSQL + Redis + backend + frontend
├── .env.example
├── .gitignore
└── README.md
```

---

## 关键集成代码 (PageIndex 封装)

```python
# core/pageindex_wrapper.py - 核心封装，隔离 PageIndex 调用细节

import sys
sys.path.insert(0, "path/to/PageIndex-main")

from pageindex.page_index import page_index
from pageindex.page_index_md import md_to_tree
from pageindex.retrieve import get_document, get_document_structure, get_page_content
from pageindex.utils import ConfigLoader

class PageIndexCore:
    def __init__(self, model: str):
        self.model = model

    async def index_pdf(self, file_path: str) -> dict:
        """调用 PageIndex 构建 PDF 树结构"""
        return page_index(
            doc=file_path,
            model=self.model,
            if_add_node_summary='yes',
            if_add_node_text='yes',
            if_add_node_id='yes',
            if_add_doc_description='yes'
        )

    async def index_markdown(self, file_path: str) -> dict:
        """调用 PageIndex 构建 Markdown 树结构"""
        return await md_to_tree(
            md_path=file_path,
            model=self.model,
            if_add_node_summary='yes',
            if_add_node_text='yes',
            if_add_node_id='yes',
            if_add_doc_description='yes'
        )

    def get_structure(self, documents: dict, doc_id: str) -> str:
        return get_document_structure(documents, doc_id)

    def get_pages(self, documents: dict, doc_id: str, pages: str) -> str:
        return get_page_content(documents, doc_id, pages)
```

```python
# core/retriever.py - Agentic RAG (不依赖 openai-agents SDK)

class AgenticRetriever:
    """基于 LiteLLM function calling 的多步检索"""

    TOOLS = [
        {"type": "function", "function": {
            "name": "get_document_info",
            "description": "获取文档元数据(状态、页数、描述)",
            "parameters": {"type": "object", "properties": {"doc_id": {"type": "string"}}}
        }},
        {"type": "function", "function": {
            "name": "get_document_structure",
            "description": "获取文档树结构索引，用于定位相关章节",
            "parameters": {"type": "object", "properties": {"doc_id": {"type": "string"}}}
        }},
        {"type": "function", "function": {
            "name": "get_page_content",
            "description": "获取指定页码的文本内容，如 '5-7', '3,8'",
            "parameters": {"type": "object", "properties": {
                "doc_id": {"type": "string"},
                "pages": {"type": "string"}
            }}
        }}
    ]

    async def stream_answer(self, question, doc_ids, history) -> AsyncGenerator:
        # 1. 构建 messages (system + history + user question)
        # 2. Loop (max 5 iterations):
        #    response = litellm.acompletion(messages, tools=TOOLS, stream=True)
        #    if tool_call → execute → append result → continue
        #    if text → yield tokens → break
        # 3. 提取 citations from tool call history
        ...
```

---

## 验证方式

1. `docker-compose up -d` 启动 PostgreSQL + Redis
2. `alembic upgrade head` 创建表
3. `celery -A app.tasks worker` 启动 worker
4. `uvicorn app.main:app --reload` 启动 API
5. `cd frontend && npm run dev` 启动前端
6. 上传文本 PDF → 观察 Celery 日志 → 状态变为 completed
7. Chat 提问 → 验证 SSE 流式返回 + 引用信息
8. 检查 conversations API 返回历史
