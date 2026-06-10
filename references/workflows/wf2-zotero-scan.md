# Workflow 2: Zotero 扫描

## 1. 扫描 Zotero

```bash
source /Users/yunjie/Postgraduate/.venv/bin/activate && \
PYTHONPATH=/Users/yunjie/Postgraduate python3 paper_tools/import_zotero.py --scan --json-output
```

**输出解读**：
- `new_entries` 中 `has_pdf: true` → 可进入解析
- `new_entries` 中 `has_pdf: false` → 标注「无 PDF 附件」
- `orphaned_files` → 报告中展示
- `no_doi_entries` → 报告中展示

**如果 Zotero 数据库不存在**：提示「请先启动 Zotero 并确保数据库在 `~/Zotero/zotero.sqlite`」。

**如果无新增论文**：直接跳到步骤 4 输出报告。

## 2. 展示新增列表 + 用户确认

```
📊 Zotero 扫描结果：N 篇新增

1. <标题> | <年份> | <DOI> | ✅ PDF
2. ...

输入编号选择（如 "1 3 5"），或 "全部"，或 "取消"
```

**Zotero 入口特殊选项**：询问用户「是否将选中论文也创建 CC/Sources/ 页面？」（默认仅保存到 Clippings/01-papers/）。

## 3. 逐篇处理

对每篇选中论文，派发 Agent(general-purpose)：

```
Agent(
  subagent_type="general-purpose",
  description="MinerU解析+翻译论文",
  prompt="处理这篇论文：
  PDF: {pdf_path}
  Zotero entry: {entry_json}

  步骤：
  1. python -c "
  from paper_tools.import_zotero import parse_with_mineru, save_md_and_images
  import os, json
  result = parse_with_mineru('{pdf_path}', os.environ['MINERU_TOKEN'])
  print(json.dumps({...}, ensure_ascii=False))
  "
  2. 如果成功，加载 translation-guide.md 翻译规则，翻译 markdown
  3. python -c "
  from paper_tools.import_zotero import save_md_and_images
  save_md_and_images(entry, translated_md, images)
  "
  返回处理结果。"
)
```

**错误处理**：
| 异常 | 行为 |
|------|------|
| MinerU AuthError | 停止全部，报告 Token 无效 |
| MinerU QuotaExceeded | 停止当前阶段，报告已完成/剩余 |
| MinerU ExtractFailed | 跳过该篇，继续下一篇 |
| 单篇超时 | 跳过该篇，继续下一篇 |

## 4. 完整性报告

全部处理后输出报告：

```markdown
📊 **文献导入报告 — YYYY-MM-DD**

**✅ 本次导入：N 篇**
| # | 标题 | 年份 | DOI | 状态 |
|---|------|------|-----|------|
| 1 | ... | ... | ... | ✅ |

**⚠️ Zotero 有但 Vault 缺失：M 篇**
**🔗 Vault 孤立文件：K 个**
**📝 无 DOI 条目：P 篇**
```

## 5. CC 入库（可选）

仅当用户在步骤 2 中选择入库时，为主 Agent 创建 CC/Sources/ 页面并更新 index.md + log.md。

## 6. 更新日志

```bash
source /Users/yunjie/Postgraduate/.venv/bin/activate && \
PYTHONPATH=/Users/yunjie/Postgraduate python3 -c "
from paper_tools.import_zotero import update_log
import json
update_log(json.loads('''[{...}]'''))
"
```
