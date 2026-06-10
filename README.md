# Paper Pipeline — Unified Literature Processing Skill

> 论文一条龙 · 统一文献处理流水线

[![Architecture](https://img.shields.io/badge/manifest-multi--axis-blue)](#architecture)
[![Version](https://img.shields.io/badge/version-1.0.0-green)](#)
[![MinerU](https://img.shields.io/badge/parse-MinerU-orange)](#)
[![MCP](https://img.shields.io/badge/search-MCP%20%2B%20fallback-purple)](#)

A **Claude Code skill** that consolidates literature ingestion into a single manifest-driven pipeline. Four input sources share one downstream: MinerU parsing → LLM translation → optional deep-read → CC knowledge base ingestion.

一个统一的 Claude Code Skill，将文献导入整合为单一 manifest 驱动流水线。四种输入源共享同一套下游流程：MinerU 解析 → LLM 翻译 → 可选精读 → CC 知识库入库。

---

## Architecture / 架构

```
User Input / 用户输入
    │
    ├── "搜论文" ──→ wf1: Multi-Source Search (CrossRef + PubMed + arXiv)
    ├── "导入文献" ──→ wf2: Zotero Scan (Zotero SQLite → dedup → parse)
    ├── "读论文" ──→ wf3: Manual PDF/DOI (direct parse)
    └── "读URL" ──→ wf4: URL Parse (HTML extraction, skip MinerU)
            │
            ▼
    Shared Downstream / 共享下游
    MinerU Parse → LLM Translate → [Deep Read (wf5)] → CC Ingest
```

## Directory Structure / 目录结构

```
paperpipline/
├── SKILL.md                          # Router / 入口路由器
├── manifest.yaml                     # File loading map / 文件加载映射
├── config/
│   └── triggers.toml                 # Trigger words / 触发词配置
├── mcp-server/                       # Inline academic-search MCP server
│   ├── academic_search_server.py
│   ├── sources/                      # CrossRef, PubMed, arXiv, Scopus, ScienceDirect
│   ├── utils/                        # Config, errors, logging
│   ├── tests/
│   └── config.toml
├── static/core/
│   ├── tools.md                      # Tool inventory / 工具清单
│   ├── routing-and-ops.md            # Routing rules + error handling / 路由规则
│   └── output-contract.md            # Output format spec (2 tiers) / 产出规范
├── references/
│   ├── workflows/
│   │   ├── wf1-multi-source-search.md
│   │   ├── wf2-zotero-scan.md
│   │   ├── wf3-manual-pdf-doi.md
│   │   ├── wf4-url-parse.md
│   │   └── wf5-read-deep.md          # nature-reader bilingual upgrade
│   ├── mineru-guide.md               # MinerU API usage
│   ├── translation-guide.md          # LLM translation rules
│   └── source-tiers.md               # Search source reliability tiers
└── scripts/
    └── academic_search.py            # No-MCP fallback (OpenAlex, stdlib-only)
```

## Four Input Sources / 四种输入源

| Entry / 入口 | Trigger / 触发词 | Description |
|-------------|-----------------|-------------|
| **wf1 Search** | `搜论文` `查文献` `find papers` | Multi-source search (CrossRef + PubMed + arXiv), user selects, download, parse |
| **wf2 Zotero** | `导入文献` `从Zotero导入` | Scan Zotero DB, dedup by DOI, batch parse new entries |
| **wf3 Manual** | `读论文` DOI / PDF path | Direct parse a specific PDF or DOI → translate → ingest |
| **wf4 URL** | `读URL` `解析网页` | Extract academic HTML → skip MinerU → translate → ingest |

## Output Tiers / 产出层级

| Tier | Trigger | Output |
|------|---------|--------|
| **Simplified** (default) | Any trigger | Chinese translation MD + extracted images → `Clippings/01-papers/` |
| **Deep Read** (opt-in) | Add `精读` / `双语对照` / `nature-reader` | Bilingual `paper.md` + `source_map.json` + `translation_notes.md` + cropped assets |

## Prerequisites / 前置依赖

| Dependency | Purpose | Install |
|------------|---------|---------|
| `mineru-open-sdk` | PDF parsing via MinerU API | `pip install mineru-open-sdk` |
| `MINERU_TOKEN` | MinerU API auth | Set in `.claude/settings.json` → `env` |
| `uv` | MCP server runtime | `brew install uv` |
| `PUBMED_EMAIL` | NCBI PubMed API (optional) | Set in env |
| Python venv | `paper_tools` scripts | `/path/to/.venv` with `paper_tools` |

## MCP Server Setup / MCP 配置

Add to `.claude/mcp.json`:

```json
{
  "mcpServers": {
    "academic-search": {
      "command": "uv",
      "args": [
        "run", "--no-project",
        "--directory", "<PATH_TO>/paperpipline/mcp-server",
        "--with", "mcp>=1.0.0,<2.0.0",
        "--with", "requests>=2.28.0,<3.0.0",
        "--with", "toml>=0.10.2,<2.0.0",
        "--with", "lxml>=4.9.0,<6.0.0",
        "--with", "pybliometrics>=4.4.1,<5.0.0",
        "python", "academic_search_server.py"
      ]
    }
  }
}
```

Then enable in `.claude/settings.json`:

```json
{
  "enabledMcpjsonServers": ["academic-search"]
}
```

## CC Knowledge Base Integration / CC 知识库

The skill auto-ingests papers into the CC/ knowledge base following Karpathy's LLM Wiki methodology:

| Directory | Created When | Content |
|-----------|-------------|---------|
| `CC/Sources/` | Always (search/manual), optional (Zotero) | Paper summary with frontmatter |
| `CC/index.md` | Every ingest | Updated with new entries |
| `CC/log.md` | Every ingest | Append-only operation log |

Entity (材料物质/合成工艺) and Concept pages are created by the `wiki-maintainer` skill (manual trigger) when ≥2 sources reference the same entity/concept.

## Error Handling / 错误处理

| Error | Behavior |
|-------|----------|
| MinerU `AuthError` | Stop all, report invalid token |
| MinerU `QuotaExceeded` | Stop phase, report completed/remaining |
| MinerU `ExtractFailed` | Skip paper, continue next |
| Network timeout | Skip paper, retry max 2 times |
| PDF download failed | Record failure, report |
| MCP server unavailable | Fallback to `scripts/academic_search.py` (OpenAlex) |
| Zotero DB not found | Prompt "Please start Zotero" |

## License

MIT — see the parent repository.
