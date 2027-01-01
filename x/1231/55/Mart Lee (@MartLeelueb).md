---
author: "Mart Lee"
handle: "@MartLeelueb"
source: "https://x.com/MartLeelueb/status/2137763343909953866"
date: 2026-12-29T04:11:13.000Z
type: tweet
likes: 205
reposts: 31
replies: 31
bookmarks: 221
views: 13077
---
# Mart Lee (@MartLeelueb)

最近折腾了一套给本地机加工厂用的 AI 质检流程，今天把软硬件全串通跑了一遍，哈哈哈。  
  
以前厂里拿到一张 CAD 图纸，标气泡点、写检验标准和 SOP 全靠老工程师一点点抠；车间巡检时质检员还得一手拿卡尺、一手翻纸图，量完再手抄录进系统，又慢又容易抄错。  
  
现在这套跑下来的链路特别顺：  
1. 上传 .dwg 图纸，AI 自动识别尺寸和公差，直接打好气泡点，顺手生成检验规程、SOP 指导书并配好对应量具  
2. 车间开巡检单自动带出产品检验项，点到哪一项，右边的 CAD 图纸就自动缩放定位到对应的气泡点  
3. 接上 ESP32 网关和蓝牙卡尺，量完按一下发送键，数据秒进系统，超差标红 NG、合格标绿 OK，测完直接自动跳下一项  
  
我倒是觉得，AI 在制造业真要想落地，别老盯着做一个炫酷聊天框，先把这种质检员每天要重复几百次的繁琐动作砍掉，厂里才真的愿意掏钱用嘛。

![🎥 Video](<Mart%20Lee%20(@MartLeelueb).assets/image-01.jpg>)