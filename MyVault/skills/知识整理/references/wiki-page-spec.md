# Wiki 页面格式规范

## 目录结构

```text
wiki/
├── index.md         # 全局索引（含 confidence、status）
├── log.md           # 操作日志（保留最近 30 天）
├── 日志归档/       # 按月归档的历史日志
├── lifecycle.md     # 【可插拔】生命周期详细数据
├── 实体卡片/       # 实体页（工具、框架、组织、人物）
├── 概念卡片/       # 概念页（设计模式、方法论、理论框架）
├── 素材摘要/       # 素材摘要页（每份素材一页）
├── 对比分析/       # 对比分析页（A vs B）
└── 综合分析/       # 综合分析页（跨素材综合、趋势分析）
```

## Frontmatter

每个 wiki 页面必须包含：

```yaml
---
title: 页面标题
aliases: [alias1, alias2]
tags: [tag1, tag2]
category: entities | concepts | summaries | comparisons | synthesis
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources:
  - "[[raw/path/source-filename]]" 或 "[[library/path/source-filename]]"
description: 一句话摘要，不超过 100 个字符
---
```

## 正文结构要求

- 使用清晰的 h2/h3 标题层级
- 关键术语使用 `[[wikilinks]]` 指向其他 wiki 页面
- 引用原始素材时使用 `[[raw/path/filename]]`，引用整理资料时使用 `[[library/path/filename]]`
- 每个页面结尾都要有 `## 相关页面` 小节，列出所有交叉引用
- 代码块必须注明语言类型
