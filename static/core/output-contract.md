# 产出格式规范

两种层级：简化翻译（默认）和精读模式（nature-reader 全套）。

## 层级 1: 简化翻译模式（默认）

**产出文件**:
- `Clippings/01-papers/MM-DD-AuthorYear-Slug.md`（中文翻译 MD）
- `assets/01-papers/{md_basename}/`（MinerU 提取的图片）

**MD 文件格式**:

```markdown
---
title: "论文标题"
title_en: "Original English Title"
doi: "10.xxx/xxx"
authors: "Smith J, Wang L"
year: 2024
journal: "Journal Name"
zotero_key: "ABC123"
tags: []
created: 2026-06-10
source: "MinerU + paper-pipeline"
---

# 中文译名

> 原文标题: Original English Title

## 摘要
[中文翻译摘要]

## 1. 引言
[中文翻译正文，公式/表格/数据保留原文]
...
```

**翻译规则**（详见 `translation-guide.md`）:
1. 标题保留英文原文 + 添加中文译名
2. 摘要全文翻译为简体中文
3. 正文逐段翻译为简体中文，公式、表格数据、数字、化学式保持不变
4. 参考文献保留原文不翻译
5. 图片路径保留不修改（`![[assets/01-papers/...]]` 语法）
6. 已是中文的内容跳过翻译

## 层级 2: 精读模式（wf5-read-deep）

**额外产出文件**（在已有简化翻译基础上追加）:
- `paper.md` — 双语对照主文件
- `source_map.json` — 结构化源锚点
- `translation_notes.md` — 不确定性记录
- `assets/` — 图表裁剪

**paper.md 格式**:

```markdown
---
title: "论文标题"
venue: "Journal Name"
source_type: pdf-text
language: en
source_path: "path/to/pdf"
---

## 页面/章节索引

| Section | Page | Block Range |
|---------|------|-------------|
| Abstract | p.1 | S001-S005 |

---

<a id="S001"></a>
**Source:** p.1 S001

**Original:** [原文段落]

**中文:** [中文翻译]

---

<a id="F001"></a>
### Fig. 1. [简短译名]

**Placed near:** p.3 S012
**Source:** p.4 C001

![Fig. 1](assets/fig1.png)

**Original caption:** [原文图注]

**中文图注:** [图注翻译]

**Reading note:** [简要说明]
```

**pre-response verification**（精读模式）:
- [ ] `paper.md` 包含 `**Original:**` 和 `**中文:**` 块对
- [ ] 每个图片/表格链接在 `assets/` 下存在
- [ ] `source_map.json` 是合法 JSON 并包含源块 ID
- [ ] `translation_notes.md` 记录了跳过/不确定/草稿内容

## CC 入库格式

**CC/Sources/{文件名}.md**:

```markdown
---
title: "论文标题"
type: source
tags: [论文笔记, <领域标签>]
sources: ["<MD文件名>"]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# 论文标题

> 来源：[[Clippings/01-papers/{MD文件名}]]

## 研究背景与动机
[2-3 句]

## 材料与方法
[关键方法]

## 主要发现与结果
[核心结论]

## 创新点与意义
[1-2 句]

## 与我的研究关系
[关联说明]

## 局限性与疑问
[1-2 句]
```

**CC/index.md 更新**: 在 Sources 区域新增一行 `| [[CC/Sources/{文件名}]] | {一句话描述} | {日期} |`

**CC/log.md 追加**: `## [YYYY-MM-DD] ingest | {标题}`
