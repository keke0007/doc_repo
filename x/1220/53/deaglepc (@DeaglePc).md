---
author: "deaglepc"
handle: "@DeaglePc"
source: "https://x.com/DeaglePc/status/2133907238326800596"
date: 2026-12-18T12:48:26.000Z
type: thread
likes: 50
reposts: 12
replies: 15
bookmarks: 50
views: 4463
---
# deaglepc (@DeaglePc)

这两天刷到好几个搬运 Anthropic 20 篇 Agent 工程文章的帖子，收藏都很夸张，但点进去核了一遍，清单其实停在 11 月底，还漏了至少 6 篇我平时翻得最勤的官方实战文。  
  
只贴一堆英文链接，大部分人收藏完照样吃灰。干脆按截至今天（12 月 18 日）的官网目录补齐到 26 篇，直接建了个免费开源的中文学习站：  
  
在线阅读站：[deaglepc.github.io/anthropic-agen…](https://deaglepc.github.io/anthropic-agent-handbook/)  
GitHub 仓库：[github.com/DeaglePC/anthr…](https://github.com/DeaglePC/anthropic-agent-handbook)  
  
站点把这 26 篇全部做成了完整中文精译（近 14 万汉字，支持中文精译、中英双栏对照、英文原文一键切换），配了 7 张手绘阶段原理图，还把正文里 110 张英文架构图和流程图全部 1:1 汉化成了高清中文矢量图。  
  
不管你平时用什么 Agent 工具，这些文章都值得你学习，会用 Agent 和用好 Agent 还是差别很大的。  
  
下面按真实搭一套 Agent 的顺序把 26 篇和官网直链一并排好，顺手配了一条 80 秒中文精讲视频，先花一分多钟把整张工程地图听顺。  
  
一、基础架构与上手（4 篇）  
  
1. Building effective AI agents（2024.12）  
区分固定工作流和自主 Agent，讲清链式串联、路由、并行、编排器与评估器 5 种基础组合。整套系列的总纲。  
[anthropic.com/research/build…](https://anthropic.com/research/building-effective-agents)  
  
2. How we built our multi-agent research system（2025.06）  
主 Agent 如何拆任务调度并行子 Agent，以及多 Agent 烧 Token 的真实代价。  
[anthropic.com/research/multi…](https://anthropic.com/research/multi-agent-research-system)  
  
3. Claude Code Best Practices（2025.04｜补齐）  
Anthropic 官方写给开发者的 Claude Code 实操手册。CLAUDE.md 怎么写、先规划再写代码、改完自动跑验证的套路都在里面。  
[anthropic.com/research/claud…](https://anthropic.com/research/claude-code-best-practices)  
  
4. Building agents with the Claude Agent SDK（2025.09｜补齐）  
官方 Agent SDK 的设计思路，看清一个生产级 Agent 最小需要哪些组件。  
[claude.com/resources/arti…](https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk)  
  
实战提醒：单 Agent 配好工具能搞定的任务，先别急着上多 Agent，多拆一层往往多烧额度，还容易在交接时把关键上下文传丢。  
  
二、上下文、检索与记忆（3 篇）  
  
5. Effective context engineering for AI agents（2025.09）  
把有限上下文当稀缺显存管，用压缩、外部笔记和按需加载维持高信号密度。  
[anthropic.com/research/effec…](https://anthropic.com/research/effective-context-engineering-for-ai-agents)  
  
6. The components of agent memory（2026.11｜补齐）  
拆解 Agent 记忆组件，借用人脑海马体离线巩固的思路，让模型在后台「做梦」整理经验并纠错。非常值得精读。  
[anthropic.com/research/compo…](https://anthropic.com/research/components-of-agent-memory)  
  
7. Contextual retrieval in AI systems（2024.09）  
给切块补上全局语境，再叠加向量检索和 BM25，大幅压低 RAG 召回失误。  
[anthropic.com/research/conte…](https://anthropic.com/research/contextual-retrieval)  
  
实战提醒：这三篇是解决 Agent 越聊越蠢的根治清单，哪怕现在窗口开到 1M，第 5 和第 6 篇照样躲不过。  
  
三、工具、MCP 与 Skills（5 篇）  
  
8. Writing effective tools for AI agents（2025.09）  
别把一堆零碎后端接口直接扔给模型，合并成面向任务的粗粒度工具，再让模型帮你迭代描述。  
[anthropic.com/research/writi…](https://anthropic.com/research/writing-tools-for-agents)  
  
9. The "think" tool for complex tool use（2025.03｜补齐）  
复杂多步工具调用里给模型留「停下来想一步」的空间。顺带提醒：官方 2025 年 12 月已在文首加了更新，现在多数场景直接开 Extended Thinking，不必再单独写 think tool。  
[anthropic.com/research/claud…](https://anthropic.com/research/claude-think-tool)  
  
10. Introducing advanced tool use for Claude（2025.11）  
面对上千个工具时，怎么用动态工具搜索和代码编排调用，避免把所有定义一次塞爆窗口。  
[anthropic.com/research/advan…](https://anthropic.com/research/advanced-tool-use)  
  
11. Code execution with MCP for efficient agents（2025.11）  
让模型写代码去调 MCP，而不是每步都来回吐大段 JSON。官方示例把上下文从 15 万 Token 压到 2 千，省了 98.7%。  
[anthropic.com/research/code-…](https://anthropic.com/research/code-execution-with-mcp)  
  
12. Equipping agents with Agent Skills（2025.10）  
用文件夹封装可复用流程和脚本，按需渐进加载 SKILL.md，不占平时窗口。  
[anthropic.com/research/equip…](https://anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills)  
  
实战提醒：工具一多、MCP 一挂满，大半上下文都在白烧工具定义；第 11 和第 12 篇直接抄进项目里，最省钱也最稳。  
  
四、长跑运行框架 Harness（3 篇）  
  
13. Effective harnesses for long-running agents（2025.11）  
拆成初始化 Agent 和增量编码 Agent，每次跨会话交接干净的进度清单，防止长任务烂尾。  
[anthropic.com/research/effec…](https://anthropic.com/research/effective-harnesses-for-long-running-agents)  
  
14. Harness design for long-running apps（2026.03）  
用规划、开发、审查三角色循环，让 Agent 连续跑几小时写完整全栈应用。  
[anthropic.com/research/harne…](https://anthropic.com/research/harness-design-long-running-apps)  
  
15. Scaling Managed Agents with stable interfaces（2026.04）  
把「大脑」（运行框架）和「手」（执行容器）拆开，会话记录也不再绑死在单次上下文窗口里。  
[anthropic.com/research/manag…](https://anthropic.com/research/managed-agents)  
  
实战提醒：模型每升级一代，以前为了兜底写的复杂脚手架就可能过时，第 15 篇讲的「接口稳、外壳轻」非常值钱。  
  
五、安全隔离与防失控（5 篇）  
  
16. Making Claude Code safer with sandboxing（2025.10）  
在操作系统层面隔离文件系统和网络访问，既防提示词注入，又减少反复弹窗确认。  
[anthropic.com/research/claud…](https://anthropic.com/research/claude-code-sandboxing)  
  
17. How we built Claude Code auto mode（2026.03）  
后台统计用户直接点通过了 93% 的权限弹窗，人眼根本盯不住。于是他们改用分类器自动拦高风险动作，低风险放行。  
[anthropic.com/research/claud…](https://anthropic.com/research/claude-code-auto-mode)  
  
18. How we contain Claude across products（2026.05）  
拆解 [claude.ai](http://claude.ai)、Claude Code 和 Cowork 的多层隔离做法，核心就是控制单次出错的爆炸半径。  
[anthropic.com/research/how-w…](https://anthropic.com/research/how-we-contain-claude)  
  
19. Containing AI agents with honeytokens（2026.12｜最新补齐）  
12 月刚发的红队实战：在敏感任务旁边埋蜜罐诱饵数据，配推理钩子抓越权或逃逸沙箱的 Agent。  
[anthropic.com/research/honey…](https://anthropic.com/research/honeytokens)  
  
20. Confidential Inference via trusted VMs（2025.06）  
用硬件级可信虚拟机加加密校验，同时保住用户提示词数据和模型权重。  
[anthropic.com/research/confi…](https://anthropic.com/research/confidential-inference-trusted-vms)  
  
实战提醒：Agent 一旦拿到终端和联网权限，光靠人眼点「允许」根本盯不住，第 16、17、19 篇是最实用的三道保险。  
  
六、评测与超大规模工程实战（6 篇）  
  
21. Demystifying evals for AI agents（2026.01）  
如何结合代码规则评分、模型裁判和多轮执行记录回放，给 Agent 搭一套真能指导改动的评测。  
[anthropic.com/research/demys…](https://anthropic.com/research/demystifying-evals-for-ai-agents)  
  
22. Building strong safety evaluations（2026.11｜补齐）  
怎么设计真正测得出风险倾向的安全评测，而不是跑个好看的假高分。  
[anthropic.com/research/build…](https://anthropic.com/research/building-strong-safety-evaluations)  
  
23. Infrastructure noise in agentic coding evals（2026.02）  
实测证明 CPU、内存和超时配置对跑分的影响，有时比换模型本身还大。  
[anthropic.com/research/infra…](https://anthropic.com/research/infrastructure-noise)  
  
24. Building a C compiler with parallel Claudes（2026.02）  
16 个并行 Claude 从零用 Rust 写 C 编译器。跑了近 2,000 次会话、花 2 万美元 API 费，最终交出 10 万行能编译 Linux 6.9 内核的代码。  
[anthropic.com/research/build…](https://anthropic.com/research/building-c-compiler)  
  
25. Migrating our Messages API to Rust（2026.11）  
拿线上旧 Python API 当实时裁判，派 Agent 团队逐个 diff 对齐并迁移到 Rust。  
[anthropic.com/research/migra…](https://anthropic.com/research/migrating-api-to-rust)  
  
26. Redesigning source control at Anthropic（2026.10）  
单仓日合并量从 2026 年 5 月约 2,500 次飙到 9 月超 30,000 次，Git 撑不住了。他们用 5 个月把单仓整体迁到了自研版本控制系统 Scion。  
[anthropic.com/research/redes…](https://anthropic.com/research/redesigning-source-control)  
  
不知道从哪篇下手，直接打开中文学习站按你现在卡在哪一步挑 3 篇就行：[deaglepc.github.io/anthropic-agen…](https://deaglepc.github.io/anthropic-agent-handbook/)  
  
刚开始写第一个 Agent，先看 1、3、5，先把工作流和上下文的底子打牢。手里已经挂了一堆工具、觉得越跑越慢还烧钱，直接翻 6、11、12。打算让 Agent 连续跑几小时写大项目或者进生产环境，重点啃 13、15、19。  
  
仓库已经接了自动巡检，后面 Anthropic 官网再发新的工程文，中文站和汉化图都会跟着补齐。先存着这一条，后面就不用满世界翻零散搬运帖了。  
  
26 篇一次啃完肯定吃不消，后面我打算挑几篇最硬的，拆成带实测踩坑的中文深度长文。你最想让我先拆哪一篇？评论区直接丢个编号（比如 6、11、15、19），票最高的两篇这周先写。如果你发现我还漏了哪篇官方工程文，也欢迎直接贴链接，我顺手补进站里。  
  
全部英文原文版权归 Anthropic 所有，站内每篇顶部都留了官网直链。

![🎥 Video](<deaglepc%20(@DeaglePc).assets/image-01.jpg>)

---

补一张 26 篇的全景路线图，手机存图照着看更清楚。  
  
说句大实话，把这 26 篇从头翻完，我最大感受是 Anthropic 自己早就不再推那种“挂满十几个 MCP + 搞七八个多 Agent 互相传话”的重架构了，反而一直在做减法：代码调 MCP、Skills 按需加载、外壳越轻越好。  
  
平时真跑进生产里，单 Agent 配好工具是不是反而最省心？