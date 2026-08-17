# PageIndex Agentic RAG 性能优化方案

> 本文根据同目录 `1.jpg` 至 `14.jpg` 中的方案截图整理。图片为拍摄屏幕，少量措辞难以逐字辨认；以下保留其架构、字段、约束和流程含义，并统一术语以便后续设计与实现讨论。

## 背景

现有 agentic vectorless RAG 的主要问题并不只是 BM25，而在于上游规划与 worker 内部规划容易反复、职责重叠：

- 上游一次性生成完整 `node_priority_order`，随后 worker 又在内容不足时调用 `get_document_structure()`，导致规划阶段回退。
- worker 调用 `get_line_content()` 后如果当前节点不足回答，理论上应继续取下一个节点；若流程被模型 prompt 约束，节点消费进度与推理状态容易丢失。
- LLM 一次性规划完整节点优先顺序容易退化为“确定性节点池 + 参考节点列表 Agent + worker 循环判断”，但没有独立、可靠的状态管理。

核心调整是：上游只提供检索线索，不对最终文档或最终答案作决定；每个文档通过确定性节点池维护进度，Agent 每轮选少量节点，worker 基于节点正文和证据做判断；runtime 以首个通过证据校验的答案为准并取消其余任务。

## 目标架构

架构分为五层：

1. **上游线索层**：执行 `query_rewrite`，产出原始、英文、双语等检索表达及候选线索；它不负责最终文档选择和最终回答。
2. **节点池层**：以 `document_id` 初始化单个 worker 的剩余节点列表，维护节点消费、跳过和耗尽状态。
3. **参考节点列表 Agent**：从当前文档的剩余节点池中选择 1 至 3 个最可能相关的节点，并读取其正文。
4. **检索 worker**：绑定一个明确的 `document_id`，循环选择节点、判断证据是否足以回答、维护短 `evidence_memory`，并给出局部回答或无答案。
5. **快速放行与总 Agent 兜底**：runtime 在并行 worker 中放行第一个有效答案；仅在所有 worker 都无法产出有效答案时，由总 Agent 汇总证据并给出无答案或冲突处理结论。

```mermaid
flowchart LR
  Q[用户问题] --> R[上游 query rewrite / 候选线索]
  R --> W1[文档 A worker]
  R --> W2[文档 B worker]
  R --> W3[文档 C worker]
  W1 --> P1[文档 A 节点池]
  W2 --> P2[文档 B 节点池]
  W3 --> P3[文档 C 节点池]
  P1 --> N1[参考节点列表 Agent]
  P2 --> N2[参考节点列表 Agent]
  P3 --> N3[参考节点列表 Agent]
  N1 --> W1
  N2 --> W2
  N3 --> W3
  W1 --> V{首个有效答案?}
  W2 --> V
  W3 --> V
  V -->|是| C[取消其余 worker]
  C --> S[输出答案与引用]
  V -->|全部否| E[汇总结构化 evidence]
  E --> G[总 Agent 兜底]
```

## 第一层：上游线索层

### 定位

将用户问题扩展为更适合检索与分派的表达，形成可供 worker 参考的弱线索。它不是最终路由器，也不是文档选择器。

### 要求

- 优先执行 `query_rewrite`，再进入下游。
- 至少生成原始 query、英文 query、双语 query；必要时补充同义改写、缩写展开和任务化 query。
- 可保留候选摘要、候选节点或 `line_start` / `line_end` 等线索，但其作用仅为初始排序 hint。
- 不生成完整 `node_priority_order`，不把这些线索升级为文档选择的最终证据。

原则：第一层只负责“提供线索”，不负责“最终正确”。

## 第二层：节点池 Tool

### 定位

节点池 Tool 是单文档 worker 内部的确定性状态管理器，不是 LLM 记忆。它把 `get_document_structure()` 返回的结构树转换为一个可消费的剩余节点列表，并保证节点消费进度可追踪。

### 输入

