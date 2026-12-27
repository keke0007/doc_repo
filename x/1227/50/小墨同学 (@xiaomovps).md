---
author: "小墨同学"
handle: "@xiaomovps"
source: "https://x.com/xiaomovps/status/2135650508576878646"
date: 2026-11-18T08:05:38.000Z
type: tweet
likes: 88
reposts: 15
replies: 6
bookmarks: 166
views: 12017
---
# 小墨同学 (@xiaomovps)

为什么越来越多的 Harness 开始接入 Codemode 模式？  
  
今天我发现连 Grok Bot 都接入了，其实很多人都不理解它到底是干嘛的，有什么作用  
  
我这里就建议大家去看一下 Pi 联创 Armin 写的《What is Codemode》，这篇内容完整地讲了一下 Codemode 到底是个什么东西：  
  
[lucumr.pocoo.org/2026/10/6/code…](https://lucumr.pocoo.org/2026/10/6/codemode/)  
  
简单拿出文章里的三个重点讲一下：  
  
1、跑在“大脑”侧的编排层，补齐 Bash 短板  
  
Armin 把 Agent 拆成受信任的 Harness 大脑和沙盒里的执行双手，像调生图模型或轻量分类模型并发筛 100 条 GitHub Issue，靠 Bash 很难优雅串起来  
  
Codemode 是在 Harness 侧开一个无网无文件系统的 WASM QuickJS 沙盒，让模型直接写 JS 编排工具和内部接口  
  
2、先探路再并发批处理，把上下文垃圾挡在外面  
  
传统工具调用一问一答，大段原始数据全塞进上下文，Codemode 下模型常先探 5 到 10 条看清结构，再写一段 JS 并发跑完并本地过滤，只把干净结果交回主对话  
  
中间状态还能暂存在会话记录里供下轮读取，像 Grok Bot 刚上的 Code Mode 就是靠这套路子让复杂例程快 2 倍，省约 30% Token  
  
3、现阶段也还没到完美，有几个现实局限  
  
Armin 在文末也直说了眼下的坑，不少 MCP 服务端返回的不是规范 JSON，容易出现探 5 条正常，全量一跑就报错，如果服务端自己也套 Codemode 还会碰到 JS 套 JS 的双重转义  
  
另外这套模式目前对小模型和长任务持久化快照还不够友好，仍在继续打磨  
  
其实就是为了节约 Token 和做工程性优化，越来越多的 Harness 开始用上了这种设计模式，不管是 Pi、Claude Code 还是 Grok Bot 都用上了

![Image](<小墨同学%20(@xiaomovps).assets/image-01.jpg>)

> **小墨同学 (@xiaomovps)**
> 
> 最近 Claude Code 推出了 Code Mode，我第一时间想到的就是 Pi Agent 之前内置的 Codemode  
>   
> 两者的设计思路其实非常接近，都是让 Agent 通过 JavaScript 一次完成多个工具调用，而不是像以前一样，每执行一个工具，都要把结果返回给模型，再决定下一步 x.com/alin_zone/stat…
> 
> ![Image](<小墨同学%20(@xiaomovps).assets/image-02.jpg>)
> ![Image](<小墨同学%20(@xiaomovps).assets/image-03.jpg>)