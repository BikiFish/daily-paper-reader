---
title: Learning Vision-Based Neural Network Controllers with Semi-Probabilistic Safety Guarantees
title_zh: 学习具有半概率安全保证的视觉神经网络控制器
authors: "Xinhang Ma, Junlin Wu, Hussein Sibai, Yiannis Kantaros, Yevgeniy Vorobeychik"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/40882/44843"
tags: ["query:uav-vision"]
score: 5.0
evidence: 面向自主系统的视觉神经网络控制器及其安全验证
tldr: 视觉控制中图像输入维度高且真实状态与视觉表现关系未知，现有学习方法缺乏形式化安全保障。作者提出半概率验证框架，将可达性分析、条件生成网络与无分布尾界结合，并设计基于梯度的安全损失训练方法。实验表明该框架可高效、可扩展地验证视觉神经网络控制器。该工作为视觉自主导航的安全部署提供了可复用工具。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 视觉控制中图像维度高且状态与视觉映射未知，现有学习控制方法缺乏形式化安全保证。
method: 提出半概率验证框架，融合可达性分析、条件生成网络与无分布尾界，并设计安全损失训练。
result: 实现了对视觉神经网络控制器高效且可扩展的安全验证。
conclusion: 为视觉自主系统的安全学习控制提供了可迁移的验证与训练手段。
---

## Abstract
Ensuring safety in autonomous systems with vision-based control remains a critical challenge due to the high dimensionality of image inputs and the fact that the relationship between true system state and its visual manifestation is unknown. 
Existing methods for learning-based control in such settings typically lack formal safety guarantees.
To address this challenge, we introduce a novel semi-probabilistic verification framework that integrates reachability analysis with conditional generative networks and distribution-free tail bounds to enable efficient and scalable verification of vision-based neural network controllers.
Next, we develop a gradient-based training approach that employs a novel safety loss function, safety-aware data-sampling strategy to efficiently select and store critical training examples, and curriculum learning, to efficiently synthesize safe controllers in the semi-probabilistic framework.
Empirical evaluations in X-Plane 11 airplane landing simulation, CARLA-simulated autonomous lane following, F1Tenth vehicle lane following in a physical visually-rich miniature environment, and Airsim-simulated drone navigation and obstacle avoidance demonstrate the effectiveness of our method in achieving formal safety guarantees while maintaining strong nominal performance.

---

## 论文详细总结（自动生成）

## 1. 核心问题与研究动机

- **核心问题**：视觉输入（图像）维度极高，且真实系统状态到图像观测的映射（感知模型）未知，导致基于视觉的神经网络控制器难以获得形式化安全保证。
- **背景与矛盾**：
  - 端到端强化学习/模仿学习在视觉控制中表现良好，但通常只有经验性安全评估，缺乏可证明的安全性。
  - 传统神经网络验证方法（如 Reluplex、α,β-CROWN 等）难以直接处理高维图像输入；基于控制障碍函数或可达性分析的安全方法多面向低维状态空间。
  - 已有的“感知模块近似 + 事后验证”工作（如 Katz 等）只做后验验证，无法把安全验证目标融入控制器训练。
- **整体含义**：论文试图在“可扩展性”与“形式化安全保证”之间取得折中，提出**半概率验证（Semi-Probabilistic Verification, SPV）**框架：对初始状态分布做无分布（distribution-free）概率保证，对视觉环境变化做最坏情况保证，并据此设计可微训练方法，直接合成更易被验证安全的视觉控制器。

## 2. 方法论

### 2.1 问题建模

- 离散时间系统：  
  \(s_{t+1}=f(s_t,u_t)\)，\(o_t=h(s_t,\omega)\)，\(s_0\sim D\)，\(\omega\sim\Omega\)。
- 假设动力学 \(f\) 已知；感知映射 \(h\) 与初始状态分布 \(D\) 未知；控制器只能观测图像 \(o_t\)。
- 安全规范由谓词 \(P(s)\) 给出，要求 \(P(s_t)\) 在 \(0\le t\le K\) 内成立。

