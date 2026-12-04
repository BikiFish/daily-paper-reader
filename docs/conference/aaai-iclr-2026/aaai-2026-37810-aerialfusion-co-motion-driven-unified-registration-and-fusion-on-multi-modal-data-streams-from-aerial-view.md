---
title: "AerialFusion: Co-Motion-Driven Unified Registration and Fusion on Multi-modal Data Streams from Aerial View"
title_zh: AerialFusion：基于共运动驱动的空中视角多模态数据流统一配准与融合
authors: "Junhui Qiu, Xiang Xiang, Hongyun Wang, Jiaqi Gui"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37810/41772"
tags: ["query:uav-vision"]
score: 5.0
evidence: 面向无人机跨模态场景感知的多模态视觉流配准与融合
tldr: 无人机跨模态感知依赖多模态视觉流的配准与融合，但动态背景与运动目标使联合时空表征学习困难，且缺乏大规模标注基准。作者提出AerialFusion，基于共运动线索挖掘模态不变特征，实现时空一致的配准与融合，并构建面向无人机平台的多模态视觉流基准。该工作增强了无人机场景信息表征，为跨模态视觉感知提供支撑。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 无人机跨模态感知需配准融合多模态视觉流，但动态场景建模难且缺乏大规模基准。
method: 提出共运动驱动的统一配准与融合框架，基于运动感知挖掘模态不变共性特征。
result: 实现时空一致的配准与融合，并构建面向无人机平台的多模态视觉流基准。
conclusion: 增强了无人机跨模态场景信息表征能力，支撑视觉感知任务。
---

## Abstract
Aerial multi-modal visual streams registration and fusion can generate more comprehensive scene information representations for UAVs' cross-modal perception. However, current challenges lie primarily in the essential difficulty of joint spatiotemporal representation learning from dynamic background and moving targets, and a critical shortage exists in large-scale, well-annotated multi-modal visual streams benchmark for UAV platforms. In this paper, we propose AerialFusion, a co-motion-driven unified UAVs visual streams registration and fusion that fully mines modality-invariant common features based on motion-aware, enabling spatiotemporally coherent registration and fusion.  Specifically, 1) a Skewed Motion Distribution Field Co-Motion-Driven Image Registration, 2) a Co-Motion Generative Fusion, 3) a Streams-based Unified Learning. Furthermore, we introduce EUM3D, a registration and fusion benchmark for UAVs cross-modal perception. This benchmark contains 60 synchronized visible-infrared visual streams, or 122k spatially and temporally aligned pairs, most of which were taken at low-light scenes. And EUM3D provides pixel-level alignment guarantees via perspective-transform ground-truth. Extensive experiments reveal that AerialFusion surpasses current focus on image and static background fusion methods in aerial sequence scenarios, addressing spatiotemporal mismatches while suppressing cross-modal interference.

---

## 论文详细总结（自动生成）

# AerialFusion 论文结构化总结

## 1. 核心问题与整体含义

- **研究背景**：无人机跨模态感知通常需要融合可见光与红外视觉流。可见光提供纹理与色彩细节，红外提供热辐射与轮廓信息，二者互补可提升复杂环境下的场景表征能力。
- **核心问题**：空中多模态视觉流的配准与融合面临三重困难：
  - 场景中同时存在**动态背景与运动目标**，传统面向静态图像或静态背景视频的方法难以保持时空一致；
  - 双模态传感器光轴不同带来**视差效应**，配准与融合相互影响；
  - 缺乏面向无人机平台、具有精确时空对齐标注的**大规模多模态视觉流基准**。
- **整体含义**：论文提出 AerialFusion，以“共运动”线索挖掘模态不变特征，将配准与融合统一到流式学习框架中，并构建 EUM3D 数据集，为无人机跨模态感知提供方法与时序对齐基准支撑。

## 2. 方法论

### 2.1 核心思想

- 利用可见光与红外序列中共同存在的运动/静止趋势作为跨模态不变线索，构建**偏态运动分布场 SMDF**，增强特征描述并指导配准与融合。
- 采用**流式统一学习**：在连续帧序列上学习平滑的透视变换和融合结果，减少逐帧独立处理造成的时空不连续与离散伪影。

### 2.2 关键技术流程

