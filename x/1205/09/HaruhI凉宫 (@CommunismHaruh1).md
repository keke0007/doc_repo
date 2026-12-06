---
author: "HaruhI凉宫"
handle: "@CommunismHaruh1"
source: "https://x.com/CommunismHaruh1/status/2128853485974323591"
date: 2026-12-04T14:06:37.000Z
type: thread
likes: 65
reposts: 9
replies: 6
bookmarks: 59
views: 2643
---
# HaruhI凉宫 (@CommunismHaruh1)

卧槽！现在把模电实验指导书的PDF扔给AI，居然就能让它尝试直接操作OrCAD画电路图，并调用PSpice进行仿真了！  
  
刚在GitHub上挖到一个宝藏项目orcad-mcp，目前居然才2颗Star！  
  
开发者同时封装了MCP和Agent Skill，可以辅助完成：  
  
· OrCAD原理图自动绘制  
· 电路元器件放置与连线  
· 元件属性及参数修改  
· 电路引脚连接检查  
· PSpice直流工作点分析  
· 瞬态及交流仿真  
· 电压与电流波形分析  
· PCB封装属性批量修改  
· 原生.dsn工程保存  
· 原理图与仿真波形PDF导出  
  
最让我感兴趣的是，底层直接调用OrCAD官方的Tcl/Tk和COM自动化接口，不需要破解软件。  
  
开发者还专门设计了安静模式，尽可能避免AI操作时抢占鼠标和窗口焦点。  
  
仓库中甚至提供了一个三极管共射极放大电路的完整实战案例。  
  
目标静态集电极电流：2.5mA  
实际仿真结果：2.51mA  
带载电压增益：约81倍  
  
而且导出的电路图和波形都是软件自身生成的，不是AI用Python画几条曲线糊弄你。  
  
从Multisim、Logisim、KiCad、STM32，到现在的OrCAD和PSpice……  
  
感觉电子信息专业的AI工具箱快要凑齐了喵！  
  
项目已开源，安装方式很简单  
👇

![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-01.jpg>)
![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-02.jpg>)
![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-03.jpg>)

---

懒人安装方法：  
  
直接把下面这段话发给你的Codex或Claude Code：  
  
请读取并安装[github.com/wbz2006/orcad-…](https://github.com/wbz2006/orcad-mcp)中的MCP及orcad-automate Skill，按照README配置本机OrCAD环境，并使用仓库提供的BJT共射极放大电路案例完成绘图、仿真和导出验证。  
  
MIT开源协议，作者已验证OrCAD 16.6 Lite，支持Windows 10/11，需要Python 3.10及以上版本。

> ![Link card preview](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-04.jpg>)
> 
> 🔗 [**GitHub - wbz2006/orcad-mcp: MCP server that lets AI coding agents directly draw schematics and run...**](https://t.co/ro37Avg2i4)
> 
> _From github.com_