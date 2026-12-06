---
author: "HaruhI凉宫"
handle: "@CommunismHaruh1"
source: "https://x.com/CommunismHaruh1/status/2128827212845789640"
date: 2026-12-04T12:22:13.000Z
type: thread
likes: 327
reposts: 37
replies: 14
bookmarks: 268
views: 12108
---
# HaruhI凉宫 (@CommunismHaruh1)

卧槽！现在连PCB电路板的每一根走线，都能让AI直接分析了！  
  
之前分享的Multisim和Logisim反响不错，今天继续挖到了一个更硬核的项目。  
  
这次是Seeed Studio开源的KiCad MCP Server。  
  
它能让Claude Code等AI Agent直接接入KiCad，把原理图分析、PCB检查和电气验证串联起来。  
  
· 原理图元器件自动识别  
· PCB走线与网络连接分析  
· 引脚级电路连接追踪  
· ERC电气规则检查  
· DRC PCB设计规则检查  
· 差分信号与信号完整性分析  
· 电源完整性与接地覆盖分析  
· 21,000+经过验证的电子元器件检索  
· Gerber生产文件导出  
· STM32设备树与硬件测试代码生成  
  
最有意思的是，它不仅能看懂PCB上有哪些元器件，还能通过Netlist追踪具体引脚之间的连接关系。  
  
比如你可以直接问AI：  
  
这块板子上的STM32，I2C_SDA究竟连接到了哪些引脚？  
  
USB差分信号有没有长度匹配问题？  
  
电源网络的地平面覆盖是否合理？  
  
它可以调用KiCad自身的ERC、DRC工具进行检查，而不是仅凭AI看图猜测电路有没有问题。  
  
开发者甚至接入了一个超过21,000种元器件的开放器件库，可以搜索元器件并下载对应的封装、符号和3D模型。  
  
从Multisim模拟电路仿真，到Logisim数字逻辑设计，再到现在的KiCad PCB分析。  
  
感觉AI Agent正在逐渐打通整个电子设计自动化（EDA）工作流。  
  
搞电子信息、集成电路、自动化和嵌入式开发的朋友真的可以收藏一下！  
  
项目已开源，安装方式很简单👇

![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-01.jpg>)
![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-02.jpg>)
![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-03.jpg>)

---

懒人安装方法：  
  
直接把下面这段话发给你的Codex或Claude Code：  
  
请读取并安装[github.com/Seeed-Studio/k…](https://github.com/Seeed-Studio/kicad-mcp-server)，按照README配置KiCad MCP Server，优先使用KiCad自带Python环境安装，确保pcbnew模块正常工作。  
  
安装完成后，使用测试工程验证原理图分析、Netlist连接追踪、ERC/DRC检查和PCB统计功能。  
  
需要KiCad 8.0及以上版本，推荐KiCad 9或10。  
  
MIT开源协议。

> ![Link card preview](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-04.jpg>)
> 
> 🔗 [**GitHub - Seeed-Studio/kicad-mcp-server:  MCP server for KiCad EDA - Analyze schematics & PCBs,...**](https://t.co/H206LgkHpQ)
> 
> _From t.co_