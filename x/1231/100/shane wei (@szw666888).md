---
author: "shane wei"
handle: "@szw666888"
source: "https://x.com/szw666888/status/2137141504389116010"
date: 2026-12-27T09:27:00.000Z
type: tweet
likes: 450
reposts: 55
replies: 13
bookmarks: 713
views: 42641
---
# shane wei (@szw666888)

卧槽😱，日本技术圈老哥把自己底裤扒开了！！！  
  
日本 Tech Lead @cu30rry_ 直接把全套 AI 驱动开发工作流全盘托出，实打实把土豆姐那套 pstack 跑进了生产环境。  
  
整个开发链路分 7 步，他本人只碰第 1 步和第 5 步：  
  
1. 在 Claude Projects 里先用 /in-your-own-words，让 AI 把需求意图复述明白，对齐目标。  
  
2. 切进 /poteto-mode 干活。  
  
3. 在 Agent 自己的机器上本地跑 CI。  
  
4. 把完整执行记录上传到 TanStack Source。  
  
5. 人肉只做这一步：在 PR 里核对意图和验证结果，没问题就丢进合并队列。  
  
6. 有冲突直接交给 Fixer Agent 自动解。  
  
7. 自动合并。  
  
连日常代码库清理（用 samwise 做园丁维护）和定时 CI 监控都全托管出去了。  
  
这套打法最值得抄的其实是边界划分：90% 的编码内循环都在 Claude Projects 里消化，外循环交给 Grok Bot，而所有上下文和工单统一沉淀在 Git 平台里，彼此彻底解耦，外循环压根不需要去本地瞎拉 Claude。  
  
看下来挺感慨的，真正把 Coding Agent 用出杠杆的人，早就不再盯着一行行代码改了，而是在把人的精力死死卡在“定义意图”和“验收结果”这两道关口上。  
  
（收藏 这条，需要的时候 拿出来看👇👇）

> **kaito (@cu30rry_)**
> 
> Here’s my AI-driven development workflow. I use the following tools:  
>   
> ・Claude Projects: Inner Loop  
> ・pstack: Harness  
> ・TanStack Source: Git Forge  
> ・Grok Bot: Outer Loop  
>   
> The workflow is as follows, and I only handle steps 1 and 5:  
>   
> 1. Use /in-your-own-words in Claude Projects to