### 2.2 用条件生成模型近似感知映射

- 使用条件生成网络 \(g(s,z)\) 近似 \(h(s,\omega)\)，其中 \(z\in Z\) 为低维潜变量，表示光照、纹理、视角等环境变化。
- 关键假设（Assumption 1）：  
  \(\sup_{s,\omega}\inf_z \|h(s,\omega)-g(s,z)\|\le \epsilon\)。  
  即真实图像总能用某个潜变量经生成器较好地逼近。
- 生成器可用 cGAN 或条件扩散模型训练，输入为“状态—图像”配对数据。

### 2.3 半概率验证框架（SPV）

- **可达集定义**：
  - 真实可达集 \(S_{t+1}(s_0,\pi)=\{f(s,\pi(o))\mid o=h(s,\omega), s\in S_t,\omega\in\Omega\}\)。
  - 生成器代理可达集 \(\hat S_{t+1}(s_0,\pi)=\{f(s,\pi(o))\mid \|o-g(s,z)\|\le\epsilon, s\in\hat S_t,z\in Z\}\)。
- **Theorem 1（可靠性）**：在 Assumption 1 下，\(\mathrm{Reach}_K(s_0,\pi)\subseteq \mathrm{Reach}_K(s_0,\pi,g)\)。因此，若代理可达集安全，则真实可达集安全。
- **Theorem 2（无分布概率下界）**：从 \(D\) 独立采样 \(N\) 个初始状态，令 \(V\) 为其中代理可达集可验证安全的样本集合，则  
  \(\Pr_{s\sim D}[P(\mathrm{Reach}_K(s,\pi))]\ge \frac{|V|}{N}-\sqrt{\frac{1}{2N}\log\frac{2}{\delta}}\)，  
  以至少 \(1-\delta\) 的概率成立。
- 该框架的含义是：**对初始状态分布做概率性保证，对环境变化 \(\omega\) 做最坏情况保证**，从而避免对未知 \(\Omega\) 建模，同时绕开全输入空间验证的不可扩展性。

### 2.4 面向验证的安全训练

- 训练目标：最大化 \(\Pr_{s\sim D}[P(\mathrm{Reach}_K(s,\pi_\theta))]\)，实际用有限样本与生成器代理目标替代。
- **损失函数**：
  \(L(s_0,\theta)=\lambda_1 L_{\text{perf}}(s_i,\theta)+\lambda_2 L_{\text{safety}}(s_i,\theta)\)。
  - \(L_{\text{perf}}\)：监督学习中的 \(\ell_2\) 损失或 RL 目标，用于保持与预训练“锚控制器”相近的性能。
  - \(L_{\text{safety}}\)：利用 α,β-CROWN 等验证工具计算安全分数 \(\sigma(\mathrm{Reach}_K)\) 的可微上下界 \(\underline\sigma,\overline\sigma\)，定义为  
    \(L_{\text{safety}}(s_i,\theta)=\frac{|\overline\sigma^{(i)}_K|+|\underline\sigma^{(i)}_K|}{K-1}\)，  
    即衡量可达区域安全分数的变化速率。
- **自适应训练数据**：
  - 训练集分为随机初始状态集合 \(S_0\) 与优先队列 \(S_A\)（难验证状态）。
  - 依据安全损失及超出阈值 \(\beta\) 的惩罚项构造难度指标 \(\eta^{(i)}\)，按 \(w_i=e^{\alpha\eta^{(i)}}\) 加权，并使用 Efraimidis–Spirakis 加权无放回采样从 \(S_A\) 中抽取高难度样本。
  - 每批数据由 \(p\cdot L\) 个 \(S_A\) 样本和其余 \(S_0\) 样本组成；加入 \(S_A\) 的样本从 \(S_0\) 删除并补充新随机样本。
