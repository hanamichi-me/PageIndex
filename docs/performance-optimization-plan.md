# PageIndex 全链路提效方案

## Context

PageIndex 是一个 vectorless RAG 系统，核心思路是用 LLM 推理文档树结构来检索，而不是传统的向量相似度。当前存在两个主要耗时环节：

1. **文档索引阶段**：无目录 PDF 的章节生成是串行的（init → continue → continue...），每组约 20K tokens，一个 200 页文档需要 5+ 次串行 LLM 调用
2. **查询回答阶段**：Agent 需要多轮工具调用（获取结构 → 推理 → 获取内容 → 生成答案），每轮都是一次 LLM 调用

---

## 一、文档索引阶段提效

### 1.1 章节生成并发化（核心改造）

**现状问题：** `generate_toc_continue()` 依赖前一组的完整结构来维持层级编号连续性，所以是串行的。

**方案：Map-Reduce 并行生成 + 合并**

```
原来：[chunk1] → init → [chunk2] → continue(prev) → [chunk3] → continue(prev) → ...
改为：[chunk1] → 独立生成 ─┐
      [chunk2] → 独立生成 ─┼─→ LLM merge（合并+重编号）
      [chunk3] → 独立生成 ─┘
```

具体步骤：
1. 每组独立调用一个新的 `generate_toc_independent(chunk, chunk_index)` —— prompt 不再要求延续前文编号，只要求识别本组内的层级结构
2. 所有组并发执行（asyncio.gather）
3. 收集所有组的结果后，调用一次 `merge_toc_segments(all_segments)` —— 让 LLM 把各段的局部编号合并为全局连续编号，处理跨组边界的章节归属

**收益：** 5 次串行 → 5 次并发 + 1 次合并 = 从 ~25s 降到 ~10s（假设单次 LLM 调用 5s）

**风险与缓解：**
- 跨组边界可能丢失上下文 → 保持 1 页重叠 + merge 阶段修正
- merge 阶段可能出错 → 仍可走 verify_toc 验证修正

**修改文件：** `pageindex/page_index.py` — 新增 `generate_toc_independent()`、`merge_toc_segments()`，改造 `process_no_toc()`

### 1.2 TOC 检测并发化

**现状：** `find_toc_pages()` 逐页串行检测，最多扫 20 页。

**方案：** 批量并发检测前 N 页，再用逻辑判断连续性。

```python
async def find_toc_pages_concurrent(page_list, opt):
    tasks = [toc_detector_single_page_async(page_list[i][0], opt.model) 
             for i in range(min(opt.toc_check_page_num, len(page_list)))]
    results = await asyncio.gather(*tasks)
    # 从 results 中找出连续为 "yes" 的页面范围
    return extract_toc_ranges(results)
```

**收益：** 20 次串行 → 1 次并发批量 = 从 ~20s 降到 ~5s

**修改文件：** `pageindex/page_index.py` — 改造 `find_toc_pages()`，新增 async 版本的 `toc_detector_single_page`

### 1.3 摘要生成并发化（已部分实现，可加强）

当前 `generate_summaries_for_structure()` 已用 async，但可以：
- 增加并发度控制（semaphore），避免触发 API rate limit
- 对叶子节点做批量请求（多个小节点合并为一个 prompt）

---

## 二、查询回答阶段提效

### 2.1 结构预加载 + 内存缓存

**现状：** 每次查询都从 JSON 文件 lazy-load 文档结构。

**方案：**
- 启动时预加载所有文档结构到内存（结构本身不含 text，体积小）
- 使用 LRU Cache 缓存热点页面内容
- 文件：`pageindex/client.py` — `_ensure_doc_loaded()` 改为启动时批量加载

### 2.2 减少 Agent 工具调用轮次

**现状：** Agent 典型流程 = 3-4 轮 LLM 调用：
1. get_document() → 获取元数据
2. get_document_structure() → 获取树
3. get_page_content() → 获取内容
4. 生成最终答案

