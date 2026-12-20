---
author: "岚叔"
handle: "@lanshu"
source: "https://x.com/lanshu/status/2133427822601601529"
date: 2026-12-17T05:03:24.000Z
type: tweet
likes: 125
reposts: 29
replies: 11
bookmarks: 190
views: 9821
---
# 岚叔 (@lanshu)

最近和很多人聊了 AI Coding 怎么真正帮组织提效。昨晚刚啃完 Anthropic 的《AI 原生 SDLC 实战手册》，回过头看阿里云开源的 AutoWonder，简直就是这套方法论的落地版。  
  
人只要管好需求澄清、关键决策和最后验收，后面指挥一支数字人大军，7×24 把开发、评审、测试、部署整条活接力跑完，甚至让数字人全晚上干活，省 token 和电费，做成黑灯工厂。  
  
现在卡住研发的早就不是写代码了。阿里云算过一笔账：一个功能从提需求到上线平均 20 天，写代码只占 2 天，剩下 18 天全耗在对齐、审代码、测试、解冲突和交接上。写代码快 10 倍，整体还是慢，真正得动的是外头这 18 天。  
  
看了下源码里具体怎么做的：  
  
1. 把流程和边界卡得很死 它直接内置了 1 到 7 人的数字人小队模板（需求、协调、开发、评审、测试、解冲突、管数据库），每个人做到哪一步、交给谁全定死了。比如管数据库的 AI，碰到删表删数据必须先备份，干完还不准转给别的 AI，只能交回真人确认等等的。  
  
2. 怕 AI 失忆重做，专门配了个记账本项目经常中途暂停、改需求、重跑，最怕 AI 忘了刚干过啥，把代码重复提交、把外部系统重复改一遍。它加了核对机制：动外部系统前先查账，确认没做过才动手，也把“接着上次跑”和“按新流程重开”切开了。  
  
3. 记忆不让随便存，干活慢也先查指令 新总结的经验不能直接进记忆库，必须先审核通过才能用；后台还会拿实际结果对照哪套设定更好用。官方拿自带的排查工具跑了四轮实测，模型没换，光把含糊的工作要求改明白，开发耗时就从 53 分钟压到 25 分钟。  
  
目前项目已 MIT 免费开源，网页、钉钉、飞书和个人 Agent 都能派活，也支持本地一键搭起来。不过agent 执行器现在也只放开了接自家的 Qoder，不过可以自己魔改，毕竟开源  
  
再跟 Multica、DeepSeek 的 dsh-superagent 区分下：Multica 像个不绑工具的开源多 Agent 看板，Claude Code、Codex、Cursor 全能拉进来派活，偏轻量团队协作；dsh-superagent 还是面向单仓库的研究原型，主打尽量少占人的注意力，平时静默干活，真出结果或需要拍板才叫人，但是需要中心做调度；AutoWonder 走的是最重的企业路，直接把大厂一整套角色接力、流程红线、防重做和审批治理搬了上来。  
  
突然觉得与 OpenAI 出的 Skydive 也能很好的结合。  
Skydive 胜在当面沟通快——开着页面边说边画圈提需求、验界面，还能顺手点没接口的老系统；AutoWonder 接住后面的重活，按公司规矩 7×24 跑完开发、评审、测试和人工把关，两边缺的那块刚好拼上了。  
  
Anthropic《AI 原生 SDLC 实战手册》原文： [claude.com/resources/arti…](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)  
  
阿里云 AutoWonder 开源地址： [github.com/aliyun/alibaba…](https://github.com/aliyun/alibabacloud-autowonder)

![Image](<岚叔%20(@lanshu).assets/image-01.jpg>)