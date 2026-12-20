---
author: "苏茶"
handle: "@Suercha007"
source: "https://x.com/Suercha007/status/2134496292445593649"
date: 2026-12-20T03:49:07.000Z
type: tweet
likes: 24
reposts: 3
replies: 4
bookmarks: 34
views: 1745
---
# 苏茶 (@Suercha007)

最近整理了一份文档智能分析工具与框架清单，以开源项目为主，做 RAG、知识库或文档解析都可以先收藏：  
  
1. MinerU：把复杂 PDF、扫描件和 Office 文档转成适合大语言模型（LLM）使用的 Markdown/JSON，在中文、表格、公式和复杂版面方面表现较强。  
官网：[mineru.net](https://mineru.net) ｜ GitHub：[github.com/opendatalab/Mi…](https://github.com/opendatalab/MinerU)  
  
2. PaddleOCR：覆盖从轻量 OCR 到端到端文档解析的完整工具链，包括 PP-OCRv6、PP-StructureV3 和 PaddleOCR-VL，对中文和多语言的支持较好。  
官网：[paddleocr.com](https://paddleocr.com) ｜ GitHub：[github.com/PaddlePaddle/P…](https://github.com/PaddlePaddle/PaddleOCR)  
  
3. Docling：IBM 开源的多格式文档理解框架，支持 PDF、Office、HTML、图片、邮件和音视频，输出统一的 DoclingDocument，适合用于 RAG 知识库。  
文档：[docling-project.github.io/docling/](https://docling-project.github.io/docling/) ｜ GitHub：[github.com/docling-projec…](https://github.com/docling-project/docling)  
  
4. Marker：Datalab 开源的高精度 PDF 转 Markdown/JSON 工具，支持表格、公式、手写和多语言，并提供 CPU、GPU 和高精度模式。  
官网：[datalab.to](https://datalab.to) ｜ GitHub：[github.com/datalab-to/mar…](https://github.com/datalab-to/marker)  
  
5. LlamaParse：LlamaIndex 的托管文档解析平台，支持 90+ 文件类型、表格和图表、视觉定位和字段抽取，使用省心，但按页计费。  
官网：[llamaindex.ai/llamaparse](https://llamaindex.ai/llamaparse) ｜ SDK：[github.com/run-llama/llam…](https://github.com/run-llama/llama_cloud_services)  
  
6. LiteParse：LlamaIndex 开源的本地轻量解析器，搭配 8.1M 参数的 OCRia-nano-1，适合用 CPU 做第一轮解析，较难解析的文档再交给 LlamaParse。  
GitHub：[github.com/run-llama/lite…](https://github.com/run-llama/liteparse)  
  
7. OpenDataLoader PDF：面向 AI/RAG 的开源 PDF 解析器，提供确定性输出、阅读顺序、边界框（bbox）、表格和标题层级，并支持过滤提示注入，处理数字 PDF 速度较快。  
官网：[opendataloader.org](https://opendataloader.org) ｜ GitHub：[github.com/opendataloader…](https://github.com/opendataloader-project/opendataloader-pdf)  
  
8. Unstructured：企业级非结构化数据 ETL 框架，把 PDF、Word、HTML、邮件、音视频等拆成标题、正文、表格等元素，适合批量解析并导入 RAG。  
官网：[unstructured.io](https://unstructured.io) ｜ GitHub：[github.com/Unstructured-I…](https://github.com/Unstructured-IO/unstructured)  
  
9. MarkItDown：微软开源的轻量转换工具，能把 Office、PDF、HTML、CSV、ZIP、EPUB、YouTube 等转成 Markdown，适合快速原型和简单文档。  
GitHub：[github.com/microsoft/mark…](https://github.com/microsoft/markitdown)  
  
10. Xberg（原 Kreuzberg）：用 Rust 实现的文档内容抽取引擎，支持 115 种格式、OCR、表格、嵌入和结构化抽取，强调速度、跨语言和本地部署。  
官网：[xberg.io](https://xberg.io) ｜ GitHub：[github.com/xberg-io/xberg](https://github.com/xberg-io/xberg)  
  
11. RAGFlow：内置 DeepDoc 文档解析的 RAG 平台，支持版面、OCR、表格识别，并提供完整的知识库、检索和 Agent 工作流。  
官网：[ragflow.io](https://ragflow.io) ｜ GitHub：[github.com/infiniflow/rag…](https://github.com/infiniflow/ragflow)  
  
12. GLM-OCR：约 0.9B 的轻量文档视觉语言模型，擅长表格、代码、印章等复杂版面，采用 MIT 模型许可，支持 vLLM、SGLang 和 Ollama。  
GitHub：[github.com/zai-org/GLM-OCR](https://github.com/zai-org/GLM-OCR) ｜ 模型：[huggingface.co/zai-org/GLM-OCR](https://huggingface.co/zai-org/GLM-OCR)  
  
13. HunyuanOCR：腾讯开源的轻量 OCR 视觉语言模型，统一文档解析、文本定位、信息抽取和图文翻译，也支持通过 llama.cpp 在端侧部署。  
GitHub：[github.com/Tencent-Hunyua…](https://github.com/Tencent-Hunyuan/HunyuanOCR) ｜ 模型：[huggingface.co/tencent/Hunyua…](https://huggingface.co/tencent/HunyuanOCR)  
  
14. dots.mocr：小红书开源的 3B 文档解析模型，覆盖多语言、复杂表格和公式，还能把图表、界面和科研图转成 SVG。  
GitHub：[github.com/rednote-hilab/…](https://github.com/rednote-hilab/dots.mocr) ｜ 体验：[dotsocr.xiaohongshu.com](https://dotsocr.xiaohongshu.com)  
  
15. olmOCR：AI2 开源的文档线性化工具，适合英文论文、旧扫描件和训练语料制作，可处理多栏、公式、表格和手写内容。  
GitHub：[github.com/allenai/olmOCR](https://github.com/allenai/olmOCR) ｜ 项目页：[olmocr.allenai.org](https://olmocr.allenai.org)  
  
16. OCRmyPDF：给扫描 PDF 添加可搜索 OCR 文本层的实用工具，保留原页，适合归档和检索，但不处理高级版面和表格理解。  
文档：[ocrmypdf.readthedocs.io](https://ocrmypdf.readthedocs.io) ｜ GitHub：[github.com/ocrmypdf/OCRmy…](https://github.com/ocrmypdf/OCRmyPDF)

> 🔗 [**MinerU | 面向 Agent 和 RAG 的智能文档解析平台**](https://t.co/0yeAFWyvOq)
> 
> MinerU 是面向 Agent、RAG 和 LLM 的智能文档解析平台，支持 PDF、Word、PPT、Excel、图片和网页 URL 解析，可转换为 Markdown、JSON、LaTeX 等结构化结果。
> 
> _From mineru.net_