---
author: "陈成"
handle: "@chenchengpro"
source: "https://x.com/chenchengpro/status/2133861684267925525"
date: 2026-12-18T08:46:22.000Z
type: tweet
likes: 45
reposts: 7
replies: 8
bookmarks: 54
views: 5024
---
# 陈成 (@chenchengpro)

从 Claude Code 里 1:1 提了个 review skill：/review-like-cc 。  
  
原因是我不是所有 review 都在 claude code 里做，但它的 review skill 应该是目标市面上找 bug 最完整的。可能会在 qoder 或 codex 或 agy 里做，也可能会并行开多个多交叉 review 。  
  
群里问了下，发现好多同学对 claude code 的 /review 并不熟悉，简单展开下。  
  
1/ 有提供多个 level 供选择。low、high、xhigh 和 max，high 找 4 个维度，xhigh 找 6 个，只有 max 会走 subagent 同时 fanout 6 个去找问题并做验证。个人感觉日常 high 就够，改动大或风险高的用 xhigh，关键改动才上 max。  
  
2/ 输出会给 🔴 Important 🟣 Pre-existing 🟡 Nit 这 3 类的 finding，Nit 我一般会跳过。  
  
3/ 完整参数是 /review-like-cc [low|medium|high|xhigh|max] [--fix] [--comment] [<pr#>|<pr-url>|<branch>|<path>]，level 在最前面，加参数 --comment --fix 可以直接评论或 fix，target 可以指定 pr 分支或本地路径。  
  
4/ REVIEW.md 是 claude code 最近版本支持的能力，可以在项目根目录或子目录写上团队自己的 review 规则，比如「改了 API 必须同步更新文档」，「降级或跳过某些路径或某类问题」。  
  
[github.com/sorrycc/skills](https://github.com/sorrycc/skills)

> **陈成 (@chenchengpro)**
> 
> New skill: /review-like-cc  
>   
> Claude Code's /code-review, ported to a skill. It uses the same review prompts at every level, from low through max, and reads your repo's REVIEW.md from the default branch, so it reviews to your rules.  
>   
> Pass --fix to apply the findings, or --comment