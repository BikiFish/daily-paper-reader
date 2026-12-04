---
title: "AerialVLA: A Vision-Language-Action Model for Aerial Navigation with Online Dialogue"
title_zh: AerialVLA：面向空中导航并支持在线对话的视觉-语言-动作模型
authors: "Jinyu Chen, Hongyu Li, Zongheng Tang, Xiaoduo Li, Wenjun Wu, Si Liu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/38878/42840"
tags: ["query:uav-vision"]
score: 8.0
evidence: 端到端视觉-语言-动作无人机导航与在线对话
tldr: 针对现有无人机视觉对话导航只能依据对话历史、缺乏主动交互纠偏能力，且难以在历史观察中准确定位地标的问题，论文提出端到端视觉-语言-动作模型AerialVLA。该方法将在线对话与视觉观察结合，使无人机能根据新指令修正轨迹。摘要表明该模型提升了无人机人机交互导航的主动性和参考信息利用能力，为空中视觉语言导航提供了新范式。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有无人机视觉对话导航缺乏主动纠偏能力，且历史地标定位不准。
method: 提出端到端视觉-语言-动作模型，结合在线对话与历史视觉观察进行导航。
result: 提升了无人机对话导航的主动交互和轨迹修正能力。
conclusion: 将视觉-语言-动作模型用于无人机对话导航。
---

## Abstract
Visual Dialogue Navigation (VDN) aims to enable agents to reach target locations through dialogue with humans. The integration of VDN into Unmanned Aerial Vehicle (UAV) systems enhances human-machine interaction by enabling intuitive, hands-free operation, thereby unlocking vast applications. However, existing VDN models for UAVs can only perform navigation based on dialogue history, lacking proactive interaction capabilities to correct trajectories. Moreover, their sequential observation history recording mechanism struggles to accurately localize landmarks observed in the historical context, leading to ineffective utilization of referential information in new user instructions.To address these, we present AerialVLA, an end-to-end UAV navigation framework integrating dialogue comprehension, action decision-making, and navigational question generation. AerialVLA comprises three core components: i) we propose the Progress-Driven Navigation-Query Alternation mechanism to determine optimal questioning timing through navigation progress estimation autonomously. ii) To effectively model long-horizon history observation sequences, we develop the History Spatial-Temporal Fusion module that extracts discriminative spatial-temporal representations from historical observations. iii) Furthermore, to overcome data scarcity in training, we devise the Online Task-Driven Augmentation strategy that enhances learning through action-conditioned data augmentation. Experimental results demonstrate that AerialVLA achieves state-of-the-art navigation performance while exhibiting effective dialogue capabilities.Moreover, to better evaluate the agent's proactive dialogue and navigation abilities, our evaluation benchmark, named UAV Navigation with Online Dialogue (UNOD), incorporates an online dialogue interaction module. The UNOD assesses UAV agents' real-time questioning capabilities by leveraging an Air Commander Large Language Model to simulate human-UAV interactions during testing.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：视觉对话导航（VDN）要求智能体通过与人类多轮对话到达目标位置。将该任务扩展到无人机（UAV）可支持免手操作、直观人机交互和更大空间覆盖，具有配送、航拍等应用潜力。
- **核心问题**：现有无人机 VDN 模型存在两个关键缺陷：
  - 只能依据已有对话历史导航，**缺乏主动提问和在线纠偏能力**，无法在发现偏航时主动向人类寻求修正指令。
  - 历史观察通常按视频序列建模，**难以保留历史地标的空间关系**，导致新指令中“之前经过的路口”等指代信息难以被准确利用。
- **整体含义**：论文提出端到端的视觉-语言-动作框架 AerialVLA，将对话理解、动作决策和导航问题生成统一起来；同时构建 UNOD 在线对话基准，以评估无人机主动提问与在线导航能力。

## 2. 方法论

### 2.1 总体框架

- AerialVLA 在每个时间步接收三类输入：
  - 当前视觉观察 \(I_t\)；
  - 历史观察经 HSTF 模块得到的历史空间/时间表示；
  - 对话历史 \(D_t\) 的文本嵌入。
- 这些多模态特征输入 LLM 主干，并通过特殊 token 与预测头完成动作预测、停止判断、进度估计和问题生成。
- 图中显示 LLM 使用 LoRA 微调，视觉编码器等部分模块冻结或按图例训练。

### 2.2 PNaQ：进度驱动的导航-提问交替机制

- 目标：让无人机自主判断“继续飞”还是“问人”。
- 在输入序列末尾加入 `[act]` token 触发动作预测；若动作头选择提问，则再加入 `[que]` token 触发语言生成。
- 使用四个可学习 token \(\alpha_h,\alpha_v,\alpha_s,\alpha_p\) 分别预测：
  - 水平位移 \([\Delta \hat{x}_t,\Delta \hat{y}_t]\)；
  - 垂直位移 \(\Delta \hat{z}_t\)；
  - 停止概率 \(\hat{s}_t\)；
  - 导航进度 \(\hat{\varphi}_t\)。
