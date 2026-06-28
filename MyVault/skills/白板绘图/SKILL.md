---
name: visual-excalidraw
description: >
  从文本内容生成 Excalidraw 图。支持 Obsidian（.md）、标准
  Excalidraw（.excalidraw）和带动画顺序的格式。用户提到
  Excalidraw、画图、流程图、思维导图、可视化等需求时使用。
---

# Excalidraw 创建器

根据文本内容生成合法的 Excalidraw JSON。开始前先阅读 `references/excalidraw-schema.md`，确认元素结构和配色规则。

## 工作流

- [ ] 1. **识别模式**：按用户关键词判断输出为 Obsidian、Standard 或 Animated。
- [ ] 2. **分析结构**：识别节点、层级和关系。
- [ ] 3. **计算布局**：控制最小间距（20-30px），估算文本宽度并做居中。
- [ ] 4. **生成 JSON**：确保所有元素 ID 唯一。
- [ ] 5. **按模式输出**：使用对应文件格式保存到当前工作目录。

## 输出模式

### 1. Obsidian 格式（默认）

- 文件扩展名：`.md`
- 使用 Excalidraw 插件包装格式

### 2. Standard 格式

- 文件扩展名：`.excalidraw`
- 只输出原始 JSON
- `source` 必须是 `"https://excalidraw.com"`

### 3. Animated 格式

- 文件扩展名：`.animate.excalidraw`
- 原始 JSON
- 每个元素都要带动画顺序，例如：

```json
"customData": { "animate": { "order": 1, "duration": 500 } }
```

## 关键约束

- **不要包含**：`frameId`、`index`、`versionNonce`、`rawText`
- **默认值必须正确**：`boundElements: null`、`updated: 1`、`locked: false`
- **字体统一**：全部文本使用 `fontFamily: 5`（Excalifont）和 `lineHeight: 1.25`
- **中文引号**：双引号用 `『』`，单引号用 `「」`
- **不要使用 emoji**
- **保证可读性**：字号通常 16-20px，最小 14px；浅底深字，避免对比度过低
- **推荐画布范围**：宽 0-1200，高 0-800

## 参考资料

| 文件 | 内容 |
|------|------|
| `references/excalidraw-schema.md` | 元素模板、绑定方式、颜色方案 |
