---
title: "COVR: Collaborative Optimization of VLMs and RL Agent for Visual-Based Control"
title_zh: COVR：视觉语言模型与强化学习智能体的协同优化用于视觉控制
authors: "Canming Xia, Peixi Peng, Guang Tan, Zhan Su, Haoran Xu, Zhenxian Liu, Luntong Li"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/39915/43876"
tags: ["query:uav-vision"]
score: 6.0
evidence: 视觉强化学习策略学习，借助视觉语言模型引导视觉控制
tldr: 视觉强化学习因高维观测导致样本效率低下，现有视觉语言模型辅助方法多为单向知识蒸馏。作者提出COVR协同优化框架，用强化学习交互数据微调视觉语言模型，再用增强后的模型通过动作先验引导策略学习。实验显示该双向增强机制提升了策略学习的效率与语义推理一致性。该工作为视觉导航类任务中的视觉强化学习提供了可迁移的优化范式。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 视觉强化学习在高维观测下样本效率低，且现有视觉语言模型辅助方法忽视交互数据的反向价值。
method: 提出COVR协同优化框架，用强化学习数据微调视觉语言模型，并以动作先验引导策略学习。
result: 双向增强机制提升了视觉控制任务的样本效率与语义推理一致性。
conclusion: 表明视觉语言模型与强化学习策略可相互促进，为视觉控制提供通用优化思路。
---

## Abstract
Visual reinforcement learning (RL) suffers from poor sample efficiency due to high-dimensional observations in complex tasks. While existing works have shown that vision-language models (VLMs) can assist RL, they often focus on knowledge distillation from the VLM to RL, overlooking the potential of RL-generated interaction data to enhance the VLM. To address this, we propose COVR, a collaborative optimization framework that enables the mutual enhancement of the VLM and RL policies. Specifically, COVR fine-tunes the VLM with RL-generated data to enhance the semantic reasoning ability consistent with the target task, and uses the enhanced VLM to further guide policy learning via action priors. To improve fine-tuning efficiency, we introduce two key modules: (1) an Exploration-Driven Dynamic Filter module that preserves valuable exploration samples using adaptive thresholds based on the degree of exploration, and (2) a Return-Aware Adaptive Loss Weight module that improves the stability of training by quantifying the inconsistency of sampling actions via return signals of RL. We further design a progressive fine-tuning strategy to reduce resource consumption. Extensive experiments show that COVR achieves strong performance across various challenging visual control tasks.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **核心问题**：视觉强化学习（Visual RL）在高维图像观测下样本效率低，复杂任务中无效交互多、状态空间大，策略学习困难。
- **现有 VLM 辅助 RL 的两类路线及局限**：
  - 将 VLM 作为策略网络或固定特征提取器：在线推理/部署开销大，且 VLM 未必适配连续动态控制。
  - 冻结 VLM 并向 RL 做知识蒸馏：推理更快，但 VLM 若缺乏领域数据，可能把不准确推理传给策略，导致次优甚至负迁移。
- **论文的核心主张**：VLM 与视觉 RL 智能体具有互补性——VLM 可为 RL 提供语义先验和动作引导；RL 交互轨迹可反过来微调 VLM，使其获得任务特定经验。因此应从“单向蒸馏”转向“双向协同优化”。
- **整体含义**：COVR 提出一个协同优化框架，使 VLM 与 RL 策略相互增强：RL 数据提升 VLM 的任务语义推理一致性，增强后的 VLM 再通过动作先验加速策略学习。测试阶段仅使用 RL actor，避免在线调用 VLM。

## 2. 方法论

- **总体框架**：COVR 包含两个组件：
  - **VLM-Guided RL**：VLM 根据当前视觉观测和任务 prompt 推理动作语义，经字符串到浮点解析得到连续动作 \(a_{v,t}\)；RL actor 输出 \(a_{r,t}\)。训练中仅 \(a_{r,t}\) 与环境交互，\(a_{v,t}\) 作为辅助监督信号。
  - **RL-tuned VLM**：用 RL 交互轨迹迭代微调 VLM，使其适配目标任务。
- **策略引导损失**：在 SAC 的策略损失上加入动作对齐正则：
  - \(\tilde{L}_\pi = L_\pi + \lambda \|a_{v,t}-a_{r,t}\|_2^2\)，论文取 \(\lambda=2.0\)。
  - 作用是让 VLM 的动作先验约束/引导 actor，改善探索并缓解次优收敛。
