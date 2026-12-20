---
author: "Pei"
handle: "@XiaotiaoWang"
source: "https://x.com/XiaotiaoWang/status/2130555612828205163"
date: 2026-12-09T06:50:16.000Z
type: tweet
likes: 16
reposts: 5
replies: 12
bookmarks: 18
views: 1470
---
# Pei (@XiaotiaoWang)

新开对话别再重讲项目背景：4 套开源 AI Agent 跨会话记忆方案  
  
每次新开对话都要把项目架构、代码风格和历史决策重新讲一遍，烦到想摔键盘？给你的 AI Agent 接上这 4 套开源长期记忆方案，按规模对号入座：  
  
1、纯 Markdown + SQLite FTS5（个人项目首选）：零额外服务，把事实按日期和主题存成可读 Markdown，用 SQLite 做全文索引，透明可控还能直接进 Git 随时回滚。  
  
2、Mem0（中小团队开箱即用）：自动从对话流里抽取用户偏好与实体事实，支持冲突更新和过期淘汰，3 行代码就能给现有 Agent 加上跨会话记忆层。  
  
3、Letta / MemGPT（操作系统级分层记忆）：把 Agent 记忆拆成常驻核心记忆（Core Memory）和外置归档记忆（Archival Memory），由模型自己调用工具读写分页，适合超长程常驻助手。  
  
4、Zep / Graphiti（时序知识图谱）：给每条记忆打上生效时间与失效时间戳，专门解决“上周定方案 A、这周改成方案 B，普通向量库把新旧两条一起召回打架”的顽疾。  
  
别一上来就上最重的图数据库：个人用 Markdown+SQLite，产品级优先 Mem0，强时序业务再上 Graphiti。