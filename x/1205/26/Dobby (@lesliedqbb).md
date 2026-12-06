---
author: "Dobby"
handle: "@lesliedqbb"
source: "https://x.com/lesliedqbb/status/2128457212523941981"
date: 2026-12-03T11:51:58.000Z
type: tweet
likes: 34
reposts: 6
bookmarks: 28
views: 1303
---
# Dobby (@lesliedqbb)

LLM、Agent、RAG、Skill、MCP、Harness关系  
  
标题：LLM、Agent、RAG、Skill、MCP、Harness 的关系  
引言框：一张图理解：LLM 是大脑，Agent 是执行者，RAG 提供知识，Skill 扩展能力，MCP 连接外部世界，Harness 保障效果与可靠性。  
  
① LLM（大语言模型）— 核心大脑  
副标题：理解、推理、规划、生成  
左：输入（用户/环境）→ 中间神经网络 → 输出（回答/行动）（输出箭头回流）  
右（虚线框）能力来源：预训练知识｜指令遵循能力｜推理与规划能力｜上下文学习能力  
  
② Agent（智能体）— 执行与协调  
副标题：基于 LLM 进行感知、规划、调用工具、执行任务、反思记忆  
流程：眼睛图标（仅图标，无文字）→ 规划 → 选择工具/技能 → 执行 → 反思/记忆  
  
③ 三栏并列  
RAG（检索增强生成）— 提供知识：从外部知识库检索相关信息，增强 LLM 的生成质量与可信度。知识库：文档、网页、图片、结构化数据、…… → 检索 → 重排/过滤 → 注入上下文  
Skill（技能）— 扩展能力：封装可复用的能力单元，让 Agent 能做更多事情。技能示例：计算器、代码解释器、数据分析、日历/邮件、第三方 API 调用、……  
MCP（模型上下文协议）— 连接世界：统一的协议标准，让模型/Agent 安全、标准化地访问外部资源与工具。Agent/LLM ← MCP 协议 → 外部资源/工具：文件系统、数据库、API 服务、企业系统、IoT 设备、……  
  
④ Harness（评测与保障体系）— 让系统更可靠、更可控  
副标题：对整个系统（LLM/Agent/RAG/Skill/MCP 的组合）进行评测、监控、调优与治理  
五项：评测（效果评估：准确性、鲁棒性等）｜监控（运行监控：日志、指标、告警）｜调优（提示优化、检索优化、参数调优）｜安全与治理（权限控制、内容安全、合规审计）｜回归与持续集成（自动化测试、版本回归）  
  
⑤ 总结关系  
LLM 提供智能 → Agent 组织与决策 → RAG 提供知识 → Skill 扩展能力 → MCP 连接外部世界；Harness 贯穿全流程，保障效果、可靠性与安全。

![Image](<Dobby%20(@lesliedqbb).assets/image-01.jpg>)