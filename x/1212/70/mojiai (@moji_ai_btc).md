---
author: "mojiai"
handle: "@moji_ai_btc"
source: "https://x.com/moji_ai_btc/status/2130156187710845425"
date: 2026-12-08T04:23:06.000Z
type: tweet
likes: 61
reposts: 8
replies: 12
bookmarks: 68
views: 4735
---
# mojiai (@moji_ai_btc)

给私有化部署的企业 Agent 平台做沙箱选型，看了 7 套方案，最后把原本定好的 CubePod 换成了 OpenKruise Agents。  
  
折腾下来最大的感受：没有完美的选型，只求最大公约数。  
  
目标是给每个员工一台长期使用的 AI 电脑：休眠时释放算力，唤醒后东西还在；凭证不进沙箱。平台跑在 K8s 上，要在没有 KVM 的普通云主机上也能运行。  
  
隔离层按机器能力选：有 KVM 用 Kata，没有就用 gVisor。  
编排层看了 7 个方案：  
  
• K8s agent-sandbox：偏底层原语，只管 Pod、持久卷和预热池，执行接口和出口管控都要自己做。  
  
• OpenSandbox（阿里开源）：执行守护进程、出口策略、凭证代理做得好，值得参考。  
  
• E2B 自托管：有快照，但运维重，而且依赖 KVM。  
  
• Microsandbox：只支持单机。  
  
• Daytona：已经闭源。  
  
• CubePod：兼容 E2B，自带整机持久和面板，但没 KVM 时会退化成普通 Docker。  
  
• OpenKruise Agents：兼容 E2B，和阿里云 ACS 是同一套代码，能切 gVisor；开源版休眠时不保留系统层。  
  
为什么从 CubePod 换成 OpenKruise：  
  
一开始选的是 CubePod，看中整机持久和自带面板。往下做才发现：  
  
1. 面板一期用不上；  
2. 系统层持久能自己补，把 overlay 可写层挂到持久卷上，OpenKruise 也能做到；  
  
3. 没 KVM 时 CubePod 会失去内核隔离，放阿里云上就得买裸金属，这个补不了。  
  
4. 阿里云 ACS，因为第一期目标客户的服务器在阿里云，可以很方便直接用 ACS（休眠只收存储费），私有化用开源版，两边是同一套 API。  
  
但是设计上我们上层统一用 E2B，下层每个后端写一个适配器。E2B 只管生命周期和执行，休眠、持久卷、出口策略各家都不一样。这样留好扩展性，CubePod 留着当有 KVM 时的备选。  
  
整体的执行，还在踩坑中....., 不排除还会有变化，踩完坑，到时候再专门写个复盘文章