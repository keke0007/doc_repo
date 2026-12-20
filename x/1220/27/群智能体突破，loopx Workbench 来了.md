---
author: "Tommy Xiao"
handle: "@xds2000"
source: "https://x.com/xds2000/status/2133531213998518662"
date: 2026-12-17T11:54:15.000Z
type: article
likes: 2
reposts: 1
replies: 1
bookmarks: 1
views: 1250
---
# 群智能体突破，loopx Workbench 来了

*By Tommy Xiao (@xds2000)*

![Banner](<群智能体突破，loopx%20Workbench%20来了.assets/image-01.jpg>)

大胆预测，2027 年马上就要来了，我们还有 13 天就要迈过 2026 年的坎。如果让我总结 Agent 纪年表，Loopx workbench 发布是 agent 工作台最重要的进化。

如果你听说过 loop engineering的话题的话，肯定知道 agent 发展至今，能留在我们脑海中的关键词一定有一个重磅关键字 harness。harness 里面最重要的特效我认为就是 loop，专门用来解决长程智能体任务。这个智能体任务从开始对话开始，一人一智能体的对话方式，进化到长时间自己规划自己执行自己拿结果，已经开始朝着真正服务于人类的生活角度迈进。

![Image](<群智能体突破，loopx%20Workbench%20来了.assets/image-02.jpg>)

我在开发 k8e-sandbox 项目过程中，就一直在想，怎么能借鉴 grok bot，claude bot 那样，可以让我给工作台发一条指令，就能让智能体组团帮我开发。不管是当前流行的土豆姐的 pstack，还是社区非常流行的 spec driven development skill，都只能让我在一个 session 里面跑，并且还需要人授权确认，任务一多就出现瓶颈。始终觉得路走的不太对。后来 claude 推出了/auto，让整个运行方式出现过转机，那就是它开始跑长程任务了，而且越来越长的任务都能执行，我只需要等结果。等到后来土豆姐的 grok bot 分享，发现更夸张的事情，就是通过类似 claude tag 一个@就可以安排不同的 agent 一起工作。我说这么多，就是我想告诉大家，别人的基础设施地基打的很夯实，对于大众来讲我们需要一个工作台能启动就立竿见影得到这些效果和能力。所以我找了 loopx 这个开源项目，之前它只能挂在 agent 里面，只能通过/loopx <goal>的方式跑长程任务，看似是一个执行长程任务的环境，但是启动过程还是手工的拉起多个 agent，没法组团。所以我一直在等待，终于，今天我介绍最新版本的 loopx workbench 这个特性，让你可以开团跑任务了。

loopx 是一个长程智能体运行引擎，以前的 dashboard 只能和它简单聊，不知道怎么跟进具体的长程任务的进度。这几天社区引入了工作台 workbench，彻底解读了这个问题。命令行下启动方式

```bash
loopx workbench start
```

 直接启动，打开浏览器访问 http://localhost:8787/

![Image](<群智能体突破，loopx%20Workbench%20来了.assets/image-03.jpg>)

点击左下角配置一个团队，

![Image](<群智能体突破，loopx%20Workbench%20来了.assets/image-04.jpg>)

默认只能配置3 个，但是这个难不倒我们，你自己创建军团就可以，怎么也要配置个 10 人规模。然后就可以在对话框选择智能体的地方找到团队。

![Image](<群智能体突破，loopx%20Workbench%20来了.assets/image-05.png>)

选好团队之后，就可以当成一个智能体军团来使用了。接下来就是写下你的任务，直接开始长程任务之旅。Loopx 的好处就是目标绑定后就可以锚定，跑多少小时，初始任务不会丢，这也是这个开源项目的特色。借助这个团队功能，军团就开始突突往前跑了。