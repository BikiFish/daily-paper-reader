---
title: "Towards Autonomous UAV Visual Object Search in City Space: Benchmark and Agentic Methodology"
title_zh: 面向城市空间的无人机自主视觉目标搜索：基准与智能体方法
authors: "Yatai Ji, Zhengqiu Zhu, Yong Zhao, Beidan Liu, Chen Gao, Yihao Zhao, Sihang Qiu, Yue Hu, Quanjun Yin"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/38898/42860"
tags: ["query:uav-vision"]
score: 7.0
evidence: 具备感知-推理-规划的无人机自主视觉目标搜索
tldr: 针对城市环境中无人机自主视觉目标搜索面临语义冗余、相似目标歧义与探索利用困境的问题，本文提出首个城市静态目标自主搜索基准CityAVOS，包含六类目标共2420个任务，并提出感知-推理-规划搜索智能体PRPSearcher。实验表明该方法在复杂城市场景中优于现有方案，为无人机自主视觉搜索与视觉导航提供统一评测基础。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 城市复杂环境下无人机自主视觉搜索受语义冗余、目标歧义与探索困境制约。
method: 构建CityAVOS基准并提出感知-推理-规划一体的PRPSearcher搜索智能体。
result: 在六类目标2420个任务上，所提智能体搜索表现优于现有基线方法。
conclusion: 为无人机自主视觉搜索与规划研究提供标准化基准与方法参考。
---

## Abstract
Aerial Visual Object Search (AVOS) tasks in urban environments require Unmanned Aerial Vehicles (UAVs) to autonomously search for and identify target objects based on visual inputs without external guidance. Existing approaches struggle in complex urban environments due to redundant semantic processing, similar object ambiguity, and the exploration-exploitation dilemma. To advance research and support the AVOS task, we introduce CityAVOS, the first benchmark dataset for autonomous search of static urban objects. It features 2,420 tasks of varying difficulty across six object categories, designed to rigorously evaluate UAV search strategies. To solve the AVOS task, we also propose PRPSearcher (Perception-Reasoning-Planning Searcher), a novel agentic method powered by multi-modal large language models (MLLMs) that enables a UAV agent to think and reason like humans on visual cues when searching for objects. Specifically, PRPSearcher constructs three specialized maps: an object-centric dynamic semantic map enhancing spatial perception, a 3D cognitive map based on semantic "attraction" values for target reasoning, and a 3D uncertainty map for balanced exploration-exploitation search. Moreover, we propose a denoising mechanism to mitigate interference from similar objects and design an Inspiration Promote Thought prompting mechanism for adaptive action planning. Experimental results on CityAVOS demonstrate that PRPSearcher surpasses existing baselines in both success rate and search efficiency (on average: +37.69% SR, +28.96% SPL, -30.69% MSS, and -46.40% NE). Our work paves the way for future advances in embodied visual target search.

---

## 论文详细总结（自动生成）

# 论文总结：面向城市空间的无人机自主视觉目标搜索

## 1. 核心问题与研究动机

- **任务背景**：城市环境中的无人机（UAV）视觉目标搜索具有物流末端配送、应急救援等应用价值。传统方法多依赖元启发式算法或深度强化学习优化飞行路径，但往往忽视无人机动态视觉观测的潜力。
- **AVOS 任务定义**：无人机在无外部导航指令、无先验地图的条件下，仅依据目标图像与文本描述，在陌生城市环境中自主搜索并识别目标物体。这与室内 ImageNav 任务的关键区别在于：室外空间尺度大、语义信息丰富且存在大量相似物体，智能体不仅要推理目标可能位置，还需具备高效空间探索能力。
- **三大挑战**：
  1. 城市物体语义复杂冗余，现有语义栅格/点云地图在计算效率与建图精度上不足；
  2. 城市中商店、广告牌、车辆等视觉相似物体多，远程难以区分，易受干扰；
  3. 建筑、树木遮挡造成视觉盲区，单纯语义搜索会遗漏未知区域，而广泛探索又效率低下，形成探索-利用困境。
- **整体含义**：论文旨在填补城市空间 AVOS 任务缺乏专用基准与有效基线方法的空白，推动具身视觉目标搜索研究。

