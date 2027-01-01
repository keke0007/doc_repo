---
author: "allen Yue"
handle: "@aloneyue1988"
source: "https://x.com/aloneyue1988/status/2138658833933504563"
date: 2026-12-31T15:29:35.000Z
type: tweet
likes: 35
reposts: 5
replies: 4
bookmarks: 23
views: 1370
---
# allen Yue (@aloneyue1988)

机械工程师、CAE 仿真工程师、电子工程师和 PLC 工程师注意：AI 以前大多只能在旁边给建议，真正建模、划分网格、跑仿真、画 PCB，还是要工程师自己在软件里一步一步点。开发者 @GoGoFly23 做的 EngiAxis Connector，把 AI Agent 直接接进本机工程软件。工程师用自然语言说明目标和约束，Agent 在 SolidWorks、Creo、Abaqus、Ansys、KiCad、TIA Portal 等软件里执行，最后交回可以编辑、可以复核的原生工程文件。  
  
已经公开的实测案例有三个：  
  
1️⃣ 机械工程师做 CAD 建模和出图：@GoGoFly23 在 Antigravity 中安装 EngiAxis Connector 后，用一句话指令让 Creo 完成精密法兰式轴承座的全参数化三维建模，特征和参数可以在模型树里二次修改，并自动生成国标或 ISO 二维工程图和尺寸标注。另一次演示中，AI 在 Creo 13 里约 15 分钟搭出六自由度并联平台 ASTER-6X，共 8 个子装配、289 个零件实例，还对 583 对可能重叠的零件做干涉检查，发现并修正了 2 处干涉。  
2️⃣ 电子工程师做 EDA 设计：DeepSeek Harness 通过 EngiAxis Connector 接入嘉立创 EDA 专业版后，用一句提示词完成 5V 转 12V、0.8A Boost 升压电路的原理图、元器件摆放、PCB 走线和三维效果，并输出原生工程包、Gerber、钻孔文件和 BOM 物料清单。豆包接入 SolidWorks 后，也演示过一句话自动启动软件并生成渐开线齿轮。  
3️⃣ 仿真和自动化工程师连接 CAE 与 PLC：官方目录目前有 32 个工程工具适配器，其中 26 个已经可用、6 个还在计划中。CAE 方向覆盖网格、非线性有限元、CFD 流体、热分析、电磁和多体动力学；工业自动化方向覆盖 EPLAN、西门子博途 TIA Portal、WinCC HMI 和 Modbus 上位机。SolidWorks、Creo 属于直连方式，Abaqus、Ansys Workbench、HyperWorks 需要在软件内启用插件。一份许可证可以在同一台电脑的 6 个 AI 桌面客户端之间共用，包括 ChatGPT、Claude、Antigravity、WorkBuddy、豆包和 DeepSeek Harness。  
  
价格和入口：它不是免费开源软件，而是一次性买断的桌面许可证。官方当前首发价为 EDA 版 49 美元、工业自动化版 59 美元、CAD 版 79 美元、CAE 版 119 美元、CAD 加 CAE 加 EDA 三合一版 169 美元、全套版 199 美元，14 天内有兼容性退款保证。官方网站：[engiaxis.com](https://engiaxis.com) 价格页：[engiaxis.com/pricing/](https://engiaxis.com/pricing/) GitHub 分发仓库：[github.com/Cai-aa/EngiAxi…](https://github.com/Cai-aa/EngiAxis-Connector)  
  
适合已经有正版工程软件、想让 AI 真正操作本机 CAD、CAE、EDA 或 PLC 工具的工程师。提醒三点：第一，工程软件许可证、AI 桌面订阅和模型 API 费用都不包含在内，要另外付，标价也不含结算时计算的税费；第二，6 个计划中适配器没有保证发布日期，购买前先确认自己的软件和版本是否在 26 个可用名单里；第三，现有案例主要来自开发者和公开演示，复杂装配、真实设计变更、仿真收敛、高速多层 PCB 的可靠性还没有被独立长期验证。官网也明确写了，AI 交回的模型、仿真、PCB 和 PLC 程序不能直接投产，必须由合格工程师复核并签字确认。  
  
#机械工程师 #CAD #CAE #EDA #PLC #AI工具

> ![Link card preview](<allen%20Yue%20(@aloneyue1988).assets/image-01.jpg>)
> 
> 🔗 [**EngiAxis Connector · Agent Replay — AI for CAD · CAE · EDA · PLC**](https://t.co/fWDd6lpUFr)
> 
> EngiAxis Connector connects AI Agents to your engineering software for CAD modeling, CAE simulation, EDA design, and PLC automation — with engineers reviewing and signing off.
> 
> _From engiaxis.com_