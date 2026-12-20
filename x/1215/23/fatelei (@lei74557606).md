---
author: "fatelei"
handle: "@lei74557606"
source: "https://x.com/lei74557606/status/2132001143647842591"
date: 2026-12-12T17:05:22.000Z
type: thread
likes: 8
reposts: 1
bookmarks: 7
views: 860
---
# fatelei (@lei74557606)

这篇是 Agno 的 Ashpreet Bedi 写的长文《The Proactive Agent Platform》。核心意思是：Agent 正在从等人派活，变成自己找活干。个人 Agent 只能放大一个人的产能，但公司里有一大堆不属于某个人的长尾活，比如文档跟不上发版、GitHub issue 堆着、同一个 Slack 问题答了六遍还没人写成指南。大家都觉得该做，但谁的优先级列表里都排不上。  
  
他的做法是给公司本身一个主动 Agent 平台，拆成这几块：  
  
- **Goal**：一句长期目标，比如“每次发版都把文档和示例同步上”。目标是持续的，做完一个版本也不算结束。每个 Goal 绑一组 Sources，告诉 Agent 去哪找活，比如 GitHub 仓库和 Slack 的 `#bugs`、`#feedback`。  
- **Routine 和 Subscription**：Routine 是定时去翻，比如早上 9 点挑最多两个 ROI 最高的 issue，下午 4 点跟进有没有 PR、能不能关掉。Subscription 是事件一来就动，发版了立刻改文档，用户刚报 bug、人还在的时候就开始查。  
- **Finding 和 Task**：Finding 是 Agent 把两头信息拼起来给你看，比如销售说客户在等生产凭证，工程说 demo 环境已经起来了。Task 是一件具体的活，Agent 也可以自己提议，人批一下就行。  
- **Super Agent**：上面再放一个总调度。每 15 分钟看一眼有没有需要人拍板的，没有就闭嘴。文中例子是它汇总了 GitHub 和 Slack 里同一个问题：Slack 线程里每次回复都得重新 @ agent。人只回了“去做”，以及“做成 opt-in，别人互相聊天时别插嘴”，后面派给 Claude Code、改代码、补文档都是它跟。  
  
他们把支撑这套东西的三块叫做 CompanyOS、Super Agent 和 Proactivity。现在同时开 10 个 coding agent，人往往还是那个调度员。这篇想说的是，调度这件事本身也可以交出去，人只做判断。

> **Ashpreet Bedi (@ashpreetbedi)**
> 
> ![Article cover](<fatelei%20(@lei74557606).assets/image-01.png>)
> 
> 📝 **The Proactive Agent Platform**
> 
> Agents are taking a jaw-dropping leap in utility, going from reactive (waiting for work) to proactive (identifying and executing work on their own).
> I remember the first time I used Claude Code. Even...

---

影之刃零粤语版心潮 / The TVB-style Cantonese version of Phantom Blade Zero's theme song, "Lake of the Heart" (Xin Hu). #PhantomBladeZero

![🎥 Video](<fatelei%20(@lei74557606).assets/image-02.jpg>)