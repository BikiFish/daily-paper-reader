---
title: "CoT-VLNBench: A Benchmark for Visual Chain-of-Thought Reasoning in Vision-Language-Navigation Robots"
title_zh: CoT-VLNBench：面向视觉语言导航机器人的视觉思维链推理基准
authors: "Xiao Zhao, Chang Liu, Ruiteng Ji, Zheyuan Zhang, Mingxu Zhu, Linna Song, Zhe Ren, Luo Qingliang, YuHang Gao, Zhaolong Du, Chufan Guo, Kuifeng Su"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/40980/44941"
tags: ["query:uav-vision"]
score: 5.0
evidence: 面向视觉语言导航机器人思维链推理的基准
tldr: 针对现有机器人数据集偏重传统三维感知与预测任务、缺乏视觉语言导航推理支持的问题，本文提出CoT-VLNBench，首个面向四足机器人导航中视觉思维链推理的大规模基准与数据集。其涵盖室内外多样场景、多步导航轨迹与丰富自然语言指令，为评测视觉语言模型的导航推理能力提供统一平台。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有机器人数据集偏重三维感知预测，缺乏视觉语言导航推理的评测支持。
method: 构建首个面向四足机器人视觉语言导航思维链推理的大规模基准与数据集。
result: 数据集覆盖室内外多样场景、多步轨迹与丰富语言指令，支撑系统评测。
conclusion: 为视觉语言导航中的可解释推理研究提供标准化评测基础。
---

## Abstract
Recent advances in vision language models (VLMs) have demonstrated remarkable potential in embodied navigation tasks. However, existing robot-centric datasets primarily focus on traditional 3D tasks such as perception and prediction, lacking adequate support for vision-language tasks. Vision-language-navigation (VLN) is a key capability for achieving human-like and interpretable navigation in complex environments. In this study, we present CoT-VLNBench, the first large-scale benchmark and dataset designed for chain-of-thought (CoT) reasoning in quadruped robot navigation. Our dataset encompasses a diverse range of indoor and outdoor scenes, multi-step navigation trajectories, and rich natural language instructions, all annotated with fine-grained CoT reasoning traces. Specifically, it contains 175K frames, 5.25M 3D bounding boxes, and 875K vision–question–answer (VQA) pairs. This comprehensive resource enables thorough evaluation of embodied agents’ perceptual and step-by-step reasoning abilities. Furthermore, we propose a novel CoT-VLN model, a state-of-the-art 7B VLN model that integrates visual, linguistic, and reasoning modules, to facilitate interpretable and effective navigation. Extensive experiments demonstrate that our approach significantly outperforms existing non-VLMs baselines on the new benchmark, underscoring the importance of CoT-VLN in embodied navigation. We hope that CoT-VLNBench will serve as a valuable resource to advance research at the intersection of robotics, vision, language, and reasoning.

---

## 论文详细总结（自动生成）

## 1. 论文的核心问题与整体含义

- **研究背景**：视觉语言模型（VLM）在具身导航中展现出将视觉感知与自然语言理解结合的潜力，但现有机器人中心数据集多聚焦于三维感知、检测、跟踪或预测任务，缺乏对视觉语言导航（VLN）及可解释逐步推理的支持。
- **核心问题**：现有机器人数据集缺少细粒度的思维链（CoT）标注，难以评估智能体如何根据复杂、多步语言指令做出可解释的导航决策；同时，高层语言指令与低层导航动作之间缺乏显式推理桥梁。
- **论文主张**：提出 **CoT-VLNBench**，号称首个面向四足机器人室内外导航的大规模视觉 CoT 推理基准与数据集；并基于该数据提出 **CoT-VLN** 模型，以“视觉感知—语言理解—逐步推理—轨迹预测”的方式提升导航的可解释性与准确性。
- **整体含义**：论文试图将 CoT 范式从自然语言/自动驾驶领域迁移到机器人 VLN 场景，为具身智能提供同时评估“感知、推理、决策、轨迹输出”的统一平台。

## 2. 方法论：核心思想与关键技术细节

### 2.1 数据采集与标注体系

- **平台**：使用 Unitree Go2 机器人采集数据，论文称其为轮式四足机器人平台，覆盖室内外环境。
- **传感器配置**：
  - Hesai XT32 旋转式 3D LiDAR，10 Hz；
  - 5 个 1920×1080、150° FOV 相机，360° 环绕覆盖，10 Hz；
  - IMU/GNSS 融合位姿，500 Hz；
  - 使用 PTP 时间同步，数据以 MCAP 格式记录。
