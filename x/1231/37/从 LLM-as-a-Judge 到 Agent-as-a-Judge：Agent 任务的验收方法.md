---
author: "我喜欢秋天"
handle: "@FishWoWaterA"
source: "https://x.com/FishWoWaterA/status/2138294087640043863"
date: 2026-12-30T15:20:12.000Z
type: article
likes: 182
reposts: 30
replies: 9
bookmarks: 211
views: 11886
---
# 从 LLM-as-a-Judge 到 Agent-as-a-Judge：Agent 任务的验收方法

*By 我喜欢秋天 (@FishWoWaterA)*

![Banner](<从%20LLM-as-a-Judge%20到%20Agent-as-a-Judge：Agent%20任务的验收方法.assets/image-01.png>)

在 agent 系统中，任务是否完成通常由 agent 自己报告，但这份报告未必可靠。[ThinkingBox](https://arxiv.org/html/2608.19741) 让 12 个模型执行会改变系统状态的任务，再用程序核对最终状态，共有 79,853 次运行没有通过。其中约 85% 从表面看是正常结束的，agent 给出了回复，也声明了任务完成。约 67% 不仅正常结束，中途调用过写操作，最后一次工具返回也没有报错。

这类失败很难从 agent 的汇报里发现，因此 agent loop 需要一个独立的验收环节。常见的做法是引入另一个模型作为 judge，具体有两种形式：**LLM-as-a-Judge** 根据已有的材料下结论，**Agent-as-a-Judge** 会调用工具自行查证。

本文面向 harness 和 agent 工程师，讨论这两种方式各自适合什么场景、怎样接入 loop，以及怎样校准。我的主要看法是，设计 judge 时应当先确定**它能看到哪些信息，这些信息由谁提供**，然后再考虑选用哪个模型。

![Image](<从%20LLM-as-a-Judge%20到%20Agent-as-a-Judge：Agent%20任务的验收方法.assets/image-02.jpg>)

*图 1：四个现有功能在验收时能看到的范围。*

---

# 1. 现有的三种验收方式

第一种是由执行任务的 agent 自己验收。Codex 的 Goals 可以让 agent 围绕一个目标持续工作。每次继续时，系统会注入一段[续跑提示词](https://github.com/openai/codex/blob/main/codex-rs/ext/goal/templates/goals/continuation.md)，要求 agent 把目标拆成具体的要求，逐条找出能够证明它已完成的证据，不确定的一律算没有完成。

这段提示词写得相当严格，不过最后把目标标记为完成的，仍然是执行任务的 agent。

第二种是由另一个模型阅读记录后判断。Claude Code 的 [/goal](https://code.claude.com/docs/en/goal) 采用的就是这种方式。用户写下完成条件，Claude 每结束一轮，系统就把条件和到目前为止的对话交给一个小模型，由它判断是已经达成、尚未达成，还是不可能达成。

这个小模型不能运行命令，也不能读文件。官方文档因此建议，完成条件要写成 Claude 自己的输出能够证明的形式。这就是典型的 LLM-as-a-Judge。

第三种是启动另一个 agent 去查证。Claude Code 的 [agent hook](https://code.claude.com/docs/en/hooks#agent-based-hooks) 会启动一个 subagent，最多运行 50 轮，可以读文件、搜代码，也可以执行预先允许的命令，查完再决定是否放行。这项功能目前还是实验性质。

Claude Managed Agents 的 [Outcomes](https://platform.claude.com/docs/en/managed-agents/define-outcomes) 是更完整的产品形态。用户提供一份评分标准，每当 agent 交出结果，系统就启动一个上下文独立的 grader 逐条检查，不合格则退回修改。默认最多 3 轮，上限 20 轮。

LLM judge 与 agent judge 的区别，在于**能不能自己获取新的信息**，和调用几次模型没有关系。把一份记录切成十段，让模型分别打分再汇总，仍然是 LLM-as-a-Judge，因为它看到的始终是别人给的材料。

这三种方式里，我最不放心的是第一种。执行任务的 agent 不应该负责验收。它的上下文里装满了自己的推理过程，让它回头判断这些推理对不对，很容易顺着原来的思路走下去。Anthropic 在一篇[讲长任务 harness 的文章](https://www.anthropic.com/engineering/harness-design-long-running-apps)里也提到，agent 评价自己的产出时往往偏向称赞，单独调出一个严格的 evaluator，要比让生成者学会自我批评容易得多。

---

# 2. LLM-as-a-Judge：依据现有材料判断

2023 年的 [MT-Bench 论文](https://arxiv.org/html/2306.05685)让 LLM judge 比较两段回答哪个更好。在首轮对话上，GPT-4 与人类专家的一致率是 85%，专家之间是 81%。这组数字只统计双方都分出胜负的题目，算上平局后分别是 66% 和 63%。两种算法下，judge 都与单个专家接近。

在这类任务里，需要的信息基本都写在问题和回答中，正适合 LLM judge。使用时主要留意两种偏差：

- **位置偏差**，即判断受到回答先后顺序的影响。今年 6 月的一项[评测](https://arxiv.org/html/2606.19544v1)覆盖 21 个模型，偏差从 0.2 到 19.2 个百分点不等。偏差最大的 Qwen 3 8B，重复判断的一致率却有 99.2%，可见只靠多跑几遍，发现不了这类问题。
- **自我偏好**，即对自己的输出更宽松。[另一项研究](https://arxiv.org/html/2604.06996)使用可以由程序核对的评分标准，发现对于实际没有达标的输出，如果出自 judge 自己，被误判为达标的可能性有时会高出 50% 以上。在编程题上，差距最大的 GPT-5 达到了约 20 倍。

![Image](<从%20LLM-as-a-Judge%20到%20Agent-as-a-Judge：Agent%20任务的验收方法.assets/image-03.jpg>)

*图 2：LLM judge 的三类误判。*

这两种偏差都有办法缓解。前者可以交换顺序各判一次，结论冲突时记为平局。要减轻自我偏好，就换一个模型来判，或者让几个模型投票。

用在 agent 上时，更难处理的是 judge 会相信 agent 的说法。[AgentRewardBench](https://arxiv.org/html/2504.08942) 收集了网页 agent 的操作轨迹，请人标注是否成功，再让不同的 judge 来判断。GPT-4o 在能看到页面最终结构的情况下，判为“成功”的轨迹里只有 69.8% 是真的成功，也就是说，大约三成是误判。论文测试的其他几个模型也没有超过 70%。

论文里有一个很典型的例子。用户要求购买一款麦片，agent 找到了商品，加进购物车就停下了。Judge 的结论是，agent 已经找到并购买了这款麦片。作者还展示了 judge 跟着 agent 的错误推理走、把失败判成成功的案例。

换一个更强的模型会有改善，但解决不了根本的问题。如果成功和失败在记录里看起来一样，再强的模型也分不出来。

LLM judge 速度快，成本低，接入也简单，依然值得使用。使用的前提是，在它开始判断之前，需要的信息已经出现在材料里。

以 /goal 为例，它的小模型能读到对话记录，agent 运行测试后，输出就在记录里。如果 agent 没有运行，只说了一句“测试已通过”，judge 能依据的也就只有这句话。所以条件里最好写明要运行哪条命令、看哪个结果：

```text
/goal 修改完成后重新运行 npm test，退出码为 0，
并且与修改前相比没有新增被跳过的测试。
没有运行记录的，一律视为未完成。满 20 轮后停止。
```

这样写之后，judge 核对的是命令留下的记录，agent 的总结只作参考。

---

# 3. Agent-as-a-Judge：自行查证

Agent-as-a-Judge 这个说法出自 2024 年的[同名论文](https://arxiv.org/html/2410.10934)。它会先把标准拆成可以检查的条目，再逐条决定去哪里查，然后读文件、跑命令或者操作界面，最后根据查到的内容判断。

Outcomes 的[官方示例](https://platform.claude.com/cookbook/managed-agents-cma-verify-with-outcome-grader)完整展示了这个过程。任务是写一份带引用的研究简报，评分标准列出了 7 项必须覆盖的内容，并对引用来源作了限制。Grader 除了检查内容，还会逐个打开引用链接，确认页面存在，并且原文支持简报里的说法。前两轮分别退回了两处和一处问题，第三轮全部通过，整个过程不到 13 分钟。

![Image](<从%20LLM-as-a-Judge%20到%20Agent-as-a-Judge：Agent%20任务的验收方法.assets/image-04.png>)

*图 3：Outcomes 官方示例的三轮检查记录。*

链接能不能打开，原文里有没有这句话，只读简报是看不出来的，必须实际访问。这类检查适合交给 agent judge。

下面三组数据都是在同一批题目上，对比只读材料和自行查证的 judge，精确数值见图 4。

- [**DevAI**](https://arxiv.org/html/2410.10934)：判断 AI 生成的项目是否满足各项需求。在 OpenHands 的产出上，只看最终产物时，LLM judge 与专家共识的一致率约为 60%，agent judge 约为 90%，单个专家平均约为 86%。论文还逐项增加了 agent judge 的能力，提升主要来自能够看到项目结构、读取文件，并定位到相关的文件。
- [**AJ-Bench**](https://arxiv.org/html/2604.18240)：同一个模型，关闭或开启工具。GPT-5-mini 和 DeepSeek-V3.2 开启工具后，F1 都提高了 13 分左右。
- [**Agent-as-a-Verifier**](https://arxiv.org/html/2611.34132)：Terminal-Bench 2.1 上每道题有 5 份解答，由 judge 选出一份。同一个模型，只读记录时在 89 道题里选对 74 道，实际执行检查后选对 80 道。不过，另一种换了模型、用 logprob 打分的纯文本方法能选对约 78 道，差距就小多了。

自行查证也有不占优势的时候。[WebDevJudge](https://arxiv.org/html/2510.18560) 让 judge 评价网页应用的质量，再看它与人类判断是否一致。会实际操作页面的 agent 流程和直接打分的 GPT-4.1，一致率都在 61% 左右。作者认为原因可能在于错误的累积：计划可能定得不合适，GUI 操作可能失败，到汇总时这些问题就叠加在了一起。

我的理解是，agent judge 能带来多少提升，要看两件事：**关键信息是不是真的不在材料里，以及它能不能可靠地取到。** 检查数据库里有没有一条记录，两条都满足。评价一个页面好不好看，截图里已经有大部分信息，再让 agent 逐项操作，反而多了几处可能出错的地方。

Agent judge 常被认为太贵。从公开的数据看，费用要分情况，时间上的差距更加明显。

- DevAI 的全部评测，agent judge 和 LLM judge 都花了 30 美元左右。作者的解释是，后者没有挑选上下文的模块，要把大量内容一次塞进去。耗时则是 118 分钟对 11 分钟。
- Agent-as-a-Verifier 验证一条轨迹要几十分钟，而生成这条轨迹只用了大约 3 分钟。
- Anthropic 用 harness 开发一个浏览器音乐制作软件，三轮 QA 合计约 10 美元，占全程费用的 8% 左右。

![Image](<从%20LLM-as-a-Judge%20到%20Agent-as-a-Judge：Agent%20任务的验收方法.assets/image-05.jpg>)

*图 4：LLM judge 与 agent judge 的效果和开销。*

如果 judge 只在任务结束时运行一次，多等几分钟通常可以接受。如果每一步都要等它，整个 loop 就会慢得难以使用。

---

# 4. Judge 应该看到哪些信息

前面讨论的是任务结束后的验收，常见的问题是信息不够。Judge 也可以用在执行之前，决定一个操作能不能放行，这时有些信息反而会干扰判断。

Claude Code 的 auto mode 会在执行操作之前，用一个分类器判断是否放行。按照 Anthropic 3 月公布的[设计](https://www.anthropic.com/engineering/claude-code-auto-mode)，分类器只能看到用户的消息和 agent 的工具调用，有两类内容被刻意去掉：

1. **Agent 自己写的文字。** 它可能为一个危险操作给出很有说服力的理由，把分类器也说服了。
2. **工具返回的结果。** 网页、文件里的恶意内容，正是从这里进入上下文的。

代价也很清楚。看不到工具结果，分类器就无从得知某个 ID 是查询得来的，还是 agent 编造的。

Codex 的 [auto-review](https://learn.chatgpt.com/docs/sandboxing/auto-review) 作了另一种选择。它能看到 agent 对用户可见的说明和相关的工具结果，只排除隐藏的推理过程，还可以做一些只读检查，比如在批准删除之前先看一眼目录里有什么。

这种按来源筛选的思路，也可以用在任务结束后的验收上。我倾向于这样处理：**agent 的总结尽量不给，命令的原始输出可以给，来自外部网页的内容要隔离，不能直接当作证据。**

![Image](<从%20LLM-as-a-Judge%20到%20Agent-as-a-Judge：Agent%20任务的验收方法.assets/image-06.png>)

*图 5：同一份记录中，不同 judge 能看到的部分。*

除了筛选信息，还要确认信息的来源是否独立，因为 agent judge 自行查证时也可能查错对象。Agent-as-a-Verifier 有 6 道题存在正确解答却没有选中，其中 2 道是因为验证时采用的依据，本来就是 agent 做完任务后留下的状态。拿这种状态来证明 agent 做对了，自然会通过。

类似的情况在日常开发里也不少见。Agent 写了一个有问题的函数，又照着它的行为写了测试，测试当然是绿的。所以验收的标准应该来自任务本身，比如需求文档和用户的原话，也可以是事先写好的测试，并且最好在 agent 开始工作之前就确定下来。

最后，agent judge 会执行操作，也就可能改变它正在检查的环境。研究电脑操作 agent 的 [VeriCUA](https://arxiv.org/html/2610.26469) 指出，未保存的修改、弹出的对话框这类临时状态很难重现，而检查操作本身又会进一步改变环境。

所以默认只给只读权限。需要跑测试或点击界面时，在快照或独立的副本里进行。

---

# 5. 把 judge 接入 loop

离线评测时，judge 判错一次，影响的是一个分数。放进 loop 之后，它的结论会直接决定 agent 接下来做什么，常见的问题有两类，一类是过于宽松，另一类是停不下来。

先看过于宽松的情况。Anthropic 那篇长任务文章的作者记录了 evaluator 早期的表现：它能找出真实存在的问题，接着又说服自己这些问题不算严重，最后批准通过。它的测试也停留在表面，比较隐蔽的 bug 常常漏掉。

作者的办法是阅读 evaluator 的日志，找出它与自己判断不一致的地方，再修改提示词，前后调了几轮。对于设计质量这类主观的标准，还加入了附带详细打分说明的示例，以减少分数漂移。

所以换一个独立的 judge 只是开始，它同样是 LLM，对 LLM 的产出还是会偏宽容。

停不下来的情况，则是 judge 每次都能再找出一个问题。Claude Code 团队在[介绍内部的 code review](https://claude.dev/blog/solving-code-review-at-anthropic/) 时提到，有一个 PR 一夜之间经历了五十多轮审查和修改，最后由作者手动停止。他们分析后发现，reviewer 后来反复指出的内容里，约 59% 的代码在它第一次审查时就已经存在，只是每一轮又多发现了几处。

团队随后作了几项调整：

- 前几轮之后，只审查新的改动。
- 指出一类问题，避免每次只报其中一处。
- 已经提过的意见不再重复。
- 满三轮后，请作者重新考虑整体方案。

调整之后，需要五轮以上的 PR 从 8.9% 降到了 1.5%。我觉得最后一条尤其值得借鉴。改了三轮还没有通过，就应该回头看看方案本身，而不要继续一处一处地修补。

要避免这种情况，judge 的结果也要设计得更细。如果 judge 只能回答“通过”或“退回”，遇到做不到的任务，loop 就会一直转下去。我整理了一下，至少需要五种结果：

1. **通过**：每条标准都有依据。
2. **退回**：指出哪一条没有满足，以及依据是什么。
3. **无法判断**：信息不足。Anthropic 在[介绍 agent 评测的文章](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)里也建议，允许 judge 在信息不够时回答 Unknown。
4. **不可能完成**：条件本身有矛盾，或者无法满足。/goal 的 impossible 和 Outcomes 的 failed 都属于这一类。
5. **达到上限**：停下来，把目前的状态交给用户。

![Image](<从%20LLM-as-a-Judge%20到%20Agent-as-a-Judge：Agent%20任务的验收方法.assets/image-07.jpg>)

*图 6：五种结果在 loop 中的去向。*

上限最好自己设定。Claude Code 的 Stop hook 有一道保护，连续拦截 8 次之后会强制放行，但只要 agent 在中间调用过一次工具，计数就会清零。如果 agent 一直在改、一直通不过，这道保护并不会生效。

---

# 6. 选择、校准与实现

## 6.1 选择顺序

我会按下面的顺序考虑：

1. **能写代码检查的，先写代码。** 测试、类型检查、schema 校验、查询数据库，结果确定，成本也低。开头提到的那些失败，就是靠程序比对状态发现的。
2. **需要的信息已经在材料里，用 LLM judge。** 例如回复是否回答了用户的问题，摘要有没有遗漏原文的要点。
3. **需要操作才能知道结果，用 agent judge。** 例如页面能不能走完一次下单流程，引用的链接是否真的支持文中的说法。
4. **操作不可逆，或者标准说不清楚，交给人。**

![Image](<从%20LLM-as-a-Judge%20到%20Agent-as-a-Judge：Agent%20任务的验收方法.assets/image-08.jpg>)

*图 7：四种验收方式的选择顺序。*

这几层可以叠加使用。先跑测试，没通过就直接退回，不必调用模型。通过之后，再让 judge 检查测试覆盖不到的部分。

## 6.2 校准 judge

Judge 上线之前，需要先确认它的判断与人是否一致。校准并不需要很大的投入，可以这样开始：

1. **收集样本。** Anthropic 建议从 20 到 50 个来自真实失败的任务起步。校准 judge 时还要加入一些确认做对的任务，否则算不出误拦率。
2. **人工标注。** 只标通过或不通过，并写一句理由。
3. **分开看两种错误。** 一种是漏放，本来有问题却通过了。另一种是误拦，本来没问题却被退回。
4. **阅读不一致的案例**，修改标准或提示词，再换一批没有用过的样本验证。

校准 LLM judge，保存当时的记录就够了。校准 agent judge，还要保存当时的文件和环境快照，否则改完提示词之后，没有办法在同样的条件下重测。

只看总体准确率很容易误判。假设 95% 的任务本来就是成功的，一个永远回答“通过”的 judge，准确率也有 95%。

Auto mode 虽然用在执行之前，它公布的数据同样可以参考。在 10,000 次真实的工具调用上，只用第一阶段的快速过滤，误拦率是 8.5%，加上第二阶段的推理复核之后降到 0.4%。与此同时，在 52 个真实的越权操作上，漏放率从 6.6% 升到了 17%。误拦少了，漏放却多了，所以这两个数字要放在一起看。

究竟该偏向哪一边，取决于判错的后果。拦截删除数据库的操作，宁可多问几次。检查文案的语气，放过几处也没有关系。

## 6.3 实现示例

下面用 Claude Code 的 Stop hook 把前面几条串起来。它在 agent 准备结束时运行，先跑测试，通过之后再启动一个只读的 agent 核对需求。同一事件下的多个 hook 是[并行运行](https://code.claude.com/docs/en/hooks)的，要保证先后顺序，就得写在同一个脚本里。

先在 .claude/settings.json 里注册：

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/verify.sh",
            "timeout": 900
          }
        ]
      }
    ]
  }
}
```

再新建 .claude/hooks/verify.sh，并加上执行权限：

```bash
#!/bin/bash
# 依赖 jq。退出码 2 表示退回，stderr 会交给 agent
input=$(cat)
cd "$CLAUDE_PROJECT_DIR" || exit 1
rounds="${TMPDIR:-/tmp}/verify-$(jq -r .session_id <<<"$input")"

# 新的一轮任务从 0 开始计数，被退回后继续累加
[ "$(jq -r .stop_hook_active <<<"$input")" = true ] || echo 0 > "$rounds"
n=$(( $(cat "$rounds") + 1 )); echo "$n" > "$rounds"

ask_human() { jq -n --arg m "$1" '{systemMessage: $m}'; exit 0; }
send_back() {
  [ "$n" -ge 3 ] && ask_human "三轮验收未通过，请人工处理：$1"
  echo "$1" >&2; exit 2
}

# 1. 先跑测试，没通过就不启动 judge
out=$(npm test 2>&1) || send_back "测试未通过：$(tail -n 30 <<<"$out")"

# 2. 再请一个只有读取工具的 agent 核对需求
prompt='你是验收者。逐条核对 docs/spec.md 中的要求，在代码中找到对应实现，写明文件和行号。
只依据你实际读到的代码。全部满足为 pass，有要求未实现为 fail，缺少信息无法判断为 unknown。'
schema='{"type":"object","required":["verdict","reason"],"properties":{
  "verdict":{"enum":["pass","fail","unknown"]},"reason":{"type":"string"}}}'
result=$(claude -p "$prompt" --safe-mode --tools "Read,Grep,Glob" \
  --output-format json --json-schema "$schema" </dev/null)
reason=$(jq -r '.structured_output.reason' <<<"$result")

case $(jq -r '.structured_output.verdict' <<<"$result") in
  pass) exit 0 ;;
  fail) send_back "需求未满足：$reason" ;;
  *)    ask_human "无法完成验收，请人工确认：$reason" ;;
esac
```

脚本里有几点可以用到别的地方：

- **标准来自外部文件**，不由 agent 自己总结。
- **只读由工具列表保证**。验收的 agent 只有读取和搜索工具，没有修改文件的能力。
- **看不到执行任务的 agent 说过什么**。它在新的会话里运行，只能依据代码判断。
- **无法判断与退回分开处理**。前者交给人，后者带着理由让 agent 继续修改。
- **轮数由脚本自己记录**，满三轮就停下来。

使用时有两点需要留意。Stop hook 在每轮回复结束时都会触发，更适合配置在专门执行任务的项目里。另外，hook 超时后 agent 会照常结束，timeout 要留出测试和验收加起来的时间。

---

# 7. 结语

Judge 的配置需要跟着模型一起调整。还是 Anthropic 那篇文章，在 Opus 4.6 发布之后，作者去掉了原来按 sprint 拆分的流程，QA 也改为在构建结束后进行。文中的看法是，任务如果已经在模型能够独立完成的范围内，evaluator 就成了多余的开销。超出这个范围，它才值得付出成本。

不过我觉得，模型再强，没有出现在材料里的事实，judge 也无从得知。模型越强，汇报往往也写得越有条理，这时候更需要有人去核对实际的状态。

如果你的项目里已经有一个 judge，可以先做一个小检查：找一条它判为通过的记录，看看它当时究竟看到了什么。如果看到的只有 agent 的一句“已完成”，那么先把缺少的信息补上，再考虑换模型。

也欢迎在评论区聊聊你们是怎么做验收的，有没有遇到过 judge 被 agent 说服的情况。

---

# 参考资料

**产品与官方文档**

- Claude Code 文档：[/goal](https://code.claude.com/docs/en/goal)、[Hooks](https://code.claude.com/docs/en/hooks)
- Claude Managed Agents：[Define outcomes](https://platform.claude.com/docs/en/managed-agents/define-outcomes)、[Outcomes 示例](https://platform.claude.com/cookbook/managed-agents-cma-verify-with-outcome-grader)
- Codex：[Goals 续跑提示词](https://github.com/openai/codex/blob/main/codex-rs/ext/goal/templates/goals/continuation.md)、[Auto-review](https://learn.chatgpt.com/docs/sandboxing/auto-review)

**工程文章**

- Anthropic：[Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- Anthropic：[Claude Code auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode)
- Anthropic：[Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- Claude Code 团队：[How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/)

**论文**

- LLM judge：[MT-Bench](https://arxiv.org/abs/2306.05685)、[Reliability without Validity](https://arxiv.org/abs/2606.19544)、[Self-Preference Bias in Rubric-Based Evaluation](https://arxiv.org/abs/2604.06996)、[AgentRewardBench](https://arxiv.org/abs/2504.08942)
- Agent judge：[Agent-as-a-Judge](https://arxiv.org/abs/2410.10934)、[AJ-Bench](https://arxiv.org/abs/2604.18240)、[WebDevJudge](https://arxiv.org/abs/2510.18560)、[Agent-as-a-Verifier](https://arxiv.org/abs/2611.34132)、[VeriCUA](https://arxiv.org/abs/2610.26469)
- 状态核对：[ThinkingBox](https://arxiv.org/abs/2608.19741)