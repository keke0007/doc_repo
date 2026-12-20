---
author: "shane wei"
handle: "@szw666888"
source: "https://x.com/szw666888/status/2134165846838947866"
date: 2026-12-18T06:30:32.000Z
type: tweet
likes: 580
reposts: 109
replies: 19
bookmarks: 731
views: 35349
---
# shane wei (@szw666888)

2027 年的 AI 工程师面试，90% 都绕不开这 30 个核心考点。  
  
建议先收藏慢慢刷。  
  
一、模型基础与上下文控制（1-7）  
  
1. Transformer 架构：自注意力、多头注意力、位置编码（RoPE）、残差连接，以及 Transformer 为什么取代了 RNN。  
  
2. 分词与向量表示（Tokenization & Embeddings）：BPE、SentencePiece、Token 上限、稠密向量与稀疏向量的差别，以及余弦相似度。  
  
3. 上下文窗口与注意力瓶颈：中间遗忘（lost-in-the-middle）、注意力的平方级计算开销、滑动窗口注意力，以及超长上下文的取舍。  
  
4. 上下文工程（Context Engineering）：决定把什么放进提示词、怎么压缩历史对话、动态召回，以及控制 Token 预算。  
  
5. 提示词工程（Prompt Engineering）：系统提示词和用户提示词的边界、少样本示例（few-shot）、提示词版本管理，以及脆弱的提示词为什么一上生产就碎。  
  
6. 结构化输出与受限解码：JSON Schema、语法受限生成，以及怎么保证每次输出格式都合法。  
  
7. 推理模型与测试时计算（Test-Time Compute）：思维链、校验循环、思考预算，以及什么场景根本不值得为推理模型多花延迟。  
  
