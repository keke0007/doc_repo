---
author: "Versun"
handle: "@VersunPan"
source: "https://x.com/VersunPan/status/2129404508166119450"
date: 2026-12-06T02:36:11.000Z
type: article
likes: 24
reposts: 2
replies: 3
bookmarks: 41
views: 2824
---
# 提升 Code Review 质量的技巧

*By Versun (@VersunPan)*

前几天阅读并学习了 Anthropic 发布的一篇长文：[《How the Claude Code team does code review》](https://claude.dev/blog/solving-code-review-at-anthropic/)，介绍 Anthropic 内部如何审查大量由 Claude 生成的代码

## TLDR:

以下技巧是根据文章内容和我的日常经验总结出来的

1. 建立 review baseline，之后只进行增量审查大型的 diff 第一次可以做 deep review  
一轮 review 完成后，把没问题的部分变成 checkpoint，可以是 commit 或者 branch  
后续 review 只看 checkpoint 之后的新 diff  
禁止下一轮重新通读整个未提交的 diff
2. reviewer 和 fixer 分开
3. 限制审查次数：最多2，3轮，之后的争议交给人来判断
4. 按风险分级，按不同分级进行不同的 review 流程
5. 把 review 结果沉淀成 artifact，建议每轮 review 都写一个轻量文件，例如 <date>-<topic>-round1.md 内容只要四部分：baseline/commit/diff 范围  
findings  
accepted/rejected 及原因  
验证命令和结果 这样即使 agent 被关闭、模型切换、会话中断，结论也不会丢。下一轮 reviewer 还能避免重复报告同一问题
6. 把事故和误报变成小型 eval，每个项目维护很小的 review eval 集，以后换模型或者换工具可以进行回归测试
7. 人类只保留在高判断价值位置
8. AI 和人类一样都会犯错，都会写出有 bug 的代码，不要追求完美，不要追求 review 能解决所有 bug

还有其他适合团队的方法，对于个人可能有点过度工程，简单列出来，有需要的可以继续阅读或者查看原文：

- merge queue；
- feature flag + staged rollout 体系；
- 自动 merge；
- human approval metrics dashboard；
- 多 agent 投票系统

## 前景提要：

- Claude 大约写了 Claude Code **90% 的代码**
- Anthropic monorepo 的合并量从 5 月约 **2500 次/天** 增长到 9 月 **30000+ 次/天**
- 他们的目标是**大多数 PR 最多一个人参与，同时回滚率和事故率不上升**

## 核心理念：重新定义代码审查

1. **关注点转移：** 传统审查纠结于“人类是否逐行读过代码”，而现在关注的是“这次变更可能出什么问题，以及 bot 和人分别需要进行哪一个层面的检查
2. **审查前移与持续化：** 审查不再是合并前的最后一道关卡，而是像“拼写检查”一样贯穿开发全流程，大多数代码在交给人类检查之前，已经由 Claude 审查并修复过至少一轮
3. **保护稀缺资源（人类注意力）：** 人的时间成本包括“审查代码的时间”和“修复线上故障的时间”，团队的目标是让大多数 PR 最多只需 1 名人类参与（可以是发起该变更的作者本人） 即可合并，同时保持回滚率和事故率不上升

## 审查流程

1. **PR 创建前的本地验证（Shift-Left）**

- **执行验证**：要求 Claude 运行测试、构建或对比 UI 截图，并提供实际输出证明，而非口头宣称“已完成”（创始人 Boris Cherny 认为这能使最终质量提升 2-3 倍）
- **独立上下文复查**：用一个新的子智能体（Subagent）在干净的上下文中检查 Diff，并运行内部技能（查 Bug、精简代码、端到端测试）
- **沉淀规则**：如果 AI 审查员反复指出同类问题，团队会将其固化到 Lint 规则、技能或项目说明文件（如 CLAUDE.md 全局规范和 REVIEW.md 模块负责人指南）中

**2.  每个 PR 的多智能体 AI 审查**

- **并行挖掘与投票过滤**：多个 Agent 并行扫描 Bug，随后由另一组 Agent 对发现的问题进行“投票”，只有达成共识的真实问题才会发布，过滤掉纯粹的代码风格或吹毛求疵（Nit）的评论。
- **严重程度分级**：评论按 Important（重要）、Nit（细节）和 Pre-existing（历史遗留问题，避免误伤作者）分类。所有问题必须修复或给出理由关闭，甚至常由 Agent 在夜间自动修复。

**3. 阻断式的安全审查（Security Review）**

- 独立的自动化安全扫描，只要 AI 缺陷审查或安全审查中存在未解决的隐患，PR 就无法合并

**4. 传统自动化检查（CI）**

- 涵盖 Lint、类型检查、跨平台测试及打包构建，PR 模板要求说明测试方式和回滚方案（可由 Claude 填写，但由人类发起者签字负责）

**5. 基于风险的人类审批分级** AI 永远不能代替人类占审批名额 通过分类器评估风险等级来决定所需的人类审批人数：

风险等级典型变更场景所需人类审批数低风险文档修改、文案调整、仅限内部的功能、受 Feature Flag 保护的增量功能0 人（自动化与安全检查通过即可）中风险常规产品功能变更，以及缓存、自动更新器、系统提示词等敏感区域1 人高风险核心高危代码，以及少数强制要求双人把关的特定路径/CI 配置文件2 人

**6. 合并队列（Merge Queue）与渐进式发布**

- 合并队列会将变更合入最新的 main 分支后重新跑一遍完整检查
- 新功能默认隐藏在 **Feature Flag** 后，先对 Anthropic 内部员工全量开放（高强度内部使用能提前暴露回归问题），随后依次推送到公测版（Latest）和稳定版（Stable）。

**7. 快速检测与极速回滚** 承认总有漏网之鱼，因此重金投入恢复能力：无需重新部署即可瞬间关闭 Feature Flag，配合每周值班（On-call）轮换与回滚监控面板，出问题时第一时间止损，并在复盘时调查哪一层出现了问题

## 原则

- **权责统一（"You land it, you own it"）**：尽管代码是 AI 写的，但发起指令的工程师对代码负全责
- **人类的核心价值**：人类不再充当“人肉编译器”或语法检查员，而是把精力集中在**架构设计、风险界定、编写 CLAUDE.md/REVIEW.md 规则来训练审查系统**，以及应对 AI 尚无法处理的复杂业务逻辑与未知挑战上

本文首发于博客 [versun.me/blog/tips-to-improve-code-review-quality](https://versun.me/blog/tips-to-improve-code-review-quality)