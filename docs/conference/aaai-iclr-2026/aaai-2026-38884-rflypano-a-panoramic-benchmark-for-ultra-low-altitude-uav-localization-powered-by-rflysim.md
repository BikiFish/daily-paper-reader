---
title: "RflyPano: A Panoramic Benchmark for Ultra-low Altitude UAV Localization Powered by RflySim"
title_zh: RflyPano：基于RflySim的超低空无人机全景定位基准
authors: "Dun Dai, Ze Lu, Xunhua Dai, Quan Quan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/38884/42846"
tags: ["query:uav-vision"]
score: 5.0
evidence: 超低空无人机全景视觉定位基准
tldr: 针对超低空无人机在GNSS不可靠时依赖视觉定位、而现有基准多采用有限视场针孔相机且未覆盖近地遮挡与重复纹理的问题，论文提出RflyPano全景定位基准。该数据集基于四鱼眼相机和RflySim高保真平台构建，覆盖昼夜循环、极端天气等多样条件。它为超低空无人机视觉定位提供了更贴近真实场景的评测平台，有助于推动低空视觉导航感知研究。
source: AAAI-2026-Accepted
selection_source: conference_retrieval
motivation: 超低空GNSS不可靠，现有视觉定位基准未针对超低空和有限视场设计。
method: 构建首个超低空全景无人机定位数据集，基于四鱼眼相机和RflySim平台。
result: 覆盖昼夜与极端天气，支持遮挡和重复纹理下的视觉定位评测。
conclusion: 促进超低空无人机视觉定位与感知研究。
---

## Abstract
Ultra-low altitude UAVs (below 120 meters) are gaining importance in the booming low-altitude economy, where GNSS signals are often unreliable or unavailable. Vision-based localization emerges as a promising alternative; however, existing benchmarks are not designed for ultra-low flight and typically adopt pinhole cameras with limited field of view, making them less effective in handling occlusions and repetitive textures near the ground. To address these limitations, we introduce the first panoramic UAV localization dataset tailored for ultra-low altitude scenarios. Built on a four-fisheye-camera system in the high-fidelity RflySim platform, our dataset captures diverse conditions — including day/night cycles, extreme weather, and dynamic obstacles — and contains over hundreds of thousands of frames. It is further enhanced with real-world UAV panoramic data to narrow the sim-to-real gap and will be continuously updated for broader applicability. Comprehensive experiments confirm the effectiveness and transferability of our dataset, establishing it as a robust benchmark for future research in vision-based UAV localization.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：低空经济快速发展，120 m 以下超低空无人机在监测、巡检、城市与乡村作业中具有重要价值。该高度可避开商业航空冲突和多数受管制空域，但 GNSS 在高层建筑、干扰环境或弱信号区域常不可靠。
- **核心问题**：视觉定位是 GNSS 拒止条件下的重要替代方案，但现有 UAV 定位基准存在两个关键不足：
  - 多采用**针孔相机**，视场角有限；
  - 未针对**超低空飞行**设计，近地遮挡、重复纹理、动态障碍和光照变化更显著，导致定位不可靠。
- **整体含义**：论文提出 **RflyPano**，宣称是首个面向超低空场景的全景 UAV 定位数据集/基准，试图用 360° 全景感知缓解有限视场下的遮挡与重复纹理问题，并通过仿真到真实数据验证推动视觉 UAV 定位研究。

## 2. 方法论

### 2.1 核心思想

- 使用**四鱼眼相机**构建全景视图：每台鱼眼相机视场角 200°，分辨率 640×640，四相机间隔 90°，安装于 UAV 机体平面。
- 将四路鱼眼图像拼接为 **1280×640** 的等距柱状全景图，同时保留四路鱼眼图像和 6-DoF 位姿标签。
- 基于 **RflySim + Unreal Engine 5** 构建高保真虚拟环境，支持昼夜、季节、极端天气、动态障碍和动态光照等条件。
- 通过真实世界四鱼眼 UAV 数据评估 sim-to-real 差距。

### 2.2 数据采集与系统流程

- **虚拟环境模块**：UE5 构建城市与野外场景，支持动态云、草地、树木、水面和动态光照。
- **飞控与记录模块**：RflySim 支持 SIL/HIL 仿真，记录 UAV 轨迹、控制输入、IMU 数据和高精度位姿。
- **相机模块**：采集四路鱼眼图像并拼接为全景图。
- **交互接口**：封装 RflySim 控制与记录 API，支持游戏手柄操控和自动数据记录，便于自定义场景与轨迹。
- **动态障碍**：支持最多 8 个同时运动障碍物，可按随机或预定义轨迹运动，模拟遮挡和真实飞行挑战。

### 2.3 坐标系与定位问题

