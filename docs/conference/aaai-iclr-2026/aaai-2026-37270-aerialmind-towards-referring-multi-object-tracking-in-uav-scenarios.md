---
title: "AerialMind: Towards Referring Multi-Object Tracking in UAV Scenarios"
title_zh: AerialMind：面向无人机场景的指代多目标跟踪
authors: "Chenglizhao Chen, Shaofeng Liang, Runwei Guan, Xiaolou Sun, Haocheng Zhao, Haiyun Jiang, Tao Huang, Henghui Ding, Qing-Long Han"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/37270/41232"
tags: ["query:uav-vision"]
score: 4.0
evidence: 面向语言引导多目标跟踪的无人机航拍视觉感知
tldr: 针对现有指代多目标跟踪研究多局限于地面视角、难以兼顾大范围场景理解与路径规划的问题，本文提出面向无人机场景的指代多目标跟踪任务与方法AerialMind，利用自然语言指令在航拍视角下完成目标检测与跟踪。工作构建了相应的数据与评测体系，并验证方法在航拍场景中的有效性，推动无人机具身智能与自然语言交互感知研究。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有指代多目标跟踪研究局限于地面视角，难以覆盖大范围航拍场景。
method: 构建无人机指代多目标跟踪数据集与AerialMind方法，用语言指令引导航拍目标检测跟踪。
result: 在航拍视角下实现语言引导的目标检测与跟踪，并建立相应评测基准。
conclusion: 为无人机具身智能中的语言交互视觉感知提供平台与基准。
---

## Abstract
Referring Multi-Object Tracking (RMOT) aims to achieve precise object detection and tracking through natural language instructions, representing a fundamental capability for intelligent robotic systems. However, current RMOT research remains mostly confined to ground-level scenarios, which constrains their ability to capture broad-scale scene contexts and perform comprehensive tracking and path planning. In contrast, Unmanned Aerial Vehicles (UAVs) leverage their expansive aerial perspectives and superior maneuverability to enable wide-area surveillance. Moreover, UAVs have emerged as critical platforms for Embodied  Intelligence, which has given rise to an unprecedented demand for intelligent aerial systems capable of natural language interaction. 
To this end, we introduce AerialMind, the first large-scale RMOT benchmark in UAV scenarios, which aims to bridge this research gap.  To facilitate its construction, we develop an innovative semi-automated collaborative agent-based labeling assistant (COALA) framework that significantly reduces labor costs while maintaining annotation quality. Furthermore, we propose HawkEyeTrack (HETrack), a novel method that collaboratively enhances vision-language representation learning and improves the perception of UAV scenarios. Comprehensive experiments validated the challenging nature of our dataset and the effectiveness of our method.

---

## 论文详细总结（自动生成）

# 论文总结：AerialMind：面向无人机场景的指代多目标跟踪

## 1. 核心问题与整体含义

- **研究背景**：指代多目标跟踪（RMOT）通过自然语言指令在视频中检测并跟踪指定目标，是智能机器人从“被动感知”走向“主动理解”的关键能力。
- **核心问题**：现有 RMOT 研究几乎完全局限于地面视角，难以覆盖大范围场景上下文，也不利于全局跟踪与路径规划；而无人机（UAV）具有广域俯视、高机动性等优势，是具身智能的重要平台，却缺乏面向航拍场景的大规模 RMOT 基准与方法探索。
- **整体含义**：论文提出 **AerialMind**，定位为首个面向 UAV 场景的大规模 RMOT 基准数据集，并配套半自动标注框架 **COALA** 与基线方法 **HawkEyeTrack（HETrack）**，旨在推动空中语言引导感知与无人机具身智能研究。
- **核心挑战**：航拍视角带来外观剧烈变化、复杂空间关系、动态场景与光照变化，以及更丰富的指代表达语义；论文还首次在 RMOT 领域引入逐帧属性标注与属性化评测。

## 2. 方法论

### 2.1 总体思路

- 论文工作包含三部分：**AerialMind 数据集构建**、**COALA 半自动标注框架**、**HETrack 跟踪方法**。
- HETrack 的核心思想是：视觉特征的结构化过程与语言引导过程不应是彼此独立的阶段，而应深度交织、协同演化；同时针对无人机小目标感知中高分辨率特征图有效感受野不足的问题，引入尺度自适应上下文细化。

### 2.2 COALA 标注框架

COALA 采用四阶段多智能体协同流程：

