---
author: "怡人"
handle: "@ZhengHaoQVQ"
source: "https://x.com/ZhengHaoQVQ/status/2136872921578488049"
date: 2026-12-26T17:13:00.000Z
type: tweet
likes: 5
replies: 1
bookmarks: 3
views: 128
---
# 怡人 (@ZhengHaoQVQ)

如果你在做大数据、数仓或数据工程，这 10 本经典书和论文几乎覆盖了现代数据架构最核心的设计思想：  
  
1. 《数据密集型应用系统设计》（DDIA，2017）  
副本、分片、事务、批处理与流处理背后的取舍，几乎每道工程难题都能在这里找到源头。  
  
2. 《数据工程基础》（2022）  
把数据采集、存储、转换、服务与治理串成完整生命周期，帮人跳出单一工具看清全局。  
  
3. 《数据仓库工具箱（第 3 版）》（Kimball，2013）  
维度建模开山之作，事实表、维度表和星型模型至今仍是数仓团队的通用语言。  
  
4. 《流式系统》（2018）  
Google Dataflow 团队亲写，彻底讲明白面对迟到和乱序数据时，怎么靠事件时间和水位线算准结果。  
  
5. 《Kafka 权威指南（第 2 版）》（2021）  
实时数据总线的实操手册，看懂顺序追加日志、分区与消费者组为什么能扛住高吞吐。  
  
6. 《Google 文件系统（GFS）》（2003）  
把“廉价机器随时会故障”当成常态前提来设计的 PB 级存储架构，直接催生了 HDFS。  
[research.google.com/archive/gfs-so…](https://research.google.com/archive/gfs-sosp2003.pdf)  
  
7. 《MapReduce》（2004）  
数据不动、把计算推到数据旁边跑，靠失败任务自动重跑容错，而不是试图阻止故障发生。  
[research.google.com/archive/mapred…](https://research.google.com/archive/mapreduce-osdi04.pdf)  
  
8. 《Dremel》（2010）  
Parquet 列存与 BigQuery 的起点，讲透嵌套数据如何无损按列拆解、几秒扫完海量表。  
[static.googleusercontent.com/media/research…](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/36632.pdf)  
  
9. 《弹性分布式数据集：Spark RDD》（2012）  
用内存数据集加上血缘图容错取代反复落盘，把大规模批处理速度直接提了一个量级。  
[usenix.org/system/files/c…](https://usenix.org/system/files/conference/nsdi12/nsdi12-final138.pdf)  
  
10. 《Lakehouse：湖仓一体架构》（2021）  
在廉价对象存储上叠加 ACID 事务和元数据层，把传统数仓报表和 AI 训练合进同一套底座。  
[cidrdb.org/cidr2021/paper…](https://cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf)  
  
别光存着吃灰。挑一本书的存储章节，或者选一篇原论文（哪怕让 AI 陪你手写个迷你 MapReduce、简易列存解析器或顺序日志队列），比干啃十篇八股文管用得多。

![Image](<怡人%20(@ZhengHaoQVQ).assets/image-01.jpg>)