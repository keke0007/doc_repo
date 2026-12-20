---
author: "小墨同学"
handle: "@xiaomovps"
source: "https://x.com/xiaomovps/status/2129926785496416745"
date: 2026-12-07T09:37:30.000Z
type: tweet
likes: 219
reposts: 41
replies: 8
bookmarks: 270
views: 12244
---
# 小墨同学 (@xiaomovps)

学习 Harness 绝对不能错过的一篇长文，把 Pi、Hermes 和 OpenClaw 都拆解了🔥  
  
《Hands-On LLM》作者 Maarten Grootendorst 11 月 30 日刚发了一篇硬核图解长文，叫 A Visual Guide to Agent Harnesses  
  
全篇画了 30 多张架构图，拿他新书里约 600 行的教学基线 TinyAgent 打底，直接扒开 Pi、OpenCode、Hermes 和 OpenClaw 四套当红开源项目的源码横着对比，看懂同一个大模型换个外壳为什么像换了个物种  
  
翻完之后，4 个外壳最核心的设计分水岭非常清楚  
  
1、Pi（v1.2.0 快照）｜极简到底，甚至允许 Agent 改自己的外壳  
  
底座保持极轻，会话用带父指针的 JSONL 文件存，天然支持对话分叉，窗口快满到 184k Token 时自动把早期记录压缩总结、只留最近 20k 原文不动，最野的地方是允许模型自己写插件改工具，把扩展权交给运行时  
  
2、OpenCode（v2.0.29 快照）｜共享服务端加硬锁规划模式  
  
它不是单终端死循环，而是用共享服务端加数据库同时扛多个客户端，让人眼前一亮的是 Plan Mode 不是靠口头提示词求模型先想再改，而是在工具层直接把文件编辑权限锁死，规划完之前只准改 plan.md 这一个文件  
  
3、Hermes｜干完重活自动复盘写新 Skill  
  
主打越用越顺手，只要一次任务里的工具调用次数偏多，比如超过 10 次，结束后就会自动拉起一个后台审查 Agent 翻看完整执行轨迹，把踩过的坑提炼成新 Skill 写回记忆，下一轮直接复用  
  
4、OpenClaw（v2026.10.3 快照）｜30 多个聊天通道加夜间“做梦”整理  
  
冲着全天候私人助理去的，同时接 30 多个消息入口，靠一份 HEARTBEAT.md 每 30 分钟主动唤醒一次，晚上还会跑一套定时做梦流程，把白天的零散记录提炼成长期事实写进 MEMORY.md  
  
看下来很直观的一点是，大模型本身天生没有记忆也没有状态，真正决定省不省额度、稳不稳、像程序员还是像管家的，全看外面这层 Harness 怎么包  
  
不过提醒一句，文章拆的都是作者锁定的源码版本快照，这几个项目迭代极快，具体细节会随新版变化，但是背后的设计路线完全通用  
  
想系统看懂这几个外壳差异的，直接先读这篇原文就够了，读完手痒想自己跑一遍极简代码的，可以顺手拉一下 Sebastian Raschka 开源的纯 Python 版 mini-coding-agent  
  
原文：[newsletter.maartengrootendorst.com/p/a-visual-gui…](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses)  
配套练手库：[github.com/rasbt/mini-cod…](https://github.com/rasbt/mini-coding-agent)

![🎥 Video](<小墨同学%20(@xiaomovps).assets/image-01.jpg>)
![Image](<小墨同学%20(@xiaomovps).assets/image-02.jpg>)

> **小墨同学 (@xiaomovps)**
> 
> 微软 Freehand 这么火，扒完源码我为什么还是没换掉 Pi Agent🔥  
>   
> 昨天聊完微软开源的 Freehand，不少用 Pi Agent 的朋友都在犹豫，到底要不要换过去  
>   
> 今天把两套源码对着翻完，其实不用纠结，它俩的核心差别就 3 个取舍  
>   
> 1、省钱冲上限，还是不挑模型  
>   
> Freehand 只留 7 行说明和 1 x.com/xiaomovps/stat…
> 
> ![Image](<小墨同学%20(@xiaomovps).assets/image-03.jpg>)
> ![Image](<小墨同学%20(@xiaomovps).assets/image-04.jpg>)