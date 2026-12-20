---
author: "AYi"
handle: "@AYi_AInotes"
source: "https://x.com/AYi_AInotes/status/2133978804968448094"
date: 2026-12-18T07:07:02.000Z
type: thread
likes: 92
reposts: 15
replies: 8
bookmarks: 141
views: 10978
---
# AYi (@AYi_AInotes)

Anthropic Claude Code 负责人 Addy Osmani 刚刚放出了一篇含金量极高的工程实操指南，  
  
直接把网上那些教人微调提示词的碎片教程全扫进了垃圾桶，  
想要真正把 AI 写代码从玩具推进到生产级，核心就在于搭好自动验证闭环。  
  
真动手用 AI 写过项目的都懂，最折磨人的地方在于 AI 写完代码觉得看起来没问题就停手了，你一跑全是 Bug，  
  
只能截图报错再喂回去来回拉锯，没配自动验证前，你最多同时盯一两个 Agent，再多自己先累垮了。  
  
Addy 把这套让 AI 自己检查、自己纠错的验证体系拆成了极其清晰的五层阶梯，照着抄就能直接把人从人工监工里解放出来：  
  
→ 第一层基础防护，先把类型检查、Linter 和 Build 全打开，能一键跑、明确通过或失败、反馈极快，这是性价比最高的第一步  
  
→ 第二层单元测试，专盯小模块，但千万别写模糊要求，必须给死具体的输入输出，比如满 100 元原价、101 元打 9.09 折，逼着 Agent 先写测试看它报错，再去改业务代码  
  
→ 第三层集成测试，尽量用真实数据库和支付测试环境，别全靠 Mock 假数据糊弄过去，否则一上线就炸  
  
→ 第四层端到端测试，直接模拟真实用户从找商品、加购物车到支付的完整链路，并且死死叮嘱 Agent 只准修代码让测试通过，绝对不准动测试本身  
  
→ 第五层属性测试和 TLA+，专门用来对付支付、并发和分布式这类高危场景，提前写死总金额永不为负之类的不变量，让系统自动去撞边界漏洞  
有意思的是，  
  
Addy 还顺手点破了一个新手最容易踩的大坑，如果你让 Agent 既写业务代码又自己写测试，它很容易跟测试串通，  
  
俩人一起错在同一个方向上，破局方法特别干脆，先用 Hook 锁死测试文件不让它随便改，再把核心验证命令直接写进 CLAUDE.md 里强制自动触发。  
  
说白了，今年用 Coding Agent 拉开差距的分水岭，早就换成了谁的测试护栏搭得更硬，测试越严密，你敢一次性甩给 AI 的任务就越大，周末挑一个手头的核心业务链路试着把这几层护栏套上去，体验完全是两个世界。

![Image](<AYi%20(@AYi_AInotes).assets/image-01.jpg>)
![Image](<AYi%20(@AYi_AInotes).assets/image-02.jpg>)
![Image](<AYi%20(@AYi_AInotes).assets/image-03.jpg>)
![Image](<AYi%20(@AYi_AInotes).assets/image-04.jpg>)

> **Addy Osmani (@addyosmani)**
> 
> ![Article cover](<AYi%20(@AYi_AInotes).assets/image-05.jpg>)
> 
> 📝 **Testing for coding agents**
> 
> The most effective thing you can do to improve agent performance is to give it a way to check its work.  This lets it self-correct. The more automated validation you can run, the more you can give to...

---

爽了爽了，速冲兄弟们，今天送一波红包福利给大家，1500 USDT 跨年真金红包，  
整整 243 个中奖名额，直接给243 个人分钱，  
冲进前排最高单人独吞 100 USDT，把你的AI 订阅账单全包🧧🧧🎁🎁  
  
刷了一整年推文连一次奖都没中过的兄弟一定看过来，这次联手 @GCSA_COM 拿 1500 USDT 砸出整整 243