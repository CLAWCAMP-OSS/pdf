# pdf

> Markdown → 专业排版 PDF · 支持 CJK · pandoc + weasyprint · Claude Code skill。

## 功能

- Markdown → PDF（pandoc 渲染 HTML，weasyprint 出 PDF）
- **CJK 友好**——内置中日韩字体 fallback（PingFang SC / Microsoft YaHei / Hiragino Sans）
- 3 个内置 CSS 模板：`report`（默认）/ `minimal` / `aicamp`（示例品牌模板，自己改成你的 org）
- 自动修复常见 pandoc 渲染问题（metadata 块间距、列表前空行、heading 后空行）
- 批量模式：`*.md` 一次出全部
- 单文件 / 批量 / 自定义 CSS path 全支持

## 安装

```bash
# 方式 1: npx skills
npx skills add CLAWCAMP-OSS/pdf

# 方式 2: git clone
git clone https://github.com/CLAWCAMP-OSS/pdf.git ~/.claude/skills/pdf
```

## 依赖

```bash
brew install pandoc
pip3 install --user weasyprint
```

## 使用

```
把 report.md 转成 PDF
/pdf report.md
/pdf report.md --template minimal
/pdf *.md  # 批量
```

## 模板

| 模板 | 说明 |
|---|---|
| `report` | **默认。** 专业报告，带页码，无品牌页脚 |
| `minimal` | 简洁，类 GitHub 风格，无边框装饰 |
| `aicamp` | 示例品牌模板（橙色调 + AI CAMP 页脚），**复制改成你自己的 org 名字** |

要做自己的品牌模板：复制 `templates/aicamp.css` → 改文字和颜色 → 用 `--template ./your-brand.css`。

## 常见坑

- **中文乱码** → 确认 CSS 含 CJK fallback（模板都已含）
- **metadata 字段挤到一行** → 在连续的 `**Key:** Value` 之间加空行（skill 自动修复）
- **列表渲染失败** → `**Label:**` 和第一个 `- item` 之间加空行（skill 自动修复）
- **表格越界** → CSS 中 `table { width: 100%; font-size: 10pt; }`

## License

MIT — 见 [LICENSE](LICENSE)。

## 来自

[CLAWCAMP](https://github.com/CLAWCAMP-OSS) · 成人 AI 实战培训