- 使用 **NED 坐标系**描述全局位姿，使用 **UAV 机体坐标系**描述相机/机体姿态。
- 6-DoF 位姿表示为  
  \[
  T=[x^\top\ q^\top]^\top\in\mathbb{R}^7
  \]
  其中 \(x\in\mathbb{R}^3\) 为位置，\(q\in\mathbb{R}^4\) 为单位四元数旋转。
- 标签包括时间戳、位置、速度、姿态角、角速度等，模拟 IMU 信息。

### 2.4 鱼眼模型与全景拼接

- 采用 n 阶多项式鱼眼模型，将入射角 \(\theta\) 映射到图像半径：
  \[
  r(\theta)=\sum_{i=0}^{n}k_i\theta^{2i+1}
  \]
- 对全景图每个像素 \((x,y)\)，计算经纬度：
  \[
  \lambda=2\pi\frac{x}{W}-\pi,\qquad
  \phi=\frac{\pi}{2}-\pi\frac{y}{H}
  \]
- 转换为单位方向向量：
  \[
  d_{\text{scene}}=
  [\cos\phi\sin\lambda,\ \sin\phi,\ \cos\phi\cos\lambda]^\top
  \]
- 将该方向旋转到各相机局部坐标系，投影到鱼眼图像，并通过双线性插值采样，对所有有效相机贡献取平均，形成最终全景图。

### 2.5 相机配置选择

- 论文比较了双鱼眼侧置、双鱼眼上下置、多针孔和四鱼眼配置。
- 四鱼眼配置在**水平/垂直覆盖、畸变程度、特征完整性、硬件复杂度**之间取得折中：近全向覆盖、中等畸变、较少拼接缝，适合 UAV 平台。

## 3. 实验设计

### 3.1 数据集与场景

- 数据集包含：
  - **117 条轨迹**；
  - **约 50 km** 飞行距离；
  - **13 个场景**；
  - **超过 140,000 张全景图像**。
- 场景覆盖：
  - 城市与野外环境；
  - 白天、夜间、黄昏低照度；
  - 夏季与雪冬；
  - 动态云、草地、树木、水面和动态光照；
  - 动态障碍物；
  - 爬升/下降飞行。
- 真实世界验证数据：
  - 使用定制四鱼眼 UAV 采集；
  - 目前仅覆盖白天和夜间；
  - 6-DoF 真值来自 PX4 融合 IMU、GNSS、气压计和磁力计。

### 3.2 Benchmark 任务

论文设置两类定位任务：

1. **图像检索定位**
   - 使用全景图特征做最近邻检索；
   - 以检索到的图像 3-D 坐标与真值坐标的 2-范数误差判断是否正确；
   - 阈值 \(\tau=1.0\) m；
   - 指标：Recall@1、Recall@5、Precision@5。

2. **回归式绝对位姿估计**
   - 使用 PoseNet 类模型直接回归 6-DoF 位姿；
   - 采用 Shavit 等人的 Transformer/backbone 结构变体；
   - 损失函数：
     \[
     L=\|x-\hat{x}\|_2+
     \beta\left\|q-\frac{\hat{q}}{\|\hat{q}\|}\right\|_2
     \]
   - 指标：旋转和平移的均值/中位误差，以及 R@10°、R@3 m。

### 3.3 对比方法与实验条件

- 图像检索对比方法：
  - NetVLAD；
  - OpenIBL；
  - DINO；
  - CosPlace；
  - SwinTransV2。
- 环境条件：
  - Daytime：场景 {001, 006, 008}；
  - Night：场景 {012, 013}；
  - Repetitive Structure：场景 005；
  - Low Illumination：场景 004；
  - Real-World Data。
- 垂直运动条件：
  - Sharp Climb；
  - Mild Climb；
  - Sharp Descent；
  - Mild Descent。
- 回归实验在 Day、Night、RS、LI 以及爬升/下降等设置下评估。

## 4. 资源与算力

- 论文正文**未明确说明**所使用的 GPU 型号、数量、训练时长、显存或总算力。
- 仅能确认：
  - 仿真依赖 RflySim 和 UE5；
  - 回归实验训练了 PoseNet 类模型，并给出训练/验证损失曲线；
  - 图像检索实验涉及 NetVLAD、OpenIBL、DINO、CosPlace、SwinTransV2 等模型。
- 因此，关于算力与训练成本的结论**无法从论文文本中核实**，这是复现实验时的一个信息缺口。

## 5. 实验数量与充分性

### 5.1 实验规模

- 图像检索：
  - 5 个代表性模型；
  - 5 类环境/数据设置：Daytime、Night、RS、LI、Real-World；
  - 另有 4 类爬升/下降设置：Sharp Climb、Mild Climb、Sharp Descent、Mild Descent；
  - 共约 **9 组设置 × 5 个模型**的检索评测。
