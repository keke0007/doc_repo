---
author: "Ding | Physical AI 实践者"
handle: "@Ding2048"
source: "https://x.com/Ding2048/status/2128370329391423618"
date: 2026-12-03T06:06:44.000Z
type: thread
likes: 13
reposts: 2
replies: 2
bookmarks: 10
views: 566
---
# Ding | Physical AI 实践者 (@Ding2048)

好家伙！现在 AI 想读你们厂的设备，不用每种协议单独对接了！  
  
GitHub 上一个开源项目 IndustriConnect，10 个 MCP 服务器，一个协议一个，让 AI 直接用 MCP 去读设备。  
  
· Modbus、OPC UA、西门子 S7、PROFINET、EtherCAT、EtherNet/IP、MQTT 全在里面，10 种协议一次接齐  
· 每个协议都带模拟设备，不用真 PLC 也能跑  
· 一个网页控制台，几个协议一起看，工具调用和结果都列出来  
· 每个工具返回的格式都一样，读到的数据一眼能看懂  
  
最有意思的是，它不是让 AI 猜设备在说什么，而是真按工业协议去读：先看数据，不动设备。  
  
以前 AI 想进工厂，第一步就被协议卡住了：Modbus 一套，S7 一套，OPC UA 又一套。现在接一个 MCP 服务器，AI 就能直接问设备要数据。  
  
搞工控、PLC、自动化，想让 AI 先读数据再动手的，都可以收藏一下。  
  
项目已开源，懒人上手方法在首评👇

![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-01.jpg>)
![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-02.jpg>)

---

懒人上手方法：  
  
直接把下面这段话发给你的 Claude Code、Codex 或 Antigravity：  
  
请读取 [github.com/IndustriAgents…](https://github.com/IndustriAgents/IndustriConnect) 的 README，按 Quick Start 用 git clone --recurse-submodules 拉下来，先把 Modbus 的模拟设备跑起来，再接上 MCP 服务器，确认 AI 能读到模拟设备的寄存器数据。

> ![Link card preview](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-03.jpg>)
> 
> 🔗 [**GitHub - IndustriAgents/IndustriConnect: Connect any device to AI Agents (Claude, codex etc.) via...**](https://t.co/N0inwDI8q6)
> 
> _From github.com_

---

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

![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-04.jpg>)
![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-05.jpg>)