---
author: "弱智吧太守"
handle: "@IntimacyLabX"
source: "https://x.com/IntimacyLabX/status/2138439996973658396"
date: 2026-12-31T01:00:00.000Z
type: thread
likes: 143
reposts: 15
replies: 8
bookmarks: 138
views: 7300
---
# 弱智吧太守 (@IntimacyLabX)

卧槽，AI 现在连 PCB 打板前的工程检查都能做了。  
  
对于电子工程专业的学生、硬件工程师，以及喜欢自制键盘、机器人和电路板的朋友，这个开源 Skill 值得收藏。  
  
GitHub 项目：pcb-layout-skill  
  
让 Codex 或 Claude Code 获得 PCB 布局分析与工程检查能力，辅助完成：  
  
- 电子元器件布局检查  
- PCB 走线宽度与载流能力计算  
- 过孔载流能力计算  
- 阻抗计算  
- 去耦电容布局检查  
- DC-DC 转换器布局审查  
- 电源路径分析  
- Gerber 生产文件验证  
  
最有意思的是，它不只是让 AI 阅读电路设计文件并给出建议。  
  
还可以根据 Gerber 和钻孔文件重建电气连接关系，并与 IPC-D-356 网表进行比对，排查潜在的断路、短路以及钻孔缺失问题。  
  
在项目相关的测试案例中，删除过孔钻孔信息后，能够检测到 ERROR OPEN 和 ERROR NO_DRILL；人为连接不同网络后，也能检测到短路。  
  
想象一下：  
  
辛辛苦苦画了几天 PCB，等了一周才收到板子，结果发现一个走线错误导致整批报废。  
  
现在可以在发给工厂之前，让 AI 辅助执行一轮额外的工程检查。  
  
虽然不能替代专业 DRC 和人工审核，但作为 PCB 投产前的第二道检查防线，确实很实用。  
  
开源项目，安装方式放在评论区。

![Image](<弱智吧太守%20(@IntimacyLabX).assets/image-01.jpg>)
![Image](<弱智吧太守%20(@IntimacyLabX).assets/image-02.jpg>)
![Image](<弱智吧太守%20(@IntimacyLabX).assets/image-03.jpg>)

---

请帮我安装并配置以下 PCB 设计与工程验证 Skill：  
  
[github.com/studio-edul/pc…](https://github.com/studio-edul/pcb-layout-skill)  
  
请自动完成以下任务：  
  
1. 读取项目 README.md 和 SKILL.md，确认安装方式。  
2. 将 pcb-layout-design 安装至当前 Agent 的全局 Skills 目录。  
3. 检查 Python 环境并安装所需依赖。  
4. 运行项目自带的单元测试及 PCB 示例。  
5. 验证元器件布局检查、走线宽度计算、过孔载流计算、阻抗计算和 Gerber 网表验证功能。  
6. 使用示例文件测试短路、断路和钻孔缺失检测。  
7. 输出安装路径、依赖版本、测试结果及中文使用说明。  
  
所有工程计算必须调用项目提供的真实 Python 脚本，不允许仅依靠语言模型推测结果。未经我的许可，不得修改原始 PCB 设计文件。

> ![Link card preview](<弱智吧太守%20(@IntimacyLabX).assets/image-04.jpg>)
> 
> 🔗 [**GitHub - studio-edul/pcb-layout-skill: PCB layout skill for AI coding agents: deterministic...**](https://t.co/byHM6lLTAR)
> 
> _From github.com_