- 回归定位：
  - 使用 PoseNet 类模型；
  - 在 Daytime、Night、RS、LI、Sharp Climb、Mild Climb、Sharp Descent、Mild Descent 等设置下评估；
  - 共约 **8 组设置**。
- 真实数据仅用于白天/夜间条件下的 sim-to-real 对比。

### 5.2 充分性与客观性评价

- **优点**：
  - 覆盖了昼夜、低照度、重复结构、爬升/下降和真实数据，评测维度较丰富；
  - 同时评估图像检索和回归两类主流定位范式；
  - 使用统一阈值和指标，便于横向比较。
- **不足**：
  - 缺少系统性消融实验，例如不同鱼眼数量、不同拼接方式、不同分辨率、动态障碍数量、天气/季节因素的单独影响；
  - 回归实验仅使用一种 PoseNet 类架构，模型多样性有限；
  - 未报告训练超参数、随机种子、重复实验方差等，公平性和可复现性信息不足；
  - 各环境条件使用固定场景子集，场景数量有限，可能影响结论的统计稳健性；
  - 真实数据规模有限，sim-to-real 结论仍是初步的。

## 6. 主要结论与发现

- **图像检索**：
  - 白天标准场景表现较好，NetVLAD、CosPlace、SwinTransV2 等 R@1 约 0.94；
  - 夜间、低照度和重复结构下性能显著下降，R@1 多降至约 0.55–0.63；
  - 真实白天数据结果与合成白天数据大体一致，显示一定 sim-to-real 泛化潜力。
- **垂直运动**：
  - 急剧爬升/下降造成运动模糊和噪声，检索性能明显下降；
  - Sharp Climb 下部分模型 R@1 约 0.46–0.59，明显低于平飞白天场景。
- **回归定位**：
  - 白天中位旋转误差约 3.501°，中位位置误差约 1.926 m；
  - 夜间中位旋转误差升至 8.106°，位置误差约 2.082 m；
  - Sharp Climb/Descent 下旋转误差显著增大，Sharp Descent 中位旋转误差达 11.951°。
- **总体结论**：
  - 通用模型可从该数据集中学习有效表示；
  - 但在夜间、重复纹理、低照度和剧烈垂直机动下仍存在明显挑战；
  - 合成数据对真实应用有潜力，但当前真实数据不足以全面评估 sim-to-real 差距。

## 7. 优点

- **首个超低空全景 UAV 定位基准**：针对针孔视场受限和近地遮挡/重复纹理问题，提出全景视角方案。
- **四鱼眼配置合理**：在覆盖范围、畸变、特征完整性和硬件复杂度之间取得平衡，优于双鱼眼或多针孔方案的某些折中。
- **仿真环境多样且高保真**：基于 UE5 和 RflySim，覆盖昼夜、季节、天气、动态光照和动态障碍，支持 SIL/HIL。
- **数据标注丰富**：每帧包含 6-DoF 位姿、四路鱼眼图、全景图、时间戳、线速度和角速度。
- **采集接口友好**：封装 API，支持游戏手柄控制和自动记录，降低自定义场景与轨迹的门槛。
- **包含真实数据验证**：使用定制四鱼眼 UAV 采集真实全景数据，初步评估 sim-to-real。
- **基准任务较完整**：同时覆盖图像检索和回归式定位，指标清晰，便于后续比较。

## 8. 不足与局限

- **真实数据有限**：受成本和政策限制，真实世界数据仅覆盖白天/夜间，场景和规模有限，难以充分支撑 sim-to-real 结论。
- **合成数据偏差风险**：尽管使用 UE5 高保真渲染，仿真光照、材质、动态障碍和传感器噪声与真实世界仍可能存在差距。
- **实验覆盖不足**：
  - 缺少鱼眼数量、拼接方法、分辨率、动态障碍、天气和季节等因素的消融；
  - 回归仅评估一种 PoseNet 类模型；
  - 未系统分析高度分层、不同飞行速度、不同轨迹密度的影响。
- **统计与公平性信息不足**：未报告训练算力、超参数、随机种子和多次运行方差，复现与公平比较受限。
- **场景子集固定**：不同环境条件对应特定场景编号，场景视觉差异可能与条件因素混杂，影响因果解释。
- **动态障碍规模有限**：最多 8 个同时运动障碍物，复杂城市动态场景覆盖仍有限。
- **数据规模表述不完全一致**：摘要称“数十万帧”，正文统计为“超过 140,000 张全景图像”，需以正式数据发布为准。
- **应用限制**：全景拼接、四鱼眼标定和较高图像分辨率会增加机载计算与传输负担，实际部署需考虑实时性。

（完）