**方案 A：合并前两步**
- 将 `get_document()` 的关键信息（doc_name, page_count, description）直接嵌入 `get_document_structure()` 的返回值
- 省掉一轮 LLM 调用

**方案 B：结构注入 System Prompt**
- 对于单文档问答场景，直接把文档结构放入 system prompt
- Agent 第一步就能推理出要取哪些页，减少到 2 轮调用：
  1. get_page_content() → 取内容
  2. 生成答案

**方案 C：Prefetch + 并行取页**
- Agent 推理出多个候选页面范围时，一次性取回所有页面（已支持 `pages="5-7,10,15-18"` 语法）
- 确保 Agent prompt 鼓励一次取完而非分多次

**收益：** 4 轮 → 2 轮 = 查询延迟减半（从 ~20s 降到 ~10s）

### 2.3 LLM 推理加速

**方案：**
- 检索阶段用小/快模型（如 qwen-turbo、gpt-4o-mini），生成答案阶段用强模型
- 当前已有 `retrieve_model` 和 `model` 分离的配置，确保 retrieve_model 用快速模型
- 考虑用 prompt caching（Anthropic/OpenAI 都支持）—— 文档结构作为 system prompt 可以被缓存

### 2.4 流式输出（已支持，确保启用）

确保 answer 生成阶段使用 streaming，用户感知到的等待时间 = 首 token 延迟而非全部生成时间。

---

## 三、端到端优化总结

| 环节 | 现状耗时 | 优化后预期 | 手段 |
|------|---------|-----------|------|
| TOC 检测 | ~20s（20 次串行） | ~5s | 并发检测 |
| 章节生成（无 TOC） | ~25s（5 次串行） | ~10s | Map-Reduce 并行 |
| 验证+修正 | ~10s | ~10s（已并发） | 维持现状 |
| 摘要生成 | ~30s | ~15s | 加强并发+批量 |
| **索引总计** | **~85s** | **~40s** | — |
| 查询-结构获取 | ~5s（2 轮调用） | ~0s | 预加载/注入 |
| 查询-内容获取 | ~5s（1 轮调用） | ~3s | 缓存热点页 |
| 查询-答案生成 | ~10s | ~5s | 快速模型+streaming |
| **查询总计** | **~20s** | **~8s** | — |

---

## 四、实施计划

**确认方案：Map-Reduce 并行生成 + merge**

### Step 1：TOC 检测并发化
- 改造 `find_toc_pages()` 为 async 版本
- 新增 `toc_detector_single_page_async()` 使用 `llm_acompletion`
- 批量 gather 前 N 页的检测结果，再从结果中提取连续 TOC 区间
- 文件：`pageindex/page_index.py`

### Step 2：章节生成 Map-Reduce 并发化
- 新增 `generate_toc_independent(chunk, chunk_index, model)` — 独立分析单组，不依赖前文
- 新增 `merge_toc_segments(segments, model)` — 合并各组结构，统一编号
- 改造 `process_no_toc()` — 用 asyncio.gather 并发调用所有 chunk，收集后调 merge
- 增加并发度控制 semaphore（防止 rate limit）
- 文件：`pageindex/page_index.py`

### Step 3：查询阶段结构注入
- 在 Agent system prompt 中直接嵌入文档结构（单文档场景）
- 合并 `get_document()` 信息到 `get_document_structure()` 返回值
- 文件：`pageindex/retrieve.py`、`examples/agentic_vectorless_rag_demo.py`

### Step 4：模型分层 + 缓存
- 确保 `retrieve_model` 配置为快速模型
- 添加结构预加载逻辑
- 文件：`pageindex/client.py`、`config.yaml`

---

## 五、验证方式

1. 对同一份 PDF（建议 100+ 页无目录文档）跑优化前后的 indexing，对比总耗时和章节准确率
2. 对同一组问题跑优化前后的 query，对比首 token 延迟和总响应时间
3. verify_toc accuracy 必须 >= 优化前水平（不能为了速度牺牲准确率）
