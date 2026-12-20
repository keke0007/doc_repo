---
author: "libinyam"
handle: "@libinyaminAI"
source: "https://x.com/libinyaminAI/status/2134217879096541421"
date: 2026-12-19T09:22:48.000Z
type: article
likes: 25
reposts: 5
replies: 3
bookmarks: 23
views: 2050
---
# 什么是 swarm？如何让成千上万个智能体协作？

*By libinyam (@libinyaminAI)*

![Banner](<什么是%20swarm？如何让成千上万个智能体协作？.assets/image-01.jpg>)

做过小组作业的人大多有过这样的经历：同一个问题，有人主张这样做，有人主张那样做，讨论很久也难以统一，最后小组分成几派。十个人合作完成一份作业尚且困难，成千上万个 AI 智能体又是如何协同完成一项任务的？

这正是近来常被提到的 swarm（智能体集群）要解决的问题：多个智能体同时参与同一项任务，分别负责拆分任务、执行任务和检查结果。目前主流编程工具大多提供了类似功能，例如 Kimi Code 的 /swarm、Claude Code 的 agent teams 和 ultracode、Codex 的 subagents，以及 Cursor 的 /best-of-n。

从几家公司公开的实验记录看，同样称为 swarm，具体做法差别很大，适用的任务也不同，大致可分为三类。

## 分层协作：规划、执行与验收

这种方式与公司的组织结构类似：一个负责规划的智能体把总目标拆成子任务，多个执行智能体各自完成一部分，最后由专门的角色检查结果。

![Image](<什么是%20swarm？如何让成千上万个智能体协作？.assets/image-02.jpg>)

Cursor 在 1 月发表的博客中介绍了一次实验：数百个智能体连续运行近一周，从零开发一个浏览器，最终产出超过 100 万行代码、约 1000 个文件。这一方案并非一开始就采用分层结构，而是经过了两次调整。

最初，所有智能体地位平等，通过加锁的方式争抢任务。但锁经常得不到释放，20 个智能体的实际效率只相当于两三个。

去掉锁之后，由于缺少分工，智能体普遍倾向于选择简单、低风险的小改动，困难的部分无人承担。原文的说法是，没有一个智能体对难题负责。

最终，Cursor 将角色分为规划者、执行者和裁判三类，每一轮结束后由裁判决定是否继续。调整之后，大部分协调问题得到解决。

Anthropic 的研究功能采用的也是这一结构：主智能体拆分问题，派出多个子智能体并行检索，再汇总结果。按 Anthropic 公布的数据，这一系统在内部评测上比单个智能体高出 90.2%，但 token 消耗约为普通对话的 15 倍。

Kimi K2.5 的 Agent Swarm 由编排模型自行决定开启多少个子智能体，不预设角色，上限为 100 个。训练时通过奖励设计避免两种情况：一是任务可以并行却由单个智能体完成，二是开启大量子智能体却没有真正拆分任务。K2.6 将上限提高到 300 个子智能体、4000 步。

MiniMax 于 5 月发布的 Agent Team 单独设置了验收角色：Leader 负责拆分任务，Worker 负责执行，Verifier 负责检查。MiniMax 将 Worker 与 Verifier 设计为相互制衡的关系，类似公司中的研发与测试；验证未通过的任务会退回重做。

**适用的任务：** 目标明确、可以事先拆成若干相对独立的部分，并且有清楚验收标准的任务。典型例子是按规格开发软件，如 Cursor 的浏览器项目；以及需要同时检索多个方向再汇总的调研，如 Anthropic 的研究功能。  
**不适用的情况：** 子任务之间依赖很强、需要共享同一份上下文，或需要智能体之间实时配合的任务。Anthropic 在研究系统的文章中指出，这类任务目前并不适合多智能体。

## 共享任务表：自主认领

当智能体数量达到数百上千时，单个规划者难以兼顾。常见的做法是设置一个所有智能体都能读写的共享任务表，任务发布在上面，由空闲的智能体自行认领。

![Image](<什么是%20swarm？如何让成千上万个智能体协作？.assets/image-03.jpg>)

