---
author: "小墨同学"
handle: "@xiaomovps"
source: "https://x.com/xiaomovps/status/2127751065521315956"
date: 2026-11-30T09:42:27.000Z
type: tweet
likes: 29
reposts: 4
replies: 4
bookmarks: 47
views: 2697
---
# 小墨同学 (@xiaomovps)

AI Agent 入门，先把这 5 篇基础好文读透🔥  
  
前面聊了不少上下文压缩和 Harness，后台还是常有刚入坑的朋友问，到底什么才算真正的 Agent  
  
网上一搜全是满屏英文词和复杂架构图，新人越看越迷糊  
  
我干脆避开枯燥论文，重新筛了 5 篇没公式、纯说人话的基础好文，从一句话祛魅一直串到落地避坑，顺着看就行：  
  
1、Simon Willison 的定义短文｜一句话把概念彻底祛魅  
  
新手最容易被各家造出来的新词绕晕，Django 联创在这篇短文里给了一个全网最清爽的解释，所谓 Agent 就是让模型在循环里反复调工具，直到把活干完  
  
他还顺手捅破了一层窗户纸，很多人觉得高深的短期记忆，其实就是把前几轮聊天记录原样塞回窗口里而已  
  
[simonwillison.net/2025/Sep/18/ag…](https://simonwillison.net/2025/Sep/18/agents/)  
  
2、Hugging Face Agents 公开课｜零代码漫画看懂运行循环  
  
完全不懂写代码也能轻松看下去的一章，网页右上角还贴心地带了简体中文切换  
  
它拿管家煮咖啡的漫画打比方，把模型当大脑、工具当手脚，怎么一步步思考、动手再看反馈全画明白了，顺带用一张表理清了 5 个等级的自主程度  
  
[huggingface.co/learn/agents-c…](https://huggingface.co/learn/agents-course/unit1/what-are-agents)  
  
3、How to Build an Agent｜不到 400 行代码拆穿底层秘密  
  
这篇副标题就叫皇帝的新衣，专门治各种对 Coding Agent 的神秘滤镜  
  
作者从 90 行基础聊天循环写起，一路加到 300 多行代码配 3 个读写文件工具，手把手演示怎么搓出一个能自己改代码的 Agent，读完你就发现底层真没黑魔法  
  
[ampcode.com/notes/how-to-b…](https://ampcode.com/notes/how-to-build-an-agent)  
  
4、A Practical Guide to Building AI Agents｜OpenAI 官方 34 页实战手册  
  
之前推过好几次 Anthropic 的文章，其实 OpenAI 这份带插图的入门手册对新人也很友好  
  
它把系统拆成模型、工具和指令三块，最实在的地方是教你怎么克制，什么时候千万别硬上多 Agent，先把单个 Agent 配十几个清晰工具跑稳了再说  
  
[openai.com/business/guide…](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)  
  
5、12-Factor Agents｜从玩具走向稳当落地的 12 条原则  
  
在 GitHub 上已经攒了 2.7 万多个 Star，专门讲明白原理之后怎么防止 Agent 在实际干活时发疯乱跑  
  
它用 7 行循环代码和 12 条大白话原则挑明了行业真相，真正好用的生产级 Agent 大头还是确定性代码，只是在关键路口撒了一点大模型调用  
  
[github.com/humanlayer/12-…](https://github.com/humanlayer/12-factor-agents)  
  
平时不写代码、只想把手里的现成工具用明白，其实不用五篇全啃，先把第 1、第 2 和第 4 篇翻完就够用了  
  
另外给新手提个醒，第 3 篇演示用的是 Go 语言，碰到大段代码块顺手划过去就行，重点看它怎么把工具结果塞回下一轮对话，英文看着累的开个双语翻译插件读起来最舒服

![Image](<小墨同学%20(@xiaomovps).assets/image-01.jpg>)
![Image](<小墨同学%20(@xiaomovps).assets/image-02.jpg>)
![Image](<小墨同学%20(@xiaomovps).assets/image-03.jpg>)

> **小墨同学 (@xiaomovps)**
> 
> 读懂 Harness 源码，拆解这 5 个极简库最快🔥  
>   
> 很多人想搞懂 Agent 底层怎么转，一上来就去啃几十万行的大框架，看半天目录就劝退了  
>   
> 其实大模型只管思考，外面的 Agent Harness 无非就是死循环调工具、管上下文和卡权限，把核心骨架拆开也就一两百行代码  
>   
> 挑了 5 x.com/xiaomovps/stat…
> 
> ![🎥 Video](<小墨同学%20(@xiaomovps).assets/image-04.jpg>)