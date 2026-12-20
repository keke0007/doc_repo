---
author: "shane wei"
handle: "@szw666888"
source: "https://x.com/szw666888/status/2130891342700327231"
date: 2026-12-09T11:49:56.000Z
type: tweet
likes: 12
replies: 6
bookmarks: 19
views: 3412
---
# shane wei (@szw666888)

如果你正在做 AI Agent，老觉得写 Demo 挺神、一上线就瞎编，这篇英文长文强烈建议先收藏。替懒得啃原文的用大白话讲透核心：同一个模型、同样提示词，决定 Agent 靠不靠谱的根本不是智商，而是模型外面包的那三层：先把边界管死：权限别只写在提示词里，必须卡在程序层；工具接口尽量做窄；任务干到哪步单独存下来，别指望它靠翻几十页聊天记录记进度。  
  
返工要指明具体哪错了：别笼统喊它“写好一点”，要直接把错题清单丢回去定向修；而且跑满次数还没通过就必须算失败强停，绝不能把最后一遍凑合当成品交差。  
先做稳单任务，最后再拆流程：别一上来就捏二十个 Agent。先把单任务验收和自动修错跑稳，真有互不干扰的分支再并行；算钱也别只看单次便宜，便宜模型返工五次其实更贵。  
  
最好用的吃透办法：把这篇文章贴进 Claude / GPT，顺手附上你现在做的 Agent 代码或设计，直接问："对照这篇里的三层做法，逐条帮我查一下我现在这套系统缺了哪层、最容易在哪翻车，列一份这周就能改的清单。"认真跑一遍，比刷五十个二手视频管用。

> **delost (@thedelost)**
> 
> ![Article cover](<shane%20wei%20(@szw666888).assets/image-01.jpg>)
> 
> 📝 **Harness, Loops and Graphs: How to Build AI Agents That Actually Finish the Job (full guide)**
> 
> Most people try to make their agents smarter when they should be making their systems better.
> Imagine asking two agents to produce the same research report. They have the same model, the same prompt...