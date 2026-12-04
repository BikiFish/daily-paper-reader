---
title: "IndoorUAV: Benchmarking Vision-Language UAV Navigation in Continuous Indoor Environments"
title_zh: IndoorUAV：连续室内环境中视觉语言无人机导航基准
authors: "Xu Liu, Yu Liu, Hanshuo Qiu, Yang Qirong, Zhouhui Lian"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/39562/43523"
tags: ["query:uav-vision"]
score: 7.0
evidence: 连续室内环境中的视觉语言无人机导航基准与方法
tldr: 视觉语言导航使智能体依据语言指令与视觉观测在复杂环境中导航，但现有研究多集中于地面机器人或室外无人机，室内无人机场景尚待探索。作者提出IndoorUAV基准与方法，从Habitat模拟器筛选上千个结构丰富的室内场景并模拟真实无人机飞行动力学采集数据。该工作填补了室内无人机视觉语言导航的空白，为巡检、配送与救援等应用提供评测基础。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 室内无人机视觉语言导航研究不足，却对巡检、配送与救援等应用十分重要。
method: 提出IndoorUAV基准与方法，基于Habitat构建千余室内场景并模拟真实飞行动力学采集数据。
result: 构建了面向室内无人机的视觉语言导航基准并验证相应方法。
conclusion: 填补了室内无人机视觉语言导航的研究空白并提供评测基础。
---

## Abstract
Vision-Language Navigation (VLN) enables agents to navigate in complex environments by following natural language instructions grounded in visual observations. Although most existing work has focused on ground-based robots or outdoor Unmanned Aerial Vehicles (UAVs), indoor UAV-based VLN remains underexplored, despite its relevance to real-world applications such as inspection, delivery, and search-and-rescue in confined spaces. 
To bridge this gap, we introduce IndoorUAV, a novel benchmark and method specifically tailored for VLN with indoor UAVs. We begin by curating over 1,000 diverse and structurally rich 3D indoor scenes from the Habitat simulator. Within these environments, we simulate realistic UAV flight dynamics to collect diverse 3D navigation trajectories manually, further enriched through data augmentation techniques. Furthermore, we design an automated annotation pipeline to generate natural language instructions of varying granularity for each trajectory. This process yields over 16,000 high-quality trajectories, comprising the IndoorUAV-VLN subset, which focuses on long-horizon VLN. 
To support short-horizon planning, we segment long trajectories into sub-trajectories by selecting semantically salient keyframes and regenerating concise instructions, forming the IndoorUAV-VLA subset. Finally, we introduce IndoorUAV-Agent, a novel navigation model designed for our benchmark, leveraging task decomposition and multimodal reasoning.
We hope IndoorUAV serves as a valuable resource to advance research on vision-language embodied AI in the indoor aerial navigation domain.

---

## 论文详细总结（自动生成）

# IndoorUAV 论文总结

## 1. 核心问题与整体含义
- **研究动机**：视觉语言导航（VLN）要求智能体依据自然语言指令和视觉观测在复杂环境中导航。现有工作主要集中于两类场景：室内地面机器人/四足机器人，以及室外无人机（UAV）。
- **关键空白**：**复杂、杂乱、结构化的连续 3D 室内环境中的无人机 VLN** 仍缺乏系统研究。该场景与地面室内 VLN、室外空中 VLN 均有本质差异。
- **核心挑战**：
  - 室内无人机需要自由 3D 机动、垂直推理和精细空间理解；
  - 室内空间存在密集障碍、窄走廊和高精度避障需求；
  - 现有 R2R、RxR、VLN-CE 等地面基准受限于 2D 平面导航，室外空中基准又偏开放稀疏，难以直接迁移。
- **整体含义**：论文提出 **IndoorUAV**，首个面向连续室内环境的无人机 VLN 大规模基准与方法体系，旨在推动巡检、配送、搜救等室内空中具身智能应用。

## 2. 方法论
### 2.1 IndoorUAV Benchmark 构建
- **场景来源**：从 Habitat 模拟器中筛选 **1,075 个**高质量 3D 室内场景，来源包括 Matterport3D、Gibson、HM3D、Replica，覆盖住宅、办公和公共空间。
- **连续 3D 运动**：移除 Habitat 内置导航网格（navmesh）约束，使 UAV 可在三维空间中自由移动。
- **4 DoF 动作空间**：
  - 前向运动；
  - 垂直升降；
  - 左右横移；
  - 偏航旋转。
