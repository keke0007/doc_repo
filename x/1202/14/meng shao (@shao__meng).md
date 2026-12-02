---
author: "meng shao"
handle: "@shao__meng"
source: "https://x.com/shao__meng/status/2127955026308178239"
date: 2026-12-01T15:27:16.000Z
type: tweet
likes: 26
reposts: 3
replies: 8
bookmarks: 31
views: 1582
---
# meng shao (@shao__meng)

Skills 不是提示词：Langfuse 团队 Lotte Verheyden 说明评估 Agent Skill 要先测路由，再看质量有没有提升  
  
Langfuse 团队 @lotte_verheyden 认为，Skills 不是提示词：它们采用渐进式披露，也可以拆成多个文件。她的文章「How to evaluate an agent skill」，说明这种差别对评估意味着什么，文章地址：  
[langfuse.com/blog/2026-12-0…](https://langfuse.com/blog/2026-12-01-how-to-evaluate-an-agent-skill)  
  
# 为何不能按提示词来评估  
  
评估 Agent Skills 与评估提示词有两点根本不同。  
  
1. 渐进式披露。 提示词会立刻、完整地进入 Agent 的上下文。Skill 则不同：一开始往往只有 frontmatter，Agent 认为有用时，才会加载 SKILL.md 以及其他文件。因此，不能默认它已经读过全部内容，再据此打分。  
  
2. Agent 的行为往往更复杂。 把内容放进 Skill，通常是因为它已经不适合写成一条始终占满上下文的长提示。评估 Skill，也就意味着要评估更复杂的多步行为。  
  
# 先把路由和质量拆开  
  
写评估器之前，要先分开两个常被搅在一起的问题：Agent 独自工作时会不会选对 Skill；以及真正用上之后，事情有没有做得更好。每次改 Skill，都要测这两项。Skill routing 应让全部 Skills 都可用，检查有没有选对、会不会互相干扰。Skill quality（提升幅度）则应强制使用该 Skill，再与「不用 Skill」或上一版对比。  
  
# 路由评估：看它有没有加载对的文件  
  
让 Agent 自己决定时，会不会把该加载的文件载入上下文？做法是建一个数据集，每条样本把提示和环境，与应当加载的文件（作为 expected_output）配对。把 Skills 关联到 traces 后，加载行为会被记录下来，再用基于代码的评估器核对。这项评估有两层。  
  
1. Skill 级的触发与共存。 先看 frontmatter 是否足够清楚：该用时会加载，不该用时会放过。Skill 库变大后，每条新 Skill 都会争夺注意力。文章用图说明：Agent 原本把某条提示分给 Skill C，加入新的 Skill I 后，这条提示被悄悄引走了。  
  
2. Skill 内部的路由。 较大的 Skill 会拆成多个文件，靠渐进式披露控制上下文体积。以 Langfuse 自己的 Skill 为例，SKILL.md 里放核心规则和路由索引，具体工作流放到 references/，这些子文件是否被加载，需要逐个测试。他们的测试集里有两条示例：一条要保证新版本上线后现有配置不坏，期望加载 v4-project-migration.md；另一条要梳理近期 traces 里的主要失败，期望加载 error-analysis.md。  
  
# 质量评估：强制使用，再和基线比  
  
要单独看 Skill 本身好不好，应强制使用它，再与基线对比。常见两类指标：结果与轨迹（质量），以及轨迹效率。  
  
1. 任务结果与轨迹。 具体指标应来自阅读 traces，例如能否编译、测试是否通过、有没有附带写入、是否沿用推荐工具、步骤顺序是否正确。建议按约束逐项打分，不要合成一个总分。按用户风险选择 pass@k 或 pass^k：可以多次尝试的流程，用 pass@k（k 次中至少成功一次）；生产迁移或合规审查，用 pass^k（每次试验都要成功）。  
  
2. 轨迹效率与成本。 质量评估仍可能掩盖严重摩擦，因为强模型常常能从写坏的说明里自己缓过来。因此还要看工具错误率、绕路率，以及只统计通过运行的 token 费用、轮次和墙钟时间——失败的运行往往显得很便宜，因为 Agent 早就放弃了。他们在迭代自己的 CLI Skill 时，靠追踪命令行错误率，发现了 25% 的虚构 flag 比例，以及一个「No server URL found」重试循环，影响到 90% 的运行；两处都用对 SKILL.md 的两行修改修好了。  
  
# 先观察，再加指标，避免被分数带着跑  
  
这些评估叠在一起，很容易做过头，甚至对着有缺陷的指标做优化。首先要在 traces 里记录：当时有哪些 Skills 可用、何时载入上下文、具体加载了哪些文件。文章建议按这个顺序进行：  
  
1. 先读 traces，看清 Agent 实际怎么做，以及你希望它怎么做。  
  
2. 先加上路由评估。Skill 若从未被加载，后面的分数多半是噪声。  
  
3. 再叠上结果与轨迹评估，并让它们主要来自错误分析。  
  
4. 模型升级后，重新跑「不用 Skill」的基线。更新的模型会消化掉一些旧 Skills，这时才知道哪些可以拿掉。  
  
有人问，基线模型变强后怎样判断一条 Skill 已经多余。她补充说：可以从 traces 里观察到它不再被使用；也可以在同一数据集上分别跑「带这条 Skill」和「不带」的实验，再比较质量。

![Image](<meng%20shao%20(@shao__meng).assets/image-01.jpg>)

> **Lotte (@lotte_verheyden)**
> 
> ![Article cover](<meng%20shao%20(@shao__meng).assets/image-02.jpg>)
> 
> 📝 **How to evaluate an agent skill**
> 
> Agent skills are great, they enable you to give nuanced instructions to your agent. But when it comes to skills, how do you evaluate them?
> It is tempting to evaluate a skill the same way you evaluate...
> 
> Skills aren't prompts (progressive disclosure, multi-file, ..). I wrote about their differences in detail and what that means for evaluating them