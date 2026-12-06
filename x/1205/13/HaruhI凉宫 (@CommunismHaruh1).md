---
author: "HaruhI凉宫"
handle: "@CommunismHaruh1"
source: "https://x.com/CommunismHaruh1/status/2128679886218998242"
date: 2026-12-04T02:36:48.000Z
type: thread
likes: 87
reposts: 20
replies: 3
bookmarks: 80
views: 5651
---
# HaruhI凉宫 (@CommunismHaruh1)

有点狠了！现在连锂离子电池内部的电化学反应，都能让Codex辅助模拟了！  
  
刚在GitHub上挖到一个专门针对电池电化学仿真的AI Skill，底层调用的是开源电池数学建模框架PyBaMM。  
  
装上之后，可以辅助完成：  
  
· 锂离子电池充放电仿真  
· DFN电化学模型求解  
· SPM单颗粒模型计算  
· 不同充放电倍率下的性能分析  
· 电池内部离子传输模拟  
· 电压与容量变化曲线绘制  
· 仿真结果与实际实验数据对比  
· 求解精度与网格收敛性检查  
  
真正让我感兴趣的是，这个Skill居然还加入了数值计算的独立验收机制。  
  
同一个电池模型，通过调整求解精度和加密计算网格，分别检查数值求解误差与离散误差。  
  
如果有实际电池的测试数据，还可以进一步对比实验曲线和仿真曲线，计算误差。  
  
不是让AI凭空预测电池性能，而是让AI调用专业的电化学计算引擎。  
  
从第一性原理计算、拉曼光谱分析，到现在的电池电化学仿真……  
  
感觉搞新能源和生化环材的朋友，真的快要凑齐一整套AI科研工具箱了。  
  
项目已开源，安装方式很简单  
👇

![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-01.jpg>)
![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-02.jpg>)
![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-03.jpg>)

---

懒人安装方法：  
  
直接把下面这段话发给你的Codex或Claude Code：  
  
请读取并安装 [github.com/K-Dense-AI/sci…](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/pybamm) 中的PyBaMM Skill，按照SKILL.md配置Python 3.12及对应版本的计算依赖，并运行内置电池充放电案例，完成数值精度验证。  
  
MIT开源协议，支持本地科学计算。