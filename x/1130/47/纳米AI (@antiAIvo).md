---
author: "纳米AI"
handle: "@antiAIvo"
source: "https://x.com/antiAIvo/status/2126595533733331448"
date: 2026-11-28T08:34:20.000Z
type: tweet
likes: 209
reposts: 16
replies: 20
bookmarks: 137
views: 12135
---
# 纳米AI (@antiAIvo)

最近在学习 DeepSeek Harness 的“子Agent”架构  
其中有个非常反直觉但极优雅的设计：把派活和遥控拆成两个独立插件  
  
干讲原理太枯燥，我用 Antigravity 做了一段动态可视化  
用个真实小场景应该容易理解些  
  
场景演示：  
用户让主 Agent“排查登录 500 报错，顺便让 Claude Code 补个单测”  
DSH 的做法：  
1. 只管派活（tool-subagent）：  
同时拉起本地 Spawn 协程和外部 Claude Code 进程  
2. 统一句柄（ctx.subagents）：  
屏蔽底层差异，为两路进程签发同一套标准 ID  
3. 统一遥控（tool-subagent-control）：  
用户半路插话“是 DB 超时”  
主 Agent 用同一套 send_message 同时给两路纠偏  
4. 汇总交付：  
两路跑完回传结果，派活与控制全程零耦合  
  
为了把这段流转和过渡调到足够可理解  
光这个动态可视化我就用 Antigravity 反复改了十几次  
这也就能看出，市面上那些吹一键用 Skill 生成  
视频、图片、PPT 的东西都是扯淡  
给你看的，都是几十、上百次调出的效果，就像我这个一样  
大模型本质上就是个抽卡器，想出好效果  
只能靠自己不停改提示词、反复调很多次

![🎥 Video](<纳米AI%20(@antiAIvo).assets/image-01.jpg>)