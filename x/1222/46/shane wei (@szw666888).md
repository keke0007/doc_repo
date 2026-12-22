---
author: "shane wei"
handle: "@szw666888"
source: "https://x.com/szw666888/status/2134597371241918860"
date: 2026-12-20T10:30:46.000Z
type: thread
likes: 69
reposts: 13
replies: 4
bookmarks: 50
views: 3072
---
# shane wei (@szw666888)

老板看你本地跑通一个 Agent Demo，拍着肩膀说“挺好，下周接进正式业务吧”。  
  
别急着点头，把这张图甩给他看就行。  
  
你本地跑的其实只有中间那一小块，真要上生产，外面得裹好几层硬骨头：  
  
前面要补 WAF 限流、JWT/RBAC 鉴权，还有拦提示词注入和敏感信息的输入护栏；  
  
中间拿 FastAPI + LangGraph 兜住状态和步数限制，调工具要走授权、关键动作要人工审批、Token 要卡预算；  
  
下面模型路由、带权限控制的 RAG 和工具、Redis 和数据库缓存全得拆开；  
  
最后出门前再做输出校验、脱敏和事实核查，全程挂着  
  
LangSmith / Datadog / OpenTelemetry 做监控审计，不然上线抽风你连锅在哪一层都找不到。  
  
汉化精简版直接存手机里。下次再有人说“接个大模型不就两天活吗”，照着这张图报排期。

![Image](<shane%20wei%20(@szw666888).assets/image-01.jpg>)

---


![Image](<shane%20wei%20(@szw666888).assets/image-02.jpg>)