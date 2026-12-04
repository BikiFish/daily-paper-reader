---
title: "UrbanNav: Learning Language-Guided Embodied Urban Navigation from Web-Scale Human Trajectories"
title_zh: UrbanNav：从网络规模人类轨迹学习语言引导的具身城市导航
authors: "Yanghong Mei, Yirong Yang, Longteng Guo, Qunbo Wang, Ming-Ming Yu, Xingjian He, Wenjun Wu, Jing Liu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/38916/42878"
tags: ["query:uav-vision"]
score: 4.0
evidence: 语言引导的视觉具身导航，但面向地面城市机器人而非无人机
tldr: 现有视觉导航方法多局限于仿真或街道外环境，且依赖坐标、图像等精确目标格式，难以支撑真实城市中的自主导航。作者提出UrbanNav框架，利用网络规模的城市步行轨迹数据训练具身智能体遵循自由形式的语言指令。实验表明该框架能在多样城市环境中提升指令跟随与泛化能力。该工作为语言引导的真实场景视觉导航提供了可扩展的数据与训练范式。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 现有视觉导航局限于仿真环境且依赖精确目标格式，难以适应真实城市中模糊语言指令与动态街景。
method: 提出UrbanNav框架，利用网络规模的城市步行轨迹数据训练具身智能体遵循自由形式语言指令。
result: 在多样城市环境中实现了对自由语言指令的有效跟随并提升了跨场景泛化能力。
conclusion: 为语言引导的真实城市视觉导航提供了可扩展的数据驱动训练范式。
---

## Abstract
Navigating complex urban environments using natural language instructions poses significant challenges for embodied agents, including noisy language instructions, ambiguous spatial references, diverse landmarks, and dynamic street scenes. Current visual navigation methods are typically limited to simulated or off-street environments, and often rely on precise goal formats, such as specific coordinates or images. This limits their effectiveness for autonomous agents like last-mile delivery robots navigating unfamiliar cities. To address these limitations, we introduce UrbanNav, a scalable framework that trains embodied agents to follow free-form language instructions in diverse urban settings. Leveraging web-scale city walking videos, we develop an scalable annotation pipeline that aligns human navigation trajectories with language instructions grounded in real-world landmarks. UrbanNav encompasses over 1,500 hours of navigation data and 3 million instruction-trajectory-landmark triplets, capturing a wide range of urban scenarios. Our model learns robust navigation policies to tackle complex urban scenarios, demonstrating superior spatial reasoning, robustness to noisy instructions, and generalization to unseen urban settings. Experimental results show that UrbanNav significantly outperforms existing methods, highlighting the potential of large-scale web video data to enable language-guided, real-world urban navigation for embodied agents.

---

## 论文详细总结（自动生成）

# UrbanNav 论文中文结构化总结

## 1. 核心问题与研究动机

- **任务定位**：语言引导的**真实城市环境具身导航**（last-mile 末端配送、自动驾驶、辅助机器人）。智能体仅凭第一视角相机与一句自由形式的自然语言指令（如“去老桥边那家咖啡馆”“到公园对面的书店”），输出底层运动控制。
- **现实难点**：
  - 指令噪声大、空间指代模糊（依赖地标与上下文线索）；
  - 城市街景动态、地形多样、障碍不可预测、行人密集、需遵守隐含社会规范；
  - 真实世界语言–空间对齐困难。
- **现有方法局限**：
  - 视觉导航研究多集中在**仿真或室内**（Habitat、Matterport3D 等），存在仿真–现实差距；
  - 目标形式过于精确（GPS 坐标、目标图像、object goal），不支持自由语言；
  - 遥操作采集专家轨迹成本高、规模与多样性受限，难以泛化到陌生城市。
- **核心洞察**：网络规模的城市**步行视频**（YouTube 第一视角）天然具备与机器人相似的自我中心前向运动视角，可低成本、大规模地提供“人类如何按地标导航”的监督信号。
- **整体含义**：提出 UrbanNav——一个可扩展框架，用网络视频自动构造“指令–轨迹–地标”三元组，实现大规模模仿学习，把“网络视频”变成真实城市导航的可扩展数据源。

