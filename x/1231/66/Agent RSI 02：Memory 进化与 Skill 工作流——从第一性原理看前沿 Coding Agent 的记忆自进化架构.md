---
author: "我喜欢秋天"
handle: "@FishWoWaterA"
source: "https://x.com/FishWoWaterA/status/2137549427598627253"
date: 2026-12-28T14:01:11.000Z
type: article
likes: 491
reposts: 94
replies: 54
bookmarks: 733
views: 54589
---
# Agent RSI 02：Memory 进化与 Skill 工作流——从第一性原理看前沿 Coding Agent 的记忆自进化架构

*By 我喜欢秋天 (@FishWoWaterA)*

![Banner](<Agent%20RSI%2002：Memory%20进化与%20Skill%20工作流——从第一性原理看前沿%20Coding%20Agent%20的记忆自进化架构.assets/image-01.jpg>)

最近 Agent 圈子里，**Dreaming（后台做梦式记忆整理）** 和 **Memory 自进化** 成了高频词——从 Claude Code 的 Auto Dream、OpenClaw 的三阶段 Dreaming，到 Letta 的 Sleep-time Compute，各家几乎在同一时间把注意力投向了同一个场景：当你敲完最后一个命令、合上终端之后，Agent 在后台到底做了什么？

如果打开它们的本地记忆目录，或者翻一遍 OpenAI Codex codex-rs/memories/ 的源码，会看到一套平时几乎无感、却在悄悄运转的后台机制：会话轨迹被定时提取、脱敏、归并，甚至由一个断网的本地子 Agent 重新整理成摘要与技能文件。一个很有意思的工程问题是：底座模型权重一行未动，这些前沿 Coding Agent 究竟是靠什么架构，把零散的跨会话经验组织成一套会自我演化的记忆系统的？

上一篇《Context Engineering：从拆解 Codex 与 Claude Code Compaction 讲起》拆的是**单次会话内**的上下文调度；Agent RSI 01 期讨论的是固定权重下如何通过轨迹反思迭代**全局 Prompt**。本期进入 **Agent RSI 02：Memory 进化与 Skill 工作流**——先从第一性原理厘清 Context、Memory 与 Memory Evolution 的工程边界，再对照源码与官方设计拆解 Claude Code、Codex、OpenClaw 与 Hermes 的后台整理实现，最后讨论 Personal Agent 场景的本质差异以及 Memory 向 Skill 的编译范式。

# 引言：统一抽象与两条循环

现在用 Claude Code 或 Codex 跑几个仓库，很快会碰到三类约定俗成的文件：仓库里的 CLAUDE.md 或 AGENTS.md，用户目录下由 Agent 自主维护的 MEMORY.md 与主题笔记，以及 .claude/skills/、.agents/skills/ 里按需加载的技能包。

沿用 01 期的抽象，Agent 的表现由底座模型与外部 Harness 共同决定：

其中 θ 为模型参数，P 为 Prompt 与指令，T 为 Tools 与 Skills，M 为 Memory，C 为 Context 构造策略，W 为 Workflow 与执行拓扑。上一篇聚焦 C，01 期聚焦 P，本文聚焦 M，以及 M 如何进一步转化为可复用的 T。

这套系统按两条节奏不同的循环运转：

- **Inner Loop（任务执行循环）**：推理 → 工具调用 → 环境反馈 → 下一步推理，目标是完成当前任务，尺度在秒到分钟。
- **Outer Loop（系统优化循环）**：轨迹采集 → 归因验证 → 记忆整理或技能更新 → 回归校验 → 版本切换，目标是让未来同类任务更稳、更快，尺度在小时到周。

Context Engineering 主要工作在 Inner Loop 内部；Memory 是两条循环之间共享的持久状态；Memory Evolution 则是持续作用在持久状态之上的 Outer Loop。

---

# 一、第一性原理：划清边界与核心机制原型

## 1.1 Context Engineering、Memory 与 Memory Evolution 的三层边界

三者经常在讨论里混为一谈，但从工程职责和时间尺度切分，边界非常清楚：

1. **Context Engineering（单会话的读时调度）**：面向当前窗口。核心目标是在上下文容量、注意力衰减与 Prompt Cache 命中率的约束下，决定这一轮推理看到哪些信息——包括 Compaction 压缩、工具输出裁剪、稳定前缀布局和渐进式披露。它通常不直接修改跨会话状态。
2. **Memory（跨会话的持久化组织）**：面向多次会话之间的状态留存。核心目标是把项目约定、用户偏好和历史经验按作用域分类写入本地文件或外部存储，并建立索引支持按需召回。它解决“存得住、找得到”。
3. **Memory Evolution（记忆治理与演化层）**：工作在 Memory 之上的持续演化层。随着会话不断累积，记忆库不可避免会出现旧事实过期、新旧规则冲突、噪声挤占窗口的问题。它主要靠三件事压住记忆腐化：**按验证结果筛选晋升**、**在后台整理中消解冲突与淘汰过时条目**、**将高频且步骤稳定的经验编译为可执行的 Skill**。

