---
author: "HaruhI凉宫"
handle: "@CommunismHaruh1"
source: "https://x.com/CommunismHaruh1/status/2126662897321541634"
date: 2026-11-28T13:02:00.000Z
type: thread
likes: 235
reposts: 42
replies: 23
bookmarks: 204
views: 10179
---
# HaruhI凉宫 (@CommunismHaruh1)

卧槽！没想到昨天晚上刚开源的 SolidWorks Skill，今天就已经有大佬拿 DeepSeek 进行实机测试了！  
  
本来以为发布完 V1.0 就能稍微休息一下，结果今天又忙活了一整天🤣  
  
在各位专业人士的反馈和帮助下，目前已经完成了新一轮优化：  
  
· 针对 SolidWorks 2026 发布兼容性补丁  
· 优化 STEP 几何回读验收  
· 改进原生模型文件完整性检查  
· 完善运行环境检测  
· 新增自动参数化建模演示  
· 新增社区机器人设计案例展示  
  
更让我惊喜的是，已经有老哥使用 DeepSeek Harness 接入我们的 Skill，并完成了跨模型实机测试，还给我写了一份非常详细的测试报告。  
  
这次测试也让我意识到了一个很有意思的问题：  
  
AI 不仅需要学会建模，还需要学会判断自己有没有建错模型。  
  
所以接下来，我准备加入一套独立参考图验收机制，让 AI 将生成的三维实体重新投影为三视图，并与用户提供的原始图纸进行交叉验证。  
  
尽可能避免 AI 理解错图纸，却又信心满满地告诉你验收通过了。  
  
作为一个土木专业的大二学生，说实话，我最初真没想到自己做的开源项目能得到这么多专业人士的帮助。  
  
目前正在尝试构建一套能够让 AI 操作不同专业工程软件的 Omni 生态。  
  
AutoCAD ✅  
SolidWorks ✅  
Revit 开发中……  
  
所有项目坚持开源！  
  
安装方式依旧非常简单  
👇

![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-01.jpg>)
![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-02.jpg>)
![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-03.jpg>)

---

懒人安装方法：  
  
直接将对应仓库链接扔给 Codex，让它按照 README 安装即可。  
  
SolidWorks：  
[github.com/Haruhi764/Omni…](https://github.com/Haruhi764/OmniSolidWorks-Skill)  
  
AutoCAD：  
[github.com/Haruhi764/Omni…](https://github.com/Haruhi764/OmniCAD-Skill)  
  
欢迎各位机械、土木及其他工程专业的大佬参与测试，任何建议都有可能成为下一版本的更新内容！

> ![Link card preview](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-04.jpg>)
> 
> 🔗 [**GitHub - Haruhi764/OmniSolidWorks-Skill: Evidence-driven native SolidWorks automation for paramet...**](https://t.co/3YGgB8L2cl)
> 
> _From github.com_