# Agentic Vectorless RAG Demo 业务逻辑文档

## 项目概述

这是一个基于 PageIndex 和 OpenAI Agents SDK 构建的**无向量 RAG（检索增强生成）文档问答系统**的示例项目。

### 核心特点

- **无需向量数据库**：不使用传统的向量相似度搜索和文档分块
- **分层树形索引**：PageIndex 构建文档的层次化树形结构索引
- **智能代理推理**：使用 LLM 代理进行类人化、上下文感知的检索
- **工具调用驱动**：通过函数工具实现文档元数据查询、结构分析和内容检索

---

## 架构设计

### 系统组件

```
┌─────────────────┐
│  用户查询输入    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  OpenAI Agent   │  ← 配置系统提示词和工具
│  (推理引擎)      │
└────────┬────────┘
         │
         │ 调用工具
         ▼
┌─────────────────────────────────────┐
│         PageIndex Client            │
│  ┌─────────────────────────────┐   │
│  │ get_document()              │   │  获取文档元数据
│  │ get_document_structure()    │   │  获取树形结构
│  │ get_page_content()          │   │  获取页面内容
│  └─────────────────────────────┘   │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  本地工作空间    │  存储索引和文档
└─────────────────┘
```

---

## 核心业务流程

### 1. 初始化阶段

#### 1.1 文档准备
```python
# 文件路径定义
PDF_URL = "https://arxiv.org/pdf/2603.15031"
PDF_PATH = _EXAMPLES_DIR / "documents" / "attention-residuals.pdf"
WORKSPACE = _EXAMPLES_DIR / "workspace"
```

**流程**：
1. 检查本地是否存在目标 PDF 文件
2. 如果不存在，从 arXiv 下载学术论文 PDF
3. 使用流式下载（8KB 分块）避免内存溢出

**代码逻辑**（144-153 行）：
```python
if not PDF_PATH.exists():
    # 创建父目录
    PDF_PATH.parent.mkdir(parents=True, exist_ok=True)
    # 流式下载
    with requests.get(PDF_URL, stream=True, timeout=30) as r:
        r.raise_for_status()
        with open(PDF_PATH, "wb") as f:
            for chunk in r.iter_content(chunk_size=8192):
                if chunk:
                    f.write(chunk)
```

#### 1.2 客户端初始化
```python
client = PageIndexClient(workspace=WORKSPACE)
```

创建 PageIndex 客户端实例，指定工作空间目录用于存储索引数据。

---

### 2. 文档索引阶段（Step 1）

#### 业务目标
构建文档的层次化树形结构索引，为后续的智能检索提供基础。

#### 处理流程

**2.1 检查缓存**（162-168 行）
```python
doc_id = next(
    (did for did, doc in client.documents.items() 
     if doc.get('doc_name') == PDF_PATH.name),
    None,
)
```

- 遍历已索引文档列表
- 根据文件名匹配是否已存在索引
- 如果存在，直接使用缓存的 `doc_id`

**2.2 执行索引**（169 行）
```python
if doc_id:
    print(f"\nLoaded cached doc_id: {doc_id}")
else:
    doc_id = client.index(PDF_PATH)
    print(f"\nIndexed. doc_id: {doc_id}")
```

- 如果未缓存，调用 `client.index()` 对 PDF 进行索引
- 返回唯一的文档 ID（doc_id）

**2.3 查看树形结构**（171-173 行）
```python
structure = json.loads(client.get_document_structure(doc_id))
utils.print_tree(structure)
```

- 获取文档的树形结构（JSON 格式）
- 打印顶层章节概览
- **树形结构示例**：
  ```
  Document Root
  ├── Section 1: Introduction (pages 1-3)
  ├── Section 2: Methodology (pages 4-8)
  │   ├── 2.1 Data Collection (pages 4-5)
  │   └── 2.2 Model Architecture (pages 6-8)
  └── Section 3: Results (pages 9-12)
  ```

---

### 3. 元数据查询阶段（Step 2）

#### 业务目标
获取文档的基本信息，验证索引状态。

#### 处理流程（179-180 行）
```python
doc_metadata = client.get_document(doc_id)
print(f"\n{doc_metadata}")
```

