---
author: "Keon 聊 AI"
handle: "@kewangx"
source: "https://x.com/kewangx/status/2131199622261670304"
date: 2026-12-10T13:56:11.000Z
type: tweet
likes: 282
reposts: 34
replies: 14
bookmarks: 448
views: 42694
---
# Keon 聊 AI (@kewangx)

绝了！这篇《Eval Engineering 101》直接把 AI 编程圈最被忽视的「评测工程」讲得通透到极致！  
  
没人敢合并零测试的代码，可绝大多数开发者改 AGENTS.md、换 Skill、升模型全靠感觉盲猜。作者不仅提炼出 Uber、Anthropic、微软和 Vercel 四大厂的评测铁律，还拿 TDD 修 Bug 跑了一轮完整实测——结果非常反常识：三句话的长规则和短短五个词的短规则在四个模型上同样拿到 5 战 5 胜，而换到新一代模型后甚至不写规则也满分，直接证明昨天救命的提示词明天可能只是白烧 Token。连结果检查、轨迹检查思路和三款现成工具都一并讲清了。  
  
全网都在教你怎么把规则文件越塞越厚，真正用软件工程思维教你怎么测出「哪条指令真有效、哪条该删、哪些该交给 Hook 硬拦截」的入门圣经实在太稀缺了，做 AI 编程和 Agent 开发的闭眼收藏。

> **Daniel Moka (@dmokafa)**
> 
> ![Article cover](<Keon%20聊%20AI%20(@kewangx).assets/image-01.png>)
> 
> 📝 **Eval Engineering 101**
> 
> You would never merge code with zero tests.
> Yet most devs ship AI agents without running a single eval for them.
> Normal code goes through unit, integration and e2e tests, and the critical parts get...
> 
> Everybody talks about Evals, but nobody tells you how to create them.  
>   
> Here is your ultimate guide to test and improve your AI agents with Evals: