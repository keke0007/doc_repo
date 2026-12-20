---
author: "shane wei"
handle: "@szw666888"
source: "https://x.com/szw666888/status/2134465093098447084"
date: 2026-12-20T01:37:45.000Z
type: tweet
likes: 27
reposts: 9
replies: 3
bookmarks: 18
views: 2304
---
# shane wei (@szw666888)

一张速查表看完大模型推理优化：每个技术到底在救哪处火？  
  
• 历史上下文反复重算太慢 → KV Cache（用显存换算力）  
• 上下文一长 KV 显存吃不消 → GQA（多头共享 K/V 瘦身）  
• 连续预留显存碎片浪费严重 → PagedAttention（显存分页按需分配）  
• HBM 反复搬运拖慢算子 → FlashAttention（分块进 SRAM 算完写回）  
• 逐字解码搬一次权重只出一字 → 投机解码（小模型连猜，大模型一次验）  
• 静态批处理快请求干等慢请求 → 连续批处理（按 Token 步动态补位）  
• Agent 长提示词每轮重复预填充 → RadixAttention / APC（前缀树零拷贝复用）  
• 工具调用强约束 JSON 拖慢速度 → XGrammar（高效受限解码）  
• 长输入 Prefill 拖垮同卡吐字 → PD 分离（Prefill 与 Decode 物理拆分）  
• 技术都懂但不知生产怎么选 → SGLang / vLLM / TensorRT-LLM（按业务对号入座）  
  
完整拆解、Agent 前缀缓存避坑点，以及 20+ 篇官方文档与论文清单，直接看下面长文 👇  
  
收藏他！！

> **shane wei (@szw666888)**
> 
> ![Article cover](<shane%20wei%20(@szw666888).assets/image-01.jpg>)
> 
> 📝 **大模型推理优化全景图：从 KV Cache、PagedAttention 到 SGLang、vLLM 生产选型**
> 
> 很多人聊大模型推理优化，喜欢甩出一串英文词：KV Cache、PagedAttention、FlashAttention、GQA、投机解码、连续批处理、RadixAttention。...
> 
> 做 Agent 自建推理，上线最容易撞的暗坑：把每轮都会变的时间戳或随机 ID 塞在系统提示词前面。前缀错一个 Token，整段缓存直接失效。  
>   
> 把 KV Cache 到连续批处理的底层机制，连同 SGLang、vLLM、TensorRT-LLM 选型一次拆透 👇