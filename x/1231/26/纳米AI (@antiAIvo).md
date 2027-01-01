---
author: "纳米AI"
handle: "@antiAIvo"
source: "https://x.com/antiAIvo/status/2138569944073986245"
date: 2026-12-31T09:36:22.000Z
type: tweet
likes: 96
reposts: 12
replies: 11
bookmarks: 57
views: 4387
---
# 纳米AI (@antiAIvo)

花了一个小时，终于把 RAG 里向量库怎么建、怎么查彻底理清楚了  
这其实还只是向量库这一块，还不算整个 RAG 的全貌  
  
但整条链路串完挺感慨的，真要把这一块搞透，牵扯的底层真不少  
几乎相当于把整个 Transformer 的前向推理过程又完整串了一遍  
  
知识点太多，只能简单总结下，把核心步骤压缩成 4 步：  
1. 切块入库：用成品 Embedding 模型，把原文和向量绑同一行存  
2. 压成一维：过完 Transformer 砍掉猜词头，按列平均压成一行  
3. 算夹角：靠对比学习懂魔都等于上海，线上 1 行点积算相似度  
4. 捞原文：不是把向量还原成字，命中 id 直接取存好的纯文本  
  
本来想把RAG用一篇长文整理输出完  
结果结果发现光这一小块就能写一篇文章了。

![Image](<纳米AI%20(@antiAIvo).assets/image-01.jpg>)