- **双尺度动作设计**：
  - 前向小步 0.15 m，大步 0.9 m；
  - 小转角 3°，大转角 15°；
  - 该设计适合室内精细避障与稳定飞行。
- **轨迹采集与增广**：
  - 由有经验操作员在模拟器中手动遥操作 UAV，从预设起点飞至目标点，获得自然平滑轨迹；
  - 采用轨迹反向、子轨迹重组等增广策略提升多样性；
  - 最终形成 **50,965 条**轨迹，其中 IndoorUAV-VLN 16,040 条，IndoorUAV-VLA 34,925 条。
- **自动指令标注流水线**：
  - 根据显著运动变化选取关键帧，如急转超过 45°、垂直爬升超过 1 m、长距离直线飞行等；
  - 为关键帧标注动作类型；
  - 使用 GPT-4o 描述关键帧图像：先描述位置（如厨房），再按 near/mid/far 与 left/center/right 的由粗到细尺度描述邻近物体和结构；
  - 将图像描述拼接后再次输入 GPT-4，生成完整导航指令；
  - 每条轨迹配有两种粒度指令：详细长指令和较短粗粒度目标指令。
- **两个互补子集**：
  - **IndoorUAV-VLN**：长时程导航，平均路径约 21.6 m，平均指令约 112 词，强调多步语言理解和目标导向规划。
  - **IndoorUAV-VLA**：短时程低层控制，将长轨迹按语义显著关键帧切分为 1–3 个可执行动作的子轨迹，并重新生成简洁指令；平均路径约 2.2 m，平均指令约 14.5 词。

### 2.2 IndoorUAV-Agent
- **核心思想**：采用“LLM 任务分解 + VLA 低层执行”的层次化框架，兼顾长时程语言理解与短时程精细控制。
- **短时程 VLA 任务**：
  - 直接微调 **π0** 模型；
  - 输入当前自我中心视觉观测、短指令和当前状态 \(s_t=(x_t,y_t,z_t,\theta_t)\)；
  - 输出未来 \(h\) 步的连续状态序列：
    \[
    S_{t+1:t+h+1}=\mathrm{Model}_{VLA}(O_1,O_t,I,s_t)
    \]
  - 由语言条件视觉编码器和轨迹解码器预测低层连续控制。
- **长时程 VLN 任务**：
  - 先用 GPT-4o 将长指令分解为 \(n\) 个 VLA 风格子指令，每个子任务通常对应 1–3 个动作；
  - 再依次调用 π0-based VLA 模型预测并执行各段轨迹；
  - 对第 \(i\) 个子任务，使用第 \(i-1\) 个子任务预测的末状态图像作为当前输入的首参考帧，以保持时序连续性并缓解误差累积。
- **形式化对比**：
  - 传统 VLN 模型可写为 \(a_t=\mathrm{Model}_{VLN}(O_{1:t},I)\)，输出离散导航动作；
  - 本文长时程方法则先将 \(I\) 分解为 \(\{I_1,\dots,I_n\}\)，再逐段执行 VLA 控制。

## 3. 实验设计
- **数据集 / 场景**：
  - 使用论文自建的 **IndoorUAV-VLN** 与 **IndoorUAV-VLA** 两个子集；
  - 场景来自 Habitat 中的 MP3D、Gibson、HM3D、Replica，共 1,075 个室内场景；
  - VLN 子集区分 **Test Seen / Test Unseen**，用于评估已见与未见过环境中的泛化。
- **难度划分**：
  - VLN：少于 120 个动作为 easy，120–200 为 medium，超过 200 为 hard；
  - VLA：涉及 1 类动作为 easy，2 类为 medium，3 类为 hard。
- **评价指标**：
  - **SR**：VLA 要求终点距目标小于 0.5 m 且偏航差小于 \(\pi/4\)；VLN 要求终点距目标小于 2 m；
  - **NDTW**：衡量预测轨迹与参考轨迹的对齐程度；VLA 同时考虑 3D 坐标与偏航角并加权，VLN 仅计算 3D 坐标 NDTW；
  - **NE**：终点到目标距离；
  - **OSR**：预测轨迹中任一点是否满足成功条件。
- **对比方法**：
  - VLA 表（表 2）对比 7 种方法：GPT-4o、Seq2Seq*、CMA*、OpenVLA*、π0-FAST*、NaVid*、π0*；
  - VLN 表（表 3）对比 7 种方法：GPT-4o、Seq2Seq*、CMA*、π0*、NaVid*、OpenFly-Agent*、Ours；
  - 带 * 表示在数据集上微调。
