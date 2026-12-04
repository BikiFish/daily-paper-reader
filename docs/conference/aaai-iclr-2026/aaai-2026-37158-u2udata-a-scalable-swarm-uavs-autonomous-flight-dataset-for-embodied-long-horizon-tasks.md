---
title: "U2UData+: A Scalable Swarm UAVs Autonomous Flight Dataset for Embodied Long-horizon Tasks"
title_zh: U2UData+：面向具身长时程任务的可扩展集群无人机自主飞行数据集
authors: "Tongtong Feng, Xin Wang, Feilin Han, Leping Zhang, Wenwu Zhu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37158/41120"
tags: ["query:uav-vision"]
score: 4.0
evidence: 大规模集群无人机自主飞行数据集与闭环验证平台
tldr: 现有无人机数据集只覆盖基础任务，难以支撑具身长时程任务的真实部署。本文提出U2UData+，构建首个面向长时程任务的大规模集群无人机自主飞行数据集与可扩展在线采集和算法闭环验证平台。数据由15架无人机协同自主飞行采集，覆盖12个场景，支持长期依赖与动态目标切换等挑战。该工作为无人机自主飞行研究提供了可复用的数据与验证基础设施。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有数据集受限于基础任务，难以支撑真实场景中的长时程无人机自主飞行。
method: 构建由15架无人机协同采集、覆盖12个场景的大规模集群自主飞行数据集及在线闭环验证平台。
result: 提出首个面向具身长时程任务的大规模集群无人机飞行数据集与可扩展采集验证平台。
conclusion: 为无人机自主飞行的长时程任务研究提供数据与算法闭环验证基础设施。
---

## Abstract
Swarm UAV autonomous flight for Embodied Long-Horizon (ELH) tasks is crucial for advancing the low-altitude economy. However, existing methods focus only on specific basic tasks due to dataset limitations, failing in real-world deployment for ELH tasks. ELH tasks are not mere concatenations of basic tasks, requiring handling long-term dependencies, maintaining embodied persistent states, and adapting to dynamic goal shifts. This paper presents U2UData+, the first large-scale swarm UAV autonomous flight dataset for ELH tasks and the first scalable swarm UAV data online collection and algorithm closed-loop verification platform. The dataset is captured by 15 UAVs in autonomous collaborative flights for ELH tasks, comprising 12 scenes, 720 traces, 120 hours, 600 seconds per trajectory, 4.32M LiDAR frames, and 12.96M RGB frames. This dataset also includes brightness, temperature, humidity, smoke, and airflow values covering all flight routes. The platform supports the customization of simulators, UAVs, sensors, flight algorithms, formation modes, and ELH tasks. Through a visual control window, this platform allows users to collect customized datasets through one-click deployment online and to verify algorithms by closed-loop simulation. U2UData+ also introduces an ELH task for wildlife conservation and provides comprehensive benchmarks with 9 SOTA models.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：集群无人机自主飞行在物流配送、野生动物保护、灾害救援、基础设施巡检等场景中具有重要应用价值，而这些实际应用大多属于**具身长时程任务（Embodied Long-Horizon, ELH）**。
- **核心问题**：现有集群无人机数据集主要面向协同感知、跟踪等**基础任务**，轨迹短、场景和设置固定、不可扩展，难以支撑 ELH 任务所需的长期依赖建模、具身持久状态维护和动态目标切换。
- **关键判断**：ELH 任务不是基础任务的简单拼接，现有数据与平台限制导致算法难以在真实部署中处理复杂长时程任务。
- **整体含义**：论文提出 **U2UData+**，包括首个面向 ELH 任务的大规模集群无人机自主飞行数据集、首个可扩展的集群无人机数据在线采集与算法闭环验证平台，以及基于 9 个方法的协同跟踪 benchmark，为集群无人机长时程任务研究提供数据与验证基础设施。

## 2. 方法论

