---
author: "易门 | Emon"
handle: "@EmonData"
source: "https://x.com/EmonData/status/2129850881227338208"
date: 2026-12-07T08:09:55.000Z
type: tweet
likes: 276
reposts: 56
replies: 27
bookmarks: 339
views: 26762
---
# 易门 | Emon (@EmonData)

本地跑AI没必要去买什么4090，哪怕电脑只有16GB内存、没有独立显卡，也可以先跑个千问4B玩玩试试。  
  
给想玩本地AI的朋友整理了一份入门指南，照着操作就行。  
  
一、先看看自己的电脑配置  
  
Windows：打开任务管理器 → 性能 → GPU，查看专用GPU内存（显存）。  
  
Mac：点击左上角苹果图标 → 关于本机，查看内存容量。  
  
二、根据配置选模型  
  
Windows/Linux独立显卡：  
8GB显存：Qwen3.5-4B（约4GB）  
12GB显存：Qwen3.5-9B（约7GB）  
16GB显存：Qwen3-14B（约9.3GB）  
24GB显存：Qwen3.5-35B-A3B（约22GB，建议先用短上下文）  
48GB显存：Qwen4-35B-A3B（约37GB）  
  
苹果M系列Mac：  
8GB内存：Qwen3.5-2B  
16GB内存：Qwen3.5-4B/9B  
24GB内存：Qwen3-14B  
32GB/36GB内存：Qwen3.5-35B-A3B  
48GB/64GB内存：尝试Qwen4-35B-A3B，64GB余量更充足  
  
没有独立显卡的普通电脑：  
8GB内存：Qwen3.5-0.8B  
16GB内存：Qwen3.5-4B  
32GB内存：Qwen3.5-9B  
  
CPU也能跑，就是速度会慢一些。  
  
以上都是量化版本的入门配置参考，模型文件大小不等于实际运行时的内存占用。  
  
三、怎么安装？  
  
打开官网，下载安装Ollama：  
[ollama.com/download](https://ollama.com/download)  
安装完成后，Windows打开PowerShell，Mac打开终端，根据自己的配置输入对应命令：  
  
ollama run qwen3.5:0.8b  
ollama run qwen3.5:2b  
ollama run qwen3.5:4b  
ollama run qwen3.5:9b  
ollama run qwen3:14b  
ollama run qwen3.5:35b  
ollama run qwen4:35b-a3b  
（选一个执行就行，不用全部下载。）  
  
等模型下载完成，就可以直接输入中文跟AI聊天了。  
  
不喜欢命令行的，也可以试试带图形界面的LM Studio：  
  
[lmstudio.ai](https://lmstudio.ai)  
  
四、运行太慢怎么办？  
  
另外打开一个终端，输入：  
  
ollama ps  
  
看看PROCESSOR这一栏。  
  
如果显示100% GPU，说明模型完全在GPU上运行。如果显示CPU/GPU混合运行，速度可能会慢不少。  
  
显存不够的话，可以在Ollama设置里把上下文先调到4096，再不行就换个小一点的模型。  
  
还有几个容易踩的坑：  
  
1、35B-A3B虽然每次只激活约30亿参数，但其他权重仍然需要存储。  
  
2、支持100万Token上下文，不代表普通电脑真能开到100万。  
  
3、下载37GB的模型，硬盘最好预留50GB以上空间。  
  
4、纯本地运行不需要支付API费用，下载完成后可以断网测试。  
  
本地模型用来做日常翻译、文字整理、私人资料处理、小型代码任务，还是挺实用的。  
  
但要指望一个4B模型完全替代Claude或者GPT的旗舰模型，目前也不太现实。  
  
如果只是好奇本地AI到底能干什么，先拿手里的电脑玩几天就行。可别为了省每个月20美元的会员费，去花一万多块钱升级电脑。😂  
  
下面是梳理的一张“本地AI部署配置速查表“，可以参考。

![Image](<易门%20Emon%20(@EmonData).assets/image-01.jpg>)