- **实验形式**：
  - VLA 在 Full/Easy/Medium/Hard 上报告 SR 与 NDTW；
  - VLN 在 Seen/Unseen 上报告 NE、SR、OSR、NDTW；
  - 另提供动作分布、轨迹长度分布统计和定性可视化。

## 4. 资源与算力
- 论文**未明确报告** GPU 型号、数量、训练时长、总计算量或微调超参数。
- 文中仅提及使用 **Habitat 模拟器**进行数据生成、使用 **GPT-4o**进行指令生成与任务分解，并对 π0、OpenVLA、π0-FAST、NaVid 等模型进行微调。
- 因此无法从论文中评估训练成本、推理成本与可复现性；这是实验披露方面的明显缺失。

## 5. 实验数量与充分性
- **实验规模**：
  - VLA 子集：7 种方法 × 4 个难度设置（Full/Easy/Medium/Hard）× SR/NDTW；
  - VLN 子集：7 种方法 × 2 个划分（Seen/Unseen）× 4 个指标；
  - 另有数据集统计分析、动作分布、轨迹长度分布和定性结果展示。
- **充分性**：
  - 覆盖了传统 VLN、VLA、VLM 和空中导航代表方法，基线具有一定代表性；
  - VLN 设置 Seen/Unseen 有助于观察场景泛化；
  - 与相同低层策略但无任务分解的 π0 对比，可部分说明任务分解的有效性。
- **不足**：
  - 缺少系统性消融实验，如分解粒度、关键帧选择策略、指令粒度、动作尺度、历史观测长度、不同 LLM 规划器等；
  - 未报告多次运行方差或统计显著性；
  - 未说明训练超参、数据划分细节和防数据泄漏措施；
  - VLA 子集未区分 Seen/Unseen，泛化评估不如 VLN 充分；
  - GPT-4o 未标星，推测为未微调/零样本，与微调基线对比时需谨慎；
  - 总体实验属于“基准建立 + 初步基线验证”，充分性中等，尚不足以全面刻画方法边界。

## 6. 主要结论与发现
- IndoorUAV 对当前模型构成显著挑战，最佳模型仍远低于实际室内无人机导航需求。
- **VLA 任务**：
  - 微调 π0 表现最佳，Full 集 SR 为 **27.16%**，NDTW 为 **9.44%**；
  - Easy 集 SR 达 **46.58%**，Medium 为 **21.64%**，Hard 仅 **7.55%**；
  - 传统 VLN 回归模型难以适应低层连续动作空间，SR 多低于 3%。
- **VLN 任务**：
  - IndoorUAV-Agent 在 Seen/Unseen 上取得最佳 SR：**7.29% / 5.06%**；
  - NDTW 最佳：**17.19% / 15.65%**；
  - 相比无任务分解的 π0 基线，Seen SR 提升 **+4.37%**，Unseen SR 提升 **+2.23%**，说明指令分解对长时程导航有效。
- NaVid 出现较高 OSR 但极低 SR 的现象，主要原因是难以正确预测停止动作，导致越过目标区域。
- 总体而言，短时程低层控制已有一定可行性，但长时程室内空中 VLN 仍非常困难。

## 7. 优点
- **首个大规模室内 UAV VLN 基准**：填补地面室内 VLN 与室外空中 VLN 之间的空白。
- **场景多样性强**：1,075 个场景、50,965 条轨迹，规模和多场景覆盖显著优于多数已有 VLN 数据集。
- **动作空间设计贴近室内飞行**：4 DoF + 双尺度动作，兼顾表达能力和精细避障需求。
- **数据构建流程完整**：手动遥操作采集 + 轨迹反向/重组增广 + 关键帧选择 + GPT-4o 多粒度自动标注。
- **VLN 与 VLA 互补**：同时支持长时程语言目标导航和短时程低层动作规划，便于研究层次化具身智能。
- **方法设计合理**：LLM 任务分解与 π0-based VLA 执行结合，并利用前一段末状态图像保持时序连续性。
- **基线较全面**：覆盖传统 VLN、VLA、VLM 和空中导航模型，提供了可参考的性能上限与差距分析。