- **核心思想**：从“固定基础任务数据”转向“可扩展 ELH 数据与闭环验证平台”，通过真实世界映射仿真器、可配置无人机/传感器、可扩展任务与编队模式，支持用户在线采集定制数据并闭环验证算法。
- **真实世界映射仿真器**：
  - 基于 Unreal Engine 5.2 和 U2USim，构建云南 3km×3km 缩放仿真地图。
  - 包含 4 类地形（山地、丘陵、平原、盆地）、58 种森林植被、15 种动物资产、7 种天气（晴、雨、雪、沙尘、风、雷、雾）。
  - 使用中国气象中心真实气象数据，按经纬度映射；温湿度用滑动平均填补缺失值，风速风向分解后滑动平均并矢量合成。
- **可扩展平台**：
  - 支持动物数量与活动范围、天气强度与覆盖范围、无人机“起点—天气—任务”组合的动态调整。
  - 无人机与传感器通过 JSON 配置，含 132 个可定制参数，可设置类型、数量、位置、角度、分辨率等。
  - 支持 8 类传感器：RGB、深度、LiDAR、亮度、温度、湿度、烟雾、气流。
  - 支持纪律编队、固定编队、自主编队三种模式。
  - 提供可视化控制窗口，支持一键在线采集、闭环仿真验证、键盘/XBOX 控制。
  - 预置四类 ELH 任务：野生动物保护、物流配送、巡逻安防、灾害救援；新任务可通过修改 UE5.2 源码和 Python/ROS 2 接口加入。
- **数据集构建**：
  - 由 15 架无人机以自主编队模式执行野生动物保护 ELH 任务采集。
  - 共 12 个场景、720 条轨迹、120 小时、每条轨迹 600 秒，数据规模约 3.62T。
  - 包含 12.96M RGB、12.96M 深度、4.32M LiDAR、25.92M 气流、12.96M 亮度/温度/湿度/烟雾帧。
  - 使用 SusTechPoint 标注 LiDAR 3D 边界框，共 15 类目标，7 自由度标注，按每架无人机全局坐标系独立标注。
  - 数据按 0.7/0.15/0.15 随机划分为训练、验证、测试集。
- **Benchmark 流程**：
  - 以 AB3Dmot 为统一跟踪器，从 LiDAR 点云获取 3D 检测，结合 3D 卡尔曼滤波和出生/死亡记忆机制。
  - 所有模型使用 PointPillar 作为 LiDAR 特征提取 backbone，采用 32 倍特征压缩/解压以节省带宽。
  - 训练时随机指定 ego 无人机，测试时固定 ego 无人机；跟踪输入为前 3 帧加当前帧。
  - 评估指标包括 AMOTA、AMOTP、sAMOTA、MOTA、MT、ML。

## 3. 实验设计

- **数据集/场景**：仅在 **U2UData+** 数据集上进行实验，任务为集群无人机协同跟踪；数据集覆盖 12 个天气/地形组合场景，包括单天气场景和跨天气场景。
- **Benchmark**：面向 ELH 数据集的协同跟踪 benchmark，使用 AB3Dmot 跟踪器和统一 PointPillar backbone。
- **对比方法**：共 9 个方法，包括 No Fusion、Late Fusion、Early Fusion、When2Com、DiscoNet、V2VNet、V2X-ViT、CoBEVT、Where2com。
- **评价指标**：AMOTA、AMOTP、sAMOTA、MOTA、MT、ML。
- **实验内容**：主要报告一个协同跟踪 benchmark 表；未报告跨数据集实验、按场景/天气拆分实验、传感器消融、编队模式消融、通信带宽消融或完整 ELH 任务评测。

## 4. 资源与算力

- 论文**未明确说明**使用的 GPU 型号、GPU 数量、训练时长、batch size、训练 epoch、参数量或总计算开销。
- 仅提到训练阶段随机指定 ego 无人机并训练至最优任务性能，测试阶段固定 ego 无人机；未给出硬件与训练成本细节。

## 5. 实验数量与充分性