**返回信息包括**：
- 文档状态（已索引/处理中）
- 总页数
- 总行数（针对 Markdown 文档）
- 文档名称
- 文档描述

---

### 4. 智能问答阶段（Step 3）

这是整个系统的核心部分，采用**代理工具调用模式**。

#### 4.1 代理配置

**系统提示词**（44-52 行）：
```python
AGENT_SYSTEM_PROMPT = """
You are PageIndex, a document QA assistant.
TOOL USE:
- Call get_document() first to confirm status and page/line count.
- Call get_document_structure() to identify relevant page ranges.
- Call get_page_content(pages="5-7") with tight ranges; never fetch the whole document.
- Before each tool call, output one short sentence explaining the reason.
Answer based only on tool output. Be concise.
"""
```

**关键约束**：
1. **工具调用顺序**：先元数据 → 再结构 → 最后内容
2. **精准范围检索**：禁止获取整个文档，必须使用紧凑页码范围
3. **推理透明性**：每次调用工具前输出理由
4. **答案可靠性**：仅基于工具输出回答，不使用预训练知识

#### 4.2 工具定义

**工具 1：get_document()**（63-65 行）
```python
@function_tool
def get_document() -> str:
    """Get document metadata: status, page count, name, and description."""
    return client.get_document(doc_id)
```

**用途**：
- 确认文档索引状态
- 获取页数/行数信息
- 为后续检索提供边界条件

---

**工具 2：get_document_structure()**（67-70 行）
```python
@function_tool
def get_document_structure() -> str:
    """Get the document's full tree structure (without text) to find relevant sections."""
    return client.get_document_structure(doc_id)
```

**用途**：
- 获取完整的文档章节树
- **不包含实际文本内容**（节省 token）
- 用于定位相关章节的页码范围

**输出示例**：
```json
{
  "sections": [
    {
      "title": "3. Attention Residuals",
      "page_start": 5,
      "page_end": 7,
      "subsections": [...]
    }
  ]
}
```

---

**工具 3：get_page_content()**（72-79 行）
```python
@function_tool
def get_page_content(pages: str) -> str:
    """
    Get the text content of specific pages or line numbers.
    Use tight ranges: e.g. '5-7' for pages 5 to 7, '3,8' for pages 3 and 8, '12' for page 12.
    For Markdown documents, use line numbers from the structure's line_num field.
    """
    return client.get_page_content(doc_id, pages)
```

**参数格式**：
- `"5-7"`：连续页码范围（第 5 到第 7 页）
- `"3,8"`：不连续页码（第 3 和第 8 页）
- `"12"`：单页（第 12 页）
- Markdown 文档可使用行号（从结构中的 `line_num` 字段获取）

**用途**：
- 获取特定页面的实际文本内容
- 提供给 LLM 用于生成答案

#### 4.3 代理初始化（81-87 行）

```python
agent = Agent(
    name="PageIndex",
    instructions=AGENT_SYSTEM_PROMPT,
    tools=[get_document, get_document_structure, get_page_content],
    model=client.retrieve_model,
    # model_settings=ModelSettings(reasoning={"effort": "low", "summary": "auto"}),
)
```

**配置项**：
- `name`：代理名称
- `instructions`：系统提示词（定义行为规范）
- `tools`：可用工具列表
- `model`：使用的 LLM 模型（从 client 获取）
- `model_settings`（可选）：启用推理模式（低/中/高努力程度）

---

### 5. 流式输出处理

#### 5.1 异步执行框架（89-136 行）

```python
async def _run():
    streamed_run = Runner.run_streamed(agent, prompt)
    # ... 事件处理逻辑
```

**核心机制**：
- 使用 `Runner.run_streamed()` 启动流式代理运行
- 监听事件流并实时输出

#### 5.2 事件类型处理

**事件 1：推理过程流（94-101 行）**
```python
if isinstance(event.data, ResponseReasoningSummaryTextDeltaEvent):
    if current_stream_kind != "reasoning":
        print("\n[reasoning]: ", end="", flush=True)
    delta = event.data.delta
    print(delta, end="", flush=True)
```

