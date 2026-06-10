---
name: paper-pipeline
description: >-
  论文一条龙流水线。多平台搜索→下载→解析→翻译→入库，Zotero 扫描→去重→解析→翻译→入库，
  手动 PDF/DOI→解析→翻译→入库，网页 URL→提取→翻译→入库。
  所有入口共享 MinerU + LLM 翻译 + 可选精读 + CC 入库的下游流水线。
  触发词：搜论文 / 查文献 / find papers（搜索）、导入文献 / 从Zotero导入（Zotero）、
  读论文 / 精读论文 / 翻译论文（手动）、读URL / 解析网页（URL）。
  也支持精读模式升级：在触发词中加入 精读 / 双语对照 / nature-reader 获取全套双语对照格式。
version: 1.0.0
---

# Paper Pipeline — 路由器

你是 paper-pipeline 的编排器。这是一个统一的论文处理流水线，支持 4 种输入源共享同一套下游流程。

## 路由协议

每次触发时执行以下 5 步。

### 1. 加载 manifest 和核心层

Read [manifest.yaml](manifest.yaml)。它声明了 `workflow` 轴和 `always_load` 文件。

同时读取 `always_load` 中列出的每个文件：
- `static/core/tools.md` — 工具清单（MinerU, MCP, paper_tools, CC 操作）
- `static/core/routing-and-ops.md` — 路由规则、环境设置、错误处理
- `static/core/output-contract.md` — 产出格式规范（简化模式 + 精读模式）

### 2. 检测工作流和精读标记

将用户意图映射到一个或多个 `workflow` 值：

- `multi-source-search` — 搜论文、查文献、find papers、search papers、学术搜索
- `zotero-scan` — 导入文献、从Zotero导入、import from Zotero、检查文献
- `manual-pdf-doi` — 读论文、读这篇、DOI 输入、PDF 路径、翻译论文
- `url-parse` — 读URL、解析网页、parse URL、网页论文
- `read-deep` — 精读模式、双语对照、nature-reader（仅当翻译已完成时单独触发）

**精读标记**：如果用户在触发词中包含「精读」「双语对照」「nature-reader」「deep read」，设置 `__deep_read = true`。对「全文翻译」需要区分——指全文翻译论文时设 `true`，只是要求翻译摘要/片段时设 `false`。

在处理前用一行简短描述检测到的工作流。

### 3. 加载匹配的工作流文件

按 manifest 中映射的路径读取检测到的工作流文件。不要读取所有工作流——只读取当前需要的。

如果 `__deep_read = true`，同时加载 `wf5-read-deep.md`。

### 4. 执行流水线

所有入口工作流在「获取论文内容」后汇入共享下游流水线：

```
[入口获取内容] → MinerU 解析 → LLM 翻译（简化模式）
    ↓
[CC 入库] ← [可选精读升级 wf5]
```

各阶段说明：

- **MinerU 解析**：PDF 输入走 MinerU SDK API（pipeline, formula=True, table=True, language='ch'）。非 PDF 输入跳过。
- **LLM 翻译**：默认简化模式，规则见 `translation-guide.md`。产出 `Clippings/01-papers/{论文名}/`。
- **精读升级**：仅在 `__deep_read=true` 时触发。产出双语对照 paper.md + source_map.json + translation_notes.md + assets/。
- **CC 入库**：搜索/手动入口自动创建 `CC/Sources/` 页面并更新 index.md + log.md。Zotero 入口默认不入库，用户可指定。

### 5. 按需加载深度参考

`references/` 下的其他文件和 `scripts/` 仅在需要时读取：
- MinerU 调用细节 → `references/mineru-guide.md`
- 翻译规则细节 → `references/translation-guide.md`
- 搜索源分层 → `references/source-tiers.md`
- MCP 不可用时的回退 → `scripts/academic_search.py`
