---
author: "Ding | Physical AI 实践者"
handle: "@Ding2048"
source: "https://x.com/Ding2048/status/2131374519612772396"
date: 2026-12-11T13:04:19.000Z
type: thread
likes: 23
reposts: 3
replies: 5
bookmarks: 33
views: 2105
---
# Ding | Physical AI 实践者 (@Ding2048)

好家伙！上位机画面不用买商业 SCADA 了！  
  
GitHub 上这个开源项目 PyScada，Django 做的开源 SCADA，浏览器里打开就是 HTML5 人机界面。  
  
· 一张能看的 HMI 画面：设备状态、实时曲线，浏览器里直接看  
· 一条接上的 Modbus 设备：TCP、RTU 都能接，寄存器值实时读回来  
· 一份超限就响的报警：事件一触发，邮件通知就发出去  
· 一套能导出来的数据：历史数据导出，拿去分析不用再抄表  
  
最有意思的是，它不是给你一段看起来能跑的 SCADA 代码，而是真接设备、真采数据、真在浏览器里把画面跑起来——装好 Django 环境，配一个 Modbus 设备，画面上的数就开始动了。  
  
以前想搭个上位机监控，第一步就被商业 SCADA 的授权卡住了。现在免费下载，实验室、小项目先搭起来。  
  
该项目更新在放缓，最近一次提交是 2026 年 4 月，BACnet、OPC-UA、MeterBus 在 README 里还标着未完成、缺测试，拿它当主力之前先想清楚。要用到实际项目中，必须经过充分验证测试。  
  
搞上位机、自动化、PLC 通讯，写 Python 的工程师、想给小项目搭个监控画面的，都可以收藏一下。  
  
项目已开源，懒人上手方法在首评👇

![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-01.jpg>)
![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-02.jpg>)

---

懒人上手方法：  
  
直接把下面这段话发给你的 Claude Code、Codex 或 Antigravity：  
  
请读取 [github.com/pyscada/PyScada](https://github.com/pyscada/PyScada) 的 README 和 [pyscada.rtfd.io](http://pyscada.rtfd.io) 的安装文档，按说明在 Linux 本机装好 PyScada（Django 环境 + Docker 或 install_venv.sh），配一个 Modbus TCP 设备读一次寄存器，打开 HTML5 HMI 确认数值和曲线能实时显示出来。  
  
AGPL-3.0 开源协议。注意：更新在放缓，最近一次提交是 2026 年 4 月，BACnet、OPC-UA、MeterBus 还标着未完成；先在实验室环境跑顺了，要用到实际项目中，必须经过充分验证测试。

> 🔗 [**GitHub - pyscada/PyScada: PyScada is a open source scada system that uses the Django framework as...**](https://t.co/1Ubbxm0FDx)
> 
> PyScada is a open source scada system that uses the Django framework as backend - pyscada/PyScada
> 
> _From github.com_