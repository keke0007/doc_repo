---
author: "A Agent by CAT"
handle: "@jasonbuildai"
source: "https://x.com/jasonbuildai/status/2129408591459426755"
date: 2026-12-06T02:52:25.000Z
type: article
likes: 8
replies: 3
bookmarks: 5
views: 334
---
# 一文讲清楚 Agent、Harness、Runtime 三者关系

*By A Agent by CAT (@jasonbuildai)*

![Banner](<一文讲清楚%20Agent、Harness、Runtime%20三者关系.assets/image-01.jpg>)

# 1.Agent，harness，runtime三者分别的概念：

![Image](<一文讲清楚%20Agent、Harness、Runtime%20三者关系.assets/image-02.jpg>)

客观的说，这几个名词目前并没有官方的概念，但是工程界在近半年已经逐步达成了共识，我翻阅了langchain，OpenAI，Google，Microsoft的相关文档，对相关内容的解释是高度一致的。

Agent （围绕目标，根据环境和反馈持续决策、行动的工作系统）是由 LLM 和 Harness 共同构成的智能体系统：LLM 负责理解、推理和决策，Harness 负责组织 Agent Loop（观察、决策、校验、行动、获取反馈，再判断继续或停止）、工具调用、上下文管理和行为约束。也就是说Agent=LLM+harness.

Runtime 则为 Agent 提供底层运行基础设施，负责生命周期、状态管理、任务调度、并发控制、异常恢复和资源管理；也就是Runtime决定Agent如何可靠运行。

为了建立更加完整的过程概念，我们这里再引入常常被人忽视的Execution Environment，也就是执行环境。

Execution Environment 为 Runtime 提供实际执行命令、操作文件和使用资源的环境。

简单来说：Agent 决定做什么，Harness 决定怎么做，Runtime 保证它稳定地做下去，Execution Environment 提供做事的场所。

# 2.当Agent系统跑起来，三者的关系又是什么样的

![Image](<一文讲清楚%20Agent、Harness、Runtime%20三者关系.assets/image-03.jpg>)

一句话说清楚：agent平台往往需要执行多个agent run,这些多个的agent run独立的跑在runtime上，runtime负责管理它们的执行过程，提供稳定可靠的运行环境（包括管理状态，调度任务，处理异常，保障可靠性等等）。

# 3.落到细节上，每个部分又具体负责什么内容

1.Agent = LLM + Harness，Harness具体负责什么内容呢？

其中Harness（Agent 控制与编排层）负责的包括：

![Image](<一文讲清楚%20Agent、Harness、Runtime%20三者关系.assets/image-04.png>)

Agent Loop：Agent 执行循环

Prompt Management：提示词管理

Context Engineering：上下文管理

Tool Calling：工具调用

Planning：任务规划

Memory：记忆管理

Guardrails：行为约束

Verification：结果验证

Reflection：反思与自我修正

Multi-Agent Coordination：多 Agent 协作

当然具体的Agent平台各自的harness负责的内容是不一致的，有的可能不需要自我反思修正，有的可能也不需要多Agent协作。

2.harness既然清楚了，那既然agent run是跑在runtime上的，那runtime具体负责的又是什么内容？

runtime一句话说就是决定Agent如何可靠运行，核心自然也就是负责管理agent的执行过程，为agent的执行提供提供稳定可靠的运行环境。具体包括：

![Image](<一文讲清楚%20Agent、Harness、Runtime%20三者关系.assets/image-05.jpg>)

Lifecycle Management：生命周期管理

State Management：运行状态管理

Persistence：状态持久化

Scheduling：任务调度

 Concurrency Control：并发控制

Cancellation：任务取消

Timeout Management：超时管理

Error Handling：异常处理

Recovery：故障恢复

Resource Management：资源管理

Permission Management：权限管理

 Observability：可观测性

Runtime Configuration：运行时配置

Event Management：事件管理

3.前面也说了Execution Environment 为 Runtime 提供实际执行命令、操作文件和使用资源的环境，包括操作系统沙箱，文件系统等等内容，其具体包括：

