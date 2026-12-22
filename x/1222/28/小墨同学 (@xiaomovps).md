---
author: "小墨同学"
handle: "@xiaomovps"
source: "https://x.com/xiaomovps/status/2134936168030670964"
date: 2026-12-21T05:43:41.000Z
type: tweet
likes: 38
reposts: 4
replies: 3
bookmarks: 47
views: 5118
---
# 小墨同学 (@xiaomovps)

如果把一个优秀的 harness 拆成 5 块，新手可以从这 5 篇内容入手  
  
如果你是一个初学者，对 Harness 怎么运行或者怎么使用非常感兴趣，我推荐你可以按下面这 5 块，对应去看这几篇一线团队写的干货：  
  
1、怎么做一个好的 Harness｜Don’t Build Multi-Agents  
  
Devin 团队结合一线翻车经验总结出两条核心需求，动作之间必须共享完整上下文并且感知彼此的隐含决策，顺手讲清为什么新人别一上来就盲目堆多 Agent 框架，先把单条主循环跑稳最要紧  
  
[cognition.com/blog/dont-buil…](https://cognition.com/blog/dont-build-multi-agents)  
  
2、怎么做上下文｜Lessons from Building Manus  
  
Manus 官方把真实生产里踩出来的上下文经验全摊开了，讲透怎么稳住系统前缀保 KV 缓存，中途为什么别乱删改工具列表，怎么拿文件系统当外存，报错记录又为什么要留给模型自己纠偏  
  
[manus.im/blog/Context-E…](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)  
  
3、怎么做工具调用｜Code execution with MCP  
  
接了一堆 MCP 工具后开局就爆上下文？Anthropic 这篇教你把大量工具定义收进代码执行环境里按需调用，中间数据过滤完再回传，实测最高把上下文开销砍掉 98.7%，省额度非常明显  
  
[anthropic.com/research/code-…](https://anthropic.com/research/code-execution-with-mcp)  
  
4、怎么做安全沙盒｜Making Claude Code safer with sandboxing  
  
放手让 Agent 自动干活，既怕它乱删文件或泄露密钥，又烦它每敲一行命令就弹窗问你，这篇讲透文件系统和网络出口双隔离怎么搭，内部实测把弹窗确认次数直接压掉了 84%  
  
[anthropic.com/research/claud…](https://anthropic.com/research/claude-code-sandboxing)  
  
5、怎么迭代调优｜Improving Deep Agents with harness engineering  
  
模型本身一动不动，LangChain 团队光靠回看运行轨迹，微调系统提示、中间件、自检循环和思考预算，就把同一个模型在 Terminal Bench 上的成绩从 52.8% 拉到了 66.5%  
  
[langchain.com/blog/improving…](https://langchain.com/blog/improving-deep-agents-with-harness-engineering)  
  
每一篇都是针对 harness 一个重要的地方做了解答，如果你阅读起来有困难的话，可以先看其中的一篇，或者是一些基础性的内容  
  
也可以配合 AI 一起去做解读 因为都是英文原版，不过现在有 AI 加翻译，阅读起来应该也没有什么太大的障碍

![Image](<小墨同学%20(@xiaomovps).assets/image-01.jpg>)
![Image](<小墨同学%20(@xiaomovps).assets/image-02.jpg>)

> **小墨同学 (@xiaomovps)**
> 
> 其实做一个好的 Harness 特别简单，一般只需要遵守这几个标准，我就觉得它是一个好的 harness  
>   
> 其实那么多 Harness 用下来，我自己觉得最好的 Harness其实也只要满足这几个方向就好了：  
>   
> 1、开源可见性  
>   
> 因为很多人对数据安全和隐私安全都是非常关注的，只有做好这方面，才有人敢用、敢信任你的项目 x.com/xiaomovps/stat…
> 
> ![Image](<小墨同学%20(@xiaomovps).assets/image-03.jpg>)
> ![Image](<小墨同学%20(@xiaomovps).assets/image-04.jpg>)