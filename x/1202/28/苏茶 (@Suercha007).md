---
author: "苏茶"
handle: "@Suercha007"
source: "https://x.com/Suercha007/status/2127701495454015622"
date: 2026-12-01T09:49:01.000Z
type: tweet
likes: 65
reposts: 12
replies: 10
bookmarks: 61
views: 5196
---
# 苏茶 (@Suercha007)

Langfuse 是我一直在用的AI 工程平台，38k 星，核心就两块，观测和评测！这个项目对agent开发者非常重要！  
  
1. 观测。原生 OpenTelemetry，不绑框架，接进去就是一棵完整的调用树，每一次 LLM 调用、工具调用、检索、子 agent 交接都单独成节点，延迟、token、成本逐层拆得开。线上哪条链路慢、哪一步最烧钱，一眼能看出来。支持自托管，Postgres 存业务、ClickHouse 存 trace、Redis 做缓存、MinIO 放对象，数据不出自己的机器。  
  
2. 评测。打分来源有五种，LLM 当裁判、代码评估器直接判、把线上用户点赞点踩的反馈采回来、人对着 trace 打标、通过 API 和 SDK 接自建的流水线。再套上 Datasets 和 Experiments，能把测试集固化成回归集，上线前跑一遍，上线后拉新 trace 再跑。  
  
哪个 case 分数低，点进去就是那一次调用的完整上下文，Prompt、检索结果、工具返回、花了多少钱全看得到，不用再翻日志对时间戳。  
  
它跟 DeepEval 不是一类东西。DeepEval 走 pytest 套路，指标写成测试用例，CI 里跑，挂了就拦。Langfuse 是数据驱动，指标没那么细，但观测和评测共用一个底座。

> ![Link card preview](<苏茶%20(@Suercha007).assets/image-01.jpg>)
> 
> 🔗 [**GitHub - langfuse/langfuse:  Open source AI engineering platform: AI Gateway, agent observabili...**](https://t.co/bEr7JtA4NS)
> 
> _From t.co_