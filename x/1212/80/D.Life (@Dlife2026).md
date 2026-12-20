---
author: "D.Life"
handle: "@Dlife2026"
source: "https://x.com/Dlife2026/status/2129921334570607051"
date: 2026-12-07T12:49:52.000Z
type: thread
likes: 476
reposts: 72
replies: 29
bookmarks: 796
views: 78819
---
# D.Life (@Dlife2026)

Qwen4-35B-A3B 开源才 3 天，Hugging Face 已经被各种魔改版刷屏了。帮大家把目前最值得试的 4 大派系全扒了一遍，按自己设备直接抄作业（所有仓库地址放评论区第一条）👇  
  
1️⃣ 极低位宽黑科技派（拯救 12G–16G 独显 PC）  
• 代表：ISTA-DASLab GSQ-RCO GGUF  
• 特点：2.75–3.5 bit 逐层混合精度，主体压到 13.4–16.6 GB（进显存仅 11.9–15.1 GB），自带 MTP 投机解码  
• 注意：需另挂 21.8G (Q8_0) 或 41G (BF16) 的 N-gram 词表放系统内存；RTX 3090 实测 185 tok/s，但极低位宽复杂任务口碑两极  
  
2️⃣ 省心卸载实用派（中小内存 Mac / PC 首选）  
• 代表：Unsloth GGUF / MLX-4bit & mlx-community 4-bit  
• 特点：Unsloth 把 20.5B N-gram 词表自动卸载到 SSD，实测 18GB 内存能跑 3-bit GGUF、24GB 内存能跑 4-bit MLX  
• 48GB 以上 Mac 还是直接上原生 mlx-community 4-bit 配 oMLX 最稳（200k 长文仅占 29.3GB）  
  
3️⃣ 无审查“去拒答”解封派（全网下载已破 188 万）  
• AtomicChat Uncensored 全家桶：同时提供 GGUF 和 Mac 原生 MLX（AD-2bit 到 8bit 全覆盖，4bit 约 35.6GB），保留完整 BF16 视觉编码器，测试拒答率 0/20  
• OpenUncensored / Abiray i1-GGUF：只改第 8–33 层 78 个张量，拒答率从 97% 干到 2%，MMLU 没掉分反而微涨到 71.3%，IQ4_XS 约 31GB  
• Kitani Heretic 2.1.0 版：只动 34 个投影张量，保视觉和 MTP  
  
4️⃣ 极客微调“去 AI 味”派  
• 社区已经做出 Selective MoE Abliteration + Unslop（去翻译腔/套话），95.8% 专家权重原封不动，甚至打包出了 281 KB 的轻量 GGUF LoRA 补丁  
  
一句话选型建议：  
• 16G 独显 PC → ISTA-DASLab IQ3_XXS + Q8_0 词表  
• 24G Mac → Unsloth MLX-4bit（开 SSD 卸载）  
• 48G+ Mac → mlx-community 4-bit + oMLX  
• 讨厌拒答 → AtomicChat Uncensored MLX/GGUF  
  
先收藏防走丢，你现在跑的是哪一版？实测速度多少评论区晒一下👇

---

汇总里提到的全部 Hugging Face 仓库直达：  
  
• ISTA-DASLab GSQ-RCO（13-16GB 极低位宽）：[huggingface.co/ISTA-DASLab/Qw…](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)  
• Unsloth GGUF（支持 SSD 卸载）：[huggingface.co/unsloth/Qwen4-…](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)  
• Unsloth MLX-4bit（24G Mac 可跑）：[huggingface.co/unsloth/Qwen4-…](https://huggingface.co/unsloth/Qwen4-35B-A3B-MLX-4bit)  
• AtomicChat 无审查全家桶（GGUF+MLX）：[huggingface.co/collections/At…](https://huggingface.co/collections/AtomicChat/qwen4-35b-a3b-uncensored)  
• Abiray 无审查 i1-GGUF：[huggingface.co/Abiray/Qwen4-3…](https://huggingface.co/Abiray/Qwen4-35B-A3B-Uncensored-abliterated-i1-GGUF)  
• Kitani Heretic 去拒答版：[huggingface.co/kitaniai/Qwen4…](https://huggingface.co/kitaniai/Qwen4-35B-A3B-Uncensored)

> ![Link card preview](<D.Life%20(@Dlife2026).assets/image-01.jpg>)
> 
> 🔗 [**ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF · Hugging Face**](https://t.co/o85o0gkgJA)
> 
> _From huggingface.co_