![Image](<一文讲清楚%20Agent、Harness、Runtime%20三者关系.assets/image-06.jpg>)

Operating System：操作系统

Process Management：进程管理

Shell / Terminal：命令行执行环境

Filesystem：文件系统

Workspace：工作空间

Container：容器

Sandbox：沙箱

Network：网络环境

Environment Variables：环境变量

Credentials：身份凭证

Dependencies：软件依赖

Compute Resources：计算资源（CPU、Memory、Disk）

Storage：存储资源

4.除了这些内容，我们再引入一个底层基础设施的概念，帮助大家从底层设备到上层平台，彻底打通整个Agent系统

Infrastructure（基础设施）包括：

![Image](<一文讲清楚%20Agent、Harness、Runtime%20三者关系.assets/image-07.jpg>)

Physical Machine：物理服务器

Virtual Machine：虚拟机

Cloud Computing：云计算资源

Container Orchestration：容器编排（如 Kubernetes）

Network Infrastructure：网络基础设施

Storage Infrastructure：存储基础设施

GPU Infrastructure：GPU 计算资源

Monitoring Infrastructure：基础设施监控

核心区别：- Agent：负责智能与决策。- Harness：负责行为组织与控制。- Runtime：负责执行过程管理。- Execution Environment：提供实际执行能力。- Infrastructure：提供底层资源。

# 4.容易混淆的三个环境：runtime的运行环境，Execution Environment的执行环境，infrastructure的物理环境

![Image](<一文讲清楚%20Agent、Harness、Runtime%20三者关系.assets/image-08.jpg>)

这三个环境可以理解为 Agent 系统从上到下的三层架构：

1. Runtime（运行时环境）——执行控制层：负责管理 Agent 的执行过程，决定任务何时执行、如何调度、如何调用工具、如何管理状态，以及如何处理异常。核心是解决 Agent 如何可靠地执行。

2. Execution Environment（执行环境）——执行承载层：为 Agent 提供实际执行任务的空间和能力，例如 Shell、Python 解释器、文件系统、网络访问、运行时依赖、权限控制和 Sandbox。核心是解决 Agent 在哪里、依靠什么能力执行。

3. Infrastructure（基础设施 / 物理环境）——资源支撑层：为执行环境提供底层计算和物理资源，例如 CPU、GPU、内存、存储、网络，以及服务器、数据中心或云平台。核心是解决 Agent 的运行依赖什么底层资源。

最重要的关系：

Infrastructure 提供物理资源，Execution Environment 基于这些资源构建实际执行空间，Runtime 则在执行空间中管理 Agent 的整个执行生命周期。

一句话总结：

Infrastructure 解决资源从哪里来，Execution Environment 解决任务在哪里运行，Runtime 解决 Agent 如何可靠地运行。

# 5.全文总结

![Image](<一文讲清楚%20Agent、Harness、Runtime%20三者关系.assets/image-09.jpg>)

Agent 是智能体，Harness 是它的控制与编排机制，Runtime 是它的执行管理系统，Execution Environment 是它的执行空间，Infrastructure 是它的底层资源基础。

从智能决策到行为组织，从执行管理到执行空间，再到底层物理资源，这五个部分共同构成了一个完整的 Agent 系统。

这也是理解 Agent Harness Runtime 工程的基础：不仅要理解 Agent 如何思考和行动，更要理解它如何被组织、调度、执行，以及如何在底层基础设施上可靠地运行。

# 6.写在最后

本文章是我个人在学习理解Agent系统中的总结，属于个人理解。

这也是我第一次把理解的内容成体系的想清楚，写出来。

我希望文章做到图片清晰，排版简单，言简意赅，能够真正产生价值，而不是充斥着AI泔水。

但是由于个人水平的局限性，在理解上，在内容上一定还是存在不少问题，希望大家海涵。

最后，假如这篇文章帮助到了你，或者你觉得不错，希望可以给我一个赞或者关注💗