- **特征提取与轨迹生成**：
  - 对可见光帧序列和红外帧序列分别用 VGG 类骨干提取关键点与描述子；
  - 通过帧间匹配建立特征轨迹集合，得到跨帧双射对应关系。
- **Kalman 滤波预测**：
  - 对当前时刻关键点位置进行预测，以平滑关键点轨迹，公式中综合初始估计、状态转移矩阵、观测矩阵和 Kalman 增益。
- **SMDF 偏态运动分布场**：
  - 对每个关键点量化运动倾向，计算加权帧间位移；
  - 用**偏态正态分布 SND** 建模特征运动/静止状态：
    - 当偏态参数趋近 0 时，退化为普通正态分布，表示特征准静止；
    - 当偏态参数非 0 时，表示特征处于运动状态；
  - 通过局部邻域采样构造运动概率描述子，并与上一帧描述子线性组合，得到**模态不变运动特征增强描述子**；
  - 再经 MLP 编码、self-attention 与 cross-attention 构建跨模态匹配分配矩阵。
- **Co-Motion 生成式融合**：
  - 配准后的可见光/红外帧进入双分支生成器，经 3×3 卷积和注意力得到 Q、K、V；
  - 将 SMDF 概率与注意力特征加权融合，并拼接可见光注意力、红外注意力与 SMDF 特征；
  - 判别器由两个 3×3 卷积、一个 5×5 卷积、三层全连接和 Softmax 构成；
  - 生成器损失包括 SMDF 梯度损失、SSIM 结构损失、内容损失和对抗损失；判别器损失用于区分可见光/红外域，训练中采用 c→1、d→0 的参数策略。
- **流式统一学习**：
  - 配准损失使用平滑透视变换真值监督，修正特征匹配误差并避免依赖深度真值；
  - 融合损失在连续帧上联合优化，使配准与融合在时空上保持一致。

## 3. 实验设计

### 3.1 数据集与场景

- **相对位姿估计**：
  - MegaDepth-1500：单模态相对位姿基准；
  - EUM3D：多模态可见光-红外视觉流基准。
- **多模态视觉流配准**：
  - LLVIPraw：15 对可见光-红外视频，主要为夜间街道/人行道场景，无时空配准；
  - VTUAV：500 对同步可见光-红外无人机视频，低空跟踪场景；
  - EUM3D：中空中规划航线采集，包含大量昼夜同场景可见光-红外视频。
- **多模态视觉流融合**：
  - 同样在 LLVIPraw、VTUAV、EUM3D 上进行。
- **EUM3D 基准**：
  - 60 条同步可见光-红外视觉流，约 122k 时空对齐图像对；
  - 多数为低光场景；
  - 可见光传感器 3840×2160@30fps，红外传感器 640×512、8–14µm、约 30fps；
  - 飞行高度约 100–500m，速度约 5–15m/s；
  - 时间校准误差小于 35ms，并通过透视变换真值提供像素级对齐。

### 3.2 对比方法与指标

- **相对位姿估计**：
  - 对比 DKM、RoMa、LoFTR、ASpanFormer、Xfeat*、RDD*、SuperPoint+SuperGlue、SuperPoint+LightGlue、DISK+LightGlue、DeDoDe-V2-G+LightGlue、RDD+LightGlue、ALIKED+SemaGlue 等；
  - 指标为 @5° 和 @15° 下的 AUC，使用 RANSAC 估计本质矩阵。
- **配准**：
  - 对比半稠密方法 LoFTR、ASpanFormer、Xfeat*、RDD*，以及多种稀疏学习匹配器组合；
  - 指标为 MSE、MEE、CC、SSIM。
- **融合**：
  - 对比 SuperFusion、UMF-CMGR、CrossRAFT、MURF、TIMFusion、C2RF；
  - 指标为 EN、SD、QAB/F、QSSIM。
- **消融**：
  - 在 EUM3D 上分别移除 SMDF、配准损失 Lreg、融合损失 LSMDF，并分别评估配准与融合性能。

## 4. 资源与算力

- 论文正文和实验部分**未明确说明**使用的 GPU 型号、GPU 数量、训练时长、参数量或推理速度等算力与效率信息。
- 因此无法从文中判断训练成本、实时性以及大规模部署可行性；这一点对复现和工程应用评估构成限制。

