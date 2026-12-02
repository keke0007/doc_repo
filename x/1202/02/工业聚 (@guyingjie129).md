---
author: "工业聚"
handle: "@guyingjie129"
source: "https://x.com/guyingjie129/status/2128042370411462789"
date: 2026-11-30T00:55:09.000Z
type: thread
likes: 14
replies: 1
bookmarks: 9
views: 2131
---
# 工业聚 (@guyingjie129)

为什么最后常常不如裸上呢？  
  
因为所有模型都是错的，有些模型是有用的，这有用与否的判断是情境的，围绕当下的问题逆向展开的。  
  
于是，本体检索如果是固定仪式，你得到了本体税；如果本体是跟原始材料平等的可选工具，绝大部分问题都可以从原始材料➕情境上下文中重建，本体常常只提供了部分信息而非全部，情境重建跟预提炼的本体信息不一致，本体则成为干扰因素。  
  
负面居多，因为临场反应比教科书更能适应当下，特别是愈发聪明的模型的临场反应。  
  
烧很多tokens而不带来稳定优势。

> **porco (@SeanchenZ)**
> 
> 最近在研究 Ontology Engineering，我越来越觉得，Ontology 真正的护城河并不在于本体建模技术本身，而在于其背后四门更基础的学科：  
>   
> 1. 运筹学（Operations Research）  
>   
> 理解如何在有限资源和约束条件下做出最优决策。无论是工厂的生产调度，还是 Multi-Agent

---

Harness 背后是控制论的思想，这一点日益为人熟知。  
  
Loop 背后是因果推断的思想，现阶段则鲜为人知。  
  
因果推断也是讲概率的，不是演绎推理这类确定性规则驱动模式。  
  
因果推断的行动逻辑是——基于假设进行建模，基于因果模型进行干预/推理（甚至进行反事实推理），基于反馈进行修正（既可以是修正因果路径概率权重，也可以是修正因果模型本身），循环迭代。  
  
上述行动逻辑对 Agentic Loop Engineering 和 Human Loop Engineering 都有效，人类科研也是这个模式。  
  
LLM 工作机制是纯概率的，Harness 使 LLM 接入了外部 System，成为其组成部分。  
  
因果推断发生在 LLM-System Interaction 中，是 System 的 Feedback 让 LLM 不断修正自己视野（Context）里的因果假设，据此给出不同的干预（Tool calls via Harness)，是 System Reaction 自身的整体性，让只看到局部上下文的 LLM 的"干预-观察"变得可收敛。  
  
也就是说，LLM 在 LLM-System Interaction 提供的因果性和整体性中，去稳定地兑现其现实价值。  
  
在上述 Agentic Loop Engineering 解读框架中，我们可以得到一个最佳实践——长程整合与火力覆盖。  
  
长程整合是指原贴提出的，让 LLM/Agent 去做更复杂的任务、更长程的目标，这势必要求更充分的 LLM-System Integeration，只有跟 System 愈发紧密的整合，拥有更好的干预手段和观测工具，上述因果循环才能持续运转。  
  
火力覆盖则是指，LLM 有效的局部视野，只观测到 System 里的少数因果路径，它可以完成任务，但未必以我们期待的方式（Reward Hacking）。我们需要多条 Loop 以不同 Perspective/Intent 驱动 LLM/Agent 在特定约束框架内不断 Refined，使得多次局部视野下的“观测-干预”的叠加，拼成了一个整体视野。  
  
以我开发 fstate 为例，它是一个 State Management Library/Framework；如果只靠我输入提示语改善它，或者我使用它来完成几个 Side Projects，它终究只得到片面打磨。  
  
一个真实的符合长程整合+火力覆盖的实践案例——  
  
寻找四种类型的重型开源项目，每类各2个以互相参照，加起来8个项目，用 1 个 Orchestrator Session 去派生 8 个 Rewriter Sessions 推进用 fstate 重写并解决重写过程中遇到的 Bugs、特性缺失和特性完善等问题，每解决一个就广播框架变化到所有 Rewriter Sessions，形成项目和框架的协同演进；编排会话将定期派生8个巡查会话，对照原版开源项目和重写版之间的差异，反馈巡查结果，驱动重写会话打通核心流程而不陷入局部纠缠（外部视野注入）。  
  
再有一个异质会话定期作为 Reviewer 检测 1 编排+8巡查+8重写的 Session Team 的工作情况，并与我协商纠偏（外部视野注入）。  
  
看起来非常复杂，近 20 个 Sessions 在工作，实际上我只跟 Orchestrator/Reviewer 说话，其它的都是内部过程。  
  
该实践模式卓有成效，带来只靠我本人无法想象的新洞察和改善，直接提升了我对 fstate 背后的设计思想的理解深度。是的，一旦你开启长程整合与火力覆盖，Agent 比你更懂你的创造物。  
  
这就是现在和未来的新语言/新框架的开发方式，过去的项目成为火力覆盖的燃料，将新语言/新框架从头到尾烧制多轮，直到烧出完美的青花瓷。

![Image](<工业聚%20(@guyingjie129).assets/image-01.jpg>)
![Image](<工业聚%20(@guyingjie129).assets/image-02.jpg>)
![Image](<工业聚%20(@guyingjie129).assets/image-03.jpg>)
![Image](<工业聚%20(@guyingjie129).assets/image-04.jpg>)
![Image](<工业聚%20(@guyingjie129).assets/image-05.jpg>)
![Image](<工业聚%20(@guyingjie129).assets/image-06.jpg>)
![Image](<工业聚%20(@guyingjie129).assets/image-07.jpg>)

> **工业聚 (@guyingjie129)**
> 
> 个人或企业在 AI/Agent 实践上走偏，常常来自一个根深蒂固的误解——认为 LLM 的犯错分布和人类的犯错分布相似。  
>   
> 对人类来说，简单/基础的问题里错误率低，复杂/艰深的问题里错误率高；这是一个不均匀、非对称的错误分布。  
>   
> 然而 LLM
> 
> ![Image](<工业聚%20(@guyingjie129).assets/image-08.jpg>)
> ![Image](<工业聚%20(@guyingjie129).assets/image-09.jpg>)
> ![Image](<工业聚%20(@guyingjie129).assets/image-10.jpg>)