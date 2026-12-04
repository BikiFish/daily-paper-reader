---
title: History-Enhanced Two-Stage Transformer for Aerial Vision-and-Language Navigation
title_zh: 历史增强双阶段Transformer用于空中视觉语言导航
authors: "Xichen Ding, Jianzhe Gao, Cong Pan, Wenguan Wang, Jie Qin"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/38885/42847"
tags: ["query:uav-vision"]
score: 7.0
evidence: 空中视觉语言导航与由粗到细视觉推理
tldr: 针对空中视觉语言导航智能体需要同时进行全局环境推理和局部场景理解、而现有单粒度框架难以兼顾的问题，论文提出历史增强双阶段Transformer框架HETT。该方法先融合空间地标与历史上下文预测粗粒度目标位置，再通过细粒度视觉分析精化动作。摘要表明该框架在大规模城市环境中提升了无人机目标定位与导航能力，为空中视觉语言导航提供了由粗到细的解决方案。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 空中视觉语言导航需兼顾全局环境推理与局部场景理解。
method: 提出历史增强双阶段Transformer，先粗粒度预测目标再细粒度视觉精化动作。
result: 在大规模城市环境中提升无人机目标定位与导航能力。
conclusion: 为空中视觉语言导航提供由粗到细的导航框架。
---

## Abstract
Aerial Vision-and-Language Navigation (AVLN) requires Unmanned Aerial Vehicle (UAV) agents to localize targets in large-scale urban environments based on linguistic instructions. While successful navigation demands both global environmental reasoning and local scene comprehension, existing UAV agents typically adopt mono-granularity frameworks that struggle to balance these two aspects. To address this limitation, this work proposes a History-Enhanced Two-Stage Transformer (HETT) framework, which integrates the two aspects through a coarse-to-fine navigation pipeline. Specifically, HETT first predicts coarse-grained target positions by fusing spatial landmarks and historical context, then refines actions via fine-grained visual analysis. In addition, a historical grid map is designed to dynamically aggregate visual features into a structured spatial memory, enhancing comprehensive scene awareness. Additionally, the CityNav dataset annotations are manually refined to enhance data quality. Experiments on the refined CityNav dataset show that HETT delivers significant performance gains, while extensive ablation studies further verify the effectiveness of each component.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **任务背景**：空中视觉语言导航（AVLN）要求无人机（UAV）根据自然语言指令，在大规模、非结构化的城市环境中定位并导航至目标。与室内 VLN 相比，AVLN 的动作空间更大、轨迹更长、场景更复杂，视觉—语言跨模态对齐更难维持。
- **核心矛盾**：成功的 AVLN 既需要**全局环境推理**（判断目标大致区域、长程方向），又需要**局部场景理解**（精细避障、精确动作调整）。现有 UAV 智能体多采用**单粒度框架**：局部路径规划擅长动态适应但缺乏长程推理；全局路径规划提供空间感知但缺乏精细视觉定位。
- **历史信息问题**：现有方法常通过语义分割将语义掩码投影到俯视地图来维护历史，但过度依赖分割模块，难以保留细粒度视觉细节，长轨迹中历史上下文易丢失。
- **数据质量问题**：CityNav 等数据集的指令标注由 LLM 自动生成，缺少严格人工审核，存在地标缺失、拼写错误、关键地标提取失败等噪声。
- **整体含义**：论文提出 **History-Enhanced Two-Stage Transformer（HETT）**，用“由粗到细”的两阶段导航管线连接全局规划与局部感知，并通过历史网格图与人工精修标注提升导航可靠性和评测质量。

## 2. 方法论

- **核心思想**：将导航分解为两个阶段：
  1. **粗粒度目标预测**：融合指令、地标先验和历史上下文，预测目标的大致全局位置，提供长程方向引导；
  2. **细粒度动作精化**：在接近目标区域后，利用局部视觉观察和跨模态注意力生成精确的连续动作。
- **问题形式化**：每个时间步，智能体接收俯视 RGB-D 观测和自身位姿，并可访问指令中地标的多边形边界先验；输出连续控制动作。若在 20 步内发出 `[stop]` 且最终位置距真实目标 20 m 内，则视为成功。
- **输入编码**：
  - 指令编码为文本嵌入 \(E\)；
  - 地标轮廓投影到俯视地标图，经 CNN + MLP 编码为地标嵌入 \(L\)；
  - 当前 RGB-D 观测经 Darknet-53 编码为视觉特征 \(V_t\)；
  - 位姿编码为 \(P_t\)；
  - 历史视觉特征聚合为历史网格记忆 \(F_t\)。