| 维度 | Context Engineering | Memory | Memory Evolution |
| --- | --- | --- | --- |
| 核心问题 | 这一轮该让模型看到什么 | 跨会话该保留什么、怎么组织 | 哪些经验被结果证明有效、以何种形态留存 |
| 时间尺度 | 单轮到单会话 | 跨会话（天到月） | 跨任务、跨版本持续演进 |
| 关键对象 | 当前窗口、会话日志、缓存前缀 | 指令文件、记忆索引、主题笔记 | 候选经验、冲突关系、Skill 版本、回归集 |
| 驱动信号 | 窗口容量、缓存命中、任务进度 | 用户纠正、显式记录、会话结束 | 执行结果、测试通过率、使用频次、时效衰减 |
| 典型机制 | Compaction、按需读取、工具裁剪 | CLAUDE.md / MEMORY.md / 混合检索 | Dreaming 整理、冲突改写、Memory → Skill 编译 |

只做前两层，记忆库用上几周就会膨胀失真；真正决定长期上限的是第三层。

![Image](<Agent%20RSI%2002：Memory%20进化与%20Skill%20工作流——从第一性原理看前沿%20Coding%20Agent%20的记忆自进化架构.assets/image-02.jpg>)

## 1.2 两个底层机制原型：Reflexion 与 Voyager

今天前沿产品的记忆自进化设计看起来百花齐放，但剥开工程外壳，底层都离不开 2023 年两项奠基工作的抽象。

**原型一：Reflexion（语言反馈闭环）**。在固定模型权重的前提下，Reflexion 用自然语言替代数值梯度：执行器（Actor）跑完任务后，评估器（Evaluator）根据单测或环境信号打分，反思器（Self-Reflection）把失败原因提炼成一段简短的语言经验存入情景记忆，供下一次尝试读取。这套闭环在工程上奠定了两条基本原则：第一，失败反思必须锚定外部客观反馈，不能靠模型凭空复盘；第二，记忆文本必须短小且直指纠偏动作，否则会迅速稀释上下文注意力。

**原型二：Voyager（语义索引 + 可执行代码双层结构）**。单纯把经验存成自然语言文本，下次遇到同类任务时模型仍要重新拼装步骤，稳定性受限于采样随机性。Voyager 的突破在于把通过环境验证的成功程序沉淀进技能库，并为每段代码配一段自然语言描述作为检索键——检索时按语义匹配描述，执行时直接加载确定性代码。这正是今天 SKILL.md 头部用 description 做路由、正文或 scripts/ 承载可执行流程的直接原型。

把两者合起来看，一线产品的演进脉络就非常清晰：Reflexion 对应“从执行结果抽取语言经验”，Voyager 对应“把高频验证经验固化为可执行技能”，而 2025–2026 年的工程创新，重点在于中间的**后台整理（Consolidation / Dreaming）与长期治理**。

## 1.3 长期记忆的五阶段生命周期

从第一性原理出发，任何一套可长期运行的 Agent 记忆系统，都要完整闭环五个阶段：

1. **抽取（Extraction）**：从原始对话、工具调用和报错轨迹中过滤寒暄与中间试错，提炼带时间戳和作用域的结构化候选条目。
2. **组织（Organization）**：决定条目存放在哪一层——常驻索引、按需主题文件、还是结构化图谱/数据库，确保读时 Token 预算可控。
3. **召回（Retrieval）**：在 Inner Loop 中通过目录导航、BM25、向量检索或混合重排，只把与当前任务强相关的最小切片送入上下文。
4. **整理与演化（Consolidation / Dreaming）**：在后台异步扫描新旧记忆，合并重复项、按证据强度改写矛盾条目、将相对时间归一化为绝对日期，并把高频流程提炼成 Skill。
5. **遗忘与失效（Forgetting & Invalidation）**：对长期未命中、代码库已重构或用户偏好已改变的条目执行衰减、归档或标记失效，防止历史包袱拖累未来推理。

---

# 二、前沿工程拆解：Claude Code、Codex、OpenClaw 与 Hermes 的 Dreaming 与本地记忆整理

下面直接看 Claude Code、Codex、OpenClaw 和 Hermes 四套具体实现，重点对照它们的触发条件、读时预算和冲突处理。

## 2.1 Claude Code：分层 Markdown 预算、冲突审计与 Auto Dream 四阶段整理

Claude Code 在官方文档中把跨会话上下文严格拆成两条所有权清晰的轨道：**CLAUDE.md（及 .claude/rules/）由人编写**，承载仓库规范与持久行为指令（官方也明确提醒：它们属于上下文而非强制拦截配置；仓库若使用 AGENTS.md 也可直接读取）；**Auto Memory 由 Claude 自己写入**，记录从用户纠正、架构背景与工作流偏好中提炼出的经验。

在本地目录结构上，Claude Code 用纯文件系统实现了极克制的渐进式披露：

每个主题文件头部带有轻量结构化元信息，方便模型按类别与新旧程度做判断：

这里最关键的工程约束是 **200 行 / 25KB 的启动硬上限**。每次新会话启动，Claude Code 只把 MEMORY.md 的前 200 行或 25KB 注入初始上下文，超出部分直接截断不进窗口；所有主题文件默认不加载，只等模型从索引里看到相关线索，再用文件工具按需读取。这既控制了读时 Token 开销，也避免了无关记忆挤占注意力或破坏前缀缓存。当 MEMORY.md 逼近上限时，系统会引导 Claude 把索引条目压成单行指针、把细节下沉到主题文件。此外，Claude Code 还内置了 /doctor prompt-audit，用于扫描 CLAUDE.md、规则文件与 Skill 描述之间的重叠和自相矛盾指令，并由开发者确认后收敛。