- `document_id`：当前 worker 绑定的文档 ID。
- `question`：当前问题，可作为参考节点列表 Agent 的上下文。
- `consumed_node_ids`：本轮成功读取的节点 ID，用于从池中移除。
- `priority_context`：上游检索线索，仅用作初始排序 hint。

### 输出

- `document_id`
- `remaining_nodes`：未消费节点，至少包含 `node_id`、`title`、`summary`、`line_start`、`line_end`、`chapter_number`。
- `remaining_count`
- `consumed_node_ids`
- `skipped_node_ids`
- `exhausted`：剩余节点为 0 时为 `true`。
- `pool_revision`：节点池变化后递增，便于日志排查重复消费或状态回退。

### 状态规则

1. 首次调用时，根据 `document_id` 调用 `get_document_structure()` 初始化节点池。
2. 节点池按 `worker / document_id / 单次用户问题` 隔离，不跨会话持久化。
3. `priority_context` 仅影响初始排序，不得删除未验证节点。
4. 参考节点列表 Agent 成功读取正文的节点必须传入 `consumed_node_ids`，并从 `remaining_nodes` 删除。
5. 读失败或无效节点可记入 `skipped_node_ids`，避免重复消费。
6. 节点池耗尽后只能返回 `exhausted=true`，禁止重新生成完整节点顺序或在 worker 中重置消费进度。

原则：节点池负责“剩下哪些节点还没看”，LLM 不负责记忆已经看过哪些节点。

## 第三层：参考节点列表 Agent

### 定位

该 Agent 是单文档内的节点选择器，不是最终回答器，也不跨文档检索。它只能从当前 `document_id` 的 `remaining_nodes` 中选择下一个批次。

### 任务与边界

- 根据用户问题、`query_rewrite`、`priority_context` 和 `evidence_memory` 调用节点池 Tool。
- 从 `remaining_nodes` 中选择 1 至 3 个最可能含答案的节点，优先匹配标题、摘要、章节号与线索。
- 对选中节点调用 `get_line_content()`，读取对应 `line_start` 至 `line_end` 的正文。
- 将成功读取的 `node_id` 回写给节点池 Tool，完成消费。
- 返回节点正文、节点摘要、行号、选择理由、节点池剩余状态。

输出建议：

```text
document_id
reference_nodes: [{ node_id, title, line_start, line_end, node_summary, content }]
selection_reason
pool_remaining_count
pool_exhausted
consumed_node_ids
```

禁止：输出最终答案、切换到其他文档、返回节点池外节点、要求一次性覆盖所有 `node_id`、把上游候选线索当成已验证证据。

## 第四层：检索 worker

### 定位

worker 是绑定单一 `document_id` 的循环控制器与局部判断者。它不维护完整节点顺序，也不通过回退 `get_document_structure()` 重置节点池。

### 循环流程

1. 接收上游分配的 `document_id`、问题、`query_rewrite` 和候选线索。
2. 初始化本地短 `evidence_memory`，最多保留少量节点摘要或关键句。
3. 调用参考节点列表 Agent；Agent 再通过节点池 Tool 选取 1 至 3 个节点并读取正文。
4. 使用当前节点正文、问题和 `evidence_memory` 判断是否足以回答。
5. 若足以回答，返回局部答案及直接支持该答案的 `evidence_node_ids`。
6. 若不足，将相关节点摘要或关键句写入 `evidence_memory`，继续下一轮。
7. 若节点池耗尽仍不能回答，返回“该文档无答案”。

### `evidence_memory` 规则

- 默认最多保留 3 个节点摘要或关键句。
- 不保留目录、背景等明显无关节点。
- 需要变长时，只保留能够支撑当前结论的最小充分证据。
- 禁止把历史 `get_line_content()` 结果全文累积进提示词。

### 输出契约

```text
answer_status: answered | insufficient
answer
evidence
evidence_node_ids
pool_exhausted
remaining_count
```

只有正文能够回答用户问题且 `evidence_node_ids` 能直接支持 `answer` 时，`answer_status` 才能是 `answered`。局部答案不得超出当前文档直接证据覆盖的范围。

