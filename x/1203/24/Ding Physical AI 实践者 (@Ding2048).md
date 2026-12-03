---
author: "Ding | Physical AI 实践者"
handle: "@Ding2048"
source: "https://x.com/Ding2048/status/2128128470408716791"
date: 2026-12-02T14:05:40.000Z
type: thread
likes: 72
reposts: 12
replies: 8
bookmarks: 71
views: 2909
---
# Ding | Physical AI 实践者 (@Ding2048)

好家伙！现在连 PLC 编程都有 AI Agent 了！  
  
GitHub 上发现一个美的做的开源项目 SemaPLC，给 AI 装上这套工具，就能让它用一句话写 PLC 程序，还自己验证跑没跑对。  
  
· 一句话说需求，生成 IEC 61131-3 的 ST 程序  
· 编译、部署到 OpenPLC Runtime v4 上真跑起来  
· 强制输入、追踪变量，验证定时器、状态机是不是真按你说的在跑  
· 生成的 ST 还能转成梯形图，变量值实时看  
· 传送带、电梯这些过程仿真，跑起来就有画面  
  
最有意思的是，它不是只给你一段看起来能跑的代码，而是真的部署、真的跑、真的验。编译过了不算，行为不对它自己会去修。  
  
以前写 ST，改一行、编译、下载、再上机测，循环一圈半天没了。现在直接告诉 AI 想让电机怎么动、想让传送带怎么分拣，就能让它先把一稿跑出来给你看。  
  
搞工控、PLC、自动化，学生、刚转行的软件工程师，都可以收藏一下。  
  
项目已开源，懒人上手方法在首评👇

![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-01.jpg>)
![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-02.jpg>)

---

懒人上手方法：  
  
直接把下面这段话发给你的 Claude Code、Codex 或 Antigravity：  
  
请读取 [github.com/midea-ai/SemaP…](https://github.com/midea-ai/SemaPLC) 的 README，按 Quick Start 在本机装好，跑一次传送带分拣或电梯仿真，确认 ST 能编译、能部署、能验证。

> ![Link card preview](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-03.jpg>)
> 
> 🔗 [**GitHub - midea-ai/SemaPLC: SemaPLC is an open-source agentic IDE for generation, verification, and...**](https://t.co/hzQe0gt5jP)
> 
> _From github.com_

---

OpenPLC 环境搭建看这里：

> **Ding | Physical AI 实践者 (@Ding2048)**
> 
> 好家伙！家里吃灰的树莓派、ESP32，甚至一台旧电脑，现在都能变成一台 PLC 了！  
>   
> GitHub 上这个开源项目 OpenPLC v4，不用买几千块的真机硬件，就能让你练 PLC 编程。  
>   
> · 支持工业界标准的 IEC 61131-3，梯形图、结构化文本 ST、功能块图都能写  
> · 跑在树莓派、ESP32、旧电脑上，装个 Runtime
> 
> ![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-04.jpg>)
> ![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-05.jpg>)