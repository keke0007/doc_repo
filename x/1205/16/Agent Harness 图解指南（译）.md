---
author: "一页繁华"
handle: "@jiangding01"
source: "https://x.com/jiangding01/status/2128497770457952381"
date: 2026-12-03T14:33:08.000Z
type: article
likes: 823
reposts: 176
replies: 24
bookmarks: 1453
views: 54492
---
# Agent Harness 图解指南（译）

*By 一页繁华 (@jiangding01)*

![Banner](<Agent%20Harness%20图解指南（译）.assets/image-01.jpg>)

**译注**：本文译自 [Maarten Grootendorst](https://x.com/MaartenGr) 的英文原文 [《A Visual Guide to Agent Harnesses》](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses)（首发于 Exploring Language Models，2026 年 12 月 1 日）。文中所有源码快照分析、测试数据及定制架构图均归原作者与其配套开源书 [《An Illustrated Guide to AI Agents》](https://github.com/HandsOnLLM/An-Illustrated-Guide-To-AI-Agents) 所有。**受 X 长文单篇最多 25 张配图的限制，本文已将原文两张纯表格图转为原生表格，并精简了少量过渡示意图，保留最核心的 22 张源码架构图。**如需查看全部 36 张完整图解，建议阅读英文原版。

并不是所有 Agent Harness 都一个样。[Pi](https://github.com/earendil-works/pi)、[OpenCode](https://github.com/anomalyco/opencode)、[Hermes](https://github.com/nousresearch/hermes-agent) 和 [OpenClaw](https://github.com/openclaw/openclaw) 各有各的设计哲学，提供的能力也各不相同。选哪一个，会直接左右你的应用表现，而这个决定并不容易做。

事实上，把完全相同的 LLM 分别放进这四个框架里，跑出来的会是四个截然不同的 Agent。Pi 走的是极简路线，OpenCode 用共享服务端对接不同客户端，Hermes 会把技能（Skills）反哺进记忆系统，OpenClaw 则原生支持 30 多个聊天通道。这些还只是它们差异的一部分……

我深入读了它们的源码，用 **30 多张定制图解**，从底层拆开看这些 Harness 是怎么跑起来的。为了循序渐进，我们先从一个叫 `TinyAgent` 的教学框架起步，它是我和合著者为新书 [《An Illustrated Guide to AI Agents》](https://github.com/HandsOnLLM/An-Illustrated-Guide-To-AI-Agents) 专门编写的。

这些框架迭代得很快，所以我专门锁定了某个时间点的代码快照来分析。这样做还有个好处，一年后回头更新这篇指南也会轻松不少 ;)

| 项目 | 版本快照 | 开发语言 | 核心 / 全仓代码 | 首轮上下文（Turn 1） | 定位与侧重点 |
| --- | --- | --- | --- | --- | --- |
| TinyAgent | v0.1.1 | Python | ~600 / ~600 | ~0.4k tokens | 教学基线，展示基础 ReAct 核心循环 |
| pi | v1.2.0 | TypeScript | 116K / 176K | ~1.4k tokens | 极简终端编程 Harness，4 个默认工具 |
| OpenCode | v2.0.29 | TypeScript | 115K / 385K | ~5.4k tokens | 前后端分离编程 Harness，SQLite + Code Mode |
| Hermes | 0e427d7 | Python / TS | 344K / 1.3M | ~13.9k tokens | 个人助理，多端网关与技能自学习 |
| OpenClaw | v2026.10.3 | TypeScript | 1.6M / 4.9M | ~14.2k tokens | 全天候个人网关，30+ 通道与夜间记忆整理 |

以下是本次拆解锁定的各个代码快照链接，方便你自己对照查阅：

- [TinyAgent `v0.1.1`](https://github.com/HandsOnLLM/An-Illustrated-Guide-To-AI-Agents/tree/2fbd07e593)
- [pi `v1.2.0`](https://github.com/earendil-works/pi/tree/381a2d8eb62b9f7e4c710cf66aa516f8a92cb9bd)
- [OpenCode `v2.0.29`](https://github.com/anomalyco/opencode/tree/34d8ded0c58dd66808c1d60e081e8c66da12a896)
- [Hermes `0e427d7`](https://github.com/NousResearch/hermes-agent/tree/0e427d788d253630d38a3a51cd76849e73cd6925)
- [OpenClaw `v2026.10.3`](https://github.com/openclaw/openclaw/tree/a05ccb5b279d513b3248955fb79265d2dbd55c70)

# 什么是 Agent Harness

要搞懂 Agent Harness，我们得从头说起。

单看 LLM 本身，它只是一台「输入文本、输出文本」的机器：读入 Token，吐出 Token。想让它派上更大用场，就得给它（通常是推理模型）配上**记忆（Memory）**和**工具（Tools）**这类扩展能力，让它能与外部环境交互。

LLM 负责推理，这些扩展能力则把它和 Token 之外的现实世界连起来。整个系统由此自然分成两块拼图：

- **模型权重（Model Weights）**：LLM 本身
- **Agent Harness**：扩展 LLM 能力、把它的输出 Token 转化成实际动作的软件

这条边界划得很有意思，也把 LLM 和 Harness 的区别讲得很清楚：

![Image](<Agent%20Harness%20图解指南（译）.assets/image-02.jpg>)

模型本身是无状态的，既不会改变自身，也不记得之前发生过什么。**Agent Harness** 则是模型外围的一切：组装提示词、执行工具、保存会话、加上安全护栏等等。

两者合在一起，才构成了我们口中的 **Agent**。

不同 Agent 之间的表现差异可以非常大。换一个小参数模型，效果自然不如前沿大模型；但 Harness 对最终输出的影响同样巨大，甚至可能更关键。

有的 Harness 非常轻巧，有的带了很多工具，有的护栏少，有的接入通道多。一旦拆开内部去看，框架间的差异立刻显现出来，尤其是代码体量：

![Image](<Agent%20Harness%20图解指南（译）.assets/image-03.jpg>)

最左边是 TinyAgent，一个教学向框架，用来展示从零搭一个 Harness 到底意味着什么。它写得很小，毕竟得塞进书里 ;)

生产级框架的体量要大得多，因为得处理安全护栏、跨会话状态持久化、更复杂的记忆系统等问题。Pi 和 OpenCode 的代码规模还算适中，而 OpenClaw 就相当庞大了。这里我刻意区分了核心应用代码和插件/扩展代码。把插件全算进去未必公平，但这样能让你直观感受到插件生态会把一个框架撑大多少。

虽然这四个项目本质上都是编程 Agent，但 Hermes 和 OpenClaw 比另外两个更偏向「个人助理」场景。做好个人助理并不容易，这也让它们的代码库随之变大：

![Image](<Agent%20Harness%20图解指南（译）.assets/image-04.jpg>)

四个框架共享同一套「*编程（Coding）*」核心，负责读代码、改代码和执行命令。Hermes 和 OpenClaw 则在此之上多叠了一层「*个人助理（Personal Assistant）*」层，用来支持 Slack 这类聊天接入、个人记忆以及定时唤醒等功能。

这种由简入繁的复杂度阶梯，正好方便我带着大家从最小的 TinyAgent 开始，一步步拆到最复杂的 OpenClaw。

话不多说，先从这个极简基线入手，看看把 LLM 变成 Agent 到底需要哪些基础组件。

# TinyAgent

在[这本书](https://github.com/HandsOnLLM/An-Illustrated-Guide-To-AI-Agents)里（所有代码当然全部开源），我们用 Python 从零写了一个 `TinyAgent`，把本地的 Gemma 4 模型包装成可用的 Agent。跟后面四个框架不同，它纯属教学演示，不用于生产。整个项目只有约 600 行代码，用来展示核心循环长什么样，涵盖了推理、记忆、工具、规划、子 Agent 等基础概念。

它由几个小模块构成，分别对应书里的不同章节，比如 `LLM()`、`Memory()`、`Tools()` 等。它们拼出了我们能想到的最极简 Agent，没有服务端，没有聊天接入，也没有任何花哨的包装 ;)

在这个小小的代码库里，驱动运转的核心循环叫 Reason and Act，也就是 [ReAct](https://arxiv.org/abs/2210.03629)。听起来像个「老古董」技术（2022 年提出的），但它至今仍是本文所有框架底层在用的循环。ReAct 拆掉了「一口气作答」的限制，让模型在推理、行动、观察之间反复循环。

每一轮循环里，模型先思考下一步该做什么，再执行对应动作，最后观察动作带来的结果。这个过程不断重复，直到模型觉得信息已经够了，可以直接回答问题。如今的推理大模型专门针对这种模式做过训练，会用特定 Token 来标记什么时候该思考、什么时候调工具、什么时候停下来。

我们把这套步骤映射到 TinyAgent 的核心循环里来看。每一步都会依次经历：

- **推理（Reason）**：模型判断下一步最该做什么。
- **调用工具（Call a tool）**：输出工具调用指令，交由 Harness 执行。
- **观察（Observe）**：把工具返回的结果写进记忆里。

![Translating ReAct into TinyAgent's five-stage runtime loop with concrete artifacts](assets/img-009.png)

在 `TinyAgent` 里，这个核心循环其实只用了[不到 20 行 Python 代码](https://github.com/HandsOnLLM/An-Illustrated-Guide-To-AI-Agents/blob/2fbd07e593/src/illustrated_agents/agent.py#L46-L80)：

```python
def _step(self) -> str | None:
    response = self.llm.generate(
        self.memory.get_messages(), tools=self.tools.schemas
    )
    self.memory.add(
        "assistant", response.content, tool_call=response.tool_call
    )
    if self.tools.is_done(response):
        return response.content

    result = self.tools.execute(response)
    role, observation = self.tools.observation(result)
    self.memory.add(role, observation)
    return None
```

搭出一个能跑通的教学版 Agent，这些代码已经绰绰有余了。

# Pi

[Pi](https://github.com/earendil-works/pi) 的设计理念很耐人寻味：

*「Pi 是一个极简、可扩展的 Agent Harness，你可以把它改造成完全属于自己的样子。」*

它是我们对比的第一个生产级框架，代码量刚过 10 万行。它直接在你的终端里运行，没有服务端，默认只带四个工具（`read`、`write`、`edit` 和 `bash`）。

相比 `TinyAgent`，它补上了更完善的上下文压缩、更精细的工具以及运行中实时干预等能力。

写代码时，随着 Agent 翻阅大型代码库、查资料、自己动手改代码，会话迟早会撞上上下文窗口上限。为了避免粗暴丢掉早期对话，Pi 用了一套叫**上下文压缩（Compaction）**的机制，精简一部分历史记录以腾出窗口空间。在 Pi 里，上下文填满到 184k tokens 时就会触发压缩。

压缩时，早期的历史对话会交给 LLM 总结成摘要；与此同时，最近的 20k tokens 会原封不动地保留下来，保证模型准确掌握自己手头正在干什么。

就算给 `TinyAgent` 加上压缩，它也没把对话存下来，终端一关，整场会话就彻底没了。Pi 的做法不同，它会把每一轮交互写进 **JSONL** 文件，并用 `id` 和 `parent` 指针串联起来：

![Image](<Agent%20Harness%20图解指南（译）.assets/image-05.jpg>)

这么做有一个非常实用的好处：你可以轻松回退到前面某一轮对话，拉出一条新分支继续试错，用起来很像 Git。

工具大概是 Agent 里最关键的组件之一，通常围绕文件的写入、修改和创建展开。在 TinyAgent 里，我们只给了整文件写入工具；可当你只想改一行代码时，就得把整个文件重写一遍。Pi 则提供了 `edit` 工具，支持精准修改特定行，大大减少了模型需要输出的内容。

Pi 在处理日志输出上也聪明得多。比如你跑一次 `pytest`，可能会吐出一份庞大的日志文件（例如 `pytest.log`）。Pi 会把完整日志全部保存在本地磁盘，只把末尾 2,000 行加上文件路径交给模型。

测试报错通常就落在日志末尾，模型一眼就能看到问题；真需要往前翻细节时，再通过 Agentic RAG 去查 `pytest.log` 就行。

可见，交给模型主动调用的显式工具（如 `edit`），和藏在 Harness 底层默默干活的隐式工具（如日志截断），对整个 Agentic Harness 都同样重要。

最后，Pi 还有一个很有意思的功能：支持在运行**中途**实时干预（steering）。

也就是说，模型还在跑的时候，你可以直接发条消息去调整它的方向，不用停下来重来，模型会顺着新指示继续往下跑。具体做法是：它先并行跑完彼此独立的工具调用，就在准备把工具输出喂回给 LLM 之前，顺手把你的新消息插进去。模型看到工具结果时，会同时注意到用户刚补充了之前可能漏说的内容。

![Image](<Agent%20Harness%20图解指南（译）.assets/image-06.jpg>)

![Image](<Agent%20Harness%20图解指南（译）.assets/image-07.jpg>)

这里实际上区分了两种消息：一种是**转向（steer）**消息，直接重定向下一次 LLM 调用；另一种是**后续追问（follow-up）**消息，先排队等着，直到模型把当前任务彻底干完再触发。

在 Pi 的引擎源码里（[`agent-loop.ts#L294-L308`](https://github.com/earendil-works/pi/blob/381a2d8eb62b9f7e4c710cf66aa516f8a92cb9bd/packages/agent/src/agent-loop.ts#L294-L308)），这层区分只用了寥寥几行代码：

```typescript
while (hasMoreToolCalls || pendingMessages.length > 0) {
  // ... run turn and execute tools ...
  explicitContinuation = decision?.action === "continue";
  pendingMessages = (await config.getSteeringMessages?.()) || [];
  if (hasMoreToolCalls || pendingMessages.length > 0) {
    explicitContinuation = false;
  }
}

// Agent would stop here. Check for follow-up messages.
const followUp = (await config.getFollowUpMessages?.()) || [];
if (followUp.length > 0) {
  explicitContinuation = false;
  pendingMessages = followUp;
  continue;
}
```

`getSteeringMessages()` 跑在活跃的内层循环里，而 `getFollowUpMessages()` 要等到 Agent 原本准备停下来时才会触发。四个生产级框架基本都沿用了这套上下文压缩、精准编辑和日志截断基线。接下来我们看看 **OpenCode** 是如何把这套循环从终端里解耦出来的。

# OpenCode

[**OpenCode**](https://github.com/anomalyco/opencode) 的代码体量和 Pi 差不多，但它在 Agent 前面架起了一层 HTTP 服务端，让终端、桌面端等不同客户端可以共享同一份 SQLite 会话。

相比 Pi，OpenCode 引入了共享服务端、用来追踪会话的 SQLite 数据库、带子 Agent 的 Code Mode 等特性。

关掉 Pi 的终端，循环就停了，因为所有逻辑全跑在终端进程里。OpenCode 把这层绑定解开了，所有运行轨迹都会写进数据库（例如 `opencode.db`）。就算关掉终端窗口，你照样可以切到 Web 端接着跑。

![Image](<Agent%20Harness%20图解指南（译）.assets/image-08.jpg>)

每走一步，服务端都会从数据库读取历史会话，跑一轮模型推理，再把新产生的数据存回库里供下一步查询。因此，下一步从任何客户端发起都可以。

遇到复杂场景时，Agent 常常需要按顺序连调多个工具。放在简单一点的 Harness 里，模型每轮只能跑一个工具，必须等结果回来才能调下一个。

OpenCode 换了种思路，做了一个叫 **Code Mode** 的模式。简单说，就是让模型写一小段脚本把这些工具调用串起来。省去了一轮接一轮调工具的麻烦，一次全部跑完，等全部执行结束再看输出结果。

![Comparing a standard three-turn JSON tool ping-pong against OpenCode's single-call Code Mode script](assets/img-018.png)

Code Mode 是 [CodeAct](https://arxiv.org/abs/2402.01030) 方法论的一个典型落地。CodeAct 指的是让模型通过编写可执行代码（比如 Python）来编排工具调用。随着模型能力越来越强，完全可以把写脚本的活交给它自己。这样一来，它既能串联多个工具调用，还能现场造出新工具。

翻源码时我还注意到一个很有意思的地方：它是怎么实现规划模式的。我原本以为会看到一套专门设计的复杂规划架构，结果他们用了一个极简又巧妙的办法来切换 Build 模式和 Plan 模式。

在这套做法里，底层 Agent 循环纹丝不动，还是前面见过的那个 ReAct 循环。唯一的变化是，当你切到 **Plan 模式**时，Harness 会拦住 `edit` 工具，只允许它修改 `plan.md`，其余文件一概不让碰。靠这层限制，模型自然就乖乖专注做规划了，毕竟它也干不了别的。

切回 **Build 模式**后，`edit` 工具就恢复权限，可以正常修改你选定的文件了。

![OpenCode switching between Build mode and Plan mode by changing one permission rule on the same agent loop](assets/img-019.png)

这些轻巧的招数，很能说明当下这个领域的演进方向。底层 LLM 越来越强，我们也就越来越不需要堆砌复杂的系统架构。

用上下文压缩来管住超长对话痕迹确实好用，但它并不完美。假设你要 Agent 探索一个新仓库去找某个具体函数，光找这个函数就可能吃掉好几千 Token。事后靠压缩固然能把历史瘦身，但效率实在太低。

OpenCode 给出了更高效的压缩思路：派子 Agent 去干。

每当遇到 `read`、`grep`、`glob` 这类只读任务，模型就会把活转交给子 Agent。子 Agent 去把任务跑完，哪怕塞满自己的上下文窗口也没关系，最后只给主 Agent 交回一份精简摘要：

![OpenCode spawning an isolated read-only subagent that absorbs 40k tokens across 25 files and returns a ~200-token summary](assets/img-020.png)

这样一来，一大段搜索过程就被压成了一份主 Agent 能直接拿来用的摘要，子 Agent 翻来覆去查资料产生的痕迹直接丢掉就行。

这又是用简单办法避开大麻烦的好例子：拉起一个子 Agent 处理脏活，用完直接扔掉它的上下文窗口，防止噪音污染主 Agent。

# Hermes

到 Hermes 这里，框架体量明显大了一圈，核心原因只有一个：它加了一层**个人助理（Personal Assistant）**架构，不再局限于写代码。正因如此，它接入了 Slack、WhatsApp 等聊天软件，内置了 50 多个工具和 50 多种开箱即用的技能。

相比纯编程向的 Harness，Hermes 多了多端聊天网关、能自我学习的技能系统、内置审批裁判和并行工作节点，以及多种可插拔沙箱后端。

纯编程工具和个人助理对记忆的要求不一样。写代码时，一份 `AGENTS.md` 通常就能搞定八九成需求；可要搭一个个人助理，光靠它远远不够，Agent 还得持续学习你的个人偏好。

Hermes 示范了如何用 Markdown 文件优雅地做个性化记忆。它维护了 `USER.md` 和 `MEMORY.md` 两份文件，Agent 可以自己往里写内容，不断更新对你的了解和偏好。

![Image](<Agent%20Harness%20图解指南（译）.assets/image-09.jpg>)

这两份 Markdown 文件各自存放不同类型的动态信息：

- `MEMORY.md`：记录环境事实、项目结构、工具怪癖，以及 Agent 自己踩出来的技术经验。
- `USER.md`：记录关于用户的信息，比如角色定位、沟通风格、工作流习惯和偏好（例如固定要求用 pytest）。

技术环境结构（`MEMORY.md`）和用户个人画像（`USER.md`）被清晰拆开。这种模块化划分让模型很容易分清哪些是项目信息，哪些是用户偏好。

Hermes 内置了 50 多种覆盖不同场景的技能：

- **效率工具**：`obsidian`、`notion`、`google-workspace` 等。
- **软件研发**：`github-pr-workflow`、`test-driven-development`、`docker-management` 等。
- **安全相关**：`1password`、`oss-forensics` 等。
- **外部 Agent**：`claude-code`、`codex` 等。

这些技能都随 Hermes 打包内置，用户不用自己到处折腾安装，就能让它干各种各样的活。

按照技能系统的常规做法，Hermes 启动时只加载它们的头部索引，让模型知道有哪些技能可用。真正需要读完整说明时，再调用 `skill_view("...")` 按需拉取。

![Image](<Agent%20Harness%20图解指南（译）.assets/image-10.jpg>)

Agent 刚启动干活时，视野里只有简短的 YAML 头部信息，写着技能名称和一句话简介。

前面提到，相比其他 Harness，Hermes 更看重学习工作流和了解用户。`MEMORY.md` 和 `USER.md` 承担了其中一部分，但如果 Agent 想记住一套具体的操作套路呢？全塞进那两份 Markdown 文件里，很快就会乱成一锅粥。

它的解法很直接：自己造新技能。

具体由一个**复盘 Agent（review agent）**完成。每次会话结束时，它会介入检查是否需要新建一项技能，或者更新已有技能：

![Image](<Agent%20Harness%20图解指南（译）.assets/image-11.jpg>)

只要单次会话调用工具超过 10 次，复盘 Agent 就会被触发。它会通读整条调用轨迹，琢磨有没有必要把这套流程浓缩成一个固定模式。比如原本绕了十几步才办成的事，其实 3 次工具调用就能搞定，把这条捷径沉淀下来，以后再跑同类任务效率就会高得多。

这个思路很有意思，像是把 [*Voyager*](https://arxiv.org/abs/2305.16291)（持续生长的技能库）和 [*Reflexion*](https://arxiv.org/abs/2303.11366)（反思自身行为）两篇论文的想法揉到了一起。

和 OpenCode 一样，Hermes 也能拉起子 Agent 分担工作。但更进一步的是，Hermes 支持并行派发多个子 Agent，再把它们的结果合并成一组摘要交回给主 Agent 审阅。每个子 Agent 只盯着拼图里的一小块（单个文件或单个目录），干完交一份结果摘要，所有摘要汇总后再交给主 Agent 统筹处理。

Hermes 把个人助理层做得很漂亮，但功能扩展总还有往上走的空间。下面来看看体量最大的框架：**OpenClaw**。

# OpenClaw

**OpenClaw** 是知名度最高的 Harness 之一，也是体量毫无疑问最大的一个。很大程度上，是因为它接入了海量聊天通道、工具和后端，几乎想把所有事都包圆。

前面几个框架能干的活它基本全都能干，同时还有几处自己的差异化设计和额外能力。

Hermes 已经配了网关来把聊天应用接入 LLM，OpenClaw 又往前走了一步：它的多通道网关会把私聊和群聊硬拆开，在两者之间立起一道隐私边界。

![Image](<Agent%20Harness%20图解指南（译）.assets/image-12.jpg>)

它把会话分成两类：**主会话（Main Session）**和**群聊会话（Group Session）**。主会话汇总你所有的个人私信，群聊会话则按群各自隔离，防止任何私人信息不小心漏进工作群里。

OpenClaw 还有一个带火全网的设计：**心跳（heartbeat）**。所谓心跳，本质上是一个每 30 分钟触发一次的定时器，用来唤醒 Agent，让它检查有没有新消息、需不需要启动新任务。

如果 Agent 判断眼下没事可做，就安安静静待着不打扰；要是扫到一封重要邮件，就会挑一个聊天通道主动通知你。每 30 分钟具体该盯什么，全写在 `HEARTBEAT.md` 规则文件里。

![Image](<Agent%20Harness%20图解指南（译）.assets/image-13.jpg>)

看图里这个例子：每天早上 8:00 有一个定时 Cron 任务，负责整理并发送新邮件汇总。到了 8:30（第一次心跳）和 9:00（第二次心跳），Agent 检查完发现不需要操作，于是静默跳过。直到 9:30 收到一封重要邮件，Agent 才主动发消息提醒用户。

OpenClaw 的定位是全天候在线。可一旦会话连续跑上几天甚至几周，上下文压缩迟早会把历史痕迹里的关键信息抹掉。

为了防丢，OpenClaw 会在触发压缩前先执行一步**记忆落盘（memory flush）**，说白了就是先把关键记忆写进每日 Markdown 日志存到硬盘里。

之后想查这些存下来的信息，OpenClaw 会用 Agentic RAG 随时检索。它跑的是混合检索版的 RAG，同时结合了经典的关键词匹配（BM25）和现代的向量检索（embeddings）：

![Image](<Agent%20Harness%20图解指南（译）.assets/image-14.jpg>)

拿到初步分数后，再叠加 30 天时间衰减，压低老旧文件的权重；接着用最大边际相关性（MMR）去重并重排结果，最后把整理好的信息喂给 LLM，让它及时掌握关键背景。

这还没完。

每日日志攒上几周，照样会混进一堆噪音。为了解决这个问题，OpenClaw 又加了第二道清理工序：**定时「做梦」（Scheduled Dreaming）**：

![Image](<Agent%20Harness%20图解指南（译）.assets/image-15.jpg>)

每天晚上，Agent 会像人一样经历三个睡眠阶段：**浅睡（light）**、**深睡（deep）**和**快速眼动（REM）**。先按前面那套规则给每日日志打分筛选（**浅睡**），再检索提炼出关键事实（**深睡**），最后把真正重要的内容写入长期记忆 `MEMORY.md`（**REM**）。

我很喜欢这种模仿人类机制的思路。反正用户晚上也要睡觉，不如趁这段时间把白天发生的事好好梳理沉淀一遍。

# 横向对比与结语

指南的最后，把这几个 Harness 并排摆在一起对比一下，看看它们到底差在哪里。先从系统提示词看起。

在你敲下第一个字之前，每个 Harness 就已经往上下文窗口里塞进了一堆系统指令、工作区文件和工具 Schema。

![Image](<Agent%20Harness%20图解指南（译）.assets/image-16.jpg>)

Hermes 和 OpenClaw 的对比特别有意思。两家起手花掉的 Token 总量几乎一样，花钱的方向却完全不同：Hermes 把大头用在了工具 Schema 上（默认加载 21 个工具），OpenClaw 默认只暴露 7 个核心工具，把预算留给了工作区文件（`SOUL.md`、`MEMORY.md` 和各类规则）。

接着，当会话不断拉长、逼近上下文窗口上限时，每家的压缩机制也各有各的触发节奏：

![Image](<Agent%20Harness%20图解指南（译）.assets/image-17.jpg>)

相比其他框架，Hermes 触发压缩相当早；OpenClaw 则会把大量上下文同步落盘到每日日志里留作追踪。

最后，我们横向对比一下五个框架在会话存储、持久文件和跨会话召回上的做法：

![Image](<Agent%20Harness%20图解指南（译）.assets/image-18.jpg>)

一眼就能看出记忆系统是如何随着框架复杂度水涨船高的。比如 OpenCode 靠数据库追踪会话，而 OpenClaw 会把记忆写成每日日志文件，反差很明显。

这也再次印证了不同 Harness 之间的差距有多大。

不过真要挑一个来用，也没那么容易下决定，终究取决于你最看重什么。下面这张表梳理了各自的适用场景和主要权衡：

| 项目 | 最佳适用场景 | 核心代价与权衡 |
| --- | --- | --- |
| TinyAgent | 从零理解 ReAct 核心循环与 Agent 基础骨架 | 仅用于教学，无压缩、无日志截断、退出即失忆 |
| pi | 追求极速响应与高度自定义的终端本地编程 | 单进程无常驻服务端，缺少内置权限门控 |
| OpenCode | 需要多端无缝续跑、Code Mode 与子 Agent 探索 | 服务端架构较重，首轮 Token 开销高于 Pi |
| Hermes | 需要远程沙箱隔离、多端接入与技能自进化的个人助理 | 首轮工具 Schema 开销最大（默认 21 个工具占约 9.9k tokens） |
| OpenClaw | 跨 30+ 聊天通道全天候在线、带主动唤醒与长期记忆整理 | 仓库体量最大（4.9M 行），启动工作区文件开销最重 |

我和 Jay 花了不少时间，想把「Agent 到底是什么」收拢成一个统一的核心理念。沿着这条主线把前面聊过的所有内容串起来，就能拼出一张完整的 Harness 架构全景图：

LLM 处在 Harness 的正中央，但 Harness 不会去改动模型本身。真正把一个好用的聊天机器人变成能与现实世界交互的系统的，是包在 LLM 外面的这一整套软件。

回头看过去这两年 AI 世界的变化，其实挺令人感慨的：

「从文字走向行动，从 LLM 走向 Agent。」

这场开源 Agent Harness 的图解之旅到这里就告一段落了。

希望把这些框架并排拆开看之后，能帮你建立一张清晰的框架图谱，无论你是准备选型，还是打算动手设计自己的 Harness，都能派上用场。如果你想用完整代码配合几百张图解从零搭建这些底层组件，欢迎翻翻我们的书 [*An Illustrated Guide to AI Agents*](https://github.com/HandsOnLLM/An-Illustrated-Guide-To-AI-Agents)。

![Image](<Agent%20Harness%20图解指南（译）.assets/image-19.png>)