- **场景与规模**：60 个场景，包含路口、人行道、地铁入口等密集人群场景；每段约 300 秒连续数据，10 Hz 采样。论文称包含 175K 帧、5.25M 3D 边界框、875K VQA 对（但正文不同位置存在 3.5M、8.75M pairs 等不一致表述）。
- **3D 标注**：以 LiDAR 坐标中的长方体表示，感知范围 30 米；类别包括 Car、Bus、Bicycle、Pedestrian、Half-body、Cone；直接以 10 Hz 标注，而非从 5 Hz 插值。
- **定位**：融合 GNSS/IMU 与 SLAM 重定位，输出 WGS84 坐标及 roll/pitch/yaw，实现自车坐标系与世界坐标系转换。
- **状态抽象**：
  - Servo status：`Keep / Accelerate / Decelerate / Stop`；
  - Path status：`Right Turn / Left Turn / Straight / IDLE`；
  - 用于将高自由度未来轨迹抽象为有限语义选项，降低推理与评测歧义。

### 2.2 CoT 标注生成流程

- 采用 GPT-4.1 分阶段生成 VQA 推理，再经规则与人工审核修正。
- 推理链分为四步：
  1. **Environmental Perception**：描述天气、时间、场景类型、整体方位与场景上下文；
  2. **Key Agents Analysis**：分析静态道路特征与可移动对象，引入深度、位置等 3D 空间信息；
  3. **Walking Decision Reasoning**：以多选题形式输出 Servo status 与 Path status，并给出决策理由；
  4. **Trajectory Prediction Output**：输出未来 3 秒、每 0.5 秒一个点共 6 个 waypoint。
- 图像输入按 Omnidrive 方式拼接：左前+右前拼接，左后+后+右后拼接。
- 最终将视觉输入、文本推理与动作轨迹映射到统一序列空间，支持端到端 SFT 学习。

### 2.3 CoT-VLN 模型与训练

- 基座模型：**Qwen2.5-VL 7B**。
- 模型整合视觉、语言与推理模块。
- 训练策略：冻结图像编码器，仅训练投影层与语言模型，采用监督微调（SFT）。
- 推理触发：训练中使用关键词 “think” 触发逐步 CoT；非推理模型直接输出答案。
- 轨迹评测公式：对每个未来时间点计算预测点与真值点的 L2 距离，并对 1/2/3 秒及平均误差进行统计。

## 3. 实验设计

- **数据集/场景**：使用自建 CoT-VLNBench，来自 Go2 平台，覆盖室内外 60 个场景；benchmark 划分为 140K 训练实例（80%）与 35K 验证实例（20%）。
- **任务定义**：开放环轨迹预测，预测未来 3 秒内 6 组轨迹点（0.5 秒间隔）；同时评估 CoT 推理质量。
- **对比模型**：
  - VLM：InternVL3-8B、Qwen2.5-VL、Janus-Pro、LLaVA-1.6；
  - 三种设置：纯语言非推理（LN）、视觉语言非推理（VLN non-reasoning）、视觉语言推理（VLN reasoning）；
  - 非 VLM 轨迹预测方法：SparseDrive、DiffusionPlanner；
  - 提出方法：CoT-VLN（基于 Qwen2.5-VL）。
- **评价指标**：
  - 轨迹预测：1s、2s、3s 及平均 L2 误差，越低越好；
  - CoT 质量：使用 GPT-4.1 作为自动评审，按事实准确性、逻辑一致性、语义完整性打 1–100 分。
- **实验目的**：验证视觉输入、语言输入与显式 CoT 推理对导航轨迹预测的贡献，并比较 VLM 与传统非 VLM 方法。

## 4. 资源与算力

- 论文明确提到：所有模型在 **8 张 NVIDIA L40 GPU** 上训练。
- 未明确说明：
  - 具体训练时长或总 GPU 小时；
  - 各模型的训练超参数、batch size、epoch 数；
  - 数据采集与人工标注的人力成本；
  - 推理评测的算力开销。
- 因此算力信息仅部分透明，无法据此完整复现训练成本。

## 5. 实验数量与充分性

- 主要实验大致包括：
  - 4 个 VLM × 3 种设置（LN 非推理、VLN 非推理、VLN 推理）× 4 个时间指标，约 12 组轨迹预测配置；
  - 4 个 VLM 的 GPT-4.1 CoT 质量评审；
  - 2 个非 VLM 基线 + 本文方法的对比；
  - 视觉/语言/推理三个因素的受控比较。