## 2. 方法论：PRPSearcher

### 2.1 核心思想

PRPSearcher（Perception-Reasoning-Planning Searcher）是一个由多模态大语言模型（MLLM）驱动的智能体方法，模仿人类搜索时的“感知—推理—规划”三阶段认知过程，通过构建三种专用 3D 地图分别增强空间感知、目标推理与动作规划能力。

### 2.2 感知阶段：目标中心 3D 动态语义地图与不确定性地图

- **目标相关语义推理**：利用 MLLM 根据任务图像与文本描述推理与目标相关的语义元素集合 \(E_n\)，并将其作为分割提示，过滤无关语义。
- **语义分割与 3D 投影**：使用 Ground-SAM 对 RGB 图像分割，得到掩码、边界框与标签；结合深度图与无人机位姿，将像素投影到 3D 网格。
- **动态语义地图更新**：对每个网格统计其包含的语义标签出现频率，取众数作为该网格语义类别；每次观测均执行更新，实现动态建图。
- **3D 不确定性地图**：初始所有网格不确定性为 1；无人机观测时，对视野内可见网格按距离衰减函数 \(f(d)=1-e^{-\alpha d}\) 更新不确定性，距离越近衰减越强，用于量化空间探索程度。

### 2.3 推理阶段：吸引力驱动的 3D 认知地图与去噪机制

- **3D 认知地图**：MLLM 评估每个语义类别对目标的“吸引力”值 \(A\)，将其赋给语义地图对应网格，形成与语义地图同尺寸的认知地图 \(C\)，表示各位置成为目标的可能程度。
- **去噪机制**：维护一个镜像认知地图 \(C'\)，记录网格是否已被识别；观测时将可见且在一定步长范围内的网格标记为已识别（置 0）；最终认知地图按 \(C=C\cdot C'\) 去噪，抑制已识别区域及相似非目标物体的干扰。

### 2.4 规划阶段：探索-利用平衡与 IPT 提示机制

- **探索建议**：定义动作奖励为执行该动作后可见网格不确定性减少量之和，选择奖励最大的动作作为探索建议 \(a^*_{\text{exploration}}\)。
- **利用建议**：取认知地图中吸引力最大的网格集合，用 DBSCAN 聚类，选最大簇中心作为目标点，生成导航至该点的利用建议 \(a^*_{\text{exploitation}}\)。
- **IPT（Inspiration Promote Thought）提示机制**：将利用建议作为长期指导写入规划提示；仅当探索动作奖励超过阈值 \(\theta_T\) 时，才将探索建议以“灵感”形式注入提示，即  
  \(\text{Prompt}_{\text{plan}}=\text{Advice}_{\text{exploit}}+I(\text{Reward}(a^*)>\theta_T)\cdot\text{Advice}_{\text{explore}}\)。  
  该机制模拟人类“还有个地方没检查”的自发念头，自适应平衡探索与利用。

## 3. 实验设计

- **数据集/场景**：基于 EmbodiedCity 平台（Unreal Engine 5.3 + AirSim）构建 CityAVOS 基准，包含 6 类目标（建筑、车辆、商店、广告牌、标志、设施）、2,420 个任务，场景面积 5,600–82,800 平方米，分 easy（小场景唯一目标）与 hard（大场景非唯一目标）两级难度。
- **评价指标**：成功率（SR）、成功加权逆路径长度（SPL）、平均搜索步数（MSS）、导航误差（NE）。
- **对比方法**：
  - 基础方法：随机探索（RE）、前沿探索（FBE）；
  - 室内 ImageNav 方法：L3MVN、WMNav；
  - 室外方法：STMR；
  - 人类基线：5 名具有无人机操作经验的研究生。
- **实验规模**：受 API 限制，从 2,420 个任务中随机选取 605 个（25%）进行主实验；MLLM 使用 GPT-4o，输入图像缩放至 640×480。

## 4. 资源与算力

- 论文**未明确说明**使用的 GPU 型号、数量或训练时长。
- 方法本身不涉及模型训练，主要依赖 GPT-4o 的零样本推理与 API 调用；文中仅提到“Due to API limitations”而选取 25% 任务做实验，间接反映推理成本约束。
- 因此，无法从文中评估其计算资源开销与可复现的算力配置。

