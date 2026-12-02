---
author: "Tao Wang"
handle: "@Tao100086"
source: "https://x.com/Tao100086/status/2127671985564160370"
date: 2026-12-01T07:51:46.000Z
type: tweet
likes: 375
reposts: 93
replies: 16
bookmarks: 561
views: 24014
---
# Tao Wang (@Tao100086)

整理了一下主流大模型厂商在“记忆”上的探索路线，可以分成两条路线：应用/工程层的上下文与持久化记忆（Anthropic、OpenAI、Google Cloud）以及模型底层/RL 原生记忆架构（Google DeepMind、DeepSeek、Meta、字节、阿里）。  
  
按公司整理了各家发布的论文和博客，内容和链接如下：  
  
一、 Anthropic（偏重工程实战：上下文工程 + 文件系统记忆 + 长周期 Harness）  
  
Anthropic 是目前把 Agent 记忆与上下文管理讲得最务实的厂商，核心观点是：上下文是稀缺注意力预算，避免“Context Rot（上下文腐烂）”。  
  
- Effective Context Engineering for AI Agents (工程博客)核心看点：系统提出上下文工程方法论，强调“最小高信号 Token 集合”，以及用外部笔记、渐进式加载与压缩替代盲目塞满上下文窗口。  
  
文章链接：[anthropic.com/engineering/ef…](https://anthropic.com/engineering/effective-context-engineering-for-ai-agents)  
  
- Managing Context on the Claude Developer Platform (产品与工程发布)核心看点：介绍 Claude 平台原生提供的 Memory Tool（基于文件系统的跨会话记忆工具） 和 Context Editing（自动清理历史冗余 Tool 调用结果），在多轮长任务中大幅降低 Token 消耗并提升成功率。  
文章链接：[anthropic.com/news/context-m…](https://anthropic.com/news/context-management)  
  
- Effective Harnesses for Long-Running Agents (工程博客)核心看点：专门解决跨多个上下文窗口的长时任务“失忆问题（换班问题）”。提出 Initializer Agent + Coding Agent 双角色架构，通过结构化任务清单、claude-progress.txt 进度日志和 Git 历史交接记忆。  
文章链接：[anthropic.com/engineering/ef…](https://anthropic.com/engineering/effective-harnesses-for-long-running-agents)  
  
- The Components of Agent Memory (研究文章)核心看点：系统拆解 Agent 记忆的组成模块与分层巩固机制（包括借鉴生物海马体在空闲/“睡眠”阶段整理和提炼长期记忆的思路）。  
文章链接：[anthropic.com/research/compo…](https://anthropic.com/research/components-of-agent-memory)  
  
二、 OpenAI（偏重生产级 SDK 模式：结构化状态注入 + 会话压缩）  
OpenAI 在工程侧主要通过 Agents SDK Cookbook 公开了可直接落地的长短期记忆参考架构，产品侧则持续迭代 ChatGPT 的自动记忆机制。  
  
- Context Engineering for Personalization (Agents SDK 官方实战指南)核心看点：完整示范基于状态对象（State-Based）的长期记忆模式——运行时将用户画像与偏好作为结构化状态注入，运行中通过工具记录 Session Notes，会话结束后异步做蒸馏（Distillation）、去重与冲突消解（Consolidation），并定义严格的上下文优先级层级。  
文章链接：[cookbook.openai.com/examples/agent…](https://cookbook.openai.com/examples/agents_sdk/context_personalization)  
  
- Short-Term Memory Management with Sessions (Agents SDK 官方实战指南)核心看点：聚焦短期工作记忆管理，详解如何利用 Session 机制做上下文裁剪（Trimming）与压缩（Compression），防止早期幻觉或过期计划引发的“上下文中毒（Context Poisoning）”。  
文章链接：[cookbook.openai.com/examples/agent…](https://cookbook.openai.com/examples/agents_sdk/session_memory)  
  
- Memory and New Controls for ChatGPT (产品机制说明)核心看点：介绍 ChatGPT 记忆系统的产品化演进（显式 Saved Memories + 跨历史对话参考与遗忘/控制边界），体现了消费级助手在“记住”与“可控隐私”之间的工程平衡。  
文章链接：[openai.com/index/memory-a…](https://openai.com/index/memory-and-new-controls-for-chatgpt/)  
  
三、 Google（双线并进：DeepMind 模型原生测试时记忆 + Google Cloud 托管记忆层）  
  
Google 是少数同时在下一代模型底层记忆架构和企业级 Agent 托管基础设施两条线上都发了重磅成果的厂商。  
  
- Titans: Learning to Memorize at Test Time & MIRAS (Google Research / DeepMind 论文与博客)核心看点：  
  
打破 Transformer 固定上下文注意力瓶颈，引入可在推理阶段（Test-Time）实时更新权重的神经长期记忆模块；用“惊奇度（Surprise）”指标决定哪些信息值得写入，并通过权重衰减模拟主动遗忘，将有效上下文扩展至 2M+ Token。MIRAS 则将其统一为通用的在线优化理论框架。  
  
Titans 论文链接：[arxiv.org/abs/2501.00663](https://arxiv.org/abs/2501.00663)  
MIRAS 论文链接：[arxiv.org/abs/2504.13173](https://arxiv.org/abs/2504.13173)  
官方解读博客：[research.google/blog/titans-mi…](https://research.google/blog/titans-miras-helping-ai-have-long-term-memory/)  
  
- Vertex AI Memory Bank & ADK Agent State/Memory (Google Cloud 工程实践)核心看点：  
  
Google Cloud 推出的企业级托管记忆层 Memory Bank，以及基于 Agent Development Kit (ADK) 划分 Session State（会话内状态）与 Long-Term Memory（跨会话自动抽取与检索）的工程实践。  
  
Memory Bank 介绍：[cloud.google.com/blog/products/…](https://cloud.google.com/blog/products/ai-machine-learning/vertex-ai-memory-bank-in-public-preview)  
ADK 状态与记忆指南：[cloud.google.com/blog/products/…](https://cloud.google.com/blog/products/ai-machine-learning/remember-this-agent-state-and-memory-with-adk)  
  
四、 DeepSeek & Meta（模型参数层突破：把“记忆”和“计算”解耦）  
  
这两家的核心论文都直指同一个底层痛点：传统 Transformer 用昂贵的稠密计算（FLOPs）去死记硬背静态事实太浪费了，应该把“记忆查找”和“推理计算”拆开。  
  
- DeepSeek — Conditional Memory via Scalable Lookup (Engram) (DeepSeek-AI & 北大, 2026)核心看点：  
  
提出与 MoE（条件计算）正交的新稀疏维度——条件记忆（Conditional Memory）。通过类哈希查表的 O(1)O(1)O(1) 神经记忆模块（Engram）卸载静态事实和局部模式，让模型把算力省下来做深度推理、数学和代码。  
  
论文链接：[arxiv.org/abs/2601.07372](https://arxiv.org/abs/2601.07372)  
  
- Meta FAIR — Memory Layers at Scale (Meta AI, 2024)核心看点：用稀疏激活的可训练 Key-Value 记忆层替代部分 FFN，在几乎不增加推理计算量（FLOPs）的情况下将记忆参数扩展到 128B 规模，在事实密集型任务上大幅超越同算力稠密模型与 MoE。  
  
论文链接：[arxiv.org/abs/2412.09764](https://arxiv.org/abs/2412.09764)  
  
五、 字节跳动 & 阿里巴巴（RL 驱动的 Agent 原生记忆管理）  
  
国内大厂近一年在用强化学习（RL）直接训练模型自己管理记忆的方向上非常有代表性：  
  
- 字节跳动 Seed — MemAgent: Reshaping Long-Context LLM with Multi-Conv RL-based Memory Agent (ByteDance Seed & 清华, 2025)核心看点：  
  
不改 Transformer 架构，而是把超长文本处理变成 Agent 工作流——分段阅读并通过端到端 RL 训练模型动态覆写定长记忆块，仅在 8K/32K 上下文训练的模型就能外推到 3.5M Token 的问答任务且性能几乎无损。  
  
论文链接：[arxiv.org/abs/2507.02259](https://arxiv.org/abs/2507.02259)  
  
- 阿里巴巴 — AgeMem: Learning Unified Long-Term and Short-Term Memory Management for LLM Agents (Alibaba Group, 2026)核心看点：  
  
把长期记忆（增/删/改/查）和短期上下文管理统一建模为 Agent 的原生工具动作，通过多阶段渐进式强化学习让模型自主决定何时记、何时忘、何时检索，而不是依赖人工写死的启发式规则。  
  
论文链接：[arxiv.org/abs/2601.01885](https://arxiv.org/abs/2601.01885)  
  
做 Agent 业务落地最快参考：看 Anthropic（文件/进度条/上下文清理）+ OpenAI Cookbook（结构化状态注入 + 异步蒸馏）+ Google Cloud ADK/Memory Bank（托管分层架构）。  
  
看未来 1–2 年模型自身如何解决记忆：看 Google Titans/MIRAS（推理期在线学习记忆）、DeepSeek Engram / Meta Memory Layers（参数级稀疏查表记忆）以及 字节 MemAgent / 阿里 AgeMem（用 RL 把记忆读写内化成模型本能）。

> ![Link card preview](<Tao%20Wang%20(@Tao100086).assets/image-01.jpg>)
> 
> 🔗 [**Effective context engineering for AI agents**](https://t.co/xq96juv9Wm)
> 
> _From anthropic.com_