---
author: "Kai"
handle: "@kqyno7"
source: "https://x.com/kqyno7/status/2127422358965412341"
date: 2026-11-30T15:19:50.000Z
type: tweet
likes: 23
replies: 4
bookmarks: 16
views: 1845
---
# Kai (@kqyno7)

Agent Swarm 和传统 Multi-Agent 到底有什么区别？  
  
核心在于通信拓扑和任务调度机制  
  
传统的 Orchestrator-Worker 架构也可以并行执行，但通常由主 Agent 分配任务，子 Agent 独立执行，最后向主 Agent 汇报，中途缺少横向通信  
  
Swarm 则引入了一套更接近分布式系统的协作机制：  
  
- Coordinator：拆分任务、划定职责、定义验收标准  
- Worker：独立 Context，可使用独立 Worktree 并行执行  
- Message Board：共享消息总线，支持异步通信、广播和 @ 唤醒  
- Verifier：独立检查代码、运行测试，发现问题后要求对应 Worker 返工  
  
以开发一个 API 功能为例：  
  
① Coordinator 分配研究、开发、文档任务  
② Researcher 发现接口约束，立即通知 Builder  
③ Builder 调整实现，同时通知 Docs 更新文档  
④ Verifier 运行测试，发现问题后唤醒 Builder 修复  
⑤ 验证通过后汇总交付  
  
整个过程没有固定的全局执行顺序，局部任务依赖和消息事件共同决定后续调度，空闲 Agent 可以休眠，不消耗 Token  
  
尤其值得区分的是，共享消息板不等于共享 Context，每个 Agent 仍然维护独立的上下文，按需获取其他 Agent 的发现，减少无关信息干扰  
  
代价也很明确，Phil Schmid 引用的分析显示，4 个 Agent 大约能实现 2 倍执行速度，但总 Token 消耗也达到约 2 倍  
  
目前 Google Antigravity 已经支持 /swarm，甚至可以为不同角色指定不同模型  
  
Swarm 真正的价值在于任务执行过程中出现新信息时，整个团队能够动态调整方向  
  
如果任务之间高度耦合，通信、同步和合并成本反而可能抵消并行收益  
  
#AI #AgentSwarm #MultiAgent #Gemini

![Image](<Kai%20(@kqyno7).assets/image-01.jpg>)
![Image](<Kai%20(@kqyno7).assets/image-02.jpg>)