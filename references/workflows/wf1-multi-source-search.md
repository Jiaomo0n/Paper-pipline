# Workflow 1: 多平台搜索

**步骤**:

## 1. 分析查询

从用户输入提取：领域（材料/化学/生物/跨学科）、关键词、时间范围（近期/不限）、偏好（高引用/最新/相关性）。

## 2. 搜索

优先使用 MCP 工具 `search_papers`（默认 source: crossref + pubmed + arxiv）。
如果 MCP 不可用，回退到 `scripts/academic_search.py`：

```bash
source /Users/yunjie/Postgraduate/.venv/bin/activate
python /Users/yunjie/Postgraduate/academic_vault/.claude/skills/paper-pipeline/scripts/academic_search.py \
  "<用户关键词>" --limit 20 --mailto yunjie@example.com
```

## 3. 去重与排序

对合并结果：按 DOI 去重 → 按标准化标题去重（Jaccard ≥ 0.90 + 同第一作者姓）。

排序：默认相关性。用户指定"最新" → 日期倒序。"高引用/经典" → 引用数倒序。

## 4. 展示结果

取 Top 8，按以下格式展示：

```
找到 N 篇相关论文：

1. <英文原标题>
   📅 <年份> | 📰 <期刊名> | 引用 <N> 次 | ✅ PDF / ❌
   📝 <Abstract 的中文忠实转述，60-120字>

2. ...
...

输入编号下载（如 "1 3 5"），或 "全下"，或 "取消"
```

- ✅ = 已确认开放获取 PDF 可下载
- ❌ = 未找到可下载源

## 5. 等待用户选择

**硬约束**：在用户输入编号之前，不得进行任何下载操作。

## 6. 下载选中论文

用户确认后，派发 Agent(general-purpose) 下载：

```
Agent(
  subagent_type="general-purpose",
  description="下载选中论文 PDF",
  prompt="下载以下论文 PDF 到 /Users/yunjie/Postgraduate/academic_vault/Clippings/01-papers/：
  [论文列表含 DOI/标题]
  下载策略：1. Europe PMC 2. Unpaywall 3. Semantic Scholar OA 4. arXiv PDF 5. 出版商页面
  文件名格式：{第一作者姓氏}{年份}-{简短标题}.pdf
  返回每篇的标题 + PDF 路径。"
)
```

等待 Agent 完成，收集 PDF 路径。报告下载结果。

## 7. 进入共享下游流水线

按 `routing-and-ops.md` 中「Agent 派发规则」依次执行：
1. Agent → MinerU 解析每篇 PDF
2. Agent → LLM 翻译（加载 `translation-guide.md`）
3. （如 `__deep_read=true`）Agent → 精读升级（加载 wf5）
4. 主 Agent → CC 入库（创建 CC/Sources/，更新 index.md + log.md）

搜索/手动入口：CC 入库自动执行。