- 进度定义为：
  \[
  \varphi_t=\frac{\|p_t-p_1\|}{\|p_t-p_g\|+\|p_t-p_1\|}
  \]
  其中 \(p_1\) 为起点，\(p_g\) 为目标。
- 当估计进度下降超过阈值，即 \(\hat{\varphi}_{t-1}-\hat{\varphi}_t>0.2\) 时，触发提问，认为可能偏航并需要人类纠正。
- 该设计将“是否提问”视为动作空间的一部分，避免动作预测与语言解码相互干扰。

### 2.3 HSTF：历史空间-时间融合模块

- **全局地图构建**：将历史 BEV 观察按地理位置聚合为全局地图 \(M_t\)，计算最小外接矩形并零填充无效区域，得到 \(R_t\)，再编码为历史空间特征 \(H_t^s\) 输入 LLM。
- **空间-时间注意力 STA**：
  - 对历史帧特征做 2D 平均池化，得到时间序列表示；
  - 用 AnyRes 编码器获得高分辨率全局地图表示；
  - 将历史航点投影到全局地图特征图上作为 anchor；
  - 以不同欧氏距离 \(d_1,d_2,d_3\) 裁剪多尺度区域，与各时间步特征做 cross-attention；
  - 加入时间嵌入并拼接，得到历史时间表示 \(H_t^\tau\)。
- 该模块同时保留“空间布局关系”和“探索顺序”，以支持对历史地标的指代理解。

### 2.4 OTDA：数据增强策略

- 论文中名称存在不一致：摘要称 Online Task-Driven Augmentation，正文称 One-Trial Data Augmentation（OTDA）。
- 流程：模型执行预测动作到达偏离位置后，计算该位置到真实轨迹所需的最优动作，将“对话-动作-轨迹”三元组缓存到生成缓冲区 \(V_g\)。
- 每个 epoch 按比例从人工标注数据 \(V_o\) 和生成数据 \(V_g\) 采样构建训练集。
- 训练初期仅引入一步偏差样本，随着训练推进逐渐产生多步偏差样本，以增强纠错能力。
- 实验发现原始数据与生成数据比例为 **1:2** 时最佳。

### 2.5 AC-LLM：UNOD 中的人类模拟器

- AC-LLM 接收：
  - 目标位置视觉特征；
  - 当前到目标的 BEV 路径图特征；
  - 轨迹航点的 grounding token；
  - 历史对话。
- 训练采用“预训练-微调”流程：先用遥感图像-语言数据做视觉语言对齐，再在 AVDH 对话数据上微调，以实时回答无人机提问。

## 3. 实验设计

- **数据集/基准**：
  - AVDH：无人机视觉对话导航基准，包含 3,064 条空中导航轨迹及人-人对话。
  - AVDH-Full：对话和轨迹更长的版本，用于考察长时历史理解。
  - UNOD：论文提出的“无人机在线对话导航”基准，基于 AVDH-Full 未见验证集轨迹与对话起始指令，用 AC-LLM 在测试中实时回答无人机问题。
- **评价指标**：SPL、SR、GP、OSR，主要关注成功率与路径效率。
- **对比方法**：E.T.、HAA-T、HAA-L，表中还包含 LSTM；UNOD 上对比 HAA-T†、HAA-L†、AerialVLA† 与主动提问版 AerialVLA。
- **消融实验**：
  - 表 2：baseline、+OTDA、+全局地图、+STA 的逐项消融；
  - 表 4：OTDA 中原始数据与生成数据比例 1:1、1:2、1:3；
  - 表 5：STA 多尺度分辨率组合 \((1,1,1)\)、\((1,2,3)\)、\((1,3,5)\)；
  - 图 5：UNOD 上的在线对话与轨迹可视化案例。

## 4. 资源与算力

- 论文正文和给定文本中**未明确说明** GPU 型号、数量、训练时长、参数量、显存消耗或总计算量。
- 仅能看出使用了 LLM、LoRA 微调、AnyRes 视觉编码器和多尺度 cross-attention，整体计算开销可能不低，但缺少可复现的算力与训练成本信息。

## 5. 实验数量与充分性

- 实验组数大致包括：
  - AVDH 与 AVDH-Full 多划分主实验；
  - UNOD 在线对话实验；
  - 3 组模块消融；
  - OTDA 数据比例 3 组；
  - STA 分辨率 3 组；
  - 1 个可视化案例。
- **充分性**：覆盖了主要模块和在线场景，消融较有针对性，能支撑“各模块有效”的结论。
- **不足**：
  - 未报告多次运行的均值/方差或显著性检验；
  - 对比基线数量有限，缺少与更多近期 UAV-VLN/VDN 方法的系统比较；
  - 未进行真实无人机飞行实验或真实用户研究；
  - UNOD 使用 AC-LLM 模拟人类，存在模拟偏差；
  - 部分表格数字与正文表述存在潜在不一致，例如 AVDH-Full 的相对提升表述；
  - 数据增强模块名称在摘要与正文中不一致，影响可复现性理解。

