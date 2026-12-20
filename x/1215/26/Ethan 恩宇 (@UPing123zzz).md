---
author: "Ethan 恩宇"
handle: "@UPing123zzz"
source: "https://x.com/UPing123zzz/status/2132004527138336935"
date: 2026-12-12T13:45:46.000Z
type: thread
likes: 23
reposts: 3
replies: 2
bookmarks: 20
views: 1553
---
# Ethan 恩宇 (@UPing123zzz)

最近在研究 AI Agent 的架构设计，发现一个很有意思的现象：很多看起来非常复杂的 Agent 系统，拆解到最后，其实都是几种基本设计模式的排列组合。  
  
这张图总结了 AI Agent 的 28 种设计模式，并将它们归纳为 6 种组织方式：Chain、Route、Parallel、Loop、Hierarchy、Orchestrate。  
  
比起单独记住这 28 个技术名词，我更建议理解这 6 种模式背后的工程逻辑。  
  
01. Chain｜链式执行  
  
适合具有明确前后依赖关系的任务。  
  
比如 RAG Pipeline，从文档检索、上下文构建到答案生成；或者 Prompt Chaining，将一个复杂任务拆成多个连续的模型调用。  
  
前一个节点的输出成为后一个节点的输入。  
  
这种架构简单、容易调试，但如果前面的环节出现错误，错误也可能沿着整条链路不断传递。  
  
02. Route｜动态路由  
  
不同的任务，应该交给不同的模型、工具、Skills 或 Agent 处理。  
  
简单问题直接回答，知识密集型问题走 RAG，复杂任务进入 Agent 工作流，高风险操作进入人工审批。  
  
好的路由机制能够减少不必要的模型调用，在准确性、成本和响应速度之间取得平衡。  
  
03. Parallel｜并行执行  
  
当多个子任务不存在强依赖关系时，可以让它们同时执行。  
  
例如在 Codex 中，让多个子 Agent 分别研究代码库、分析架构和检查安全问题，最后由主 Agent 汇总。  
  
但并行并不是免费的。上下文重复、资源消耗、结果冲突以及代码修改冲突，都需要考虑。  
  
04. Loop｜循环与反馈  
  
这是 Agent 自主执行能力的重要组成部分。  
  
执行 → 观察 → 评估 → 修正 → 再执行。  
  
Self-Healing、Adversarial Review、Failure Journals 等模式，都是围绕反馈和纠错展开的。  
  
比如 Coding Agent 写完代码之后运行测试，发现错误，再修改代码，直到满足验收标准。  
  
不过，一定要设计明确的退出条件、最大迭代次数和预算限制。否则所谓的自主性，很可能只是昂贵的无限循环。  
  
05. Hierarchy｜层级协作  
  
也就是我们经常讨论的主 Agent 与子 Agent 架构。  
  
主 Agent 负责理解目标、拆解任务和分配工作，子 Agent 负责专业任务。  
  
这里真正困难的是职责划分、上下文隔离、权限传递和结果验收。  
  
如果主 Agent 连任务都没有拆清楚，那么增加再多子 Agent，也只会放大系统的混乱。  
  
06. Orchestrate｜系统级编排  
  
当一个系统同时存在多个 Agent、工具、数据源和工作流时，就需要统一管理任务状态、执行顺序、资源调度、异常恢复和可观测性。  
  
Plan-and-Execute、Progress Tracking、Observability Harness 都可以放在这一层理解。  
  
这也是 LangGraph、Harness Engineering 和 Multi-Agent Engineering 值得深入研究的地方。  
  
其实我现在使用 Codex 做项目时，也越来越关注这些问题。  
  
以前更多是给 AI 一段提示词，让它把整个项目做出来。但慢慢发现，如果自己不理解任务依赖、Agent 分工、上下文传递以及最终的验收机制，那么即使 AI 能够生成大量代码，自己对整个系统依然缺乏掌控力。  
  
Vibe Coding 可以帮我们省去大量手动编码的工作，甚至可以自动创建 AGENTS.md、子 Agent 配置和项目工程规范。  
  
但有些东西还是需要自己理解：  
  
什么时候应该并行？  
  
什么时候应该顺序执行？  
  
什么时候需要反馈循环？  
  