本模块免费学习资料：  
图解 Transformer 经典入门（Jay Alammar）：  
[jalammar.github.io/illustrated-tr…](https://jalammar.github.io/illustrated-transformer/)  
Anthropic 官方《Effective Context Engineering for AI Agents》：  
[anthropic.com/engineering/ef…](https://anthropic.com/engineering/effective-context-engineering-for-ai-agents)  
  
二、RAG 与混合检索（8-11）  
  
8. RAG 基础链路：文档解析、切块策略、重叠长度（overlap）、元数据过滤，以及什么时候该用 RAG、不该硬上微调。  
  
9. 进阶 RAG：查询改写（query rewriting）、假设性文档生成（HyDE）、上下文增强检索（Contextual Retrieval）、父子切块，以及 Agentic RAG。  
  
10. 向量数据库与索引：HNSW、IVF、扁平索引，召回率和延迟之间的取舍，以及大数据量下的元数据过滤。  
  
11. 混合检索与重排（Hybrid Search & Reranking）：把 BM25 关键词检索和向量检索拼在一起、倒数排名融合（RRF），以及 Cross-Encoder 重排模型。  
  
本模块免费学习资料：  
Anthropic 官方《Contextual Retrieval》混合检索实战：  
[anthropic.com/news/contextua…](https://anthropic.com/news/contextual-retrieval)  
  
三、Agent 工程、工具协议与多 Agent（12-17）  
  
12. 工具调用与函数执行（Tool Calling）：JSON 工具定义、并行工具调用、失败重试，以及怎么兜住动不动超时报错的外部 API。  
  
13. MCP（模型上下文协议）：用统一协议把模型接上外部工具、应用和数据源，省掉一堆各写各的胶水代码。  
  
14. AI Agent 与控制循环：ReAct、先规划再执行（plan-and-execute）、反思循环、终止条件，以及怎么防住死循环。  
  
15. Agent 记忆系统：工作记忆、情景记忆和语义记忆的区别、历史摘要，以及跨会话持久化保存用户状态。  
  
16. 多 Agent 编排：路由模式和主管模式（router vs supervisor）、任务交接（handoffs）、共享状态，以及什么时候一个配齐工具的单 Agent 反倒赢过一堆子 Agent。  
  
17. 编程与操作电脑的 Agent（Coding & Computer-Use）：沙箱隔离执行、代码仓库索引、Bash 和浏览器操作循环，以及跑失败后的恢复机制。  
  
本模块免费学习资料：  
Anthropic 官方《Building Effective Agents》：  
[anthropic.com/research/build…](https://anthropic.com/research/building-effective-agents)  
MCP 官方协议文档：  
[modelcontextprotocol.io](https://modelcontextprotocol.io)  
Hugging Face 免费 AI Agents 课程：  
[huggingface.co/learn/agents-c…](https://huggingface.co/learn/agents-course)  
  
四、微调、对齐、蒸馏与模型结构（18-22）  
  
18. 微调与参数高效微调（PEFT）：全量微调、LoRA 和 QLoRA 对比，训练数据清洗、灾难性遗忘，以及微调到底什么时候才划算。  
  
19. 后训练与对齐（Post-Training & Alignment）：SFT、RLHF、DPO、GRPO、奖励黑客（reward hacking），以及模型怎么学会听指令和做推理。  
  
20. 知识蒸馏与合成数据：师生模型训练、生成合成数据对，以及把前沿大模型的能力压进小模型里。  
  
21. 混合专家架构（MoE）：稀疏路由、激活参数和总参数的区别、负载均衡，以及 MoE 为什么能把推理成本打下来。  
  
22. 量化与模型压缩：FP16、FP8、INT8、INT4、AWQ、GPTQ，以及精度、显存占用和推理速度三者怎么权衡。  
  
本模块免费学习资料：  
Maxime Labonne 开源 LLM 完整课程（带 Colab 实操）：  
[github.com/mlabonne/llm-c…](https://github.com/mlabonne/llm-course)  
  
五、推理引擎与低延迟部署（23-25）  
  
23. 大模型推理机制：预填充（prefill）和解码（decode）两个阶段、KV Cache、PagedAttention、连续批处理（continuous batching），以及显存带宽瓶颈。  
  
24. 服务部署与延迟优化：首字延迟（TTFT）、单 Token 耗时（TPOT）、投机解码、前缀缓存、vLLM / SGLang，以及多模型路由。  
  
25. 多模态模型：视觉语言模型（VLM）、原生音频和端到端语音对话、多模态分词，以及跨模态延迟控制。  
  
本模块免费学习资料：  
vLLM 官方文档（PagedAttention 与批处理）：  
[docs.vllm.ai](https://docs.vllm.ai)  
SGLang 官方文档（RadixAttention 前缀缓存与受限解码）：  
[docs.sglang.ai](https://docs.sglang.ai)  
  
六、评测、安全、可观测与生产稳定（26-30）  
  
26. 大模型评测与基准（Evals）：黄金测试集、确定性代码校验、大模型当裁判（LLM-as-judge）、回归测试套件，以及为什么靠人眼“看着差不多”一上规模就失灵。  
  
27. 幻觉治理：基于原文溯源（grounding）、引用核验、拒答阈值调优，以及把“检索没找对”和“模型自己瞎编”两类错误分开定位。  
  
28. 安全与护栏（Security & Guardrails）：提示词注入、经由工具带进来的间接注入、越狱攻击、敏感隐私脱敏（PII），以及最小权限原则。  
  
29. 可观测性与排障（Observability）：追踪多步 Agent 的完整调用链、记录提示词和工具出入参、拆解每一步延迟，以及在本地重放线上故障。  
  
30. 成本、缓存与生产可靠性：提示词缓存和语义缓存、兜底降级模型、限流、流式交互体验，以及算清单次任务的真实单位成本。  
  
本模块免费学习资料：  
Hamel Husain 的 AI 评测总览 FAQ：  
[hamel.dev/blog/posts/eva…](https://hamel.dev/blog/posts/evals-faq/)  
OWASP LLM 应用十大安全风险指南：  
[genai.owasp.org/llm-top-10/](https://genai.owasp.org/llm-top-10/)  
Langfuse 开源追踪与评测文档：  
[langfuse.com/docs](https://langfuse.com/docs)

> **Suraj Sharma (@suraj_sharma14)**
> 
> 90% of AI Engineer interviews going into 2027 boil down to these 30 concepts:  
>   
> 1/ Transformer Architecture: self-attention, multi-head attention, positional encoding (RoPE), residual connections and why transformers replaced RNNs  
>   
> 2/ Tokenization & Embeddings: BPE, SentencePiece,