## 2. 方法论

### 2.1 问题形式化
- 策略 \(\pi(a_t \mid o_{(t-k):t}, g)\)：输入历史 \(k=8\) 帧观测与语言指令 \(g\)，输出下一动作（未来 8 步路径点）。
- 采用**多步路径点预测**（而非直接回归线速度/角速度），便于平滑、前瞻性导航。

### 2.2 可扩展数据流水线（三步，对应图 2）
1. **轨迹标注**
   - 从 YouTube 收集 **2,000+ 小时**第一视角城市步行视频（街市、社区、公园；含不同天气/光照/障碍密度）。
   - 均匀切分为 **2 分钟片段**；用视觉里程计 **DPVO** 以首帧为局部世界坐标原点标注每帧相机位姿。
   - 得到 **106,603 条轨迹、3,553 小时**带位姿数据。里程计长程漂移通过在短时窗（过去 8 步）内做局部一致监督来缓解。
2. **机器人兼容性过滤**（针对“并非所有视频都适合训练机器人”这一被忽视的问题）
   - **俯仰角过滤**：帧间 pitch 变化超过 **15°** 的轨迹剔除（抬头看楼、低头看地、走路甩头）；
   - **偏航/视向一致性过滤**：滑动窗口内运动方向与视线方向偏差超过 **60°** 的片段剔除（突然转头、侧看）；
   - **人群密度过滤**：YOLOv10 检测行人，单帧 >5 人且出现于 >3 帧则剔除（避免学习穿行人流的危险行为）。
   - 过滤后保留 **47,008 条轨迹、1,566 小时**高质量“机器人兼容”数据。
3. **语言指令标注**
   - 用 **Qwen2.5-VL-72B** 检测并定位候选地标，输出边界框 + 初步名称；地标须满足：靠近轨迹（可达）、视觉特征清晰可辨（大型建筑/雕塑或稳定的路牌、红绿灯）、排除动态实体（行人、车辆）。
   - 再以 Qwen2.5-VL-72B 生成简洁描述性指令；低置信/歧义标注经**人工复核**。
   - 最终约 **300 万**地标标注（每轨迹平均 **65 个**地标，描述平均 **17 词**）；另生成深度图（DepthAnything）。

### 2.3 策略架构（图 3）
- **文本编码**：CLIP（冻结）；**视觉编码**：DINOv2（冻结），编码当前帧与历史帧。
- **FiLM 调制**：用语言特征调制当前视觉嵌入，实现指令–观测对齐。
- **Transformer 编码器**：拼接语言 token、FiLM 调制后的当前视觉 token、历史视觉 token，建模时序动态与跨模态交互。
- **轻量动作头**：输出未来 \(k=8\) 步自我中心坐标路径点、朝向、到达状态，并预测未来帧特征。

### 2.4 训练目标
\[
L_{total}=\lambda_{reg}L_{reg}+\lambda_{ori}L_{ori}+\lambda_{arr}L_{arr}+\lambda_{hall}L_{hall}
\]
- \(L_{reg}\)：路径点 L2 回归（空间精度）；
- \(L_{ori}\)：未来时域上方向负余弦相似度（方向正确性）；
- \(L_{arr}\)：到达判定二分类交叉熵（何时停）；
- \(L_{hall}\)：预测未来视觉特征与真值特征的 L1 距离（辅助“特征幻觉”损失，促使模型内化场景动态）。

### 2.5 训练细节
- 每条样本随机选一条轨迹及其一个地标 + 对应指令；在目标时刻 \(t_g\) 前 **10–60 帧**随机取起点 \(t\)，学习不同初始距离/方向下的导航；另采样贴近 \(t_g\) 的时刻作为“已到达”正例。

## 3. 实验设计

