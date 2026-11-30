---
author: "meng shao"
handle: "@shao__meng"
source: "https://x.com/shao__meng/status/2127252019870367805"
date: 2026-11-30T04:02:58.000Z
type: tweet
likes: 11
replies: 12
bookmarks: 11
views: 1198
---
# meng shao (@shao__meng)

Anthropic 开源 sentry-autofix：Sentry 新问题由 Agent 复现并修复，仓库、基线和 Fixes 链接由宿主写入 PR，打开后立即收回推送权限  
  
Sentry 里新出现一个错误，Anthropic 开源项目 claude-quickstarts 里的 sentry-autofix 就会为它开一次 Managed Agents 会话。Agent 通过 Sentry MCP 服务读取堆栈，并在可用时参考 Seer 的根因分析，在挂载的仓库里用失败测试复现，再做最小修复、推上分支。打开 PR 的是宿主：仓库、基线，以及把请求和问题连起来的 Fixes SHOP-1A 这一行，都来自配置和这次投递，不由会话选择。人审查并合并后，Sentry 会在包含这次合并提交的下一次发布里，把问题标为已解决。  
  
宿主不另做数据库：会话元数据记下对应哪个问题，事件日志记下修到哪一步。Webhook 重试不会再开一次修复；宿主重启后，下一次投递或 npm run fix 也能从原会话接上。  
[github.com/anthropics/cla…](https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/sentry-autofix)  
  
# 问题如何进入一次会话  
  
Sentry 内部集成把签名后的 issue 事件打到 /webhooks/sentry。宿主按原始字节校验 HMAC 签名，只接受新建的 issue，并可按项目过滤，随即返回 202。同一问题用短 ID 去重，已经在跑或已经结束的会话不会再开。  
  
AUTOFIX_MAX_ACTIVE 默认最多同时跑 3 个修复，超出的问题会被记录并跳过，Sentry 也不会再投递。AUTOFIX_MAX_USD 默认 10 美元（按标价计），触顶后会话暂停。也可直接运行 npm run fix -- SHOP-1A，与 webhook 走同一条路径。  
  
# Agent 怎样修复  
  
Agent 按提示里的七步自己做完，没有人确认每条命令：  
  
1. 读取问题。 用 get_sentry_resource 拿到异常类型、堆栈、最近事件，以及受影响的事件数和用户数。  
  
2. 向 Seer 询问一次。 把它的根因当作假说，对照已读到的证据。Seer 是付费附加能力，报错或超时不要重试，在 PR 里说明即可，也不让它写代码或改问题状态。  
  
3. 先复现再修。 先跑已有测试看基线，再写一个抛出相同异常的失败测试。  
  
4. 做最小修复。 只改证据要求的部分，优先修正错误假设。  
  
5. 核对结果。 新测试和整套测试都要通过，有检查器也要跑。  
  
6. 推上分支。 拉出 autofix/<短 ID> 并推到 origin，不能推到别的分支或强制推送。提交说明和标题要避开 fix、close、resolve 这类会关闭问题的动词。  
  
7. 调用 open_pull_request 一次。 测试通过且分支已推上后才能调用，打开之后就不能再推。关闭问题的关键字由宿主来写。  
  
复现不了、原因在仓库之外、属于产品决策，或改动会过宽时，应停下来说明，不要勉强开请求。  
  
# PR 是检查点  
  
凌晨由 webhook 拉起的会话无人盯守，shell 因而自动放行，而沙箱会读到任何人都能写入的错误文本。示范用四道边界收住注入指令：  
  
1. 基线必须有生效的规则集。 合并前先走 PR。经典分支保护默认豁免仓库管理员，而所用令牌通常正是管理员的，因此不算数。没有合格规则集，服务启动即退出。  
  
2. 由宿主打开 PR。 自定义工具使用宿主自己的 GitHub 令牌，仓库、基线和 Fixes 这一行来自配置和 webhook。会关闭其他问题的表述会被拆开；提交说明里带这类引用、或改动了 .github/ 的分支会被拒绝，以免工作流在审查前跑起来。一条修复分支最多 20 个提交。请求打开后，宿主立刻替换会话的仓库令牌，收回推送权限；结束时再检查一次，后来的提交若不再合格，或连续三次读不到，就会关掉这条请求。  
  
3. 凭据不进沙箱。 GitHub 令牌由 git 代理注入，Sentry 令牌由 MCP 代理注入，会话里的代码能用、读不到。  
  
4. 出口默认拒绝。 环境只放行 GitHub、软件包仓库和 Sentry 的 MCP 服务，网页搜索和抓取都关掉。Sentry 侧只开放读取和 Seer，智能体不能自己把问题标为已解决或改派。

![Image](<meng%20shao%20(@shao__meng).assets/image-01.jpg>)