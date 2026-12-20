---
author: "meng shao"
handle: "@shao__meng"
source: "https://x.com/shao__meng/status/2134442669728469361"
date: 2026-12-19T17:10:50.000Z
type: tweet
likes: 22
reposts: 6
replies: 6
bookmarks: 45
views: 2715
---
# meng shao (@shao__meng)

LangChain 团队总结常驻 Agent 的 6 种核心模式  
  
传统的一问一答式 Agent 每次只能做一件简单任务，还动不动就要人介入给指令。LangChain 团队 @ndrezn 在最新文章里，结合 LangSmith Managed Agents 的落地实践，系统拆解了构建「常驻 Agent」的 6 种可组合模式，让 Agent 长期活跃在 Slack 等工作区里推进长周期任务，同时把对人注意力的打扰控住。  
  
1. Watch mode（频道监听与静默机制）  
传统 Agent 必须被 @ 才会响应，团队成员往往不知道它接了哪些工具，错过很多协作机会。Watch mode 把 Slack 频道设为 trigger_mode="all"，让每条消息都触发一次判断，但通过 instructions.md 约束：只有直接提问、被点名或确实能补充有用信息时才发言，其余一律返回 [quiet] 保持静默。  
  
配合动态定时工具，Agent 还能预约几分钟后回访同一线程；公开频道里的回访归 Agent 管理（全员可见可取消），私聊里的回访归用户本人并以用户身份运行。  
  
2. Goals（文件化的长期目标）  
无法在一轮对话里完成的任务（比如协调多人约会、跟进跨部门需求），由三部分组成：明确的目标结果、可判断的完成条件、定期推进的循环。实现上，每个目标单独存为一个用户记忆文件 /memories/user/goals/<goal>.md，记录状态（active / paused / completed / abandoned）、目标结果、当前进度和下一步。  
  
关键纪律是「绝不为每个目标单独开轮询定时任务」，全部交由统一的心跳来推进。  
  
3. Skills（团队共享的可定时工作流）  
晨报、仓库变更提醒这类周期性工作，如果复制到每个人的记忆里，很快就会版本漂移、改进也同步不到别人。  
  
把它做成随 Agent 部署的共享 Skill（playbook）后，用户问一句「我今天有什么安排」就能即兴跑一次，说一句「帮我设成每天早上跑」就能挂上 cron 定时运行，同时把个人偏好（发送时间、跳过的会议）留在各自的记忆文件里。  
  
4. Heartbeat（每小时心跳与注意力预算）  
用户第一次私聊 Agent 时，由 before_agent 中间件自动为其建好每小时一次的心跳（不指望模型自己记得去建），按心跳提示词推进活跃目标或偶尔给出有价值的建议。  
  
为了防止「永远在线」演变成「不停刷屏」，给出了明确的打扰预算：任意 24 小时内最多发一次主动建议，只在工作时间发；如果对方没回应，至少等 7 天再发下一次主动建议；被拒绝的话题永久不再主动提。发之前必须先把记录写进 /memories/user/proactivity.md，写入失败就直接闭嘴。  
  
5. Dreaming（夜间记忆整理）  
在私聊干活期间，Agent 只管把偏好、决策理由、用户纠错随手追加到 /memories/user/buffer.md（注明日期和来源，区分用户原话与自身推断）；每天夜间由定时任务在新线程里集中整理，把有长期价值的内容合并进 /memories/user/AGENTS.md 和对应主题文件。  
  
整理规则也很克制：按日期和来源去重、遇到存疑矛盾就留在缓冲区不擅自拍板，确认目标文件保存后再删掉对应的源条目，绝不清盘整个缓冲区，以免覆盖并发对话正在写入的新笔记。如果希望直接回看完整对话，也可以把读缓冲区换成查 LangSmith 的 trace。  
  
6. Agent swarms（异步子 Agent 协作）  
对常驻 Agent 来说，异步子 Agent 除了隔离上下文，还有个很现实的作用：主 Agent 必须在 Slack 里随时回人消息，不能被长任务卡死。  
  
配置三个异步子 Agent：clone（mode="fork"，带着当前对话快照在独立线程里继续干活）、researcher（有边界的查证并附来源）、reviewer（用独立视角在输出前复核草稿和方案）；遇到事先没预料到的需求，主 Agent 还能按需动态拉起继承全部工具和 Skills 的通用异步子 Agent。  
  
这些模式还在演化  
作者在文末也留了几个开放问题：上下文窗口继续变大后，子 Agent 还有多大必要？每轮直接做语义检索能不能替代 Dreaming？主动提醒的阈值划在哪才不会变成噪音？正因为这些边界还在移动，LangChain 选择把它们做成可组合的原语和中间件，而不是写死成固定模式。

![Image](<meng%20shao%20(@shao__meng).assets/image-01.jpg>)

> **nathan drezner (@ndrezn)**
> 
> ![Article cover](<meng%20shao%20(@shao__meng).assets/image-02.jpg>)
> 
> 📝 **Patterns for building persistent agents**
> 
> Working with agents can be an infuriating experience. For both well-versed users and novices, it’s nearly impossible realize what an agent can do beyond workflows you’ve familiarized yourself with....
> 
> persistent agents need delightful user experiences.  
>   
> those user experiences can be built into agents as patterns.  
>   
> here are a few we've found particularly useful: add them to an agent you're building or use them to kick off your next greenfield project ⬇️