- **数据 / 场景**：自建 UrbanNav 数据集（47K 过滤后轨迹、1.5K 小时、3M 地标三元组），划分为 **Test Seen**（训练中出现过的场景）与 **Test Unseen**（全新环境）；另有**真实机器人平台**在未见真实城市环境中的部署测试（白天/夜间）。
- **Benchmark**：自建离线 benchmark（无公开标准 benchmark）。
- **指标**：
  - 离线：**AOE / MAOE**（平均/最大平均朝向误差，度）、**ADE**（平均 L2 位置误差，米）、**MADE**（离散 Fréchet 距离）；
  - 真机：**导航成功率**（无碰撞抵达目标地标）。
- **对比方法**（均改造以接受文本指令）：
  - **NoMaD + CLIP**（扩散策略，原为图像目标）；
  - **ViNT + CLIP**（视觉导航基础模型）；
  - **LeLaN**（室内 in-the-wild 视频学习的语言条件策略，输出头改为路径点回归）；
  - **UrbanNav\***（仅用真实世界数据训练，作为“无网络预训练”的消融对照）。

## 4. 资源与算力

- **论文未提及任何算力信息**：没有给出 GPU 型号、数量、训练时长、批大小、参数量或推理硬件配置；仅在致谢中列出基金项目。
- 可间接推断的规模信息仅为数据量（2,000 h 原始视频、3,553 h 位姿标注、1,566 h 训练数据、3M 地标标注），但**数据标注与策略训练的计算开销无法从文中评估**，这对可复现性与成本评估是一处明显缺口。

## 5. 实验数量与充分性

**实验组数概览**：
- 离线 benchmark：1 组，覆盖 Seen / Unseen × 4 指标，4 个方法对比；
- 真机部署：1 组，Overall / Day / Night × 5 个方法；
- 鲁棒性：1 组，Normal / Noisy / Obstructed × 5 个方法；
- 架构消融：1 组，3 种配置（仅 Feature Hall.、仅 FiLM、两者）在 Unseen 上评测；
- 数据规模消融：1 组，300 / 600 / 900 / 1,200 / 1,500 小时共 5 个数据点；
- 定性结果：图 4，4 个场景（正常、夜间、遮挡、噪声指令）的轨迹可视化。

**充分性与公平性评估**：
- **优点**：离线（seen/unseen）+ 真机 + 鲁棒性 + 双消融 + 数据 scaling 的组合，构成了较完整的证据链；seen/unseen 划分能检验泛化；“仅真实数据”对照直接支撑了网络预训练的价值。
- **不足**：
  - 真机与鲁棒性实验的**样本量很小**（成功率呈 1/12、1/8 的粒度，如 83.3%、91.7%、87.5%、62.5%，推测每条件约 8–12 次试验），**未报告重复次数、方差或置信区间**，统计显著性存疑；
  - 所有实验均在**自建数据集/自建场景**上完成，缺少与公开语言导航 benchmark 的可比结果；
  - 基线为“改造版”（NoMaD/ViNT 加 CLIP 融合、LeLaN 换输出头），改造是否最优、是否对基线不利，文中未做敏感性分析；
  - 未与基于 VLM/LLM 的零样本导航方法（NavGPT、Open-Nav 等）在真实场景对比，尽管相关工作部分提到了它们；
  - 未报告推理延迟、实时性、控制频率等部署关键指标；
  - 指令质量（VLM 生成指令的多样性、歧义率、人工复核比例）缺乏定量评估。

## 6. 主要结论与发现

- **离线性能最优**：Unseen 上 AOE 9.22 / MAOE 14.99 / ADE 0.88 / MADE 1.67，优于 LeLaN（10.36 / 16.49 / 0.98 / 1.84）、ViNT+CLIP、NoMaD+CLIP；Seen 上同样领先（8.88 / 14.62 / 0.83 / 1.57），说明从网络人类轨迹中学到的策略可泛化到新环境。
- **真机成功率大幅领先**：UrbanNav 总体 **83.3%**（白天 91.7%、夜间 75.0%），显著高于 LeLaN 62.5%、ViNT+CLIP 45.8%、NoMaD+CLIP 29.2%；夜间性能下降但仍保持较高水平，体现对视觉噪声的鲁棒性。
- **网络规模预训练至关重要**：仅用真实数据训练的 UrbanNav\* 总体成功率仅 **33.4%**，远低于完整模型，证明网络视频预训练提供了强泛化基础。
- **鲁棒性分层结论**：Normal 100%、Noisy 87.5%、Obstructed 62.5%；对噪声/歧义指令的鲁棒性来自多样化网络数据；遮挡场景性能下降是**预期内的**，因为策略面向局部导航而非长程探索。
- **消融结论**：
  - **FiLM 是最关键组件**（去掉后 AOE 从 9.22 升至 11.35 一档；仅 FiLM 时 9.56），语言调制视觉特征能引导注意力到目标相关语义线索；
  - **特征幻觉损失在高质量数据上带来正收益**（与部分先前工作中该损失损害零样本性能的结论相反），作者归因于“机器人兼容”数据过滤消除了视角/行为偏差。
