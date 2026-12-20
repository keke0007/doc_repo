---
author: "Pei"
handle: "@XiaotiaoWang"
source: "https://x.com/XiaotiaoWang/status/2130852807268053022"
date: 2026-12-10T02:31:13.000Z
type: tweet
likes: 20
reposts: 3
replies: 22
bookmarks: 18
views: 3494
---
# Pei (@XiaotiaoWang)

很多人刚接触 MCP 时恨不得把浏览器、数据库、日历、笔记、GitHub、Slack 二十几个服务一股脑全挂进 Agent，结果发现不仅账单暴涨，AI 还变得越来越蠢、经常调错工具。  
  
1、每个 MCP 工具都在偷吃你的常驻上下文  
一个 MCP Server 动辄暴露 15–30 个工具，每个工具都有一大段 JSON Schema 参数说明。挂 20 个服务，你还没发第一句话，系统提示词就已经被塞进 25,000–40,000 Token 的工具说明书！  
每轮对话都要重复为这些你根本用不到的工具付钱，更致命的是几十个长得差不多的工具名直接把模型注意力彻底稀释了。  
  
2、2026 年的正确解法：Tool Search 延迟按需加载 + CLI 收敛  
  
1、常驻只留 3–5 个最高频核心工具，其余长尾工具放进检索目录，用到时先搜工具名再按需加载定义；  
  
2、能用一条本机命令行解决的事，直接让 Agent 走终端调 CLI 并按需看帮助文档，别为了两三个简单接口单独挂一整个常驻 MCP 服务。  
  
实测把非必要常驻 MCP 清理掉之后，单次任务输入 Token 直接砍掉 65%，工具选错率几乎归零。