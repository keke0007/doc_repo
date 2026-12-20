---
author: "wan liyao"
handle: "@wanliyao661"
source: "https://x.com/wanliyao661/status/2131067517216919573"
date: 2026-12-10T16:44:24.000Z
type: tweet
likes: 21
reposts: 1
replies: 4
bookmarks: 20
views: 1245
---
# wan liyao (@wanliyao661)

Hooks（钩子）到底可以做什么？  
  
简单来说，Hooks 就是在 AI 执行任务的特定环节，自动触发预先配置好的程序或脚本。  
  
几个典型的应用场景：  
  
• SessionStart：会话启动时，自动加载项目背景。  
• UserPromptSubmit：提交提示词时，自动补充上下文。  
• PreToolUse：调用工具前，检查权限与危险操作。  
• PostToolUse：调用工具后，自动检查代码质量。  
• SubagentStart：子代理启动时，自动注入任务信息。  
• SubagentStop：子代理停止时，自动记录执行结果。  
• TaskCompleted：任务完成时，自动触发成果审查。  
• Stop：任务结束前，自动运行验收测试。  
• SessionEnd：会话结束时，自动清理临时状态。  
不同 AI 编程工具支持的钩子事件有所不同。  
Hooks 和 Skills 最大的区别在于：  
Skills 教 AI 怎么做，Hooks 则在特定时机自动执行程序。  
例如，与其反复提醒 AI 修改代码后记得运行测试，不如直接配置一个 Hook，让测试自动执行。  
Hooks 的核心价值，就是将依赖 AI 自觉遵守的规则，转化为确定性的工程化约束。  
这也是 Harness Engineering（智能体运行框架工程）值得深入学习的原因之一。

![Image](<wan%20liyao%20(@wanliyao661).assets/image-01.png>)