- **EDDF：探索驱动动态过滤模块**
  - 使用轨迹累计折扣回报 \(g_t=\sum_{k=t}^{T}\gamma^{k-t}r_k\) 作为样本质量核心指标，而非单步奖励或有偏 Q 值。
  - 维护微调缓冲 \(D_f=\{(o_i,a_{r,i},g_i)\}\)，对回报做 Z-score 标准化得到 \(G_z\)。
  - 动态阈值：\(\tau=\mathrm{Median}(G_z)+\mathrm{Sigmoid}(\varepsilon_t)\cdot \mathrm{IQR}(G_z)\)，其中 \(\varepsilon_t\) 为策略熵。
  - 训练早期熵高时阈值较低，保留更多低回报但可能有价值的探索样本；后期熵降低后阈值变严，优先高回报轨迹。选取 \(g_i>\tau\) 的样本微调 VLM。
- **RALW：回报感知自适应损失权重模块**
  - 将筛选后样本的回报归一化到 \([-1,1]\)；负回报样本权重置 0，正回报样本权重 \(w_b=\max(\bar{g}_b,0)\)。
  - 微调目标为回报加权自回归损失：
    - \(L_{\mathrm{RALW}}=\frac{1}{N_v}\sum_{b=1}^{B}w_b\sum_{t=1}^{T}-\log p(y_{b,t}\mid x_{b,<t})\)。
  - 采用带 label smoothing 的负对数似然，缓解过拟合；通过回报权重降低相似观测下动作不一致带来的干扰，优先学习高回报行为。
- **渐进微调策略**
  - 微调间隔随迭代次数逐步增大：\(\psi_{c+1}=\psi_c+\psi_c\cdot c\)，即训练早期频繁更新、后期稀疏更新。
  - 每次微调后清空 \(D_f\)，仅当累计训练步数达到 \(\psi\) 时触发微调；结合 LoRA 降低资源消耗。
- **算法流程概要**：初始化 SAC、VLM、prompt、回放池与 \(D_f\)；每步执行 VLM 推理 \(a_v\)，采样 \(a_r\) 与环境交互并存经验；更新 SAC；当达到微调周期时，用 EDDF 选样本、RALW 加权微调 VLM，重置计数并清空 \(D_f\)，更新下一微调间隔。

## 3. 实验设计

- **场景/benchmark**：
  - **CARLA 自动驾驶模拟器**：两个挑战场景——Highway（#HW，前方最多 10 辆随机车辆）和 Ghost Pedestrian（#GP，行人从静止车辆后突然横穿三个预设位置）。智能体需在 1000 步内尽量远行驶并避免碰撞。
  - **DMControl 机器人控制**：六个常用任务——Cartpole Swingup、Reacher Easy、Cheetah Run、Walker Walk、Finger Spin、Ball in cup Catch。
- **评价指标**：
  - CARLA：episode reward（ER）和 driving distance（DD）。
  - DMControl：平均回报。
- **对比方法**：
  - 纯视觉 RL：SAC、DeepMDP、CURL、DrQ、SPR、MLR、PER、ERE、ResAct；DMControl 还对比 SVEA、PlayVirtual、TACO、MADI、PSRL、Dreamer、PlaNet 等。
  - 仅 VLM：VBE。
  - VLM 辅助 RL：DPL、APL、VPF、DGC。
- **实现设置**：VLM 使用 Qwen2.5-VL-3B；LoRA 微调；3 个随机种子，报告均值与标准差；每个 benchmark 训练 100K 步，评测 10 个 episode，每 episode 最多 1000 步；\(\lambda=2.0\)，初始微调间隔 \(\psi_0=5000\)。
- **附加实验**：将 COVR 叠加到 SAC、DeepMDP、RAD 三个 baseline 上验证通用性；在 #HW 做 11 组消融（M1–M11）加完整版；图 3 给出 CARLA 训练回报曲线；附录另称包含 hard tasks 和额外分析，但正文未展开。

## 4. 资源与算力

- 论文明确提到使用 **Qwen2.5-VL-3B** 作为 VLM，并采用 **LoRA** 降低微调开销；训练设置为 100K steps、3 seeds、每 episode 最多 1000 步。
- 致谢中提到计算支持来自 **Pengcheng Cloudbrain**。
- **但论文未明确披露**：GPU 型号、GPU 数量、总 GPU 小时、单次训练时长、微调与推理的具体算力消耗、能耗等。因此无法从正文准确评估其实际训练成本与可复现算力需求。

## 5. 实验数量与充分性

