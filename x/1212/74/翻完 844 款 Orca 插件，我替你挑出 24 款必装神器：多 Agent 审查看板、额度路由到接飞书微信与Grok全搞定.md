---
author: "老熊搞AI"
handle: "@laoxiongAI"
source: "https://x.com/laoxiongAI/status/2130099619455779207"
date: 2026-12-08T00:38:19.000Z
type: article
likes: 260
reposts: 38
replies: 21
bookmarks: 452
views: 19924
---
# 翻完 844 款 Orca 插件，我替你挑出 24 款必装神器：多 Agent 审查看板、额度路由到接飞书微信与Grok全搞定

*By 老熊搞AI (@laoxiongAI)*

![Banner](<翻完%20844%20款%20Orca%20插件，我替你挑出%2024%20款必装神器：多%20Agent%20审查看板、额度路由到接飞书微信与Grok全搞定.assets/image-01.jpg>)

最近一周，开源多智能体工作台 **Orca**（stablyai/orca，MIT 开源，GitHub 已冲到 **16.3 万 Star**）在开发圈和一人公司圈子里彻底出圈了。

但很多人装完用了一周，依然停在裸机状态：开四五个 Worktree 窗口来回切，切着切着忘了哪个 Agent 刚干完活在等自己验收；Claude 和 Codex 的套餐额度悄无声息烧见底；想把 Grok Bot、飞书、微信和公众号接进同一个工作台，又以为 Orca 原生不支持。

我去翻了一遍官方插件市场索引（stablyai/orca-plugins）和社区插件全量目录（stablyai/orca-community-plugins），结果吓了一跳：截至 **2026 年 12 月 8 日**，Orca 生态里已经攒下了 **43 款官方插件 + 801 款社区插件，合计 844 款**。其中光侧边栏面板（Panels）就有 **520 款**，命令扩展 **343 款**，外部工具集成 **251 款**，还有 **95 款主题**、**15 款语言包**和 **10 款云沙盒配方**。

你在用 Orca 时遇到的几乎所有痛点，社区早就把现成解药做出来放进市场了。

为了帮大家省掉大海捞针的时间，我把这 844 款插件全量过了一遍，结合 GitHub Star、开源活跃度和近期 X 社区的真实反馈，筛出 **24 款真正值得装的硬核插件**，按六大场景拆干净，文末直接给 **3 套按角色抄作业的组合包** 与 **一键安装命令**。

先看一张全景速查图，建议直接收藏防走丢：

![Image](<翻完%20844%20款%20Orca%20插件，我替你挑出%2024%20款必装神器：多%20Agent%20审查看板、额度路由到接飞书微信与Grok全搞定.assets/image-02.jpg>)

## 安装前先看 30 秒：Orca 插件怎么装、有哪些红线

在 Orca 里装插件只需要两种动作，挑顺手的用：