## 8. 不足与局限
- **模拟到现实差距**：全部数据来自 Habitat 模拟器，未在真实无人机上验证；真实动力学、传感器噪声、风扰、光照和安全性问题未覆盖。
- **动作空间简化**：4 DoF 缺少 roll/pitch 等姿态控制，可能不足以代表真实无人机的高机动飞行和复杂避障。
- **数据偏差风险**：
  - 轨迹由人工遥操作采集，可能带有操作者偏好和场景覆盖偏差；
  - 指令由 GPT-4o 自动生成，可能存在模板化表达、视觉描述幻觉或语言多样性不足；
  - 自动标注质量缺乏系统人工校验说明。
- **实验覆盖有限**：
  - 缺少真实世界实验和 sim-to-real 迁移评估；
  - 缺少对任务分解、关键帧、动作尺度、指令粒度等关键组件的完整消融；
  - 未报告训练算力、超参数、运行方差和统计

显著性检验等，导致复现与结论稳健性受限。
- **指标与任务设定仍偏单一**：VLN 以终点距离小于 2 m 判定成功，对室内空中导航而言可能偏宽松，难以区分“接近目标”与“安全、稳定地抵达目标”；VLA 虽采用更严格的 0.5 m 与偏航阈值，但主要衡量终点与轨迹对齐，对碰撞、飞行平稳性、能耗和安全裕度缺少显式约束。
- **动态与交互因素缺失**：基准主要在静态室内场景中采集与评估，未系统考虑移动障碍、门体变化、人员活动、动态光照等真实室内因素；智能体与环境的交互也主要体现为运动学层面的状态转移，尚未覆盖真实飞行动力学与感知噪声。
- **真实部署约束未建模**：室内无人机实际部署还涉及电池续航、桨叶安全距离、下洗气流、定位漂移、急停策略和失败恢复等工程约束，论文的任务形式化未将这些因素纳入评价体系。
- **对闭源模型依赖较强**：指令生成与长时程任务分解均依赖 GPT-4o，带来 API 成本、版本漂移和可复现性问题；若后续研究使用不同 LLM 或本地模型，基准指令分布与智能体性能可能发生偏移。
- **失败模式分析不够细粒度**：论文报告了 SR、NE、OSR、NDTW 等聚合指标，并指出 NaVid 的停止动作问题，但对碰撞、偏航错误、垂直高度错误、子任务分解错误、VLA 执行漂移等错误类型的系统分类与定量归因仍不充分，限制了对方法瓶颈的深入理解。
- **数据划分与泄漏控制说明不足**：虽区分 Seen/Unseen，但未充分说明场景级、轨迹级和指令级划分细节，也未讨论 GPT-4o 生成指令是否可能引入与测试场景相关的隐式偏差，影响泛化结论的可信度。

## 9. 总体评价与启示
- **论文定位**：IndoorUAV 的核心贡献更偏向“新基准 + 层次化基线”，而非提出一个已能在真实室内环境中稳定运行的完整无人机导航系统。其价值在于把“连续 3D 室内空中 VLN”这一此前缺乏系统基准的问题明确化、规模化，并提供了可比较的任务设定与初步方法框架。
- **主要价值**：
  - 将室内无人机 VLN 从地面 2D 导航和室外开放空域导航中区分出来，强调垂直机动、精细避障和连续 3D 空间理解；
  - 通过 1,075 个场景、50,965 条轨迹以及 VLN/VLA 双子集，为后续研究提供了较大规模、多场景、双粒度的实验土壤；
  - 以“LLM 任务分解 + VLA 低层执行”的 IndoorUAV-Agent 展示了层次化具身智能在长时程室内空中导航中的潜力，同时也用较低的成功率揭示了问题难度。
- **关键启示**：
  - 短时程低层控制已有一定可行性，但长时程室内空中导航仍是开放难题，单纯依赖语言模型分解或端到端 VLA 都难以独立解决；
  - 后续方法可能需要引入更强的 3D 语义地图、空间记忆、主动探索、碰撞感知与安全约束，并将低层控制与高层规划更紧密地联合优化；
  - 基准建设应进一步补充真实无人机实验、sim-to-real 迁移、动态环境、错误分类和统计显著性分析，才能更全面地衡量方法的实用价值。
- **适用读者**：适合关注具身智能、视觉语言导航、无人机自主导航、VLA 模型和室内 3D 场景理解的读者作为问题定义与基准参考；若关注真实部署或高性能导航系统，则需结合其模拟器局限、动作空间简化和实验披露不足谨慎解读结论。

（完）
