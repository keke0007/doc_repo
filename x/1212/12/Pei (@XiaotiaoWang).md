---
author: "Pei"
handle: "@XiaotiaoWang"
source: "https://x.com/XiaotiaoWang/status/2131549631226270111"
date: 2026-12-12T00:40:09.000Z
type: tweet
likes: 36
reposts: 1
replies: 11
bookmarks: 46
views: 2783
---
# Pei (@XiaotiaoWang)

家里合同、体检单、发票堆成山，花 5 分钟在 NAS 装开源 Paperless-ngx 配好中文 OCR，手机一拍 1 秒全文检索，直接砍掉商业扫描 App 年费：  
  
1、中文 OCR 必改环境变量：起 Docker 时必须加上 PAPERLESS_OCR_LANGUAGE=chi_sim+eng，否则默认只认英文，中文发票和合同全搜不到。  
  
2、手机拍完零步骤自动入库：把手机扫描件直接扔进挂载的 consume 文件夹（或装手机客户端共享），后台自动去阴影纠偏、跑完 OCR 按“发票/合同/体检”自动打标签。  
  
3、进阶接本地大模型问答：导出的纯文本目录可以直接喂给本地 Qwen 模型，直接问“去年那台空调保修到几月”秒翻出原件。  
  
所有身份证和银行回单全留在自己硬盘，零月费、零泄密，再也不会急用证明时翻遍全屋。