## 第五层：首个有效答案快速放行

### 定位

本层解决延迟和资源浪费。所有文档 worker 并发启动后，runtime 按完成顺序检查结果，而不是等待最慢任务，也不让总 Agent 对每轮都参与决策。

### 放行规则

- 对每个已完成 worker 执行确定性校验，不是只判断其是否完成。
- 第一个同时满足以下条件的结果获胜：`answer_status=answered`、非空 `answer`、存在直接 `evidence`、`evidence_node_ids` 与引用一致。
- 首个有效 worker 获胜后，立即取消 `pending` worker；不要等待其继续读取节点或进行下一轮 LLM 调用。
- `insufficient`、空答案或证据不足不能触发快速放行。
- 若全部 worker 都是 `insufficient`，汇总其 `evidence`，由总 Agent 在不重新检索的前提下生成保守结论，或明确说明当前证据不足。

运行时禁止：首个有效答案后再调用总 Agent、重派 worker、切换文档、把第一层候选当最终证据、在 worker 中重置节点池。

## 推荐组合与执行顺序

1. 上游执行 `query_rewrite` 和双语线索整理。
2. 调度器为每份 ready 文档启动受限并发的 worker。
3. worker 绑定单一 `document_id`。
4. worker 内部初始化节点池，并循环调用参考节点列表 Agent。
5. Agent 每轮只从剩余节点池选 1 至 3 个节点。
6. worker 使用节点正文和 `evidence_memory` 判断能否回答。
7. runtime 采用 `first-valid-answer-wins`：首个通过证据校验的 worker 直接输出并取消其余任务。
8. 只有所有 worker 都无有效答案时，总 Agent 才接收已完成结果，做证据汇总或返回无答案。

这样可避免：重复创建完整 `node_priority_order`、worker 中反复重置文档结构、节点池被自然顺序消耗、历史正文无限累积，以及首 token 时间被不必要的工具和 LLM 调用拖慢。

## 规模化检索优化：候选、调度与层级展开

当知识库中的文档数很大时，“每个文档启动一个 LLM worker，再由 worker 穷举节点”会使最坏情况接近全库扫描。即使 worker 并行，模型并发、上下文读取和尾部慢任务仍会显著拉长响应时间。因此优化顺序应是：**先减少需要启动 worker 的文档，再减少每个 worker 需要读取的节点，最后才优化 worker 的并发数。**

### 1. 增加确定性的候选召回层

上游 `query_rewrite` 本身不会产生检索收益；只有把 query 用于查询索引，它才是有效线索。建议把第一层改名为“查询理解与候选召回层”，其输出不再只是给 Agent 阅读的文本，而是可排序、可审计的候选集合。

离线解析时，为每个文档、父节点和叶子节点生成轻量级检索卡：

```text
DocumentCard: document_id, title, aliases, document_summary, metadata, updated_at
NodeCard: document_id, node_id, parent_id, depth, title, heading_path,
          summary, keywords, line_start, line_end, child_ids
```

在线查询时执行以下低成本步骤：

1. 结构化理解问题，提取实体、约束、时间、版本、问题类型和关键词；保留原问题，不强制改写。
2. 对 `DocumentCard` 和 `NodeCard` 分别进行召回。起步方案可用 BM25/倒排索引匹配 `title`、`heading_path`、`keywords` 与 `summary`；具备向量能力时再做稠密召回或混合召回。
3. 用融合分数得到有限候选，例如 `top 20` 文档、每篇文档的 `top 3` 命中分支；随后用轻量 reranker 或规则过滤到 `top 3-8` 个待启动 worker 的文档。
4. 把命中的节点路径、关键词匹配和分数作为 `priority_context`，而非由 LLM 自行从全量节点中猜测优先级。

推荐的初始分数可解释地组合为：

```text
document_score = 0.45 * lexical_score
               + 0.30 * semantic_score
               + 0.15 * metadata_score
               + 0.10 * recency_or_authority_score
```

