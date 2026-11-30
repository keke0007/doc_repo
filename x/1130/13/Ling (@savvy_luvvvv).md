---
author: "Ling"
handle: "@savvy_luvvvv"
source: "https://x.com/savvy_luvvvv/status/2127096502208307370"
date: 2026-10-31T16:05:30.000Z
type: tweet
likes: 10
reposts: 1
replies: 1
bookmarks: 7
views: 1101
---
# Ling (@savvy_luvvvv)

Google 又一篇很有意思的论文，讲的是会自我改进的智能体 Harness  
  
他们冻结 Gemini 3.8 Flash，让一个优化器在 SWE-bench Lite 上改写包在它外面的 Harness，比较了三种做法：  
  
> 只加一份提示规则文件：留出集准确率从 5.0% 掉到 2.5%  
> 整体重写 Harness：42.5%，但每个任务要 451.6k token  
> 带关卡、每次只改一个模块：40.0%，每个任务只要 46.7k token  
  
准确率只差 2.5 个点，token 却少了将近 10 倍，而且整体重写还把轮数上限提到了 28  
  
带关卡的版本把 Harness 拆成四块：上下文、控制、工具、验证。每一轮只给其中一块打补丁，先在单独的验证任务上检查，通过了才部署  
  
这个 Harness 不做任何新搜索，直接迁移到 Gemini 4 Argon，解出 37.5%，整体重写只有 30.0%  
  
测试集不大（40 个留出 issue），这些数字当作方向参考就好  
  
论文还列出了 Harness 改写自己时要防的失败模式：提示膨胀、工具过载、模块改动互相冲突、钻基准的空子、篡改评估脚本、日志和记忆  
  
对应的防线：每次只改一个模块，搜索任务和测试任务严格分开，评估脚本只读，改过的 Harness 拿到的权限不能超过上一版  
  
↳ [arxiv.org/abs/2611.22299](https://arxiv.org/abs/2611.22299)

![Image](<Ling%20(@savvy_luvvvv).assets/image-01.jpg>)

> **Iron Giant (@irongiantXBT)**
> 
> ![Article cover](<Ling%20(@savvy_luvvvv).assets/image-02.jpg>)
> 
> 📝 **10 Bots That Work While You Sleep(Prompts Attached)**
> 
> Why now
> Agents are leaving the chat window and moving into the tools you already use. Gartner expects a third of enterprise apps to ship with agentic AI by 2028, up from under 1% in 2024.
> So treat...