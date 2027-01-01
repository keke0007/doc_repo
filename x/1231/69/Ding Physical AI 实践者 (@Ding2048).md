---
author: "Ding | Physical AI 实践者"
handle: "@Ding2048"
source: "https://x.com/Ding2048/status/2137474554327076911"
date: 2026-12-28T09:03:40.000Z
type: thread
likes: 14
reposts: 2
replies: 5
bookmarks: 14
views: 1405
---
# Ding | Physical AI 实践者 (@Ding2048)

好家伙！PID 之外还有一层：模型预测控制 MPC，现在能塞进嵌入式实时跑了！  
  
acados 是非线性最优控制求解器，弗赖堡大学 syscop 团队主导。说白了，MPC 就是每个周期先拿模型往前预测一段、算出最优的控制量、只执行第一步，下一周期再重算。acados 干的就是中间那步求解，C 语言核心，专为实时和嵌入式设计。  
  
最后你手里能拿到这些：  
· 一串最优控制量和预测轨迹，约束直接写进问题里  
· 滚动时域估计 MHE 的状态和参数估计  
· 生成的自包含 C 代码，编译进自己的嵌入式工程  
· Python、MATLAB 接口里用 CasADi 建的模型  
  
这不是给你几页 MPC 论文公式，是真的在四旋翼、腿足机器人、自动驾驶、风机上跑过的求解器。跟前面 CasADi、python-control 隔开看：CasADi 负责建模和求导，acados 负责把问题在毫秒级周期里反复解出来。  
  
以前 MPC 大多停在仿真和论文里，实时求解太重，嵌入式跑不动。现在求解器现成，精力花在建模和约束设计上。  
  
搞机器人、过程控制、能源系统，或者学现代控制的，这个值得收藏一下。  
  
它是求解器，不是现成控制器，模型建不准、约束写不对，解得再快也是错的；授权是 BSD-2-Clause，代码开源，装进自己的产品不要求公开你的代码，但依赖组件要另行核对。要用到实际项目中，必须经过充分验证测试。  
  
项目已开源，懒人上手方法在首评👇

![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-01.jpg>)
![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-02.jpg>)

---

直接把下面这段话发给你的 Claude Code、Codex 或 Antigravity：  
请读取 [github.com/acados/acados](https://github.com/acados/acados) 的 README 和 [docs.acados.org](http://docs.acados.org) 安装页，先按 CMake 说明编译安装 acados 本体，再 pip install -e interfaces/acados_template 装 Python 接口（Python 3.11 以上），跑 examples/acados_python/getting_started/minimal_example_ocp.py，确认能求解并打印结果。  
  
BSD-2-Clause。注意两点：它不是一条 pip 就完事，本体要编译、环境变量 ACADOS_SOURCE_DIR 和库路径要设对；先跑官方最小示例，别一上来套自己的系统，模型和约束先在仿真里验。

> ![Link card preview](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-03.jpg>)
> 
> 🔗 [**GitHub - acados/acados: Fast and embedded solvers for nonlinear optimal control and nonlinear model...**](https://t.co/bBnlK6lcjL)
> 
> _From github.com_