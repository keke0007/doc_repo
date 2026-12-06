---
author: "robotbird"
handle: "@robotbird01"
source: "https://x.com/robotbird01/status/2128525463580717487"
date: 2026-12-03T12:45:23.000Z
type: tweet
likes: 15
reposts: 3
replies: 3
bookmarks: 21
views: 3972
---
# robotbird (@robotbird01)

Pi 1.8.0 发布，我的开源项目 piwork 主分支也已同步升级底层 Pi Agent 至 1.8.0。  
  
这次 Pi 更新主要有几项值得关注：  
  
MCP 新增 2026-07-28 无状态协议支持，可在 mcp.json 中指定协议版本，并提供 JSON Schema，让编辑器支持配置补全与错误检查。  
  
本地模型方面，llama.cpp 自动加载模式现在能列出缓存及指定目录中尚未加载的模型，选择后在首次请求时自动加载。  
  
Codemode 生图新增 OpenRouter /images 接口支持；扩展可通过 pi.appendUsage() 补记子代理等调用的用量，纳入会话费用统计。  
  
piwork 本次同步更新了核心依赖、Docker 沙箱中的 Pi CLI，以及 DeepSeek、通义和智谱插件的相关依赖。  
  
piwork 是基于 Pi Agent 构建的开源团队 AI 工作空间，支持多用户对话、技能管理、沙箱执行、项目空间和定时任务。欢迎体验与反馈。  
  
项目地址：[github.com/robotbird/piwo…](http://github.com/robotbird/piwork)

> **Pi Changelog (@PiChangelog)**
> 
> Pi v1.8.0 is out!  
>   
> Highlights:  
> - MCP 2026-07-28 stateless revision support, with mcp.json protocol field and published JSON schema  
> - Three breaking changes to getShellConfig(), https://SessionManager.open(), and the OpenRouter image API identifier  
> - /model lists unloaded llama.cpp
> 
> ![Image](<robotbird%20(@robotbird01).assets/image-01.jpg>)