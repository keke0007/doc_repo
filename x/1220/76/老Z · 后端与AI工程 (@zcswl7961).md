---
author: "老Z · 后端与AI工程"
handle: "@zcswl7961"
source: "https://x.com/zcswl7961/status/2133433256221823019"
date: 2026-12-17T05:25:00.000Z
type: tweet
likes: 32
reposts: 3
replies: 4
bookmarks: 31
views: 1687
---
# 老Z · 后端与AI工程 (@zcswl7961)

画了张《企业级 AI Agent 写操作安全闭环与幂等补偿时序图》，解决很多团队不敢让 Agent 真正调内部 ERP、CRM 写接口的死结  
  
1. 读写分级路由：查询类接口走只读从库并强制游标分页；涉及资金、审批、状态变更的写接口全部收口进统一写网关；  
2. 网关层硬注入与版本校验：剥夺模型传参权限，由网关注入真实租户凭证，执行前校验业务数据乐观锁版本号；  
3. 全局幂等键与逆向补偿：绑定 turn_id + tool_call_id 防重试双写，部分失败自动触发逆向补偿流水线。

![Image](<老Z%20·%20后端与AI工程%20(@zcswl7961).assets/image-01.jpg>)