规模最大的例子来自 Anthropic 11 月在 [claude.dev](https://claude.dev) 上发表的实验：1 个领队智能体和 999 个助手智能体在 Lean 中重新完成了费马大定理的形式化。

这些智能体没有相互发消息的工具，仅通过一个共享的 SQL 数据库和 Git 协调。每个智能体在独立分支上工作，完成后提交合并请求。整个项目被拆分为 60 个待证命题，每个命题都必须通过 Lean 检查器的验证才算完成。运行到第 28.7 小时，最终定理证明完成。

其中难度最大的 Langlands–Tunnell 一步被拆分为 2418 个子任务，最深 10 层，领队先后调配了约 750 个助手参与。

这一案例中仍有领队，但领队只负责整体方向和人员调配，具体子任务由各智能体在任务表上自行认领。

12 月发表的 NatureSwarm 论文专门研究了是否需要中心协调者，实验规模最多达 1024 个智能体。结论是：团队规模小、通信可靠时，中心协调者足以胜任；当团队规模超出协调者的处理能力，或协调者响应迟缓、无法联系时，借鉴蚂蚁、蜜蜂等群体、由个体根据局部信息自主行动的方式效果更好。

**适用的任务：** 子任务数量多、粒度细、彼此基本独立，并且每一项都能单独验证是否完成的任务。费马形式化中，60 个命题和数千个子任务都以 Lean 检查器的结果作为完成标准，正好符合这一条件；为大量互相独立的引理补全证明也属于这一类。  
**不适用的情况：** 子任务难以单独判断是否完成，否则任务表上的进度无从核对；任务数量不多时也没有必要。NatureSwarm 的结果显示，团队规模小、通信可靠时，一个中心协调者已经足够。

## 多路并行：探索后择优

还有一类问题，事先并不知道答案的形态。这种情况下分工的作用有限，更有效的做法是同时尝试多条路径。

![Image](<什么是%20swarm？如何让成千上万个智能体协作？.assets/image-04.jpg>)

OpenAI 于 9 月公布的纳维–斯托克斯结果采用的就是这种方式。智能体被分为多个小组，各组处理问题的不同版本，部分小组尝试证明，部分小组尝试寻找反例。最终得出结果的小组约有 1 万个智能体同时运行。过程中，OpenAI 使用 Codex 汇总各组的有效发现，作为下一轮的输入。证明最终在 Lean 中完成了形式化验证。

Anthropic 于 12 月 17 日发布的 Claude Conjectures 采用先大量生成、再逐层筛选的思路。数千个 Claude 智能体在公开的生物数据中寻找线索，约两个月内积累了数万条候选。随后由其他智能体进行质疑、文献比对、复现分析和评分，表现较好的候选再交由科学家审查，最终保留数百条，整理成公开目录。Anthropic 同时提供最多 1 亿美元，资助实验室对这些猜想进行实验验证。

日常开发中也有规模较小的同类功能。Cursor 的 /best-of-n 让多个模型分别在隔离的工作区中完成同一任务，由用户从结果中选择。

**适用的任务：** 事先不知道哪条思路可行，但结果可以检验的开放问题。纳维–斯托克斯同时尝试证明与寻找反例，最终由 Lean 验证；Claude Conjectures 先生成大量候选，再经过多层审查和实验筛选。在编程中，几种实现方案难以取舍时，也可以各做一版再比较。  
**不适用的情况：** 缺少可靠的检验手段的任务。多路并行会成倍增加 token 消耗，如果无法判断哪个结果更好，多出来的结果只会加重筛选的负担。

## 大规模协作的共同做法

以上案例规模差别很大，但在搭建方式上有几个共同点。

一是角色分离。拆分任务、执行和验收最好由不同的智能体承担，避免自己检查自己时标准放松。

二是通过共享状态协调。多数系统不依赖智能体之间的对话，而是依靠所有成员都能看到的任务表、数据库、Git 分支和合并请求。费马的实验完全没有提供聊天工具；Claude Code 的 agent teams 虽然允许成员互发消息，任务仍然放在共享列表中认领。

三是运行环境隔离。Anthropic 的实验发现，单台机器运行约 100 个智能体时，内存、磁盘和 CPU 就会不足，因此改为每个智能体使用一台不联网的轻量虚拟机。在编程场景中，常见做法是为每个智能体分配独立的 git worktree，避免相互干扰。

## 如何选择

多数日常任务并不需要 swarm。修改一个功能或修复一个 bug，单个智能体通常已经足够。

Anthropic 在介绍研究系统的文章中指出，大多数编程任务中真正可以并行的部分比研究类任务少得多。Meta 和普林斯顿大学 12 月的一篇论文进一步表明：在相同算力下，调优良好的单个智能体至少和一组相互独立的智能体同样高效，多智能体带来的主要是时间上的节省，算力并没有因此减少。

此外，一些任务交给多智能体反而效果更差。Google Research 1 月的研究发现，在步骤前后依赖的规划任务上，所测试的每一种多智能体方案都比单个智能体低 39% 到 70%。

![Image](<什么是%20swarm？如何让成千上万个智能体协作？.assets/image-05.jpg>)

如果确实需要使用 swarm，可以按任务特征对照选择：

- **分层协作：** 目标明确、可以拆分、有验收标准，例如按规格开发软件、多方向调研。对应的工具有 Codex 的 subagents 和 Kimi Code 的 /swarm。
- **共享任务表：** 子任务多、粒度细、彼此独立，每项都能单独验证，例如大量引理的形式化。对应的工具有 Claude Code 的 agent teams。
- **多路并行：** 不确定哪条路可行，但结果可以检验，例如数学证明、科研猜想、多个设计方案的比较。对应的工具有 Cursor 的 /best-of-n。
- **难以判断是否需要拆分：** 交由模型决定。Claude Code 的 ultracode 和 Codex 的 Ultra 档会由模型自行决定是否拆分、拆分为几个。

步骤前后依赖、需要共享同一份上下文的任务，通常更适合交给单个智能体。

## 验收是关键

在上述案例中，各家投入最多的环节都是验收。

费马的实验中，每个命题都必须通过 Lean 检查器，无论参与的智能体有多少，错误的结果都不会被计入。纳维–斯托克斯同样依靠 Lean，OpenAI 表示形式化这一步又用了 17 个小时。Cursor 的系统在每一轮结束时由裁判决定是否继续。Claude Conjectures 经过多层筛选，最终仍需实验室通过实验确认。

Google 的研究也给出了缺少把关时的数据：各自独立、没有中心协调的多智能体系统会将错误放大至 17.2 倍；有中心协调者时，这一数字降至 4.4 倍。

Lauren Tan（[@poteto](https://x.com/@poteto)）在 X 上也发表过多篇相关文章。据第三方整理，她将运行智能体比作一条生产线，瓶颈在于验证：并行的智能体越多，需要审查和舍弃的结果也越多。她所在团队的协调同样不依赖智能体之间互发消息，而是依靠共同遵守的约束，包括代码架构、CI 检查、每个 PR 只做一件事，以及统一的验证标准。

因此，在使用 swarm 之前，应当先明确完成的标准：是否有测试，是否有可以自动运行的检查，最终由谁确认。如果这一点没有明确，并行的智能体越多，需要返工的内容也越多。

---

参考：

- Anthropic，Safely scaling multi-agent teams with Claude Fable 5.2：[claude.dev](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/)
- Cursor，Scaling long-running autonomous coding：[cursor.com/blog/scaling-agents](https://cursor.com/blog/scaling-agents)
- OpenAI，纳维–斯托克斯：[openai.com](https://openai.com/index/navier-stokes-solution/)
- Anthropic，How we built our multi-agent research system：[anthropic.com](https://www.anthropic.com/engineering/multi-agent-research-system)
- Anthropic，Introducing Claude Conjectures：[anthropic.com/conjectures](https://www.anthropic.com/conjectures)
- Kimi K2.5 Agent Swarm：[kimi.com](https://www.kimi.com/blog/kimi-k2-5)
- Kimi K2.6：[kimi.com](https://www.kimi.com/blog/kimi-k2-6)
- MiniMax Agent Team：[minimax.io](https://www.minimax.io/blog/minimax-agent-team-long-running-1779893953)
- Meta 等，On the science of autonomous research and discovery I：[arXiv 2612.15488](https://arxiv.org/pdf/2612.15488)
- Google Research，Towards a science of scaling agent systems：[research.google](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/)
- NatureSwarm 论文：[arXiv 2612.06455](https://arxiv.org/html/2612.06455v1)
- poteto 文章的第三方整理：[poteto.fyi](https://poteto.fyi/en/articles/)
- Claude Code ultracode 文档：[code.claude.com](https://code.claude.com/docs/en/workflows#let-claude-decide-with-ultracode)
- Codex subagents 文档：[learn.chatgpt.com](https://learn.chatgpt.com/docs/agent-configuration/subagents)
- Cursor 3.0 更新说明：[cursor.com/changelog/3-0](https://cursor.com/changelog/3-0)
- Kimi Code /swarm 报道：[alphasignal](https://alphasignal.ai/news/moonshot-ai-s-kimi-code-ships-a-swarm-command-to-parallelize-coding-tasks)
- Claude Code agent teams 介绍：[Addy Osmani](https://addyosmani.com/blog/claude-code-agent-teams/)