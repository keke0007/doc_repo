---
author: "Liz"
handle: "@Liz_LizLi"
source: "https://x.com/Liz_LizLi/status/2128895069113749518"
date: 2026-12-04T16:51:52.000Z
type: thread
likes: 13
reposts: 4
replies: 2
bookmarks: 17
views: 1131
---
# Liz (@Liz_LizLi)

多智能体编排（Orchestration Pattern）有四种主流架构，核心区别就一个——控制流归谁。  
  
① 独立式（Independent）  
  
最简单的多 Agent 方式：同一个任务交给多个 Agent 并行处理，彼此不能通信，最后汇总选择。2023 年流行的"角色化多 Agent"就属于这类——比如一个产品经理 Agent、一个工程师 Agent，各自从自己视角评审同一份文档。  
  
优点：天然并行，各视角独立不互相污染。  
代价：Agent 之间无法交流，拿不到"不同视角互相启发"的好处。  
  
② 中心化（Orchestrator）  
  
一个编排器 Agent 负责拆分任务、分发给专门的 Worker Agent、最后汇总结果。和单 Agent 系统里的 orchestrator-workers 有交集，但关键区别在于：多 Agent 系统里，编排器给的是高层目标（比如"优化编译器让它更快"），Worker 自己判断怎么实现，而不是被逐条指挥。  
  
优点：可控性强，结构清晰，当下生产环境的主流选择。  
代价：编排器容易成为 Token 消耗和性能的瓶颈。  
  
③ 去中心化（Decentralized）  
  
没有中心编排器，各 Agent 独立工作，彼此可以直接通信交换信息。在需要跨文档综合信息的任务上表现突出——Google 论文的实验显示，去中心化架构在金融分析任务上优于单智能体系统。  
  
优点：没有单点瓶颈，适合需要多视角综合的任务。  
代价：协调成本更高，Agent 数量多了之后通信开销上升。  
  
④ 混合式（Hybrid）  
  
既有总控编排器，又允许 Worker 之间直接交换信息。融合了前几种方法，把全局监督与局部灵活性结合起来，真实系统可能会采用类似架构。  
  
优点：兼顾可控性和灵活性。  
代价：通信开销最高，运行成本也最高，性能上可能只是与其他系统持平。  
  
架构选择高度依赖任务。  
  
Google 论文的实验给出了很直观的对比：金融分析这类可并行分解的任务，去中心化架构表现好；但 PlanCraft 这类需要规划与代码执行的任务，多智能体方案表现失控，单个 Agent 反而能保持连贯得多的上下文。  
  
成本排序也很清晰：单智能体最便宜 → 中心化编排 → 去中心化/混合式最贵。但最贵的不一定最好——混合式在性能上可能只是持平，成本却最高。  
  
实操建议：先建可靠的 Single-Agent baseline，再用 Eval 比较任务质量、Token 成本和延迟，判断增加 Agent 是否值得。多 Agent 是用算力换性能，任务足够值钱才划算。

![🎥 Video](<Liz%20(@Liz_LizLi).assets/image-01.jpg>)

---

> ![Link card preview](<Liz%20(@Liz_LizLi).assets/image-02.jpg>)
> 
> 🔗 **Multi-Agent Systems: When More Agents Help or Hurt | Stanford CS329Z...**
> 
> Browse Stanford's online courses in Agentic AI: https://stanford.io...
> 
> _From youtube.com_