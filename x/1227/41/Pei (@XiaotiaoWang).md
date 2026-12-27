---
author: "Pei"
handle: "@XiaotiaoWang"
source: "https://x.com/XiaotiaoWang/status/2135622741696880764"
date: 2026-12-23T06:25:14.000Z
type: tweet
likes: 58
reposts: 12
replies: 14
bookmarks: 54
views: 3647
---
# Pei (@XiaotiaoWang)

半夜服务器报警卡死，最忌讳直接重启把现场抹光。  
  
按顺序跑这 20 项 Linux 排障与留证检查，先抓线索再止血：  
  
一、CPU 与负载  
  
1、uptime 看均值负载  
2、top -Hp 定位热点线程  
3、mpstat -P ALL 查单核  
4、pidstat 盯进程波动  
5、vmstat 查上下文切换  
  
二、内存与磁盘  
  
6、free -h 分清缓存占用  
7、dmesg -T 查 OOM 记录  
8、iostat -xz 查磁盘延迟  
9、iotop 抓磁盘读写大户  
10、df -ih 查 inode 耗尽  
  
三、网络与连接  
  
11、ss -s 汇总连接状态  
12、ss -antp 查异常连接  
13、nstat 查丢包与重传  
14、sar -n DEV 盯网卡带宽  
15、tcpdump -w 落盘抓包  
  
四、句柄与现场留存  
  
16、lsof -p 查句柄泄漏  
17、cat /proc/pid/limits  
18、journalctl 导出近日志  
19、strace -c 统计系统调用  
20、perf record 录火焰图  
  
很多事故一重启就死无对证，过两天照样准点复发。  
  
把现场证据先落盘，比半夜盲猜省十倍时间。