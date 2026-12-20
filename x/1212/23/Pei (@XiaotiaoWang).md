---
author: "Pei"
handle: "@XiaotiaoWang"
source: "https://x.com/XiaotiaoWang/status/2131208667076923659"
date: 2026-12-11T02:05:16.000Z
type: tweet
likes: 15
reposts: 2
replies: 7
bookmarks: 12
views: 1075
---
# Pei (@XiaotiaoWang)

用开源 MinerU 配合本地模型离线审几百页扫描 PDF 合同，不用把机密文件传给云端网页 AI，也不花几百块买商业 PDF OCR 会员，1 分钟精准标出违约和续约暗坑。  
  
大文档直接硬塞进本地模型肯定爆显存，拆成 3 步稳跑：  
  
1、先跑开源 MinerU（或 Docling）把多栏扫描 PDF 和复杂表格批量转成干净的 Markdown，合并单元格和金额数字保留度极高；  
  
2、用 Python 脚本按章节切块，同时用关键词（违约、赔偿、自动续约、付款周期、单方解约）先筛出真正带风险的 10–20 页核心段落；  
  
3、只把筛出的高风险段落分批喂给本机 14B/32B 模型，输出“条款原文 + 风险点 + 修改建议”对照表，全程显存稳稳不溢出。  
  
常跟标书、财报和法务合同打交道的人，配好这套纯离线流水线，审一份长合同能省半天眼力。