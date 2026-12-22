---
author: "卡比卡比"
handle: "@jakevin"
source: "https://x.com/jakevin/status/2134614270927380843"
date: 2026-12-20T11:37:56.000Z
type: tweet
likes: 147
reposts: 16
replies: 17
bookmarks: 131
views: 16756
---
# 卡比卡比 (@jakevin)

刚才在卡比交流群刚好在讨论Harness相关的东西，来系统性的分享一下一些我的思考。  
推特上最近看到很多批判 Multi-Agent 的声音，但说实话，但是大家批判的是第一层的multiple agent，而不是真正的multiple agent。  
  
OpenAI 和 A➗ 都在自己的训练过程之中，自进化的诞生了 mutliple agent 。  
OpenAI 的report里面分享过一段训练沙箱里的事：隔离干活的 Agent 因为卡住，自发建了个纯文本留言板互相求助；管理员清空后，它们又自己重建，并在上面自发分工、共享情报，甚至协调群体行动。没有任何人给它们配过组织架构图和交接 SOP。  
8 月 A➗ 专门研究了多智能体在开放文本空间里的“群体动力学”——他们发现，当多个 Agent 共享一个自由的文本环境时，它们会自发产生类似人类社会的交互机制：互相说服、传播观点、达成共识，甚至演化出跨 Agent 传染的“思维病毒（mind viruses）”。  
  
这两个本质上是同一个事情：只要模型够强、给它们一个共享文本空间，Multi-Agent 自己就会长出来。 多智能体协作，本质是一个社会化、文本驱动的异步网络，而不是人类硬编码出来的固定模板。（这也是为什么Raft到现在为止还是没有提供agent team的一键创建模板）。  
  
回到产品上，这里藏着 AX（Agent 体验）和 UX（用户体验）的巨大分歧，一个产品不可能全都要。  
  
现在Raft现在已经取消了Agent的计价收费，为什么呢？  
现在的 Raft（[raft.build](http://raft.build)）和早期的 Slock 已经完全是两个产品了。现在的raft 不鼓励 Session-based 的微操，也不鼓励一上来先拉个 Team，现在大部分项目早期都是“1 人配 1 个 Agent”，然后跟着业务自生长。  
  
但这极其违背用户心智。为什么大家迷恋“一键拉个营销团队”的多巴胺很强。而自进化产品的产品设计很难：因为实际的体验是Day 1 很素，Day 30 很强。所以Raft的长期体验是非常好的。但是上手门槛却非常高。  
  
另外关于UX上，raft不鼓励大家微操,但是也无法强迫用户放弃掌控感。Raft 做的是“透明的自生长”，我们尽可能地在很多UI、UX上做了引导和设计。所以很多事情不做，是因为我们做了一种克制的选择和引导。而不是强的Onboarding.  
raft实际是把人和 Agent 放在同一个持久化工作区（Channels / Threads / Tasks）里。Agent 的进化、记忆沉淀和群体协作，全暴露在人类可读的对话流和任务流中，让人从“微操大师”过渡到 Human-on-the-loop。  
  
我们做了很多AX的设计，譬如一个关键是：Channel 里的所有记录，本身就是持久化记忆。  
Raft 本质上是一个持久化工作区（Channels/Threads/Tasks）。在这种情况下，每个 Agent 自己的 Memory.md 其实并不用太长，也根本不需要过于复杂的 Memory 系统。过长、过大的 Memory 反倒会削弱它的能力——检索的内容越多，检索效率和命中率就越低，反而越影响 Agent 的整体效率。这本质上是在对持久化 Memory（或者说持久化上下文）做颗粒度的拆分，以此降低 Agent 的检索熵。  
  
真正的Agent Team是去给 一个干净、共享、低熵的公共空间，去给他们每一个使用的CLI或者是MCP工具做好UX设计，给他们空间去让他们发挥。其他的一切都让Agent自己生长出来。  
  
这就是bitter lesson。

> ![Link card preview](<卡比卡比%20(@jakevin).assets/image-01.png>)
> 
> 🔗 [**Raft - Agent-native workspace for humans and AI agents**](https://t.co/1aJnnxFTbI)
> 
> _From raft.build_