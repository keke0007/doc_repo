---
author: "shane wei"
handle: "@szw666888"
source: "https://x.com/szw666888/status/2137031389921075442"
date: 2026-12-27T03:42:42.000Z
type: tweet
likes: 6
replies: 2
bookmarks: 11
views: 832
---
# shane wei (@szw666888)

别一上来就给 Agent 猛灌向量库和知识图谱了！！  
  
90% 的人连最基础的记忆分层都没搞明白，扒开底层其实就三种玩法 👇  
  
1. 文件 = 本地 Markdown 笔记  
  
全摊在明面上，人类可读，记错了直接打开删改，零黑盒。  
代表项目：basic-memory  
Github链接：[github.com/basicmachines-…](https://github.com/basicmachines-co/basic-memory)  
  
2. 向量 = 语义模糊搜索  
  
忘了原话也没事，只要描述个大概意思，就能把沾边的历史记录捞出来。  
代表项目：claude-mem  
Github链接：[github.com/thedotmack/cla…](https://github.com/thedotmack/claude-mem)  
  
3. 图谱 = 刑侦剧里的案件白板  
  
人、事、时间点全用线连起来，前因后果和状态演变一目了然。  
代表项目：graphiti  
Github链接：[github.com/getzep/graphiti](https://github.com/getzep/graphiti)  
  
现在太多人一上来就无脑上向量库、卷知识图谱，结果 Agent 捞出一堆过期上下文时，连 debug 都无从下手——向量没法肉眼查，更没法 `git diff`。  
  
对绝大多数场景，纯文件 + 清晰的目录结构就够打 80% 的仗了：人类可读、能进 Git 管版本、改错零成本。  
  
等文件多到塞不下、搜不动再加向量，真要追时间线和状态演变再碰图谱，别一上来就给自己上强度。  
  
想顺手把底层逻辑补齐的，推荐直接啃这三篇大厂官方长文：  
  
- 理清记忆架构：Anthropic《The components of agent memory》——把 Agent 记忆拆成几个核心组件，讲清楚不同记忆该怎么存、怎么取、怎么更新。  
  
文章地址：[anthropic.com/research/compo…](https://anthropic.com/research/components-of-agent-memory)  
  
- 搞懂上下文管理：Anthropic《Effective context engineering for AI agents》——记忆本质上是上下文工程的延伸，这篇讲透了怎么给上下文瘦身、防信息腐烂。  
  
文章地址：  
[anthropic.com/research/effec…](https://anthropic.com/research/effective-context-engineering-for-ai-agents)  
  
- 直接抄工程代码：OpenAI《Context Engineering - Short-Term Memory Management with Sessions》——偏实战的 Cookbook，直接演示怎么用 Session 管好短期记忆、做截断和摘要压缩。  
  
文章地址： [developers.openai.com/cookbook/examp…](https://developers.openai.com/cookbook/examples/agents_sdk/session_memory)  
[x.com/AnnatarXBT/sta…](https://x.com/AnnatarXBT/status/2136709091800265049/video/1)

![🎥 Video](<shane%20wei%20(@szw666888).assets/image-01.jpg>)