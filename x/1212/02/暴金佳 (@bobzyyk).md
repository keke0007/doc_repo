---
author: "暴金佳"
handle: "@bobzyyk"
source: "https://x.com/bobzyyk/status/2131612485656658215"
date: 2026-12-12T04:49:54.000Z
type: tweet
likes: 2
replies: 1
bookmarks: 1
views: 222
---
# 暴金佳 (@bobzyyk)

AI模型的排行榜，可能低估了一个非常重要的变量：模型外面的执行框架。  
  
12月7日，Hugging Face分享了一项关于Harness Adapters的研究实践。  
  
他们针对不同Agent执行框架，训练专门的模型适配器。  
  
其中一项测试很有意思：  
  
在Terminal-Bench 2.1的89个任务中，Inkling 2 Mini基础模型使用Pi框架，三次尝试至少成功一次的任务比例为56.2%。  
  
加入专门训练的适配器之后，这个比例提高到了70.8%。  
  
注意，这不是单次任务成功率，也不代表所有业务都能获得同等提升。  
  
但它说明，模型和工具之间的配合方式，确实值得研究。  
  
对于AI创业者来说，没必要每天都追逐最新、最贵的大模型。  
  
模型如何调用工具、管理任务状态、处理异常、利用行业数据，同样会影响最终结果。  
  
未来AI应用公司的竞争力，可能不只来自接入哪个模型，更来自它如何把模型组织成一套可靠的生产系统。  
  
官方技术文章：

> ![Link card preview](<暴金佳%20(@bobzyyk).assets/image-01.jpg>)
> 
> 🔗 [**Harness Adapters for All, Now!**](https://t.co/8qXLudjvBu)
> 
> _From huggingface.co_