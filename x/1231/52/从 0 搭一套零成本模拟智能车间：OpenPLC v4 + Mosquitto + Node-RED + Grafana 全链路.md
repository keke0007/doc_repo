---
author: "Ding | Physical AI 实践者"
handle: "@Ding2048"
source: "https://x.com/Ding2048/status/2137834868663042207"
date: 2026-12-29T08:55:26.000Z
type: article
---
# 从 0 搭一套零成本模拟智能车间：OpenPLC v4 + Mosquitto + Node-RED + Grafana 全链路

*By Ding | Physical AI 实践者 (@Ding2048)*

![Banner](<从%200%20搭一套零成本模拟智能车间：OpenPLC%20v4%20+%20Mosquitto%20+%20Node-RED%20+%20Grafana%20全链路.assets/image-01.png>)

上一篇整理了 50 个工业自动化与 Physical AI 开源项目。单看每一个工具都能跑起来，但不少朋友更关心另一个问题：怎么把它们真正串成一条能跑通的链路？

这篇干脆做一次完整串联：用一台普通笔记本或旧电脑，借助 Docker 零授权成本搭出一套“模拟智能车间”。整条链路覆盖四个真实工业层级——软 PLC 控制、消息传输、数据采集与路由、监控存储与告警。

提前划清边界：这套方案用于学习、接口联调、仿真验证和原型演示，**不能直接顶替真实产线的核心控制器和安全联锁**。真上设备，依然要走完整的硬件选型、安全评估和现场验证流程。

![图像](<从%200%20搭一套零成本模拟智能车间：OpenPLC%20v4%20+%20Mosquitto%20+%20Node-RED%20+%20Grafana%20全链路.assets/image-02.jpg>)

## 一、4 个核心项目，加 1 个容易漏掉的“隐藏拼图”

先列出本篇串联的 4 个主角，想单独看安装细节或上手提示词，可直接点每条末尾回原帖：

