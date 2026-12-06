---
author: "Ding | Physical AI 实践者"
handle: "@Ding2048"
source: "https://x.com/Ding2048/status/2128460621415059858"
date: 2026-12-03T12:05:31.000Z
type: thread
likes: 19
reposts: 1
replies: 8
bookmarks: 18
views: 1115
---
# Ding | Physical AI 实践者 (@Ding2048)

好家伙！现在换台机器人，不用把程序重写一遍了！  
  
GitHub 上一个开源项目 SRCI，给 PLC 装上这套库，就能用一套话指挥不同品牌的机器人。  
  
· 一套统一的命令，PLC 发命令、机器人执行，命令、参数、回应都统一  
· Jaka、安川、史陶比尔、KUKA、Fanuc，5 个品牌的机器人都已经测过  
· CODESYS 和 TwinCAT 都能用，还给了 PLCopen XML，能导入不同的 PLC IDE  
· 库源码没编译，看得见摸得着，照着 SRCI 规范 V1.5（2025 年 1 月）写的  
  
最有意思的是，它不是给你一张各家机器人语言对照表，而是真按 PROFIBUS / PI 的 SRCI 规范实现的一套接口——上面那套程序不用换，底下换机器人照样跑。  
  
以前换个机器人品牌，程序基本重写一遍。现在同一套命令，换台机器人接着用。  
  
搞机器人集成、PLC、自动化，现场换过机器人品牌的，都可以收藏一下。  
  
项目已开源，懒人上手方法在首评👇

![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-01.jpg>)
![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-02.jpg>)

---

懒人上手方法：  
  
直接把下面这段话发给你的 Claude Code、Codex 或 Antigravity：  
  
请读取 [github.com/beslst/SRCI](https://github.com/beslst/SRCI) 的 README，按说明在 CODESYS 或 TwinCAT 里导入这个库，跑一次仓库 Example 里的示例，确认命令、参数、回应能按 SRCI 规范 V1.5 走通。

> ![Link card preview](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-03.jpg>)
> 
> 🔗 [**GitHub - beslst/SRCI: Standard Robot Command Interface : IEC61131-3 Library for Codesys + TwinCat**](https://t.co/CBRh2Nref8)
> 
> _From github.com_