---
author: "fatelei"
handle: "@lei74557606"
source: "https://x.com/lei74557606/status/2131322259453423788"
date: 2026-12-11T09:36:39.000Z
type: thread
likes: 19
reposts: 1
replies: 8
bookmarks: 8
views: 1639
---
# fatelei (@lei74557606)

看了 Anthropic 平台工程负责人 Katelyn Lesse 的这篇长文，专门聊了工程师最近的焦虑：AI 越写越快，软件工程师是不是要没活干了。  
  
她的看法挺实在：单次对话、人在回路里的 Agent 只是起点，接下来要跑的是成百上千个长期在线、互相协作的 Multi-Agent 系统，拿去啃科研、硬件设计这种硬骨头。光靠模型变强搞不定落地，反而逼出来四块全新的工程难题：  
  
第一是基础设施不适配 K8s。K8s 当年是为无状态多副本或者固定编号的有状态 Pod 设计的，但 Agent 是完全相反的负载：强隔离、有状态、单实例，而且大量时间在空等（等工具、等推理、等其他 Agent 或人类输入）。要快启动、不浪费空闲算力，还要扛住突发扩缩容，新的文件系统、沙箱和运行时（比如 Google 在做的 Agent Substrate）都还远没定型。  
  
第二是身份和授权。认证还能借用微服务那套短期证书思路，但授权几乎是一片空白。Agent 拿着人的凭证替人干活，怎么区分这笔操作是人做的还是 Agent 做的？一套多 Agent 系统连续跑几周，人怎么可能做有意义的审批？再往后 Agent 有了自己独立身份，两个 Agent 之间凭什么互信？  
  
第三是安全和爆炸半径。现在内核、浏览器、运行时这些底层基础软件的漏洞爆得比修得还快，再把成千上万个写不可信代码、读不可信内容的 Agent 放上去，风险会成倍放大。多 Agent 还有个连坐问题——一个被提示词注入的 Agent 会把恶意指令传给同伴，甚至写进共享记忆坑害后面的 Agent，强隔离沙箱绕不开。  
  
第四是监控和急停。跨 Agent 的链路追踪必须防篡改，Agent 绝对不能改自己或别人的 trace；真跑偏时要有能一键停掉整套系统、同时吊销凭证的 kill switch。最难的其实是判断它到底有没有跑偏——比如反复尝试连白名单之外的域名，"执着解难题"和"恶意试探"在行为上长得几乎一样。  
  
写常规业务代码的活确实在变少，但要把 Multi-Agent 从能跑的 demo 变成敢上生产的系统，基建、权限、沙箱、可观测性这几块全都是敞开的坑。做 Infra 和平台工程的人，后面要填的坑只多不少。

---

> **Katelyn Lesse (@katelyn_lesse)**
> 
> ![Article cover](<fatelei%20(@lei74557606).assets/image-01.png>)
> 
> 📝 **The new set of problems for engineers to solve**
> 
> A lot of software engineers are going through what can only be described as an identity crisis. The job has changed a lot. Some are depressed, others are having the time of their lives. There's a...