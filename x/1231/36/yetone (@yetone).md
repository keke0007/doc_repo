---
author: "yetone"
handle: "@yetone"
source: "https://x.com/yetone/status/2138421135159230594"
date: 2026-12-30T23:45:03.000Z
type: tweet
likes: 1101
reposts: 117
replies: 185
bookmarks: 1373
views: 103252
---
# yetone (@yetone)

受 Karpathy 软件工厂（autoresearch / [spawn.sh](http://spawn.sh)）启发，把这套「演化搜索」工作流直接做进了 Alma v0.4.3210 的看板和 Legion 里。  
  
核心思路很简单：不再指望靠几轮对话一次写对，而是人定目标与边界，多个 Coding Agent（Claude Code / Codex / OpenCode 等）在独立 worktree 里并行试错，看门狗防早停；由宿主机真实校验 + 独立代码审查做裁判，更优且更简洁的保留推进，失败的自动回退并归档到 Git ref。主分支全程零污染，天亮打开 Diff 和日志一键合并或建 PR。  
  
不用写脚本，也不用自己配验证命令——看板自动驾驶和 Legion 小队都支持直接用自然语言描述验收目标，大模型自动读仓库推导并宿主机干跑自检。  
  
Desktop / Server / CLI / iOS / Android 已同步更新：[alma.now](https://alma.now)

![🎥 Video](<yetone%20(@yetone).assets/image-01.jpg>)