不具备向量索引时，`semantic_score` 可以为 0；仅用标题、路径、关键词和摘要建立 BM25 索引，也能将“全库启动 worker”降为“少数候选文档启动 worker”。LLM 改写可保留为召回扩展项，但必须通过离线评测证明召回率提升，否则不要让它增加首 token 延迟。

### 2. 使用分波次、成本感知的 worker 调度

不要一次性为所有候选文档创建 worker。维护一个按预期收益排序的等待队列，并使用固定并发窗口（例如 3 至 8 个）分波次启动。

```mermaid
flowchart LR
  Q[问题] --> C[候选召回与重排]
  C --> PQ[按收益/成本排序的文档队列]
  PQ --> W1[第一波：top N workers]
  W1 --> V{发现有效答案?}
  V -->|是| X[取消队列和运行中任务]
  V -->|否且仍有预算| W2[补充下一波 workers]
  W2 --> V
  V -->|候选耗尽| F[无答案或总 Agent 兜底]
```

调度优先级不应只看文档相关度，还应考虑预计成本。可使用：

```text
worker_priority = document_score * expected_answer_probability
                  / estimated_read_cost
```

其中 `estimated_read_cost` 可以由节点数量、摘要长度、文档长度、分支深度和历史平均耗时估计。启动后可用节点读取结果动态更新优先级：命中强关键词、出现直接证据的 worker 提升；多轮未命中、剩余节点多且相关度低的 worker 降级或停止。这个策略本质上是成本感知的 best-first search，而不是静态全并发。

建议设置明确预算：最大并行 worker 数、每个 worker 的最大节点读取数、总 token 预算、总时间预算和第一波最小覆盖数。预算耗尽时返回“证据不足”，而不是隐式继续全库扫描。

### 3. 分层节点池：从父节点到按需下钻

你的分层节点池方向是正确的，但消费规则必须以**正文覆盖范围**为准，不能仅以“父节点被选中”判断。PageIndex 中父节点范围通常包含子节点范围，父节点正文完整发送给模型时，子节点已经被覆盖；但父节点过长而被截断时，未发送的子节点仍是未知区域，不能从节点池永久删除。

建议每个节点维护以下字段：

```text
node_id, parent_id, child_ids, depth, line_start, line_end
summary, keywords, estimated_tokens
coverage_state: unseen | fully_read | partially_read | expanded | skipped
covered_line_ranges
uncovered_child_ids
```

分层读取协议：

1. **第 0 层，文档卡**：只向调度器提供文档摘要与元数据，用于文档级排序。
2. **第 1 层，根/父节点目录**：将父节点的 `title`、`summary`、关键词、行号和长度送入确定性排序器或节点选择 Agent；不要先发送正文。
3. **第 2 层，父节点正文**：选中父节点后，若 `estimated_tokens <= context_budget`，读取完整正文，标记该行号范围内的子节点为 `fully_read`。
4. **第 3 层，截断保护与子节点展开**：若父节点超过预算，先读取父节点自身的非子节点正文（引言、结论等）加上各直接子节点的标题/摘要；随后按相关度读取子节点正文。未进入本轮上下文的子节点保持 `unseen`，并加入下一轮可选池。
5. **第 4 层，叶子节点精读**：只有当父节点证据不足、内容被部分读取，或召回层已直接命中子节点时，才展开子节点；同样遵守 token 预算与覆盖记录。

示例：父节点 A 的范围包含 A1、A2、A3。若 A 的完整范围被送入模型，则 A1/A2/A3 均可标记为已覆盖；若 A 因长度限制仅发送了 A 的引言与 A1，则只可标记 A1 为已覆盖，A2/A3 必须仍在后续节点池中。这样既避免重复读取，又不因截断造成召回盲区。

对超长父节点，禁止简单按字符截断。应由解析阶段保存子节点边界，并通过 `get_node_payload(node_id, budget)` 返回带覆盖清单的结果：

