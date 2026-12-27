---
author: "苏茶"
handle: "@Suercha007"
source: "https://x.com/Suercha007/status/2135749600451637273"
date: 2026-12-23T14:49:19.000Z
type: tweet
likes: 165
reposts: 19
replies: 6
bookmarks: 176
views: 13715
---
# 苏茶 (@Suercha007)

大家发现了吗， Agent 工程里最值得去抄的，不是 System Prompt，而是Harness中间件!  
  
看 DeerFlow最有启发的一点：它没有把安全、重试、预算、压缩全塞进 Agent 主循环，而是拆成一个个小中间件。  
  
一条典型调用链是：  
用户输入 → 上下文注入 → 模型 → 工具调用 → 安全审计 → 工具执行 → 结果清洗 → 回填模型 → 循环/预算/压缩 → 收尾审计  
  
1️⃣ 上下文注入：解决模型此刻该知道什么  
系统提示保持稳定，把会变化的内容按需注入：当前日期、召回记忆、显式激活的 Skills、上传文件、图片结果、必要的澄清问题。  
关键不是“多塞信息”，而是分清稳定前缀和动态上下文：用提醒消息或工具结果注入，而不是每轮重写 system prompt，既减少提示词污染，也方便前缀缓存和排查。  
  
2️⃣ 安全护栏：解决哪些输入不能信、哪些动作不能放  
分两个方向：模型收进来的内容要清洗，防提示注入、远程工具结果污染和 PII 泄漏；工具执行出去的动作要审计，比如 Bash 风险分级、写前先读、调用留回执。  
安全规则尽量用确定性代码兜底，不要交给模型“自觉”。  
  
3️⃣ 工具循环韧性：解决工具失败后 Agent 还能不能继续走。把工具异常转成模型能读懂的 ToolMessage，补齐缺失的 tool result，限制单次输出大小，检测无进展和死循环，限制子 Agent 数量。  
目标不是永远不报错，而是让错误可见、可恢复、不会拖垮整个上下文。  
  
4️⃣ 预算与兜底：解决跑飞、烧钱、空回复、被截断  
按 run 统计 Token / Cost，接近阈值先提醒，超过硬上限就停；对瞬态错误做重试、退避和模型 fallback；识别输出截断或安全终止，拦下不完整的工具调用；工具执行了但模型没回复时补兜底回复。这一层保证的是成本可预测、结束状态可预期。  
  
5️⃣ 压缩与记忆：解决长对话装不下，但关键状态不能丢。接近阈值先做摘要压缩；压缩前保存委派记录、Skills 和工具产物引用；真的超窗时只裁当前请求副本；一轮结束后异步把记忆 flush 出去。  
核心是：压缩但不丢证据，整理但不阻塞主循环。  
  
6️⃣ 可观测与审计：解决“出问题后到底哪一层错了”  
记录每一步：注入了什么、拦了什么、重试了什么、压缩了什么、工具结果从哪来。不是只打最终答案，而是让整条链路可回放、可追责、可调优。  
  
DeerFlow  
[github.com/bytedance/deer…](https://github.com/bytedance/deer-flow)  
  
#AIAgent #AgentHarness #DeerFlow #Middleware

> ![Link card preview](<苏茶%20(@Suercha007).assets/image-01.png>)
> 
> 🔗 [**GitHub - bytedance/deer-flow: An open-source long-horizon SuperAgent harness that researches,...**](https://t.co/MEi4QVc9fo)
> 
> _From github.com_