1. **可视化一键安装**：直接打开 Orca 侧边栏的插件市场，或者打开官网目录 [orca.dev/plugins](https://orca.dev/plugins)，搜索插件名或插件 ID 点安装。
2. **命令行或对话安装**：在终端跑一条命令，或者直接在任意 Orca 对话框里让 Agent 替你装完启用。

```text
# 方式一：终端安装（支持 GitHub 仓库路径或官方目录 ID）
orca plugin install ahang008/orca-review-board

# 方式二：在任意 Orca 对话里直接发一句
帮我安装并启用 Orca 插件 duegin.ensemble
```

![Image](<翻完%20844%20款%20Orca%20插件，我替你挑出%2024%20款必装神器：多%20Agent%20审查看板、额度路由到接飞书微信与Grok全搞定.assets/image-03.jpg>)

**动手前守住两条安装红线**：

- **别一次性装二三十个**：侧边栏面板过多会吃掉 Electron 内存，也会把自己看晕。先挑 **3 到 5 个** 解决当下最痛的问题，跑顺一周再加。
- **安装社区插件前看清权限**：优先选择 GitHub 开源、代码可审计的插件；像 Pitwall、Regia 这类只读监控插件默认纯本地运行更安心，涉及外部 IM 桥接或账号 Token 的插件，务必先核对是否走本地系统密钥链存储。

## 第一类：多 Agent 编排与审查看板（专治多窗 ADHD）

开到 3 个以上并行任务时，Orca 原生界面最大的空白是「缺一个把所有待审回复收口到一处的总控视图」。下面 5 款社区高星插件直接把这个缺口焊死。

## 1. Ensemble（duegin.ensemble，GitHub 93★，MIT）

- **仓库**：[github.com/DueGin/orca-ensemble](https://github.com/DueGin/orca-ensemble)（作者 [@0ZODEBOnVtliKTZ](https://x.com/@0ZODEBOnVtliKTZ)）
- **解决什么痛点**：想在一个需求里同时调动 Claude Code、Codex、Gemini、OpenCode 和 Pi 协同干活，又不想自己手动一个个开窗口传话。
- **核心能力**：在 Orca 里拉起一支由 Lead（总控）带队的编码团队，支持「共享任务板协作模式」和「隔离成员派单模式」。你只跟总控聊，它自动拆任务、让不同成员各用各的 CLI 和模型并行开工，并自带实时数据流看板、可视化团队编辑器和执行报告。

![Image](<翻完%20844%20款%20Orca%20插件，我替你挑出%2024%20款必装神器：多%20Agent%20审查看板、额度路由到接飞书微信与Grok全搞定.assets/image-04.jpg>)

## 2. 对话审查看板（ahang008.review-board，GitHub 62★）

- **仓库**：[github.com/ahang008/orca-review-board](https://github.com/ahang008/orca-review-board)（作者 [@Astronaut_1216](https://x.com/@Astronaut_1216)）
- **解决什么痛点**：同时挂着五六个 Agent，谁干完了、谁等我拍板、谁还在等子 Agent 返回，切来切去极易漏审。
- **核心能力**：把所有项目会话清晰分成「进行中 / 待我审查 / 已完成（默认隐藏）」三个状态。它能自动识别编排归属：主控还在等子 Agent 干活时绝不提前打扰，只有真正需要你验收或回复的才推进「待我审查」，支持按工作区筛选、侧栏快捷回复、底栏提醒与一键直跳原对话。

![Image](<翻完%20844%20款%20Orca%20插件，我替你挑出%2024%20款必装神器：多%20Agent%20审查看板、额度路由到接飞书微信与Grok全搞定.assets/image-05.jpg>)

## 3. Regia（cryptosecco.regia，GitHub 34★）

- **仓库**：[github.com/cryptosecco/orca-regia-plugin](https://github.com/cryptosecco/orca-regia-plugin)
- **解决什么痛点**：常驻 Bot 建到五六个以后，很难肉眼看清「哪个 Bot 把活交给了哪个 Worker、整条流水线现在堵在哪一步」。
- **核心能力**：给 Orca Bots 装上一间只读总控室，一张视图看穿待拍板项、排队队列、谁正在干什么，以及任务从 Bot 流转到 Pull Request 的完整链路，默认只读且远程服务器按需开启。

## 4. Council（vukancekic.council，GitHub 17★）

- **仓库**：[github.com/VukanCekic/orca-council](https://github.com/VukanCekic/orca-council)
- **解决什么痛点**：遇到架构选型、疑难 Bug 或重大决策，只问一家模型心里没底，自己复制粘贴问三家又太费手。
- **核心能力**：在 Orca 标签页里开一场「多模型盲审议会」。提一个问题，Claude、Codex（GPT）和 Antigravity（Gemini）互不干扰地独立盲答，最后由一位盲审主席逐项拆解优劣给出裁决，全程实时围观。

## 5. Agent Inbox（felix-lj-ct.agent-inbox，GitHub 18★）

- **仓库**：[github.com/felix-lj-ct/orca-agent-inbox](https://github.com/felix-lj-ct/orca-agent-inbox)
- **解决什么痛点**：除了原生聊天，很多开发者还会跑自定义脚本和长周期流水线，需要一个极简收件箱专门收口「卡住等我处理」的事项。
- **核心能力**：你的 Agent 或自动化脚本只要在需要人工介入的节点调一行 CLI，就会把工作区停靠原因和消息推进右侧边栏收件箱，处理完一条清一条。

## 第二类：额度监控、省钱路由与多机运维（防后台偷烧额度）

多 Agent 跑爽了之后，所有人都会遇到同一个现实问题：套餐额度掉得太快，甚至多开几台主机后根本不知道哪台机器快爆内存、哪家订阅还剩多少油。这 5 款插件专门替你管算力和账单。

## 6. Fleet Monitor（mswdev.fleet-monitor，GitHub 67★）

- **仓库**：[github.com/mswdev/orca-fleet-monitor](https://github.com/mswdev/orca-fleet-monitor)
- **核心能力**：直接在 Orca 侧边栏盯住本机和每一台已配对远程 Orca 服务器（比如家里的 Mac mini 或云 Linux 主机）的实时 CPU 负载、单核占用、内存、Swap 与内存压力。直接复用了 Orca 自己的远程配对通道，连 SSH 都不用另配，在 X 上被不少多机玩家点名安利。

## 7. Pitwall（sonthh.pitwall，GitHub 15★）

- **仓库**：[github.com/sonthh/orca-pitwall](https://github.com/sonthh/orca-pitwall)
- **核心能力**：把 F1 车队维修墙搬进 Orca 右侧边栏。一眼看清每个编码 Agent 的 Needs-you 提醒、上下文窗口占用率、花费估算、拉起了几个子 Agent，以及每一次工具调用明细。纯本地只读、零外部联网。

## 8. Fuel Gauge（adamski93.fuel-gauge，GitHub 8★）

- **仓库**：[github.com/adamski93/fuel-gauge-for-orca](https://github.com/adamski93/fuel-gauge-for-orca)
- **核心能力**：盯住 Orca 支持的 45 家模型提供商额度（Claude、Codex、Gemini、Antigravity、Cursor、Kimi、Amp 等），当主力账号接近 5 小时限额时，自动把新任务路由到同梯队里仍有余量的提供商，彻底告别干到一半卡死撞墙。

## 9. Claude Accounts（baroned1707.claude-accounts，GitHub 14★）

- **仓库**：[github.com/baroned1707/orca-claude-accounts](https://github.com/baroned1707/orca-claude-accounts)
- **核心能力**：手里囤了多个 Claude Code 订阅号的重度用户神器。支持基于 1 年期 claude setup-token 安全存入系统密钥链，在侧边栏直观查看每个账号的令牌状态与独立用量并一键切换，同时兼容桌面端、手机端和网页客户端。

## 10. LLM Router（addisflava.llm-router，GitHub 14★）+ Bot Metrics（ngoclinh93qt.bot-metrics，GitHub 6★）

- **仓库**：[github.com/addisflava/orca-llm-router](https://github.com/addisflava/orca-llm-router) · [github.com/ngoclinh93qt/orca-bot-metrics](https://github.com/ngoclinh93qt/orca-bot-metrics)
- **核心能力**：**LLM Router** 在本地起一层统一网关，支持跨协议转换、多密钥加权轮询、优先级分层与自动故障回退，把你手里散落的订阅和 API 余额收进统一入口；**Bot Metrics** 则按单次调用颗粒度拆清每个 Bot 到底把 Token 花在了哪里，并配有一张实时流水线画布，抓出「空跑烧钱的定时巡检」一抓一个准。

## 第三类：中文生态与外部 Bot 桥接（国内玩家高频刚需）

翻社区目录时最惊喜的发现，是中文开发者已经把国内最刚需的几个入口全接进 Orca 了，连公众号草稿箱都没放过。

## 11. Grok Bot for Orca（WoYun520/grok-bot-orca-plugin，GitHub 14★）

- **仓库**：[github.com/WoYun520/grok-bot-orca-plugin](https://github.com/WoYun520/grok-bot-orca-plugin)（作者 [@Leviwoyun](https://x.com/@Leviwoyun)，12 月 7 日刚开源）
- **解决什么痛点**：很多人用 Grok Bot 扒 X 实时动态和全网调研，用 Orca 里的 Claude/Codex 落地干活，以前总要在两个软件之间来回复制上下文。
- **核心能力**：把 Grok Bot 直接搬进 Orca 右侧边栏（Cmd+Shift+G 呼出，支持展开成全屏双栏）。浏览器授权一次即可全端同步聊天记录；一键把 Orca 当前项目或别的 Bot 刚说的话喂给 Grok，再一键把 Grok 出的方案派发给 Orca 里的 Agent 直接执行，还内置 MCP 服务让其他 AI 在干活途中自己去请教 Grok Bot。

![Image](<翻完%20844%20款%20Orca%20插件，我替你挑出%2024%20款必装神器：多%20Agent%20审查看板、额度路由到接飞书微信与Grok全搞定.assets/image-06.jpg>)

## 12. Lark Bot Bridge（aliuda.lark-bot-bridge，GitHub 9★）

- **仓库**：[github.com/aliuda/orca-lark-bot](https://github.com/aliuda/orca-lark-bot)
- **核心能力**：把飞书（Lark）自建机器人通过持久化 WebSocket 长连接直接桥接到本机 Orca Bot，不需要公网域名或内网穿透。人在外面打开飞书发一句话，家里的电脑直接开干并把结果回传飞书。社区目录里还有另一款支持扫码一键创建的同类选择 evanbiz08.feishu-agent-bridge，按需挑一个即可。

## 13. WeChat ClawBot（lukechu88.weixin-clawbot / loqiu.wechat-binding）

- **插件 ID**：lukechu88.weixin-clawbot（支持扫码登录与多 Bot 路由，走腾讯 iLink 协议） · loqiu.wechat-binding（极简微信一对一绑定）
- **核心能力**：习惯在微信里随手交代杂活的用户，直接把个人微信对话接到本地 Orca Bot，出门不用额外切 App 也能指挥电脑上的 AI 团队。注意只绑定本人可控账号，切勿放开给陌生人群聊以免暴露本机权限。

## 14. FaFa 公众号排版助手（elonzh.fafa）

- **插件 ID**：elonzh.fafa
- **核心能力**：本地优先的微信公众号 Markdown 发布工具箱，直接在 Orca 里完成文章预览、格式检查、导出并一键推送到公众号草稿箱。写完技术长文不用再折腾外链排版工具来回粘贴。

## 15. 简体中文补全语言包（jiaonang.zh-cn）

- **插件 ID**：jiaonang.zh-cn
- **核心能力**：Orca 自带中文界面偶尔还会漏出英文词条（比如看板列名和部分新设置项），这个社区语言包专门补齐缺失译文，并统一了 Agent、Tab、Worktree 等高频术语的中文译法。

## 第四类：设计、白板、文档与前端直改（告别切工具）16. Open Artifact（jimliu.open-artifact，宝玉 @dotey 开源，GitHub 1,151★）

- **仓库**：[github.com/openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)
- **核心能力**：把 Orca 终端里任何 Agent 生成的幻灯片、UI 设计稿、设计系统、白板、表格、仪表盘和文档全部以本地纯文件实时渲染在 Orca 内置浏览器里。最爽的是**你可以直接在设计稿或页面上留批注，批注会自动回传给生成它的那位 Agent 继续改**，彻底打通设计与文档闭环。

## 17. Feega（andreabuttarelli.feega-orca，GitHub 136★）

- **仓库**：[github.com/andreabuttarelli/feega](https://github.com/andreabuttarelli/feega)
- **核心能力**：Orca 原生 Design Mode 已经很强，Feega 更进一步：直接在你运行中的网页上点选任意元素，像用 Figma 一样可视化拖拽调整样式和排版，改完 Feega 直接把变更写回你的本地源码，开源免费。

## 18. 官方 5 大原生编辑器插件（stablyai 官方出品）

官方市场（stablyai/orca-plugins）自带的 5 款编辑器插件被很多人忽略了，全是一键装完立刻省掉切软件的神器：

- **stablyai.orca-excalidraw**：直接在 Orca 标签页里画和改 .excalidraw 手绘架构图，支持 .excalidraw.svg 与 .excalidraw.png。
- **stablyai.orca-spreadsheet**：原生打开编辑 Excel 与 OpenDocument 表格，支持单元格公式与撤销重做。
- **stablyai.orca-docx**：在工作区内直接阅读 Word（.docx）文档、查找内容、查看修订记录与批注。
- **stablyai.orca-image-markup**：直接在 Orca 里给图片做标注圈画，标完直接拖进 Agent 对话框。
- **stablyai.orca-sqlite-browser**：免外部客户端直接查看本地 SQLite 数据库表结构与数据。

## 第五类：硬核工程提效、数据库与安全沙盒19. DB Studio（oscarbotteri.db-studio，GitHub 14★）

- **仓库**：[github.com/oscarbotteri/orca-db-studio](https://github.com/oscarbotteri/orca-db-studio)
- **核心能力**：在 Orca 编辑器标签页里直接浏览和查询 PostgreSQL、MySQL/MariaDB 与 SQLite。最贴心的一点是它会自动读取每个独立 Worktree 里的 .env，自动识别对应分支的数据库连接，再也不用切去 DataGrip 或 Navicat 手动配连接串。

## 20. Enhance Prompt（cattfan.enhance-prompt，GitHub 11★）

- **仓库**：[github.com/cattfan/orca-enhance-prompt](https://github.com/cattfan/orca-enhance-prompt)
- **核心能力**：脑子里只有一个粗糙想法懒得写几百字规范需求？它会自动抓取当前项目的 5 级上下文（项目规则、技术栈、Git 状态、相关代码），调用你已有的 Claude Code / Codex / Gemini 订阅把一句大白话扩写成结构化工程提示词，一键直发给执行终端。

## 21. n8n in Orca（faisalmuhammad.n8n，GitHub 14★）

- **仓库**：[github.com/faisalmuhammad/orca-n8n](https://github.com/faisalmuhammad/orca-n8n)
- **核心能力**：把本机或云端 n8n 实例挂进 Orca 紧凑侧边栏，一边让 Coding Agent 改自动化脚本，一边实时看 n8n 工作流运行状态和最近执行日志，不用切浏览器标签页。

## 22. Docker Sandboxes 配方（mattjohnson/orca-sbx-recipes，GitHub 13★）

- **仓库**：[github.com/mattjohnson/orca-sbx-recipes](https://github.com/mattjohnson/orca-sbx-recipes)
- **核心能力**：之前反复强调过，Git Worktree 只隔离代码目录，并不隔离宿主机文件系统。跑来路不明的开源代码或打算放开全自动权限时，装上这套 Docker Sandboxes（sbx）配方，给每个项目起一台独立 microVM 沙盒，Agent 彻底关进笼子里干活。官方市场也提供同类虚拟机配方 stablyai.orca-multipass-recipes。

## 第六类：会话秩序整理与等跑解闷彩蛋23. ChatStamp（iosrxwy.chatstamp，GitHub 17★）+ Beads Board（roflochinsky.beads，GitHub 36★）

- **仓库**：[github.com/iosrxwy/ChatStamp](https://github.com/iosrxwy/ChatStamp) · [github.com/Roflochinsky/beads-orca](https://github.com/Roflochinsky/beads-orca)
- **核心能力**：**ChatStamp** 在每次代理对话结束时，自动把乱七八糟的默认标题收整成 日期｜类型｜主题 的清爽格式，过两周用 /resume 翻旧账一眼就能定位；**Beads Board** 则把 Beads 任务看板原生搬进 Orca，支持任务依赖、交接预览与远程 SSH 工作区。

## 24. Office Tycoon（palulabs.office-tycoon，12★）+ Sidequest（faisalmuhammad.sidequest，14★）

- **仓库**：[github.com/faisalmuhammad/orca-sidequest](https://github.com/faisalmuhammad/orca-sidequest)（同类像素房间还有 lilykos.the-lobby）
- **核心能力**：等 Claude 和 Codex 跑 15 分钟大重构时干盯着终端太无聊？**Office Tycoon** 和 **The Lobby** 把你本机所有并行 Agent 变成像素办公室里的打工人小人，谁在埋头敲代码、谁举手等你审批一目了然；**Sidequest** 直接在侧边栏塞了几款自动存档的迷你小游戏，摸两分钟鱼回来正好验收代码。

*(顺带提一句外观党：官方 43 款插件里自带* ***16 款精品主题****，涵盖 Tokyo Night、Catppuccin、Dracula、Gruvbox、Nord、Rose Pine、One Dark Pro、GitHub Light 与 OLED 纯黑主题；社区里还有 wahaha1024.inkstone-theme 六套中国传统色主题，直接按口味挑一套就行。)*

## 别把 844 个全装上：3 套按角色直接抄的黄金插件组合

面对几十款好插件，最忌讳一口气全塞进侧边栏。按你平时的真实工作场景，对号入座直接抄下面三套里的任意一套就行：

![Image](<翻完%20844%20款%20Orca%20插件，我替你挑出%2024%20款必装神器：多%20Agent%20审查看板、额度路由到接飞书微信与Grok全搞定.assets/image-07.jpg>)

想省掉逐个搜索点击的麻烦，直接把下面对应的**一键装机指令**粘进任意一个 Orca 对话框，让 Agent 逐个帮你核对安装（记得保持「请求批准」模式，装一个确认一个）：

## 组合 A：全栈 / 独立开发者一键装机指令

```text
请帮我在当前 Orca 中检查并依次安装以下插件，每安装一个前先列出它的权限说明等我确认：
1. duegin.ensemble（多模型协作战队）
2. ahang008.review-board（多 Agent 对话审查看板）
3. andreabuttarelli.feega-orca（前端可视化回写源码）
4. oscarbotteri.db-studio（Worktree 数据库客户端）
5. sonthh.pitwall（Agent 上下文与成本实时监控）
```

## 组合 B：一人公司 / 内容与产品创作者一键装机指令

```text
请帮我在当前 Orca 中检查并依次安装以下插件，每安装一个前先列出它的权限说明等我确认：
1. jimliu.open-artifact（实时设计稿、幻灯片与文档批注回传）
2. WoYun520/grok-bot-orca-plugin（Grok Bot 侧边栏与一键派活）
3. aliuda.lark-bot-bridge（飞书机器人长连接桥接，如我更常用微信则换成 lukechu88.weixin-clawbot）
4. elonzh.fafa（公众号 Markdown 预览与草稿推送）
5. jiaonang.zh-cn（简体中文补全包）
```

## 组合 C：多账号 / 多主机极客一键装机指令

```text
请帮我在当前 Orca 中检查并依次安装以下插件，每安装一个前先列出它的权限说明等我确认：
1. adamski93.fuel-gauge（多提供商额度监测与自动路由）
2. baroned1707.claude-accounts（多 Claude 账号热切与用量监控）
3. mswdev.fleet-monitor（本机与远程主机 CPU 内存实时监控）
4. cryptosecco.regia（Orca Bots 只读总控室）
5. iosrxwy.chatstamp（会话结束自动规整标题）
```

## 写在最后

回头看 Orca 过去几个月的演变，真正拉开它和同类工具差距的，早已超出「多开几个终端标签」本身。

当底座把 Git Worktree 隔离、跨模型 CLI 接入、常驻 Bot 与手机远程全部跑通，再放开插件市场，**800 多位开发者几乎是在用脚投票，把每个人工作流里最痛的那一块拼图补齐了**。

建议先把这篇存进收藏夹，今天挑 3 款最戳你痛点的插件装上跑两天。如果你还挖到了这 844 款里哪颗被埋没的宝藏插件，或者自己也给 Orca 写了开源插件，直接甩在评论区，大家一起把这份清单补得更全。

## 历史文章

1、[2027 年最赚钱的 AI 创业方向：一个人活成一支创意团队](https://x.com/laoxiongAI/status/2129830511254311382)

2、[我压箱底的全部 Agent 工程实战技巧（2026 年 12 月版）：每隔 30 天砸掉旧工作流](https://x.com/laoxiongAI/status/2129454546305040557)

3、[AI 正在把「资本」和「劳动」变成同一样东西](https://x.com/laoxiongAI/status/2129370255382417679)

4、[如果 AGI 早已降临，而且它由亿万个 AI「孩子」组成？](https://x.com/laoxiongAI/status/2129116020128600439)

5、[别再给 AI Agent 当保姆了：一文吃透五层技术栈（提示词、上下文、底座、循环、工作流图）](https://x.com/laoxiongAI/status/2129042797848330273)

6、[把 AI Agent 用到「危险级精通」的 7 步实战手册（Claude、Grok Bot、Gemini 全适用）](https://x.com/laoxiongAI/status/2128839439262916825)

7、[用 Claude Code 高效交付的实战指南：从提 PR 到自动审查与安全合并](https://x.com/laoxiongAI/status/2128656906403414357)

8、[当你明白变富是个技能问题，你的人生就会彻底改变](https://x.com/laoxiongAI/status/2128487712390861047)