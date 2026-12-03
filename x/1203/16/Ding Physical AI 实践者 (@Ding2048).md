---
author: "Ding | Physical AI 实践者"
handle: "@Ding2048"
source: "https://x.com/Ding2048/status/2128277783784853545"
date: 2026-12-02T23:58:59.000Z
type: thread
likes: 21
reposts: 3
replies: 7
bookmarks: 22
views: 824
---
# Ding | Physical AI 实践者 (@Ding2048)

好家伙！昨天那两篇 PLC 开源项目，其实是一套组合拳。  
  
OpenPLC v4 是底座：树莓派、ESP32、旧电脑装上 Runtime，就是一台能真跑的“软 PLC”。  
  
SemaPLC 是上面的 AI：你一句话说需求，它写 ST、编译、部署到 OpenPLC 上，还自己验证跑没跑对。  
  
合起来就是这么个流程：  
说人话 → 生成 ST → 编译部署 → 在 OpenPLC 上真跑 → 强制输入验证 → 梯形图和仿真实时看  
  
以前是两件事：先学梯形图、ST，再学怎么把程序装到硬件上跑。现在是一件事：说出你想让电机、传送带怎么动，剩下的交给这套组合。  
  
想练 PLC、学 ST、刚转行做工控的兄弟们，这两篇可以一起收藏了。最最关键的还是要动手实践。  
  
两篇原帖在首评👇

![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-01.jpg>)
![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-02.jpg>)

---

两篇原帖在这里：  
  
OpenPLC v4：  
  
SemaPLC：  
[x.com/ding2048/statu…](https://x.com/ding2048/status/2128128470408716791?a=j2bx8Isc7_f0vJkm2r0&s=46)  
  
两个开源项目都是 MIT 协议。动手玩起来吧！

> **Ding | Physical AI 实践者 (@Ding2048)**
> 
> 好家伙！家里吃灰的树莓派、ESP32，甚至一台旧电脑，现在都能变成一台 PLC 了！  
>   
> GitHub 上这个开源项目 OpenPLC v4，不用买几千块的真机硬件，就能让你练 PLC 编程。  
>   
> · 支持工业界标准的 IEC 61131-3，梯形图、结构化文本 ST、功能块图都能写  
> · 跑在树莓派、ESP32、旧电脑上，装个 Runtime
> 
> ![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-03.jpg>)
> ![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-04.jpg>)