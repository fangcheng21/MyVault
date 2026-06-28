---
name: visual-canvas
description: >
  生成 Obsidian Canvas（.canvas）文件，用于可视化信息、绘制思维导图、
  空间化整理笔记。当用户希望“看见”数据关系、梳理结构、头脑风暴，
  或把文字大纲转为图形布局时使用本技能。
---

# Canvas 创建器

根据文本内容生成合法的 Obsidian `.canvas` JSON。开始前先阅读 `references/canvas-spec.md`，确认节点/边结构和完整示例。

## 工作流

- [ ] 1. **分析结构**：识别根节点、一级分支、叶子节点。
- [ ] 2. **选择布局**：思维导图用 MindMap；分区组织用 Freeform。定位算法见 `references/layout-algorithms.md`。
- [ ] 3. **做合法性校验**：ID 全部唯一；节点不重叠；边引用有效；group 必须在其子节点之前出现。
- [ ] 4. **输出结果**：只输出原始 JSON，即 `{"nodes": [...], "edges": [...]}`，不要包说明文字或代码围栏。

## 关键约束

- **中文引号**：双引号用 `『』`，单引号用 `「」`，标准双引号在 JSON 中写成 `\"`。
- **层级顺序**：`nodes` 数组中必须先放 group，再放子 group，再放内容节点。
- **不要用 emoji**：用颜色预设 `"1"`-`"6"` 表达语义。
- **避免重叠**：若节点 A 在 `(0,0)` 且宽度为 250，则节点 B 的起始 x 至少为 650。

## 参考资料

| 文件 | 内容 |
|------|------|
| `references/canvas-spec.md` | 节点类型、边属性、颜色、完整示例 |
| `references/layout-algorithms.md` | 径向布局、树形布局、网格分区、连线侧边计算 |
| `assets/template-mindmap-simple.canvas` | 可工作的思维导图模板 |
| `assets/template-freeform-grouped.canvas` | 可工作的分组自由布局模板 |
