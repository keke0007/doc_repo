---
author: "Kxians"
handle: "@xulijian1994"
source: "https://x.com/xulijian1994/status/2132107251590779334"
date: 2026-12-13T13:35:56.000Z
type: tweet
likes: 317
reposts: 41
replies: 16
bookmarks: 366
views: 22868
---
# Kxians (@xulijian1994)

如果你用 AI 开发的项目已经变得极其臃肿、代码混乱、Bug 越修越多，甚至到了想要推倒重来的地步，试试下面这套提示词，配合 GPT-6.3 Astra Max 使用有奇效  
  
最近一篇专门讲如何拯救 Vibe Coding 项目的文章火了，获得了 2400 点赞、5700 收藏  
  
从中提炼出了最核心的精华，整理成 12 个提示词，遇到哪种症状，就把对应的提示词复制给你的 AI，对症下药👇  
  
1️⃣ 当 AI 越做越偏离你最初想要的东西  
  
Review all available historical conversations and original requirements for this project, identify my underlying intent rather than blindly following my literal instructions, prioritize recent decisions, and distinguish essential requirements from outdated or unnecessary ones  
  
2️⃣ 当项目越做越复杂，开始怀疑最初的架构设计  
  
Forget the current implementation and reconsider this project from first principles, explain how you would design it if starting from scratch today, and identify the architectural decisions that deserve to be challenged  
  
3️⃣ 当一个看似简单的需求，AI 却给出了极其复杂的实现方案  
  
Explore ten fundamentally different approaches to achieving the same goal, ranging from conventional to unconventional, prioritize solutions that eliminate unnecessary work rather than merely optimizing existing work  
  
4️⃣ 当项目里出现了大量你根本不知道有什么用的模块  
  
Audit every abstraction, cache, retry mechanism, queue, configuration option, dependency and extension layer, determine whether each is genuinely necessary, and verify through isolated experiments and tests what can safely be removed  
  
5️⃣ 当同一个 Bug 反复出现，修好一个地方又弄坏另一个地方  
  
Assume this project has accumulated layers of AI-generated patches and locally reasonable but globally flawed decisions, identify the underlying structural problems and fix their root causes instead of adding another layer of workarounds  
  
6️⃣ 当代码量已经膨胀到连你自己都不想维护  
  
Aim to reduce the codebase by 50% without sacrificing functionality, performance or reliability, prefer removing over modifying and modifying over adding, measure simplicity by how easily the system can be understood rather than lines of code alone  
  
7️⃣ 当修改一个业务逻辑，却需要同时修改好几个地方  
  
Identify duplicated state, business logic, data structures and sources of truth across the project, consolidate them into a coherent design that eliminates unnecessary synchronization and consistency problems  
  
8️⃣ 当功能越来越多，但产品反而越来越难用  
  
Experience the product from scratch as a first-time user, inspect every major workflow across different screen sizes, identify unnecessary cognitive friction and simplify the interface until each primary action becomes immediately understandable  
  
9️⃣ 当 AI 每次都说已经修好了，你一运行却还是有问题  
  
Do not assume anything works, execute realistic end-to-end tests, inspect raw outputs and execution traces, compare results before and after changes, explicitly distinguish verified facts from assumptions and untested behavior  
  
1️⃣0️⃣ 当项目看起来已经接近完成，却不敢真正上线  
  
Identify what is missing, what we mistakenly believe already exists, what performs worse than expected, and what important questions have never been considered, rank these findings by their real-world impact  
  
1️⃣1️⃣ 当你给 AI 增加的规则越来越多，它反而越来越笨  
  
Audit all project instructions, including AGENTS.md and CLAUDE.md, eliminate redundant, contradictory, obsolete and unnecessarily restrictive rules, preserve only the objectives and constraints that demonstrably improve results  
  
1️⃣2️⃣ 当每次开启新的 AI 会话，都要花大量时间重新解释整个项目  
  
Have a fresh agent with no previous conversation context independently inspect the project, evaluate whether its architecture is understandable, its behavior reproducible and its decisions justified, then identify the most valuable opportunities for simplification