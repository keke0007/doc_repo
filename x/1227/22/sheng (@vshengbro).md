---
author: "sheng"
handle: "@vshengbro"
source: "https://x.com/vshengbro/status/2136493826386829688"
date: 2026-12-20T04:59:15.000Z
type: thread
likes: 42
reposts: 12
replies: 6
bookmarks: 63
views: 3176
---
# sheng (@vshengbro)

分享一下我使用agent一个月产出270万行代码的迭代方式  
1、AI写代码的速度很快，主要耗时花费在e2e验证，门禁校验，CI环节。所以我开发了AI友好的跨端框架[github.com/euv-dev/euv](https://github.com/euv-dev/euv)，内置AI可重放，运行时信息查询等多个特性，能够大幅度提升AI验证的效率  
  
2、CI环节耗时涉及lint，单测，单测覆盖率，压测等多个门禁，加上构建不同平台的安装包等产物耗时经常超过半小时，不可能让Agent一直在等待CI而不干活，所以我设置goal让AI自己去不断迭代需求，然后创建PR，CI执行的时候Agent后台监听状态同时继续下一轮迭代，如果过程中CI失败了，AI需要查看CI失败原因并在最近一轮带上修复  
  
3、关闭rust增量编译，节省磁盘，因为多项目并行每次改动编译导致磁盘增长很快需要上一些手段去降低磁盘占用，dev模式关闭各种优化减少编译时间（可参考[github.com/euv-dev/euv/bl…](https://github.com/euv-dev/euv/blob/master/Cargo.toml)）  
  
4、减少任务之间的耦合尽可能提高可并行的机会，减少agent依赖人介入的机会，描述清楚诉求以及停止条件，遇到问题让AI自己根据最佳实践解决  
  
5、高质量的代码是AI高质量迭代交付的基石，禁止新增功能类似的api，保持api的精简唯一，代码文件目录规范需要遵守[github.com/vshengbro/.age…](https://github.com/vshengbro/.agents/tree/master/skills/rust-standards)，如果破坏性变更api依然需要遵守前面规则，直接破坏性修改api而不是新增兼容逻辑（因为我的项目都在初期还没发正式版所以这么做没什么问题）

> **sheng (@vshengbro)**
> 
> 一个月270w行代码，这放以前手写代码得两年猛猛写才能写这么多
> 
> ![Image](<sheng%20(@vshengbro).assets/image-01.jpg>)
> ![Image](<sheng%20(@vshengbro).assets/image-02.jpg>)
> ![Image](<sheng%20(@vshengbro).assets/image-03.jpg>)
> ![Image](<sheng%20(@vshengbro).assets/image-04.jpg>)

---

AI就差基础设施这临门一脚了，模型能力提升已经按下加速键，基础设施跟不上反而会成为瓶颈，这个速度会很快