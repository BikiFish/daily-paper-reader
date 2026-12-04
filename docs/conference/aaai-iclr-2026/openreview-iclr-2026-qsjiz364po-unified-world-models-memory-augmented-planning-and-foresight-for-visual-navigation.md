---
title: "Unified World Models: Memory-Augmented Planning and Foresight for Visual Navigation"
title_zh: 统一世界模型：面向视觉导航的记忆增强规划与预见
authors: "Yifei Dong, Fengyi Wu, Guangyu Chen, Zhi-Qi Cheng, Qiyu Hu, Yuxuan Zhou, Jingdong Sun, Jun-Yan He, Qi Dai, Alexander G Hauptmann"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=qSJIz364pO"
tags: ["query:uav-vision"]
score: 6.0
evidence: 融合视觉预见与规划的视觉导航统一世界模型
tldr: 针对现有视觉导航方法将规划与视觉世界模型分离、导致状态与动作错位、在新颖或动态场景中适应性差的问题，本文提出统一的记忆增强世界模型UniWM，在单一多模态自回归主干中融合自我中心视觉预见与规划，使动作决策以想象结果为根据。分层记忆机制进一步增强长程导航能力，实验表明其在复杂场景中更鲁棒、更具泛化性。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 模块化架构将规划与视觉世界建模分离，导致状态与动作错位、适应性不足。
method: 在单一多模态自回归主干中融合视觉预见与规划，并引入分层记忆机制。
result: 实验表明以想象结果为根据的动作决策提升了导航鲁棒性与泛化能力。
conclusion: 为视觉导航提供统一世界建模与规划一体化的新框架。
---

## Abstract
Enabling embodied agents to effectively imagine future states is critical for robust and generalizable visual navigation. Current state-of-the-art approaches, however, adopt modular architectures that separate navigation planning from visual world modeling, leading to state–action misalignment and limited adaptability in novel or dynamic scenarios. To overcome this fundamental limitation, we propose UniWM, a unified, memory-augmented world model integrating egocentric visual foresight and planning within a single multimodal autoregressive backbone. Unlike modular frameworks, UniWM explicitly grounds action decisions in visually imagined outcomes, ensuring tight alignment between prediction and control. A hierarchical memory mechanism further integrates detailed short-term perceptual cues with longer-term trajectory context, enabling stable, coherent reasoning over extended horizons. Extensive experiments across four challenging benchmarks (Go Stanford, ReCon, SCAND, HuRoN) demonstrate that UniWM substantially improves navigation success rates by up to 30%, significantly reduces trajectory errors compared to strong baselines, and exhibits impressive zero-shot generalization on the unseen TartanDrive dataset. These results highlight UniWM as a principled step toward unified, imagination-driven embodied navigation.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
融合视觉预见与规划的视觉导航统一世界模型。

### 2. 核心内容
针对现有视觉导航方法将规划与视觉世界模型分离、导致状态与动作错位、在新颖或动态场景中适应性差的问题，本文提出统一的记忆增强世界模型UniWM，在单一多模态自回归主干中融合自我中心视觉预见与规划，使动作决策以想象结果为根据。分层记忆机制进一步增强长程导航能力，实验表明其在复杂场景中更鲁棒、更具泛化性。

### 3. 对应检索需求
end-to-end policy learning for visual UAV navigation。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=qSJIz364pO](https://openreview.net/forum?id=qSJIz364pO)