## 5. 实验数量与充分性

- **主要实验组**：
  - 主对比实验 1 组：7 种方法（含人类）× 3 种任务划分（easy/hard/total）× 4 项指标；
  - 语义地图消融 1 组：free-prompt、human-design、object-centric 三种提示策略；
  - 探索/利用消融 1 组：去掉利用建议、去掉探索建议、完整模型；
  - IPT 阈值敏感性实验 1 组：7 个 \(\theta_T\) 取值（1、0.5、0.2、0.1、0.05、0.02、0）；
  - 案例研究 2 例：成功与失败各一。
- **充分性评价**：
  - 优点：覆盖多难度、多类型基线、关键模块消融与超参数分析，实验结构较完整；包含人类基线，提供性能上界参照。
  - 不足：仅使用 25% 任务，未报告随机种子、重复次数或方差/置信区间，统计显著性不明；仅在单一仿真数据集上验证，缺乏跨数据集泛化实验；基线方法多为室内方法适配，是否针对 AVOS 充分调优未说明，公平性存在一定不确定性。

## 6. 主要结论与发现

- PRPSearcher 在 CityAVOS 总任务上达到 **53.50% SR、40.57% SPL**，相对现有基线平均提升 **+37.69% SR、+28.96% SPL、-30.69% MSS、-46.40% NE**。
- 随机探索与前沿探索表现很差，说明 AVOS 无法仅靠盲目空间探索解决。
- 室内 ImageNav 方法（L3MVN、WMNav）因语义理解能力取得一定提升，但受限于城市场景；室外 STMR 在 hard 任务上 SR 达 20.96%，体现推理能力的重要性。
- 人类基线整体最佳（总 SR 70.92%），但随难度增加性能下降，说明 AVOS 任务本身具有挑战性。
- 消融表明：目标中心语义地图优于自由提示与人工设计提示；探索与利用建议均重要，去掉利用建议后性能下降更明显；\(\theta_T=0.1\) 为最佳探索-利用平衡点。
- 失败案例显示，当视觉信息稀疏、语义线索有限时，智能体的空间探索效率不足，与人类仍有明显差距。

## 7. 优点

- **基准贡献**：提出首个城市空间 AVOS 基准 CityAVOS，包含 2,420 个任务、6 类目标、两级难度，基于高保真 UE5+AirSim 仿真，填补领域空白。
- **方法设计**：三阶段类人认知框架清晰，三种地图分工明确；目标中心动态语义地图有效减少冗余语义；去噪机制针对相似物体干扰；IPT 机制以可调阈值实现探索-利用自适应平衡，具有可解释性。
- **零样本能力**：无需训练，直接利用 MLLM 的语义推理与常识能力，具备较好的任务泛化潜力。
- **实验较全面**：包含多类基线、人类对照、模块消融、超参数敏感性与案例研究；代码开源，便于复现与后续研究。

## 8. 不足与局限

- **仿真到现实的差距**：全部实验在 EmbodiedCity 仿真平台完成，未在真实无人机上验证，存在 sim-to-real 迁移风险。
- **实验覆盖有限**：仅使用 25% 任务（605/2,420），未报告重复实验与方差，统计可靠性受限；未在其他 AVOS 或户外导航数据集上验证泛化性。
- **对 MLLM API 的依赖**：核心推理依赖 GPT-4o，未比较其他 MLLM；API 成本、延迟与版本变化会影响可复现性和实时部署。
- **实时性未评估**：方法需频繁调用 MLLM 与分割模型，论文未报告单步推理耗时或机载部署可行性。
- **感知依赖分割质量**：Ground-SAM 的分割误差会传播到语义地图与认知地图，影响后续推理。
- **任务范围有限**：仅针对静态目标，未涉及动态目标、多智能体协同或复杂交互场景；失败案例表明稀疏语义下的空间探索效率仍是瓶颈。
- **基线公平性**：部分基线为室内方法适配，是否充分调优未说明；人类基线仅 5 人，样本量较小。
- **算力信息缺失**：未披露 GPU 型号、数量与推理时长，不利于资源评估与复现。

（完）
