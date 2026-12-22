---
author: "怡人"
handle: "@ZhengHaoQVQ"
source: "https://x.com/ZhengHaoQVQ/status/2134647004479316353"
date: 2026-12-20T13:48:00.000Z
type: tweet
likes: 30
reposts: 7
bookmarks: 21
views: 989
---
# 怡人 (@ZhengHaoQVQ)

如果你在做后端或 AI 基础设施，这 7 篇分布式系统论文建议直接收藏，几乎覆盖了现代云架构最核心的设计思想：  
  
1. 《时间、时钟与分布式系统中事件的排序》（Lamport, 1978）  
为什么分布式系统里不存在全局的“此刻”，以及没有它时如何用逻辑时钟给事件排序。  
[lamport.azurewebsites.net/pubs/time-cloc…](https://lamport.azurewebsites.net/pubs/time-clocks.pdf)  
  
2. 《Google 文件系统（GFS）》（2003）  
一种把“机器随时会故障”当成常态前提来设计的存储架构。  
[research.google.com/archive/gfs-so…](https://research.google.com/archive/gfs-sosp2003.pdf)  
  
3. 《MapReduce》（2004）  
把计算移到数据所在之处，靠任务失败自动重跑来容错，而不是试图阻止失败。  
[research.google.com/archive/mapred…](https://research.google.com/archive/mapreduce-osdi04.pdf)  
  
4. 《Dynamo》（2007）  
一个始终可写的存储系统：一致性哈希、宽松法定人数，以及由此产生且必须直面的数据冲突。  
[allthingsdistributed.com/files/amazon-d…](https://allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)  
  
5. 《Spanner》（2012）  
不回避物理时钟的不确定性，而是显式量化误差、用等待换取确定性，跑出全球强一致事务。  
[research.google.com/archive/spanne…](https://research.google.com/archive/spanner-osdi2012.pdf)  
  
6. 《规模化下的长尾（The Tail at Scale）》（2013）  
当一次用户请求扇出到几十上百台服务器时，为什么平均延迟没意义，P99 才是生死线。  
[research.google/pubs/pub40801/](https://research.google/pubs/pub40801/)  
  
7. 《Raft》（2014）  
专为“让人能看懂、能写对”而设计的领导者选举、日志复制与共识算法。  
[raft.github.io/raft.pdf](https://raft.github.io/raft.pdf)  
  
别光收藏吃灰。挑一篇亲手写个玩具版（哪怕借助 AI 辅助一起跑通一个 Raft 日志、MapReduce 词频统计或者 Dynamo 哈希环），比干啃十篇面经管用得多。

![Image](<怡人%20(@ZhengHaoQVQ).assets/image-01.jpg>)