---
author: "Tao Wang"
handle: "@Tao100086"
source: "https://x.com/Tao100086/status/2130577494420173270"
date: 2026-12-09T08:17:13.000Z
type: tweet
likes: 565
reposts: 139
replies: 13
bookmarks: 850
views: 33996
---
# Tao Wang (@Tao100086)

Hugging Face 新出了一门课 Training Agents 课程（训练智能体课程），聚焦 LLM 后训练（post-training） 的免费课程，重点教你不靠外部套壳，怎么通过后训练（Post-training），把一个参数很小的模型训成真能干活的 Agent。  
  
课程直接带着从 1.7B 的 Qwen3 小模型上手，一步步训出能调工具解 Python 题的 Agent，最终项目则是用 Qwen3.5-2B 训出一个能自主分析数据文件的 Agent。  
  
一共 8 个单元，目前 Unit 0–2 已上线：  
  
1. 基础与评估（Unit 0–1）：怎么读 Agent 运行轨迹（Trace）、怎么搭评估基线——每次训完你都得用数据证明，模型真的比原来多解决了一些问题。  
2. 监督微调 SFT（Unit 2）：把强模型写代码、调工具、看报错、修 Bug 的完整轨迹喂给小模型模仿。  
3. 知识蒸馏 Distillation（Unit 3）：让小模型自己上手试，由教师模型在 token / 概率层面给指导。  
4. 强化学习 RL（Unit 4）：用 GRPO 根据任务完成得分自我进化。  
5. 真实场景进阶（Unit 5–7）：进入多轮 RL 环境、异步训练与真实的 Agent Harness，最后提交模型拿认证（分 Unit 4 基础认证和 Unit 7 终极认证两档）。  
  
几个对开发者很友好的细节：  
  
• 课程和数据集全免费，有 Python 和 LLM 基础就能跟（预计每周 4–6 小时）  
• 不需要本地有 GPU，实训全在 Hugging Face Jobs 上跑，甚至可以直接让你的 Code Agent 帮你跑训练  
• 前 6 个单元跑完算力成本大概只需要 $22 左右的 HF Credits  
  
学完还有证书拿，有两个级别：  
Fundamentals（Unit 4 后）：提交你在 Unit 2–4 训练的模型。  
Final（Unit 7）：提交数据分析任务上训练的模型。  
  
这门课给了一条很实在的落地路径：  
  
在很多高频、垂直、结果可验证的业务场景里，先用旗舰大模型跑通 Agent，把优质执行轨迹沉淀成数据，再后训练成一个低成本、可本地部署的 2B 级专用小模型——这可能会成为个人开发者和小团队接下来很值钱的一项手艺。  
  
课程地址 👇

> ![Link card preview](<Tao%20Wang%20(@Tao100086).assets/image-01.jpg>)
> 
> 🔗 [**Welcome to the Training Agents course · Hugging Face**](https://t.co/Hip51w5lJ7)
> 
> _From huggingface.co_