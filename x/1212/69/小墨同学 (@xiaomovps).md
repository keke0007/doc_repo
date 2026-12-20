---
author: "小墨同学"
handle: "@xiaomovps"
source: "https://x.com/xiaomovps/status/2130117659266302244"
date: 2026-08-26T05:44:56.000Z
type: tweet
likes: 87
reposts: 8
replies: 4
bookmarks: 164
views: 14933
---
# 小墨同学 (@xiaomovps)

很多人只知道 Pi Agent，其实它母公司已经悄悄做了这 5 个重磅项目🔥  
  
平时大家聊得最多的都是 Pi，今天顺手把 Pi 母公司 Earendil 的官网和 GitHub 仓库翻了一遍，才发现他们根本不只是做个写代码工具  
  
从普通人直接能用的邮件助手、省钱网关，到给 Agent 兜底的沙盒和防崩溃底座，整条产品线已经铺得很齐了  
  
挑出最值得关注的 5 个项目整理成清单，直接按需收藏  
  
1、Radius｜Pi 官方模型网关和控制台  
  
Earendil 目前最核心的商业产品，专门帮你统一管理多家大模型账号和费用  
  
它会根据任务难度自动切换性价比更高的模型，还能自动裁剪工具吐出来的冗余内容省上下文，团队用可以按成员设月度预算  
  
比较方便的是直接接进了 Pi，想改路由规则或查上周花了多少钱，跟 Pi 说句话就能搞定  
  
官网：[radius.earendil.com](https://radius.earendil.com)  
  
2、Lefos｜藏在邮件和 Telegram 里的 AI 助手  
  
底层同样跑在 Pi 上，但是专门做给非程序员的普通人用，目前还在公测阶段  
  
不用单独下载新软件，直接发邮件或在 Telegram 里找它干活，还能顺手抄送同事或家人一起参与对话，顺带帮 AI 把关防胡说  
  
能处理 PDF、Word、Excel 和 PPT，支持定时提醒和定期调研汇报，也能接进谷歌日历和文档  
  
官网：[lefos.com](https://lefos.com)  
  
3、Gondolin｜2.5K+ Star，专门关住 AI 的轻量沙盒  
  
大家用 Agent 最怕的就是权限太大把本机文件改乱，Gondolin 就是官方做的本地隔离方案  
  
它能很快拉起一个独立的轻量虚拟环境，让 AI 只在划好的范围里读写文件和联网，安全性比直接在本机裸奔高很多  
  
项目：[github.com/earendil-works…](https://github.com/earendil-works/gondolin)  
  
4、Absurd｜2.5K+ Star，极简任务防崩溃引擎  
  
做长周期自动任务最头疼的就是跑一半断电或报错，重头再来既费钱又费时间  
  
Absurd 直接只靠一个 PostgreSQL 数据库就搞定了任务持久化和断点续跑，不用搭一堆复杂的消息队列和调度集群，思路非常克制  
  
项目：[github.com/earendil-works…](https://github.com/earendil-works/absurd)  
  
5、Pi Durable｜把本地 Pi 变成 24 小时后台助理  
  
标准版 Pi 是你在电脑前盯着用的，Pi Durable 则把每一步对话和工具调用提前存盘，哪怕程序崩了或休眠，重启照样从断点接着干  
  
官方还给出了直接跑在 Cloudflare 上的完整示例，想自己搭长期在线的私人助理可以直接拿来参考  
  
项目：[github.com/earendil-works…](https://github.com/earendil-works/pi-durable-cloudflare)  
  
这 5 个里面，普通玩家先看 Lefos 和 Radius，能直接看懂 Earendil 的产品方向  
  
如果平时自己也在折腾 Agent 安全和常驻任务，Gondolin 和 Pi Durable 最值得点开源码研究一下

![🎥 Video](<小墨同学%20(@xiaomovps).assets/image-01.jpg>)

> **小墨同学 (@xiaomovps)**
> 
> ![Article cover](<小墨同学%20(@xiaomovps).assets/image-02.jpg>)
> 
> 📝 **万字长文 | Pi Agent 零基础实操：从打开终端到完成第一个真实任务**
> 
> 我最近一直在想，普通人第一次接触终端 Agent，最应该学会的到底是什么。...