```text
content
included_line_ranges
included_child_ids
omitted_child_ids
truncated: true | false
```

节点池只能依据 `included_line_ranges` 和 `included_child_ids` 更新消费状态。这样“已读”是可验证的状态，而不是一次工具调用的副作用。

### 4. 让 LLM 做判断，不让 LLM 做大规模排序

在全量文档或全量节点上让 Agent 选择“最可能的几个”，上下文大、成本高且排序不稳定。更合适的职责切分是：

- 索引、BM25/向量召回、过滤、分数融合、预算裁剪和节点覆盖状态由确定性代码完成。
- 小规模候选的语义重排可用轻量 reranker；只有候选已足够小，才使用 LLM 选择下一分支。
- LLM worker 只读取已经排序的少量正文，并判断“证据是否已足够回答”。

这也回应了上游线索层的问题：若没有真正的检索索引，改写只会增加 prompt 文本；若有索引，改写应作为查询扩展，与原 query 的命中结果融合，而不是替代原 query。

### 5. 提前终止、证据门槛与负向信号

除了“首个有效答案获胜”，还应补齐“没有希望的 worker 尽早退出”。每次节点读取后，worker 输出结构化状态：

```text
support_score, contradiction_score, remaining_relevance_upper_bound,
read_cost, answer_status, evidence_node_ids
```

可采用以下停止条件：

- 已有答案时，答案必须通过引用完整性、问题约束覆盖和证据直接性校验后才可获胜。
- 若 `remaining_relevance_upper_bound` 低于当前 winner 的证据质量，取消该 worker。
- 若连续两轮的最大相关分支均低于阈值，或预算耗尽，返回 `insufficient`。
- 存在多个候选答案时，不要等待所有文档全文扫描；只启动一小批“对当前答案最可能构成反证”的高分文档进行验证，然后收敛。

这种“验证少量反证候选”的做法通常比“让所有 worker 找到结束”更快，也能降低首个错误答案被快速放行的风险。

### 6. 借鉴当前 Agent Runtime 的执行理念

根目录项目提供的不是 RAG 算法，但其中的运行时思想可直接迁移：

- [streaming_executor.py](../../cc/tools/streaming_executor.py) 的流式启动思想：候选结果一到达即可启动下一步，不等待全部候选或全部工具返回。RAG 中可用于“首批文档召回完成即启动第一波 worker，同时继续补充后续候选”。
- [orchestration.py](../../cc/tools/orchestration.py) 的信号量限流：以 `asyncio.Semaphore` 限制 LLM 与内容读取的并发数，避免文档多时把模型限流、数据库连接或上下文预算打满。
- [task_registry.py](../../cc/session/task_registry.py) 的任务状态和取消：为每个 worker 保存状态、预算和取消句柄；winner 出现、优先级下降或总预算耗尽时立即取消，不只是在 UI 中忽略结果。
- `contextvars` 的任务隔离理念：每个 worker 只持有自己的 `document_id`、节点池和证据记忆，禁止共享可变节点池，防止跨文档消费状态污染。

建议把 worker 实现成小型状态机，而不是自由循环的 Agent：`queued -> running -> reading_parent -> expanding_child -> answered | insufficient | cancelled`。每次状态转换记录耗时、token、读取节点和覆盖范围，后续才能准确定位慢在候选召回、LLM 调用、内容读取还是尾部任务。

### 推荐的端到端流程

1. 离线解析：构建文档树、行号范围、摘要、关键词、父子关系、长度估算及 `DocumentCard` / `NodeCard` 索引。
2. 查询理解：保留原 query，按需生成扩展 query；提取实体和过滤条件。
3. 混合召回：先获取有限的高分文档和命中分支，不创建全库 worker。
4. 成本感知调度：以固定并发窗口启动第一波高收益 worker，流式补充后续候选。
5. 分层节点池：先选父分支；完整读取则覆盖子树，截断读取则仅展开未覆盖的子节点。
6. worker 以有限轮次检查直接证据；不足则更新上界、降级或结束。
7. runtime 执行证据校验、首个有效答案放行、反证候选验证和任务取消。
8. 无有效答案时，返回证据不足及已检查范围；总 Agent 只汇总，不重新全库检索。

