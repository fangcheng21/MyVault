# 知识生命周期管理规范

> 可插拔扩展。删除 `wiki/lifecycle.md` 不会影响 wiki 核心功能。

## 数据分布

| 文件 | 承载字段 | 读取频率 |
|------|---------|---------|
| `wiki/index.md` | confidence, status | 高 |
| `wiki/lifecycle.md` | access, last_accessed, superseded_by, supersedes | 低 |

## Confidence

### 初始值

| 条件 | confidence |
|------|-----------|
| 单一来源，内容较薄 | 0.55 |
| 单一来源，内容充实 | 0.65 |
| 多来源交叉确认 | 0.75 |
| 综合分析页 | 0.80 |

### 强化事件（上限 1.0）

| 事件 | 变化 |
|------|------|
| 联网重核后未发现冲突 | +0.20 |
| 被 publish 引用 | +0.15 |
| 被新素材确认 | +0.10 |
| 被 query 命中 | +0.05 |
| lint 通过且无矛盾 | +0.02 |

> 如果联网重核发现重大更新并形成新的材料，则视为新的 ingest，并按对应规则重新计算 confidence。任何强化事件都会更新 `last_accessed`，并重置时间衰减计时器。

### 负向事件（下限 0.0）

| 事件 | 变化 |
|------|------|
| 发现矛盾结论 | -0.15 |
| 来源被标记为过时 | -0.10 |

### 时间衰减（在 lint 时执行）

| 距离上次访问天数 | 基础衰减 |
|------------------|---------|
| 30-59 天 | -0.02 |
| 60-89 天 | -0.05 |
| 90-179 天 | -0.10 |
| ≥ 180 天 | -0.15 |

实际衰减 = 基础衰减 × 类型系数

| 页面类型 | 系数 |
|---------|------|
| concepts / synthesis | ×0.5 |
| entities / summaries | ×1.0 |
| comparisons | ×1.5 |

## 状态流转

```text
active ──(90 天未访问且 confidence < 0.5)──→ stale
active ──(被取代 superseded)──────────────→ archived
stale  ──(query/publish 命中或被新来源确认)──→ active
stale  ──(180 天未访问且无新来源)─────────→ archived
archived ──(人工决定恢复)────────────────→ active
```

## 取代机制

1. `lifecycle.md` 中旧页面写入 `superseded_by`
2. 新页面写入 `supersedes`
3. `index.md` 中旧页面 `status` 改为 `archived`
4. 旧页面正文顶部添加：`> ⚠️ 本页面已被 [[new-page]]（YYYY-MM-DD）取代`
5. 新页面在“相关页面”中指向旧页面，并注明“取代自”

只有当核心结论被推翻时才触发取代。一般增量更新不算取代。

## 降级机制

当 `综合分析` 或 `对比分析` 的核心结论被新材料挑战时：

1. `status` 改为 `stale`
2. `confidence` -0.15
3. 正文顶部添加：`> ⚠️ 本页面部分结论已被新材料挑战，待重新核验`
4. 依赖它的实体页和概念页不自动降级
5. 重新核验后若结论仍成立，则恢复为 `active`，confidence +0.10

## 分层固化

```text
Procedural  output/成稿文章 | 调研报告 | 演示文稿 | 操作教程 | 知识简报
Semantic    wiki/对比分析/ + wiki/综合分析/
Episodic    wiki/实体卡片/ + wiki/概念卡片/
Working     wiki/素材摘要/
```

| 晋升方向 | 条件 | 动作 |
|---------|------|------|
| Working → Episodic | 摘要中的实体/概念被 2+ 素材提及 | 创建或更新实体/概念页 |
| Episodic → Semantic | 3+ 实体/概念形成可对比或可综合的主题 | 创建对比分析/综合分析页 |
| Semantic → Procedural | 用户触发 publish，或综合分析 confidence ≥ 0.85 | 生成成品输出 |

confidence 继承规则：新页面取依赖页面的加权平均，最低不低于 0.65。晋升不会删除底层页面。底层来源既可以是 `raw/` 原材料，也可以是 `library/` 整理资料。
