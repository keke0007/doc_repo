---
author: "小墨同学"
handle: "@xiaomovps"
source: "https://x.com/xiaomovps/status/2135369704151924837"
date: 2026-12-22T10:11:00.000Z
type: tweet
likes: 28
reposts: 5
replies: 1
bookmarks: 31
views: 6459
---
# 小墨同学 (@xiaomovps)

玩完 ESP32 想进阶？这 5 款高可玩性开发板按场景挑🔥  
  
前面聊完 ESP32 和 RK 系列，发现挺多人手痒想继续往硬件坑里跳，干脆按树莓派、国产堆料板、低价 RISC-V、迷你 x86 和端侧 AI 五条线排了一轮，筛出 5 款当下最值得折腾的板子  
  
1、Raspberry Pi 5｜生态最省心的万能入门板  
  
约 60 到 80 美元起步，文档、外壳、Home Assistant 和 PiKVM 配件齐全，基本不用折腾驱动，加官方 AI HAT+ 还能补 13 到 26 TOPS 算力，但是整套配齐溢价偏高  
  
[raspberrypi.com/products/raspb…](https://raspberrypi.com/products/raspberry-pi-5/)  
  
2、Orange Pi 5 系列｜堆料拉满的软路由和家庭小主机  
  
约 70 到 150 美元，多 2.5G 网口、M.2 NVMe 和大内存直接给足，拿来做软路由、轻量 NAS 或常驻服务很能打，不过镜像和驱动不如树莓派省心，得会排点 Linux 小坑  
  
[orangepi.org](http://orangepi.org)  
  
3、Sipeed LicheeRV Nano｜十几美元跑真 Linux 的 RISC-V 玩具  
  
约 10 到 15 美元就能跑 Debian 和 Buildroot，还带 1 TOPS NPU，极客圈拿同系列芯片做开源 NanoKVM 浏览器远程进 BIOS 很火，只是内存仅 256MB，基本靠串口或 SSH 玩  
  
[wiki.sipeed.com/hardware/en/li…](https://wiki.sipeed.com/hardware/en/lichee/RV_Nano/1_intro.html)  
  
4、Radxa X4｜树莓派尺寸的 Intel N100 x86 开发板  
  
约 60 美元起，把标准 x86 架构塞进巴掌大的板子里，Ubuntu、Windows、Docker 和各类 Agent 直接开箱跑，彻底告别 ARM 兼容地狱，但是功耗和发热比 ARM 板高，得留心散热  
  
[docs.radxa.com/en/x4/x4](https://docs.radxa.com/en/x4/x4)  
  
5、Jetson Orin Nano Super｜端侧跑本地 AI 的硬核套件  
  
英伟达把套件压到约 249 美元，给到 67 TOPS 算力和原生 CUDA、TensorRT，跑视觉识别、机器人和本地小模型不用折腾 NPU 转换，不过 7W 到 25W 功耗偏大，不适合纯低功耗常挂  
  
[nvidia.com/en-us/autonomo…](https://nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-orin/nano-super-developer-kit/)  
  
新手图省心直接买第 1 个，想几十块练手 Linux 和远程控机玩第 3 个，挂 Docker 和 Agent 避坑看第 4 个，冲本地 AI 再上第 5 个，按场景挑一块就够折腾一阵了

![Image](<小墨同学%20(@xiaomovps).assets/image-01.jpg>)
![Image](<小墨同学%20(@xiaomovps).assets/image-02.jpg>)

> **小墨同学 (@xiaomovps)**
> 
> 开源的 ESP32 真机模拟器来了，不买板子也能直接跑固件🔥  
>   
> 想入门 ESP32 又不想先折腾买板子接线，刚在 GitHub 看到 Rust 写的 MIT 开源模拟器 esp32sim（1,400 多星），不用上云也不用订 Wokwi，三块亮点很实用：  
>   
> 1、零魔改完整启动：从 Mask ROM 到 Bootloader 再到 ESP-IDF 和 MicroPython x.com/xiaomovps/stat…
> 
> ![🎥 Video](<小墨同学%20(@xiaomovps).assets/image-03.jpg>)