**输出示例**：
```
[reasoning]: I need to first check the document structure to locate the section about Attention Residuals...
```

---

**事件 2：文本流（102-109 行）**
```python
elif isinstance(event.data, ResponseTextDeltaEvent):
    if current_stream_kind != "text":
        print("\n[text]: ", end="", flush=True)
    delta = event.data.delta
    print(delta, end="", flush=True)
```

**输出示例**：
```
[text]: Attention Residuals are a technique that...
```

---

**事件 3：工具调用（110-119 行）**
```python
elif item.type == "tool_call_item":
    raw = item.raw_item
    args = getattr(raw, "arguments", "{}")
    args_str = f"({args})" if verbose else ""
    print(f"\n[tool call]: {raw.name}{args_str}", flush=True)
```

**输出示例**（verbose=True）：
```
[tool call]: get_document_structure({})
[tool call]: get_page_content({"pages": "5-7"})
```

---

**事件 4：工具输出（120-126 行）**
```python
elif item.type == "tool_call_output_item" and verbose:
    output = str(item.output)
    preview = output[:200] + "..." if len(output) > 200 else output
    print(f"\n[tool call output]: {preview}", flush=True)
```

**输出示例**（verbose=True）：
```
[tool call output]: {"sections": [{"title": "3. Attention Residuals", "page_start": 5, "page_end": 7}]}...
```

#### 5.3 事件循环管理（131-136 行）

```python
try:
    asyncio.get_running_loop()
    # 如果已经在 asyncio 事件循环中，使用线程池执行
    with concurrent.futures.ThreadPoolExecutor(max_workers=1) as pool:
        return pool.submit(asyncio.run, _run()).result()
except RuntimeError:
    # 如果没有事件循环，直接运行
    return asyncio.run(_run())
```

**处理场景**：
- **场景 A**：在 Jupyter Notebook 等已有事件循环的环境中运行
  - 使用线程池避免嵌套事件循环错误
- **场景 B**：在普通 Python 脚本中运行
  - 直接创建新的事件循环

---

## 完整执行流程示例

### 用户提问
```python
question = "Explain Attention Residuals in simple language."
query_agent(client, doc_id, question, verbose=True)
```

### 代理推理与工具调用流程

#### 步骤 1：检查文档元数据
```
[reasoning]: I need to first confirm the document is indexed and check its page count.

[tool call]: get_document({})
[tool call output]: {"status": "indexed", "page_count": 12, "doc_name": "attention-residuals.pdf"}
```

---

#### 步骤 2：分析文档结构
```
[reasoning]: Now I'll examine the document structure to locate sections about Attention Residuals.

[tool call]: get_document_structure({})
[tool call output]: {"sections": [
    {"title": "1. Introduction", "page_start": 1, "page_end": 2},
    {"title": "2. Background", "page_start": 3, "page_end": 4},
    {"title": "3. Attention Residuals", "page_start": 5, "page_end": 7},
    {"title": "4. Experiments", "page_start": 8, "page_end": 10}
]}...
```

**代理推理**：
- 识别出第 3 节（5-7 页）与问题高度相关
- 决定获取该范围的内容

---

#### 步骤 3：获取相关页面内容
```
[reasoning]: Section 3 (pages 5-7) appears most relevant. I'll retrieve that content.

[tool call]: get_page_content({"pages": "5-7"})
[tool call output]: "3. Attention Residuals\n\nAttention residuals introduce a skip connection that adds the input of an attention layer directly to its output. This technique improves gradient flow during training..."
```

---

#### 步骤 4：生成答案
```
[text]: Attention Residuals are a technique that adds skip connections to attention layers. In simple terms, they allow the model to bypass the attention mechanism when needed, combining the input directly with the attention output. This helps the model learn better by preventing vanishing gradients and making training more stable.
```

---

## 关键技术优势

### 1. 避免向量检索的局限性

**传统 RAG 问题**：
- 需要预先分块（丢失上下文）
- 依赖余弦相似度（语义匹配不精确）
- 无法理解文档逻辑结构

**PageIndex 方案**：
- 保留完整的文档层次结构
- 使用 LLM 推理定位相关内容
- 支持跨页、跨章节的逻辑推理

