# Workflow 5: 精读升级（nature-reader 模式）

将简化翻译升级为 nature-reader 全套双语对照格式。在已有 MinerU markdown 基础上，重新构建源锚定的双语对照输出。

## 前置条件

- 简化翻译已完成（`Clippings/01-papers/{name}/{name}.md` 存在）
- 论文 PDF 可访问

## 1. 加载 nature-reader 核心文件

```
Read /Users/yunjie/Postgraduate/skill-polishing/nature-skills/skills/nature-reader/manifest.yaml
Read /Users/yunjie/Postgraduate/skill-polishing/nature-skills/skills/nature-reader/static/core/principles.md
Read /Users/yunjie/Postgraduate/skill-polishing/nature-skills/skills/nature-reader/static/core/workflow.md
Read /Users/yunjie/Postgraduate/skill-polishing/nature-skills/skills/nature-reader/static/core/output-contract.md
```

## 2. 检测源格式并加载对应 fragment

判断论文是 pdf-text / scanned-pdf / html，从 nature-reader 加载对应 fragment：

```
Read /Users/yunjie/Postgraduate/skill-polishing/nature-skills/skills/nature-reader/static/fragments/source/{format}.md
```

## 3. 构建全文 source map

- 分配块 ID：S001, S002, ...（正文）、C001, ...（图注）、F001, ...（图）、T001, ...（表）
- 每块记录：页码、类型、原文、翻译、顺序索引、置信度

## 4. 翻译（双语对照）

在已有简化翻译基础上，按 nature-reader 的格式输出双语对照：

```markdown
<a id="S001"></a>
**Source:** p.1 S001

**Original:** [原文]

**中文:** [译文]
```

## 5. 提取图表并放置

参考 nature-reader `references/figure-extraction.md`：
- 裁剪图表到 `assets/`
- 放在首次实质性提及处
- 保留原文图注 + 中文图注

## 6. 生成产出文件

在 `Clippings/01-papers/{论文名}/` 下生成：
- `paper.md`（双语对照主文件）
- `source_map.json`
- `translation_notes.md`
- `assets/`（图表裁剪）

## 7. pre-response verification

- [ ] `paper.md` 包含 `**Original:**` 和 `**中文:**` 块对
- [ ] 每个 `assets/` 下的图片都在 `paper.md` 中有引用
- [ ] `source_map.json` 是合法 JSON
- [ ] `translation_notes.md` 记录了不确定性