## 5. 实验数量与充分性

- **实验规模**：
  - 相对位姿估计：2 个数据集，约 12 类方法对比；
  - 配准：3 个数据集，约 10 类方法对比；
  - 融合：3 个数据集，约 7 类统一配准融合方法对比；
  - 消融：EUM3D 上 4 种变体，分别覆盖配准和融合两个阶段。
- **充分性**：
  - 覆盖单模态/多模态、白天/夜间/低光、地面/低空/中空、动态场景与静态背景方法对比，实验面较广；
  - 配准与融合均报告多指标，且包含可视化结果；
  - 消融验证了 SMDF、Lreg、LSMDF 的作用。
- **客观性与公平性**：
  - 相对位姿实验统一使用 640×480 分辨率和 top-2048 特征，配准实验使用 RANSAC，融合实验使用未做视差预处理的原始数据，具有一定可比性；
  - 但论文未报告多次运行的均值/方差、显著性检验或超参数搜索细节，公平性仍有限；
  - 消融仅在 EUM3D 上进行，跨数据集消融不足；
  - 配准消融中完整模型与部分变体差距较小，是否具有统计显著性未讨论。

## 6. 主要结论与发现

- AerialFusion 在相对位姿估计、配准和融合任务上整体优于现有多数图像级或静态背景方法。
- 在 EUM3D 上，AerialFusion 相对位姿估计达到 @5° 62.62、@15° 69.97，优于 RDD+LightGlue 等强基线。
- 配准方面，在 LLVIP、VTUAV、EUM3D 上整体取得较优或竞争力较强的 MSE、MEE、CC、SSIM，尤其在夜间和低光多模态场景中表现突出。
- 融合方面，在多数指标上优于 SuperFusion、UMF-CMGR、CrossRAFT、MURF、TIMFusion、C2RF，能够较好保留多模态纹理与轮廓。
- 消融表明 SMDF 对融合性能贡献明显，完整模型在配准和融合上均取得最佳或接近最佳结果，验证了共运动建模与流式统一学习的必要性。

## 7. 优点

- **方法创新性**：将“共运动”作为跨模态不变线索，用偏态正态分布统一建模运动与静止特征，思路具有针对性。
- **配准与融合统一**：不是简单串联配准和融合，而是通过 SMDF 在特征层和融合层建立耦合。
- **流式学习设计**：面向连续视觉流学习平滑变换与融合，契合无人机连续感知场景。
- **数据贡献**：EUM3D 提供 60 条同步可见光-红外流、约 122k 对齐对，并强调低光场景和像素级透视变换真值，填补了空中多模态配准融合基准不足。
- **实验覆盖较广**：涵盖 MegaDepth-1500、LLVIPraw、VTUAV、EUM3D，对比 dense、semi-dense、sparse 多类方法，并提供定性与定量结果。
- **挑战场景针对性强**：明确处理动态背景、运动目标、低光、视差和跨模态干扰。

## 8. 不足与局限

- **算力与效率信息缺失**：未报告 GPU 型号/数量、训练时长、模型参数量、推理帧率，难以评估实时性与部署成本。
- **数据集规模与多样性有限**：EUM3D 仅 60 条流，采集区域主要集中在 HUST 与武汉地区，场景、天气、传感器配置多样性可能不足。
- **下游任务验证不足**：论文强调无人机跨模态感知，但实验主要停留在配准与融合指标，缺少检测、跟踪、导航等下游任务验证。
- **消融覆盖有限**：消融仅在 EUM3D 上进行，未在 LLVIPraw、VTUAV 等数据集重复；部分配准指标提升幅度较小，缺少显著性分析。
- **对轨迹与匹配质量依赖较强**：SMDF 依赖帧间匹配轨迹和 Kalman 预测，在长时遮挡、大位移、快速运动或纹理缺失场景下可能不稳定。
- **训练真值依赖**：配准使用透视变换真值监督，真实无人机场景中获取像素级 GT 成本较高，可能限制泛化与扩展。
- **公平性风险**：不同方法的超参数调优、训练策略和计算预算未充分披露，融合指标也可能受配准误差影响。
- **应用限制**：在强视差、传感器不同步、极端低光或红外热拖尾严重时，方法鲁棒性仍需进一步验证。

（完）
