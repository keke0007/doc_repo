---
author: "头雁"
handle: "@alacheng"
source: "https://x.com/alacheng/status/2132029003540164662"
date: 2026-12-13T08:25:00.000Z
type: tweet
likes: 224
reposts: 36
replies: 4
bookmarks: 252
views: 13169
---
# 头雁 (@alacheng)

学习如何构建RL环境，huggingface工程师分享的PPT  
  
-怎么在现实世界中找到构建RL环境需要的数据？  
1/如：地理定位环境，使用街景照片来学习，奖励答案是：GPS 坐标  
2/如：OCR / 语音，使用扫描文档、图片或音频，奖励答案是：文本转录结果  
  
-奖励验证器的五种类型  
1/精确匹配  
2/检查答案是否完全相同，Distance，距离计算  
3/根据答案偏差计算奖励，程序规则验证  
4/通过程序检查结果是否符合规则，相似度比较  
5/检查生成结果与参考结果有多接近，评分标准 + LLM 裁判，让另一个 LLM 按照明确标准评分  
  
-怎么防止奖励黑客？  
怎么隔离训练程序  
  
-开发了一个 RL Environment，如何让不同的训练框架、Agent 和评估系统都能够使用它？

> ![Link card preview](<头雁%20(@alacheng).assets/image-01.jpg>)
> 
> 🔗 [**Where Do RL Environments Come From - a Hugging Face Space by FineEnvs**](https://t.co/r4v47Z9nEw)
> 
> _From huggingface.co_