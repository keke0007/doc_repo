---
author: "SylanV"
handle: "@syunnng2"
source: "https://x.com/syunnng2/status/2127990720065904998"
date: 2026-12-02T04:58:18.000Z
type: article
likes: 36
reposts: 6
replies: 1
bookmarks: 46
views: 3515
---
# 生产级 Agent 背后的 Agent Runtime

*By SylanV (@syunnng2)*

![Banner](<生产级%20Agent%20背后的%20Agent%20Runtime.assets/image-01.jpg>)

让Agent 在生产环境中执行**长程任务**，还需要**持久化执行、记忆、多租户隔离、人工介入（HITL）和可观测性**。运行时在 harness 下层提供这些能力，让任务在进程崩溃或服务重新部署后仍能继续执行。

Harness 决定 Agent 如何完成任务，运行时（runtime）负责支撑它在生产环境中执行任务。

**持久化执行是一切的基础。**无论任务持续数分钟或数小时、中途等待审批，还是执行期间遇到服务重新部署，运行时都需要保存检查点，以便任务跨进程暂停、恢复或重试。**流式传输、人工介入、定时作业和并发消息处理**也都依赖这一机制。

下表列出了生产需求和对应的运行时机制。

整理改写自[www.langchain.com/blog/runtime-behind-production-deep-agents](https://www.langchain.com/blog/runtime-behind-production-deep-agents)

## 持久化执行

Agent 基于 ReAct 机制进行循环：收到提示词后，模型先推理，按需调用工具，再根据工具返回的结果决定下一步。Agent 会重复这个循环，直到模型判断任务已经完成。

![Image](<生产级%20Agent%20背后的%20Agent%20Runtime.assets/image-01.jpg>)

常规 Web 请求通常在几毫秒内返回，而这个循环可能持续几分钟甚至几小时。单次运行可能调用模型数十次、启动子 Agent，或无限期地等待人工批准一份草稿。循环中任何一处发生崩溃、部署更新或瞬时故障，都不应抹掉此前完成的工作。

实际部署时，最常遇到下面两种情况。

**工作进程崩溃后，长任务需要能够恢复。** 一个研究 Agent 已经花了二十分钟搜集资料、汇总结果。这时工作进程退出，如果从头再来，就得再次承担模型推理的 token 成本，并重复执行已完成的工具调用。理想的做法是保留已有状态，从上一个完成的步骤接着跑。

**等待人工审批期间，Agent 需要释放执行资源。** 一笔交易提交审批后，对方可能三十秒后回复，也可能三天后才回复。这期间一直占着工作进程或客户端连接并不现实。Agent 应当能释放资源，等人回复后再从暂停处继续。

持久化执行可以同时满足这两项需求。

- Agent 在托管任务队列上运行，系统会自动保存检查点（[**Checkpointers**](https://docs.langchain.com/oss/python/langgraph/checkpointers)**）**，因此每次运行都可以从确切的中断位置重试、重放或恢复。
- 图执行的每个 super-step（**LangGraph 推进图执行的一轮**）都会向持久化层（默认为 PostgreSQL）写入一个检查点。检查点以 thread_id 为键，凭这个 ID 就能找回线程的执行进度。
- 工作进程崩溃时，系统会释放该次运行的租约，另一个工作进程从最新检查点接手。
- Agent 等待人工输入时，工作进程腾出资源去处理其他任务，当前任务则一直等恢复指令。
- 可配置的[重试策略](https://docs.langchain.com/oss/python/langgraph/use-graph-api#add-retry-policies)按节点控制退避间隔、最大尝试次数，以及哪些异常会触发重试。

![Image](<生产级%20Agent%20背后的%20Agent%20Runtime.assets/image-02.png>)

持久化执行是下文其他能力的基础。**当执行可以跨进程暂停和恢复，Agent 可以无限期等待人工输入、在后台运行、在服务重新部署后继续执行，并在处理并发输入时保持状态完整。**

## 记忆

**短期记忆**是 Agent 在**同一次对话内**积累的信息，包括往来的消息、发起的工具调用，以及运行过程中形成的中间状态。这些内容保存在该线程的检查点中，通过 thread_id 关联到这次对话。换一段新对话，这些信息不会自动带过去。在同一线程里继续发消息时，Agent 可以看到该线程此前的全部内容。

**长期记忆**是 Agent 能**跨对话**保留的信息，包括在多次对话中了解到的用户偏好、项目约定与最佳实践，或是随每次查询而不断充实的知识库。这些信息不单独归属于任何一个线程。它们是用户级或组织级的上下文，应在 Agent 参与的各次对话中持续可用。单靠检查点做不到这一点，因为检查点状态仅在当前线程内有效。

![Image](<生产级%20Agent%20背后的%20Agent%20Runtime.assets/image-03.jpg>)

Agent Server 内置的[存储（store）](https://docs.langchain.com/oss/python/langgraph/persistence#memory-store)用于保存长期记忆。它提供键值接口，按命名空间元组（如 (user_id, "memories")）组织记忆，数据跨线程持久保存。Agent 在一次对话中写入存储，可以在下一次对话中读取。

存储默认使用 PostgreSQL 作后端，可通过配置嵌入模型启用[语义搜索](https://docs.langchain.com/langsmith/semantic-search)，让 Agent 按含义检索记忆，无须精确匹配。如果需要不同的存储特性，也可以[换用自定义后端](https://docs.langchain.com/langsmith/custom-store)。命名空间的结构很灵活，可以按用户、助手、组织，或按适合数据模型的任意组合划定范围。

## 多租户

Agent 从服务一个用户变成服务多个用户后，就要处理三类权限问题。下面以 Agent Server 为例。

**隔离不同用户的数据。** 用户 A 发起的运行应当只能访问用户 A 的线程，也只能读取用户 A 的记忆。[自定义身份认证](https://docs.langchain.com/langsmith/custom-auth)作为中间件处理每个请求。你的 [@auth.authenticate](https://docs.langchain.com/langsmith/auth#authentication) 处理器验证传入的凭据，返回用户身份和权限，系统随后将它们附加到运行上下文中。

通过 [@auth](https://x.com/@auth).on.threads、[@auth](https://x.com/@auth).on.assistants.create 等注册的[授权处理器](https://docs.langchain.com/langsmith/auth#authorization)决定谁可以查看或修改哪些资源：创建资源时标注归属元数据，读取资源时返回用于限定可见资源的过滤条件字典。系统先匹配最具体的处理器，再匹配更通用的处理器。因此可以从一个全局处理器起步，随着数据模型扩展，再为特定资源添加处理器。

**让 Agent 代表用户执行操作。** Agent 常常需要用用户的凭据调用第三方服务，例如读用户自己的日历、以用户身份在 Slack 发消息，或在用户的代码仓库里提 PR。[Agent Auth](https://docs.langchain.com/langsmith/agent-auth) 负责这类场景的 OAuth 交互和令牌存储。Agent 可以在运行时取得限定在该用户范围内的凭据，你无需自行管理令牌刷新流程。用户只需认证一次，Agent 就可以在后续多次运行中代表该用户操作。

**控制谁可以操作系统本身。** 除了终端用户的访问权限，还要确定*你的团队*中哪些成员可以部署或配置 Agent、查看执行轨迹，或修改认证与授权策略。[基于角色的访问控制（RBAC）](https://docs.langchain.com/langsmith/rbac)负责管理这类运维权限。

这三层可以组合使用：终端用户通过你的认证处理器完成身份认证，Agent 通过 Agent Auth 调用第三方服务，你的团队在 RBAC 策略约束下管理部署。

![Image](<生产级%20Agent%20背后的%20Agent%20Runtime.assets/image-04.jpg>)

## 人工介入（human-in-the-loop）

常见的情形有两种。

1. **审核拟执行的工具调用。** 当 Agent 准备发送邮件、执行金融交易或删除文件等影响较大的操作时，你希望有人能看清它究竟要做什么，再决定如何响应。以邮件为例，Agent 起草邮件并在发送前暂停。你可以直接批准，也可以在发送前编辑主题或正文，还可以拒绝并说明原因、提出具体修改要求，让 Agent 修改后再试。
2. **Agent 提出澄清问题。** 有时工具都齐了，Agent 仍然需要问人，因为接下来怎么做取决于用户的判断或偏好。Agent 可以直接提问，避免猜测。例如，“我找到了三个符合这个模式的配置文件，应该修改哪一个？”或“应该部署到预发布环境还是生产环境？”你的回答将成为中断调用的返回值，Agent 从停下的位置继续执行。

Agent Server 用两个接口实现暂停和恢复。[interrupt()](https://docs.langchain.com/oss/python/langgraph/interrupts) 暂停执行，并把需要人处理的内容返回给调用方。[Command(resume=...)](https://docs.langchain.com/oss/python/langgraph/interrupts#resuming-interrupts) 把人的回复传回去，让任务继续。结合两者，就可以在执行前加一道审批、让草稿反复送审，或校验用户输入，也可以在其他流程中让人参与决策。

![Image](<生产级%20Agent%20背后的%20Agent%20Runtime.assets/image-05.jpg>)

在底层，interrupt() 会触发运行时的[检查点组件](https://docs.langchain.com/oss/python/langgraph/persistence)，将完整的图状态写入持久化存储，以 thread_id 为键，恢复时据此找回状态。随后工作进程释放执行资源，当前运行可保持暂停，直至收到恢复指令。静态断点会在指定节点之前或之后暂停，interrupt() 的位置则是动态的：可以在代码的任意位置调用它，只在特定条件下调用，或将它嵌入工具函数，让审批逻辑随工具一起生效。几分钟、几小时或几天后，当 Command(resume=...) 到达，恢复时传入的值成为 interrupt() 调用的返回值，执行从暂停处继续。由于 resume 接受任何可序列化为 JSON 的值，回复也可以包含具体内容：审核人可以返回编辑过的草稿，用户可以补充缺失的上下文，下游系统也可以传入计算结果。多个并行分支分别调用 interrupt() 时，所有待处理的中断会一起呈现；可以一次调用全部恢复，也可以在各项回复到达时逐个恢复。

## 实时交互

当用户就在屏幕前，Agent 也还在工作。这时要解决两个问题：怎样让用户看到进展，以及上一条消息还没处理完，用户又发来一条时该怎么办。

**前者用流式输出，后者涉及并发消息的处理。**

## 流式传输

如果要等三十秒才看到完整回复，用户只能盯着加载动画，既看不出任务是在推进、已经卡住还是快要失败，也没法先读已经生成的部分。开启流式输出后，Agent 每生成一段，客户端就显示一段。用户能看到进度，也能边生成边读。

[流式传输 API](https://docs.langchain.com/langsmith/streaming) 应当支持多种粒度：每个图执行步骤结束后的完整状态快照、该步骤产生的状态增量、模型逐 token 生成的文本，或自定义应用事件。这些模式也可以组合使用。运行级流式传输（client.runs.stream()）的作用域是单次运行；[线程级流式传输](https://docs.langchain.com/langsmith/streaming#stream-a-thread)（client.threads.joinStream()）则建立长连接，接收同一线程上每一次运行产生的事件。如果后续消息、后台运行或人工介入的恢复操作都会在同一线程上触发活动，用线程级流式传输就很合适。

线程级流式传输支持通过 [Last-Event-ID](https://docs.langchain.com/langsmith/streaming#resume-from-last-event)[ 请求头](https://docs.langchain.com/langsmith/streaming#resume-from-last-event)断点续传。客户端重连时带上最后收到的事件 ID，服务端从该位置起重放后续事件，确保中间没有遗漏。否则，一旦断线，客户端可能漏掉一段输出，也可能只能从头接收。

## 同一线程内的并发输入

会话中经常遇到这种情况：用户刚发出一条消息，又在 Agent 回答完之前做了补充。我们把这种连续发消息的情况叫作 **double-texting**。

上一条还在处理，运行时该怎么接这条新消息？

有四种处理策略：

- [enqueue](https://docs.langchain.com/langsmith/enqueue-concurrent)[（排队，默认）](https://docs.langchain.com/langsmith/enqueue-concurrent)：新输入等待当前运行结束，随后按顺序处理。
- [reject](https://docs.langchain.com/langsmith/reject-concurrent)[（拒绝）](https://docs.langchain.com/langsmith/reject-concurrent)：在当前运行结束前，拒绝接收任何新输入。
- [interrupt](https://docs.langchain.com/langsmith/interrupt-concurrent)[（中断）](https://docs.langchain.com/langsmith/interrupt-concurrent)：停止当前运行，保留已有进度，从该状态开始处理新输入。适用于第二条消息在第一条基础上作补充的情况。
- [rollback](https://docs.langchain.com/langsmith/rollback-concurrent)[（回滚）](https://docs.langchain.com/langsmith/rollback-concurrent)：停止当前运行，将线程状态回滚到本次运行开始前，连同触发本次运行的输入一并撤销，然后将新消息作为一次全新的运行处理。适用于第二条消息取代第一条的情况。

![Image](<生产级%20Agent%20背后的%20Agent%20Runtime.assets/image-06.jpg>)

enqueue 最稳妥：先让当前运行结束，再处理新消息，避免扰乱状态，代价是用户得多等等。

interrupt 的响应最快，但执行图需要能妥善处理任务中途的工具调用。如果中断发生时工具已经启动、尚未返回，恢复时就需要做清理工作。

## 防护机制

在请求发给模型之前处理输入，过滤工具返回的结果，或给昂贵的操作设上限……有些生产要求需要直接介入 Agent 的执行过程。要让这些规则每次都生效，要写进代码里，只用提示词是不稳定的。

两个具体例子：

1. **在模型看到敏感数据前完成脱敏。** 客服 Agent 处理的用户消息可能包含个人身份信息（PII），如姓名、电子邮件地址和账号。你既不希望模型看到这些信息，也不希望它们出现在执行轨迹中；合规要求很可能也规定，在写入日志前必须脱敏。每次调用模型前都必须执行这一步，不能交给模型自行判断。
2. **为高成本操作设置上限。** 如果 Agent 可以调用收费的外部 API，就需要为每次运行设置严格的调用次数上限。如果模型反复调用同一接口，短时间内就可能发起五十次请求，耗尽预算。

这两类需求都由[中间件](https://docs.langchain.com/oss/python/langchain/middleware)处理。中间件通过 Agent 循环预留的钩子接入，包括 before_model、wrap_model_call、wrap_tool_call 和 after_model，让规则在每次执行到相应步骤时自动生效。

![Image](<生产级%20Agent%20背后的%20Agent%20Runtime.assets/image-07.png>)

LangChain 提供覆盖常见场景的[内置中间件](https://docs.langchain.com/oss/python/langchain/middleware/built-in)，包括 PIIRedactionMiddleware、ModelRetryMiddleware、ModelFallbackMiddleware、ToolCallLimitMiddleware、SummarizationMiddleware、HumanInTheLoopMiddleware 和 OpenAIModerationMiddleware。对于应用特有的策略，你也可以编写[自定义中间件](https://docs.langchain.com/oss/python/langchain/middleware/custom)。

中间件本身是开源的。把它接入 Agent 运行时之后，同一套规则就能覆盖流式输出、人工暂停与恢复、重试、后台任务和长期存在的线程。无论 Agent 以哪种方式运行，每次调用模型或工具时，防护规则和监控埋点都会在预定位置执行。

## 可观测性

[在生产环境里真正运行 Agent 之前，你无法确定它会怎么做。](https://blog.langchain.com/you-dont-know-what-your-agent-will-do-until-its-in-production/) 对于传统应用，往往可以从代码推断其行为；Agent 的执行路径却取决于模型在运行时所做的选择：要调用哪些工具、传入什么参数、如何解释结果，以及什么时候放弃当前方法另作尝试。一旦出错，仅仅重读函数是不够的。你需要看到当时究竟发生了什么。

假设一张客服工单写道：“Agent 一直在反复问同一个问题。”缺少执行轨迹，你只能根据用户的描述猜测。有了轨迹，你能查看完整的执行树：用户发来的消息、模型计划给出的回复、实际调用的工具、工具返回的结果、接着生成的消息，以及它陷入的循环。你可以按成本筛出大量消耗 token 的运行，按错误筛出失败的运行，按用户查看特定客户的经历。对数千次运行进行分析，还能看出任何一条轨迹都无法单独揭示的规律。

每个 LangSmith 部署都会[自动关联到一个追踪项目](https://docs.langchain.com/langsmith/observability)。开箱即可查看完整执行树，涵盖模型调用、工具调用、子 Agent 运行和中间件钩子。记录带有结构化元数据，可以按用户、时间窗口、成本、延迟、错误状态、反馈或自定义标签查询。

**执行轨迹是持续改进循环的基础**。

![Image](<生产级%20Agent%20背后的%20Agent%20Runtime.assets/image-08.jpg>)

对于 LangSmith：

1. 分析执行轨迹，找出常见的失败模式、耗时较长的工具调用和反复出现的行为，省去人工逐条查看数千条轨迹的工作。
2. [在线评测](https://docs.langchain.com/langsmith/online-evaluations-llm-as-judge)会自动对线上执行轨迹打分，可以让大模型评判，也可以使用自定义评分器，及时发现性能回归。

—>利用这个循环，只调整 harness，就让 [Deep Agents 在 Terminal Bench 2.0 上的成绩提高了 13.7 分](https://blog.langchain.com/improving-deep-agents-with-harness-engineering/)。关于[为什么 Agent 的改进循环始于一条执行轨迹](https://www.langchain.com/conceptual-guides/traces-start-agent-improvement-loop)，值得读一读完整论述。

## 时间旅行（time travel）

调试跑偏的任务时，假设一次运行共二十步，Agent 在第五步做错了决定：调用了错误的工具，误读了工具结果，或者本该继续执行却提出了澄清问题。你想知道原因，也想尝试其他做法，同时避免从头重新运行全部步骤。**只要 Agent 后续的路径取决于某个检查点的状态，我们就希望能够回到那个检查点、修改状态，再让余下的运行沿另一条路径展开**。

由于每个超步都会写入一个[检查点](https://docs.langchain.com/oss/python/langgraph/persistence)，运行历史中的每个这样的时点都已有可供返回的状态快照。[Time travel](https://docs.langchain.com/langsmith/human-in-the-loop-time-travel)的用法是：从线程历史中选择一个检查点，根据需要修改状态，然后从那里恢复。修改后的检查点会让线程历史分叉。原来的执行记录会保留，修改后的状态从一条新分支继续执行。重放时，大语言模型调用、工具调用和中断都会重新触发，因此每个分支都会真正调用模型和工具，得到实际执行的结果。

![Image](<生产级%20Agent%20背后的%20Agent%20Runtime.assets/image-09.jpg>)

有了回放，你可以追查 Agent 为什么该用工具 B 却选了 A，也可以固定前面的上下文，比较两个提示词的效果。任务跑偏时，可以退回最后一个正常的检查点继续执行；想研究模型会怎样选择，还可以从同一个检查点开出多个分支，分别尝试。LangSmith 的 [Studio](https://docs.langchain.com/langsmith/studio) 提供了可视化操作界面，生产环境中的调试流程则多半直接调用 [API](https://docs.langchain.com/langsmith/human-in-the-loop-time-travel)。

## 代码执行与沙箱

如果 Agent 只能调用预先接好的工具，它能做的事就限于你事先想到的那些。允许它执行代码后，范围就大得多：安装依赖、克隆仓库、跑测试、分析数据、生成文档、绘图。这也是会调用函数的聊天机器人和能实际动手做事的 Agent 之间的差别。

**运行任意代码需要隔离。**例如，Agent 若直接在宿主机上执行 rm -rf /，就可能破坏宿主机文件系统。如果它读取你的环境变量，你的 API 密钥就可能外泄。你需要在 Agent 的执行环境与你要保护的一切之间建立边界，而且要在 Agent 写下第一条命令前就建立好。

[LangSmith Sandboxes](https://www.langchain.com/blog/introducing-langsmith-sandboxes-secure-code-execution-for-agents)值得单独介绍，因为它从设计之初就考虑了与运行时其他部分的集成。[模板](https://docs.langchain.com/langsmith/sandbox-templates)以声明式方式定义容器镜像、资源限制和卷。[预热池](https://docs.langchain.com/langsmith/sandbox-warm-pools)预先配置沙箱并自动补充容量，交互时就不用等沙箱冷启动。[认证代理](https://docs.langchain.com/langsmith/sandbox-auth-proxy)则解决了每个团队迟早会遇到的问题：Agent 需要调用受身份认证保护的 API，而将凭据放入沙箱会带来安全风险。代理作为边车（sidecar）运行，拦截出站请求并自动从工作区密钥中注入凭据。沙箱内的代码向 [api.openai.com](https://api.openai.com) 发起请求时，无须自行设置认证请求头，代理会在请求发出时加上正确的 Authorization 头。密钥始终在沙箱之外，Agent 也就无法泄露它看不到的密钥。

![Image](<生产级%20Agent%20背后的%20Agent%20Runtime.assets/image-10.jpg>)

有一条安全建议值得再强调一次：**沙箱保护的是宿主机，沙箱内部本身仍可能失守。** 如果攻击者能够控制 Agent 的输入，例如通过抓取网页中的提示注入、恶意邮件或遭污染的工具结果，就可能诱导 Agent 在沙箱里执行命令。沙箱能阻止攻击者进入你的机器，但沙箱*内部*的任何内容都可能失陷，包括直接放进去的凭据。这正是采用认证代理模式的原因。

## 系统集成

编程 Agent 可以访问 GitHub、Linear 和 CI 系统，研究 Agent 可以把结果直接送进发布流程。团队内部的 Agent 一旦能被其他 Agent 调用，也就能成为平台的一部分。如果每接一个系统都要手写一套适配代码，Agent 仍然很难和外界协作。

有了开放协议，Agent 和外部系统只要遵循同一套约定，就能发现彼此、互相调用，无需了解对方的内部实现。Agent Server 会自动提供以下三种集成方式。

## MCP

[MCP（模型上下文协议）](https://modelcontextprotocol.io/)是将 Agent 连接到工具和数据源的开放标准。每个 LangSmith 部署都会[自动开放一个 MCP 端点](https://docs.langchain.com/langsmith/server-mcp)。这样，任何兼容 MCP 的客户端，包括 Claude Desktop、IDE、其他 Agent 或自定义应用，都可以发现你的 Agent，而你无需编写适配代码。在另一个方向上，你的 Agent 也可以调用任意 MCP 服务器（Linear、GitHub、Notion 等数百种服务），访问用户已有的工具和数据。

## A2A

[A2A（Agent-to-Agent）](https://a2a-protocol.org/) 规定了 Agent 之间的通信。每个部署都会[自动提供 A2A 端点](https://docs.langchain.com/langsmith/server-a2a)。即使两个 Agent 分别部署，负责编排的 Agent 也能找到另一个 Agent，把工作交给它执行。双方都支持 A2A，就不用再为这次对接专门设计 HTTP 接口。

## Webhook

[Webhook](https://docs.langchain.com/langsmith/use-webhooks) 处理的是出站通知：任务一结束，服务端就能通知下游系统，下游无需反复查询。创建运行时传入一个 webhook URL，运行结束后，服务器就会通过 HTTP POST 将这次运行的数据发送到该 URL。

由此可以把 Agent 运行串接到已有工作流中：研究任务完成后触发发布流水线，每日摘要生成后通知 Slack，合规检查完成后写入审计日志。请求头、域名允许列表以及是否强制使用 HTTPS，都可以按生产环境的要求配置。

## Cron 定时作业

还有很多任务适合定时主动执行，不需要用户消息。

两类典型模式。

1. **利用请求间隙预先计算（sleep-time compute）。** 用户没有发来请求时，Agent 也可以先做准备。等到用户需要结果，就不用从头算起。例如，研究 Agent 每晚跟进你所在领域的新论文；会前准备 Agent 查看次日日程，在你开始工作前起草简报；工单分流 Agent 对夜间收到的客服工单进行分类，让团队上班时就能看到排好优先级的队列。这些工作在无人等待时完成，用户到来时结果已经就绪。
2. **定期巡检和监控。** Agent 按计划检查系统或业务状态，发现问题就采取行动或上报。例如，值班 Agent 每十五分钟检查一次告警；监控 Agent 检查预发布环境是否出现回归；合规 Agent 定期检查是否违反策略。它们与直接面向用户的运行需要同样的持久化、追踪和认证能力，只是没有用户在线等待。

两种定时作业分别适合不同的场景。

1. **有状态 Cron**（client.crons.create_for_thread）将调度计划绑定到指定的 thread_id，每次触发的运行都会追加到同一段对话中。它适用于需要查看自身历史的 Agent，例如能基于昨日发现继续工作的每日研究 Agent，或能记住自己此前已标记哪些问题的监控 Agent。
2. **无状态 Cron**（client.crons.create）每次执行都新建一个线程，适用于运行之间无需延续上下文的批处理任务。你可以通过 on_run_completed 控制线程清理行为："delete"（默认）会在运行结束时删除线程；"keep" 会保留线程，供之后通过 [client.runs.search](https://client.runs.search)(metadata={"cron_id": cron_id}) 检索。

![Image](<生产级%20Agent%20背后的%20Agent%20Runtime.assets/image-11.jpg>)

每次 Cron 运行都会出现在追踪记录中，遵循认证处理器和中间件的规则，也支持在故障后恢复。如果某个定时作业在凌晨三点遇到短暂的模型服务中断，它会像其他运行一样重试，避免悄无声息地失败。运维上还要注意，定时作业用完应及时删除，否则它们会继续运行并持续计费。

不同企业团队的部署需求各异，因此运行时支持[云部署](https://docs.langchain.com/langsmith/deploy-to-cloud)、[混合部署](https://docs.langchain.com/langsmith/deploy-with-control-plane)和[自托管部署](https://docs.langchain.com/langsmith/deploy-standalone-server)。无论选择在哪里运行，所提供的能力都是相同的。

## 关于我

我是 Sylan，物理系本硕，做桌面办公 Agent。

我目前关注**下一代 Agent 范式**：Always-on Agents / Self-evolving Agents / Proactive Agents / Multi-Agent Collaboration 的技术实现和产品化表达。

## 在这里找到我

- 公众号　**SylanOvO**
- X　[@syunnng2](https://x.com/@syunnng2)  
[x.com/syunnng2](https://x.com/syunnng2)
- GitHub　ningsiyuan1024  
[github.com/ningsiyuan1024](https://github.com/ningsiyuan1024)
- 知乎　NOOO  
[www.zhihu.com/people/nsy-83](https://www.zhihu.com/people/nsy-83)
- 小红书　Sylan  
[www.xiaohongshu.com/user/profile/67bd21af0000000004030bec](https://www.xiaohongshu.com/user/profile/67bd21af0000000004030bec)

个人博客  
[ningsiyuan1024.github.io/](https://ningsiyuan1024.github.io/)

Linktree 全部入口  
[ningsiyuan1024.github.io/sylan-linktree/](https://ningsiyuan1024.github.io/sylan-linktree/)

## 社群

AI 办公与 AI 创意答疑微信群，含 【Vibe Design词典】 和 【办公agent完全指南】。加微信　**NINGSiyuan1024** 入付费答疑群备注 **「AI社群」**。

## 我的产品

天赋商业化 · Talent to Product  
[github.com/ningsiyuan1024/talent-to-product](https://github.com/ningsiyuan1024/talent-to-product)