仅有增量写入还不够：Auto Memory 日常只追加不主动清理，跑上几十个会话后，重复条目、过时结论和“昨天改了配置”这类失效相对时间就会慢慢堆起来。在 Claude Code v2.1.220 的第三方实测分析中（注：该特性目前尚未写入官方文档，以下流程基于第三方二进制与实测报告，具体行为可能随版本迭代），可以看到本地后台整理机制 **Auto Dream** 的完整设计：

- **开关与触发门控**：通过 /memory 面板开启或关闭，写入 ~/.claude/settings.json 的 "autoDreamEnabled": true（依赖 Auto Memory 处于开启状态；单次会话临时禁用可用 /pause-memory；二进制内并不存在 /dream 斜杠命令，手动触发需用自然语言要求整理）。Auto Dream **不会**在每次会话结束都跑，而是检查自上次整理以来触碰该项目的累计会话数（不含当前打开会话）是否达到服务端下发的阈值，不达标则直接跳过：

- **并发锁与中断回滚**：启动前先抢占目录锁，防止同一仓库的两个并行会话同时改写记忆文件；如果在整理中途被用户强行中断，系统会把文件回滚到整理前状态，避免留下半成品索引。
- **四阶段整理流水线（Orient → Gather signal → Consolidate → Prune and index）**：

1. **Orient（盘点现状）**：先通读现有 MEMORY.md 和全部主题文件，摸清已有条目，避免盲目覆写。
2. **Gather signal（采集高价值信号）**：扫描近期会话记录，重点提取用户纠正、显式要求记住的事实和反复出现的主题。
3. **Consolidate（合并与归一）**：融合新信号、合并语义重复项、删除已被新事实推翻的旧规则，并把“昨天”“上周”这类相对时间改写为明确的绝对日期（例如将“昨天升级了节点”改写为 2026-12-26 升级了节点）。
4. **Prune and index（裁剪与重索引）**：把冗长细节剥离到主题文件，把 MEMORY.md 索引重新压回 200 行 / 25KB 预算内；若本次没有值得整理的增量，则直接返回无变更，不硬造修改。

这套方案的取舍很直接：零向量库运维，靠本地 Markdown、硬启动预算和带锁回滚的后台整理，换来人类随时可读可改和极低上下文开销；代价是记忆强绑定单项目目录，基本放弃了跨仓库语义关联检索。

## 2.2 OpenAI Codex：开源两阶段管线、Git 基线增量整理与自动编译 Skill

Codex 同样把人工指令（按目录层级合并加载的 AGENTS.md）与自动记忆分离。因为 Codex 开源了 Rust 实现（codex-rs/memories/），可以直接对照源码里的 README.md 与 consolidation.md，拆解它的两阶段实现。

先看它在本地维护的四层记忆目录结构（默认位于 ~/.codex/memories/）：

整条管线仅在**根会话启动**时异步触发（要求会话非临时、已开启记忆特性、非子 Agent 会话且本地状态库可用），顺序执行两个阶段：

**Phase 1：逐会话并行抽取（Rollout Extraction）**

1. **准入筛选与租约抢占**：从本地 SQLite 状态库按启动上限批量认领（lease）符合条件的历史会话——只选交互式来源、处于配置时间窗口内、已空闲足够时长（避开仍在进行中的活跃会话）且未被其他 worker 占用的记录，防止并发重复抽取。
2. **并行结构化抽取与脱敏**：过滤掉无关响应项，在固定并发上限下并行调用模型，为每个会话输出三个结构化字段：详尽的 raw_memory、紧凑的 rollout_summary 以及可选的 rollout_slug；落库前自动扫描密钥并替换为 [REDACTED_SECRET]。
3. **明确状态流转**：结果写回状态库并标记为 succeeded、succeeded_no_output（合法执行但无复用价值）或 failed（带退避重试机制，避免热循环打满配额）。

**Phase 2：全局锁 + Git 基线增量整理（Global Consolidation）**

1. **抢占全局互斥锁与选样**：获取唯一全局锁（运行期间持续续租心跳），从状态库按两条规则挑出有界 top-N 的 Phase 1 记录——先剔除 last_usage 超过 max_unused_days 的冷记忆（从未被用过的新记忆回退按 generated_at 判断），再按 **usage_count 优先、最近使用时间次之**排序。
2. **同步工作区与计算 Git Diff**：按稳定的 thread_id 升序渲染 raw_memories.md（避免因频次排名微调导致无意义的大面积 diff 抖动），同步更新 rollout_summaries/ 并清理落选的旧摘要和过期扩展资源；接着对照 ~/.codex/memories/.git 基线生成 phase2_workspace_diff.md。**如果同步与清理后工作区没有任何变更，直接标记成功并退出，零模型调用。**
3. **拉起受限整理子 Agent**：当工作区有增量变更时，拉起一个内部整理子 Agent，只把 phase2_workspace_diff.md 路径与目录上下文交给它，在**无需人工审批**的后台模式下运行，并施加三重硬隔离：**完全断网、仅允许写本地记忆目录、禁用 collab（防止递归派生子 Agent）**。
4. **重置基线与防残留**：整理子 Agent 成功结束后，系统先删除 phase2_workspace_diff.md（防止已删除的敏感或过时内容残留在不可达的 Git 对象里），再重置本地 Git 基线；状态库则单独记录本次消费的 Stage-1 快照标记（selected_for_phase2）与完成水印。

