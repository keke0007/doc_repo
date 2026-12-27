---
author: "陈大黄"
handle: "@realchendahuang"
source: "https://x.com/realchendahuang/status/2135786197733748861"
date: 2026-12-23T16:31:08.000Z
type: tweet
likes: 37
reposts: 4
replies: 9
bookmarks: 45
views: 3249
---
# 陈大黄 (@realchendahuang)

我最近在实践一种新的 AI 协作方式，叫做元工作区（Meta-Workspace）。  
  
什么叫元工作区？它是其他工作区或者其他项目的总控台，也可以说是一个总的项目区，主要负责记录各个项目的信息和当前进度。平时本地同时维护十几个项目，不用再开一堆编辑器窗口来回切，只开这一个总控台就行。  
  
它的核心用法是通过 Skill 把所有独立项目挂接进来。  
  
在元工作区里，给本地的每个项目建立一个对应的 Skill，里面记录目标项目的本地路径、常用命令、原仓规则和最新进度。  
  
调用起来有两种方式。  
  
一种是显式调用，平时这些项目 Skill 关闭自动触发、不占上下文，想改哪个项目就直接敲 /p-a、/p-b 这样的斜杠命令把它唤出来；  
  
另一种是交给 AI 自己判断，直接描述你想改什么需求，让 AI 根据总控台里的索引自动匹配并指定调用对应的项目，跨目录干完活再把最新进度同步回来。  
  
这套结构完全基于本地文件夹、Markdown 和通用的 Skills 规范，不绑定某一款编辑器，在 Claude Code、Cursor、Codex、Antigravity 之间随便切换，打开同一个元工作区都能直接接着用。各项目的进度文件留在各自原仓里，通过本机全局 gitignore 隐藏，也不会污染原项目的 git 记录。  
  
如果大家希望在自己电脑上实现元工作区，直接复制下面这段 Prompt 发给手头的 AI，就能复刻出来。  
  
---  
  
请帮我在本机搭建一套元工作区（Meta-Workspace），作为我电脑上所有项目的总控台，支持通过 Skill 显式斜杠调用和 AI 自动匹配调用来跨目录操作各个项目。请按以下步骤执行：  
  
1. 先向我确认两个路径：平时存放项目的根目录列表（例如 ~/code 等），以及元工作区的存放位置（默认 ~/meta-workspace）。  
2. 在元工作区根目录生成一份极简的 AGENTS.md，写明以下规则：  
- 支持两种调度方式：我直接敲 /p-<slug> 时显式加载对应项目 Skill；我用自然语言提需求时，先查索引自动定位目标项目并加载其 Skill；  
- 跨目录干活必须显式进入目标项目路径（cd <repo> 或 git -C <repo>），遵守原仓库自己的规范、测试和构建命令；  
- 实质改动结束后，更新目标项目原地的 .meta-state/STATE.md（控制在 45 行以内），并同步刷新元工作区里的索引和对应 Skill；  
- 严禁在元工作区或任何 Skill 里写入私钥、密码、API Key、Cookie 或 .env 内容。  
3. 配置本机全局 Git 忽略文件（git config --global core.excludesfile），把 .meta-state/ 加入全局忽略，确保原地状态文件不污染任何业务仓库或开源仓库的 git status，且不改动各项目自身的 .gitignore。  
4. 扫描我确认的项目根目录，在元工作区里生成两样东西：  
- 一份轻量项目总索引文件（如 projects.md），供 AI 在我未指定斜杠命令时快速检索并自动指定调用；  
- 在 .agents/skills/ 下为每个项目 1:1 生成独立的 p-<项目名>/SKILL.md，头部包含 disable-model-invocation: true，平时零上下文占用，正文分自动同步区（路径、技术栈、常用命令、原仓文档指针、STATE 摘要）和人工补充区（后续刷新时保留不覆盖）。  
5. 写一个零第三方依赖的轻量同步脚本（纯 Python 3 标准库），以后新增、删除项目或更新某个项目的 STATE.md 后，跑一次脚本就能自动刷新总索引和全部 p-* Skill。  
6. 搭建完成后，给我列出生成好的项目斜杠命令清单和日常使用方式。

![Image](<陈大黄%20(@realchendahuang).assets/image-01.jpg>)

> **陈大黄 (@realchendahuang)**
> 
> 我电脑里装了十几个项目，最烦的是什么呢？就是每次想要进哪个项目、去干哪个任务，我觉得这样还是不够优雅，所以现在换了个思路：  
>   
> 我单独建了一个叫DotBox的项目，这个项目是总控项目，平时只在这个项目里跟AI进行对话。 x.com/i/status/21356…
> 
> ![Image](<陈大黄%20(@realchendahuang).assets/image-02.jpg>)