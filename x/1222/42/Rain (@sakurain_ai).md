---
author: "Rain"
handle: "@sakurain_ai"
source: "https://x.com/sakurain_ai/status/2134660292571521116"
date: 2026-12-20T14:40:48.000Z
type: thread
likes: 36
reposts: 10
replies: 5
bookmarks: 35
views: 2442
---
# Rain (@sakurain_ai)

计划做一个纯云版 DSH，手机电脑平板哪里都能用  
  
[github.com/tokenaissance/…](https://github.com/tokenaissance/dsh-cloudflare)  
  
我在给 LayerFS build 的过程里，发现 DeepSeek Harness 作为一个 Agent 还是非常好用。本机使用总归不是很爽，在体验过一段时间的内网 WebUI 版本以后，我决定把它彻底迁移到 Cloudflare。  
  
为什么选 Cloudflare ？因为维护心智成本和服务托管成本很低  
  
下面是迁移方案：  
  
DeepSeek Harness 组件化拆成控制面 / 执行面 / 静态面，再落到 Cloudflare（Workers + Durable Objects + Containers）  
  
Cloudflare 官方也提供 Claude Code worker 等 coding agent worker. 还有定制化的 Agent Tool like 原生 Agent 浏览器，可以非常丰富应用集成能力  
  
整体如果做好了是一个完全不输 ORCA 的 ADE，也可以无缝集成 LayerFS @yifanxu_ephai x Runtu（一个分布式 Agent 协作项目）

![Image](<Rain%20(@sakurain_ai).assets/image-01.jpg>)

---

目标主要还是在云端版本上，去做多 Agent 的部署，仓库暂时处于提案状态  
  
目前还在调研是绑定单一模型厂商，还是参考 ORCA 的路线兼容多家 Agent  
  
我的宗旨就是不过多折腾 Harness 这一层，直接 fork 社区已经发展比较健康的项目，融合到 Cloudflare 上，主要服务使用便捷