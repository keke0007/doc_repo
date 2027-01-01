---
author: "Bojie Li"
handle: "@bojie_li"
source: "https://x.com/bojie_li/status/2137411829802668342"
date: 2026-12-26T17:35:39.000Z
type: tweet
likes: 459
reposts: 41
replies: 17
bookmarks: 428
views: 35368
---
# Bojie Li (@bojie_li)

非常好的文章！半年前我总是苦恼 SFT 之后通用能力丢失，有时候话都说不利索了，加了通用能力保持集效果也不好。  
  
问题是，人造的 SFT 数据是 off policy，模型不知道重点该学哪，而且人造的 SFT 数据里经常有很多不在 context 的隐藏规则和信息，训进去以后模型就学会了编造幻觉。  
  
后来我发现 RFT 是个好办法，重复采样多次，找出回复最好的一次，放进训练集。这样就基本做到了 on policy。  
  
针对治理工具面、调优 prompt 和工具描述、确保 context 包含所有必要信息后，模型已初具能力的情况，我现在一般这样做：  
  
1. 首先 RFT，看模型能否有概率输出正确的工具调用或较好的回答，如果有，就选出这些好的例子，放进 SFT 数据集。  
  
2. 如果 RFT 采样不出好回答，尝试在 prompt 中加简短的提示（hint），看能否采样出好回答。如果能，就用这样筛出来的例子。  
  
3. 如果加 hint 也搞不定，就从最好的大模型（教师模型）蒸馏。如果能找到 tokenizer 相同的大教师模型可以用 OPD，如果找不到就生成例子走 SFT。  
  
如果最好的大模型都不能输出想要的答案，首先应该治理工具面、优化 prompt 和工具描述、优化 context layout，确保最好的大模型能够不经提示输出正确答案。尽量不要手动编写 SFT 数据。  
  
作者提出的方案主要针对模型完全不具备的能力，例如生成 SVG：  
  
1. 从教师模型蒸馏，形成基本能力；  
2. 用 RFT 方法，从模型多次的输出中采样出较好的，作为 SFT 数据，以提升模型输出正确的概率；  
3. 对 SFT 之后仍然经常出错的 bad case，用加 hint 的方法，针对性地纠正错误。

> **Shuyao Xu (@ShuyaoTimXu)**
> 
> Make SFT great again!  
>   
> I believe next-token prediction on good trajectories is the most essential (本质) part of post-training. So I wrote a blog post about it. It covers:  
>   
> 1. How to curate tasks that balance verifiability and realism  
> 2. How to evaluate rollouts for rejection