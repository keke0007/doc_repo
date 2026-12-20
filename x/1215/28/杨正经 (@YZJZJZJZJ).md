---
author: "杨正经"
handle: "@YZJZJZJZJ"
source: "https://x.com/YZJZJZJZJ/status/2131969259257356410"
date: 2026-12-13T04:27:36.000Z
type: thread
likes: 2
replies: 1
bookmarks: 2
views: 282
---
# 杨正经 (@YZJZJZJZJ)

多智能体协作时，最怕的就是上下文断了，之前积累的知识也跟着丢。  
  
这个开源项目 ZestMem 就是专门解决这个问题的。  
  
它用 Go 写了一个持久化记忆服务，可以让 Codex、Claude Code 等 AI Agent 共享知识，跨会话保存和检索，不用每次从头开始。  
  
核心就两个 MCP 工具：  
  
remember：保存记忆  
recall：搜索记忆  
  
底层使用 PostgreSQL 17 + pgvector，支持向量检索。  
  
简单说，就是给多个 AI Agent 建一个共用的长期记忆库，任务结束了，知识还在。  
  
做多 Agent 协作的可以看看😂

> ![Link card preview](<杨正经%20(@YZJZJZJZJ).assets/image-01.jpg>)
> 
> 🔗 [**GitHub - jahwag/zestmem: Distributed, context-bounded memory for autonomous agent teams**](https://t.co/UnBFqejQLQ)
> 
> _From github.com_

---

骑行圈真好，都能分配老婆

![🎥 Video](<杨正经%20(@YZJZJZJZJ).assets/image-02.jpg>)