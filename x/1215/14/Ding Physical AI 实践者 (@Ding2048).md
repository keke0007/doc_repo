---
author: "Ding | Physical AI 实践者"
handle: "@Ding2048"
source: "https://x.com/Ding2048/status/2132465445882167674"
date: 2026-12-14T13:19:16.000Z
type: thread
likes: 24
reposts: 2
replies: 8
bookmarks: 22
views: 1149
---
# Ding | Physical AI 实践者 (@Ding2048)

好家伙！质检模型训不出来，很多时候不是模型不行，是数据根本没标对！  
  
CVAT 团队把标注平台开源了，自己机器上就能搭一套，现场图传上去就能开标。  
  
最后拿到手的是这些：  
· 标好的框、多边形、掩膜、关键点  
· 按项目拆好的任务，谁标了多少一目了然  
· 导出的 YOLO / COCO 数据集，直接喂训练  
· 图像、视频、3D 点云，一套工具全标  
不是给你一个只能画框的玩具页面，是真的能多人分工、复核查漏、接自己的模型先自动标一遍，人再改。  
以前几个人各标各的，格式五花八门，合数据合到崩溃。现在一个平台标完，导出就是能训的格式，数据还不出自己机器。  
  
搞机器视觉、工业质检，或者正准备给 YOLO 喂自己数据的，这个值得收藏一下。标注这一步省下的时间，后面全是赚的。  
  
它只管标注，训练部署还得自己来，要用到实际项目中，必须经过充分验证测试。  
  
项目已开源，懒人上手方法在首评👇

![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-01.jpg>)
![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-02.jpg>)

---

直接把下面这段话发给你的 Claude Code、Codex 或 Antigravity：  
  
请读取 [github.com/cvat-ai/cvat](https://github.com/cvat-ai/cvat) 的 README，按 Installation 用 Docker Compose 在本机把 CVAT Community 起起来，建好管理员账号，打开 http://localhost:8080 登录，建一个测试任务，传 5 张图片，定义一个标签，手动标一个框，再导出成 YOLO 格式，确认导出的标签文件能打开、坐标对得上。  
  
MIT 协议。注意两点：要先装 Docker Engine、Docker Compose 和 Git，浏览器用 Chrome 或 Edge；serverless 里有些第三方资产是单独协议，用自动标注模型前先看清。

> ![Link card preview](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-03.jpg>)
> 
> 🔗 [**GitHub - cvat-ai/cvat: CVAT is a leading data annotation platform for image, video, audio, and 3D...**](https://t.co/B0QMNYJlGz)
> 
> _From github.com_

---

选 CVAT 这类开源工具，在工业质检或产线视觉场景里，最实在的价值其实是纯内网离线部署。产线上的缺陷图、工艺图大多涉密，根本不可能传到公有云平台去标，本地 Docker 一把起起来，数据完全不出厂区。  
  
好奇大家现在做视觉标注，本地化部署除了 CVAT，还有用 Label Studio 或其他顺手方案的吗？