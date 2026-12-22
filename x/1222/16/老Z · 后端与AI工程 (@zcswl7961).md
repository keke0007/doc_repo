---
author: "老Z · 后端与AI工程"
handle: "@zcswl7961"
source: "https://x.com/zcswl7961/status/2135208723153043932"
date: 2026-12-22T03:00:04.000Z
type: tweet
likes: 12
replies: 3
bookmarks: 15
views: 686
---
# 老Z · 后端与AI工程 (@zcswl7961)

整理了一张《Text-to-SQL 生产级 3 道防线简报图》，专治上线后“查错口径、金额翻倍、打挂主库”：1. 意图层：先做指标语义层映射，禁止模型直接猜裸表字段；2. 校验层：AST 语法树强制拦下无分区键查询与笛卡尔积 JOIN；3. 执行层：路由独立只读分析库 + 预估行数超阈值直接触发降级提示。

![Image](<老Z%20·%20后端与AI工程%20(@zcswl7961).assets/image-01.jpg>)