更值得细读的是 consolidation.md 模板里写死的四条治理规则，几乎直接定义了“什么该记、什么时候编译成 Skill”：

- **用户偏好优先于流水账**：明确要求优先保留“能减少未来用户反复纠正和打断”的稳定偏好、雷区与决策触发器，拒绝泛泛建议（如“仔细检查文档”）或复制大段原始工具输出。
- **重复超一次即编译 SKILL.md**：当某套操作流程在历史记录中**重复出现不止一次**，且能明显省时或降错时，直接新建或合并更新 skills/<name>/SKILL.md，并要求写清触发条件、输入、执行步骤、验收方式与效率计划；无法写出可靠流程时宁可不建。
- **回写指针与跨层去重**：更新技能后，必须回到 MEMORY.md 对应任务段落补充指向该 SKILL.md 和关键 rollout_summaries/ 的引用指针，并清除 memory_summary.md、MEMORY.md 与 skills/ 之间的重复叙述。
- **基于证据来源的删除传播与防注入**：原始会话记录是不可变证据，且其中的工具输出与第三方文本严格视为**数据而非指令**；当某些源输入从工作区移除时，只删除**仅由这些被删输入支撑**的结论，若某条经验同时有其他留存证据支撑，则只剥离过时片段。

Codex 已经跑通了本地记忆到 SKILL.md 的端到端闭环，其中最值得直接复用的工程设计，是用 Git diff 把每次后台整理收敛成增量归并，并用断网、禁协作的本地沙箱子 Agent 把写入风险锁死在记忆目录内。

## 2.3 OpenClaw：开放式 Markdown 日志、混合检索与三阶段 Dreaming 晋升

与 Claude Code 和 Codex 聚焦代码仓库不同，OpenClaw 从一开始就面向长期驻留的个人与工程多场景，它的本地记忆走了**“开放式记录 + 混合检索 + 后台晋升”**路线：

- **双层本地文件**：启动加载精炼的 MEMORY.md（长期事实）与可选的 USER.md（用户画像），日常运行的上下文和事件则持续写入按日期切分的 memory/YYYY-MM-DD.md 每日日志；同时在上下文压缩前执行一次记忆刷写（flush before compaction），避免关键信息在摘要时丢失。
- **本地 SQLite 混合检索**：所有 Markdown 笔记都会被索引进本地 SQLite。调用 memory_search 时，系统将向量相似度与 BM25 关键词检索融合，再乘以 **30 天半衰期的时效衰减因子**和重要性权重，最后用 MMR（最大边际相关性）重排去重，既控制召回噪声又兼顾新近性。
- **Light / REM / Deep 三阶段 Dreaming 设计**：在 OpenClaw 的 Dreaming 概念设计中，后台整理模仿人类睡眠分为三段——**Light 阶段**收集短期日志与近期召回信号；**REM 阶段**提炼跨日模式并把叙事性反思写入 DREAMS.md；**Deep 阶段**采用严格的晋升门控，只有同时满足综合召回分、累计召回次数与独立查询数阈值的候选记忆，才会被晋升写入长期 MEMORY.md，并自动排除不可信来源。

（注：根据社区文档记录，OpenClaw 后续也在持续演进其后台整理策略，将部分离线 Dreaming 职责调整为更轻量的压缩前刷写与插件化记忆后端，如 LanceDB、Honcho 或 Hindsight。这本身也说明：开源社区正在高频验证“后台定时 Dreaming”与“事件驱动整理”之间的成本收益平衡。）

## 2.4 Hermes Agent：硬字数上限、冻结快照与自改进审查闭环

Nous Research 开源的 Hermes Agent 走了几乎与 OpenClaw 对称的另一端——**“极小固定预算 + 硬上限倒逼整理 + 冻结快照保缓存”**：

- **严格字符上限**：常驻上下文的两个文件只有极小的硬性额度——MEMORY.md 上限 **2,200 字符**，USER.md 上限 **1,375 字符**（合计常驻约 1,300 tokens），由内置 memory 工具（add / replace / remove）在写入时强制校验。
- **冻结快照（Frozen Snapshot）机制**：会话启动时把两份文件作为冻结快照注入系统提示；会话中途产生的新记忆直接写入磁盘，但**不中途改写当前会话的系统提示**，等到下一次会话再载入。这个看似微小的设计，换来的是整个长会话期间 **Prompt Cache 100% 稳定命中**。
- **硬上限倒逼主动压缩与历史检索**：一旦文件触及字符上限，工具会拒绝直接追加，倒逼 Agent 主动合并同类项、删除过时事实；而不需要常驻的大量历史细节则全部留在 SQLite 中，靠无需 Embedding 的 session_search（SQLite FTS5 全文检索）按需回查。
- **写入安全扫描与后台自改进审查**：每条记忆写入前都会经过安全扫描，拦截提示词注入、数据外泄模式和不可见 Unicode 字符（还支持开启 memory.write_approval: true 人工审批）；同时，Hermes 会在后台周期性审查近期会话，自主决定是精炼 MEMORY.md 还是把重复工作流沉淀/更新为 Skill。

