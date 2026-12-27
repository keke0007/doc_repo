---
author: "z paul"
handle: "@paul__jeo"
source: "https://x.com/paul__jeo/status/2136822487719768153"
date: 2026-12-26T13:52:35.000Z
type: tweet
likes: 166
reposts: 20
replies: 6
bookmarks: 332
views: 14364
---
# z paul (@paul__jeo)

最近用 Orca 跑项目其实出现了一些问题。最开始把 Orca 的 orchestration 做了一下修改，效果是蛮好的，但是当你用 AGY（Neon）写前端，用 Astra 写后端，两个模型再相互 review，如果再出现大的问题又用 Opus 去 review 的话，整体就会非常慢，大量时间都耗在串行等待和重复跑测试上了。  
  
最近看了 jinjing 的很多直播，也学习了一下土豆姐（Poteto）和 jinjing 的做法，用 bot 和 worker 的调度重新做了一版编排，也就是这个 workflow：  
[github.com/Paul-Jeo/orca-…](https://github.com/Paul-Jeo/orca-flow)  
  
跑下来主要有三个思考：  
  
第一个思考，其实大家现在都比较认可把工作分成不同的维度，然后尽量把耗时的东西前置或者并行掉：  
  
简单的工作，其实用轻量一点的模型或者档位来写，本地只要通过改动相关的红绿测试、顺手审一下 diff 我觉得就 OK 了，不需要在本地死等全量 CI，全仓回归直接扔给云端异步跑就行。  
稍微复杂一点的任务，比如用 Neon 做 orchestration，结合别的模型做跨模型 review 还是很有必要的，但不能串行干等——小 PR 主控直接跨模型审 diff，中等的 PR 推 Draft PR 跑云端 CI 的同时，并发做一次轻量只读 diff 审，不让审稿人重跑全套测试，这才是真正能提速的地方。另外学土豆姐的思路，每次踩过的坑尽量沉成仓库里的秒级自动检查，下次直接拦住，不用每次都靠大模型来审。  
真的碰到高危或者大任务，我们再来一次 Opus 的 final review。如果是非常复杂、路线拿不准的任务，就用不同模型跑赛马，各自跑出成品来对比取长补短。这是关于 worker 部分的一个设计。  
第二个思考，是关于提 PR 的时候，如果 bot 只是顺着编号一个一个往后推，你会发现其实这个 bot 是没有什么意义的，根本没吃到 worktree 的并发红利。所以这个 skill 里边我觉得更重要的一个部分，是学会先看依赖去编排一个项目，把互不撞文件的部分拆成可以同时跑的小 PR，每个 PR 自己去完成它的工作，最后在公共文件出口统一合入守门。  
  
第三个思考，其实是关于 bot 和 worker 之间的关系。worker 就是在隔离 worktree 里干完即走的施工队，而 bot 负责长期沉淀，我觉得直接分成两个部分就够了：  
  
像 jinjing 提到的做法，把前端设计单独做成一个 bot，它不直接改源码，专门沉淀你的设计风格以及一些相关的踩坑点，每次出几套 HTML 方案给你挑。  
研发 bot 负责工程规范、仓库卫生以及具体怎么调度前后端 worker 干活。其实我们这个 workflow 就是具体给 worker 做 orchestration 的一个 skill，它规定了 worker 具体怎么工作。调度器直接分到研发里面，平时研发和前端两个 bot 点对点沟通传信息就行。  
我觉得这样比较简单，不需要拆得特别细，在上面再来一个总体的任务调度 bot。业务上先做什么本来就该人来定，工程执行层再多一层中间调度的话，信息在传输的过程中其实是失真的。

![Image](<z%20paul%20(@paul__jeo).assets/image-01.jpg>)
![Image](<z%20paul%20(@paul__jeo).assets/image-02.jpg>)