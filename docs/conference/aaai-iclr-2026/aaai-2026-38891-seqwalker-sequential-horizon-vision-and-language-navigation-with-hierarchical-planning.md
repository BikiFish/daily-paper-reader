---
title: "SeqWalker: Sequential-Horizon Vision-and-Language Navigation with Hierarchical Planning"
title_zh: SeqWalker：基于分层规划的序列时程视觉语言导航
authors: "Zebin Han, Xudong Wang, Baichen Liu, Qi Lyu, Zhenduo Shang, Jiahua Dong, Lianqing Liu, Zhi Han"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/38891/42853"
tags: ["query:uav-vision"]
score: 4.0
evidence: 面向长时程指令的分层规划视觉语言导航模型
tldr: 序列时程视觉语言导航要求智能体按复杂长指令连续执行多任务轨迹，而信息过载使现有模型难以关注观测相关细节，性能明显下降。作者提出SeqWalker，构建分层规划框架，高层规划器依据当前视觉观测将全局指令动态分解为上下文相关的子指令，再逐段执行导航。该分层策略缓解了长指令信息过载问题，提升了长时程视觉语言导航的表现。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 长时程复杂语言指令造成信息过载，使现有视觉语言导航模型性能显著下降。
method: 提出分层规划框架SeqWalker，高层规划器按视觉观测将全局指令分解为子指令。
result: 有效缓解信息过载，提升序列时程多任务轨迹导航的性能。
conclusion: 为长时程视觉语言导航提供了分层指令分解的规划方案。
---

## Abstract
Sequential-Horizon Vision-and-Language Navigation (SH-VLN) presents a challenging scenario where agents should sequentially execute multi-task trajectory navigation guided by complex, long-horizon natural language instructions. Current vision-and-language navigation models exhibit significant performance degradation with such instructions, as information overload impairs the agent's ability to attend to observationally relevant details. To address this problem, we propose SeqWalker, a novel navigation model built on a hierarchical planning framework. Our SeqWalker features: (1) A High-Level Planner that dynamically selects global instructions into contextually relevant sub-instructions based on the agent's current visual observations, thus reducing cognitive load; (2) A Low-Level Planner incorporating an Exploration-Verification strategy that leverages the inherent logical structure of instructions for trajectory error correction. To evaluate SH-VLN performance, we also extend the IVLN dataset and establish a new benchmark. Extensive experiments are performed to demonstrate the effectiveness and superiority of SeqWalker.

---

## 论文详细总结（自动生成）

# SeqWalker 论文结构化总结

## 1. 核心问题与研究动机

- **研究背景**：视觉语言导航（VLN）要求智能体理解自然语言指令并在复杂环境中导航，已广泛应用于机器人、家庭服务、虚拟现实等场景。现有研究多聚焦单条轨迹、单任务导航。
- **核心问题**：实际部署中，智能体常需在**同一持久场景**内连续执行多个子任务，例如“拿衣服→去浴室→准备早餐→把伞放进书包”。用户倾向于用一条**长时程、多任务、序列化指令**描述整个流程。
- **任务定义**：论文提出 **Sequential-Horizon Vision-and-Language Navigation（SH-VLN）**，要求智能体依据一条序列长指令，在大型持久场景中依次完成多段导航轨迹并到达最终目的地。
- **主要挑战**：
  - **场景持久性**：智能体需保存并复用历史场景地图，而非每回合重新探索。
  - **复杂长指令**：长指令造成信息过载，传统 VLN 模型难以将当前观测与指令细节对齐。
  - **多轨迹鲁棒性**：长轨迹中一旦出现方向或子任务判断错误，后续导航可能不可逆地恶化。
- **整体含义**：论文将 VLN 从“单指令—单轨迹”推进到“单长指令—多子任务—多轨迹”的持久场景导航，并试图通过分层规划缓解长指令理解负担、通过验证机制提升长轨迹鲁棒性。

## 2. 方法论

### 2.1 核心思想

SeqWalker 采用**分层规划框架**：

- **高层感知规划器（High-Level Perception Planner）**：将全局长指令动态切分为与当前视觉观测最相关的子指令，降低指令理解负担。
- **场景建图模块（Scene Mapping Module, SMM）**：维护语义地图与占据地图，支持持久场景中的长期规划。
- **低层动作规划器（Low-Level Action Planner）**：提出 **Exploration and Verification（EaV）策略**，在“探索前进”和“验证纠错”两种模式间切换。

### 2.2 高层指令分割与选择

