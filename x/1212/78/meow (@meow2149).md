---
author: "meow"
handle: "@meow2149"
source: "https://x.com/meow2149/status/2129712496705458261"
date: 2026-12-06T23:00:02.000Z
type: thread
likes: 58
reposts: 8
replies: 15
bookmarks: 65
views: 5106
---
# meow (@meow2149)

分享一个刚刚开源的 Coding Agent 记忆管理工具 Harbor，可以让不同的 Agent 共享开发经验、项目规范和行为约束，减少重复犯错  
  
Harbor 通过 Hooks 和 MCP 接入 Claude Code、Codex、Cursor 和 GitHub Copilot CLI，底层采用 PostgreSQL 存储，结合关键词检索、本地 Embedding 模型和 RRF 实现混合检索  
  
几个比较有意思的设计  
  
▸ 经验沉淀  
将 Agent 在开发过程中积累的经验、踩过的坑和项目规范提炼为规则，经人工确认后供后续会话使用，也支持导入已有的 CLAUDE.md 和 AGENTS.md  
  
▸ 按需检索  
根据当前任务动态检索并注入相关规则，没有匹配的内容就不进行注入，减少大量无关规则带来的上下文开销  
  
▸ 记忆治理  
支持规则去重、冲突检测和历史版本恢复，还会定期对长期未使用的规则进行衰减，并支持自动淘汰，避免错误或过时的记忆不断积累  
  
▸ 行为约束  
通过 Hooks 在工具调用前检查操作，提供观察、审批和拦截三种模式，比如禁止 Agent 强制推送代码或重置数据库，而不只是通过提示词提醒 Agent  
  
▸ 跨 Agent 共享  
在 Claude Code 中积累的开发经验，切换到 Codex 或 Cursor 后也能继续使用，不用再为不同的 Agent 分别维护一套规则  
  
Harbor 还提供了 CLI 和本地 Web 管理界面，核心功能无需额外配置 AI API Key，支持 macOS 和 Linux，也可以通过 Docker 部署  
  
项目采用 MIT 协议，免费开源，本地运行且无需注册账号，对 Agent 长期记忆和 Harness 架构设计感兴趣的朋友可以研究一下它的实现 [x.com/gethrbr/status…](https://x.com/gethrbr/status/2129497402470191188/video/1)

![🎥 Video](<meow%20(@meow2149).assets/image-01.jpg>)

---

项目官网  
[gethrbr.com](https://gethrbr.com)  
  
GitHub  
[github.com/gethrbr/harbor](https://github.com/gethrbr/harbor)

> 🔗 [**Harbor: Manage your AI agents’ memory from one place.**](https://t.co/veg5kT72wi)
> 
> Harbor is free and open source. It runs on your machine, with no account and no cloud, keeps what your coding agents learn, and hands each one the rules that fit.
> 
> _From gethrbr.com_