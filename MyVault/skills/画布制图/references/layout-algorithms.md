# Obsidian Canvas 布局算法

## 间距常量

```text
HORIZONTAL_GAP = 400   # 节点边缘之间的最小水平距离
VERTICAL_GAP   = 250   # 节点边缘之间的最小垂直距离
```

**重叠检查**：节点 B 不得落入节点 A 的 `(x, y, x+width, y+height)` 再加上上述 gap 扩展后的区域。定位完成后必须复查。

## MindMap：径向布局

根节点位于原点，子节点沿圆周排布。

```text
root.x = -(root.width / 2)
root.y = -(root.height / 2)

对每个子节点 i（总数为 N）：
  angle = i * (2π / N)
  child.x = radius * cos(angle) - child.width / 2
  child.y = radius * sin(angle) - child.height / 2
```

**半径建议**：
- 10 个及以下子节点：400px
- 11-20 个子节点：500px
- 20 个以上子节点：600px

二级分支通常垂直堆叠在父节点右侧，分支间距使用 `VERTICAL_GAP`。

## MindMap：树形布局（Top-Down）

适合层级较深的结构，每一层占据一行。

```text
第 0 层：root 居中放在 (0, 0)
第 N 层：y = N * (node_height + VERTICAL_GAP)
         x = 该层节点平均展开，并尽量相对父节点居中
```

## Freeform：分区网格

把画布拆成多个内容分区，每组内容占一个区域。

```text
cols = ceil(sqrt(N_groups))
rows = ceil(N_groups / cols)
zone_width  = canvas_width / cols
zone_height = canvas_height / rows

Zone i:
  x = (i % cols) * zone_width
  y = (i / cols) * zone_height
```

每个区域内部采用从左到右、从上到下的流式摆放，节点之间保持最小间距。

## 连线侧边计算

根据相对位置选择连接边：

```text
若 |dx| > |dy|：视为水平连接
  fromSide="right", toSide="left"（或反向）

若 |dy| >= |dx|：视为垂直连接
  fromSide="bottom", toSide="top"（或反向）
```

## 常见布局模式

| 模式 | 适用场景 | 摆放方式 |
|------|---------|---------|
| Timeline | 时间顺序内容 | 单行或单列排列，节点间保持固定间距 |
| Circular | 周期性流程 | 节点按固定半径排成圆 |
| Matrix | 对比分析 | 行列网格布局，单元尺寸统一 |
