---
author: "Jerry Fang"
handle: "@Jerry_fsy"
source: "https://x.com/Jerry_fsy/status/2130302511471075672"
date: 2026-12-08T14:04:32.000Z
type: tweet
likes: 730
reposts: 169
replies: 38
bookmarks: 1179
views: 41845
---
# Jerry Fang (@Jerry_fsy)

如果说在Agent领域只看一家的技术博客，那我首推A社的，它家的技术博客整体来说质量很高，是我们学习Agent这块的首选。  
  
因为我是做AI Agent + Agent Infra的，所以我分别从这两个领域推荐我认为最值得读的5篇A社技术博客，并说明读完后你能学到什么：  
  
一、AI Agent 工程师必看 5 篇  
1.《Building effective AI agents》  
原文链接：[anthropic.com/engineering/bu…](https://anthropic.com/engineering/building-effective-agents)  
  
读完能学到： 从第一性原理的角度带我们区分Workflow和Agent之间的差异，也是从这个角度告诉我们在实际的使用场景中，不要过度设计，能选简单的方式就选简单的方式。并且介绍了5种常用的Workflow范式，指出每一种范式的适用场景。  
  
2.《Effective context engineering for AI agents》  
原文链接：[anthropic.com/engineering/ef…](https://anthropic.com/engineering/effective-context-engineering-for-ai-agents)  
  
读完能学到：可以说是“Context Engineering上下文工程”的开篇之作，系统性讲解了为什么随着Agent的发展，喂给Agent的上下文质量愈发重要。  
文章系统地拆解了上下文腐化（Context Rot）和注意力预算受限的根因，并给出 Just-in-Time 按需检索、上下文压缩（Compaction）、结构化笔记以及子 Agent 上下文隔离等可直接落地的工程策略。  
  
3.《Writing effective tools for AI agents》  
原文链接：  
[anthropic.com/engineering/wr…](https://anthropic.com/engineering/writing-tools-for-agents)  
  
读完能学到： 没有Tool，只能称为“高级版”Chatbot，它是一个开环系统，和外界没有太多的交互，只知道一味的输出。  
有了Tool以后，系统和外部世界形成更紧密的交互。同时，工具的设计质量直接决定了Agent的运行成功率和Token成本等性能指标。  
这篇文章站在模型而非人类开发者的视角，讲透了如何精简与合并工具、设计高信噪比的返回值与报错信息。  
  
4.《How we built our multi-agent research system》  
原文链接：  
[anthropic.com/engineering/mu…](https://anthropic.com/engineering/multi-agent-research-system)  
  
读完能学到： 是一篇比较少见的高质量生产级多 Agent 系统的完整复盘 。其中详细拆解了 Orchestrator-Worker 这个架构在开放式复杂任务中的分工机制，说明了并行的子 Agent 是如何突破单窗口上下文瓶颈，以及多 Agent 带来的 Token 成本激增。这是一篇真实讲解生产环境中关于复杂任务完成度，完成效率和完成成本之间如何权衡的文章。  
  
5.《The components of agent memory》  
原文链接：[anthropic.com/engineering/co…](https://anthropic.com/engineering/components-of-agent-memory)  
  
读完能学到：随着我们对Agent的持久化要求越来越高，运行中的长期记忆问题逐渐成为大家关注的焦点。  
关于这个问题，A社提出对应的解决方法： 文中系统定义了跨会话的 Agent 长期记忆（明确区分于权重微调和会话内压缩）。文中将记忆拆解为 Transcripts、Notes、Representations、Injected Context 四层，并用 CL-Bench 和 Pokémon 实验证明“选择性记忆远胜全量记录”，同时提出离线 “Dreaming” 机制来周期性整合经验、纠正错误与清理陈旧记忆。  
  
二、Agent Infra 工程师必看 5 篇  
1.《Scaling Managed Agents: Decoupling the brain from the hands》  
原文链接：  
[anthropic.com/engineering/ma…](https://anthropic.com/engineering/managed-agents)  
  
读完能学到：文章提出 Agent 运行时平台的核心架构范式，其中，提出“将大脑（模型推理与编排）与双手（执行环境）做解耦”，并说明“Session 不等于 Context Window”等关键基础设施原则。作为Agent Infra工程师，这篇是我们设计可扩展、高可靠托管型 Agent 运行时的必读文章之一。  
  
2.《How we contain Claude across products》  
原文链接：  
[anthropic.com/engineering/ho…](https://anthropic.com/engineering/how-we-contain-claude-across-products)  
  
读完能学到：这是一篇关于生产级 Agent如何做好安全隔离与沙箱选型的教科书级的总结。  
里面直接提到了“更强模型反而更擅长绕过隐式限制”以及 Prompt Injection 等风险，并且系统地对比了临时容器、OS 级的沙箱（Seatbelt / bubblewrap）与完整 VM 各自适用的场景。  
在文章中提出“环境硬隔离 + 模型分类器 + 网络出站白名单（Egress Control）”的三层纵深防御架构 。是我们设计Agent Infra架构的重要参考之一。  
  
3.《Effective harnesses for long-running agents》  
原文链接：  
[anthropic.com/engineering/ef…](https://anthropic.com/engineering/effective-harnesses-for-long-running-agents)  
  
读完能学到： 这篇文章详细讲解了跨多轮、跨上下文窗口的长时运行 Agent Harness 工程 。从搭建确定性初始环境，到利用结构化Json 特性清单与 claude-progress.txt 配合 Git 提交记录来实现跨会话状态的交接与回滚。  
它尝试解决 Agent 过早宣告完成，以及若代码仓库被破坏应该如何复原的问题。  
  
4.《Code execution with MCP: Building more efficient agents》  
原文链接：  
[anthropic.com/engineering/co…](https://anthropic.com/engineering/code-execution-with-mcp)  
  
读完能学到： Agent Infra的工作之一就是控制成本，其中最明显的就是控制Token的使用，也叫FinOps。  
这篇文章即展现了如何用沙箱内代码执行按需调用 MCP 工具，替代将海量 Tool Schema 和庞大中间结果全量灌入上下文的传统模式，在工程实践中可大幅削减 Token 消耗。  
  
5.《Demystifying evals for AI agents》  
原文链接：  
[anthropic.com/engineering/de…](https://anthropic.com/engineering/demystifying-evals-for-ai-agents)  
  
读完能学到： Agent 平台化的前提是可复现、自动化的评测基础设施 。文章系统拆解了面向非确定性 Agent 的 Eval 体系建设方法，覆盖任务建模、Grader 设计以及“什么才算真正跑通”的判定标准，帮助 Infra 工程师把 Eval 从一次性实验变成可持续运行的回归测试基建 。

> ![Link card preview](<Jerry%20Fang%20(@Jerry_fsy).assets/image-01.jpg>)
> 
> 🔗 [**Building effective AI agents**](https://t.co/Ylwd98zX8g)
> 
> _From anthropic.com_