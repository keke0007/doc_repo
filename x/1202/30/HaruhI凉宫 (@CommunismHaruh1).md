---
author: "HaruhI凉宫"
handle: "@CommunismHaruh1"
source: "https://x.com/CommunismHaruh1/status/2127670671497142386"
date: 2026-12-01T07:46:32.000Z
type: thread
likes: 208
reposts: 34
replies: 10
bookmarks: 189
views: 10267
---
# HaruhI凉宫 (@CommunismHaruh1)

卧槽！现在连西门子PLC编程都可以让Codex帮忙做了？！  
  
刚发现一个专门为西门子博途开发的开源Skill，目前GitHub上甚至只有6个Star！  
  
搞电气、自动化和工控的朋友应该知道，PLC编程和触摸屏组态有时候是真的折磨人😭  
  
而这套Skill可以让Codex辅助完成：  
  
· PLC程序编写及修改  
· LAD梯形图生成  
· SCL结构化控制程序开发  
· PLC数据块及变量管理  
· WinCC人机交互界面设计  
· 自动配置报警及监控画面  
· 工程编译及错误排查  
· 项目备份及程序回读验证  
  
注意，这可不是让AI画一张看起来像梯形图的图片！  
  
而是通过西门子提供的TIA Openness接口，直接与真正的博途工程进行交互。  
  
作者甚至设计了一套完整的开发验收机制：  
  
先备份原工程，再生成程序、导入克隆工程、执行编译，最后重新读取实际结果进行对比。  
  
不是让AI写完程序就结束，而是让它检查程序到底能不能通过编译。  
  
前几天还是MATLAB、PCB、Abaqus和COMSOL，现在连工业自动化领域也来了🤣  
  
感觉各行各业那些学习门槛极高的专业软件，正在被AI Agent逐渐打通。  
  
支持TIA Portal V16至V21，MIT协议开源！  
  
电气、自动化和工控行业的朋友强烈建议收藏。  
  
安装方式非常简单👇

![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-01.jpg>)
![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-02.jpg>)
![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-03.jpg>)

---

懒人安装方法：  
  
直接将下面的GitHub链接扔给Codex，让它按照README完成Skill安装及环境检查。  
  
[github.com/arkbsz/siemens…](https://github.com/arkbsz/siemens-tia-skill-suite)  
  
下载仓库后，也可以运行其中的install-skills.ps1安装脚本。  
  
需要Windows系统、本机TIA Portal软件及Openness接口。  
  
建议先使用离线测试工程体验梯形图生成及编译验证，不要直接将未经验证的AI程序部署到生产设备。

> ![Link card preview](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-04.jpg>)
> 
> 🔗 [**GitHub - arkbsz/siemens-tia-skill-suite: Reusable Siemens TIA Portal skill suite for Codex with...**](https://t.co/qlNFWSDPxA)
> 
> _From github.com_