---
author: "Ding | Physical AI 实践者"
handle: "@Ding2048"
source: "https://x.com/Ding2048/status/2128754075051393380"
date: 2026-12-04T07:31:36.000Z
type: thread
likes: 51
reposts: 10
replies: 8
bookmarks: 41
views: 1840
---
# Ding | Physical AI 实践者 (@Ding2048)

好家伙！做个上位机画面，不用买组态软件了！  
  
GitHub 上一个开源项目 FUXA，免费的网页版 SCADA / HMI，浏览器打开就能做监控画面。  
  
· 拖控件、画管路、绑变量，仪表盘、曲线、报警表都有  
· 接 Modbus、OPC UA、西门子 S7、MQTT、BACnet、EtherNet/IP，6 种协议一次接齐  
· 自带历史数据库，SQLite / InfluxDB，曲线和报警随时能翻出来看  
· Docker 一行就起，树莓派、旧电脑、Linux、Windows 都能跑  
  
最有意思的是，它不是给你一张静态的效果图，而是真连设备、真读数据、真报警——变量一变，画面跟着变。  
  
以前做个上位机画面，得装组态软件、买授权、按点数收费。现在浏览器打开 localhost:1881，就能先把画面搭起来。  
  
搞工控、PLC、自动化，做上位机和监控的，都可以收藏一下。  
  
项目已开源，懒人上手方法在首评👇

![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-01.jpg>)
![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-02.jpg>)

---

懒人上手方法：  
  
直接把下面这段话发给你的 Claude Code、Codex 或 Antigravity：  
  
请读取 [github.com/frangoteam/FUXA](https://github.com/frangoteam/FUXA) 的 README，按 Docker 方式在本机装好，docker run -d -p 1881:1881 frangoteam/fuxa:latest，打开 localhost:1881，搭一个带仪表盘、曲线和报警表的监控画面，接上一个 Modbus 模拟设备，确认数据能实时显示、历史能存下来。

> ![Link card preview](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-03.jpg>)
> 
> 🔗 [**GitHub - frangoteam/FUXA: Web-based Process Visualization (SCADA/HMI/Dashboard) software**](https://t.co/Bj8m0mXGyC)
> 
> _From github.com_