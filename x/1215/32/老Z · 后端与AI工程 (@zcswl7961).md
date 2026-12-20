---
author: "老Z · 后端与AI工程"
handle: "@zcswl7961"
source: "https://x.com/zcswl7961/status/2131721729370366442"
date: 2026-12-12T12:04:00.000Z
type: tweet
likes: 20
replies: 11
bookmarks: 24
views: 3457
---
# 老Z · 后端与AI工程 (@zcswl7961)

各位做企业级数据问答（Text-to-SQL）的兄弟，请教一个实战细节：  
  
如果大模型生成的 SQL 语法完全正确，但直接把三张千万级流水大表做了无索引全表 JOIN，一执行就把分析库打挂，你们在 SQL 执行网关层是怎么做执行代价拦截的？