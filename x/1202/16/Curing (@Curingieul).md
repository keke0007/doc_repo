---
author: "Curing"
handle: "@Curingieul"
source: "https://x.com/Curingieul/status/2127572267043598800"
date: 2026-12-01T01:15:31.000Z
type: tweet
likes: 31
replies: 7
bookmarks: 35
views: 2755
---
# Curing (@Curingieul)

没独立显卡、只有 8G 普通内存的老电脑，居然能把 27B 大模型跑出每秒 20 字！  
  
刚在 GitHub 冲近 2900 星的 openset-llm，没有走常规量化老路，直接把矩阵乘算子、注意力机制和底层权重打包全重写了一遍，硬是在纯核显甚至零显卡机器上跑通了 27B 规模的三值化模型。  
  
README 里我觉得比较有用的硬指标：  
  
▸ 硬塞进 8G 内存不爆盘：常规 4 比特版同规模模型要占 16 到 19G，连主流开源引擎打包完也有 7.63G 导致频繁读写硬盘卡死；它直接压到 5.95G，留足空间跑系统与上下文  
  
▸ 实测提速 4 到 6 倍：在单台 8 核 8G 普通处理器上稳定吐字每秒 17 到 20 个；跑 16k 长上下文智能体任务时，单步耗时直接从 314 秒砍到 55 秒，代码一次通过率依然保持在 83.1%  
  
▸ 老笔记本也能吃满加速：最新更新专门给不支持 AVX-512 指令集的普通酷睿和锐龙处理器写了 256 位新算子，旧电脑推理也直接提速 3.5 倍  
  
一行命令免编译装好就自带聊天网页和兼容接口，Linux 与 Windows 子系统开箱即用，MIT 协议开源。  
  
仓库：[github.com/opensetlabs/op…](http://github.com/opensetlabs/openset-llm)

![Image](<Curing%20(@Curingieul).assets/image-01.jpg>)