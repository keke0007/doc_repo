---
author: "shane wei"
handle: "@szw666888"
source: "https://x.com/szw666888/status/2134247510453715293"
date: 2026-12-19T07:52:01.000Z
type: tweet
likes: 39
reposts: 7
replies: 1
bookmarks: 43
views: 2941
---
# shane wei (@szw666888)

到底什么是端到端测试？？  
  
端到端（E2E）测试，说白了就是别光看单元测试和类型检查，而是把整个应用真正跑起来，像真实用户一样从头到尾走一遍完整流程（打开页面、点按钮、提交数据、看结果），确认整个链路没断。  
  
以前写和维护 E2E 脚本挺折腾人的。Addy Osmani（@addyosmani）刚分享了 Claude Code 里的做法：把验证步骤塞进 Skill 里，提交代码前让它自己把应用跑起来走一遍流程。  
  
具体靠三个内置 Skill 配合：  
  
/run-skill-generator：教 Claude 怎么构建和启动你的项目。  
  
/run：把应用拉起来操作一遍，直接看改动生没生效。  
  
/verify：跑构建和运行的验证循环，确认改动真按预期工作，不让它偷懒退回只跑单测或类型检查。  
  
现在写代码本身不慢，慢的是改完怎么确认没把别的地方改崩。让工具自己把应用拉起来走一遍用户路径，就很好的解决了这个难题！  
  
#ClaudeCode #软件工程

> **Addy Osmani (@addyosmani)**
> 
> End-to-end (E2E) tests are great for checking a full user journey from start to finish with your agent.  
>   
> Claude Code can start your app and click through a journey like a user would. If you put these steps into a "verify" skill, Claude can make sure they are followed before code
> 
> ![Image](<shane%20wei%20(@szw666888).assets/image-01.jpg>)