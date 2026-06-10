# 路由规则与通用操作

## 意图映射

| 触发信号 | 工作流 | MCP 需要？ |
|----------|--------|------------|
| 搜论文、查文献、find papers、search papers、文献检索、学术搜索 | wf1 | 是（或回退脚本） |
| 导入文献、从Zotero导入、import from Zotero、检查文献 | wf2 | 否 |
| 读论文、读这篇、精读论文、翻译论文 | wf3 | 否 |
| DOI:xxx、arXiv:xxxx.xxxxx、PDF 路径 | wf3 | 否 |
| 读URL、解析网页、parse URL | wf4 | 否 |

## 环境设置

### 必需

| 依赖 | 用途 | 状态 |
|------|------|------|
| `mineru-open-sdk` | MinerU API PDF 解析 | ✅ pip 已安装 |
| `MINERU_TOKEN` | MinerU API 认证 | `.claude/settings.json` → `env` |
| Python venv | `/Users/yunjie/Postgraduate/.venv` | `source .../bin/activate` |

### 推荐

| 依赖 | 用途 |
|------|------|
| `PUBMED_EMAIL` | NCBI PubMed API（MCP 搜索需要） |
| `NCBI_API_KEY` | PubMed 10 req/s（无 key 则为 3 req/s） |

### MCP server 启动（学术搜索）

使用 uv 启动内联 MCP server：

```bash
uv run --no-project \
  --directory /Users/yunjie/Postgraduate/academic_vault/.claude/skills/paper-pipeline/mcp-server \
  --with "mcp>=1.0.0,<2.0.0" \
  --with "requests>=2.28.0,<3.0.0" \
  --with "toml>=0.10.2,<2.0.0" \
  --with "lxml>=4.9.0,<6.0.0" \
  --with "pybliometrics>=4.4.1,<5.0.0" \
  python academic_search_server.py
```

## Agent 派发规则

1. **下载 PDF** → `Agent(subagent_type="general-purpose")`
2. **MinerU 解析** → `Agent(subagent_type="general-purpose")`（调用 `paper_tools.import_zotero.parse_with_mineru`）
3. **LLM 翻译** → `Agent(subagent_type="general-purpose")`（加载 `translation-guide.md`，翻译 markdown）
4. **精读升级** → `Agent(subagent_type="general-purpose")`（加载 wf5 + nature-reader 核心文件）
5. **CC 入库** → 主 Agent 直接写入（创建 source 页、更新 index.md、追加 log.md）

## 错误处理

| 错误 | 处理 |
|------|------|
| MinerU AuthError | 停止当前论文，报告 Token 无效 |
| MinerU QuotaExceeded | 停止当前阶段，报告剩余论文 |
| MinerU ExtractFailed | 跳过当前论文，继续下一篇 |
| 网络超时 | 跳过当前论文，重试最多 2 次 |
| PDF 下载失败 | 记录失败，报告无法获取的论文 |
| MCP server 不可用 | 回退到 `scripts/academic_search.py` |
| Zotero 数据库不存在 | 提示「请启动 Zotero」 |
| DOI 无法解析 | 尝试 Unpaywall → Semantic Scholar → 出版商页面 |

## 论文下载策略

1. Europe PMC（优先）→ 2. Unpaywall → 3. Semantic Scholar OA → 4. arXiv PDF（如适用）→ 5. 出版商页面

## 去重规则

- 主键: 规范化 DOI（小写，strip 前缀）
- 备选键: 标题 Jaccard 相似度 ≥ 0.90 + 第一作者姓氏匹配
