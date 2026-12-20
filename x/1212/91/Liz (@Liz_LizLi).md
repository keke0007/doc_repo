---
author: "Liz"
handle: "@Liz_LizLi"
source: "https://x.com/Liz_LizLi/status/2129560563906957515"
date: 2026-12-06T12:56:18.000Z
type: tweet
likes: 14
replies: 3
bookmarks: 9
views: 492
---
# Liz (@Liz_LizLi)

多Agent系统最难的不是让每个Agent变聪明，而是让它们知道谁干什么、谁等谁、谁卡住了谁来接手。  
  
这就是协调——多Agent系统里最重要的部分。  
  
协调拆成两层：基础设施（用什么搭）和协调模式（怎么用）。这篇讲基础设施的第一块：Task Ledger。  
  
一、Task Ledger是什么  
  
一句话：一张记录Agent待办工作的清单。  
  
它解决四个问题：  
  
- 记录每项任务的状态和归属  
  
- 跟踪哪些工作已经完成  
  
- 决定接下来该跑什么  
  
- 支持故障恢复——某个Agent认领了任务没完成，另一个可以接手  
  
二、实例：微软Magentic-One  
  
论文里的典型例子。一个Orchestrator Agent维护Task Ledger，下面挂着Coder、Terminal、WebSurfer、FileSurfer四个worker。  
  
Magentic-One用了两本账：  
  
- Task Ledger：记录事实、计划、任务拆解  
  
- Progress Ledger：跟踪每项任务的进展，决定下一步调用谁  
  
还有一个兜底机制——系统一旦停滞，强制回到Task Ledger重新审视全局。有点像流程图里的回退节点，防止Agent在死循环里空转。  
  
核心思想很简单：Task Ledger就是Agent团队的待办清单，谁在干什么、干到哪了、下一步给谁，全靠这本账。  
  
三、协调的全景  
  
这段对谈把协调拆成了基础设施和协调模式两层：  
  
- 基础设施：Task Ledger、共享内存、worktree隔离  
  
- 协调模式：角色分工、资源分配、协商  
  
模式是实施协调的方式，基础设施是为实现协调而构建的东西。先想清楚你需要哪层基础设施，再选协调模式。  
  
对做多Agent工程的人来说，这个框架很实用——别一上来就讨论"用层级还是去中心化"，先把任务怎么记录、怎么分配、卡住了谁来接手这件事想明白。

![🎥 Video](<Liz%20(@Liz_LizLi).assets/image-01.jpg>)