---
author: "Xudong Han"
handle: "@Xudong07452910"
source: "https://x.com/Xudong07452910/status/2134807310421967184"
date: 2026-12-21T00:25:00.000Z
type: tweet
likes: 107
reposts: 16
replies: 9
bookmarks: 130
views: 9196
---
# Xudong Han (@Xudong07452910)

写了那么多 SKILL.md，有没有想过给自己的 Skill 库做一次消融实验？  
  
Google 最近用 Terminal-Bench 团队开源的 Agent 评测框架 Harbor，示范了如何判断一个 Skill 该留、该改，还是该删。  
  
他们设计了 6 个差旅报销任务，把公司内部的报销规则写进 SKILL.md，其他条件保持不变。  
  
两个 Gemini 模型各跑了 3 轮，加入 Skill 后，通过率均从 0% 提升到 100%。没有 Skill 时，Agent 反复寻找报销规则，输入 Token 消耗至少是前者的 30 倍。  
  
结合执行轨迹，还能进一步判断问题出在哪里。  
  
Agent 没打开 Skill 就失败了，可以优先优化 description。但是读完依然做错，就该检查正文里的指令。如果不加载也能稳定完成任务，就得重新审视评测任务，或者考虑删掉这个 Skill。  
  
Harbor 支持本地 Docker 运行，也可以接入 CI，同样的方法还能用于评测 Prompt、Memory 和 Harness。  
  
还是那句话，每次升级模型，都应该给自己的 Skill 库跑一轮回归测试。至于该怎么跑也非常重要，希望 Google 的这个工作可以给你带来一写启发。  
  
📎 [developers.googleblog.com/evaluating-san…](https://developers.googleblog.com/evaluating-sandbox-agents-with-harbor-on-gemini-platform/)  
  
💻 [github.com/harbor-framewo…](https://github.com/harbor-framework/harbor)

> ![Link card preview](<Xudong%20Han%20(@Xudong07452910).assets/image-01.jpg>)
> 
> 🔗 [**Google for Developers Blog - News about Web, Mobile, AI and Cloud**](https://t.co/ui4fevmbRv)
> 
> _From developers.googleblog.com_