1. **场景理解与提示生成（SUP-Agent）**：以关键帧为输入，利用大语言模型的少样本视觉问答能力生成场景语义摘要，包括关键目标、属性和空间布局，并形成模板化场景提示。
2. **半自动目标标注（SOL-Agent）**：标注者阅读场景摘要并选择语言描述，只需在目标实例上点击起止两个时刻即可定义指代事件的时间区间；系统基于已有检测框逐帧关联边界框轨迹，实现“点击即定义”，减少逐帧操作。
3. **一致性检查（CC-Agent，可选）**：基于 LLM 对视觉特征、语言描述与轨迹运动模式（速度、方向变化等）进行跨模态时空逻辑推理，验证标注匹配度，未通过者返回修正。
4. **表达扩展（EE-Agent）**：以已验证表达为“语义种子”，生成语法和词汇不同但语义等价的新表达，最后由人工复核，过滤 LLM 幻觉与错误。

### 2.3 HETrack 方法

- **协同演化融合编码器（CFE）**：
  - 视觉主干输出多尺度特征金字塔；文本编码器输出词级特征与句子级全局特征。
  - CFE 堆叠若干块，每块包含**双向融合层（BFL）**与**可变形编码层（DEL）**。
  - BFL 通过多头注意力让视觉特征与词级特征相互更新，并配合残差连接：视觉为语言概念提供具体锚点，语言为视觉特征提供目标性引导。
  - DEL 随后进行模态内空间关系建模；重复若干次后得到协同演化后的视觉表示。
  - 最后利用句子级特征经 MLP 投影后做交叉注意力调制，使模型把握整体指代意图。
- **尺度自适应上下文细化（SACR）**：
  - 插入在编码器与解码器之间，针对最高分辨率特征图，先并行使用 1×1 卷积与膨胀率为 6、12、18 的 3×3 空洞卷积并拼接，以在不损失空间分辨率的情况下聚合多尺度上下文。
  - 再通过全局平均池化、一维卷积和 Sigmoid 获得通道权重，进行通道级重标定；一维卷积核大小由通道数自适应取最近奇数，以增强小目标相关通道、抑制背景噪声。
- **语义引导与解码**：
  - 检测查询经词级特征交叉注意力增强后，与跟踪查询拼接送入解码器，学习目标表示。
- **损失函数**：分类焦点损失、L1 损失、GIoU 损失与指代匹配损失加权组合。

## 3. 实验设计

- **数据集与场景**：
  - **AerialMind**：基于 VisDrone 与 UAVDT 扩展，共 93 段视频、24.6K 指代表达、293.1K 目标实例、约 46.14M 边界框标注；包含 752 条无目标表达和 458 条推理表达，并带逐帧属性标注。
  - 训练集为 VisDrone 的 63 段序列，域内测试集为剩余 17 段；跨域测试集为 UAVDT 的 13 段代表性序列。
  - 额外在 **Refer-KITTI-V2** 地面指代跟踪数据集上验证泛化性。
- **评测指标**：
  - 主指标为 HOTA，并报告 DetA、AssA、LocA。
  - 提出属性化复合指标 **HOTAS**（场景鲁棒性：夜间、遮挡、低分辨率）与 **HOTAM**（运动韧性：视角变化、尺度变化、快速运动、相机旋转）。
- **对比方法**：
  - AerialMind 上对比 MOTR-V2、TransRMOT、TempRMOT、CDRMT、MGLT。
  - Refer-KITTI-V2 上对比 TransRMOT、TempRMOT、CDRMT、SKTrack、HFF-Track。
- **实验类型**：域内评测、跨域评测、逐属性对比、地面数据集泛化评测、组件消融、融合策略消融及定性可视化。

## 4. 资源与算力

- 论文明确说明训练部署在 **8 块 NVIDIA A100 GPU** 上，**batch size 为 1**，训练 **100 个 epoch**。
- 未报告具体训练总时长、GPU 小时数、参数量、FLOPs、推理速度或在线跟踪延迟。
- 因此，算力信息仅部分透明，复现成本和实际无人机部署可行性难以直接评估。

## 5. 实验数量与充分性

- **实验规模**：大致包括 5 组主要实验：
  1. 域内与跨域主表对比（6 个方法 × 6 项指标）；
  2. 逐属性性能对比（7 类属性 × 6 个模型）；
  3. Refer-KITTI-V2 泛化对比（6 个方法）；
  4. CFE/SACR 组件消融（4 种配置）；
  5. 语义引导融合策略消融（4 种策略）。
  另有定性示例展示夜间、小目标、复杂空间关系和隐式推理场景。
