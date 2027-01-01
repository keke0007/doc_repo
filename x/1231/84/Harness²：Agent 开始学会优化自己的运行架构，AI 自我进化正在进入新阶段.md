---
author: "royalun"
handle: "@YDeng55525"
source: "https://x.com/YDeng55525/status/2137216225487004103"
date: 2026-12-27T15:57:10.000Z
type: article
likes: 46
reposts: 9
replies: 4
bookmarks: 86
views: 5475
---
# Harness²：Agent 开始学会优化自己的运行架构，AI 自我进化正在进入新阶段

*By royalun (@YDeng55525)*

![Banner](<Harness²：Agent%20开始学会优化自己的运行架构，AI%20自我进化正在进入新阶段.assets/image-01.jpg>)

过去，我们研究 AI Agent，关注的主要是模型能力、Prompt Engineering、RAG、工具调用和工作流编排。

但一个新的问题正在出现：

如果 Agent 不仅能够执行任务，还能够根据执行结果，持续优化自己的运行架构，会发生什么？

Google Research 开源项目 Harness²，正在探索这个方向。

一、重新理解 Agent：模型不是全部

一个完整的 Agent，不只是一个大模型。

它还包括一整套运行环境，也就是 Harness：

• System Prompt：系统提示词

• Guardrails：安全规则

• Memory：记忆系统

• Tool Guidance：工具调用策略

• Subagents：子智能体

• Skills：技能系统

• Scripts：执行脚本

• Plugins：插件系统

这些组件共同决定了 Agent 如何理解任务、调用工具、组织执行和处理异常。

Harness² 的核心思想是：

模型参数保持不变，通过持续优化模型外围的运行框架，让 Agent 获得更强的任务执行能力。

二、核心机制：双层递归优化

Harness² 设计了两个相互关联的优化循环。

1. 任务级递归（Task-level Recursion）

当 Agent 执行任务时，不再只是简单重试，而是通过三个步骤优化当前任务的 Harness。

Propose：提出修改方案。

分析执行表现，寻找 Prompt、工具策略、记忆和其他组件中的问题。

Probe：验证修改效果。

将不同版本的 Harness 放到相同任务中执行，通过行为差异判断优化是否有效。

Compose：组合有效修改。

根据实际执行证据，保留有效的改进，形成新的 Harness。

最终形成：

任务执行 → 问题分析 → 提出修改 → 对照验证 → 组合优化 → 再次执行。

2. 经验级递归（Harnessing-level Recursion）

第一层解决当前任务的问题，第二层解决未来任务的问题。

系统会将经过验证的 Harness 修改和有效经验进行沉淀，更新持续改进框架。

当 Agent 遇到新的任务时，可以利用之前积累的经验，指导下一轮优化。

形成：

单次任务优化 → 经验提取 → 持久化沉淀 → 新任务复用 → 持续优化。

这意味着 Agent 不仅能改善当前任务的执行方式，还能逐渐积累跨任务的优化经验。

三、实验结果：不修改模型，也能提升 Agent 能力

论文在三个专业基准测试中进行了验证：

• WorkBuddy-Bench：最高提升 11.5 分

• JobBench：最高提升 4.5 分

• LAB：部分通过率最高提升 11.8 个百分点

研究还发现，增加任务级递归优化预算，可以进一步提升执行效果。

值得注意的是，这些实验是在保持模型权重不变的条件下完成的。

这说明：

Agent 的能力提升，不一定完全依赖更大的模型、更长的上下文或更多的训练数据。

优化模型外围的执行系统，同样可能产生显著收益。

四、企业级 Agent 架构可以如何演进？

我认为，Harness² 最值得关注的并不只是它的优化算法，而是它带来的架构设计思路。

未来的企业级 Agent 平台，可以在传统执行架构上增加一个持续改进层：

业务任务

↓

Agent 执行引擎

↓

模型调用 / 工具调用 / 多 Agent 协作

↓

执行过程采集与评估

↓

失败归因与行为分析

↓

Harness 优化器

↓

Prompt / Memory / Skills / Tool Policy 优化

↓

沙箱验证与效果评估

↓

版本管理 / 灰度发布 / 自动回滚

↓

新一轮 Agent 执行

这样，Agent 平台就不再只是一个任务执行系统，而是一个能够持续发现问题、验证改进、沉淀经验的系统。

当然，真正落地还必须解决几个关键问题：

1. 如何防止错误经验被持续积累？
2. 如何确保 Agent 无法绕过企业安全规则？
3. 如何证明每一次优化确实有效？
4. 如何控制递归优化产生的 Token 和 API 成本？
5. 如何实现版本管理、审批、灰度发布和快速回滚？

自我优化不能等同于无限制地修改自身，企业级应用必须建立可验证、可审计、可回滚的治理机制。

五、我的思考：Agent 的下一阶段是什么？

我认为，AI Agent 正在经历一个重要的技术方向转变：

从 Prompt Engineering 到 Context Engineering。

从 Workflow Automation 到 Agent Autonomy。

从单次任务执行到持续经验积累。

从人工维护 Agent 到自动化优化 Agent Harness。

过去，我们主要研究如何让 Agent 更好地完成任务。

未来，我们还需要研究如何让 Agent 不断优化完成任务的方式。

这可能是企业级 AI Agent 从工具型应用走向持续进化型系统的重要一步。

![Image](<Harness²：Agent%20开始学会优化自己的运行架构，AI%20自我进化正在进入新阶段.assets/image-02.jpg>)

技术资料：

论文：Harness²: Recursive Agent Harnessing for an Open World

arXiv：2610.14224

GitHub：google-research/harness2