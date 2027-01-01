---
author: "灰狐"
handle: "@huihoo"
source: "https://x.com/huihoo/status/2137916134242291775"
date: 2026-12-29T14:18:21.000Z
type: thread
---
# 灰狐 (@huihoo)

《AI Engineering: Building Applications with Foundation Models》  
  
本书由作家、知名 AI 工程师、前斯坦福大学讲师 Chip Huyen 撰写。  
  
这本书是当前大模型应用与系统架构领域公认的权威指南，它帮助读者彻底厘清了“基于现有基础模型（Foundation Models）构建 AI 应用”与“传统从零训练机器学习模型”在工程范式上的本质差异。当现有基础模型已经可用时，工程重心不再是“造模型”，而是适配现有基础模型（Adapting Foundation Models）。  
  
作者也在 GitHub 上维护了全书的配套笔记与开源资源仓库  
[github.com/chiphuyen/aie-…](https://github.com/chiphuyen/aie-book)  
  
Chip Huyen 的上一本著作 Designing Machine Learning Systems (DMLS) 聚焦传统机器学习工程（Traditional ML Engineering）——核心是表格数据标注、特征工程（Feature Engineering）以及从零训练模型（Model Training）。 #Book  
[github.com/chiphuyen/dmls…](https://github.com/chiphuyen/dmls-book)

![Image](<灰狐%20(@huihoo).assets/image-01.jpg>)
![Image](<灰狐%20(@huihoo).assets/image-02.jpg>)

---

全书内容及核心架构：  
  
基础认知与模型底层（第 1–2 章）：解析 AI 工程技术栈（AI Stack）的演进，拆解预训练、后训练（Post-training/对齐）以及采样参数对推理行为的影响。  
  
评估体系——全书最硬核的基石（第 3–4 章）：系统探讨在输出非确定性的前提下如何构建可靠评估基准，包括精确度/延迟/成本权衡、基准测试污染，以及 AI-as-a-Judge（用模型做裁判）的工程实践与偏差控制。  
  
模型适配的渐进阶梯（第 5–8 章）：作者提出了一套极其务实的“成本与复杂度递增适配路径”，反对盲目一上来就微调。  
  
推理优化与生产架构（第 9–10 章）：深入 GPU 算力与内存带宽瓶颈（Memory Wall）、量化、推测解码（Speculative Decoding）、KV Cache 优化，以及完整生产系统的护栏（Guardrails）、模型路由网关、语义缓存与用户反馈闭环。