---
author: "苏茶"
handle: "@Suercha007"
source: "https://x.com/Suercha007/status/2135029304128114941"
date: 2026-12-21T15:07:07.000Z
type: tweet
likes: 151
reposts: 30
replies: 10
bookmarks: 205
views: 10880
---
# 苏茶 (@Suercha007)

🔥 Agent 开源沙箱大盘点：从 AIO 到 OpenSandbox，不要再重复造轮子了。  
  
现在给 AI Agent 做沙箱，开源生态已经很完整了。按场景整理了一版👇  
  
🧰 一站式 / 通用沙箱平台  
  
1. AIO Sandbox｜单个 Docker 容器集成 Browser、Shell、File、VSCode、Jupyter 和 MCP，开箱即用  
[github.com/agent-infra/sa…](https://github.com/agent-infra/sandbox)  
  
2. OpenSandbox｜自托管 AI Agent 沙箱运行时，支持代码、命令、文件、浏览器/桌面，Docker 起步，可部署到 Kubernetes  
[github.com/opensandbox-gr…](https://github.com/opensandbox-group/OpenSandbox)  
  
3. E2B｜AI 代码执行云沙箱代表，SDK 体验成熟，底层 Firecracker runtime 开源，支持模板、快照、暂停恢复和自托管  
[github.com/e2b-dev/E2B](https://github.com/e2b-dev/E2B)  
[github.com/e2b-dev/runtime](https://github.com/e2b-dev/runtime)  
  
4. CubeSandbox｜腾讯云开源，RustVMM + KVM microVM，兼容 E2B SDK，主打高密度、快照克隆和快速启动  
[github.com/TencentCloud/C…](https://github.com/TencentCloud/CubeSandbox)  
  
5. Microsandbox｜local-first microVM 运行时，跨 Linux/macOS/Windows，兼容 OCI，支持 fork、snapshot，可嵌入应用  
[github.com/superradcompan…](https://github.com/superradcompany/microsandbox)  
  
6. Kubernetes Agent Sandbox｜Kubernetes SIG 官方项目，提供 Sandbox CRD/Controller，管理隔离、有状态的 Agent 工作负载，底层可接 gVisor/Kata  
[github.com/kubernetes-sig…](https://github.com/kubernetes-sigs/agent-sandbox)  
  
7. Cloudflare Sandbox SDK｜在 Workers / Durable Objects 中运行边缘 Linux 沙箱，适合 Cloudflare 生态，平台绑定较强  
[github.com/cloudflare/san…](https://github.com/cloudflare/sandbox-sdk)  
  
8. SWE-ReX｜面向 Coding Agent 的远程 shell 执行框架，统一本地、Docker、AWS、Modal 等环境，适合大规模并行  
[github.com/SWE-agent/SWE-…](https://github.com/SWE-agent/SWE-ReX)  
  
🌱 值得关注的新项目  
  
1. Sandstorm｜Rust 多节点沙箱调度器，支持 gVisor 和 Firecracker，空闲暂停/快照，单机承载大量 Agent 沙箱  
[github.com/deeplethe/sand…](https://github.com/deeplethe/sandstorm)  
  
2. Zeroboot｜基于 Firecracker 快照和 Copy-on-Write fork 的 microVM 沙箱，主打亚毫秒级启动（项目自报数据）  
[github.com/zerobootdev/ze…](https://github.com/zerobootdev/zeroboot)  
  
3. BoxLite｜可嵌入、无需常驻 daemon 的本地 microVM 沙箱  
[github.com/boxlite-ai/box…](https://github.com/boxlite-ai/boxlite)  
  
4. Dormice｜自托管、E2B 兼容的持久化 Agent 沙箱，空闲可冻结归档；目前仍处早期阶段  
[github.com/BitMiracle-AI/…](https://github.com/BitMiracle-AI/Dormice)  
  
🔐 本地 Agent 安全与权限隔离  
  
1. Anthropic sandbox-runtime｜在操作系统层限制任意进程的文件和网络访问，不需要容器  
[github.com/anthropics/san…](https://github.com/anthropics/sandbox-runtime)  
  
2. nono｜完整的 Agent Runtime Security 工具，支持工具隔离、凭证注入、网络策略、技能签名、审计和回滚  
[github.com/nolabs-ai/nono](https://github.com/nolabs-ai/nono)  
  
3. Agent Safehouse｜macOS 上的 deny-first 权限配置，基于 sandbox-exec 收紧 Coding Agent 权限，属于加固层而非绝对安全边界  
[github.com/eugene1g/agent…](https://github.com/eugene1g/agent-safehouse)  
  
4. Microsoft Agent Governance Toolkit｜偏 Agent 治理，覆盖策略执行、零信任身份、执行沙箱和可靠性工程  
[github.com/microsoft/agen…](https://github.com/microsoft/agent-governance-toolkit)  
  
🌐 浏览器沙箱  
  
1. Steel Browser｜面向 Agent 和 AI 应用的开源浏览器沙箱/API，专注 Web 自动化  
[github.com/steel-dev/stee…](https://github.com/steel-dev/steel-browser)  
  
📌 一句话选型  
  
1. 想开箱即用 → AIO  
2. 想自建云沙箱 / 多租户 / K8s → OpenSandbox、E2B、Kubernetes Agent Sandbox  
3. 追求高密度和硬件隔离 → CubeSandbox、Microsandbox、Sandstorm、Zeroboot  
4. 本地 Coding Agent 防越权 → Anthropic sandbox-runtime、nono、Agent Safehouse  
5. 浏览器自动化 → Steel Browser  
6. 底层引擎 → Firecracker、gVisor、Kata、Wasmtime  
  
#AIAgent #开源项目 #Sandbox #GitHub

> ![Link card preview](<苏茶%20(@Suercha007).assets/image-01.jpg>)
> 
> 🔗 [**GitHub - agent-infra/sandbox: All-in-One Sandbox for AI Agents that combines Browser, Shell, File,...**](https://t.co/58pzyXCLrb)
> 
> _From github.com_