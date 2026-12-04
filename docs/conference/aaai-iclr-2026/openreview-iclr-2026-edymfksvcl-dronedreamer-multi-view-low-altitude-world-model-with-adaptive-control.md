---
title: "DroneDreamer: Multi-View Low-Altitude World Model with Adaptive Control"
title_zh: DroneDreamer：带自适应控制的多视角低空世界模型
authors: "Yiding Ma, Chen Gao, Yu Shang, Wei Wu, Yong Li"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=eDyMFksVCl"
tags: ["query:uav-vision"]
score: 8.0
evidence: 面向低空无人机场景的多视角世界模型与自适应控制
tldr: 现有世界模型主要面向自动驾驶与地面机器人，难以适配低空无人机场景中条件获取困难、采样不稳定与数据稀缺的问题。作者提出低空世界模型新问题并设计DroneDreamer，引入自适应视角控制与多视角建模。实验表明该模型在低空场景下生成与控制效果优于现有方法。该工作为无人机视觉感知与自主控制提供了新的建模范式。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 现有世界模型难以适用于低空无人机场景，面临条件获取困难、采样不稳定与数据稀缺问题。
method: 提出低空世界模型新问题并设计DroneDreamer，采用多视角建模与自适应视角控制。
result: 在低空场景下实现了更稳定的生成与更有效的自适应控制。
conclusion: 为无人机低空视觉建模与自主控制开辟了世界模型方向的新路径。
---

## Abstract
Recent advancements in world models have made significant strides in the fields of autonomous driving and robotic motion, showing great potential as the foundation for general artificial intelligence. Although DiT with 3D VAE has made significant progress in this field, existing models have yet to be effectively applied to low-altitude scenarios, still facing challenges such as difficulty in acquiring conditions, unstable sampling, and data scarcity, which render current methods ineffective. In this paper, we introduce a new research problem: Low-Altitude World Models(LAWM), focusing on the applicability of world models in low-altitude scenarios. To address these issues, we propose DroneDreamer, a novel LAWM that incorporates an adaptive viewpoint control mechanism and an image style domain adaptation technique, enabling multi-view conditional generation with limited conditions. Additionally, we construct a drone flight dataset collected from a simulated modeling environment and a data processing pipeline, along with a progressive training strategy to ensure the accuracy of control capabilities and style adaptation, as well as generalizability. Consequently, our model achieves a 58\% improvement in image generation capabilities on the drone flight dataset compared to specialized models, and a 63\% improvement in multi-view consistency compared to combined baseline models. We believe DroneDreamer can provide a foundational world model for the low-altitude UAV domain, benefiting low-altitude navigation tasks, data generation, flight prediction, and inspiring valuable applications.Our code is available at \href{https://anonymous.4open.science/r/DroneDreamer-B629}{https://anonymous.4open.science/r/DroneDreamer-B629}

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向低空无人机场景的多视角世界模型与自适应控制。

### 2. 核心内容
现有世界模型主要面向自动驾驶与地面机器人，难以适配低空无人机场景中条件获取困难、采样不稳定与数据稀缺的问题。作者提出低空世界模型新问题并设计DroneDreamer，引入自适应视角控制与多视角建模。实验表明该模型在低空场景下生成与控制效果优于现有方法。该工作为无人机视觉感知与自主控制提供了新的建模范式。

### 3. 对应检索需求
autonomous drone navigation with visual sensing and planning。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=eDyMFksVCl](https://openreview.net/forum?id=eDyMFksVCl)