- **粗粒度目标预测**：
  - 将地标图 \(M_L\) 编码为 \(L\)；
  - 用多层 Transformer 融合 \([E; L; F_t]\)，得到融合表示 \(G_t\)；
  - 通过 Softmax + MLP 输出归一化目标坐标 \(g_t \in [0,1]^2\)，作为全局方向指导。
- **细粒度动作精化**：
  - 用跨模态注意力对指令 \(E\) 与局部视觉特征 \(O_t\) 对齐，得到指令感知视觉嵌入 \(V_t\)；
  - 融合 \([E; L; F_t; V_t; P_t]\)，输出上下文表示 \(R_t\) 和动作基础 \(A_t\)；
  - 进度估计：\(r_t = \mathrm{Sigmoid}(\mathrm{MLP}(R_t)) \in [0,1]\)；
  - 转向角：\(a_t = \mathrm{Arctan2}(\mathrm{Tanh}(\mathrm{MLP}(A_t))) \in (-\pi,\pi]\)；
  - 当预测进度超过阈值或达到最大步数时终止。
- **历史网格图**：
  - 将环境离散为 \(S_H \times S_H\) 网格；
  - 每步把细粒度视觉特征及其空间坐标写入历史地图；
  - 按坐标将特征分配到对应网格单元；
  - 计算网格内特征与指令嵌入的相关性权重，并做相关性加权聚合，形成结构化空间记忆 \(F_t\)；
  - 该设计使长轨迹中的历史视觉信息可持久、结构化地保留。
- **损失与训练**：
  - 使用 DAgger 进行策略训练；
  - 三项损失：粗粒度目标预测损失 \(L_G\)（MSE）、动作损失 \(L_A\)、进度损失 \(L_R\)；
  - 总损失 \(L = \alpha_1 L_G + \alpha_2 L_A + \alpha_3 L_R\)，文中取 \(\alpha_1=2.0,\alpha_2=1.5,\alpha_3=0.1\)。
- **实现细节**：PyTorch 实现，4 块 24GB RTX A5000，训练 20 epochs，batch size 2，学习率 1e-4，AdamW 优化器；最终网格配置为 5×5。

## 3. 实验设计

- **数据集 / 场景**：
  - 使用 **CityNav** benchmark，包含约 32,326 条自然语言描述及对应人类示范轨迹，涉及约 5.8K 个建筑、车辆等目标；
  - 无人机图像来自 **SensatUrban**，覆盖 Birmingham 13 个街区和 Cambridge 33 个街区；
  - 地标几何轮廓来自 **CityRefer**；
  - 论文对 CityNav 原始标注进行人工精修，统计并修正 Missing、Minor、Major、Deletion 等错误，形成精修版数据集。
- **评测指标**：
  - **NE**：最终位置与真实目标的欧氏距离；
  - **SR**：成功回合比例；
  - **OSR**：轨迹中任意时刻是否曾进入成功阈值；
  - **SPL**：按路径长度加权的成功率。
- **对比方法**：
  - Random、Human、Seq2Seq、CMA、AerialVLN、MGP；
  - HETT（原始数据训练/评测）；
  - HETT*（精修数据训练/评测）。
- **实验类型**：
  - 主实验：Validation Seen、Validation Unseen、Test Unseen 三个 split；
  - 组件消融：数据集精修、两阶段策略、历史网格图的组合；
  - 数据精修影响：AerialVLN、MGP 在原始与精修数据上的对比；
  - 网格尺寸消融：0×0、3×3、5×5、7×7；
  - 定性实验：两阶段导航轨迹可视化、粗粒度目标预测随步数收敛可视化。

## 4. 资源与算力

- 论文明确说明：使用 **4 块 24GB RTX A5000 GPU**，训练 **20 epochs**，batch size 为 **2**，学习率 **1e-4**，AdamW 优化器。
- 未明确报告：总训练时长、总 GPU 小时、模型参数量、推理延迟、显存占用和能耗。
- 因此，算力信息部分明确但不够完整，难以评估训练成本和实际部署实时性。

## 5. 实验数量与充分性

- **实验数量**：
  - 主表覆盖 3 个数据 split，对比 Random、Human、Seq2Seq、CMA、AerialVLN、MGP、HETT、HETT*；
  - 表 3 做了 5 组组件组合消融；
  - 表 4 对 AerialVLN、MGP 在精修数据上的效果进行了 2 组模型对比；
  - 表 5 对历史网格尺寸做了 4 组设置消融；
  - 另有 2 组定性可视化分析。
- **充分性**：
  - 组件消融较系统，能分别验证两阶段策略、历史网格图和数据集精修的贡献；
  - 网格尺寸消融覆盖了无历史图、3×3、5×5、7×7，能说明超参数影响；
  - 定性实验直观展示了两阶段纠偏和目标预测收敛。
- **不足**：
  - 仅在 CityNav 单一 benchmark 上验证，缺少跨数据集、跨城市、真实无人机实验；
  - 缺少损失权重敏感性、编码器替换、计算开销、失败案例定量分析；
  - 未报告统计显著性检验或多次运行方差。
- **公平性**：
  - 使用标准 split 和 NE/SR/OSR/SPL 指标，整体对比较规范；
  - HETT* 与精修版 AerialVLN/MGP 的对比需跨表阅读，表 2 与表 4 未完全并列；
  - Human 上界远高于所有模型，说明任务仍具挑战性，比较结果总体客观。

## 6. 主要结论与发现

- HETT 在 CityNav 三个 split 上均优于 MGP 等基线。以 SR 为例，HETT 相对 MGP 在 Validation Seen、Validation Unseen、Test Unseen 上分别提升 **8.23、9.13、12.07** 个百分点。
- HETT* 在精修数据上进一步提升：相对 HETT 的 SR 再提升 **5.93、1.62、5.93** 个百分点；相对原始 MGP 基线的总 SR 提升为 **14.16%、10.75%、18.00%**，与摘要报告一致。
- 历史网格图是贡献最大的组件之一：在 Validation Seen 上，加入历史网格图使 SR 从 24.98% 提升至 29.31%；与两阶段策略结合后提升至 31.09%。Validation Unseen 上相应从 13.27% 提升至 15.28%，结合后达 19.10%。
- 数据集人工精修能普遍提升现有模型：AerialVLN 的 Validation Seen SR 从 9.77% 升至 12.38%，MGP 从 16.93% 升至 19.17%；Validation Unseen 上也有类似增益。
- 网格尺寸以 **5×5** 综合最佳；3×3 的 OSR 较高，7×7 因特征过密导致 SR/OSR 下降。
- 定性结果显示，粗粒度阶段可能产生目标漂移或过早停止，细粒度阶段能纠正偏差并引导至真实目标；历史网格图使粗粒度目标预测随导航步数逐步收敛。

## 7. 优点

- **方法设计有针对性**：用粗粒度目标预测解决长程全局推理，用细粒度动作精化解决局部精确控制，较好回应了单粒度框架的互补性缺陷。
- **历史网格图设计合理**：将视觉特征按空间坐标结构化存储，并用指令相关性加权聚合，比单纯依赖语义分割投影更能保留细粒度历史信息。
- **数据贡献明确**：对 CityNav 标注进行人工精修，并统计错误类型，提升了 benchmark 的可靠性，也验证了精修数据对多个模型的普遍增益。
- **消融较完整**：分别验证两阶段策略、历史网格图、数据精修和网格尺寸，结论较清晰。
- **可视化有说服力**：两阶段纠偏轨迹和目标预测收敛图直观展示方法行为。
- **开源代码与数据集**：论文提供代码与数据集链接，有利于复现和后续研究。

## 8. 不足与局限

- **依赖预定义信息**：HETT 仍依赖指令中地标的多边形边界等静态地理先验，论文结论也承认未来需研究在线环境建图；这限制了在未知环境或地标先验缺失场景中的适用性。
- **实验覆盖有限**：仅在 CityNav 单一 benchmark 上评测，未在 AVDN 等其他 AVLN 数据集、真实无人机平台或动态障碍场景中验证。
- **绝对性能仍较低**：即使 HETT* 在 Test Unseen 的 SR 为 28.90%，远低于 Human 的 87.86%，说明实际可用性仍有较大差距。
- **超参数敏感性**：网格尺寸 3×3、5×5、7×7 表现差异明显，5×5 为折中选择；损失权重等关键超参数未做消融。
- **标注精修的主观性**：人工精修提升明显，但未报告标注者间一致性、精修准则细节和潜在主观偏差。
- **计算与部署信息不足**：未报告训练总时长、推理速度、模型参数量和机载部署可行性；batch size 仅 2，训练效率信息有限。
- **缺少统计与失败分析**：未提供多次运行方差、显著性检验、失败案例分类和误差来源定量分析；对动态环境、安全约束和实时避障讨论不足。

（完）