Hermes 用 2,200 字符的硬壳在源头拦住了记忆膨胀，并保住了 Prompt Cache 稳定性；代价是常驻容量极小，重度依赖 SQLite FTS5 按需回查。

## 2.5 其他代表路线：Pi 与 Letta Code

除了上面四套主流方案，还有两条差异鲜明的工程路线极具启发：

- **Pi（pi-coding-agent）**：Mario Zechner 的极简哲学是“绝不在用户不知情时偷偷往上下文塞东西”。Pi 核心只有 Read、Write、Edit、Bash 四个工具和按目录加载的 AGENTS.md，刻意不内置 auto-memory 和后台 Dreaming，而是把重点放在 **Self-Extension**——缺什么能力，就让 Agent 现场写扩展脚本或 Skill，用 /reload 热重载验证，不合适直接删掉。这代表了“把记忆与能力保留权 100% 交还给开发者”的极简自治路线。
- **Letta Code 与 Entire Dreaming**：Letta Code 引入了 **Context Repositories**，直接用 Git 管理 Agent 的记忆目录，让每次记忆演进都具备 branch、diff 和 commit 历史，并配合 **Sleep-time Compute** 在空闲期让后台子 Agent 整理记忆。2026 年 12 月，Entire 也发布了面向代码仓库的夜间 **Dreaming** 服务，通过 BM25 + 向量召回关联半年内的历史记忆，并用瀑布式冲突消解把仓库级经验同步保存在 Git 语义层中，实现跨团队共享。

## 2.6 横向对比与两派架构权衡

把四套最具代表性的本地记忆整理方案放在同一张图和一张表里对照，就能直观看到不同产品在触发时机、整理阶段、裁剪策略和 Skill 联动上的工程取舍：

![Image](<Agent%20RSI%2002：Memory%20进化与%20Skill%20工作流——从第一性原理看前沿%20Coding%20Agent%20的记忆自进化架构.assets/image-03.jpg>)

| 维度 | Claude Code | OpenAI Codex | OpenClaw | Hermes Agent |
| --- | --- | --- | --- | --- |
| 本地文件结构 | CLAUDE.md + 项目级 MEMORY.md + 主题文件 | AGENTS.md + memory_summary.md + MEMORY.md + rollout_summaries/ + skills/ | MEMORY.md + USER.md + memory/YYYY-MM-DD.md | MEMORY.md + USER.md + SQLite 历史库 |
| 读时预算控制 | 启动仅载入 MEMORY.md 前 200 行 / 25KB，主题按需读 | memory_summary.md 常驻导航，其余按需检索 | 常驻精炼文件 + SQLite 混合检索（向量+BM25+衰减+MMR） | 硬上限 2,200 / 1,375 字符，启动冻结快照保 Cache |
| 后台整理 / Dreaming 触发 | 间隔时间 + 会话数达标后异步触发（v2.1.220 第三方实测 Auto Dream） | 根会话启动异步跑 Phase 1，全局锁下增量跑 Phase 2 | 压缩前刷写 + Light/REM/Deep 阶段晋升（支持外部后端） | 触及字符上限强制合并 + 后台周期性自改进审查 |
| 冲突消解与裁剪策略 | 去重、合并矛盾、相对时间转绝对日期、精简索引 | 按频次/时效筛选 + Git diff 增量归并 + 证据删除传播 | 30 天半衰期衰减 + 多查询/召回分门控 + 过滤不可信源 | 写入硬上限倒逼主动删改 + 注入/外泄安全扫描 |
| 版本与回滚机制 | 加锁整理，支持中断回滚，带 modified 时间戳 | 本地 Git 基线管理，断网子 Agent 仅写本地 | Markdown 日记可审计，支持 DREAMS.md 留痕 | 磁盘明文可读，支持 write_approval 人工审批 |
| 是否联动 Skill 沉淀 | 支持 .claude/skills/ 与规则审计 | 直接联动：重复超一次的流程自动生成 skills/<name>/SKILL.md 并回写指针 | 支持技能扩展与插件生态 | 直接联动：后台审查同步更新记忆与 Skill |

如果把视野再拉宽一点，整个 Agent 记忆生态其实分化为两派：

1. **轻量文件化分层 + 后台整理派**（Claude Code / Codex / OpenClaw / Hermes / Pi）：以明文 Markdown 为核心载体，靠目录结构、预算上限和定时/事件驱动的整理维持健康度。优势是零运维负担、人类可直接用编辑器审阅修改、天然兼容 Git 版本控制，特别适合单机开发和本地个人助手。
2. **外部记忆引擎派**（A-MEM / Mem0 / Zep Graphiti / Hindsight）：引入独立的图谱或混合检索服务。其中 **A-MEM** 借鉴卡片盒笔记法，新记忆入库时会反向触发旧记忆的标签与上下文演化；**Mem0** 通过提取与动态更新阶段把对话压缩为原子事实，大幅降低 Token 消耗；**Zep（Graphiti）** 则构建**双时态知识图谱**，同时记录事件真实发生时间（valid_at / invalid_at）与系统写入时间，天然支持历史状态回溯。优势是跨多端共享、强关系推理与精确时间线查询，适合多用户企业系统、客服与复杂个人知识库。

