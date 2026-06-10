# Workflow 4: 网页 URL 解析

## 1. 获取网页内容

```bash
# 用 curl 获取 HTML，保存到临时文件
curl -L -o /tmp/paper_url_content.html '<URL>' \
  -H 'User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36'
```

或直接使用 WebFetch 工具获取页面内容。

## 2. HTML → Markdown 提取

派发 Agent(general-purpose) 提取：

```
Agent(
  subagent_type="general-purpose",
  description="提取网页论文内容",
  prompt="从以下 HTML 内容提取学术论文正文为 Markdown：
  [HTML 内容]

  提取规则：
  - 保留文章正文结构、章节顺序、段落顺序
  - 剥离导航、cookie 横幅、侧边栏、广告
  - 保留行内公式（MathML/LaTeX）、引用标记
  - 处理图片：保存 URL，记录位置
  - 对于 JavaScript 渲染缺失的内容，标注而非编造
  - 如为付费墙内容，标注「abstract only」

  输出：结构化 Markdown（metadata header + 正文章节）。
  保存到 /tmp/paper_url_extracted.md"
)
```

## 3. 进入共享下游流水线

网页输入**跳过 MinerU 解析**，直接从 LLM 翻译阶段开始：

1. Agent → LLM 翻译提取的 Markdown
2. 如 `__deep_read=true` → Agent 精读升级（wf5）
3. 主 Agent → CC 入库（自动执行）

**注意**：网页输入的页面锚点为 URL 而非页码。在翻译和入库时标注来源 URL。
