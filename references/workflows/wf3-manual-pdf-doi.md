# Workflow 3: 手动指定 PDF/DOI

## 1. 识别输入类型

| 输入 | 判断方式 | 动作 |
|------|----------|------|
| PDF 文件路径 | 以 `.pdf` 结尾且存在 | 直接使用 |
| DOI | 匹配 `10.\d{4,}/` 模式 | 解析为 PDF |
| arXiv ID | 匹配 `\d{4}\.\d{4,}(v\d+)?` 或 `arxiv.org/abs/` | 直接下载 PDF |
| 元数据引用 | "读这篇 Smith 2024 的论文" | 先搜索定位，再下载 |

## 2. DOI/arXiv → PDF 解析

DOI 解析优先级：arXiv 开放版 → Europe PMC → Unpaywall → Semantic Scholar OA → 出版商页面。

```bash
source /Users/yunjie/Postgraduate/.venv/bin/activate && \
PYTHONPATH=/Users/yunjie/Postgraduate python3 -c "
from paper_tools.download import download_paper
result = download_paper(doi='{doi}')
print(f'PDF: {result}')
"
```

或直接使用 arXiv:

```bash
# arXiv ID → PDF URL: https://arxiv.org/pdf/{arxiv_id}.pdf
curl -L -o /Users/yunjie/Postgraduate/academic_vault/Clippings/01-papers/{filename}.pdf \
  https://arxiv.org/pdf/{arxiv_id}.pdf
```

## 3. 进入共享下游流水线

按 `routing-and-ops.md` 中「Agent 派发规则」依次执行：
1. Agent → MinerU 解析
2. Agent → LLM 翻译
3. 如 `__deep_read=true` → Agent 精读升级（wf5）
4. 主 Agent → CC 入库（自动执行）

报告每篇处理结果。
