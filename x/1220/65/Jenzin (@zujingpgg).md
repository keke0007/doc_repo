---
author: "Jenzin"
handle: "@zujingpgg"
source: "https://x.com/zujingpgg/status/2133938615361450322"
date: 2026-12-17T17:02:18.000Z
type: tweet
likes: 374
reposts: 43
replies: 11
bookmarks: 417
views: 49582
---
# Jenzin (@zujingpgg)

Docker 这波是真把做 Agent 套壳的底裤都扒了 ？？？  
  
以前一个创业团队做 Agent Runtime，要自己搭 MicroVM 隔离、管密钥凭证、接模型路由、租云端算力，光把基础设施拼起来就得折腾半天。  
  
现在 Docker Sandboxes 直接把这一整套打包了：  
  
1）独立内核 + 文件系统隔离，真实凭证通过代理注入。  
  
2）内置 GLM 5.3、Kimi K3.1 Pro、DeepSeek 4.1 Flash 等模型，Claude Code、Codex 可以直接跑，还支持自带 API Key。  
  
3）sbx+ 订阅每月 $20，提供一台 7 x 24 云沙箱（1 vCPU / 2GB 内存，支持发布公网 HTTPS 端口），另外每月还有 $30 模型推理额度。  
  
以前团队要自己搭环境、管密钥、接模型、租算力，现在 Docker 直接把这些做成了标准产品。  
  
做 Agent 的还在想怎么赚钱，卖基础设施的已经开始抢入口了……

> **Docker (@Docker)**
> 
> Agents that work without you need a boundary, compute, and inference.  
>   
> Docker Sandboxes now ship all three. Built-in inference (GLM 5.3, Kimi K3.1 Pro, and more), 24/7 cloud compute, and works with Claude Code, Codex, Hermes, and OpenCode.  
>   
> https://bit.ly/3VW5eTn
> 
> ![Image](<Jenzin%20(@zujingpgg).assets/image-01.png>)