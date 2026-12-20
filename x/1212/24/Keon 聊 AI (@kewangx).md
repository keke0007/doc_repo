---
author: "Keon 聊 AI"
handle: "@kewangx"
source: "https://x.com/kewangx/status/2131200680912474239"
date: 2026-12-09T18:45:18.000Z
type: tweet
likes: 240
reposts: 36
replies: 10
bookmarks: 481
views: 43292
---
# Keon 聊 AI (@kewangx)

卧槽！Warp 团队这篇《如何搭建一座会自我进化的 AI 软件工厂》，直接把「让 Agent 自动修自己」的工程蓝图写到了能照抄落地的程度！  
  
最惊艳的不是让 Agent 写业务代码，而是跑通了「量化基线 + 质检评分 Agent + 定时自进化 Agent」的完整闭环：每次任务结束自动按效率和测试质量打 0 到 1 分，凑够至少 10 条不及格记录防过拟合，自进化 Agent 就批量扫描轨迹，精准揪出那些 Agent 默默绕路却从不汇报的隐形内耗——比如沙盒少装了 Linux 依赖导致疯狂试错——然后直接提一个修改 Docker 环境的 PR，借 CODEOWNERS 自动派给维护者，最后拿单 PR 成本和评分曲线验证改进是否真的有效。  
  
全网都在吹黑盒式自动记忆，根本说不清到底变聪明了还是在退化，这种把评分 Rubric 模板、防过拟合阈值和自动提 PR 改基建全盘公开的生产级方案太稀缺了，工程负责人和 AI 研发团队闭眼收藏。

> **Ben Holmes (@BHolmesDev)**
> 
> ![Article cover](<Keon%20聊%20AI%20(@kewangx).assets/image-01.png>)
> 
> 📝 **How to build a software factory that self-improves**
> 
> The next significant engineering challenge is building systems of agents (aka software factories) that write better and better software over time.
> You can read my previous post on programming a...
> 
> If we want to trust agents to write more software, without line-by-line code review, we need to figure out how to measure, test, and improve them.  
>   
> We've built a self-guiding system for this, and we want to show how you can build one too: