---
author: "Ding | Physical AI 实践者"
handle: "@Ding2048"
source: "https://x.com/Ding2048/status/2129727700017566116"
date: 2026-12-07T00:00:26.000Z
type: thread
likes: 24
reposts: 5
replies: 8
bookmarks: 31
views: 1528
---
# Ding | Physical AI 实践者 (@Ding2048)

好家伙！给产线装上眼睛，几行 Python 就能看！  
  
GitHub 上这个开源项目 Ultralytics YOLO，最新是 YOLO26，64,019 个星，目标检测、分割、分类、姿态估计、跟踪全套都有。  
  
· 一张图，框出缺件、错装、跑偏，框上还带标签和置信度  
· 一段视频，人和工件一路跟下来，轨迹都给你画好  
· 一套分割掩码，零件轮廓抠得干干净净  
· 一个能导出的 ONNX 模型，装上相机就能在产线边上跑  
  
最有意思的是，它不是给你一段看起来能跑的代码，而是真把图读进去、真把框画出来——pip install ultralytics，YOLO("[yolo26n.pt](http://yolo26n.pt)")，model("图片.jpg")，结果马上就出来。  
  
以前想给产线加个视觉检查，得搭算法、训模型、写一堆推理代码。现在装个包，几行代码先把第一张图的检测结果跑出来。  
  
搞机器视觉、质检、自动化，写 Python 的工程师、想给产线加眼睛的，都可以收藏一下。  
  
注意：预训练模型认的是 COCO 80 类，产线缺陷得用自己的数据训；AGPL-3.0，商用部署先看协议。  
  
项目已开源，懒人上手方法在首评👇

![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-01.jpg>)
![Image](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-02.jpg>)

---

懒人上手方法：  
  
直接把下面这段话发给你的 Claude Code、Codex 或 Antigravity：  
  
请读取 [github.com/ultralytics/ul…](https://github.com/ultralytics/ultralytics) 的 README，按说明 pip install ultralytics，加载预训练模型 [yolo26n.pt](http://yolo26n.pt)，对一张图片跑一次检测，把带框和标签的结果图存下来，确认检测框、标签、置信度都出来了。  
  
AGPL-3.0 开源协议。注意：预训练模型只是起点，产线缺陷检测得用自己的数据训；商用部署先看协议，必要时走企业授权。

> ![Link card preview](<Ding%20Physical%20AI%20实践者%20(@Ding2048).assets/image-03.jpg>)
> 
> 🔗 [**GitHub - ultralytics/ultralytics: Ultralytics YOLO27, YOLO26, YOLO11, YOLOv8 — object detection,...**](https://t.co/UrW3viyi2l)
> 
> _From github.com_

---

顺便做个小调研：大家产线做视觉质检，现在还是 Halcon / OpenCV 传统算法打天下，还是已经开始切 YOLO 这类深度学习了呢？