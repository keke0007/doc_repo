---
author: "Tao Wang"
handle: "@Tao100086"
source: "https://x.com/Tao100086/status/2130867006060773682"
date: 2026-12-10T03:27:38.000Z
type: thread
likes: 10
reposts: 2
replies: 3
bookmarks: 24
views: 15594
---
# Tao Wang (@Tao100086)

Datadog 工程师 Bill 在 Agentic AI Foundation 分享（From Vibes To Data: Evaluating Agents on Your Real Work）开场提到Datadog 前端 Monorepo 团队删光了仓库里所有 CLAUDE.md 和 AGENTS.md，结果智能体表现反而上升、成本下降。  
  
其实很多团队都熟悉：内部涌现了大量 MCP、Skill、插件和引导文档，但没人能拿数据回答，哪个模型或 MCP 更好？新加的 Skill 对Agent的工作到底是提分还是拖后腿？  
  
SWE-bench、Terminal-Bench 这类公开榜单也解决不了问题。大公司有大量专有框架、内部平台和工程规范，全不在模型训练数据里，仓库内部采用度也参差不齐；Agent 就算写出“能跑通”的 PR，只要不符合内部规范，工程师照样得花大把时间返工。  
  
于是 Datadog 搭了一套基于真实云端开发环境（Workspaces）与真实任务的评测平台 ADEEP，用“确定性检查 + LLM-as-a-Judge 细粒度打分”每晚跑全量回归、建基线和标准差，把 Agent 工程从“凭感觉”变成“用数据说话”。  
  
用这套平台，给出了几个很实在的数据结论：  
  
- 默认模型从 Opus 切到 Sonnet：依据 ADEEP 数据，将 Claude Code 和内部 Skill 市场的默认模型全切换为 Sonnet，每月节省约 65 万美元（在许多推理复杂度不高、更吃内部上下文质量的任务上，只要上下文给对，Sonnet 表现不输甚至经常超过 Opus）。  
  
- 前端仓清空引导文档：全删后表现反升、成本下降；之后团队改成“按需逐条加回，每加一点都用评测验证”。  
  
- 减少工具调用 Token 的工具实测分化：几个月前实测 Caveman、RTK 反而增加了总 Token 消耗（Bill 也补充现在可能已有改进）；同类工具 Headroom 则实打实省下约 25% Token，且推广到一线工程师后的生产数据与评测结果高度一致。  
  
- 避坑第三方模型路由：测试了某专为 Claude Code 优化的第三方路由方案，结果反而推高成本、拉低得分，果断放弃。  
  
这个测评是一个很有意思的思路，有兴趣的友友可以看一下。  
  
原视频链接：  
[youtube.com/watch?v=6UURsa…](https://youtube.com/watch?v=6UURsah7IfE)  
B站中英文双语：  
[bilibili.com/video/BV1qTCez…](https://bilibili.com/video/BV1qTCezUE5W/)

> ![Link card preview](<Tao%20Wang%20(@Tao100086).assets/image-01.jpg>)
> 
> 🔗 [**From Vibes To Data Evaluating Agents on Your Real Work**](https://t.co/5yKRqz09Z7)
> 
> _From youtube.com_

---

视频中提及的那篇文章：How Datadog saves over $1 million each month by optimizing AI usage（作者：Bowen Chen）  
博客链接：

> ![Link card preview](<Tao%20Wang%20(@Tao100086).assets/image-02.jpg>)
> 
> 🔗 [**How Datadog saves over $1 million each month by optimizing AI usage | Datadog**](https://t.co/7ny16SlEv1)
> 
> _From datadoghq.com_