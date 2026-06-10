# 工具清单

## MinerU 解析

| 工具 | 用途 |
|------|------|
| `paper_tools.import_zotero.parse_with_mineru(pdf_path, api_token)` | MinerU SDK API 解析 PDF → markdown + images |
| Token: `MINERU_TOKEN` | 从 `.claude/settings.json` → `env` 读取 |

## 搜索（MCP 优先）

| 工具 | 来源 | 用途 |
|------|------|------|
| `search_papers` | academic-search MCP | 并发搜索 CrossRef + PubMed + arXiv |
| `get_paper_by_id` | academic-search MCP | 按 DOI/PMID/arXiv ID 获取详情 |
| `get_citation` | academic-search MCP | DOI → 格式化引用 |

**MCP 不可用时**：回退到 `scripts/academic_search.py`（OpenAlex API，stdlib-only）。

## paper_tools（Python 模块）

| 函数 | 用途 |
|------|------|
| `paper_tools.import_zotero._read_zotero_entries()` | 读取 Zotero SQLite 论文列表 |
| `paper_tools.import_zotero.cross_check(entries, vault_dois)` | Zotero ↔ Vault DOI 去重 |
| `paper_tools.import_zotero.save_md_and_images(entry, md, images)` | 保存 MD + 图片到 Clippings |
| `paper_tools.import_zotero.update_log(imported)` | 追加 CC/log.md |
| `paper_tools.download.download_paper(doi, arxiv_id, url)` | DOI → PDF 下载 |

## CC 知识库操作

| 工具 | 用途 |
|------|------|
| Agent(general-purpose) 或直接写入 | 创建 `CC/Sources/{文件名}.md` |
| 直接追加 | 更新 `CC/index.md` Sources 区域 |
| 直接追加 | 更新 `CC/log.md` |
