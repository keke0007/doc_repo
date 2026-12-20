---
author: "Mai Yang"
handle: "@MaiYangAI"
source: "https://x.com/MaiYangAI/status/2134292179149324716"
date: 2026-12-18T12:19:09.000Z
type: thread
likes: 11
bookmarks: 11
views: 695
---
# Mai Yang (@MaiYangAI)

【译文】后端和 AI 工程师都该了解的 7 种向量数据库索引策略 -- By Mohit  
  
Mohit（@scooby_dooby07）用 9 页讲了 Flat、IVF、HNSW、LSH、PQ、ScaNN 和 DiskANN，每种都画出搜索过程，并列出搜索时间、内存、召回率和适用场景。最后一页有一张对比表和选择流程图。按原版排了一套中文译文卡，方便对照着看。  
  
合集：[yangwenmai.github.io/cards/](https://yangwenmai.github.io/cards/)

![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-01.jpg>)
![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-02.jpg>)
![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-03.jpg>)
![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-04.jpg>)
![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-05.jpg>)
![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-06.jpg>)
![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-07.jpg>)
![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-08.jpg>)
![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-09.jpg>)

> **Mohit (@scooby_dooby07)**
> 
> 7 Vector Database Indexing Strategies Every Backend and AI Engineer Should Know
> 
> ![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-10.jpg>)
> ![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-11.jpg>)
> ![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-12.jpg>)
> ![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-13.jpg>)
> ![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-14.jpg>)
> ![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-15.jpg>)
> ![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-16.jpg>)
> ![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-17.jpg>)
> ![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-18.jpg>)

---

我的时间线已经被 @orca_build 占据了！  
  
这究竟是为什么？大家对 @JinjingLiang 都是赞不绝口！特别是很多 a-ha moment 不断被使用者爆出来，这些细节肯定是真实的，是一点点积累起来。这个背后是无数个日日夜夜，虽然看起来 Orca 创立的时间不长，但是那些活生生的 commit 并不会骗人，你不知道他们做了多少，那你应该去看一看我之前的拆解。（你也可以自己拆解  
  
[x.com/maiyangai/stat…](https://x.com/maiyangai/status/2132960892052701315?a=9JPnv2I7r8ePjdRf0oY&s=46)

![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-19.jpg>)

> **Mai Yang (@MaiYangAI)**
> 
> 今天早上刚和 Orca CEO @JinjingLiang 以及几位一线实践者连线完，信息密度高到根本记不过来。  
>   
> 津晶现场晒了一张她们团队自己用 Orca 造 Orca 的手绘图（图 1），核心就一句话：把每个 Bot 当成一个微型工厂（Micro factories = bots）。从 GitHub、Slack、手机到语音随时派活，AI
> 
> ![Image](<Mai%20Yang%20(@MaiYangAI).assets/image-20.jpg>)