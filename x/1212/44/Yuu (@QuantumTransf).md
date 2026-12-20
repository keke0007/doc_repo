---
author: "Yuu"
handle: "@QuantumTransf"
source: "https://x.com/QuantumTransf/status/2130671411803074956"
date: 2026-12-09T02:48:55.000Z
type: thread
---
# Yuu (@QuantumTransf)

那你应该看看 gemini embedding 2  
今年最好用的 embedding 模型，可以 embedding 多模态数据  
说向量库/模型死了的大部分都处在愚昧之巅  
因为这件事情分成两方面，一方面是成本和便利性考量，embedding 肯定有增益，但在一些场景下，增益不够明显，弃用是更好的  
另一方面，embedding 多一路召回，rrf 做的好，就是可以提升 memory 的召回率的，多模态方面也比对于图片的 description 做 grep 要可靠很多  
  
我其实能理解大家都希望 everything is xxx 的心态，但也需要认识到每种技术路线都有它的局限性，这也是构成 memory 局限性的一个底层原因  
obelisk 一直只使用 bm25 的一个重要考量，就是因为在 agentic research 中单次检索的召回率不那么重要，同时也不想给用户引入配置 embedding model 的负担，但不代表 embedding model 是不好的，而且 grep 也不完全等同于 bm25

> **Yogurt (@laizhi2001)**
> 
> 向量模型死了吗？？！  
>   
> Claude Code直接放弃向量库改用grep  
>   
> OpenAI的embedding模型快三年没更新了  
>   
> 去年写小说那会儿我还用阿里云里面的模型配过向量库  
>   
> ​当时AI圈全在吹RAG和向量库，好像不配一套就玩不转  
>   
> ​结果今年直接查无此人了

---

lmao

![Image](<Yuu%20(@QuantumTransf).assets/image-01.jpg>)