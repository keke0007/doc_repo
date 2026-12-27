---
author: "Jiachen"
handle: "@yujiachen_y"
source: "https://x.com/yujiachen_y/status/2136899682853073241"
date: 2026-12-26T18:59:20.000Z
type: tweet
likes: 67
reposts: 4
replies: 4
bookmarks: 42
views: 4163
---
# Jiachen (@yujiachen_y)

快跨年了就从个人角度展望一下 2027 年的 harness 演进方向吧，欢迎大家锐评：  
  
物理层面：  
1. 更原子化、标准和多样化的 agent 运行时：手脑分离、多沙箱、存算分离等架构被广泛采纳。  
2. 接 1，出现更多针对 agent 运行时的云产品。  
  
验证 / human-in-the-loop 层面：  
3. 形式化验证铺开，各类 harness 都会支持不同的形式化验证，和之前 IDL 支持不同语言的编译器一样。  
4. 更强的模型能力带来跟多的安全管制，出现针对 harness 的安全标准和分级。  
  
模型相关：  
5. harness 作为模型的运行时，会更多和模型行为绑定，出现跟多的特化 harness（如 skydive），以及会有 harness API 作为模型 API 的上层封装和运行状态的存储，被 host 云服务上（responses API 已经很早就开始做这类事情了）。  
6. 接 5，甚至会出现影响模型权重的 harness，我不知道这个会是怎样的，但我觉得应该要有。  
  
最后再放个叠甲声明：只是预测 27 年 Q1 到 H1，要是感觉太复杂欢迎选择大睡理论 😴