---
title: Adapting Reinforcement Learning for Path Planning in Constrained Parking Scenarios
title_zh: 面向受限泊车场景的强化学习路径规划适配
authors: "Feng Tao, Luca Paparusso, gu chenyi, Robin M. Koehler, Chenxu WU, Xinyu Huang, Christian Juette, David Paz, Liu Ren"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=T98uLLyWiM"
tags: ["query:uav-vision"]
score: 4.0
evidence: 深度强化学习路径规划，但面向地面泊车而非空中视觉导航
tldr: 针对受限停车场景中传统规划器依赖理想感知、在线搜索计算代价高而难以实时部署的问题，本文提出一种深度强化学习路径规划框架，面向需要大量倒车与调整的狭窄空间进行实时规划。该方法不依赖理想结构化感知，可直接从环境信息中学习规划策略。实验表明其在复杂停车场景中实现了实时且可行的路径规划，为感知受限下的自主运动规划提供借鉴。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 传统规划器依赖理想感知且在线搜索计算代价高，难以在受限场景实时部署。
method: 提出深度强化学习框架，直接面向狭窄停车场景学习实时路径规划策略。
result: 在需要多次倒车调整的复杂停车场景中实现了实时可行的路径规划。
conclusion: 表明强化学习可在不依赖理想感知的条件下支撑受限空间运动规划。
---

## Abstract
Real-time path planning in constrained environments remains a fundamental challenge for autonomous systems. Traditional classical planners, while effective under perfect perception assumptions, are often sensitive to real-world perception constraints and rely on online search procedures that incur high computational costs. In complex surroundings, this renders real-time deployment prohibitive. To overcome these limitations, we introduce a Deep Reinforcement Learning (DRL) framework for real-time path planning in parking scenarios. In particular, we focus on challenging scenes with tight spaces that require a high number of reversal maneuvers and adjustments. Unlike classical planners, our solution does not require ideal and structured perception, and in principle, could avoid the need for additional modules such as localization and tracking, potentially resulting in a simpler and more practical implementation. Also, at test time, the policy generates actions through a single forward pass at each step, which is lightweight enough for real-time deployment. The task is formulated as a sequential decision-making problem grounded in a bicycle model dynamics, enabling the agent to directly learn navigation policies that respect vehicle kinematics and environmental constraints in the closed-loop setting. A new benchmark is developed to support both training and evaluation, capturing diverse and challenging scenarios. Our approach achieves state-of-the-art success rates and efficiency, surpassing classical planner baselines by +96\% in success rate and +52\% in efficiency. Furthermore, we release our benchmark as an open-source resource for the community to foster future research in autonomous systems.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
深度强化学习路径规划，但面向地面泊车而非空中视觉导航。

### 2. 核心内容
针对受限停车场景中传统规划器依赖理想感知、在线搜索计算代价高而难以实时部署的问题，本文提出一种深度强化学习路径规划框架，面向需要大量倒车与调整的狭窄空间进行实时规划。该方法不依赖理想结构化感知，可直接从环境信息中学习规划策略。实验表明其在复杂停车场景中实现了实时且可行的路径规划，为感知受限下的自主运动规划提供借鉴。

### 3. 对应检索需求
Deep reinforcement learning and learning based motion planning approaches for visual drone navigation。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=T98uLLyWiM](https://openreview.net/forum?id=T98uLLyWiM)