- **充分性**：
  - 优点：具备基本的模态消融（有/无视觉）和推理消融（有/无 CoT），并引入非 VLM 基线，能支撑“视觉+语言+推理均重要”的结论。
  - 不足：仅在一个自建 benchmark 上评测，缺少跨数据集泛化实验；未逐步消融 CoT 四个阶段各自的贡献；未报告多次运行的均值/方差或显著性检验；未进行闭环导航成功率、真实机器人部署或人工主观评测。
- **公平性**：
  - 各 VLM 在同一数据与训练框架下比较，具有一定可比性；
  - 但非 VLM 方法经过适配修改（如去除车道编码），与 VLM 的输入/训练条件不完全对等；
  - GPT-4.1 作为评审可能带来模型偏好偏差，且文中主观评分与 L2 指标存在不一致案例。

## 6. 主要结论与发现

- 所有模型在 **VLN + CoT 推理**设置下取得最佳轨迹预测精度；Qwen2.5-VL 平均 L2 误差最低，为 **0.29 m**。
- 去掉 CoT 推理后性能下降：论文称 Qwen2.5-VL 非推理设置下降约 13.7%（0.04 m）；平均而言，无推理模型平均 L2 误差增加约 8.8%。
- 去掉视觉输入、仅用语言信息时性能进一步下降；论文称缺少视觉输入导致约 13.5% 的准确率下降（注意文中指标术语在 accuracy 与 L2 error 间存在混用）。
- GPT-4.1 评审中 Qwen2.5-VL 得分最高（75.67），说明其 CoT 输出在事实性、逻辑性与完整性上较好。
- 与传统非 VLM 方法相比，CoT-VLN 优于 SparseDrive（0.42 m）和 DiffusionPlanner（0.37 m），表明 VLM 在开放场景中可通过推理生成更准确轨迹。
- 总体结论：视觉与语言信息结合显式逐步推理，对鲁棒、可解释的具身导航至关重要；缺失任一模态或推理能力都会导致明显性能下降。

## 7. 优点

- **数据资源亮点**：
  - 面向四足机器人室内外导航，提供 360° 多相机、LiDAR、IMU/GNSS 多模态数据；
  - 3D 边界框规模较大，且以 10 Hz 直接标注；
  - 首次系统提供面向 VLN 的细粒度四阶段 CoT 标注与 VQA 对。
- **方法设计亮点**：
  - 将 CoT 明确分解为环境感知、关键目标分析、决策推理、轨迹输出，推理链与最终 waypoint 对齐；
  - 用 Servo status / Path status 多选题抽象高自由度运动，降低标注与评测歧义；
  - 同时评估轨迹精度与推理质量，兼顾客观指标和可解释性。
- **实验设计亮点**：
  - 设置语言-only、视觉语言非推理、视觉语言推理三类对照，较清晰地分离视觉与推理贡献；
  - 引入自动驾驶非 VLM 基线，展示 VLM 在开放机器人场景中的优势。

## 8. 不足与局限

- **数据统计不一致**：摘要、引言、数据章节中 3D 边界框数量存在 5.25M 与 3.5M 不一致；VQA 对存在 875K 与 8.75 million pairs 不一致；benchmark 的 140K+35K 实例与 VQA 对/帧数关系不够清晰。
- **定义不一致**：Path status 在公式中为 `Right Turn / Left Turn / Straight / IDLE`，但图 4 提示中出现 `RIGHT_CHANGE / LEFT_CHANGE` 等额外类别；模型数量称“5 个主流 VLM”，实际列出 4 个。
- **评测局限**：仅做开放环 L2 轨迹误差评测，不能直接代表闭环导航成功率、碰撞率、指令遵循率或真实部署安全性。
- **实验覆盖有限**：仅单一自建 benchmark，缺少跨数据集、跨机器人平台、跨场景泛化实验；缺少对 CoT 各步骤的逐步消融和错误分析。
- **标注偏差风险**：CoT 由 GPT-4.1 生成并经人工审核，可能继承 LLM 幻觉、表达偏差与标注者主观性；未报告标注一致性指标。
- **评审偏差**：使用 GPT-4.1 作为 CoT 质量评审，存在自动评审偏好；且主观评分与 L2 客观指标出现不一致。
- **应用限制**：数据涉及行人与真实场景，可能存在隐私与伦理问题；轮式四足平台与纯四足/其他机器人形态的迁移性未验证；算力与训练细节不完整，复现成本不透明。
- **“首个”主张需谨慎**：论文称首个大规模四足机器人 CoT VLN 基准，但需结合更广泛文献与公开资源进一步核验。

（完）
