---
author: "Ding | Physical AI 实践者"
handle: "@Ding2048"
source: "https://x.com/Ding2048/status/2129195517611815011"
date: 2026-12-05T12:45:44.000Z
type: thread
likes: 18
reposts: 2
replies: 7
bookmarks: 21
views: 985
---
# Ding | Physical AI 实践者 (@Ding2048)

好家伙！做个工业数据流，不用写代码了！  
  
GitHub 上这个开源项目 Node-RED，低代码流编辑器，拖节点、连线就能把数据从设备一路送到屏幕上。  
  
· 一条能跑的流程：inject 定时触发 → switch 判断 → debug 实时看  
· 一个能接设备的网关：MQTT、HTTP、串口，PLC、传感器、API 都接得上  
· 一套能复用的流程：流程库里几千个现成例子，改改就能用  
· 一个浏览器里的编辑器：不用装 IDE，打开 localhost:1880 就能搭  
  
最有意思的是，它不是给你画一张看起来像自动化的流程图，而是真接设备、真跑数据、真出结果——点一下 Deploy，数据马上就开始流。  
  
以前想做个采集、报警、联动，得先写一堆胶水代码。现在拖几个节点、连几根线，先把流程跑起来。  
  
搞工控、PLC、自动化，做数据采集和上位机的，都可以收藏一下。  
  
项目已开源，懒人上手方法在首评👇

![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-01.jpg>)
![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-02.jpg>)

---

懒人上手方法：  
  
直接把下面这段话发给你的 Claude Code、Codex 或 Antigravity：  
  
请读取 [github.com/node-red/node-…](https://github.com/node-red/node-red) 的 README，按 Quick Start 在本机装好 Node-RED，sudo npm install -g --unsafe-perm node-red，运行 node-red，打开 localhost:1880，搭一条 inject → switch → debug 的流程，点 Deploy，确认 debug 面板能实时看到数据。  
  
Apache-2.0 开源协议。注意：低代码不等于全不用写，自定义节点、真设备接入还得动手；它也不是 PLC 替代品，控制逻辑还在 PLC 里跑。

> ![Link card preview](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-03.jpg>)
> 
> 🔗 [**GitHub - node-red/node-red: Low-code programming for event-driven applications**](https://t.co/4ZMUJpIc7j)
> 
> _From github.com_