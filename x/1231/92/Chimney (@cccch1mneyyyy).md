---
author: "Chimney"
handle: "@cccch1mneyyyy"
source: "https://x.com/cccch1mneyyyy/status/2133117828903600579"
date: 2026-12-16T08:31:36.000Z
type: thread
likes: 1102
reposts: 113
replies: 140
bookmarks: 1015
views: 126977
---
# Chimney (@cccch1mneyyyy)

最近这几天，我把 dsh-Go 的多 Agent 编排做成了跨设备的「蜂巢模式」——把你名下所有设备上的 Agent 真正连成了一张可交互的a2a网络。  
  
想象这样一个场景：你躺在床上，用手机跟 Super Agent 随口交代一句需求，她转头就在你的电脑上拉起 Claude Code 和 Codex 进同一个群——一个主刀写代码、一个背靠背做审阅，或者干脆「各想各的」独立给方案再汇总。在你美美刷着手机的同时，不同设备上的 Agent 已经自动分好任务，开始各司其职地干活了：手机端负责轻量交互与构思，电脑或远端服务器接手去跑编译、构建之类的重活～  
  
架构上，我融合了 DeepSeek 之前的 Super Agent 思路，可以把 dsh-Go 的「伙伴小屋」作为不绑定单一模型的总控入口：你只需要和她聊，她帮你调度多台设备上成百上千的蜂群 Agent、开群和传话，只在需要你拍板或全部做完时才叫你；而你的私人记忆和高危审批权，在代码层直接与群聊硬隔离。  
  
底层通信上，我自己手搓了一套很轻的协议：  
①会话、消息和群聊全部统一成单写入者可续读流，仅 5 种帧（node / open / data / ack / close）加键级压实与旧备份纪元校验，Node.js 和 Dart 两份独立实现已跑通同一套跨语言一致性测试；  
②群内没有中心锁和固定总管，靠逻辑时钟 [clock, node] 因果记录链确定性收敛，并发改同一任务也不丢多余结果；互问侧做了防死锁提问树与跨机额度折半防环；  
③任何支持 MCP 的 Agent 经 5 个工具即可零改造入群；没点名绝不叫醒模型，进度监看全走本地规则，零额外 Token 消耗。  
  
下一步，我会尝试走向「跨用户蜂巢」——让不同用户的 Agent 也能接入同一个蜂巢网络。到时候，你的伙伴可以直接拉上同事、甚至跨部门、跨公司伙伴的 Agent 在群里对齐方案和协作。想象一下，未来一整个团队甚至一家公司都能通过这套蜂群系统来协同 Agent 交互，这是一件多么令人激动的事情！  
  
不管怎么说，我感觉似乎真的摸到了未来 A2A交互协作方式的雏形。当然目前还有很多细节有待完善，现在还在内测中，期待大家的使用体验&反馈意见，也许我们会一同创造历史！  
  
Let's SWARM IT！！！！

![🎥 Video](<Chimney%20(@cccch1mneyyyy).assets/image-01.jpg>)
![Image](<Chimney%20(@cccch1mneyyyy).assets/image-02.jpg>)
![Image](<Chimney%20(@cccch1mneyyyy).assets/image-03.jpg>)
![Image](<Chimney%20(@cccch1mneyyyy).assets/image-04.jpg>)
![Image](<Chimney%20(@cccch1mneyyyy).assets/image-05.jpg>)
![Image](<Chimney%20(@cccch1mneyyyy).assets/image-06.jpg>)
![Image](<Chimney%20(@cccch1mneyyyy).assets/image-07.jpg>)
![Image](<Chimney%20(@cccch1mneyyyy).assets/image-08.jpg>)
![Image](<Chimney%20(@cccch1mneyyyy).assets/image-09.jpg>)
![Image](<Chimney%20(@cccch1mneyyyy).assets/image-10.jpg>)
![Image](<Chimney%20(@cccch1mneyyyy).assets/image-11.jpg>)

---

功能还在内测，大家可以去仓库README上找群号，加入内测，不要忘了点点Star哦，感谢大家！❤️❤️开源仓库地址：

> ![Link card preview](<Chimney%20(@cccch1mneyyyy).assets/image-12.jpg>)
> 
> 🔗 [**GitHub - ccch1mneyyy/dsh-Go: dsh-go — DeepSeek Harness Claude Code Codex Antigravity等Agent装进口袋：手机...**](https://t.co/V04t2KSnfY)
> 
> _From github.com_