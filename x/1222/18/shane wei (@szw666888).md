---
author: "shane wei"
handle: "@szw666888"
source: "https://x.com/szw666888/status/2135194088039481345"
date: 2026-12-22T02:01:55.000Z
type: tweet
likes: 31
reposts: 3
replies: 8
bookmarks: 32
views: 1422
---
# shane wei (@szw666888)

别光盯着换模型了，真正决定 Agent 能不能干重活的，往往是这 9 个工程模式。  
  
1. Compaction（上下文压缩）：腾出窗口，别丢进度  
上下文快塞满时，让 Agent 先把关键决策、未解决的 Bug 和刚完成的活汇总下来，再清出空间接着干。  
适合：长耗时写代码、大型重构。  
  
2. Memory Notes（记忆笔记）：记住上次停在哪  
把进度写进 NOTES.md 或任务清单里，上下文重置后再读回来，不用每次从零开始。  
适合：跨好几天的长任务、持续调研。  
  
3. Subagents（子智能体）：复杂活拆给分身  
派个带独立上下文的子 Agent 去查一件事，干完只把精炼总结递回主 Agent，免得把主窗口塞爆。  
适合：翻代码库、查文档、并行调研。  
  
4. Tool Search（工具搜索）：用哪个工具再加载哪个  
别一上来把所有工具全塞进上下文，让 Agent 按当前任务自己去搜要用的工具。  
适合：接了几十个 MCP Server 或上百个工具的场景。  
  
5. Code Execution（代码执行）：大块数据交给代码算  
碰到一大坨输出，别让模型硬啃，直接让它写代码跑一遍，只把有用的结果拉回来。  
适合：大表格、长日志、超长 API 返回。  
  
6. Skills（技能）：把重复流程封成按需手册  
平时不占上下文，真到了需要某项技能的时候，再把详细的执行说明加载进来。  
适合：报告、PPT、部署这类反复干的活。  
  
7. Sandbox（沙箱）：在围栏里放手执行  
把能跑的命令、能访问的资源卡死在预设边界里，在这个范围内让它自己跑，省得每做一步都要人工点同意。  
适合：想让它自主执行、又不想天天盯屏审批的场景。  
  
8. Initializer + Worker（初始化 + 执行）：跨多轮会话搭完整应用  
一个会话专门负责铺路：搭环境、列任务清单、建进度文件；后面的会话每次挑一个功能去做，做完就 commit。  
适合：一轮会话塞不下、得跨好几次搭完的完整项目。  
  
9. CI Feedback Loop（CI 反馈闭环）：报错了自己修  
让 Agent 在分支上干活，看失败检查的报错、改代码、重跑，直到检查全过。  
适合：修 Bug、准备提审核的小功能开发。  
  
不知道从哪开始？按痛点直接挑：  
对话太长：先上 Compaction 和 Memory Notes  
工具太多：上 Tool Search  
项目太复杂：上 Subagents 和 Initializer + Worker  
想放手让它跑：加上 Sandbox 和 CI Feedback Loop  
  
AI Agent 真正厉害的地方，早就不只是把问题答得更漂亮，而是终于能自己干活、记得住、断了接得上，还能老老实实把事执行完。  
  
先收藏，下次搭 Agent 项目时对着查漏补缺。

![Image](<shane%20wei%20(@szw666888).assets/image-01.jpg>)
![Image](<shane%20wei%20(@szw666888).assets/image-02.jpg>)
![Image](<shane%20wei%20(@szw666888).assets/image-03.jpg>)
![Image](<shane%20wei%20(@szw666888).assets/image-04.jpg>)