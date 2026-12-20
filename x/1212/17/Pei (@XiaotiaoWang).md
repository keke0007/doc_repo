---
author: "Pei"
handle: "@XiaotiaoWang"
source: "https://x.com/XiaotiaoWang/status/2131256470348128460"
date: 2026-12-11T05:15:14.000Z
type: tweet
likes: 39
reposts: 4
replies: 26
bookmarks: 64
views: 5122
---
# Pei (@XiaotiaoWang)

用开源 pypdf 配一个本机 8B 小模型（如 Qwen3-8B / Qwen2.5-7B），10 秒把文件夹里几十张打车、餐饮、酒店 PDF 发票全自动提取汇总成标准 Excel 报销单，全程断网不泄密。  
  
实操只需要 3 步，每月稳定省 2 小时机械敲键盘：  
  
1、把所有电子发票丢进同一个文件夹，Python 脚本用 pypdf 批量抽文本，遇图片扫描发票自动调开源 RapidOCR 兜底；  
  
2、调本地 Ollama 的结构化 JSON 输出模式，强制只抽“开票日期、商户、金额、税额、发票号码”5 个字段，并按发票号码自动去重防重复报销；  
  
3、脚本顺手把每张发票重命名为“日期-金额-商户.pdf”并写入 Excel 自动求和，财务抽查原件一秒定位。  
  
整套脚本不到 80 行代码，直接让 Claude Code 照这 3 步帮你写完，下个月底一键跑完早点下班。