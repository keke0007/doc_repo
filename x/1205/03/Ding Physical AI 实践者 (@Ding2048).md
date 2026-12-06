---
author: "Ding | Physical AI 实践者"
handle: "@Ding2048"
source: "https://x.com/Ding2048/status/2129007609072239070"
date: 2026-12-05T00:19:03.000Z
type: thread
likes: 28
reposts: 6
replies: 7
bookmarks: 30
views: 1504
---
# Ding | Physical AI 实践者 (@Ding2048)

好家伙！一个库，连遍主流 PLC！  
  
Apache 基金会出的开源项目 PLC4X，目标就一句话：用一套统一的办法，跟任意品牌的 PLC 说话。  
  
· 一套统一的读数代码，S7、Modbus、EtherNet/IP、OPC UA 都能接  
· 换个品牌不用重写，改个连接地址就行  
· 读到的变量值，直接拿去做监控、做采集、接 Kafka / NiFi  
· 定时采集工具 Scraper 现成的，数据按时来，不用自己轮询  
  
最有意思的是，它不是给你个“万能驱动”的概念图，而是真按各家协议去连：S7 真连、Modbus 真读、值真能回来。  
  
以前想接三家 PLC，得找三个驱动、写三套胶水代码。现在一套 API，连接串里换个协议名，剩下的写法都一样。  
  
搞工控、PLC、设备联网，做数据采集和上位机集成的，都可以收藏一下。  
  
项目已开源，懒人上手方法在首评👇

![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-01.jpg>)

---

懒人上手方法：  
  
直接把下面这段话发给你的 Claude Code、Codex 或 Antigravity：  
  
请读取 [github.com/apache/plc4x](https://github.com/apache/plc4x) 的 README 和 PLC4J 入门文档，在本机装好 Java 21+，用 ./mvnw -P with-java install 编好 PLC4J，跑一次 plc4j/examples 里的示例，连上一个 S7 或 Modbus 模拟设备，读一个变量回来，确认值能读到。

> ![Link card preview](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-02.jpg>)
> 
> 🔗 [**GitHub - apache/plc4x: PLC4X The Industrial IoT adapter**](https://t.co/hEQhJn740f)
> 
> _From github.com_