- 将序列指令 \(I^i\) 分解为若干短语 \(\{S^i_0,\dots,S^i_n\}\)。
- 使用 CLIP 文本编码器编码每个短语，使用 CLIP 视觉编码器编码当前 RGB 观测 \(R^i_t\)。
- 计算短语与当前观测的余弦相似度，并经 Softmax 得到每个短语的匹配概率。
- 计算概率分布的熵 \(\Phi^i_t\)：
  - 若熵低于阈值 \(\Phi_\lambda\)，选择概率最大的短语作为当前局部指令；
  - 若熵较高，说明匹配不确定，则退回使用全局指令，避免错误聚焦。
- 使用轻量 LLM **Qwen-0.5B** 作为指令编码器，将“选中的局部短语”和“全局指令”按系数 \(\alpha\) 组合后编码：
  - 熵低于阈值时使用局部短语；
  - 否则使用全局指令。
- 该设计使小参数 LLM 也能处理长指令，适合机器人端侧实时计算约束。

### 2.3 场景建图与地图编码

- 沿用 IVLN-CE 思路，构建并保存：
  - 语义地图 \(M^{i}_t[sem]\)；
  - 占据地图 \(M^{i}_t[ocu]\)。
- 根据智能体当前位姿裁剪局部地图，输入 Map-Encoder 得到地图嵌入。
- Map-Encoder 由 4 个 CBRA 块组成，每块包含卷积、归一化、ReLU、平均池化，并加入空间注意力。

### 2.4 低层动作规划与 EaV 策略

- **探索模式（Exploration）**：
  - 将地图嵌入、指令嵌入、上一隐藏状态和上一动作输入 Action Output Head（AOH）；
  - AOH 由两个 GRU 与交叉注意力模块构成，输出动作概率；
  - 动作空间包括前进 0.25 m、左转 15°、右转 15°、停止。
- **验证模式（Verification）**：
  - **Term-I**：检查当前选中的短语是否为上一选中短语的下一个短语，即顺序是否合理。
  - **Term-II**：比较“下一短语”与当前 RGB 观测的相似度 \(\delta_t\) 与阈值 \(\delta_0\)。
  - 若顺序不匹配且相似度低于阈值，则执行“回退上一步”，并在下一步强制选择第二高概率动作，以纠正轨迹错误。
  - 该机制利用指令内部的逻辑顺序进行在线纠错。

### 2.5 训练策略

- 采用两阶段模仿学习：
  - 第一阶段在构造的 SH-IR2R-CE 数据集上使用 teacher forcing；
  - 第二阶段微调以提升未见场景泛化能力。
- 两个阶段均使用 Progress Monitor 辅助损失。
- 冻结 CLIP 参数，联合训练 LLM 指令编码器、Map-Encoder 和 AOH。
- 提出两个新指标：
  - **CPsubT**：失败前完成的子任务比例；
  - **CPsubI**：正确选择子指令的比例。

## 3. 实验设计

### 3.1 数据集与 Benchmark

- 基于 **IVLN IR2R-CE** 数据集扩展构建 **SH IR2R-CE** 新 benchmark。
- 构造方式：
  - 从 IR2R-CE 中选择首尾点对齐的轨迹对并拼接为序列多任务轨迹；
  - 使用 **LLaMA-13B** 将两条导航指令逻辑连接为一条语义连贯的长指令；
  - 使用 **LLaVA-OneVision** 结合轨迹首视角多图对指令进行细节丰富，增强区分度。
- 仿真平台：**Habitat**。
- 评价指标：NE、OS、nDTW、SR、SPL、t-nDTW、TL，以及新提出的 CPsubT、CPsubI。

### 3.2 对比方法

- SH IR2R-CE 上对比：
  - CMA、TourCMA、PoolCMA、Po.E.CMA、MAP-CMA、ETPNav、HNR、SeqWalker。
- 传统 IR2R-CE 上对比：
  - 上述 CMA 系列、MAP-CMA、ETPNav、HNR、OVER-NAV、SeqWalker。
- 所有方法在 SH IR2R-CE 上重新训练以保证任务设置一致。

### 3.3 实验类型

- **主实验 1**：SH IR2R-CE 的 Val-Seen / Val-Unseen 性能对比。
- **主实验 2**：传统 IR2R-CE 的 Val-Seen / Val-Unseen 性能对比。
- **消融实验 1**：ISM 与 LLM 规模的影响（0.5B、7B、13B）。
- **消融实验 2**：短语选择方式与熵阈值 \(\Phi_\lambda\) 的影响。
- **消融实验 3**：不同指令分割方式的影响。
- **消融实验 4**：EaV 中 Term-I、Term-II 的贡献。

## 4. 资源与算力

- 论文**未明确报告** GPU 型号、GPU 数量、训练总时长、显存占用或能耗等算力信息。
- 文中仅提及使用轻量 LLM **Qwen-0.5B**、CLIP ViT-B/32、Habitat 仿真平台，以及两阶段训练策略。
- 因此无法从论文正文判断其训练成本、推理延迟和真实机器人端部署可行性。

