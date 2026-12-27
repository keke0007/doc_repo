---
author: "shane wei"
handle: "@szw666888"
source: "https://x.com/szw666888/status/2136729609903198558"
date: 2026-12-26T06:38:24.000Z
type: tweet
likes: 49
reposts: 11
replies: 4
bookmarks: 95
views: 5143
---
# shane wei (@szw666888)

🚨别被时间线带偏了。现在做 Agent，大家都在聊什么，和真上生产绕不开什么，早就是两张完全不同的清单了。  
  
🔥 现在最火的（大家都在卷的）：  
  
- Agentic 工作流  
- 工具调用与工具编排  
- MCP 与 A2A 协议  
- RAG、混合检索与重排（Reranking）  
- 上下文工程（Context Engineering）  
- 更长的上下文窗口  
- 持久化记忆（Persistent Memory）  
- Computer Use 与浏览器 Agent  
- 编程 Agent（Coding Agents）  
- 多模态 Agent  
- 推理模型（Reasoning Models）  
- 多 Agent 编排  
  
🧱 正在变成刚需的（真上生产绕不开的）：  
- 持久化执行与崩溃恢复（Durable Execution & Crash Recovery）  
- 跨运行周期的状态保存  
- 沙箱隔离执行（Sandboxed Execution）  
- 精细化权限控制与 Agent 身份体系  
- 幂等重试（失败重试绝不重复触发副作用）  
- 基于生产环境 Trace 构建的评测（Evals）  
- 全链路追踪与可观测性（Tracing & Observability）  
- 关键动作的人工审批门禁（Human Approval Gates）  
- 检索与多租户隔离  
- 模型与工具的版本管理  
- 成本与延迟预算控制  
- 回滚与恢复机制  
  
这两张清单里，模型本身都很重要。真正发生变化的，是你必须把越来越多的工程精力，投入到模型外围的那层 Harness（工程底座/护具）上。  
  
顺手整理几篇最值得精读的官方工程博文/指南，全是讲怎么把上面第二张清单落地的 👇  
  
1/ OpenAI：《A Practical Guide to Building Agents》  
OpenAI 官方出的 Agent 实战指南，直接拆解了单/多 Agent 编排、多层护栏（Guardrails）设计以及什么时候必须加人工介入（Human-in-the-loop）。  
🔗 [cdn.openai.com/business-guide…](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)  
  
2/ OpenAI：《Evals & Trace Grading》官方工程文档  
专门讲怎么把生产环境跑出来的真实 Trace 沉淀成自动化评测集，解决“改了一行 Prompt 不知道有没有改坏”的痛点。  
🔗 [platform.openai.com/docs/guides/ev…](https://platform.openai.com/docs/guides/evals)  
  
3/ Anthropic：《Building Effective Agents》  
Anthropic 工程博客的必读经典，把“固定工作流”和“自主 Agent”的边界划得极其清楚：能用确定性工程解决的，别硬上复杂 Agent。  
🔗 [anthropic.com/engineering/bu…](https://anthropic.com/engineering/building-effective-agents)  
  
4/ Anthropic：《Effective context engineering for AI agents》  
从工程视角讲透怎么管理长任务下的上下文退化、状态压缩、工具结果清理和外部记忆，直接对应“跨周期状态”和“防跑偏”的痛点。  
🔗 [anthropic.com/engineering/ef…](https://anthropic.com/engineering/effective-context-engineering-for-ai-agents)  
  
Demo 阶段拼的是模型上限，生产阶段拼的是 Harness 的下限。把第二张清单补齐，你的 Agent 才算真正能上线干活。🔥  
  
（收藏他，关注我 ，解锁 更多 主页干货）

> **Akshay Shinde (@ConsciousRide)**
> 
> what's hot rn:  
>   
> - agentic workflows  
> - tool calling and tool orchestration  
> - MCP and A2A  
> - RAG, hybrid search and reranking  
> - context engineering  
> - longer context windows  
> - persistent memory  
> - computer use and browser agents  
> - coding agents  
> - multimodal agents  
> - reasoning models  
> -