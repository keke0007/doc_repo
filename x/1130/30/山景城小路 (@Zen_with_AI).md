---
author: "山景城小路"
handle: "@Zen_with_AI"
source: "https://x.com/Zen_with_AI/status/2127108162876817726"
date: 2026-11-29T18:31:20.000Z
type: tweet
likes: 41
reposts: 4
replies: 3
bookmarks: 36
views: 2281
---
# 山景城小路 (@Zen_with_AI)

今早跟着huggingface最新的文章训练了自己的agnet swarm. 推荐给大家参考一下  
  
智能体之间沟通，究竟是真有用，还是只是多花了算力？这是系列第 1 篇，用一个小实验作示范。  
  
一、背景  
swarm 最近很火，但大不等于有效。Noam Brown 估计 Navier-Stokes 的结果里，来自协作的不到 10%。所以要在等 token 预算下比较。  
二、多智能体 RL 基础  
团队共享奖励但各看局部，难点是队友在变、信用分配、消息本身属于策略。组织方式分层级和分布式，本文用分布式。  
  
三、实验  
4 个智能体共享一个 Qwen3-0.6B，各持一个数字，靠发消息汇总，有人交出排好序的列表即成功，用的 token 越少奖励越高。  
  
四、结果  
成功率 6.6% 升到 82.3%，token 少 37.4%，广播反而更多。未训练团队重试 8 次只有 37.5%，却多花约 13 倍 token。  
  
五、复现  
2 张 H200，约 5 小时、50 美元，用 TRL 加 HF Jobs。  
  
====  
如果想follow这个文章的实验，需要什么设备和支持的基础：  
  
设备  
不需要本地 GPU。训练和评估都在 Hugging Face Jobs 上跑，文章用的是 2 张 H200：一张跑 vLLM 采样，一张训练。  
本地只需要一台能开终端的电脑，用来建 bucket、提交任务、下载结果。  
想在自己的机器上跑，至少要两张 H100 或 H200 级别的卡。脚本里 vLLM 的 max-model-len 是 40960、并发序列 512，消费级显卡基本不够。  
  
费用与时间  
文章估计约 5 小时、约 50 美元。  
TRL 自己的一次运行在 2 张 H100 上约 4.8 小时，检查点 50 的留出成功率是 60.9%。  
想更接近原实验（75 次更新，每次 256 个团队），rollout 量是三倍，超时要调到 24h，费用也会明显更高。  
Jobs 的价格和开通条件我没有查证，开跑前请先看 Hugging Face 的定价页。  
  
账号与软件  
一个能运行 Jobs 并创建 bucket 的 Hugging Face 账号。  
用 uv 安装 huggingface_hub==2.4.0，再 hf auth login。  
镜像和依赖版本都在脚本里写好了（vllm 0.32.0、TRL 源码），不用自己装。  
训练完用 uvx trackio show 看曲线。同步下来的结果里，检查点权重是最大的下载。  
  
知识基础  
基本的命令行和 Python。  
理解 RL 的基本概念，如奖励、advantage、策略梯度，文章里的 GRPO 式组内归一化够用。  
不需要提前会 vLLM、TRL 或多智能体 RL，脚本是现成的，文章前半部分也会补多智能体基础。  
想看懂并改动任务，建议先读一遍原论文 s³（arXiv 2611.08615）和 TRL 的 async_grpo_s3_aggregation 示例。  
  
不想花钱的路线  
先读文章，对着 Figure 3、4 和结果表理解训练曲线，再看 TRL 示例代码，做到能讲清奖励公式和 advantage 的分配，这一步完全免费。想动手再决定要不要付费跑一遍。  
  
[huggingface.co/blog/training-…](https://huggingface.co/blog/training-swarms)

![Image](<山景城小路%20(@Zen_with_AI).assets/image-01.png>)