### 2. 精准的范围检索

**智能边界控制**：
```python
# 系统提示词强制要求
"Call get_page_content(pages='5-7') with tight ranges; never fetch the whole document."
```

**优势**：
- 减少无关内容的 token 消耗
- 提高答案生成速度
- 降低 API 成本

### 3. 透明的推理过程

**每步输出理由**：
```
[reasoning]: I need to check the document structure...
[tool call]: get_document_structure({})
```

**价值**：
- 用户可追踪推理路径
- 便于调试和优化
- 增强系统可解释性

---

## 扩展能力

### 支持的文档类型

1. **PDF 文档**：按页码检索
2. **Markdown 文档**：按行号检索（通过 `line_num` 字段）

### 可选的推理模式

```python
model_settings=ModelSettings(reasoning={"effort": "low", "summary": "auto"})
```

**推理努力程度**：
- `low`：快速推理，适合简单问题
- `medium`：平衡速度与准确性
- `high`：深度推理，适合复杂问题

### 自定义系统提示词

可根据业务需求修改 `AGENT_SYSTEM_PROMPT`：
- 调整工具调用策略
- 添加特定领域知识
- 定制输出格式要求

---

## 错误处理与边界情况

### 1. 文档下载失败
```python
r.raise_for_status()  # 抛出 HTTP 错误
```

**处理**：捕获 `requests.HTTPError` 并提示用户检查网络

### 2. 索引已存在
```python
doc_id = next((did for did, doc in client.documents.items() ...), None)
```

**处理**：自动使用缓存，避免重复索引

### 3. 异步环境兼容
```python
try:
    asyncio.get_running_loop()
    # 使用线程池
except RuntimeError:
    # 创建新事件循环
```

**处理**：自动检测并适配不同的运行环境

---

## 性能优化建议

### 1. 索引缓存策略
- 首次索引后持久化到 `WORKSPACE`
- 后续运行直接加载缓存
- 建议定期清理过期索引

### 2. Token 消耗优化
```python
# ✅ 推荐：紧凑范围
get_page_content(pages="5-7")

# ❌ 避免：全文检索
get_page_content(pages="1-100")
```

### 3. 并行处理
- 如果需要查询多个文档，可使用 `asyncio.gather()` 并行执行
- 注意 API 速率限制

---

## 总结

### 核心流程回顾

1. **文档准备** → 下载/加载 PDF
2. **索引构建** → 生成树形结构
3. **元数据查询** → 验证文档状态
4. **智能问答** → 代理推理 + 工具调用

### 关键创新点

| 特性 | 传统 RAG | PageIndex RAG |
|------|---------|---------------|
| 索引方式 | 向量嵌入 | 树形结构 |
| 检索机制 | 相似度搜索 | LLM 推理 |
| 上下文保留 | 分块丢失 | 完整保留 |
| 可解释性 | 黑盒 | 透明推理 |

### 适用场景

✅ **推荐使用**：
- 学术论文问答
- 技术文档查询
- 法律合同分析
- 长篇报告摘要

⚠️ **不适用**：
- 海量文档检索（> 1000 文档）
- 实时性要求极高的场景
- 需要语义模糊匹配的情况

---

## 附录：代码结构总览

```
agentic_vectorless_rag_demo.py
│
├── [常量定义] (38-42 行)
│   ├── PDF_URL: 文档下载地址
│   ├── PDF_PATH: 本地存储路径
│   └── WORKSPACE: 工作空间目录
│
├── [系统提示词] (44-52 行)
│   └── AGENT_SYSTEM_PROMPT: 代理行为规范
│
├── [核心函数] query_agent() (55-136 行)
│   ├── 工具定义 (63-79 行)
│   ├── 代理配置 (81-87 行)
│   ├── 异步执行 (89-129 行)
│   └── 事件循环管理 (131-136 行)
│
└── [主流程] main (139-188 行)
    ├── Step 1: 索引文档 (159-173 行)
    ├── Step 2: 查询元数据 (176-180 行)
    └── Step 3: 智能问答 (182-188 行)
```

---

**文档版本**：v1.0  
**最后更新**：2026-06-25  
**作者**：根据源码分析生成
