---
author: "老Z · 后端与AI工程"
handle: "@zcswl7961"
source: "https://x.com/zcswl7961/status/2135954872055026001"
date: 2026-12-24T04:25:00.000Z
type: tweet
likes: 29
reposts: 1
replies: 7
bookmarks: 24
views: 1318
---
# 老Z · 后端与AI工程 (@zcswl7961)

整理了一张《Agent 线上翻车 4 层 Trace 排障图》，遇到答慢、答歪、账单异常别上来就盲改提示词，按层往下查 5 分钟定界：  
  
• L1 网关层：TTFT 首字延迟、排队深度、429 限流率、缓存命中率  
• L2 编排层：状态机流转路径、工具循环步数、异常中断点  
• L3 工具层：入参 Schema 合规率、上游 RT、空值/错单位返回  
• L4 业务层：召回片段相关性、拒答触发率、用户最终采纳/回退  
  
排障先定层再动刀，别让 Prompt 背全链路的锅。（建议先存图，下午架构评审对照）

![Image](<老Z%20·%20后端与AI工程%20(@zcswl7961).assets/image-01.jpg>)