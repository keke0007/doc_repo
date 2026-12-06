---
author: "HaruhI凉宫"
handle: "@CommunismHaruh1"
source: "https://x.com/CommunismHaruh1/status/2128812302317367390"
date: 2026-12-04T11:22:58.000Z
type: thread
likes: 299
reposts: 29
replies: 6
bookmarks: 183
views: 7840
---
# HaruhI凉宫 (@CommunismHaruh1)

卧槽！学电子信息的朋友，你们做模电实验和课程设计用的Multisim，居然也有AI Skill了！  
  
刚在GitHub上挖到一个宝藏项目，目前才19颗Star。  
  
只需要用自然语言描述电路设计要求，AI就可以辅助生成经过数值仿真验证的Multisim工程。  
  
· 模拟电路设计  
· 三极管共射放大电路  
· MOSFET与JFET电路  
· 运算放大器设计  
· 整流与滤波电路  
· 波特图与频率响应分析  
· 瞬态波形分析  
· 电路参数自动校验  
· Multisim原生.ms14工程交付  
  
最让我感兴趣的是，这个Skill内置了ngspice仿真引擎。  
  
AI生成电路后，必须先进行真实的数值仿真，检查电路能否正常运行，以及增益、截止频率等指标是否满足设计要求。  
  
不达标就修改电路重新仿真。  
  
而且开发者还解决了Multisim导入SPICE网表时丢失器件模型和分析参数的问题。  
  
仓库甚至直接提供了9个已经生成好的Multisim工程，打开按F5就能看仿真结果。  
  
从之前的MATLAB、PCB、AMD FPGA，到现在的Multisim……  
  
感觉传统工科专业软件正在被AI Agent一个个打通。  
  
搞电子信息、电气工程、自动化的朋友真的可以收藏一下！  
  
项目已开源，安装方式很简单  
👇

![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-01.jpg>)
![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-02.jpg>)
![Image](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-03.jpg>)

---

懒人安装方法：  
  
直接把下面这段话发给你的Claude Code：  
  
请读取并安装[github.com/zuoliangyu/mul…](https://github.com/zuoliangyu/multisim-spice)中的Skill，检测本机Multisim环境，并使用仓库提供的示例工程完成仿真验证。  
  
内置ngspice 46，无需安装Python，无需额外AI API。  
  
已验证Multisim 14.x，MIT开源协议。

> ![Link card preview](<HaruhI凉宫%20(@CommunismHaruh1).assets/image-04.jpg>)
> 
> 🔗 [**GitHub - zuoliangyu/multisim-spice: multisim自动化仿真**](https://t.co/L3tPKsEUVk)
> 
> _From github.com_