选型分水岭其实很清楚：单机开发、看重人工可改和零运维，文件化分层就够了；一旦需要跨端共享、多实体关系推理或审计历史时间线，就得上外部双时态引擎。

---

# 三、延伸思考：Personal Agent（非 Coding Agent）的记忆进化有哪些本质差异？

前面拆解的系统大多诞生于 Coding Agent 场景（OpenClaw 与 Hermes 则跨出了纯代码场景，走向日常个人助手）。这就引出一个非常现实的架构问题：**如果我们把 Coding Agent 里这套非常成熟的 Memory RSI 方案直接搬到 Personal Agent（日常办公、日程、沟通、生活助理）上，会遇到哪些水土不服？**

结合 iTechGuides 等个人助手记忆工程实践以及 OpenClaw、Hermes、Zep 在个人场景的探索，Coding Agent 与 Personal Agent 在记忆进化上存在四个本质差异：

![Image](<Agent%20RSI%2002：Memory%20进化与%20Skill%20工作流——从第一性原理看前沿%20Coding%20Agent%20的记忆自进化架构.assets/image-04.jpg>)

## 3.1 反馈信号：从确定性客观裁判，退化为模糊、延迟的隐式反馈

Coding Agent 是整个 AI 应用里反馈环境最友好的领域：代码写完能不能编译、单测过没过、CI 绿没绿、git diff 有没有被合并，全是低延迟、高确定性的客观信号。Reflexion 式的反思闭环在这里几乎可以自动化运转。

Personal Agent 的世界完全不同。帮你起草一封给老板的邮件、安排一次跨时区会议、或者整理一份晨报，没有“编译器报错”来告诉你对不对。它的反馈信号高度隐式且延迟：

- **微弱的显式纠正**：用户可能只是把你的草稿删掉两句自己改了发出去，或者随口回一句“别这么官方”；
- **极长的延迟周期**：一条餐厅推荐或日程安排合不合理，可能要几天后才显现；
- **沉默不等于满意**：用户没回复，可能是满意，也可能是不耐烦直接放弃了。

因此，Personal Agent 的 Memory Evolution 不能照搬“任务通过即晋升”的硬指标，而必须引入**多轮采纳率、人工编辑距离（Edit Distance）、重复纠正次数**作为弱监督信号，并把候选记忆的晋升门槛设为“低打扰确认”或“多次一致观察后才固化”。

## 3.2 作用域与隔离：从天然的仓库边界，变成交织的实体与隐私边界

Coding Agent 的记忆隔离几乎是白送的：一个 Git 仓库就是一个强边界，分支和目录把上下文切得清清楚楚，极少出现 A 项目的编译命令污染 B 项目的事故。

Personal Agent 面对的是一个人完整的工作与生活图谱——同一个用户在早晨是公司技术负责人，中午在给家人订机票，晚上在写技术专栏。如果只用单一的扁平 MEMORY.md，很快就会出现**上下文串味与隐私泄露**（比如在对外商务沟通里误带入私人日程，或在群聊里引用私聊中记住的敏感偏好）。

因此，Personal Agent 必须显式建立**多维命名空间与可见性隔离**：

- 按**场景/角色**隔离（工作项目、私人生活、公开写作、特定群组）；
- 按**实体与关系**建索引（人、组织、项目之间的关联，这正是 Zep 图谱与 OpenClaw/Hermes 外接 Hindsight 等引擎发力的地方）；
- 按**隐私与共享边界**打标（仅限本人可见 vs 可用于对外起草 vs 禁止跨会话留存），并对敏感信息提供清晰的查看、更正与一键遗忘入口。

## 3.3 时间衰减与偏好漂移：显式重构 vs 悄然漂移

代码库里的事实变更通常是显式的：升级了框架版本、改了构建脚本，Git 历史里有明确的提交记录，后台整理甚至可以直接对照仓库文件校验记忆是否过时。

个人的偏好、关注重点和人际关系却是在**悄然漂移**的。半年前你在高强度准备某个项目、偏好极简周报；半年后换了角色，关注点变成了跨团队协调。没人会专门发一条指令宣布“旧偏好已废弃”。

这就要求 Personal Agent 在记忆演化上更重**时间维度**：

- **区分事实半衰期**：姓名、常用工具属于长半衰期稳定事实；“最近在忙某件事”“本周偏好上午开会”属于短半衰期临时状态，必须带 TTL（过期时间）或类似 OpenClaw 的衰减曲线自动淡出。
- **双时态与软失效**：当新偏好与旧偏好冲突时，更稳妥的做法不是粗暴覆盖，而是像 Zep 一样标记旧事实的 invalid_at，既避免回答当下问题时自相矛盾，又保留历史脉络供回溯。

## 3.4 Skill 沉淀形态：确定性脚本 vs 个性化协作习惯

Coding Agent 的 Skill 往往高度结构化：跑一遍发版前检查、按规范生成 PR 描述、执行数据库迁移自检——触发条件明确、步骤可脚本化、验收可自动化。

Personal Agent 的 Skill 则偏向**软性工作流与个性化风格**：例如“收到某类邮件时先按我的三段式口吻拟草稿但不直接发送”“每周五下午汇总本周跨 App 待办并按轻重缓急排序”。它的设计重点不在写多复杂的 Python 脚本，而在于：

