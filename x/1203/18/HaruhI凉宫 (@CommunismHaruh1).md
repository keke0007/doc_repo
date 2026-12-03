---
author: "HaruhI凉宫"
handle: "@CommunismHaruh1"
source: "https://x.com/CommunismHaruh1/status/2128141522289991994"
date: 2026-12-02T14:57:32.000Z
type: thread
likes: 260
reposts: 43
replies: 6
bookmarks: 217
views: 8099
---
# HaruhI凉宫 (@CommunismHaruh1)

卧槽！现在居然能让AI直接读取电路原理图，然后根据硬件自动编写单片机程序了！  
  
GitHub上发现一个开源项目 ADtoKeil，将 Altium Designer 和 Keil 的开发流程通过 Agent Skills 串联了起来。  
  
给 Codex 或 Claude Code 装上这套 Skill，就能辅助完成：  
  
· Altium 电路原理图解析  
· PCB 网络与元器件连接分析  
· MCU 引脚与外设功能识别  
· 根据硬件电路编写嵌入式程序  
· Keil 工程自动编译  
· HEX 固件文件生成  
· 串口通信与运行日志分析  
  
最有意思的是，它不是让AI看着一张电路图猜测电路功能，而是直接读取工程文件中的网表、元器件引脚和实际连接关系，再根据这些数据编写程序。  
  
相当于打通了从硬件电路分析到嵌入式软件开发的工作流。  
  
以前做电赛，画完电路板还得对着原理图一点一点配置单片机引脚、编写驱动程序。  
  
现在这些工作都可以尝试交给AI辅助完成了。  
  
搞STM32、单片机、电子信息、自动化和电赛的朋友真的可以收藏一下。  
  
项目已开源，安装方式很简单  
👇

![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-01.jpg>)
![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-02.jpg>)
![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-03.jpg>)

---

懒人安装方法：  
  
直接把下面这段话发给你的 Codex 或 Claude Code：  
  
请读取并安装 [github.com/Tansuo2021/ADt…](https://github.com/Tansuo2021/ADtoKeil) 中的全部 Skills，按照 README 配置 Python、Altium 文件解析依赖及 Keil 开发环境，并完成安装验证。  
  
项目支持中文文档。

> ![Link card preview](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-04.jpg>)
> 
> 🔗 [**GitHub - Tansuo2021/ADtoKeil**](https://t.co/lAmo1QcNL4)
> 
> _From github.com_