---
author: "ssldy"
handle: "@xiangnong111"
source: "https://x.com/xiangnong111/status/2134565770726199614"
date: 2026-12-20T08:25:12.000Z
type: tweet
likes: 15
replies: 6
bookmarks: 12
views: 713
---
# ssldy (@xiangnong111)

很多agent os/fs的系统其实借鉴了linux的很多思想，我整理了一套 Linux 文件系统与“一切皆文件”的笔记：  
• 1/5 全局架构：用户态、FD 表、内核 VFS 与底层实现的整体链路  
• 2/5 目录与挂载：单根树 /、mount 挂载原理与 5 大目录的底层区别  
• 3/5 核心机制：进程 FD 表、struct file 四大字段、file_operations 与 ioctl  
• 4/5 存储与通道：Ext4 硬盘三层解耦、重定向 > 与 Pipe / Socket  
• 5/5 完整推演：从启动到退出，7 步对照读硬盘文件与读 /proc/cpuinfo

![Image](<ssldy%20(@xiangnong111).assets/image-01.jpg>)
![Image](<ssldy%20(@xiangnong111).assets/image-02.jpg>)
![Image](<ssldy%20(@xiangnong111).assets/image-03.jpg>)
![Image](<ssldy%20(@xiangnong111).assets/image-04.jpg>)
![Image](<ssldy%20(@xiangnong111).assets/image-05.jpg>)