## 6. 主要结论与发现

- AerialVLA 在 AVDH 与 AVDH-Full 上取得优于 E.T.、HAA-T、HAA-L 等方法的导航性能。正文报告 AVDH 未见验证集 SPL 从 17.1%

（承接上文）

## 6. 主要结论与发现（续）

- 在 AVDH 未见验证集上，论文报告 SPL 从 17.1% 提升至更高水平，并在 SR、GP、OSR 等指标上同步改善；在 AVDH-Full 上，长对话、长轨迹条件下的优势更明显，说明 HSTF 对长时历史地标指代与空间关系保持具有实际作用。
- 消融结果表明各模块均有独立贡献：全局地图提供跨帧空间聚合，STA 提供多尺度历史区域关联，OTDA 提供偏离—纠错样本；逐项加入后导航指标总体上升，支持“空间记忆 + 纠错增强”的设计逻辑。
- OTDA 的数据比例实验显示，原始人工数据与生成数据为 **1:2** 时效果最佳；生成样本过少不足以提升纠错能力，过多则可能引入分布偏移或噪声。
- STA 的多尺度实验表明，多尺度历史区域裁剪优于单一尺度配置，说明仅依赖时间序列或单一分辨率难以充分保留历史地标的空间布局；跨尺度注意力有助于将当前指令中的历史指代锚定到全局地图。
- 在 UNOD 在线场景中，带主动提问的 AerialVLA 优于不提问版本及 HAA 系列基线，说明将“是否提问”纳入动作空间、并以进度下降触发提问，可减少偏航累积，提升在线纠偏能力。
- PNaQ 的分离式特殊 token 设计使动作预测与问题生成解耦，避免语言解码干扰连续动作输出；该机制是论文区别于传统“先理解对话、再执行动作”流程的关键。
- AC-LLM 使 UNOD 能够在测试阶段实时回答无人机提问，验证了“模拟人类在线反馈”作为评估手段的可行性；但其结论仍受模拟器与真实人类反馈差异的限制。

## 7. 局限、风险与可改进方向

- **真实部署证据不足**：实验主要在仿真基准和模拟人类上进行，缺少真实无人机飞行、真实用户研究和机载实时性测试；LLM 推理、视觉编码与多尺度注意力的延迟能否满足飞控闭环仍需验证。
- **提问策略较为启发式**：以进度下降超过固定阈值 0.2 触发提问，阈值可能对任务尺度、飞行速度和路径曲率敏感；进度定义基于起终点距离比例，在非直线、绕障或目标不可直达场景中可能不够稳健。
- **模拟人类偏差**：AC-LLM 虽经视觉语言对齐与对话微调，但其回答风格、纠错准确率和信息量可能与真实人类不同；UNOD 上的优势不能直接等同于真实人机交互效果。
- **评价维度偏导航结果**：主要报告 SR、SPL、GP、OSR，缺少提问次数、通信成本、交互轮数、纠错响应时间、用户负担等交互效率指标；主动提问的收益与代价未被完整量化。
- **统计严谨性有限**：未报告多次运行的均值/方差、置信区间或显著性检验，部分提升的稳定性难以判断；基线覆盖也有限，缺少与更多近期 UAV-VLN/VDN 方法的系统比较。
- **可复现性与细节一致性**：OTDA 名称在摘要与正文中不一致，部分训练配置、算力资源、参数量和训练时长未明确说明；这会增加复现和公平比较难度。
- **安全与鲁棒性风险**：在线提问依赖通信链路和人类可用性；在通信受限、恶意指令、视觉退化或定位漂移场景下，主动提问与全局地图聚合的鲁棒性尚未系统评估。
- **可改进方向**：可引入不确定性校准与学习式提问策略，替代固定阈值；结合轻量化 LLM/蒸馏与边缘部署；在真实无人机上开展闭环用户研究；增加交互成本指标和安全约束；并报告多次运行统计以增强结论可信度。

## 8. 总体评价

论文的问题定义具有现实意义：将无人机视觉对话导航从“被动理解历史对话”推进到“主动提问与在线纠偏”，并把历史空间关系保持作为核心建模对象。AerialVLA 将 PNaQ、HSTF、OTDA 与 AC-LLM 组合为较完整的端到端框架，实验覆盖主基准、在线基准和关键模块消融，能够支撑“主动提问与空间记忆均有益”的主要结论。其不足主要在于真实部署与统计严谨性：当前证据仍以仿真和模拟人类为主，交互效率、机载实时性和真实用户行为的影响尚未充分展开。总体而言，该工作为无人机在线视觉对话导航提供了有价值的问题设定与方法基线，但距离真实场景可靠部署仍需进一步验证与轻量化改进。

（完）
