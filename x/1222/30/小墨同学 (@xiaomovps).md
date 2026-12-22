---
author: "小墨同学"
handle: "@xiaomovps"
source: "https://x.com/xiaomovps/status/2134908531337998596"
date: 2026-12-20T08:24:02.000Z
type: tweet
likes: 69
reposts: 7
replies: 2
bookmarks: 84
views: 4533
---
# 小墨同学 (@xiaomovps)

现在硬件也被 AI 入侵了，从设计到打版全流程自动化🔥  
  
我在自己电脑上实测了 Kelvin 和 BetterSPICE 这两个开源项目，发现 AI 现在不光能搞定线路设计，连嘉立创全套的 PCB 打板文件都能直接导出来  
  
实测画完一块 ESP32-C3 USB-C 核心板，我觉得有三个很明显的优势：  
  
1、全流程打通而且极快  
  
Kelvin 是 Rust 写的 KiCad 10 工具，不用装 KiCad 本体就能拉立创商城料号和 3D 模型  
  
实测 20 个器件和 72 根飞线，3.8 秒全部布通，ERC 和 DRC 都是 0 错误，3 秒出 3D 图，一键打包嘉立创 Gerber、BOM 和贴片坐标表  
  
2、画板和电路仿真双向打通  
  
BetterSPICE 能直接导进 Kelvin 画的 KiCad 原理图验算，实测 5V 转 3.3V 和电源灯压降全对得上，也能反手导出嘉立创专业版 .epro2 工程继续改板  
  
3、开源加原生 MCP  
  
两个工具都开源且自带本地 MCP（kelvin mcp 和 bspice mcp），不用啃复杂 EDA 菜单，配进 AI 客户端丢需求就能跑，还会把图传回给模型自检  
  
用法也很简单：  
  
去 GitHub 下载 Kelvin 和 BetterSPICE，把两个本地 MCP 配进自己的 AI 客户端，直接丢需求让 AI 找立创料号并画板布线，再导进 BetterSPICE 验算电源轨就行  
  
不过实测下来有两件事一定要注意：  
  
软件检查全通过也千万别直接拿去打板，一定要自己看一遍 3D 图和铺铜，我这次测试里天线下面默认铺满了铜皮，直接做出来 Wi-Fi 信号会被挡得很厉害，芯片 3D 外壳还偏到了旁边的灯上，不看图根本发现不了  
  
另外 BetterSPICE 做防烧检测时要换成真实器件型号，不然显示安全可能只是压根没测，直接通电还是有烧板子的风险  
  
我是真没想到，现在 AI 能力都这么强了，我全部都是使用谷歌的模型去跑的，全程可能也就十几分钟，只是丢给了他一个需求，让他去画板做体检和检测，导板什么的都搞定了，你真不知道什么时候硬件也会被取代  
  
下面是我测试的两张图，可以看一下效果  
  
Kelvin：[github.com/hridaya423/kel…](https://github.com/hridaya423/kelvin)  
BetterSPICE：[github.com/arwidcool/Bett…](https://github.com/arwidcool/BetterSPICE)

![Image](<小墨同学%20(@xiaomovps).assets/image-01.jpg>)
![Image](<小墨同学%20(@xiaomovps).assets/image-02.jpg>)

> **小墨同学 (@xiaomovps)**
> 
> 零硬件基础老外在深圳 15 天，靠 Antigravity 做出一台铝合金硬件🔥  
>   
> HN 昨天火了一篇实录，法国老哥没画过 PCB 也没用过 CAD，怕在深圳用 Claude 封号，靠 Antigravity 加 Gemini 4 Neon 15 天做出一台墨水屏 CNC 铝合金空气监测仪，还把工具开源了  
>   
> 想自己复刻，照他这套“用什么做什么”的 4 x.com/xiaomovps/stat…
> 
> ![Image](<小墨同学%20(@xiaomovps).assets/image-03.jpg>)
> ![Image](<小墨同学%20(@xiaomovps).assets/image-04.jpg>)