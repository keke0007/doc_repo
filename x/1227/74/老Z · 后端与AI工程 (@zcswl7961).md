---
author: "老Z · 后端与AI工程"
handle: "@zcswl7961"
source: "https://x.com/zcswl7961/status/2135341250131701951"
date: 2026-12-22T11:46:41.000Z
type: tweet
likes: 28
reposts: 6
replies: 2
bookmarks: 19
views: 1387
---
# 老Z · 后端与AI工程 (@zcswl7961)

Data Agent 的 NL2SQL 的问题根本不是模型不够强，而是让模型干了它不该干的活。  
  
结合目前的Data Agent 主流的设计思路，整理了 4 张生产级 NL2DSL2SQL 落地架构图，把完整链路拆透了  
  
具体的流程：  
1，职责切分：LLM 只出 DSL（只说“要什么”），网关做校验/时间翻译/权限注入，Cube + OSI Schema 编译底层 SQL（只说“怎么算”）。模型不是不会写错，是没有地方写错。  
2，闭集映射：9 个 DSL 字段精准对应 9 个 SQL 片段，词表里根本没有 JOIN/WHERE/GROUP BY。metrics[0] 1:1 绑死模型，ungrouped 一键切换聚合与明细。  
3，网关防线：时间区间统一在 Java 侧用日历库收敛，不做时区转换防月末偏移；同一布尔块严禁混用维度过滤（WHERE）与度量过滤（HAVING）。  
4，排障红线：按 stage 错误码精准定位断点，上线前死守三条红线（时间成对、跨模型首位对齐、明细自动补主键）。  
  
建议先马后看，相信你看了下面的图架构落成，详细你一定对于Data Agent 落地SQL 的场景有更深一层的理解。

![Image](<老Z%20·%20后端与AI工程%20(@zcswl7961).assets/image-01.jpg>)
![Image](<老Z%20·%20后端与AI工程%20(@zcswl7961).assets/image-02.jpg>)
![Image](<老Z%20·%20后端与AI工程%20(@zcswl7961).assets/image-03.jpg>)
![Image](<老Z%20·%20后端与AI工程%20(@zcswl7961).assets/image-04.jpg>)