---
author: "小墨同学"
handle: "@xiaomovps"
source: "https://x.com/xiaomovps/status/2126895930524020791"
date: 2026-10-04T01:47:43.000Z
type: tweet
likes: 411
reposts: 62
replies: 14
bookmarks: 562
views: 28740
---
# 小墨同学 (@xiaomovps)

搞懂 Harness 记忆，看这 5 篇就够了🔥  
  
很多人一提 Agent 记忆，就以为得去啃论文或者搭向量数据库，但是真做起来压根没那么复杂  
  
Anthropic 团队把这块讲得最通俗，全拿生活比喻和普通文本文件说人话，挑了 5 篇高热度零门槛的好文：  
  
1、Context Engineering for Agents｜手绘图解记忆 4 个动作  
  
作者就是后来在 Anthropic 写记忆长文的 Lance Martin，把模型比作 CPU、窗口比作内存条，几张手绘图就把记忆方案归进写、选、压、隔 4 个动作，10 分钟看懂全局  
  
[rlancemartin.github.io/2025/06/23/con…](https://rlancemartin.github.io/2025/06/23/context_engineering/)  
  
2、How Claude remembers your project｜分清立规矩和攒经验  
  
Claude Code 官方文档，一张表讲透你写的 CLAUDE.md 和 AI 自动记的 MEMORY.md 各管什么，为什么单文件别超 200 行，换成 Pi 或 Codex 的 AGENTS.md 思路完全通用  
  
[code.claude.com/docs/en/memory](https://code.claude.com/docs/en/memory)  
  
3、Managing context on the Claude Developer Platform｜清垃圾加文件记忆  
  
5 分钟就能读完的高赞短文，用实测讲明白清掉过期工具输出再配本地记忆文件夹，100 轮搜索能省 84% 的 Token，准确率反而涨了 39%  
  
[claude.com/resources/arti…](https://claude.com/resources/articles/context-management)  
  
4、Building agents with the Claude Agent SDK｜文件夹比向量库更好用  
  
专门帮新手卸包袱的一篇，给 Agent 整理好目录结构，让它用 grep 按需翻本地文件，准确率和好维护程度往往比硬上向量检索更高  
  
[claude.com/resources/arti…](https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk)  
  
5、The components of agent memory｜从打宝可梦到后台做梦整理  
  
Anthropic 11 月刚发的新文，拿 AI 玩宝可梦乱建 413 个文件输给 9 个策略文件举例，讲透记忆攒多了反而添乱，还得像人睡觉做梦一样在后台复盘纠错  
  
[anthropic.com/research/compo…](https://anthropic.com/research/components-of-agent-memory)  
  
平时只想把工具用顺手，先看第 1、2、5 这三篇就够了，英文看着累就丢给 AI 翻译着读，看完精简一下手里的规则文件，比乱装记忆插件管用得多

![Image](<小墨同学%20(@xiaomovps).assets/image-01.jpg>)
![Image](<小墨同学%20(@xiaomovps).assets/image-02.jpg>)

> **小墨同学 (@xiaomovps)**
> 
> ![Article cover](<小墨同学%20(@xiaomovps).assets/image-03.jpg>)
> 
> 📝 **从零开始理解上下文压缩（How Compaction Works in Pi）【译】**
> 
> 本文译自 Earendil Engineering 的 How Compaction Works in Pi，原文发表于 2026 年 8 月 13...
> 
> 当模型一次能读取的内容装不下这些记录时，任务该怎样继续？ 这一篇就来理解上下文压缩。  
>   
> 如果你曾在 Pi、Claude Code 或 Codex 这类编程 Agent 中进行过一次很长的编程会话，那么你一定触发过压缩。本文将解释压缩的工作原理，以及 Pi 会在什么时候需要压缩。