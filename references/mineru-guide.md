# MinerU API 使用指南

## 基本调用

```python
from paper_tools.import_zotero import parse_with_mineru
import os

api_token = os.environ.get("MINERU_TOKEN")
result = parse_with_mineru(pdf_path, api_token)

# 返回格式
{
    "markdown": "解析后的 markdown 内容",
    "images": [{"name": "fig1.png", "data": b"..."}],
    "success": True/False,
    "error": None/"AuthError: ..."
}
```

## API 参数

- `model`: "pipeline"（推荐，端到端识别）
- `formula`: True（识别数学公式）
- `table`: True（识别表格结构）
- `language`: "ch"（中文文档优化，对英文也有效）
- `timeout`: 300（秒，大文件可能需要更长）

## 错误码

| 错误类型 | 含义 | 处理 |
|----------|------|------|
| `AuthError` | Token 无效或过期 | 停止全部，提示用户更新 `MINERU_TOKEN` |
| `QuotaExceededError` | 今日配额用完 | 停止当前阶段，报告已完成数 + 剩余待处理 |
| `ExtractFailedError` | 解析失败（可能是损坏文件） | 跳过该篇，记录原因 |
| `TimeoutError` | 解析超时 | 跳过该篇，建议减小文件或重试 |

## 启用方式

MinerU SDK 通过 pip 安装：

```bash
pip install mineru-open-sdk
```

Token 配制在 `.claude/settings.json`:

```json
{
  "env": {
    "MINERU_TOKEN": "your-token-here"
  }
}
```

## 输出说明

- **markdown**: 全文 markdown，包含标题、段落、表格、公式
- **images**: 提取的图片列表，需要保存到 `assets/01-papers/{论文名}/`
- 图片引用在 markdown 中为 `![](path/to/image.png)` 格式，需要转换为 Obsidian `![[path/to/image.png]]` 格式