什么时候需要主从协作？  
  
什么时候一个简单的 Workflow 就已经足够？  
  
这 28 种设计模式并不是一份必须全部掌握的技术清单，而是一套可以根据实际问题灵活组合的工程工具箱。  
  
我越来越觉得，AI 工程师真正值得积累的能力，是对系统复杂性的理解和控制。  
  
创建十个 Agent 并不难，难的是知道为什么需要这十个 Agent，以及能不能用一个 Agent 就把问题解决。  
  
好的架构，不是拥有最多的技术组件，而是用尽可能低的复杂度，解决尽可能复杂的现实问题。

> **Jithin V Raj (@jithinvraj)**
> 
> 28 Design Patterns for AI Agents  
> (Only for Reference & Research)
> 
> ![Image](<Ethan%20恩宇%20(@UPing123zzz).assets/image-01.jpg>)

---

很多人做 RAG，基本上就是上传 PDF、文档切分、Embedding、接入向量数据库，再套一个聊天界面。  
  
Demo 跑通了，就觉得自己已经掌握了 RAG。  
  
但真正的 RAG Engineering，远比这复杂。  
  
一个相对完整的 RAG 系统，可以从三条核心链路来理解。  
  
第一条：Indexing Pipeline（知识索引链路）  
  
Data Ingestion → Document Parsing → Chunking → Embedding → Vector Store  
  
这条链路解决的是如何将外部知识转化为可以被系统有效检索的信息。  
  
其中，Chunking 并不是简单地按照固定字数切分文档，而是尽可能保留信息的语义完整性。  
  
Embedding 负责将文本转换为向量，向量数据库则负责存储和相似度检索。  
  
如果源数据质量差、文档解析存在错误、切分破坏了语义结构，那么后面的检索和生成也很难做好。  
  
第二条：Retrieval Pipeline（知识检索链路）  
  
User Query → Query Rewrite → Hybrid Search → Reranking → Context Assembly  
  
这是我认为整个 RAG 系统中最值得深入研究的部分。  
  
用户提出的问题，不一定是适合直接检索的查询。  
  
因此可以通过 Query Rewrite 优化查询表达，通过 Hybrid Search 结合关键词检索与向量检索，再通过 Reranker 对候选结果进行精细排序。  
  
最后进行去重、过滤、压缩和上下文组装，将最有价值的信息交给 LLM。  
  
这实际上已经涉及 Context Engineering。  
  
不是检索到的文档越多越好，而是模型能否在有限的上下文中获得真正支持答案的信息。  
  
第三条：Generation & Evaluation（生成与评测链路）  
  
Retrieved Context → LLM → Answer → Eval  
  
LLM 根据用户问题和检索结果生成答案，并尽可能提供可追溯的信源。  
  
Eval 则负责评估整个系统的表现：  
  
Recall：有没有检索到正确的信息？  
Relevance：检索结果与问题是否相关？  
Faithfulness：答案是否忠于检索到的证据？  
Correctness：最终答案是否正确？  
Latency & Cost：响应速度与执行成本是否合理？  
  
没有评测体系，你甚至无法判断问题究竟出在文档切分、Embedding、检索策略，还是模型生成环节。  
  
再往生产环境走，还需要考虑知识更新、权限隔离、增量索引、缓存机制、异常处理和可观测性。  
  
这也是为什么同样使用一个大模型和向量数据库，不同团队开发的 RAG 系统，最终效果可能存在非常大的差距。  
  
而 GraphRAG、Agentic RAG 等架构，也是在进一步解决复杂知识关联、多跳推理、动态检索和多轮决策的问题。  
  
但没有必要盲目追求更复杂的架构。先建立基础系统的评测基线，再根据实际失败案例进行针对性优化。  
  
RAG 的核心并不是让大模型读取更多知识，而是让大模型在正确的时间，获得正确的信息，并基于可靠的证据生成答案。  
  
真正的技术壁垒，藏在这条知识处理链路的每一个工程细节里。

> **Jithin V Raj (@jithinvraj)**
> 
> Building Blocks of a RAG System  
> (Only for Reference & Research)
> 
> ![Image](<Ethan%20恩宇%20(@UPing123zzz).assets/image-02.jpg>)