1. OpenPLC v4（软 PLC 控制底座）｜跑在 Docker 里的 IEC 61131-3 运行时，负责按扫描周期执行控制逻辑，对外暴露 Modbus TCP 端口。 → [详解与上手提示词](https://x.com/Ding2048/status/2128025217759142170)

2. Eclipse Mosquitto（MQTT 消息代理）｜轻量级消息总线，负责把设备数据解耦出去，采集端、存储端和看板端各取所需，互不卡死。 → [详解与上手提示词](https://x.com/Ding2048/status/2129786026466181590)

3. Node-RED（低代码采集与路由）｜负责定时轮询软 PLC 的寄存器、做单位缩放和时间戳封装，再分别推给 MQTT 代理和时序库。 → [详解与上手提示词](https://x.com/Ding2048/status/2129195517611815011)

4. Grafana（监控看板与告警）｜负责把温度曲线、运行状态、累计产量画在一块屏上，并配置持续超限告警规则。 → [详解与上手提示词](https://x.com/Ding2048/status/2129492758742073628)

除了这 4 个主角，动手搭之前必须先**补上一个常被新手漏掉的拼图：InfluxDB 2.7**（开源时序数据库，MIT 协议）。

原因很现实：Grafana 本身只是展示和告警层，不负责长期存储历史数据。虽然它可以装官方的 grafana-mqtt-datasource 插件直连 Mosquitto 看实时数据流，但那是无状态流——一刷新网页，或者想回头查昨天下午两点的数据，画面上就什么都不剩，也没法基于历史滚动窗口做告警。想把模拟车间搭完整，中间加上 InfluxDB 2.7 存时序数据，链路才算真闭环。

## 二、整套容器的角色与端口账本

在写配置文件之前，先把 5 个容器的网络、端口和分工对齐，免得后面连不上：

• openplc-runtime（端口 8443 / 502）：8443 给桌面端 OpenPLC Editor v4 走 REST API 连接上传程序；502 是 Modbus TCP 读写口。镜像为 [ghcr.io/autonomy-logic/openplc-runtime:latest](https://ghcr.io/autonomy-logic/openplc-runtime:latest)。

• mosquitto（端口 1883）：MQTT 消息代理，Docker 同一桥接网络内直接用服务名 mosquitto:1883 访问。镜像为 eclipse-mosquitto:2。

• nodered（端口 1880）：浏览器打开 http://localhost:1880 编排数据流，启动后在菜单装两个节点：node-red-contrib-modbus 与 node-red-contrib-influxdb。镜像为 nodered/node-red:latest。

• influxdb（端口 8086）：负责落盘存储温升、运行状态、心跳与产量等带时间戳的指标。镜像为 influxdb:2.7，首次启动可通过环境变量自动初始化用户名、组织（org）、桶（bucket）和数据保留周期（如 30 天）。

• grafana（端口 3000）：浏览器打开 http://localhost:3000，读取 InfluxDB 的历史数据画趋势图与告警；如果还想看毫秒级/秒级即时跳变，可额外装 grafana-mqtt-datasource 作为实时调试面板。镜像为 grafana/grafana-oss。

## 三、启动容器时，先绕开两个最常见的坑

新建一个 workshop 目录，里面放 docker-compose.yml（把 5 个服务放进同一个自定义 bridge 网络，如 iot-net）以及 ./mosquitto/config/mosquitto.conf。

第一个坑：**Mosquitto 2.x 默认拒绝外部连接**。官方镜像从 2.0 开始默认只允许容器本机接入，如果不挂载自定义配置文件，Node-RED 和宿主机客户端全都会被拒之门外。你必须在 mosquitto.conf 里显式写入 listener 1883 0.0.0.0 和 allow_anonymous true（注意：匿名仅限本机学习测试，局域网或工厂环境务必启用用户名密码认证与 TLS 加密）。在 Linux 或 macOS 上，还需确保挂载的数据与日志目录对容器内的 mosquitto 用户（UID 1883）可写，否则容器会反复重启退出。

第二个坑：**OpenPLC Runtime v4 是纯无头（Headless）架构，没有网页控制台**。用过 v3 的同学习惯在浏览器里打开控制台，到了 v4 打开 https://localhost:8443 只会看到打不开或无页面。正确的用法是：给容器加上 SYS_NICE 和 SYS_RESOURCE 权限、挂载持久化卷，然后在电脑上安装桌面版 OpenPLC Editor v4，填本机 IP 和 8443 端口去连接、编译并下发程序。

如果不想手敲 YAML 文件，可以直接把下面这段需求发给你顺手的编程 AI 助手：

「在当前目录创建一个 workshop 文件夹，编写 docker-compose.yml 和 mosquitto/config/mosquitto.conf，启动 openplc-runtime（映射 8443 与 502，带 SYS_NICE/SYS_RESOURCE 和数据卷）、eclipse-mosquitto:2（允许 1883 匿名本地测试）、nodered/node-red（1880）、influxdb:2.7（8086，自动初始化 org=workshop、bucket=telemetry、保留 30 天）和 grafana/grafana-oss（3000），全部接入同一个 bridge 网络并做好卷持久化，最后用 docker compose ps 和日志确认 5 个容器均正常运行。」

## 四、分 4 步跑通一条“模拟传送带 + 温控工位”闭环

环境起来后，别只跑个 Hello World，直接模拟一个最贴近现场的微型工位：一个电机运行位（线圈）、一个设备温度（保持寄存器，故意把真实温度放大 10 倍存整数，比如 42.5℃ 存成 425，绕开浮点字节序麻烦）、一个累计件数计数器和一个递增心跳计数器。

第 1 步（控制层·OpenPLC v4）：在桌面端 OpenPLC Editor v4 新建 ST 工程，写一段简单的模拟逻辑——当运行标志位为真时，温度在 35.0℃ 到 85.0℃ 之间缓慢波动，每 3 秒累计件数加 1，心跳值每拍加 1 并循环归零。变量绑定到 Modbus 线圈与保持寄存器地址后，经 8443 端口部署到 openplc-runtime，在监视界面确认变量真的在按扫描周期变化。

第 2 步（采集与路由·Node-RED）：打开 localhost:1880，在 Palette Manager 里装好 Modbus 与 InfluxDB 节点。这里建议把流程拆成两段，避免耦合：第一段用 Modbus Read 每 1 秒轮询 openplc-runtime:502 的保持寄存器，在 Function 节点里把温度整数除以 10，并主动补上采集时间戳（ts）和质量位（quality，成功标 GOOD，读超时标 BAD），生成干净 JSON 发到 Mosquitto 主题 workshop/line1/station1/telemetry；第二段用 MQTT In 订阅这个主题，校验质量位正常后再写进 InfluxDB 2.7 的 telemetry 桶。

第 3 步（先验通总线再接大屏·Mosquitto）：不要急着跳去配看板。先在宿主机开个终端，执行 mosquitto_sub -t 'workshop/#' -v，亲眼盯住每秒跳出来的 JSON。确认字段名称、温度小数位、时间戳和心跳数值全都对得上，再进入下一步——这样后期一旦看板没数，你 10 秒钟就能定位问题出在 PLC/Node-RED 还是出在数据库/看板。

第 4 步（可视化与告警·Grafana）：打开 localhost:3000（默认账号密码按镜像提示首次登录修改），先在 InfluxDB 页面建一个只读 API Token，再到 Grafana 添加 InfluxDB 数据源（Query Language 选 Flux，URL 填 http://influxdb:8086）。先搭 3 块最实在的面板：当前运行状态灯、温度趋势折线图（顺手叠一条预警参考线）、以及按分钟汇总的产量图。最后配一条阈值告警：例如温度连续高于 75℃ 持续 60 秒才触发，而不是瞬时抖一下就响铃。

到这里，一台普通电脑上就真跑通了“软 PLC 按周期算状态 → Modbus TCP 被读出 → Node-RED 清洗并打时间戳 → Mosquitto 解耦广播 → InfluxDB 落盘 → Grafana 出曲线与告警”的完整闭环。你甚至可以再多开一个 Node-RED 流程或 Python 脚本去订阅同一条 MQTT 主题，而不必去反复骚扰软 PLC 的 502 端口。

![图像](<从%200%20搭一套零成本模拟智能车间：OpenPLC%20v4%20+%20Mosquitto%20+%20Node-RED%20+%20Grafana%20全链路.assets/image-03.jpg>)

## 五、把“能跑通”变成“少踩坑”：5 条来自同行实战的提醒

前阵子在各单品帖子的评论区里，不少做过现场的工程师留下过非常具体的避坑经验，我把最值得在这条闭环里补上的 5 条整理出来：

第一，**断线时别让旧曲线看起来还在更新**。很多上位机最容易让人误判的时刻，就是传感器或网关掉线后，画面上的数字依然停在一个“看起来挺正常”的值。排查时务必在 Node-RED 读取失败分支显式发出质量异常标志，并在 Grafana 折线图里把断开连接（Connect null values）设为关闭，让断流直接表现为缺口，一眼就能看清采集到底有没有活着。

第二，Modbus 地址偏移、缩放比例和字节序先对齐。不同软件对保持寄存器的起始编号有 0 基准和 1 基准之分，读写 32 位浮点数还会遇到高低字节/字序差异（ABCD vs CDAB）。练手时用 16 位整数 × 10 最稳；后续换成真实 PLC 或仪表，第一步永远是对设备手册点表，而不是凭感觉猜地址。

第三，别让 Node-RED 拖成一张“蜘蛛网”。流程刚搭时看着清爽，工位一多就会连线满天飞。从第一天起就按设备/产线拆 Tab（标签页），把通用的寄存器缩放、质量位校验打包成 Subflow，定期导出 flows.json 放进 Git 管理，可维护性会高出一大截。

第四，看板搭出来不算难，定阈值和防误报才真费神。阈值设松了等于没有告警，设紧了半夜全是误报，最后现场干脆把通知全关了。哪怕在模拟环境里，也建议提前练一下“持续时间窗 + 回差区间 + 告警分级”，别等上线才靠人肉盯屏。

第五，记住仿真闭环和真实产线的分水岭。软 PLC 能帮你把 IEC 61131-3 语言、Modbus 点表和上位数据流练透，但它与真实工业控制器在硬实时性、扫描周期抖动、I/O 刷新同步和故障安全状态（Watchdog / 硬件急停联锁）上不是一回事。此外，有同行在实际嵌入式板卡上也踩过 OpenPLC v4 早期版本的兼容问题。记住一条硬底线：**学习用开源，真产线核心控制和联锁保护务必经过隔离台架长期验证**，重要项目优先成熟商业产品。

## 六、商用协议边界速查与后续

哪怕只是做内部原型或评估方案，也建议一开始就把 5 个组件的许可证分清：

• OpenPLC Editor v4 与 Runtime v4：社区版均采用 GPLv3（强传染性）；如果打算把 Runtime 嵌入闭源商业产品对外销售，需向官方另购商业授权。

• Eclipse Mosquitto：EPL-2.0 / EDL-1.0 双许可，正常集成代理服务较省心。

• Node-RED：Apache-2.0，商用集成较友好（安装第三方节点时需顺手核对各节点自身协议）。

• InfluxDB 2.7 OSS：MIT，闭源商用较友好。

• Grafana：AGPL-3.0，如果把它打包或通过网络对外提供闭源商业托管服务，动手前务必核清开源义务。