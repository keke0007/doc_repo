---
author: "苏茶"
handle: "@Suercha007"
source: "https://x.com/Suercha007/status/2128024397059670499"
date: 2026-12-02T07:12:07.000Z
type: thread
likes: 24
reposts: 4
replies: 5
bookmarks: 19
views: 1157
---
# 苏茶 (@Suercha007)

除了DeepEval, 还有一个逃不脱的评测框架，Ragas，主打的就是做RAG评测，16.5k 🌟，和DeepEval搭配使用，几乎能涵盖常见的评测场景，没有的指标则自定义。  
  
评测场景包括：RAG、Agent 与工具调用、SQL、多模态、通用自定义、传统 NLP 对比。核心思想只有一句：让 LLM 按命题拆解来打分，回答无依据就判零分。  
  
一、RAG 评测  
1. 上下文精确度 Context Precision — 检索到的上下文里，相关片段是否被排在更前面。  
2. 上下文召回 Context Recall — 参考答案里的每一条，能否在检索上下文中找到依据。  
3. 上下文实体召回 Context Entities Recall — 期望答案里的实体，有多少真的出现在检索上下文里。  
4. 噪声敏感度 Noise Sensitivity — 检索结果里混进无关内容时，模型答错的比率，越低越好。  
5. 回答相关性 Response Relevancy — 回答与原始问题的相关程度。  
6. 忠实度 Faithfulness — 回答中的每个论断，是否都能从检索上下文中找到支持。  
7. 多模态忠实度 Multimodal Faithfulness — 图文回答是否忠于检索到的多模态上下文。  
8. 多模态相关性 Multimodal Relevance — 多模态输入输出与问题的相关程度。  
  
二、Agent 与工具调用评测  
1. 话题遵循度 Topic Adherence — 越界的问题有没有拒答，给出精确率、召回率和 F1。  
2. 工具调用准确度 Tool Call Accuracy — 工具序列和参数与期望轨迹是否完全一致。  
3. 工具调用 F1 Tool Call F1 — 不要求顺序，允许软匹配地给分。  
4. Agent 目标准确度 Agent Goal Accuracy — 只看最终状态，判断目标到底有没有达成。  
  
三、SQL 评测  
1. 执行级数据比对 Execution based Datacompy Score — 两条 SQL 都真跑，用 datacompy 比对结果集。  
2. SQL 语义等价 SQL Query Equivalence — 判断两条写法不同的 SQL 语义是否一致。  
  
四、NVIDIA 指标  
1. 答案准确度 Answer Accuracy — 与参考答案命中程度，双向判分。  
2. 上下文相关性 Context Relevance — 检索上下文与问题的相关程度。  
3. 回答扎根度 Response Groundedness — 回答是否扎根于给定上下文。  
  
五、自然语言对比  
1. 事实正确性 Factual Correctness — 拆成论断后比对，给出事实层的精确率、召回率和 F1。  
2. 语义相似度 Semantic Similarity — 向量层面的语义接近程度。  
3. 非 LLM 字符串相似度 Non LLM String Similarity — 不调模型的字符串相似度。  
4. BLEU 分数 BLEU Score — 经典机器翻译指标，n 元组重合。  
5. CHRF 分数 CHRF Score — 字符级 n 元组 F 值，对中文更友好。  
6. ROUGE 分数 ROUGE Score — 经典的召回导向摘要指标。  
7. 字符串存在 String Presence — 指定字符串是否出现在回答里。  
8. 完全匹配 Exact Match — 与参考答案是否一字不差。  
  
六、通用自定义  
1. 方面评判 Aspect Critic — 给它一个维度（比如无害性），它只回答是或否。  
2. 简单标准打分 Simple Criteria Scoring — 一句话标准，直接打分。  
3. 评分细则打分 Rubrics based scoring — 给一套评分细则，按细则逐条打分。  
4. 实例级细则打分 Instance specific rubrics scoring — 每个样本可以带自己的评分细则。  
  
七、其他  
1. 摘要质量 Summarization — 评估摘要是否覆盖要点、有无事实错误（事实错误）。

> ![Link card preview](<苏茶%20(@Suercha007).assets/image-01.jpg>)
> 
> 🔗 [**GitHub - vibrantlabsai/ragas: Supercharge Your LLM Application Evaluations**](https://t.co/os6KX3g9Bz)
> 
> _From t.co_

---

反面教材，这样的RAG项目千万别出现在你的简历上，能把面试官看yue的就是它！  
  
一般看第二条就不会往下看了，全篇没有一条和业务相关，大概率培训班交出来，霍霍人吗。

![Image](<苏茶%20(@Suercha007).assets/image-02.png>)