- **实验规模大致为**：
  - CARLA 两个场景，每个场景对比约 15 种方法（含 COVR），见表 1、表 2。
  - DMControl 六个任务：表 3 在 SAC、DeepMDP、RAD 三个 baseline 上分别加 COVR，共 6 种配置×6 任务；表 4 与约 16 种 SOTA/相关方法对比。
  - #HW 场景消融 M1–M11 加完整版，共 12 组，覆盖 EDDF、Z-score、return/reward/Q-value 选择、RALW、随机权重、VLM 引导必要性等。
  - 另有训练曲线可视化和附录 hard tasks/额外分析。
- **充分性评价**：
  - 覆盖自动驾驶与机器人连续控制两个差异较大的 benchmark，主实验和消融较系统，能较好支撑“双向协同有效”的结论。
  - 使用 3 seeds 并报告均值±标准差，优于单 seed 报告；但 CARLA 结果方差较大（如 COVR #HW ER \(248\pm81\)、#GP \(235\pm89\)），3 seeds 仍偏少，且未报告显著性检验或置信区间。
  - 缺少 VLM 规模、LoRA 配置、\(\lambda\)、\(\psi_0\)、阈值策略等超参数敏感性分析；未系统分析失败案例。
- **公平性评价**：
  - 指标与 benchmark 常规，比较方法覆盖较广，表 3 的“baseline+COVR”设计有助于隔离增益来源。
  - 但正文未说明所有 baseline 是否在同一算力/调参预算下重训，VLM-based baseline 是否使用相同 VLM 与训练预算；因此跨方法公平性只能部分确认。DMControl 表 4 中 COVR 实际对应 RAD+COVR，需注意其与不同 baseline 的比较口径。

## 6. 主要结论与发现

- COVR 在 CARLA 两个场景均取得最佳 ER/DD： #HW 为 \(248\pm81\) / \(259\pm85\)，#GP 为 \(235\pm89\) / \(237\pm89\)，优于纯视觉 RL 与现有 VLM 辅助方法。
- 在 DMControl 六个任务上达到强性能/新 SOTA，并显著降低回报标准差，说明收敛更稳定。
- 将 COVR 叠加到 SAC、DeepMDP、RAD 上均带来明显提升，表明其具有跨 baseline 的通用性。
- 消融表明：EDDF 优于随机过滤和固定 top-k；Z-score、累计 return 优于 reward/Q-value；RALW 优于无 RALW 或随机权重；直接替换 VLM 引导为 top-return 混合随机动作效果较差，说明 VLM 任务知识增强与泛化引导不可替代。
- 训练曲线显示 COVR 能更高效利用 VLM 推理与泛化能力，加速策略学习。

## 7. 优点

- **思想清晰且互补性强**：从单向知识蒸馏转向 VLM 与 RL 的双向协同，兼顾语义先验与任务特定经验。
- **工程可部署性较好**：训练时 VLM 仅作辅助监督，测试时只用 RL actor，避免在线 VLM 推理延迟。
- **样本筛选有针对性**：EDDF 用策略熵动态调节阈值，兼顾早期探索样本与后期高质量样本；用累计 return 和 Z-score 提升稳健性。
- **损失设计合理**：RALW 用回报加权并抑制负回报样本，缓解相似观测下动作不一致对监督微调的干扰。
- **训练效率考虑充分**：渐进微调间隔 + LoRA，降低频繁微调成本。
- **实验覆盖较广**：CARLA 复杂视觉驾驶与 DMControl 连续控制双 benchmark，主对比、跨 baseline 叠加和较系统消融相互支撑。

## 8. 不足与局限

- **算力与复现信息不足**：未披露 GPU 型号/数量/训练时长，难以评估实际成本与复现门槛。
- **VLM 依赖较强**：仅使用 Qwen2.5-VL-3B 一个模型，未验证不同规模/架构 VLM 的泛化；动作需从文本解析为连续值，解析误差和 prompt 设计可能影响性能。
- **实验统计力度有限**：仅 3 seeds，CARLA 方差很大，缺少显著性检验；未报告超参数敏感性和多次独立完整复现。
- **公平性细节不足**：未明确 baseline 是否同预算重训、VLM-based 方法是否使用相同 VLM/微调预算，跨方法比较需谨慎。
- **应用限制**：仅在模拟器验证，未涉及真实机器人/真实驾驶；CARLA 场景数量有限，安全性和长尾场景覆盖不足。
- **方法潜在偏差**：RALW 将负回报样本权重置零，可能丢弃有价值的纠错/负例信息；EDDF 依赖策略熵与 IQR 阈值，早期熵估计不稳时可能影响样本选择。
- **附录信息未在正文充分呈现**：hard tasks、额外可视化和 EDDF 定量评估等仅提及，正文可核验内容有限。

（完）
