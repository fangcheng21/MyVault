# log.md 格式规范

操作日志采用追加写入模式，绝不修改已有记录。仅保留最近 30 天，旧日志由 lint 归档到 `wiki/日志归档/YYYY-MM.md`。

```markdown
# Wiki 日志

## [YYYY-MM-DD] ingest | 素材标题
- 来源：`raw/path/filename`
- 新建：[[page1]], [[page2]]
- 更新：[[page3]]（新增 xxx 小节）

## [YYYY-MM-DD] query | 用户问题
- 查阅：[[page1]], [[page2]]
- 输出：[[comparison-page]]（已保存到 wiki）

## [YYYY-MM-DD] lint | 健康检查
- 更新：[[page3]]（新增 xxx 小节）
- 检查结果：
  - xxx
- 修复动作：
  - xxx
- 已修复：N 项 | 待处理：M 项

## [YYYY-MM-DD] publish | 成品标题
- 类型：post | report | slides | tutorial | newsletter
- 输出：`output/成稿文章/filename.md`
- 来源：[[page1]], [[page2]]

## [YYYY-MM-DD] refresh | 主题
- 来源：`url`
- 新建：[[page1]], [[page2]]
- 更新：[[page3]]（新增 xxx 小节）
```