- **课程学习**：安全验证时域从 \(K_1\) 逐步增加到 \(K_n=K\)，先短时域、后长时域，提升训练稳定性。

## 3. 实验设计

- **四个实验场景**：
  1. **X-Plane 11 飞行模拟器**：飞机滑行/着陆路径跟随，状态为横向偏移 \(d\in[-10,10]\) m 与航向误差 \(\theta\in[-0.5,0.5]\) rad；2 万状态—图像对。
  2. **CARLA 自动驾驶模拟器**：车道跟随，状态含横向距离、航向误差及全局坐标；\(d\in[-0.8,0.8]\) m、\(\theta\in[-0.15,0.15]\) rad；2 万状态—图像对，跨多个城镇与环境条件。
  3. **F1Tenth 物理微型城市平台**：1:10 比例真实小车车道跟随；仅采集 400 张图像并人工标注，生成器由 CARLA 模型微调。
  4. **Airsim 无人机导航与避障**：状态为 3D 位置与四元数姿态；2 万样本；图像分辨率 64×64。
- **Benchmark 与评价指标**：
  - **经验性能**：100 个随机初始状态、200 步轨迹的未折扣累计奖励；路径跟随奖励 \(r_t=1-\min(1,|d_t|/\beta)\)。
  - **安全保证**：在 2000 个从初始分布采样的状态上，用 α,β-CROWN 逐步前向可达性验证，得到经验验证安全比例，再代入 Theorem 2 计算安全概率下界（\(\delta=0.05\)）。
- **对比基线**：
  1. **RESPO**：基于迭代可达性分析的安全强化学习。
  2. **SAC-RCBF**：将鲁棒控制障碍函数层嵌入训练。
  3. **VSRL**：将增量可达性验证融入安全 RL，保证有限时域安全。
- **消融实验**：
  - cGAN 生成器 vs. 扩散模型生成器（X-Plane）。
  - 潜变量维度 \(2,4,6,8,10,16,32,64\) 对 Assumption 1 的经验验证。
  - 自适应数据采样与课程学习属于方法组成部分，但论文未给出逐项完整消融。

## 4. 资源与算力

- 论文**未明确报告** GPU 型号、数量、训练总时长或总算力开销。
- 仅给出了训练超参数：
  - 路径跟随预训练：模仿学习自 PID 控制器，学习率 0.0005，batch size 256，200 epochs。
  - 无人机锚控制器：PPO，\(\gamma=0.99\)，学习率 0.0003，20 万步。
  - 安全训练：路径跟随 100 epochs、batch size 128、学习率 0.0002；无人机额外 20 万步 PPO、学习率 0.0002。
  - 生成器：batch size 128、学习率 7e-4、100 epochs。
- 因此，无法从论文中评估其计算成本与可复现的算力门槛；这一点属于实验报告的不完整之处。

## 5. 实验数量与充分性

- **实验规模**：
  - 4 个不同物理/仿真场景，覆盖飞机、地面车辆、真实小车、无人机。
  - 3 个安全控制基线，外加锚控制器与所提方法对比。
  - 1 组生成器类型消融（cGAN vs. diffusion），1 组潜变量维度分析（8 个维度）。
  - 性能评估每组 100 条轨迹；安全验证每组 2000 个初始状态。
- **充分性评价**：
  - **优点**：场景多样，包含真实物理平台，能较好说明方法的跨平台适用性；同时报告经验性能与形式化安全下界，评价维度较完整。
  - **不足**：
    - 物理实验仅 F1Tenth 一个平台，且训练图像仅 400 张，生成器依赖 CARLA 预训练迁移，真实世界覆盖有限。
    - 未报告多次随机种子下的均值/方差或统计显著性检验；箱线图提供分布但缺少正式统计比较。
    - 缺少对关键超参数（如 \(\lambda_1,\lambda_2\)、\(p\)、\(\alpha\)、\(\beta\)、课程学习 schedule）的敏感性分析。
    - 未与更多视觉安全方法（如 V-CBF、NeRF-based CBF 等）直接比较。
    - 消融主要集中在生成器选择，未单独量化自适应采样、课程学习、安全损失各项的贡献。
  - **公平性**：基线选择合理，且指出 VSRL 在无人机高维图像场景下因全输入空间验证不可行而失败，这反映了方法可扩展性的真实差异；但基线超参数调优程度未详细说明，存在一定比较偏差风险。

