---
author: "Kxians"
handle: "@xulijian1994"
source: "https://x.com/xulijian1994/status/2130492708989128901"
date: 2026-12-09T02:40:19.000Z
type: tweet
likes: 107
reposts: 16
replies: 8
bookmarks: 165
views: 9406
---
# Kxians (@xulijian1994)

卧槽，国产开源项目 SAG2 把知识库的技术路线重新走了一遍  
  
没有 Embedding，没有向量数据库，不需要提前让大模型理解文档，整个知识库的原文与索引就存在一个 SQLite 文件里  
  
官方实测数据相当离谱：  
  
同样的 11656 个文本片段，上一代 SAG 建库需要 4.57 小时，消耗 2826 万 Token，SAG2 只需要 2.36 秒，建库模型消耗为 0  
  
建库速度提升约 7000 倍  
  
在包含 51 万份文档的企业级检索测试中，前十条结果的证据召回率：  
  
传统向量检索：46%  
BM25：68.4%  
SAG2：81.1%  
  
基于 SAG2 开发的 SAG Wiki 已经开源，支持本地文件夹、跨文档检索、原文溯源，还提供了 Codex、Claude Code、OpenCode 可以直接安装的 Skill  
  
本质上就是让 Agent 多了一套高效的文件检索能力，连语义检索所需的判断模型也可以自行配置  
  
RAG 没死，但以后谁再告诉你做 AI 知识库必须先部署一套向量数据库，你可以把这个项目甩给他

> ![Link card preview](<Kxians%20(@xulijian1994).assets/image-01.jpg>)
> 
> 🔗 [**GitHub - Zleap-AI/SAG-Wiki: A lightweight knowledge base for people and agents, with ultra fast...**](https://t.co/xk8f1EBCbe)
> 
> _From github.com_