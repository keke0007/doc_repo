---
author: "HaruhI凉宫"
handle: "@CommunismHaruh1"
source: "https://x.com/CommunismHaruh1/status/2127799409719316766"
date: 2026-12-01T16:18:06.000Z
type: thread
likes: 314
reposts: 49
replies: 11
bookmarks: 263
views: 11817
---
# HaruhI凉宫 (@CommunismHaruh1)

卧槽！现在给Codex一段需求描述，连STM32单片机程序、引脚分配表和接线表都能一起生成了？！  
  
刚发现一个专门针对STM32嵌入式开发的开源Skill。  
  
学过单片机的朋友应该都知道，有时候代码写了半天，最后发现是某个引脚或者定时器配置错了😭  
  
而这个Skill可以让Codex辅助完成：  
  
· STM32外设驱动开发  
· GPIO、UART、ADC、PWM配置  
· I2C、SPI及DMA开发  
· FreeRTOS多任务程序设计  
· 电机控制及传感器数据采集  
· OLED屏幕显示程序  
· 自动生成引脚分配表及硬件接线表  
· 检查引脚冲突及重复中断定义  
  
最有意思的是，这个项目并不是简单地给AI塞一份STM32开发教程。  
  
作者专门整理了31篇领域知识文档和92条实测避坑经验，还编写了独立的代码检查器，并引入真正的ARM-GCC编译测试。  
  
比如你想做一个STM32环境监测装置，告诉Codex你的芯片型号、传感器及显示需求，它就可以辅助生成对应的程序、接线方案和烧录说明。  
  
同时支持标准库、HAL库、裸机开发及FreeRTOS。  
  
前几天还是PCB、FPGA和模拟电路仿真，现在连嵌入式开发也来了🤣  
  
以后是不是可以让AI辅助完成从电路板设计到单片机程序开发的一整套流程了？  
  
搞电赛、电子工程、嵌入式和机器人的朋友强烈建议收藏！  
  
MIT协议开源，支持Codex、Claude Code及DeepSeek Harness。  
  
安装方式非常简单  
👇

![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-01.jpg>)
![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-02.jpg>)
![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-03.jpg>)

---

懒人安装方法：  
  
直接将下面的GitHub链接扔给Codex，让它帮你完成Skill安装。  
  
[github.com/wdcjx/Embedded…](https://github.com/wdcjx/Embedded-programming)  
  
也可以在终端执行：  
  
npx skills add wdcjx/Embedded-programming  
  
安装后即可尝试描述你的STM32开发需求。  
  
支持STM32F1、F4系列，其他系列的兼容性需要进一步验证。最终程序仍需在实际硬件上进行烧录及联调。

> ![Link card preview](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-04.jpg>)
> 
> 🔗 [**GitHub - wdcjx/Embedded-programming: 面向 AI Agent 的 STM32 开发技能：SPL/HAL × 裸机/FreeRTOS 四轨代码生成，带引脚分配表...**](https://t.co/WJfYzMXJI3)
> 
> _From github.com_

---

STM32 meets AI agents!  
  
An open-source Agent Skill for embedded firmware development, covering HAL, SPL, FreeRTOS, peripheral drivers, pin allocation, wiring tables and static validation.  
  
31 knowledge documents, 92 lessons from real projects, and ARM-GCC compilation tests.  
  
MIT licensed.

> ![Link card preview](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-04.jpg>)
> 
> 🔗 [**GitHub - wdcjx/Embedded-programming: 面向 AI Agent 的 STM32 开发技能：SPL/HAL × 裸机/FreeRTOS 四轨代码生成，带引脚分配表...**](https://t.co/FAQUyVRlU6)
> 
> _From github.com_