- **实验数量**：核心实验为表 6 的一个协同跟踪 benchmark，包含 9 个方法、6 类指标；没有额外消融实验或跨数据集验证。
- **充分性**：对于“首个面向 ELH 任务的大规模数据集与平台”的定位，当前实验覆盖偏窄。论文主要验证协同跟踪，而未系统验证长期依赖、持久状态、动态目标切换等 ELH 核心能力。
- **客观性与公平性**：
  - 较公平之处：所有方法统一使用 AB3Dmot、PointPillar backbone 和 32 倍特征压缩；训练随机 ego、测试固定 ego，减少 ego 选择偏差。
  - 不足：未报告随机种子、重复实验、方差或显著性检验；“9 个 SOTA 模型”中包含 No Fusion 基线，严格说是基线加若干协作方法；未说明超参数搜索是否对各方法公平。
- **统计口径**：表 3 的场景轨迹设置与 720 条总轨迹之间的统计关系未充分解释，可能是协同飞行段与单机轨迹口径不同，但文中说明不足。

## 6. 主要结论与发现

- U2UData+ 是首个面向 ELH 任务的大规模集群无人机自主飞行数据集，规模显著超过 U2UData：单轨迹 600s 对 15s，总时长 120h 对 8.75h，无人机数量 15 对 3，跟踪目标 15 对 3。
- 平台支持仿真器、无人机、传感器、飞行算法、编队模式和 ELH 任务定制，并提供可视化一键采集与闭环验证。
- 协同跟踪实验中，协作算法显著优于 No Fusion：文中报告至少提升 **35.97% AMOTA** 和 **32.88% sAMOTA**。
- 中间融合整体优于晚期融合和早期融合：相比 Late Fusion 最高提升 **27.48% AMOTA**，相比 Early Fusion 最高提升 **8.33% AMOTA**。
- 具体方法上，CoBEVT 取得最高 AMOTA（24.63）和 MOTA（51.18）；V2VNet 取得最高 sAMOTA（57.82）和 MT（35.68）；Where2com 取得最低 ML（26.42）。

## 7. 优点

- **数据规模与传感器丰富度突出**：15 架无人机、120 小时、600 秒长轨迹、多模态传感器，明显扩展了现有集群无人机数据集。
- **面向 ELH 任务定位明确**：强调长期依赖、具身持久状态和动态目标切换，区别于仅关注基础协同感知/跟踪的数据集。
- **平台可扩展性强**：支持仿真器、无人机、传感器、算法、编队和任务定制，提供 JSON 参数化配置和 Python/ROS 2 接口。
- **闭环验证与可视化操作**：一键在线采集、闭环仿真、可视化控制窗口降低了数据采集和算法验证门槛。
- **真实气象与生态映射**：使用真实气象数据和云南地形/植被/动物资产，较纯合成仿真更接近真实环境。
- **标注与划分规范**：提供 15 类目标 3D 边界框标注和统一数据划分，便于复现与公平比较。
- **Benchmark 统一性较好**：统一跟踪器、backbone 和特征压缩设置，便于比较不同协同融合策略。

## 8. 不足与局限

- **仿真到现实的域差距仍存在**：数据虽基于真实世界映射和真实气象，但全部来自仿真器，sim-to-real 泛化能力尚未验证。
- **仅采集一个 ELH 任务**：数据集只包含野生动物保护任务，其他 ELH 任务需用户自行采集，数据层面的 ELH 覆盖有限。
- **Benchmark 未真正评估 ELH 能力**：实验仅验证协同跟踪，未评估长期规划、持久状态维护、动态目标切换、任务重分配等 ELH 核心能力。
- **实验覆盖不足**：缺少跨数据集比较、按天气/地形/编队/传感器数量的消融、通信带宽影响分析、失败案例分析。
- **算力与训练细节缺失**：未报告 GPU 型号、数量、训练时长、超参数和重复实验，复现成本与结论稳健性不明确。
- **统计与标注信息有限**：场景轨迹数、传感器数量与帧数统计口径说明不足；标注主要为 3D 边界框，缺少任务指令、长时程状态或目标切换等 ELH 相关标注。
- **数据使用门槛高**：3.62T 数据规模对存储、传输和训练资源要求较高，可能限制广泛使用。
- **平台依赖特定工具链**：依赖 UE5.2、U2USim、ROS 2 等，工程部署和二次开发存在一定门槛。

（完）
