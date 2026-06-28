---
name: llm-wiki
description: >
  当用户希望把笔记、文章或资料整理为结构化 wiki，基于已编译知识提问，
  巡检知识库，生成博客/报告/幻灯片等成品，或核验知识是否过时时，使用本技能。
  即使用户没有明确说“wiki”，像“整理这篇文章”“帮我查知识库”“写一篇博客”
  “检查知识库健康度”这类请求也应激活本技能。
metadata:
  author: fangcheng
  version: "1.0"
  category: knowledge-management
---

# LLM Wiki

## 用法

| 子命令       | 用法                                                             | 适用场景                       |
| --------- | -------------------------------------------------------------- | -------------------------- |
| `ingest`  | `/llm-wiki ingest <raw/path/filename 或 library/path/filename>` | 用户提供了新的原材料或整理资料，想要消化进 wiki |
| `query`   | `/llm-wiki query <question>`                                   | 用户希望基于 wiki 中的知识获得回答       |
| `lint`    | `/llm-wiki lint`                                               | 用户希望检查 wiki 的结构和内容健康度      |
| `publish` | `/llm-wiki publish <type> [topic]`                             | 用户希望输出成品内容                 |
| `refresh` | `/llm-wiki refresh <topic>`                                    | 用户希望联网重核某个主题               |

支持的成品类型：`post` | `report` | `slides` | `tutorial` | `newsletter`

## 按需加载的参考文档

不要预加载。只有在命中触发条件时才读取对应文档：

| 文档 | 触发条件 |
|------|---------|
| [references/wiki-page-spec.md](references/wiki-page-spec.md) | 创建或更新 wiki 页面时，需要确认 frontmatter 和目录规范 |
| [references/output-page-spec.md](references/output-page-spec.md) | 生成成品输出时，需要确认目录和格式 |
| [references/tags-spec.md](references/tags-spec.md) | 需要给页面打标签，但不确定标签体系时 |
| [references/naming-spec.md](references/naming-spec.md) | 需要给新页面命名，但不确定命名规则时 |
| [references/index-spec.md](references/index-spec.md) | 第一次更新 index.md，需要确认表格结构时 |
| [references/log-spec.md](references/log-spec.md) | 第一次写入 log.md，需要确认日志格式时 |
| [references/lifecycle-spec.md](references/lifecycle-spec.md) | 处理置信度异常、衰减、取代、降级时 |
| [references/library-maintenance-spec.md](references/library-maintenance-spec.md) | 需要整理、归并、续写 `library/` 资料，或不确定如何编号与聚类时 |

## 关键约束

- **原则上不修改 `raw/` 里的现有文件**。`raw/` 是原始事实来源。联网得到的新材料也必须以“新文件”的方式追加。
- **`raw/00_待分类箱/` 允许迁移**。其中尚未归类的原材料，在经过判断归属后，可按 raw 路由规则移动到对应 `raw/` 子目录，但不改写文件内容。
- **`library/` 是整理资料层**。这里允许 Human 与 LLM 协作整理、修订，也允许从 `output/` 回流导入。
- **`library/` 必须聚类维护**。同主题资料优先归入同一主题目录和同一主题文件，并保留变更记录。
- **`library/` 必须全层级编号命名**。除顶层既有分区外，第二层及更深目录、以及资料文件本身，都必须使用带序号命名。
- **`lifecycle.md` 是可插拔的**。如果该文件不存在，则跳过所有生命周期相关步骤。
- **`index.md` 必须使用表格格式**，且每一行要包含 confidence 与 status。
- **成品必须独立可读**。发布到 `output/` 的内容不能依赖内部 `[[wikilinks]]`。
- **一次 ingest 更新 10-15 个页面是正常的**。不要因为改动多而中途停下。
- **陈旧页面仍可被引用，但必须提示风险**。当回答依赖 stale 页面时，要明确说明信息可能过时。
- **`refresh` 必须等待用户确认**，确认后才能把联网结果保存到 `raw/`。

---

## ingest

从 `raw/` 或 `library/` 读取素材，提取知识，创建或更新 wiki 页面。

1. **读取源文件**：从 `raw/` 或 `library/` 中读取指定素材。
2. **提取关键信息**：识别实体、概念、核心论点、数据和结论。
3. **如源文件位于 `raw/00_待分类箱/`**：先判断其应归属的 `raw/` 子目录；若归属明确，则先迁移原文件，再继续后续步骤。
4. **与用户确认重点**：先汇报关键发现，必要时确认关注方向。
5. **创建或更新 wiki 页面**（格式见 `wiki-page-spec`，标签见 `tags-spec`，命名见 `naming-spec`）：
   - 摘要页 → `wiki/素材摘要/`
   - 实体页 → `wiki/实体卡片/`
   - 概念页 → `wiki/概念卡片/`
6. **处理矛盾**：如果新素材与既有内容冲突，要在页面中显式标注，引用新旧来源；若存在 `lifecycle.md`，冲突页 confidence -0.15。
7. **维护交叉引用**：相关页面之间使用 `[[wikilinks]]` 双向关联。
8. **执行生命周期判断**（若 `lifecycle.md` 存在）：
   - 新页面设置初始 confidence（薄内容 0.55 / 充实内容 0.65 / 多来源交叉确认 0.75 / 综合页 0.80）
   - 既有页面被新来源确认：confidence +0.10
   - 触发晋升：摘要中的实体或概念被 2+ 素材提及时，创建或更新实体/概念页
   - 触发取代：核心结论被推翻时，旧页写入 superseded_by，新页写入 supersedes，并将旧页状态改为 archived
9. **更新 index.md**：增补或更新条目，并写入 confidence 与 status。
10. **更新 lifecycle.md**（若存在）：新页面新增记录，已有页面更新 access 与 last_accessed。
11. **记录日志**：按 `log-spec` 追加一条操作记录。

