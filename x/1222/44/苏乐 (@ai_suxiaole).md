---
author: "苏乐"
handle: "@ai_suxiaole"
source: "https://x.com/ai_suxiaole/status/2134620641932534030"
date: 2026-12-20T12:03:15.000Z
type: tweet
likes: 227
reposts: 39
replies: 11
bookmarks: 330
views: 20919
---
# 苏乐 (@ai_suxiaole)

直接抄作业！Orca CEO 的 4 个常驻 Bot 配置：派活、修 Bug、发版全自动！  
  
每个常驻 Bot 带着自己的 `SOUL.md` 使命，只负责派活和验收；真正写代码交给独立 `git worktree` 里的一次性 Worker，写完就删，互不干扰。  
  
怎么配、怎么跑，直接拆解：  
  
01｜4 个常驻 Bot 的分工与节奏  
- Eng - Jeff Dean（个人首席工程师）  
使命是“清空 CEO 的所有 task”。每 15 分钟扫一遍 GitHub 和 Slack 主动找活，看到 Linear 上指派给她的票，自动开 worktree 修掉。  
- team-triage-bot（每日晨会分诊员）  
每天早上 10 点晨会前跑一次，用 Grok 扫 X，连同 GitHub issues 和 Slack 收拢三路反馈，自动排出 P0 写进 Linear 并 @ 对应工程师。  
- bot-release-manager（整点发布质检员）  
每小时整点扫一次新合入的 commits，自动跑测试并按团队标准做 Code Review，重点盯手机/桌面兼容和 Claude Code / Codex 兼容；发现问题直接发 Slack、建 Linear 票。  
- Team UX Engineer（全组共用 UX 评审）  
团队共用，所有人都能改它的 soul 和 memory。凡是用户可见的改动，写代码前必须先出 3–4 套并排的 HTML 方案（含现状），绝不只给一个选项，拍板后再派 Worker 动手。  
  
02｜跨模型修 Bug 的 Slack 实战派活  
遇到 Bug 时，直接在 Slack 线程里 @ `bot-release-manager` 下指令：  
> @bot-release-manager ask a gpt-6.3-astra worker to solve this, and then ask Fable to review it, and then astra to do review loop until it's ready to land. create PR and merge it and request for cherrypick.  
  
链路非常清晰：Astra 写代码 → Fable 审查 → 循环修到能合入 → 提 PR 合并并申请 cherrypick，全程不用人盯。  
  
03｜`SOUL.md` 里最值得抄的 3 条硬规则  
- 先看方案再写码：前端/交互改动必须并排给 3–4 版 HTML 原型，拍板后才派 Worker。  
- 拒绝静默降级：先记录自己的判断，再调独立模型（如 `agy neon medium`）给反馈；跑不通就报具体错误，绝不允许静默回退到 Opus。  
- 设好收敛上限：严格遵守 2–4 轮收敛上限，不收敛直接升级人工；PR 就绪后立刻请 Team Eng Reviewer 做正式审查，审完再汇报。  
  
把常驻 Bot 当成带 KPI 的“管理者”，把具体编码拆给用完即焚的 Worktree Worker，这才是多 Agent 落地的正确姿势。

![Image](<苏乐%20(@ai_suxiaole).assets/image-01.jpg>)