---
author: "Pei"
handle: "@XiaotiaoWang"
source: "https://x.com/XiaotiaoWang/status/2132354973816193100"
date: 2026-12-14T06:00:17.000Z
type: tweet
likes: 13
reposts: 1
replies: 13
bookmarks: 10
views: 1763
---
# Pei (@XiaotiaoWang)

一提知识库就往向量库里切块塞 PDF，Agent 召回的全是断章取义碎片。  
  
做过真实企业或个人 Agent 知识库踩过坑就知道，向量 RAG 只是最粗暴的兜底手段，好用的知识库反而是极简的文件系统工程。  
  
把所有长期事实、接口约定和排障记录按主题落成纯文本 Markdown，用一层极薄的目录索引指向唯一权威正文，彻底杜绝同一件事散落在五份过时文档里互相打架。几千篇文档以内直接用 ripgrep 或 SQLite FTS5 按标题和符号精准召回，比硬套向量嵌入快十倍还不丢上下文。  
  
再给每条事实标清更新日期和定时淘汰机制，比换十个向量数据库管用得多。