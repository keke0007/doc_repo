---
author: "九原客"
handle: "@9hills"
source: "https://x.com/9hills/status/2131401565445799971"
date: 2026-12-11T14:51:47.000Z
type: thread
likes: 98
reposts: 13
replies: 13
bookmarks: 143
views: 9585
---
# 九原客 (@9hills)

分享 ADE 中项目的 AGENTS.md（全局的见上贴），主要是声明用什么harness、模型、如何划分 subagent。  
  
尤其是 Pi 特别适合在 ADE中使用，因为它自身没有subagent等编排工具，干扰最小可以完全用 ADE 自身的机制。  
  
这里的ADE是Zeron，你用 Orca就改成 Orca。模型系列定义可以提前记录几套。  
  
顺便我让 gemini把 agy 的 swarm skill做了一个通用版本，可以直接融入进来。

![Image](<九原客%20(@9hills).assets/image-01.jpg>)

---

[gist.github.com/ninehills/4bf1…](https://gist.github.com/ninehills/4bf1f789c3ad6a45c5bba7db495ec302)  
  
简单的 swarm skill，你也可以改成固定 Agent Session 模式，就是固定三四个 Session。

> ![Link card preview](<九原客%20(@9hills).assets/image-02.png>)
> 
> 🔗 [**universal-swarm**](https://t.co/wIOdXD0nkC)
> 
> _From gist.github.com_