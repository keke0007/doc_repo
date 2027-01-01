---
author: "余电 Zero"
handle: "@Yudian_Zero"
source: "https://x.com/Yudian_Zero/status/2138553513055551779"
date: 2026-12-31T08:31:04.000Z
type: tweet
likes: 109
reposts: 10
replies: 19
bookmarks: 134
views: 12048
---
# 余电 Zero (@Yudian_Zero)

8GB 显存的笔记本，居然也能本地跑 Meta 的 Muse 30B 了！！  
  
改代码速度接近 200 Token/s！  
  
今天刚开源的 Basalt-Ada，把 Meta 的 Muse Glimmer 1.5 30B 跑在了普通游戏本上。  
  
作者实测配置：  
• RTX 4060 Laptop：8GB 显存  
• 16GB 内存  
• Windows 11 + WSL2  
  
输出速度：  
• 修改已有代码：196.9 Token/s  
• 从零写 Python：98.9 Token/s  
• 日常聊天：39.3 Token/s  
  
更离谱的是，这次不用靠 SSD 反复读取模型权重。  
  
采用约2 bit量化，配合 DFlash 加速。HumanEval+ 编程测试仍通过了151/164道题，原版为160/164。  
  
手里有 RTX 40 系列显卡的，可以直接下载已经转换好的模型，按教程本地部署，不用购买 API。  
  
开源仓库：  
[github.com/Yash456k/Basal…](https://github.com/Yash456k/Basalt-Ada)

![Image](<余电%20Zero%20(@Yudian_Zero).assets/image-01.jpg>)