---
author: "Ethan 恩宇"
handle: "@UPing123zzz"
source: "https://x.com/UPing123zzz/status/2133131987791802562"
date: 2026-12-16T02:46:08.000Z
type: tweet
likes: 58
reposts: 9
replies: 5
bookmarks: 73
views: 3656
---
# Ethan 恩宇 (@UPing123zzz)

很多人做 AI Agent 的顺序其实是反的。  
  
上来就选最强的模型、写 System Prompt、接入 MCP、搭建 Multi-Agent，却很少认真考虑任务边界、异常处理和评测机制。  
  
这也是为什么很多 Agent 的 Demo 看起来非常惊艳，一到生产环境就出现各种问题。  
  
原文总结的八个架构模块非常值得研究：  
  
Scope：定义任务目标与能力边界  
System Prompt：约束模型的行为  
Model：平衡能力、成本与延迟  
Tools：连接外部数据与执行环境  
Memory：管理记忆与上下文  
Orchestration：编排任务与执行流程  
UI：实现人机交互与人工干预  
Eval：持续评估系统质量  
  
其中，我认为最容易被低估的是 Orchestration、Memory 和 Eval。  
  
任务编排决定哪些步骤应该确定性执行，哪些决策可以交给模型，以及如何处理状态、重试、异常和任务恢复。  
  
记忆管理不是无限地存储信息，而是让正确的信息在正确的时间进入上下文。缺乏筛选和更新机制的 Memory，反而可能导致 Context Rot（上下文腐化）。  
  
Eval 则决定了你究竟是在优化系统，还是仅仅在增加系统的复杂度。  
  
换了一个模型，调整了 Prompt，增加了一个子 Agent，如果没有评测数据，你甚至不知道系统究竟变好了还是变差了。  
  
这也是 Harness Engineering 值得深入研究的原因。  
  
大模型负责推理和决策，而 Harness 为其提供上下文、工具、权限、执行环境和反馈机制。  
  
同一个模型，放在不同的 Harness 中，可能表现出截然不同的能力。  
  
所以，做 Agent 不要一味追求自主性。  
  
能用 Workflow 解决的问题，没必要引入 Multi-Agent；能用确定性代码解决的问题，也没必要交给概率模型。  
  
真正的 Agent Engineering，是用相对确定的工程机制，管理模型的不确定性。  
  
Demo 考验的是模型能做到什么。  
  
生产环境考验的是模型做不到的时候，你的系统该怎么办。

> **Dr. Sanjeev Kuumar Sabharwal (@sanjeevSab17827)**
> 
> Stop "prompting" chatbots and calling them agents. 90% of teams build backwards, and fail in production.  
>   
> Let’s grade the architecture of modern AI Agents using this blueprint. 👇  
>   
> 1. The Blueprint vs. Reality  
> Most builders start at Step 3 (picking the LLM) and forget Step 1
> 
> ![Image](<Ethan%20恩宇%20(@UPing123zzz).assets/image-01.jpg>)