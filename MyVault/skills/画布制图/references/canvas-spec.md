# Obsidian Canvas JSON 规范

顶层结构：

```json
{
  "nodes": [...],
  "edges": [...]
}
```

## 节点类型

所有节点都共享这些字段：`id`、`type`、`x`、`y`、`width`、`height`、`color`（可选）。

### text

```json
{"id": "abc123", "type": "text", "x": 0, "y": 0, "width": 250, "height": 100, "text": "# 标题\n\n内容", "color": "4"}
```

### file

```json
{"id": "def456", "type": "file", "x": 300, "y": 0, "width": 400, "height": 300, "file": "path/to/file.md"}
```

可选字段：`subpath`，用于链接到文件中的指定标题，如 `"#Heading"`。

### link

```json
{"id": "jkl012", "type": "link", "x": 0, "y": -200, "width": 250, "height": 100, "url": "https://example.com"}
```

### group

视觉容器节点。必须在 `nodes` 数组中出现在其子节点之前。

```json
{"id": "group1", "type": "group", "x": -50, "y": -50, "width": 600, "height": 400, "label": "章节标题", "color": "4"}
```

可选字段：`background`、`backgroundStyle`（`"cover"` | `"ratio"` | `"repeat"`）。

## 边

必填字段：`id`、`fromNode`、`toNode`

可选字段：
- `fromSide` / `toSide`：`"top"` | `"right"` | `"bottom"` | `"left"`
- `fromEnd` / `toEnd`：`"none"` | `"arrow"`
- `color`
- `label`

```json
{"id": "e1", "fromNode": "abc123", "fromSide": "right", "toNode": "def456", "toSide": "left", "toEnd": "arrow", "label": "关联"}
```

## 颜色预设

`"1"` 红色 · `"2"` 橙色 · `"3"` 黄色 · `"4"` 绿色 · `"5"` 青色 · `"6"` 紫色

自定义颜色可用十六进制，如 `"#4A90E2"`。同一张 Canvas 内尽量统一使用一种风格。

## 中文文本编码

- 中文双引号 → `『』`
- 中文单引号 → `「」`
- 英文双引号 → `\"`

```json
{"text": "『核心概念』包含:「子概念A」和「子概念B」"}
```

## 完整示例

```json
{
  "nodes": [
    {"id": "group001", "type": "group", "x": -50, "y": -50, "width": 700, "height": 500, "label": "核心概念", "color": "4"},
    {"id": "center01", "type": "text", "x": 0, "y": 0, "width": 300, "height": 120, "text": "# 中心主题\n\n主要思想", "color": "4"},
    {"id": "branch01", "type": "text", "x": 400, "y": -100, "width": 220, "height": 100, "text": "子主题 A", "color": "5"},
    {"id": "branch02", "type": "text", "x": 400, "y": 100, "width": 220, "height": 100, "text": "子主题 B", "color": "5"}
  ],
  "edges": [
    {"id": "e1", "fromNode": "center01", "fromSide": "right", "toNode": "branch01", "toSide": "left", "toEnd": "arrow"},
    {"id": "e2", "fromNode": "center01", "fromSide": "right", "toNode": "branch02", "toSide": "left", "toEnd": "arrow"}
  ]
}
```
