---
author: "疯驴"
handle: "@MadDonkey004"
source: "https://x.com/MadDonkey004/status/2131611753947738157"
date: 2026-12-12T04:47:00.000Z
type: thread
likes: 689
reposts: 68
replies: 24
bookmarks: 830
views: 34938
---
# 疯驴 (@MadDonkey004)

神了！居然有人把 PCB 设计规范做成 AI 能查能用的知识库，让大模型画板少犯外行错误。  
  
说白了就是给 AI 配了一本 PCB 设计规范手册，设计前把规则塞进去，画完再拿清单复核，还做同模型同需求的 A/B 对照来量化效果。  
  
修改百次不如一次画对。  
  
· 知识库分电源、MCU 最小系统、USB 接口三块，每条规范都带规则、正例、反例和检查方法  
· 建板链路真跑通了：建工程、放器件、连线、导入 PCB、DRC 一路走下来，7 个器件放好，24 个引脚网络比对零不符  
· 同模型同需求一组开知识库一组不开，规范违反项能拿数据说话  
  
裸模型画板那会儿，去耦电容离芯片老远、晶振不包地、USB 差分线不等长，全是外行错误，现在设计前先注入约束、画完再按清单复核，这些坑能提前拦下来。  
  
项目已开源  
  
👇

![Image](<疯驴%20(@MadDonkey004).assets/image-01.jpg>)
![Image](<疯驴%20(@MadDonkey004).assets/image-02.jpg>)

---

[[github.com/pyl312/pcb-kno…](https://github.com/pyl312/pcb-knowledge-agent)]([github.com/pyl312/pcb-kno…](https://github.com/pyl312/pcb-knowledge-agent)) 项目已开源，嫌麻烦可以直接让agent安装：  
阅读[[github.com/pyl312/pcb-kno…](https://github.com/pyl312/pcb-knowledge-agent)]([github.com/pyl312/pcb-kno…](https://github.com/pyl312/pcb-knowledge-agent)) 并安装，允许同时安装必要依赖并适配本机

> ![Link card preview](<疯驴%20(@MadDonkey004).assets/image-03.jpg>)
> 
> 🔗 [**GitHub - pyl312/pcb-knowledge-agent: 知识库增强的pcb设计agent**](https://t.co/aFNj7uSGSX)
> 
> _From github.com_