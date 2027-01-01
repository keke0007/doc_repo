---
author: "stephen"
handle: "@steph88u"
source: "https://x.com/steph88u/status/2137203329189261555"
date: 2026-12-27T15:05:55.000Z
type: thread
likes: 166
reposts: 36
replies: 28
bookmarks: 201
views: 9373
---
# stephen (@steph88u)

如果有一天，电气工程师也能像软件工程师一样，只需要用自然语言描述需求，就能让 AI 辅助编写 PLC 程序、分析控制逻辑，甚至操作博途工程，会是什么样？  
  
作为一名刚转行进入自动化行业的工程师，我一直对 AI 与工业自动化的结合很感兴趣。  
  
最近看到了一些不错的开源项目，顺着 GitHub 查了一遍，整理出 10 个值得收藏和研究的工具，涵盖 AI 编程、HMI 开发、控制算法和三维仿真。  
  
分享给同样在学习、探索这个方向的朋友们。🧵  
  
⸻  
AI 辅助工控开发  
  
① TIA Portal Openness MCP  
  
这个项目尝试让 AI 直接与西门子博途软件交互。  
  
通过 MCP 接口，AI 可以辅助完成：  
  
创建博途工程  
生成 PLC 程序  
生成 HMI 内容  
编译程序并读取诊断信息  
  
使用思路：在 Windows 上配置博途 V20/V21 和对应的 MCP 服务，再连接支持 MCP 的 AI 客户端。  
  
🔗 [github.com/bulaofen0036-c…](https://github.com/bulaofen0036-coder/TIA_Portal_Openness_MCP)  
  
⸻  
AI 辅助工控开发  
  
② tiaportal-mcp  
  
如果接手了一套陌生的 PLC 程序，光是梳理各个 FB、FC、DB 之间的关系，可能就要花不少时间。  
  
这个项目可以让 AI 读取博途工程中的程序块、变量、数据类型和交叉引用。  
  
适合用来辅助分析旧工程、梳理程序逻辑和生成技术文档。  
  
使用时可以优先选择只读模式，让 AI 帮你理解工程。  
  
🔗 [github.com/heilingbrunner…](https://github.com/heilingbrunner/tiaportal-mcp)  
  
⸻  
AI 辅助工控开发  
  
③ tia-portal-mcp  
  
一个面向 AI Agent 的博途工程接口。  
  
它通过 TIA Portal Openness，将 AI 的任务规划与博途里的实际工程操作连接起来，支持工程检查、PLC 程序处理及编译诊断等功能。  
  
主要面向 TIA Portal V21，可以在测试工程中探索 AI 辅助开发的工作流程。  
  
🔗 [github.com/Czarnak/tia-po…](https://github.com/Czarnak/tia-portal-mcp)  
  
⸻  
AI 辅助工控开发  
  
④ tia-portal-openness-ai  
  
对中文用户比较友好的博途 AI 自动化工具。  
  
项目提供了 AI Skill 和 C# 开发框架，帮助 AI 理解和调用博途 Openness 接口。  
  
可以尝试用自然语言描述工程任务，例如读取设备信息、导入 SCL 程序或辅助编译。  
  
支持 V15—V21，具体功能需要结合安装版本确认。  
  
🔗 [github.com/huahaizo/tia-p…](https://github.com/huahaizo/tia-portal-openness-ai)  
  
⸻  
AI 辅助工控开发  
  
⑤ totally-integrated-claude  
  
这是我比较感兴趣的一个项目。  
  
它将博途开发相关的专业知识和操作流程封装成 Skills 插件，支持 Claude Code、Codex 等 AI 工具。  
  
涉及 PLC 程序、工程管理、HMI 开发及 Openness API 等内容。  
  
对于想搭建个人 AI 工控助手的朋友，值得研究一下它的技能组织方式。  
  
🔗 [github.com/Czarnak/totall…](https://github.com/Czarnak/totally-integrated-claude)  
  
⸻  
PLC 程序自动生成  
  
⑥ CodeGeneratorOpenness  
  
在自动化项目中，经常会遇到大量结构相似的设备。  
  
比如几十台电机、阀门或输送设备，其控制程序往往具有一定的共性。  
  
这个项目利用 Openness 接口和模板生成控制程序，帮助减少重复编程工作。  
  
可以参考它的实现方法，研究如何建立自己的标准功能块和程序模板库。  
  
🔗 [github.com/mking2203/Code…](https://github.com/mking2203/CodeGeneratorOpenness)  
  
⸻  
HMI 组态开发  
  
⑦ LBS  
  
一个面向 WinCC Unified 的 JavaScript 函数库。  
  
主要用于 HMI 脚本开发，包括变量处理、数组操作等常用功能。  
  
使用思路是根据项目文档，把需要的函数引入 WinCC Unified 工程，并在相应的画面脚本或事件中调用。  
  
对想进一步学习上位机开发的朋友比较有帮助。  
  
🔗 [github.com/Rynstick/LBS](https://github.com/Rynstick/LBS)  
  
⸻  
控制算法学习  
  
⑧ Siemens TIA Portal PID Controller  
  
学自动控制原理时，我们会接触比例、积分、微分，以及各种闭环控制模型。  
  
但这些数学公式最终是怎样变成 PLC 控制程序的？  
  
这个项目提供了基于 SCL 语言实现的 PID、PI 控制器源码。  
  
可以结合自动控制理论阅读源码，从实际程序中理解控制算法的实现过程。  
  
🔗 [github.com/OttoMeister/Si…](https://github.com/OttoMeister/Siemens-Tia-Portal-PID-Controller)  
  
⸻  
数字孪生与虚拟调试  
  
⑨ plc-programmable-3d-simulation  
  
这是我很想深入研究的一个方向。  
  
通过 Unity 和 PLCSIM 搭建三维虚拟设备，让 PLC 程序与虚拟机械进行交互。  
  
即使手边没有真实设备，也可以在虚拟环境里探索传感器反馈、执行机构动作和控制流程。  
  
这个项目比较早，适合参考其三维仿真与 PLC 通信的实现思路。  
  
🔗 [github.com/stefan-schindl…](https://github.com/stefan-schindler/plc-programmable-3d-simulation)  
  
⸻  
数字孪生与虚拟调试  
  
⑩ PLC_Sim  
  
一款开源的西门子 S7-300 PLC 模拟器。  
  
支持基础梯形图逻辑、数字量 I/O 及 TCP/IP 通信。  
  
适合研究 PLC 仿真器的实现原理，以及如何通过虚拟输入、输出验证简单的控制逻辑。  
  
项目基于较早版本开发，不能完全替代官方 PLCSIM。  
  
🔗 [github.com/adalbertuschri…](https://github.com/adalbertuschris/PLC_Sim)  
  
心得体会：转行到自动化以后，我越来越觉得，这个行业值得学习的东西远不止 PLC 编程本身。  
  
控制理论、计算机技术、工业通信、机器人，再到如今的 AI，这些知识其实都在相互连接。  
  
以上项目是我根据开源资料整理的学习清单，还没有逐一实测。后面也想挑几个感兴趣的项目实际跑一遍，再分享自己的学习过程和踩坑记录。  
  
如果有已经在工控领域应用 AI 的大佬朋友，也欢迎交流一下嘿嘿！

![Image](<stephen%20(@steph88u).assets/image-01.jpg>)

---

是哇现场安全大于天