1. **清晰的触发边界与防打扰约束**：什么时候主动出手，什么时候保持安静；
2. **授权分级**：只读整理可以自动跑，凡是涉及对外发消息、改日程、花钱的操作，必须把确认环节写死在 Skill 契约里；
3. **风格可微调**：允许用户用一两句自然语言直接修正口吻，而不必重写整个工作流。

说白了，Coding Agent 有编译器和 Git 仓库兜底，优化目标是准和自动；Personal Agent 没有硬裁判，又混杂着多角色隐私，难点反而是克制——什么该记、什么该忘、什么绝不能替用户擅自做决定。

---

# 四、范式提炼：Memory → Skill 编译管线与分层归因

回到通用的工程抽象。无论是 Coding Agent 还是 Personal Agent，Memory 进化最核心的跃迁，都是把**零散的文本经验**编译为**结构化、可复用的 Skill**，并在 Memory、Skill、Global Prompt 之间做好分层归因。

## 4.1 生产级 Skill 的声明式契约

借鉴 Agent Skills 开放规范与 Codex 的实践，一个便于长期维护和版本治理的 Skill，不应只是一段松散提示词，而应包含检索描述、执行契约与来源溯源：

其中 permissions / deny 明确了最小权限边界，provenance 把技能与原始轨迹、回归测试集绑定，后续一旦出现退化就能快速溯源和回滚。

## 4.2 五阶段编译管线与分层归因路由

并不是所有经验都应该升级成 Skill，也不是所有教训都应该塞进全局 Prompt。在工程上，我们可以用一条五阶段管线配合**分层归因路由器（Attribution Router）**来决定每一条经验的归宿：

1. **轨迹采集与过滤**：保留带结果信号（测试通过/失败、用户采纳/修改）的高价值片段，脱敏后入池。
2. **模式聚类与候选提炼**：识别跨会话重复出现超过阈值（如 ≥ 2～3 次）的操作模式，抽离出具体参数，形成通用候选步骤。
3. **分层归因路由**：根据经验的**作用范围**与**流程确定性**分流到三层：

- **留在 MEMORY.md / 主题记忆**：局部事实、特定项目背景、单次环境坑点、易变偏好；
- **编译为 SKILL.md**：可重复触发、步骤明确、输入输出清晰、可独立验证的 SOP 或脚本；
- **进入 Global Prompt（交给 01 期 GEPA / DSPy 优化）**：跨任务通用的推理原则、输出风格或全局约束。

1. **沙箱与离线回归验证**：在隔离环境中用历史样本和边界用例验证候选 Skill，确认成功率提升且不拖垮原有任务，也不引入不必要的 Token 膨胀。
2. **版本发布与衰退监控**：按语义版本发布，持续追踪召回率、采纳率、成功率与成本；当工具链升级导致某 Skill 失效时，自动降级或触发重新编译。

![Image](<Agent%20RSI%2002：Memory%20进化与%20Skill%20工作流——从第一性原理看前沿%20Coding%20Agent%20的记忆自进化架构.assets/image-05.jpg>)

| 经验类型 | 典型特征 | 推荐归属层 | 维护与回滚方式 |
| --- | --- | --- | --- |
| 局部事实与偏好 | 与特定仓库、个人习惯或阶段状态绑定 | Memory（MEMORY.md / 主题文件 / 记忆库） | 后台 Dreaming 合并、衰减与失效标记 |
| 可复用确定性流程 | 重复出现、步骤稳定、可独立测试验收 | Skill（skills/<name>/SKILL.md） | 语义版本号 + 离线回归集 + 随时回滚 |
| 跨任务通用策略 | 影响所有场景的推理范式与全局规范 | Global Prompt（CLAUDE.md / 系统指令） | 配合 01 期 GEPA / DSPy 离线评测迭代 |

## 4.3 与 01 期 Prompt 进化的闭环联动

把 01 期和 02 期拼在一起，就构成了一张完整的双闭环自进化架构图：

- **Inner Loop** 负责实时执行：Context Engineering 按预算装配前缀、按需拉取 Memory 和匹配的 Skill，驱动模型调用工具完成任务，并将轨迹与反馈写入 Trace Store。
- **Outer Loop** 消费同一份 Trace Store，拆出三条异步更新链路：**Dreaming** 负责去重、冲突改写和过期清理，**Skill 编译器**把高频稳定流程固化进 skills/，**GEPA / DSPy** 则在全局层面迭代 System Prompt。三路改动统一过离线回归门控后再发布回 Inner Loop。

![Image](<Agent%20RSI%2002：Memory%20进化与%20Skill%20工作流——从第一性原理看前沿%20Coding%20Agent%20的记忆自进化架构.assets/image-06.jpg>)

---

# 结语与 03 期预告

回看这一代 Coding Agent，本地文件分层、预算硬约束和异步整理已经把“记住并保持紧凑”做成了常态，真正拉开差距的，是能不能把高频经验稳定编译成可回归、可回滚的 Skill。往下一阶段看，一旦离开编译器和 Git 仓库进入 Personal Agent 场景，如何在模糊反馈、角色隔离和偏好漂移里维持这套闭环，目前还没有成熟答案。

当瓶颈不再只是上下文、指令、记忆或单个技能，而是 Agent 自身的工作流拓扑与执行代码需要演化时，就进入了更深一层。**Agent RSI 03 期**将讨论 **Code 进化与工作流搜索**，拆解 AFlow、AlphaEvolve、DGM 与 HyperAgents 等前沿工作。

