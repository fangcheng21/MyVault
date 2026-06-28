# Excalidraw JSON 结构参考

## 顶层结构与必需默认值

```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://excalidraw.com",
  "elements": [ ... ],
  "appState": { "gridSize": null, "viewBackgroundColor": "#ffffff" },
  "files": {}
}
```

**所有元素共有字段：**

`id`、`type`、`x`、`y`、`width`、`height`、`angle`、`strokeColor`、`backgroundColor`、`fillStyle`、`strokeWidth`、`roughness`、`opacity`、`roundness`、`groupIds`、`seed`、`isDeleted`、`locked`

**关键默认值：** `boundElements: null`、`updated: 1`、`version: 1`、`link: null`

> 不要使用 `rawText`、`frameId`、`index`、`versionNonce`

## 元素类型

### 图形（Rectangle / Ellipse / Diamond）

```json
{"id": "rect1", "type": "rectangle", "x": 100, "y": 100, "width": 200, "height": 80, "strokeColor": "#1e40af", "backgroundColor": "#dbeafe", "fillStyle": "solid", "strokeWidth": 2, "roughness": 1, "opacity": 100, "roundness": {"type": 3}, "groupIds": [], "seed": 1, "version": 1, "isDeleted": false, "boundElements": null, "updated": 1, "link": null, "locked": false, "angle": 0}
```

### 文本

在通用字段基础上增加：

`text`、`fontSize`、`fontFamily`、`textAlign`、`verticalAlign`、`originalText`、`autoResize`、`lineHeight`、`containerId`

```json
{"id": "txt1", "type": "text", "x": 150, "y": 130, "width": 100, "height": 25, "text": "内容", "fontSize": 20, "fontFamily": 5, "textAlign": "center", "verticalAlign": "middle", "originalText": "内容", "autoResize": true, "lineHeight": 1.25, "strokeColor": "#1e40af", "backgroundColor": "transparent"}
```

### 箭头与线

增加这些字段（不需要 `backgroundColor` / `fillStyle`）：

`points`、`startArrowhead`、`endArrowhead`

```json
{"id": "arr1", "type": "arrow", "x": 300, "y": 140, "width": 100, "height": 0, "points": [[0, 0], [100, 0]], "strokeColor": "#374151", "strokeWidth": 2, "startArrowhead": null, "endArrowhead": "arrow"}
```

## 绑定关系

### 文本绑定到容器

1. 矩形设置：`boundElements: [{ "id": "txt1", "type": "text" }]`
2. 文本设置：`containerId: "rect1"`

### 箭头绑定到图形

箭头对象增加：

```json
"startBinding": { "elementId": "rect1", "focus": 0, "gap": 5 },
"endBinding": { "elementId": "rect2", "focus": 0, "gap": 5 }
```

## 配色方案

**文本颜色（strokeColor）**

- `#1e40af`：深蓝，主标题
- `#3b82f6`：中蓝，副标题
- `#374151`：深灰，正文
- `#f59e0b`：橙色，强调

**图形背景色（backgroundColor）**

- `#dbeafe`：浅蓝，默认信息
- `#d1fae5`：浅绿，成功/输出
- `#fef3c7`：浅橙，警告/输入
- `#ede9fe`：浅紫，处理中
- `#f3f4f6`：浅灰，中性
