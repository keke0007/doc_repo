---
author: "Ding | Physical AI 实践者"
handle: "@Ding2048"
source: "https://x.com/Ding2048/status/2131732318620471503"
date: 2026-12-12T12:46:05.000Z
type: thread
---
# Ding | Physical AI 实践者 (@Ding2048)

好家伙！光伏加储能，现场那套能量管理不用自己从头搭了！  
  
GitHub 上这个开源项目 OpenEMS，能源管理系统，Edge 在现场接设备、采数据、跑控制，UI 实时看，Backend 聚合多站点。  
  
· 一份接好的设备清单：光伏逆变器、储能、充电桩、热泵、电表，Modbus / MQTT 一接就有数  
· 一套跑起来的控制策略：削峰填谷、分时电价充电，光伏余电先存、后卖  
· 一个实时看的界面：发电多少、用电多少、电池还剩多少，打开就能看  
· 一份多站点聚合监控：Backend 一收，几个场站的数放一块看  
  
最有意思的是，它不是给你一段看起来能管能量的代码，而是真接设备、真采数据、真跑控制——Edge 一装，光伏发多少电、电池充多少、充电桩什么时候充，策略真在现场跑。  
  
以前想做光伏加储能，得自己接设备、自己写采集、自己搭控制和界面。现在装个 OpenEMS，Modbus、MQTT、HTTP、M-Bus 这些常用工业协议驱动都是现成的，只要现场设备能符合标准协议就能接进来，控制框架、UI 和后台也都配齐了。  
  
它管的是能量，不直接控制产线设备，别当成 PLC 编程软件；Java 栈（OSGi）部署比 Python 工具重一点，先在测试环境跑顺了。要用到实际项目中，必须经过充分验证测试。  
  
搞工业控制、电气、能源管理，做光伏、储能、充电桩的工程师，都可以收藏一下。  
  
项目已开源，懒人上手方法在首评👇

![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-01.jpg>)
![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-02.png>)
![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-03.jpg>)

---

懒人上手方法：  
  
直接把下面这段话发给你的 Claude Code、Codex 或 Antigravity：  
  
请读取 [github.com/OpenEMS/openems](https://github.com/OpenEMS/openems) 的 README，按 Getting Started 在本机装好 OpenEMS（Java + Gradle，按文档跑 Edge 和 UI），先跑一次模拟器配置，确认 UI 里发电、用电、储能的数据能出来，控制策略能跑起来。  
  
AGPL-3.0 开源协议。注意：Java 栈（OSGi），部署比 Python 工具重；商用托管前先理清 AGPL 边界。

> ![Link card preview](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-04.jpg>)
> 
> 🔗 [**GitHub - OpenEMS/openems: OpenEMS - Open Source Energy Management System**](https://t.co/7sbBu6tLZz)
> 
> _From github.com_