# 成品输出页规范

## 目录结构

```text
output/
├── 成稿文章/      # 博客文章、公众号文章
├── 调研报告/      # 研究报告、技术调研报告
├── 演示文稿/      # 演示文稿（Marp Markdown 格式）
├── 操作教程/      # 教程、手把手指南
└── 知识简报/      # 周报、月报、知识简报
```

## Frontmatter

每个成品页面都必须包含：

```yaml
---
title: 成品标题
aliases: [alias1, alias2]
tags: [tag1, tag2]
category: post | report | slides | tutorial | newsletter
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources:
  - "wiki/page-path"
description: 一句话摘要，不超过 100 个字符
---
```

## 格式要求

### 通用规则

- 使用清晰的 h2/h3 标题层级
- 代码块必须注明语言类型
- 成品必须**独立可读**，不能依赖 wiki 内部 `[[wikilinks]]`
- `[[wikilinks]]` 必须转为普通 Markdown 链接或纯文本
- 来源引用使用脚注或参考文献格式
- LLM 负责生成草稿，人类负责审阅和定稿

### 类型化适配

| 类型 | 格式要求 |
|------|---------|
| post | 标准 Markdown，包含标题、摘要、正文、参考资料 |
| report | 标准 Markdown，包含摘要、正文、结论、参考资料 |
  | slides | 使用 Marp 格式，页面间用 `---` 分隔，frontmatter 包含 `marp: true` |
| tutorial | 步骤清晰，代码完整，可独立跟做 |
| newsletter | 条目化、简洁，聚焦近期重要洞察 |
