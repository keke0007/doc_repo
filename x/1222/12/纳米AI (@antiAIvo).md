---
author: "纳米AI"
handle: "@antiAIvo"
source: "https://x.com/antiAIvo/status/2135325249021562921"
date: 2026-12-22T10:43:06.000Z
type: tweet
likes: 31
reposts: 3
replies: 6
bookmarks: 18
views: 1569
---
# 纳米AI (@antiAIvo)

上下文工程系列发完后，准备顺着开下一个新系列：Agent Memory  
算下来，从头学 Agent 底层到现在，文章已经发完四个系列了：  
1. DeepSeek Harness 主循环源码（8 篇）  
2. Subagent 架构（5 篇）  
3. Agent Sandbox 沙箱设计（8 篇）  
4. Agent 上下文工程（4 篇）  
  
上下文解决的是单次会话的窗口怎么用，聊完就清空  
再往下走，绕不开的就是跨会话的记忆系统  
这次还是找 @AnthropicAI 的一手工程长文入手  
挑了 @RLanceMartin 11 月 6 号刚发的新文章：  
《The components of agent memory》  
  
我发现 Anthropic 官网发的文章写得真好啊🧐  
完全不像那种官方宣传稿，而是非常专业、非常系统化的技术长文  
而且还带点文学性，比如文章开头的这句话：  
“生活只能向后理解，但它必须向前生活。”  
再拿人脑类比Agent 记忆，海马体在当下快速记下经历  
真正把经验提炼成长期知识，往往是睡着后大脑离线回放完成的  
  
整篇文章把 Agent 记忆拆成了四个核心组件：  
原始会话日志、记忆笔记、结构化知识和开局注入上下文  
还提了一个很有意思的机制，叫 Dreaming（离线整理）  
不在干活时强迫 Agent 整理记忆，而是空闲时后台复盘去重  
  
接下来我就顺着这篇文章的脉络和大纲，边学边记录  
把 Agent Memory 这一块也整理成一个完整系列发出来。

> ![Link card preview](<纳米AI%20(@antiAIvo).assets/image-01.jpg>)
> 
> 🔗 [**The components of agent memory**](https://t.co/8Pwykq3Qwe)
> 
> _From anthropic.com_