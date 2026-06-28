---
name: visual-mermaid
description: >
  从文本生成语法安全、结构清晰的 Mermaid 图。用户提到 Mermaid、
  画图、流程图、思维导图等需求时使用。
---

# Mermaid 创建器

根据文本生成语法安全、专业可读的 Mermaid 图表。

## 工作流

- [ ] 1. **分析需求**：识别图类型（Flowchart、Sequence、Mindmap 等）和方向（TB/LR）。
- [ ] 2. **起草节点与连线**：严格规避 Mermaid 常见语法冲突。
- [ ] 3. **应用样式**：给节点应用有语义的配色。
- [ ] 4. **输出结果**：使用 ` ```mermaid ` 代码围栏包裹，直接输出或保存。

## 关键语法规则

- **编号列表冲突**：`1. 文本` 会破坏 Markdown/解析器。必须改写为 `1.文本`、`① 文本` 或 `[1] 文本`。
- **Subgraph 命名**：带空格的 subgraph 必须使用 ID，例如 `subgraph core["核心流程"]`。
- **节点连接**：边只能连接节点 ID，不能直接连接节点标签。
- **标签中的禁用字符**：`"` 改为 `『』`，`()` 改为 `「」`。
- **换行**：HTML `<br/>` 只在圆形节点 `(( ))` 中比较稳定；长文本优先拆成独立节点。

## 配色方案

通过 `style NodeID fill:#hex,stroke:#hex,stroke-width:2px` 应用：

- **输入/成功**：`fill:#d3f9d8,stroke:#2f9e44`
- **过程/逻辑**：`fill:#e5dbff,stroke:#5f3dc4`
- **动作/强调**：`fill:#ffe8cc,stroke:#d9480f`
- **输出/结果**：`fill:#c5f6fa,stroke:#0c8599`
- **标题/头部**：`fill:#1971c2,stroke:#1971c2,color:#ffffff`
- **中性/背景**：`fill:#f8f9fa,stroke:#dee2e6`

## 参考资料

| 文件 | 内容 |
|------|------|
| `references/syntax-rules.md` | Mermaid 细节语法、边界场景和布局模式 |
