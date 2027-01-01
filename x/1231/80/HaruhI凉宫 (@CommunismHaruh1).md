---
author: "HaruhI凉宫"
handle: "@CommunismHaruh1"
source: "https://x.com/CommunismHaruh1/status/2137220689853919315"
date: 2026-12-27T16:14:54.000Z
type: thread
likes: 228
reposts: 26
replies: 8
bookmarks: 148
views: 17869
---
# HaruhI凉宫 (@CommunismHaruh1)

模电课上如果老师问，电容从 100 nF 换成 300 nF，方波经过 RC 低通以后会变成什么样？  
  
我猜很多人能答出“充放电变慢了”。  
  
可要是让你把三条曲线画在一起，标出每条曲线在第一个上升沿后 0.1 毫秒的电压呢？  
  
GitHub 上有人把 LTspice 仿真做成了 Codex Skill。  
  
「LTspice Simulation v2」  
  
可以直接给它电路截图、传递函数或者设计要求，让它整理电路连接和元件参数，调用本地 LTspice 仿真，再把结果和你设定的指标逐项对照。  
  
我最喜欢的是它要求交付一个能在 LTspice 里继续改的 .asc 原理图文件，连仿真数据和日志也一起保留。  
  
拿它学电路有个很好玩的用法。先让 AI 把元件值改掉，藏住波形，自己猜一遍。再把仿真图打开，看看哪一步想岔了。  
  
配图是 ADI 官方的参数扫描示例，第二张同时改了电阻和电容。

![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-01.jpg>)
![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-02.jpg>)

---

项目地址👇  
[github.com/404elf/ltspice…](https://github.com/404elf/ltspice-codex-skill)  
  
让 Codex 按仓库说明配置本地 LTspice、Python 和 Weave。试试让它搭一阶 RC 低通，R 取 1 kΩ，C 分别取 100、200、300 nF，输入同一个方波，叠加三条输出波形并保留 .asc。  
  
图源  
[analog.com/en/resources/t…](https://analog.com/en/resources/technical-articles/ltspice-using-the-step-command-to-perform-repeated-analysis.html)

> ![Link card preview](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-03.jpg>)
> 
> 🔗 [**GitHub - 404elf/ltspice-codex-skill: 用于从自然语言生成、仿真并验证 LTspice 电路的独立 Codex Skill。**](https://t.co/p6lejX1n6u)
> 
> _From github.com_