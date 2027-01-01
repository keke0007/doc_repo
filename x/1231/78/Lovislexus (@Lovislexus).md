---
author: "Lovislexus"
handle: "@Lovislexus"
source: "https://x.com/Lovislexus/status/2137148996414050564"
date: 2026-12-27T11:30:01.000Z
type: thread
likes: 253
reposts: 27
replies: 11
bookmarks: 222
views: 12389
---
# Lovislexus (@Lovislexus)

🔥 参数砍掉 75%，准确率反而从 72.5% 飙升至 93.4%！Transformer 的架构又有新玩法了！  
  
名古屋大学研究人员提出了一种新架构 NNT（Neural Network of Transformers）。  
  
灵感来自人类大脑，把计算任务分给 64 个相互通信的单元。  
  
每个单元保留自己的状态，彼此交换信息，64 个单元共用一套 Transformer 权重。  
  
训练时只接触过 4～16 位的加法题，测试时提高到 20 位：  
  
循环 Transformer：23.2 万参数，位准确率 72.5%。  
NNT：5.7 万参数，位准确率 93.4%。  
  
在序列排序、列表反转等任务中也表现出更好的长度泛化能力。  
  
目前的优势主要体现在参数量和准确率，训练计算量并没有同步下降。  
  
这项工作证明了，未来提升 AI 能力，除了堆参数、堆算力，改变模型内部的协作方式也可能带来很大的突破。  
  
让多个计算单元分工合作，小模型也有机会解决更复杂、更长的推理任务。  
  
模型架构创新的潜力，可能远远没有挖完。

![Image](<Lovislexus%20(@Lovislexus).assets/image-01.jpg>)

---

论文：Neural Network of Transformers

> ![Link card preview](<Lovislexus%20(@Lovislexus).assets/image-02.jpg>)
> 
> 🔗 [**Neural Network of Transformers**](https://t.co/LJS4kQjtLN)
> 
> _From alphaxiv.org_