---
author: "小墨同学"
handle: "@xiaomovps"
source: "https://x.com/xiaomovps/status/2135317170162700439"
date: 2026-12-22T07:18:02.000Z
type: thread
likes: 6
bookmarks: 2
---
# 小墨同学 (@xiaomovps)

为什么 Pi 母公司一出手就能拿到 2,500 万美元融资？  
  
看完官网 12 月 21 日连发的三篇文章才明白，他们已经把开源底座和商业变现整条链路拼齐了  
  
其实很早我就开始关注 Earendil 了，从 Pi Agent 到 Radius，再到这次公测的 Pi Roam，我之前还写过一期他们版图的预测，看到官网这几篇内容，几乎跟我的预测不谋而合  
  
先看产品布局，他们的四块基座已经全部摆齐了  
  
今年 4 月收购 Pi 之后，10 月放出长运行底座 Pi Durable，上周推出 Radius，这次又端出基于 Web 协议的多人协作平台 Pi Roam  
  
Pi AI、Pi Durable、Pi CLI 和 Pi Roam 各自代表一个方向，这次的 Pi Roam 就是集大成者，把前面几层融进了一个项目，也是他们未来盈利的基座  
  
真正让资本买单的，是背后已经跑出来的生态底盘  
  
这次种子轮由 USV、Accel 和 Balderton 领投，天使投资人拉来了 Shopify、OpenClaw、Slack、Sentry、n8n 和 Revolut 等一众创始人  
  
官网也晒出了公开集成 Pi 的大厂名单，DeepSeek、Cloudflare、GitHub Next、NVIDIA 和 Hugging Face 都在里面，耳熟能详的 DeepSeek Harness 底层就跑在 pi-ai 上，光这一个库单月下载就冲到了 6,400 万次  
  
最值得关注的变化，是他们在商业化上直接摊牌了  
  
在官网文档里，他们毫不避讳地承认 Earendil 是要赚钱的，Radius 就是盈利核心，这其实没有任何问题，开源项目没有商业化的推动不可能持久  
  
而且他们没把自己锁死在卖中转一条路上，目前 Radius 提供公测免费的 Roaming 远程穿透和推理中转，后面还会补齐云端备份和远程算力，但是承诺 Pi 永远保持中立，脱离 Radius 也能正常跑  
  
不过 Pi Roam 眼下还是公测 Alpha，官方明说还没做沙盒，Agent 默认拿宿主机完整 Shell 权限，拿主力机直接跑还得注意点  
  
把这几篇文章合起来看，我觉得 Earendil 这次算是给其他开源 Harness 打了个样  
  
不仅做中转能够盈利，远程穿透和云端算力备份同样是路子，把底座做成中立开源标准，再用周边服务补齐商业化，整个生态才能更良性地发展

![Image](<小墨同学%20(@xiaomovps).assets/image-01.jpg>)
![Image](<小墨同学%20(@xiaomovps).assets/image-02.jpg>)

> **Earendil (@earendilworks)**
> 
> Today Earendil is proud to be announcing Pi Roam (public alpha) and our seed round.  
>   
> https://earendil.com/posts/announcing-roam-and-seed/…

---

开源的 ESP32 真机模拟器来了，不买板子也能直接跑固件🔥  
  
想入门 ESP32 又不想先折腾买板子接线，刚在 GitHub 看到 Rust 写的 MIT 开源模拟器 esp32sim（1,400 多星），不用上云也不用订 Wokwi，三块亮点很实用：  
  
1、零魔改完整启动：从 Mask ROM 到 Bootloader 再到 ESP-IDF 和 MicroPython 全按真机跑，ESP32-S3 带 JIT 比真芯片快约 30 倍，网页里甚至能跑 Linux 6.11  
  
2、外设和真联网全模拟：支持 480x480 LVGL 触摸屏和音频摄像头模型，跑未修改的乐鑫 Wi-Fi 库连真网访问 HTTPS，还能抓 pcap 包  
  
3、覆盖 7 款主流芯片：ESP32-S3 已适配微雪多款屏幕和 Cardputer ADV，经典 ESP32（含廉价黄屏 CYD）、C3、C5、C6、P4 和 S31 也在跟进  
  
注意三个限制：目前仅 ESP32-S3 成熟，预编译包只给 macOS 和 Linux，ESP32-CAM 暂不支持常见 JPEG 图传  
  
项目地址（内含网页演示）：[github.com/mikroverk/esp3…](https://github.com/mikroverk/esp32sim)

![🎥 Video](<小墨同学%20(@xiaomovps).assets/image-03.jpg>)

> **小墨同学 (@xiaomovps)**
> 
> ESP32 别吃灰了，这 5 个开源项目直接把它变成实用联网设备🔥  
>   
> 前面发 ESP32 大家挺感兴趣，很多人买了板子就扔抽屉吃灰，其实 GitHub 上有不少现成开源固件，几十块钱就能改成每天用得上的网络小设备，挑 5 个最容易落地的：  
>   
> 1、esp32_nat_router｜零编译变迷你 Wi-Fi 中继路由  
>   
> 浏览器连 USB x.com/xiaomovps/stat…
> 
> ![Image](<小墨同学%20(@xiaomovps).assets/image-04.jpg>)
> ![Image](<小墨同学%20(@xiaomovps).assets/image-05.jpg>)