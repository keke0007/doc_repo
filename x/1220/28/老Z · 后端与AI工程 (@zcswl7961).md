---
author: "老Z · 后端与AI工程"
handle: "@zcswl7961"
source: "https://x.com/zcswl7961/status/2134230509735542884"
date: 2026-12-15T23:18:00.000Z
type: tweet
likes: 21
reposts: 5
replies: 3
bookmarks: 23
views: 1127
---
# 老Z · 后端与AI工程 (@zcswl7961)

看完 Netflix 分享的生产级 Agent 运行架构，越来越确认一个工程共识：大厂真正跑进生产的底座，和网上教的“套壳 Demo”压根不是一个物种。  
  
看图里死锁在沙箱外侧的四根柱子：  
1. Central policies 集中策略下发，不靠 Prompt 劝模型；  
2. 独立 Agent identity（非人类身份），访问内部服务直接做 per-agent 精细化鉴权；  
3. Network policy 出口白名单，危险端点直接在网络层掐断（Blocked），只放行安全端点；  
4. Central logs / metrics / traces 集中收口，全链路归因可审计。  
  
直接复用现有的 VM / Container / Laptop，只是外面套了一层确定性的沙箱与网关边界。做企业级落地的建议先存书签，写安全评审方案可以直接抄作业👇

> **Richard Seroter (@rseroter)**
> 
> The "must haves" for a production-grade agent architecture are taking shape.  
>   
> This Netflix Engineering post on how they run agents focuses on sandboxing, agent identity, policy, and observability.  
> https://netflixtechblog.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7…
> 
> ![Image](<老Z%20·%20后端与AI工程%20(@zcswl7961).assets/image-01.jpg>)