## Prompt 设计要点

### 上游线索 Prompt

重点不是回答，而是把 query 扩展为可检索表达；输出弱线索，并在冲突时保留多路线索。

### 节点池 Tool Contract

明确其是确定性状态工具：首次按 `document_id` 初始化，随后按 `consumed_node_ids` 更新，返回 `remaining_nodes`、计数、版本和耗尽状态。返回池的进度，而非让 Agent 自行推断。

### 参考节点列表 Agent Prompt

重点是“从剩余节点池选择下一批节点”，不是回答。每轮最多选择 1 至 3 个节点，读取正文后更新消费状态；节点耗尽即停止，禁止再次调用 `get_document_structure()`。

### Worker Prompt

重点是循环判断、短证据记忆与局部回答。worker 通过参考节点列表 Agent 获取节点内容，不直接扫描历史 `get_line_content()`；正文不足时继续循环，池耗尽时返回无答案。

### Runtime 与总 Agent Prompt

快速放行由 runtime 的确定性校验完成，不依赖总 Agent prompt。只有不存在有效 worker 答案时，总 Agent 才可基于已返回的结构化 evidence 做保守汇总；不得重新编造证据或重新调用节点池。

## 实现状态与优先级

截图记录的当前实现方向如下：

| 优先级 | 方向 | 状态 | 复杂度 | 是否需要重建索引 |
|---|---|---|---|---|
| 1 | 节点池 Tool / `NodePoolState` | 已完成 | 中 | 否 |
| 2 | 参考节点列表 Agent 每轮选择 | 已完成 | 中 | 否 |
| 3 | worker 循环判断与 `evidence_memory` 收敛 | 已完成 | 中 | 否 |
| 4 | 禁止 worker 中途重置 `get_document_structure()` | 已完成 | 低到中 | 否 |
| 5 | 首个有效 worker 直接输出并取消其余 worker | 已完成 | 中 | 否 |
| 6 | 总 Agent 降级为无有效答案时的兜底 | 已完成 | 低到中 | 否 |
| 7 | `query_rewrite` / 双语线索持续优化 | 进行中 | 低到中 | 否 |
| 8 | 结构缓存 | 进行中 | 低 | 否 |

## 验证清单

1. 记录每次查询的 ready 文档数、worker 数、节点池初始节点数、剩余节点数及最终 evidence 数。
2. 对比改造前后的文档选择、节点选择、token 消耗、首 token 延迟和总耗时。
3. 验证同一 worker 在同一文档内消费节点后，会从剩余池继续选下一批，不重建完整顺序。
4. 验证 `get_document_structure()` 仅用于节点池初始化，worker 中途不重置消费进度。
5. 验证每轮参考节点列表 Agent 只选 1 至 3 个节点，且 `consumed_node_ids`、`pool_revision`、`remaining_count` 单调正确。
6. 验证节点池耗尽时 worker 返回文档无答案，并同时给出 `pool_exhausted=true` 与 `remaining_count=0`。
7. 验证首个有效结果需满足 `answered`、非空答案、直接 evidence 和一致引用。
8. 验证 winner 出现后，`pending` worker 被取消/回收，不再进入下一轮节点读取或 LLM 调用。
9. 验证 `insufficient` 或 evidence 错配的 worker 不会触发快速放行。
10. 验证只有所有 worker 都无有效答案时才进入总 Agent 兜底，且总 Agent 不重发起检索。

截图中记录的回归命令为：

```powershell
python -m pytest tests/kb_v2 -q
```

当时的记录显示：`65 passed, 16 warnings`，耗时约 `4.82s`。其中 Starlette `httpx` 测试客户端弃用提示和 `datetime.utcnow()` 弃用提示不影响本方案的功能验证。