当输入来自 `library/` 或需要先整理进 `library/` 时，额外遵循：

- 先检查 `library/` 下是否已有相同方向的主题目录
- 再检查是否已有同一主题文件可直接续写
- 默认优先合并到已有主题文件
- 新建主题目录与资料文件时都使用带序号命名
- 对持续维护的 `library/` 文件补充 `## 变更记录`
- 如需判断如何聚类、拆分或编号，读取 `library-maintenance-spec`
- 如果源文件来自 `raw/00_待分类箱/` 且已迁移，需要同步更新后续引用中的 raw 路径
- 对技术主题的 `library/` 文档输出，严格遵循 `library-maintenance-spec` 中的五段式技术文档结构与写作规范

### 完成后校验

- [ ] 新建页面的 frontmatter 是否完整
- [ ] 所有 `[[wikilinks]]` 是否都指向现有页面
- [ ] index.md 的页面总数是否已更新
- [ ] log.md 是否已追加新日志

---

## query

基于 wiki 中已编译的知识回答用户问题。

1. **读取 index.md**：定位相关页面，优先使用高 confidence 且 active 的页面。
2. **深读相关页面**：读取实体、概念、摘要、对比、综合等页面。
3. **做新鲜度检查**：如果核心页面 confidence < 0.6 或状态为 stale，主动建议或执行联网核验。
4. **综合答案**：基于 wiki 和必要的外部信息作答。如果发现重大新增信息或冲突，要询问用户是否保存为新的 raw 素材。
5. **更新生命周期**（若存在 `lifecycle.md`）：命中的页面 access +1，last_accessed 更新为当天；index.md 对应 confidence +0.05。不要直接改动被查询页面正文。
6. **提供引用**：答案中要引用具体 wiki 页面和原始素材；如果用了联网结果，要附来源链接。
7. **判断是否值得归档**：如果答案复用价值高，可建议保存为 `wiki/对比分析/` 或 `wiki/综合分析/` 页面。
8. **记录日志**。

> 当 wiki 信息不足时，可以回读 `raw/` 补充原始事实，也可以参考 `library/` 中已有整理资料，再把增量知识沉淀回 wiki。

---

## lint

检查 wiki 健康状况并修复问题。

1. **运行结构检查脚本**：`python3 skills/知识整理/scripts/lint-check.py`
   输出 JSON 报告，包含：
   - 页面总数校验（实际值 vs 声明值）
   - 孤立页面列表（没有入链）
   - 缺失页面列表（被引用但不存在）
   - frontmatter 缺失字段
   - 单向链接列表（A→B 但 B↛A）
2. **运行生命周期检查脚本**（若 `lifecycle.md` 存在）：
   `python3 skills/知识整理/scripts/lifecycle-check.py`
   输出 JSON 报告，包含：
   - 时间衰减建议（基础衰减 × 类型系数）
   - 状态流转建议（active → stale / stale → archived）
3. **做语义层检查**（结合脚本结果与页面内容）：
   - 识别互相矛盾的论断
   - 判断单向链接是否需要补反向引用
   - 判断综合/对比页的核心结论是否应降级
   - 给出尚未晋升但已满足条件的页面建议
   - 针对 stale 且高频主题，建议用户执行 `refresh`
   - 无矛盾页面可获得 confidence +0.02
4. **执行日志归档**：`python3 skills/知识整理/scripts/log-archive.py`
   先用 `--dry-run` 预览，再去掉参数正式执行。
5. **生成修复清单**：汇总结构问题与语义问题，经用户确认后实施修复。
6. **记录日志**。

### 修复后校验

- [ ] 已确认的问题是否全部修复
- [ ] 是否没有引入新的坏链
- [ ] index.md 的页面总数是否准确

---

## publish

从 wiki 内容生成面向外部的成品。

1. **确认需求**：明确类型（文章/报告/幻灯片/教程/简报）、读者和篇幅。
2. **定位来源**：读取 index.md，优先使用高 confidence、active 的页面。
3. **阅读来源页面**：深读相关实体、概念、摘要和综合页。
4. **生成草稿**：依据 `output-page-spec` 生成内容，并保存到对应 `output/` 子目录。
5. **做格式适配**：把 `[[wikilinks]]` 转为普通 Markdown 链接或纯文本，引用采用脚注或参考文献格式。
6. **更新生命周期**（若存在 `lifecycle.md`）：被引用页面 access +1，last_accessed 更新；index.md confidence +0.15。
7. **等待用户审阅**：展示草稿，按反馈修改。
8. **记录日志**。

### 发布前校验

- [ ] 成品中不包含 `[[wikilinks]]`
- [ ] frontmatter 完整
- [ ] 来源以脚注或参考文献形式呈现

> 当某篇综合分析的 confidence ≥ 0.85 时，应主动建议发布。用户确认后，如果该成品长期有复用价值，也可建议导入 `library/40_成稿导入/`，并优先合并进已有同主题资料文件，同时补写变更记录。

---

## refresh

联网重核某个主题，并在需要时更新 wiki。

1. **识别目标页面**：读取当前主题页面及其核心结论。
2. **联网检索**：查找最新进展、版本更新、重大变化。
3. **评估差异**：对比 wiki 现有内容与最新信息，标出新增点和冲突点。
4. **请求确认**：向用户说明发现，并询问是否保存为新的 raw 原材料。
5. **执行更新**（用户确认后）：
   - 按 `AGENTS.md` 的 raw 路由规则，把新信息保存到最合适的 `raw/` 子目录
   - 如有必要，再整理出一份 `library/` 资料稿
   - 然后执行 ingest，回写 wiki
6. **记录日志**。
