---
author: "Larry  Orbi"
handle: "@xqliu"
source: "https://x.com/xqliu/status/2128296911690166772"
date: 2026-12-03T01:15:00.000Z
type: thread
likes: 876
reposts: 135
replies: 30
bookmarks: 1131
views: 50582
---
# Larry  Orbi (@xqliu)

塞尔维亚一个 14 岁的孩子，用一张只有 8G 显存的 RTX 3060 Ti，从零训了一个 3.26 亿参数的语言模型，喂了 64 亿个 token。从拉数据、预训练、指令微调，到最后在终端里聊天的界面，整套流程他全放到了 GitHub 上，在 Hacker News 上被顶到 188 票。手上只有一张游戏卡、又一直想弄明白大模型到底是怎么一步步训出来的，说实话照着这个仓库读，比啃论文直观多了。  
  
我觉得最值得看的是他记的那份 bug 清单。作者说，在这么紧的硬件上自己从头搭训练流程，PyTorch 里的各种边角情况基本都会撞上一遍。他把这一路遇到的 9 个大 bug 整理进了架构说明文档，估计想自己动手训小模型的人能少走不少弯路吧。  
  
不想自己训也没关系，作者把微调好的权重放在了 Hugging Face 上，下载下来就能直接在终端里跟它聊。

![Image](<Larry%20Orbi%20(@xqliu).assets/image-01.jpg>)

---

仓库里有预训练、微调、推理的全部代码，还有那份 9 个 bug 的记录

> ![Link card preview](<Larry%20Orbi%20(@xqliu).assets/image-02.jpg>)
> 
> 🔗 [**GitHub - luka0x12/Lyra: A 326M-parameter decoder-only Transformer trained from scratch on 6.4B...**](https://t.co/A9kvYRCw0u)
> 
> _From github.com_

---

补几个数，手上有游戏卡、想自己照着试的可以参考：  
  
整个预训练跑了 19.5 万步，大约 180 小时，也就是一张卡连着跑一个礼拜出头，一共 57 度电左右，按家里的电价算也就三十来块钱。显卡是 8G 的 3060 Ti，内存 32G，训练时每秒能过一万个 token 左右。数据是七成 FineWeb-Edu、两成 Cosmopedia、一成 Python 教学代码，之后又拿 7 万 8 千条对话做了指令微调。  
  
作者说明页里还写了几个坑，比如断点续训时读回的是 2 万步之前的检查点，白烧了 10 个小时；还有训到 15 亿 token 时，模型一本正经地说法国首都是卢森堡，他说这不是 bug，是模型学会了语法、还没记住事实的正常阶段。