- **充分性**：实验覆盖域内、跨域、地面数据集、细粒度属性和模块消融，维度较全面；消融结果清晰显示 CFE 与 SACR 均有贡献，CFE 影响更大。
- **客观性与公平性**：
  - 与多个公开 SOTA 方法比较，并报告多项指标，整体较客观。
  - 但未说明各基线是否在相同算力、相同调参预算下重新训练；未报告多次运行的均值/方差或统计显著性。
  - 属性指标仅在测试集上评估，未说明属性标注者一致性。
  - 未对无目标表达、推理表达、长尾时序事件进行分组定量分析。
  - Refer-KITTI-V2 上 HETrack 的 HOTA 为 35.40%，低于 SKTrack 的 35.29%？实际略高，但低于 HFF-Track 的 36.18%，论文仅称“有竞争力”，表述基本客观。

## 6. 主要结论与发现

- AerialMind 具有显著挑战性：航拍外观变化、复杂空间关系、动态场景和多样指代表达使现有 RMOT 方法性能有限。
- HETrack 在 AerialMind 域内取得 **31.46% HOTA**，优于对比方法；在跨域测试集取得 **31.60% HOTA**，并在 HOTAS、HOTAM 等属性指标上领先。
- 在低分辨率、快速运动和夜间等挑战属性上，HETrack 优势尤其明显。
- 消融表明 CFE 与 SACR 均有效：移除两者后 HOTA 降至 26.41%，单独移除 CFE 降至 28.27%，单独移除 SACR 降至 29.89%。
- 跨域 HOTA 反而高于域内，作者解释为 UAVDT 以车辆为主、语义空间更简单，而 VisDrone 类别更多、表达更复杂；这也说明 AerialMind 具有分布多样性和预训练价值。
- 在 Refer-KITTI-V2 上表现具有竞争力，说明方法对地面指代跟踪也有一定通用性。
- COALA 可在保证标注质量的同时显著降低人工成本，但论文未给出标注效率与质量的定量对比。

## 7. 优点

- **任务与基准新颖**：首个大规模 UAV 场景 RMOT 基准，填补航拍指代跟踪空白。
- **数据规模与语义丰富**：表达数量、实例数和标注量显著超过现有数据集，并包含无目标表达、推理表达和跨域场景。
- **评测体系细致**：首次引入逐帧属性标注及 HOTAS/HOTAM 指标，可诊断场景诱发与运动诱发挑战。
- **标注框架有工程价值**：COALA 将 LLM 场景理解、点击式半自动标注、跨模态一致性检查和表达扩展结合，兼顾效率、质量与语言多样性。
- **方法设计合理**：CFE 的双向协同融合避免早期融合的模态鸿沟和晚期融合的“事后修正”；SACR 轻量且针对无人机小目标有效感受野不足的问题。
- **实验维度较全面**：涵盖域内、跨域、地面数据集、属性分析和多组消融，结论有较好支撑。

## 8. 不足与局限

- **算力与效率信息不足**：仅报告 8×A100、batch size 1、100 epochs，缺少训练时长、参数量、FLOPs、FPS 和在线延迟，难以评估实时无人机部署可行性。
- **实验统计严谨性有限**：未报告多次运行方差、置信区间或显著性检验；基线调参与训练预算是否完全对齐未说明。
- **评测覆盖仍有缺口**：未对无目标表达、推理表达和长时序长尾事件做专门分组定量评估；属性评估仅限测试集，缺少标注一致性分析。
- **跨域结论受数据分布影响**：UAVDT 以车辆为主，跨域提升可能部分源于语义简化，不能完全等同于复杂航拍场景泛化能力。
- **定位精度存在折衷**：HETrack 的 DetA 提升明显，但 LocA 为 82.77%，略低于部分对比方法，说明小目标定位精度仍有改进空间。
- **方法创新偏模块化**：整体建立在 Deformable DETR/MOTR 范式上，CFE 与 SACR 属于有效但相对常规的融合与上下文增强模块。
- **应用验证不足**：论文动机提到路径规划与具身智能，但实验未涉及真实无人机飞行闭环、在线规划或嵌入式部署。
- **数据偏差风险**：数据集基于 VisDrone/UAVDT 扩展，可能继承原有检测框与类别分布偏差；COALA 中一致性检查为可选阶段，可能影响不同子集标注质量的一致性。

（完）
