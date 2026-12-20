---
author: "Todd Zheng"
handle: "@ShiZheng24517"
source: "https://x.com/ShiZheng24517/status/2130816648923971874"
date: 2026-12-10T00:07:32.000Z
type: thread
likes: 416
reposts: 75
replies: 8
bookmarks: 421
views: 37224
---
# Todd Zheng (@ShiZheng24517)

[arxiv.org/abs/2508.21038](https://arxiv.org/abs/2508.21038) Google Deepmind 这篇论文真的是杀死了传统 rag 的通用的幻想。作者通过非常巧妙的计算，以及实际的数据验证证明了：  
  
单向量存储/召回的检索在复杂的，多跳的检索场景，存在文档数量的硬上限。存储条目数量超过这个上限，单向量必然无法满足。  
  
哪怕直接对着测试集作弊调向量，512 维在 top-2 组合下的临界上限也才 ~50 万条；而换成真实 SOTA Embedding  
模型，在作者构造的极简测试集 LIMIT（查“谁喜欢苹果？”这种单跳字面题）上，哪怕只有 46 篇文档照样翻车。  
  
这个对于 agent memory 来说，提供了理论支撑。由于 agent memory 的特性，必须要支持多角度，多跳的检索：要么采用多向量多路召回，要么就是采用文件化 + 层级索引 + agentic 自主检索召回的方式。  
  
这个给“检索即推理”提供了一个有力的理论支持。

> ![Link card preview](<Todd%20Zheng%20(@ShiZheng24517).assets/image-01.jpg>)
> 
> 🔗 [**On the Theoretical Limitations of Embedding-Based Retrieval**](https://t.co/5JhvOLgwQS)
> 
> Vector embeddings have been tasked with an ever-increasing set of retrieval tasks over the years, with a nascent rise in using them for reasoning, instruction-following, coding, and more. These...
> 
> _From arxiv.org_

---

@QuantumTransf