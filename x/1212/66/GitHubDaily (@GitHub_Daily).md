---
author: "GitHubDaily"
handle: "@GitHub_Daily"
source: "https://x.com/GitHub_Daily/status/2130241054180016180"
date: 2026-12-08T10:00:19.000Z
type: tweet
likes: 257
reposts: 51
replies: 12
bookmarks: 353
views: 21386
---
# GitHubDaily (@GitHub_Daily)

想给厂区摄像头加上安全帽、明火检测，很多人以为把视觉模型训练出来就差不多了。  
  
真放到现场才发现，换块边缘芯片代码得重写，车灯扫过就误报火警，改个检测区域还得重新编译。  
  
开源项目 CosmoEdge（C++17 / Apache-2.0）能给摄像头接入一套 AI 视频分析系统，刚升级到 v1.2 版本，把热门芯片 RK3588 也适配好了。  
  
GitHub：[github.com/cosmo-wander-a…](https://github.com/cosmo-wander-ai/cosmo-edge)  
  
接入 RTSP、ONVIF 或 GB28181 摄像头后，同一路画面只做一次硬件解码，就能同时跑 4 到 6 项检测，安全帽、工服和明火一起盯，芯片也不容易吃满。  
  
网页画布里有 16 种算子模块能拖拽拼流程（支持 YOLO26），遇到车灯反光、小动物路过拿不准，还能交给 VLM 视觉大模型再看一眼。  
  
还自带工服底库，对着穿标准工装的人抓拍一张存进去，换了工服也不用重新标注数据、训练模型；另外也配套了开源的 MCP 连接器和训练 Skill。  
  
手头没有边缘盒子，可以先用电脑上的 Docker 接一段本地视频试跑，有 RK3588、BM1688 等开发板的直接拿安装包上板。  
  
不想折腾硬件和模型，也能选官方认证的预装盒子，出厂自带打架、跌倒、攀爬、抽烟、人车流量统计等 60 多款商用算法，性价比拉满。

![🎥 Video](<GitHubDaily%20(@GitHub_Daily).assets/image-01.jpg>)