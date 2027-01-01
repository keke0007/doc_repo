---
author: "老Z · 后端与AI工程"
handle: "@zcswl7961"
source: "https://x.com/zcswl7961/status/2138445281935167720"
date: 2026-12-31T01:21:00.000Z
type: tweet
likes: 17
reposts: 3
replies: 9
bookmarks: 21
views: 1332
---
# 老Z · 后端与AI工程 (@zcswl7961)

A2A的原理，基于官方文档整理了4个图片，大家可以mark学习下  
  
p.1 为什么有了 MCP 还要 A2A MCP 管纵向（Agent 怎么调数据库、API 和文件），A2A 管横向（跨团队、跨框架的 Agent 怎么派活与交付）。最核心的是“不透明执行”原则：把协作方当外包商，只交换能力边界和交付物，绝不暴露内部思维链和私有工具。  
p.2 Agent 怎么互相发现：Agent Card 本质就是微服务注册元数据加 OpenAPI 契约，统一挂在 /.well-known/agent-card.json 下。企业落地一定要用好 Extended Agent Card，对外只给公开摘要，涉及财务或删改库的敏感技能全藏在鉴权门后面。  
p.3 核心状态机：9 状态 Task 与数据模型 A2A 不是普通无状态 RPC 瞎重试，而是有状态的 Task。9 个生命周期状态里，专门留了 input-required（补参暂停）和 auth-required（破坏性操作前强制审批挂起），配合 Text / File / Data(JSON) 三种共享 Part，彻底告别把表格全塞进 Prompt 硬解析的灾难。  
p.4 企业落地选型：拓扑、交互与协议绑定 千万别一上来就追时髦搞去中心化蜂群（Swarm），链路极难 Trace 还容易死循环。企业默认从中心化编排起步，网络层按耗时选同步、SSE 流式或 Webhook 推送，线缆层直接复用 JSON-RPC、gRPC 或 HTTP REST（统一定义在 a2a.proto），现有 API 网关、LB 和监控零改造成本直接管起来。

![Image](<老Z%20·%20后端与AI工程%20(@zcswl7961).assets/image-01.jpg>)
![Image](<老Z%20·%20后端与AI工程%20(@zcswl7961).assets/image-02.jpg>)
![Image](<老Z%20·%20后端与AI工程%20(@zcswl7961).assets/image-03.jpg>)
![Image](<老Z%20·%20后端与AI工程%20(@zcswl7961).assets/image-04.jpg>)