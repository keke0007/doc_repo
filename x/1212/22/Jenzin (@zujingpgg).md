---
author: "Jenzin"
handle: "@zujingpgg"
source: "https://x.com/zujingpgg/status/2131208761050268127"
date: 2026-12-11T02:05:39.000Z
type: tweet
likes: 39
reposts: 5
replies: 29
bookmarks: 30
views: 8698
---
# Jenzin (@zujingpgg)

绝大多数开发 AI 应用的团队，真的没必要从零自研 Agent Harness。  
  
网易有道用户数已破百万的开源桌面 Agent LobsterAI，在 3.0 版本直接把底层引擎从 OpenClaw 换成了 DeepSeek Harness（DSH），整个架构迁移涉及 106 个 PR。  
  
官方数据显示，相比旧版，切换后运行速度提升 64%，任务交付率提升 10.7%，Token 消耗降低 21.8%。  
  
DSH 底层采用 TypeScript 开源插件框架 Cordis，主打“一切皆插件”。模型适配器、工具注册、会话存储、沙箱后端，甚至 Agent Loop 本身，都能通过插件机制扩展或替换，不用去动框架核心源码。  
  
很多团队产品还没跑通，就急着从头造 Agent Loop、工具调度、上下文管理和插件系统，把大量研发精力耗在了重复造轮子上。  
  
除非现有开源方案真的满足不了业务需求，否则还不如把这些时间省下来打磨产品。能通过插件或者 SDK 解决的问题，何必自己维护一整套框架？  
  
目前开源 Agent Harness 已经有不少值得考虑的选型：  
  
1）DeepSeek Harness：高度插件化，适合需要深度定制、灵活组合和替换核心模块的 Agent 产品。  
  
2）Pi：主打极简和可控。pi-ai 提供统一的多模型接口，pi-agent-core 提供轻量级 Agent Runtime，pi-durable 则进一步支持持久化执行、故障恢复、可插拔存储和执行环境（目前仍处于实验阶段）。  
  
3）如果还有别的好用的开源 Agent Harness，可以在评论区扔个名字出来😊