## 5. 实验数量与充分性

- 论文大致包含 **6 组主要实验**：
  - 2 组主对比实验，分别覆盖 SH IR2R-CE 与传统 IR2R-CE；
  - 4 组消融实验，分别覆盖 ISM/LLM 规模、熵阈值、分割方式、EaV 策略。
- 每组实验均报告 Val-Seen 与 Val-Unseen，部分实验报告均值与标准差。
- **充分性方面**：
  - 覆盖了新任务 benchmark、传统任务迁移、关键模块消融和超参数分析，整体较完整；
  - 使用多个指标评价导航成功、路径质量、子任务完成度和子指令选择正确率；
  - 对比了 CMA 系列及 ETPNav、HNR、OVER-NAV 等代表性方法。
- **客观性与公平性方面**：
  - 主对比中所有方法在 SH IR2R-CE 上重新训练，设置较公平；
  - 但部分基线结果未报告标准差，统计显著性分析不足；
  - 未与更多基于大模型/VLM 的近期导航智能体进行对比；
  - 数据集由 LLM 拼接和增强生成，可能引入生成偏差，论文未系统分析人工校验或数据质量。
- **表述一致性问题**：
  - 表 5 中 Type-IV 被描述为“基于句号分割”，但正文解释其优势时出现“comma-based segmentation”的表述，存在一定不一致。

## 6. 主要结论与发现

- SeqWalker 在 SH IR2R-CE 上取得最优综合表现：
  - Val-Seen 上 t-nDTW 相比此前最佳提升约 **5 个百分点**；
  - Val-Unseen 上 t-nDTW 提升约 **6 个百分点**；
  - Val-Seen/Unseen 的 SR 分别达到 **34%/30%**，优于 MAP-CMA 的 26%/23%；
  - CPsubI 达到 **74%**，说明其能有效进行子指令选择。
- 在传统 IR2R-CE 上也取得领先：
  - Val-Seen SR 41%、SPL 38%、t-nDTW 58%；
  - Val-Unseen SR 36%、SPL 34%、t-nDTW 52%；
  - 说明分层规划框架不仅适用于长序列任务，也能提升传统 IVLN 导航。
- 消融结果表明：
  - ISM 对小参数 LLM 提升显著，说明“先分割再编码”可弥补模型规模不足；
  - 熵阈值 \(\Phi_\lambda=0.65\) 附近效果最佳；
  - 指令分割优于不分割，基于句号的分割整体最佳；
  - EaV 中同时启用 Term-I 和 Term-II 效果最好，虽然会增加轨迹长度，但显著提升成功率与轨迹质量。

## 7. 优点

- **任务定义有新意**：提出 SH-VLN，将持久场景、多任务长指令和多轨迹导航统一到一个问题框架中。
- **分层规划思路清晰**：高层做指令局部化，低层做动作与纠错，职责分离合理。
- **轻量化设计务实**：使用 Qwen-0.5B 与 CLIP，强调机器人端侧可部署性，而非单纯堆大模型。
- **EaV 纠错机制有针对性**：利用指令顺序的先验逻辑进行在线验证和回退，适合长轨迹错误累积问题。
- **Benchmark 与指标配套**：扩展 IR2R-CE 并提供 CPsubT、CPsubI，能更细粒度评价多子任务导航。
- **实验覆盖较全面**：同时验证新任务和传统任务，并对关键模块、阈值、分割方式进行消融。

## 8. 不足与局限

- **真实部署验证不足**：实验仅在 Habitat 仿真中进行，未展示真实机器人或真实室内环境实验。
- **算力与效率信息缺失**：未报告训练 GPU、时长、推理速度、显存和能耗，难以评估实际部署成本。
- **数据生成偏差风险**：SH IR2R-CE 依赖 LLaMA-13B 拼接指令、LLaVA-OneVision 丰富指令，可能引入不自然语言或与场景不完全一致的细节；缺乏人工质量评估说明。
- **基线覆盖有限**：未与更多近期基于 VLM/LLM 的导航智能体或端到端大模型方法比较。
- **超参数敏感性**：熵阈值和验证阈值对性能影响明显，跨场景泛化时可能需要重新调参。
- **纠错机制带来额外轨迹长度**：EaV 回退会提高 TL，虽然提升成功率，但可能影响效率型应用。
- **依赖地图与感知质量**：语义地图、占据地图和 CLIP 相似度匹配质量会影响指令选择和验证效果。
- **统计分析不够完整**：部分表格缺少标准差或显著性检验，实验结论的统计稳健性有限。
- **表述细节需修正**：分割方式描述存在前后不一致，影响可复现性理解。

（完）
