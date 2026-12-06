---
author: "Ethan 恩宇"
handle: "@UPing123zzz"
source: "https://x.com/UPing123zzz/status/2129095290397577401"
date: 2026-12-04T08:21:27.000Z
type: tweet
likes: 9
reposts: 3
replies: 2
bookmarks: 5
views: 448
---
# Ethan 恩宇 (@UPing123zzz)

最近看到一份质量不错的 AI Engineering 面试题库，比起单纯的面试八股文，我觉得它更适合作为 AI 应用工程师的能力自查清单。  
  
整个题库覆盖了 14 个技术与实践方向：  
  
• LLM 基础原理  
• Prompt Engineering  
• RAG 检索增强生成  
• AI Agent 与智能体系统  
• Fine-tuning 与模型适配  
• 向量数据库与 Embedding  
• AI System Design  
• LLMOps 与生产环境  
• Evaluation 与 Testing  
• AI 安全与伦理  
• 多模态 AI  
• AI 基础设施与可扩展性  
• 编程与工程实践  
• 行为面试与业务场景分析  
  
但我更建议大家关注其中的场景题，而不是单纯背诵技术概念。  
  
比如，什么是 RAG，这个问题现在几乎每个 AI 开发者都能回答。  
  
但如果企业知识库的回答准确率突然下降，你如何判断是文档解析、Chunking、Embedding、检索召回、Reranking，还是模型生成环节出了问题？  
  
知道 Agent Loop 的运行原理也不难。  
  
但如果一个 Agent 执行了二十分钟，在最后一个环节发生异常，你如何恢复任务状态？如何避免重复调用工具？如何保证已经执行的业务操作不会再次发生？  
  
再比如：  
  
模型升级之后，Benchmark 分数提高了，真实用户却反馈体验变差，你该如何排查？  
  
长上下文模型越来越便宜，什么情况下仍然需要 RAG？  
  
一个复杂的 Multi-Agent 系统比简单方案准确率更高，但成本和维护难度也更高，你会如何选型？  
  
这些问题没有标准化的万能答案，需要结合具体业务、系统架构、数据质量和资源约束进行判断。  
  
这也是 AI Engineering 和单纯学习 AI 技术之间的区别。  
  
我自己从非科班转向 AI，参与企业 AI 应用开发的过程中，也越来越意识到，很多知识只有在实际遇到问题之后，才能真正理解。  
  
没有经历过工具调用失败，很难理解异常处理的重要性；没有遇到过任务重复执行，很难理解幂等性；没有建立过评测体系，也很难判断一次所谓的模型优化究竟有没有效果。  
  
所以，与其把这份题库当成面试前需要突击背诵的资料，不如把它当成一份长期的学习地图。  
  
每遇到一道不会的问题，就尝试在自己的项目中复现这个场景，理解问题产生的原因，研究不同的解决方案，再比较它们的优缺点。  
  
尤其是在 AI Coding 时代，代码实现正在变得越来越容易，但问题定义、系统设计、故障排查和技术取舍，并没有因此变得简单。  
  
对于 AI Engineer、Agent Engineer 和 FDE 而言，真正值得积累的，是一套能够迁移到不同项目中的工程认知，而不是对某个框架的熟练程度。  
  
面试只是检验能力的一种方式。  
  
更重要的是，当真实业务遇到这些问题时，你是否真的有能力解决它们。  
  
GitHub 开源题库：  
  
[github.com/amitshekhariit…](https://github.com/amitshekhariitbhu/ai-engineering-interview-questions)

> **Amit Shekhar (@amitiitbhu)**
> 
> AI Engineering Interview Questions and Answers  
>   
> - LLM Fundamentals  
> - Prompt Engineering  
> - Retrieval-Augmented Generation (RAG)  
> - AI Agents and Agentic Systems  
> - Fine-Tuning and Model Adaptation  
> - Vector Databases and Embeddings  
> - AI System Design  
> - LLMOps and Production AI  
> -