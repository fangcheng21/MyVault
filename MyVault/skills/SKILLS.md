# Skills 总览规范

> 本文件是 `skills/` 目录的总览型 Schema。任何 LLM 在使用某个 skill 前，应先理解本文件对各 skill 的定位、适用场景和使用方式。

## 目的

本文件用于回答三个问题：

1. 当前 `skills/` 目录里有哪些能力
2. 每个 skill 解决什么问题
3. 什么时候该调用哪个 skill

如果 `skills/` 目录新增、删除、重命名或重构 skill，必须同步更新本文件。

## 总规则

1. `skills/` 下每个子目录代表一种明确能力，不应出现职责重叠严重的 skill。
2. 调用 skill 前，先判断用户需求属于“知识整理”还是“可视化生成”。
3. 需要图形化表达时，优先从 `画布制图 / 白板绘图 / 流程绘图` 三者中做选择，而不是混用。
4. 新增 skill 时，必须同时补充：
   - skill 名称
   - 核心作用
   - 触发场景
   - 输入形式
   - 输出形式
   - 使用注意事项
5. `AGENTS.md` 中提到的 `Skills` 层，默认以本文件作为总览入口。

## 当前 Skills 清单

### 1. `skills/知识整理/`

作用：
- 维护整个 `MyVault` 的主工作流
- 负责 ingest、query、lint、publish、refresh
- 管理 `raw / library / wiki / output` 之间的知识流转

适用场景：
- 想把原材料或整理资料编译进 wiki
- 想基于 wiki 回答问题
- 想巡检知识库
- 想把知识输出成文章、报告、教程等
- 想联网重核某个主题

输入形式：
- `raw/` 中的原材料
- `library/` 中的整理资料
- 用户问题
- 发布需求

输出形式：
- `wiki/` 中的摘要、实体卡片、概念卡片、对比分析、综合分析
- `output/` 中的成稿文章、调研报告、演示文稿、操作教程、知识简报
- `log.md`、`index.md`、`lifecycle.md` 的更新

使用方式：
- `/llm-wiki ingest <raw/或library/路径/文件>`
- `/llm-wiki query <问题>`
- `/llm-wiki lint`
- `/llm-wiki publish <类型> [主题]`
- `/llm-wiki refresh <主题>`
- 需要维护 `library/` 资料结构时，额外参考 `skills/知识整理/references/library-maintenance-spec.md`

注意事项：
- 原则上不修改 `raw/` 中已有文件
- `raw/00_待分类箱/` 中的原材料在归属明确后，可由 `知识整理` 迁移到对应 raw 子目录
- `library/` 可编辑，可作为整理资料层
- `refresh` 新信息必须先固化到 `raw/`
- `library/` 下资料应按带序号目录与带序号文件组织，并优先聚类到已有主题目录与主题文件

### 2. `skills/画布制图/`

作用：
- 生成 Obsidian Canvas（`.canvas`）文件
- 适合做空间化信息布局、思维导图、结构草图

适用场景：
- 想把一组概念或结构做成 Obsidian Canvas
- 想做空间化整理，而不是发布型图表
- 想在 Obsidian 里直接拖拽、继续编辑

输入形式：
- 文本大纲
- 关系结构说明
- 节点与分组描述

输出形式：
- 合法的 `.canvas` JSON

使用方式：
- 当目标是 Obsidian 原生 Canvas 时调用
- 先读 `references/canvas-spec.md`
- 需要定位算法时读 `references/layout-algorithms.md`

注意事项：
- 输出只能是原始 JSON
- 节点不能重叠
- group 必须先于子节点出现

### 3. `skills/白板绘图/`

作用：
- 生成 Excalidraw 图
- 适合做更自由、更演示化、更具图解感的白板风格内容

适用场景：
- 想画架构图、流程图、白板草图、概念图
- 需要 Excalidraw 格式，而不是 Canvas 或 Mermaid
- 需要 Obsidian Excalidraw、标准 Excalidraw 或动画版 Excalidraw

输入形式：
- 文本说明
- 节点和关系描述
- 想要的输出模式（Obsidian / Standard / Animated）

输出形式：
- `.md` 包装格式的 Obsidian Excalidraw
- `.excalidraw`
- `.animate.excalidraw`

使用方式：
- 当目标是 Excalidraw 时调用
- 先读 `references/excalidraw-schema.md`

注意事项：
- 默认字段必须完整合法
- 不要输出非法字段
- 文本需要遵守中文引号和可读性规则

### 4. `skills/流程绘图/`

作用：
- 生成 Mermaid 图表
- 适合做流程图、关系图、结构图、简单思维图

适用场景：
- 想把结构直接嵌入 Markdown
- 想做 Mermaid 流程图、时序图、思维图
- 想输出文本可维护的图表，而不是图形文件

输入形式：
- 流程描述
- 结构描述
- 节点与关系说明

输出形式：
- Mermaid 代码块

使用方式：
- 当目标是 Markdown 内联图表时调用
- 先读 `references/syntax-rules.md`

注意事项：
- 严格规避 Mermaid 的编号列表冲突
- 节点标签要做字符转义
- 子图命名要使用合法 ID

### 5. `skills/对话归档/`

作用：
- 将用户与模型围绕某个问题、任务或事项的讨论保存为 `raw/` 原材料
- 保留讨论背景、问题、结论和原始对话脉络
- 支持检索相似历史对话并在原记录上继续续写

适用场景：
- 想把一次讨论沉淀为原始记录
- 想保存需求澄清过程、方案取舍过程、问题分析过程
- 想把对话保留下来，供后续整理进 `library/` 或 ingest
- 想找到之前聊过的相似问题并接着继续讨论

输入形式：
- 当前对话中与某个主题相关的讨论内容
- 用户明确要求归档的范围或主题

输出形式：
- 存放在 `raw/` 合适子目录下的 Markdown 对话记录文件
- 或对已有对话记录文件进行追加续写

使用方式：
- 当用户要求“保存这段对话”“归档这次讨论”“把这个问题的讨论存到 raw”时调用
- 先读 `references/archive-format.md`
- 根据主题选择 `raw/` 目录并保存为新文件
- 如用户要求续聊旧话题，先检索相似对话记录，再在用户确认后续写原文件

注意事项：
- 保存的是原材料，不是知识卡片
- 允许轻量整理，但不能改写原意
- 不应直接写入 `library/`、`wiki/` 或 `output/`
- 只有对话记录类 raw 文件允许受限追加写入
- 对话记录默认优先按工作 / 技术 / 生活主题分流；只有明确要求时才归入 `raw/01_每日随记/`

## Skill 选择规则

如果任务目标是：

- 整理知识库、更新 wiki、回答知识问题、发布内容：用 `知识整理`
- 做 Obsidian 原生空间排布图：用 `画布制图`
- 做 Excalidraw 白板风格图：用 `白板绘图`
- 做 Mermaid 文本图表：用 `流程绘图`
- 保存用户与模型之间的讨论记录到 `raw/`：用 `对话归档`

如果用户只说“画图”而没有指定格式，按以下顺序判断：

1. 想嵌入 Markdown 且保持文本可编辑：`流程绘图`
2. 想在 Obsidian 里自由拖拽节点：`画布制图`
3. 想要更像白板、演示图、手绘图：`白板绘图`

## 维护约定

后续新增 skill 时，必须同步更新本文件，至少补充以下内容：

```markdown
### N. `skills/新技能名/`

作用：
- ...

适用场景：
- ...

输入形式：
- ...

输出形式：
- ...

使用方式：
- ...

注意事项：
- ...
```

如果未更新本文件，则视为该 skill 的 Schema 不完整。
