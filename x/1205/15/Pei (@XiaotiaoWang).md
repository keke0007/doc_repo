---
author: "Pei"
handle: "@XiaotiaoWang"
source: "https://x.com/XiaotiaoWang/status/2128690813148524595"
date: 2026-12-04T03:20:13.000Z
type: tweet
likes: 35
replies: 21
bookmarks: 23
views: 2368
---
# Pei (@XiaotiaoWang)

很多开发者一做 AI 应用，上来就急着部署一套庞大的分布式向量数据库，结果运维折腾一周、召回效果还不如关键词搜索。按真实数据量选这 4 个就够了：  
  
1、SQLite + FTS5 全文检索 + sqlite-vec：十万条以内个人与中小项目神器，单文件零运维，关键词精确匹配加语义向量混合检索一把梭。  
  
2、pgvector（PostgreSQL 插件）：如果主业务本来就在用 Postgres，直接开一个插件就能把业务表和向量检索放进同一个事务里，彻底消灭双写同步坑。  
  
3、Qdrant：数据量真上到百万级、需要复杂元数据过滤和低延迟高并发检索时的开源硬核首选，Rust 编写，内存效率极高。  
  
4、纯 Markdown 目录 + ripgrep（给 Coding Agent 用）：像代码库和个人知识库这种强结构资料，直接让 Agent 按目录索引加精准正则检索，往往比盲目切片算向量准得多。  
  
架构选型第一铁律：能用现有数据库和简单检索解决的，绝不为了“显得专业”多引入一套分布式组件。