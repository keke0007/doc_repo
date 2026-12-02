---
author: "苏茶"
handle: "@Suercha007"
source: "https://x.com/Suercha007/status/2127710087196418283"
date: 2026-12-01T10:23:10.000Z
type: tweet
likes: 53
reposts: 14
replies: 2
bookmarks: 79
views: 4564
---
# 苏茶 (@Suercha007)

市面上的agent框架多得数不过来，但真正能在企业用上的不多，我按自己的使用习惯分组整理了一下。  
  
一、给现有产品加 AI 助手  
  
01｜LangChain｜150.2k ⭐｜MIT  
  
给需要接多种模型和业务工具的团队，比如做售后助手，既要查订单，又要搜知识库、建工单。LangChain 给这些工具提供统一的接入方式，以后换模型、加工具，已有业务逻辑还能复用。  
[github.com/langchain-ai/l…](https://github.com/langchain-ai/langchain)  
  
02｜OpenAI Agents SDK｜31.0k ⭐｜MIT  
  
给需要任务交接和运行追踪的团队，比如客服助手把退款交给售后 Agent，把故障交给技术 Agent。内置的交接和追踪功能，让你能查清一次请求经过了谁、调用了什么工具、卡在了哪一步。  
[github.com/openai/openai-…](https://github.com/openai/openai-agents-python)  
  
03｜Vercel AI SDK｜28.3k ⭐｜Apache-2.0  
  
React、Next.js 团队可以用。用户点一下“查物流”，页面先显示“正在查询”，再展示物流结果。它能把模型输出、工具调用和前端流式展示接起来，省去自己设计消息协议的工作。  
[github.com/vercel/ai](https://github.com/vercel/ai)  
  
二、做长任务、审批和多 Agent 协作  
  
04｜LangGraph｜45.6k ⭐｜MIT  
  
流程需要“停下来，等人批准，再继续”，我会优先选它。比如退款申请今天发起、明天审批，LangGraph 可以把任务状态保存到检查点，批准后从对应步骤恢复。这对跨请求、跨天运行的业务尤其有用。  
[github.com/langchain-ai/l…](https://github.com/langchain-ai/langgraph)  
  
05｜Deep Agents｜31.7k ⭐｜MIT  
  
Deep Agents 在 LangChain 和 LangGraph 之上预装了规划、文件系统和子 Agent，可以把第一轮开发精力放在资料质量和交付结果上。像“比较五家供应商，交一份带出处的报告”这种任务，需要拆题、分头查资料、保存中间材料和汇总成稿。  
[github.com/langchain-ai/d…](https://github.com/langchain-ai/deepagents)  
  
06｜CrewAI｜61.4k ⭐｜MIT  
  
适合分工明确的协作任务。拿内容生产举例，用 Crew 定义研究员找资料、编辑写稿、审核员复核，再用 Flow 决定审核退回后重走哪一步。它的好处是“谁负责”和“什么时候执行”都能在代码里说清楚。  
[github.com/crewAIInc/crew…](https://github.com/crewAIInc/crewAI)  
  
三、把编码 Agent 嵌进自己的产品  
  
07｜Pi｜125.0k ⭐｜MIT  
  
想做自有品牌的AI助手，我会先看 Pi。它提供可嵌入的 TypeScript 会话和工具执行循环，你可以自己选模型、配工具、做界面。比如给内部 IDE 加助手，可以复用 Pi 的会话能力，把精力留给代码检索、构建系统这些团队专用工具。  
[github.com/earendil-works…](https://github.com/earendil-works/pi)  
[github.com/earendil-works…](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sdk.md)  
  
08｜Codex SDK｜137.0k ⭐｜Apache-2.0  
  
推荐给想把编码任务接进 CI 或内部研发平台的团队。比如测试失败后启动 Codex 会话，让它读取仓库、定位原因，工程师稍后还能接着同一个任务往下做。选型时容易混淆的两个名字：OpenAI Agents SDK 用来定义自己的业务 Agent，Codex SDK 用来接入现成的编码 Agent。  
[github.com/openai/codex](https://github.com/openai/codex)  
[developers.openai.com/codex/sdk/](https://developers.openai.com/codex/sdk/)  
  
09｜Claude Agent SDK｜Python 8.7k ⭐ / TypeScript 1.9k ⭐｜分组件授权  
  
这就是原来的 Claude Code SDK。推荐给已经认可 Claude Code 工作方式、希望把它嵌进产品的团队。文件编辑、命令执行、权限审批和会话管理已经配合好了，可以直接复用。  
[code.claude.com/docs/en/agent-…](https://code.claude.com/docs/en/agent-sdk/overview)

> ![Link card preview](<苏茶%20(@Suercha007).assets/image-01.jpg>)
> 
> 🔗 [**GitHub - langchain-ai/langchain: The agent engineering platform.**](https://t.co/oN8db9nDBu)
> 
> _From github.com_