---
author: "苏茶"
handle: "@Suercha007"
source: "https://x.com/Suercha007/status/2130644445402145077"
date: 2026-12-09T12:43:15.000Z
type: tweet
likes: 55
reposts: 9
replies: 9
bookmarks: 69
views: 11081
---
# 苏茶 (@Suercha007)

16G 消费级显卡跑出 200+ t/s！Qwen4 搭配不同推理引擎，速度直接翻 3 倍 🚀  
  
实测 Qwen4-35B-A3B（Q4_K_L 量化） 在单张 RTX 4070 Ti Super 16GB 上的本地推理速度演进，社区优化卷得太离谱了：  
  
1. llama.cpp：70 t/s —— 开箱即用，已经非常流畅  
2. Strata：120 t/s —— 换引擎直接提速超 70%  
3. Strata + MTP：150 t/s —— 开启多 Token 预测，速度再上一台阶  
4. Strata + DFlash2：180 ~ 240 t/s —— 稳定冲上 200+ t/s，对比llama.cpp翻了 3 倍多！  
  
📋 测试配置参考  
  
显卡：RTX 4070 Ti Super 16GB  
CPU：i7-14700K  
内存：64GB RAM  
模型：Qwen4-35B-A3B-Q4KL  
参数：Context 256K / KV Cache Q8