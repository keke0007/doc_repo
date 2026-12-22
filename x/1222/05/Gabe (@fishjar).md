---
author: "Gabe"
handle: "@fishjar"
source: "https://x.com/fishjar/status/2135290015475503377"
date: 2026-12-22T04:04:04.000Z
type: thread
likes: 116
reposts: 18
replies: 10
bookmarks: 132
views: 9936
---
# Gabe (@fishjar)

ESP32 最近是捅了通信行业的马蜂窝吗？  
  
短短几天，接连出现了三个开源项目：  
  
NoModem：把 ESP32-S3 变成一部 4G 终端。  
ChipCell：把 ESP32-S31 变成一座微型 4G 基站。  
newmodem：把 ESP32-S3 变成一部 5G NR 终端。  
  
************： 把 ESP32-S3 变成一部 5G 基站（预计很快到来）。  
  
最新的 newmodem 用 Rust 独立实现了 5G 协议栈，核心库不需要标准库、不使用堆内存分配，运行时甚至不需要浮点运算。  
  
它直接复用芯片内置的 Wi-Fi 射频硬件，不需要额外的蜂窝通信芯片。  
  
作者已经在屏蔽实验环境中完成了 5G 网络注册、IP 通信，甚至实现了两个基站之间的无线切换。  
  
虽然距离商用还有很长的路，但谁能想到，一颗几美元的 Wi-Fi 芯片，竟然还能玩出这么多花样？  
  
开源地址：[github.com/HeroesLament/n…](https://github.com/HeroesLament/newmodem)

> **Gabe (@fishjar)**
> 
> 前面有人开源了一个4G手机，现在有人开源了一个4G基站！  
>   
> - NoModem：把 ESP32 变成一部 4G 手机（LTE 终端）。  
> - ChipCell：把 ESP32 变成一座 4G 基站（LTE 网络侧）。  
>   
> 妥妥开源4G运营商，整套齐活了！  
>   
> ChipCell 把整套极简 4G LTE 基站塞进了一颗 ESP32-S31 芯片。在关闭 Wi-Fi x.com/i/status/21339…

---

两个终端项目的简单对比

![Image](<Gabe%20(@fishjar).assets/image-01.png>)