- **数据规模结论**：300→1,500 小时，所有误差指标持续下降，约 **1,200 小时**后趋于饱和，验证了框架的可扩展性与数据效率边界。

## 7. 优点

- **数据范式创新**：把网络第一视角步行视频转化为可规模化的导航监督，绕开遥操作/仿真两大瓶颈；“指令–轨迹–地标”三元组设计使语言接地于真实地标。
- **“机器人兼容性过滤”是真正的贡献点**：显式识别并量化了视角–运动不一致（pitch 15°、yaw 60°）与人群密度两类数据缺陷，填补了同类工作（如 CityWalker）忽视的空白，并解释了为何辅助损失在本工作中反而有益。
- **流水线全自动 + 局部人工复核**：DPVO 位姿、YOLOv10 行人检测、Qwen2.5-VL 地标与指令生成、DepthAnything 深度，模块化、可复用、成本可控。
- **架构设计合理且轻量**：冻结 CLIP/DINOv2 + FiLM + Transformer + 多步路径点预测，训练信号丰富（空间、方向、到达、未来特征四类监督互补），并专门设计“已到达”正例以学习停止行为。
- **评测维度较立体**：离线（seen/unseen）+ 真机（昼/夜）+ 三类难度场景 + 架构消融 + 数据 scaling 曲线 + 定性轨迹可视化，且“仅真实数据”对照有力地隔离了预训练贡献。
- **落地导向明确**：给出成功率而非仅离线误差，并开源代码，工程价值较强。

## 8. 不足与局限

- **算力与训练细节完全缺失**：无 GPU 型号/数量/时长/模型规模，影响可复现性与成本判断。
- **实验统计效力弱**：真机与鲁棒性实验每组试验次数少（推测 8–12 次），无重复实验、方差、置信区间与显著性检验；成功率差异（如 83.3% vs 62.5%）可能受随机性影响。
- **benchmark 自建、可比性受限**：无公开 benchmark 或第三方复现，离线指标（AOE/ADE）与任务成功率的关联性未被论证。
- **任务范围有限**：策略是**局部反应式导航**，不做长程探索；遮挡/目标不可见场景成功率仅 62.5%，作者亦承认这是设计边界；不支持多轮交互、重规划或主动问询。
- **数据偏差风险**：
  - 数据全部来自 YouTube，存在**地理/文化/城市形态偏差**（街景风格、语言为英文指令），对非欧美城市、非英语指令的泛化未验证；
  - 人类步行轨迹可能隐含**违规行为**（乱穿马路、闯红灯等），过滤仅针对人群密度与视角，**未过滤交通规则违反**，用于真实机器人存在安全与合规隐患；
  - 地标标注依赖 VLM，存在幻觉与漏检；仅对地标做了人工复核，**指令文本本身的质量未做系统评估**。
- **仿真–现实与具身差异**：人类步态、身高、相机高度与机器人平台不同；DPVO 长程漂移、动态物体（车辆）处理、深度图精度等误差会传导至监督信号。
- **实时性与系统层面缺失**：未报告推理频率、算力需求、失败模式分类（碰撞/迷路/误停）等部署关键信息；真机平台型号与传感器配置未说明。
- **伦理与隐私**：使用网络视频涉及行人肖像与隐私问题，文中未讨论数据合规、脱敏或伦理审查。

（完）
