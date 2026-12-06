---
author: "meng shao"
handle: "@shao__meng"
source: "https://x.com/shao__meng/status/2129398675290173832"
date: 2026-12-05T17:03:01.000Z
type: tweet
likes: 79
reposts: 12
replies: 20
bookmarks: 109
views: 7256
---
# meng shao (@shao__meng)

LangChain 创始人 Harrison Chase：工单系统对 Agent 有超乎寻常的效用  
  
LangChain 创始人 @hwchase17 认为：工单系统听起来老派乏味，却是人和 Agent、以及 Agent 之间沟通的好办法。它能应对当下 Agent 工程里几件最难的事：评测与规格、长程状态，以及异步的人在回路。对公司和对 Agent 来说，沟通往往都是最难的一环；工单本来就是为公司内部沟通发展出来的，拿来启发 Agent 的沟通方式，也说得通。他后来还提到，有人觉得进入 Agent 时代就可以少写工单，他反倒认为工单可能比以往更重要；也不必上一套专门系统，用 git 或文件同样能跟踪。  
  
# 用法可以按「谁开单、谁做单」分成四种。  
  
1. 人开单，人做单。 这是今天常见的工单，比如图中的 Jira、Linear、Zendesk，以及 IT 服务台和客户支持。它能把长期项目组织起来，把要做的事情说清楚，也能从已完成的工单里看出做了什么、是谁做的。图里把它标成协作的基线：传递的是任务归属和状态，适合协调人与人的团队。  
  
2. 人开单，Agent 做单。 这一节的想法，来自他和 Databricks 的 Ali Ghodsi 谈企业如何把 AI 用起来。企业内部有许多定制流程，适合用 Agent 来改，但怎样真正做出效果并不显然。关键是先做出工单系统：「如果想把一件事自动化，就为它开一张工单，做完再关掉。」这种用法最适合大量相似、彼此独立、又便于人清点和验收的任务。客户支持是眼下最明显的例子，一部分是因为工单系统本来就在，Agent 容易接进去；像 Decagon 这类公司就在做 Agent 客户支持。即使原来没有工单，也可以新做一套。它让人容易看出完成了哪些工作，从而衡量结果、对应到回报，也给 Agent 提供了可以一路改进的指标。这就帮企业解决了评测与规格这个难题。  
  
3. Agent 开单，人做单。 这一节来自 LangChain 内部的 GTM 工程团队。他们有一个 GTM Agent，协助销售做外拓、回复进线、跟进客户，会持续在后台运行，但还不是完全自主：发邮件、发 LinkedIn 消息这类敏感或重要动作，仍希望有人把关。既然 Agent 一直在跑，就需要把求助和审批传给人。他们用的就是工单：每位销售都有一块看板，能看到 Agent 卡在自己这里的任务。有人问需要人时谁开单、谁关单，Chase 的回答是：Agent 开，人关。这种用法最适合主动、持续在线、自己能做不少事、但某些动作仍要人帮忙或批准的 Agent，解决的是异步人在回路。  
  
4. Agent 开单，Agent 做单。 这一节的启发，来自他和 Factory 的 Eno Reyes 的一次对谈。Factory 新上线了 workstreams：Agent 推动长时间、偏自主的目标，还常常拉起子 Agent。把这些工作都放在上下文里跟踪，效果不会好。于是 Factory 给 Agent 自己做了一套工单。推进过程中，Agent 会给自己或子 Agent 开单，主要供这套 Agent 系统使用，用来拆分和跟踪不同工作，并不主要写给人看。这种用法最适合能够自主推进长程目标、并且常常可以拉起子 Agent 的系统，同时解决长程状态和 Agent 之间的沟通。  
  
这四种用法也可以随能力往前移。例如 GTM 团队希望走到这一步：人先帮 Agent 做完前几件事，Agent 从中学习，再开始自己完成工单，从而进入 Agent 对 Agent 的状态。Chase 也认为，聊天和工单会并存；要使这套办法成立，工单本身还需要能够验收。他后来还补了一句原先没写进去的话：工单很适合做审计。

![Image](<meng%20shao%20(@shao__meng).assets/image-01.jpg>)

> **Harrison Chase (@hwchase17)**
> 
> ![Article cover](<meng%20shao%20(@shao__meng).assets/image-02.jpg>)
> 
> 📝 **The unreasonable effectiveness of ticketing systems for agents**
> 
> Ticketing systems may sound boring and legacy - but they are actually a fantastic way for human-to-agent and agent-to-agent communication. They solve some of the hardest agent engineering problems...
> 
> Ticketing systems sound boring and legacy, but they solve some of the hardest problems in agent engineering:  
>   
> 1/ Human → Agent: evals and specs  
> 2/ Agent → Human: async HITL  
> 3/ Agent → Agent: long-horizon state