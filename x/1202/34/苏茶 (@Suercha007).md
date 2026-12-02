---
author: "苏茶"
handle: "@Suercha007"
source: "https://x.com/Suercha007/status/2127589192414953613"
date: 2026-12-01T02:22:46.000Z
type: tweet
likes: 280
reposts: 52
replies: 25
bookmarks: 343
views: 15775
---
# 苏茶 (@Suercha007)

DeepEval 是我目前见过指标最全的 LLM 评测框架，日常工作中用的也是它，现在由19.7k 🌟  
  
评测场景包括：自定义指标、Agent、语音 Agent、多轮对话、RAG、MCP、多模态评测。  
  
它包含大量即用型 LLM 评估指标，由你选择的任意 LLM、统计方法或在本地机器上运行 的 NLP 模型驱动，覆盖所有用例：  
  
一、通用-自定义指标  
1. JevEval — 由 Jev 打分，一个 System One 模型用校准概率而不是生成文本来回答你的问题。  
2. G-Eval — 有研究支撑的 LLM 即裁判指标，可按任意自定义标准评测，准确度接近人类。  
3. DAG — 基于图的确定性 LLM 即裁判指标构建器。  
  
二、AI Agent评测  
1. 任务完成度 Task Completion — 评估 AI agent 是否达成了目标。  
2. 工具正确性 Tool Correctness — 检查是否以正确的参数调用了正确的工具。  
3. 目标准确度 Goal Accuracy — 衡量 agent 达成预期目标的准确程度。  
4. 步骤效率 Step Efficiency — 评估 agent 是否采取了不必要的步骤。  
5. 计划遵循度 Plan Adherence — 检查 agent 是否遵循了预期计划。  
6. 计划质量 Plan Quality — 评估 agent 计划的质量。  
7. 工具使用 Tool Use — 衡量工具使用质量。  
8. 参数正确性 Argument Correctness — 验证工具调用参数 。  
  
三、语音 Agent评测  
1. 响应性 Agent Responsiveness — 检查语音 agent 在被搭话时是否作出了响应。  
2. 轮次自然度 Turn-Taking Naturalness — 衡量整通电话里的响应延迟和打断情况。  
3. 语音自然度 Voice Naturalness — 评估语音 agent 听起来是否自然。  
4. 转写准确度 Transcription Accuracy — 检查语音转文字有没有正确听清来电者。  
5. 音频毛刺 Audio Glitch — 检测语音 agent 说话中的音频异常。  
  
四、多轮对话  
1. 知识保持 Knowledge Retention — 评估聊天机器人是否在整段对话中保持着事实信息。  
2. 对话完整度 Conversation Completeness — 衡量聊天机器人在整段对话中是否满足了用户需求。  
3. 轮次相关性 Turn Relevancy — 评估聊天机器人是否在整段对话中持续给出相关回复。  
4. 轮次忠实度 Turn Faithfulness — 检查多轮回复是否有检索上下文作为事实依据。  
5. 角色遵循度 Role Adherence — 评估聊天机器人是否在整段对话中保持着既定角色。  
  
五、RAG评测  
1. 答案相关性 Answer Relevancy — 衡量输出与输入的相关程度。  
2. 忠实度 Faithfulness — 评估 RAG 管道的输出是否与检索上下文事实一致。  
3. 上下文召回 Contextual Recall — 衡量检索上下文与期望输出的吻合程度。  
4. 上下文精确度 Contextual Precision — 评估检索上下文中相关的节点是否被排在更前。  
5. 上下文相关性 Contextual Relevancy — 衡量检索上下文对输入的整体相关性。  
6. RAGAS — 答案相关性、忠实度、上下文精确度和上下文召回四者的均值 。  
  
六、MCP评测  
1. 任务完成度 MCP Task Completion — 评估基于 MCP 的 agent 完成任务的有效程度。  
2. MCP 使用 MCP Use — 衡量 agent 使用可用 MCP server 的效果。  
3. 多轮 MCP 使用 Multi-Turn MCP Use — 评估跨对话轮次的 MCP server 使用情况。  
  
七、多模态  
1. 文生图 Text to Image — 基于语义一致性和感知质量评估图像生成质量。  
2. 图像编辑 Image Editing — 基于语义一致性和感知质量评估图像编辑质量。  
3. 图像一致性 Image Coherence — 衡量图像与配套文本的契合程度。  
4. 图像有用性 Image Helpfulness — 评估图像对理解文本的帮助程度。  
5. 图像引用 Image Reference — 评估文本中对图像的引用或解释是否准确。  
  
八、其他  
1. 幻觉 Hallucination — 检查 LLM 是否针对给定上下文生成事实正确的内容。  
2. 摘要 Summarization — 评估摘要是否事实正确并包含必要细节。

> ![Link card preview](<苏茶%20(@Suercha007).assets/image-01.jpg>)
> 
> 🔗 [**GitHub - confident-ai/deepeval: The LLM Evaluation Framework**](https://t.co/APXSuO5oAf)
> 
> _From github.com_