## 6. 主要结论与发现

- SPVT 在四个场景中均保持较强的经验性能，同时在半概率验证下显著提高安全概率下界。
- 在图像维度最高的无人机实验中，SPVT 明显优于所有安全训练基线；VSRL 因需要完整输入空间验证而无法扩展。
- 随着验证时域 \(K\) 增大，安全概率下界下降，但 SPVT 的下界始终高于基线。
- Assumption 1 的经验验证显示：随着潜变量维度增加，生成图像与真实图像的最小 MSE 快速下降；即使较小潜变量维度也能获得有效近似。
- cGAN 生成器在 X-Plane 上优于扩散模型变体：控制器奖励更高、安全下界更好。
- 总体结论：将生成式感知代理、可达性分析与无分布尾界结合，可以在高维视觉控制中实现“可计算的形式化安全保证”，并可通过可微安全损失与自适应采样直接训练更易验证的控制器。

## 7. 优点与亮点

- **框架设计巧妙**：半概率验证在“对初始状态做概率保证、对环境变化做最坏情况保证”之间取得平衡，避免了对未知感知分布 \(\Omega\) 建模。
- **理论支撑清晰**：Theorem 1 给出生成器代理的可靠性条件，Theorem 2 给出无分布有限样本安全下界，逻辑链条完整。
- **训练与验证闭环**：用验证工具的可微上下界构造安全损失，使形式化验证目标可直接参与梯度训练，而非仅做事后检查。
- **自适应数据机制**：优先队列 + 加权采样聚焦“难验证”状态，兼顾平均性能与安全边界；课程学习提升长时域训练稳定性。
- **实验覆盖较广**：涵盖航空、地面自动驾驶、真实物理小车与无人机，且代码开源，便于复现与后续研究。
- **对比具有针对性**：同时比较安全 RL、控制障碍函数与可达性验证三类代表性方法，能体现不同技术路线的可扩展性差异。

## 8. 不足与局限

- **感知代理假设较强**：Assumption 1 要求生成器能以 \(\epsilon\) 误差覆盖真实图像，但 \(\epsilon\) 未被显式量化，验证时如何处理 \(\epsilon\) 球也未充分展开；该假设仅通过梯度优化潜变量的 MSE 经验验证，无法严格保证。
- **输入限制明显**：控制器与生成器仅支持灰度、低分辨率图像（路径跟随 8×16，无人机 64×64），潜变量维度较小；高分辨率、彩色、多模态感知尚未覆盖。
- **物理实验有限**：F1Tenth 仅 400 张真实图像且依赖 CARLA 微调，真实环境多样性不足；未在真实道路、复杂天气或动态障碍场景中验证。
- **安全保证的统计性质**：Theorem 2 是概率下界，依赖初始状态 i.i.d. 采样；若真实部署分布与采样分布不一致，保证会失效。环境变化虽按最坏情况处理，但生成器覆盖不足时仍可能漏检。
- **实验报告不完整**：未报告算力资源、随机种子重复次数、超参数敏感性；消融不够系统，难以判断各组件独立贡献。
- **基线覆盖有限**：未与视觉控制障碍函数、NeRF 安全过滤器等更贴近视觉安全的最新方法比较；部分基线在其原始设定下可能需要额外调参。
- **应用限制**：方法依赖已知动力学模型 \(f\)，对模型误差敏感；验证工具 α,β-CROWN 的可扩展性仍受网络规模约束，长时域 \(K\) 下安全下界下降明显。

（完）