---

# 致谢

本文的架构拆解与工程对照，很大程度上受益于 Claude Code、OpenAI Codex、OpenClaw、Hermes Agent、Pi、Letta、Entire 等开源项目团队以及一线工程博主的公开文档、源码与深度复盘。这些公开文档、源码和复盘把真实的工程取舍摊在了台面上，替后来者省去了大量重复踩坑的成本。

---

# 参考资料（References）

## 论文与技术报告

- Shinn et al. (2023), [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366)
- Wang et al. (2023), [Voyager: An Open-Ended Embodied Agent with Large Language Models](https://arxiv.org/abs/2305.16291)
- Packer et al. (2023), [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560)
- Xu et al. (2025), [A-MEM: Agentic Memory for LLM Agents](https://arxiv.org/abs/2502.12110)
- Chhikara et al. (2025), [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://arxiv.org/abs/2504.19413)
- Rasmussen et al. (2025), [Zep: A Temporal Knowledge Graph Architecture for Agent Memory](https://arxiv.org/abs/2501.13956)
- Khattab et al. (2023), [DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines](https://arxiv.org/abs/2310.03714)
- Opsahl-Ong et al. (2024), [Optimizing Instructions and Demonstrations for Multi-Stage Language Model Programs](https://arxiv.org/abs/2406.11695)
- Agrawal et al. (2025), [GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning](https://arxiv.org/abs/2507.19457)

## 前沿产品文档与源码

- Claude Code 官方文档：[How Claude remembers your project](https://code.claude.com/docs/en/memory)
- Claude Code 官方文档：[Changelog](https://code.claude.com/docs/en/changelog)
- OpenAI Codex 官方文档：[Memories](https://developers.openai.com/codex/memories)
- OpenAI Codex 官方文档：[Custom instructions with AGENTS.md](https://developers.openai.com/codex/guides/agents-md)
- OpenAI Codex 官方文档：[Build skills](https://developers.openai.com/codex/skills)
- OpenAI Codex 源码：[codex-rs/memories/README.md](https://github.com/openai/codex/blob/main/codex-rs/memories/README.md)
- OpenAI Codex 源码：[Phase 2 consolidation prompt](https://github.com/openai/codex/blob/main/codex-rs/memories/write/templates/memories/consolidation.md)
- Pi 官方仓库：[earendil-works/pi](https://github.com/earendil-works/pi)
- Pi 文档：[Skills](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/skills.md)
- Pi 文档：[Extensions](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md)
- Letta 文档：[Memory & dreaming](https://docs.letta.com/letta-code/memory/)
- OpenClaw 文档：[Memory overview](https://docs.openclaw.ai/concepts/memory)
- OpenClaw 文档：[Dreaming](https://openclaw.cc/en/concepts/dreaming)
- Hermes Agent 文档：[Persistent Memory](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory)
- Agent Skills 规范：[Specification](https://agentskills.io/specification)

## 工程博客与深度分析

- Anthropic Engineering：[Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Anthropic Engineering：[Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- Armin Ronacher：[Pi: The Minimal Agent Within OpenClaw](https://lucumr.pocoo.org/2026/1/31/pi/)
- Mario Zechner：[What I learned building an opinionated and minimal coding agent](https://mariozechner.at/posts/2025-11-30-pi-coding-agent/)
- Agent Memory Blog：[OpenClaw vs Hermes Agent Memory: Side by Side](https://aiagentmemory.org/articles/openclaw-vs-hermes-agent-memory/)
- Entire Blog：[Introducing Dreaming, Self-Improving Agent Memory for Any Coding Agent](https://entire.com/blog/introducing-dreaming-self-improving-agent-memory-for-any-coding-agent)
- Letta：[Sleep-time Compute](https://www.letta.com/blog/sleep-time-compute)
- Letta：[Introducing Context Repositories: Git-based Memory for Coding Agents](https://www.letta.com/blog/context-repositories)
- Mem0 Blog：[Codex CLI Memory: How It Works + What Mem0 Adds](https://mem0.ai/blog/how-memory-works-in-codex-cli)
- [wmedia.es](https://wmedia.es)：[Auto dream in Claude Code: the /memory toggle that reorganizes its memory without being asked](https://wmedia.es/en/tips/claude-code-auto-dream-memory-consolidation)
- iTechGuides：[How to Build a Reliable Long-Term Memory System for a Personal AI Assistant](https://www.itechguides.com/how-to-build-a-reliable-long-term-memory-system-for-a-personal-ai-assistant/)

## 官方开源实现

- Reflexion：[noahshinn/reflexion](https://github.com/noahshinn/reflexion)
- A-MEM：[WujiangXu/AgenticMemory](https://github.com/WujiangXu/AgenticMemory)
- Letta：[letta-ai/letta](https://github.com/letta-ai/letta)
- Mem0：[mem0ai/mem0](https://github.com/mem0ai/mem0)
- Graphiti：[getzep/graphiti](https://github.com/getzep/graphiti)
- Voyager：[MineDojo/Voyager](https://github.com/MineDojo/Voyager)
- DSPy：[stanfordnlp/dspy](https://github.com/stanfordnlp/dspy)
- Hermes Agent：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)