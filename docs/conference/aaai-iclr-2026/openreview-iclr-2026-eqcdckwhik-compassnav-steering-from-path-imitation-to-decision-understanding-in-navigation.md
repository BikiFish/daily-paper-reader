---
title: "CompassNav: Steering From Path Imitation to Decision Understanding In Navigation"
title_zh: CompassNav：从路径模仿转向决策理解的导航范式
authors: "LinFeng Li, Jian Zhao, Yuan Xie, Xin Tan, Xuelong Li"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=eqcDckWHik"
tags: ["query:uav-vision"]
score: 4.0
evidence: 以强化微调将导航训练从路径模仿转向决策理解
tldr: 主流导航智能体训练依赖模仿专家轨迹，将导航简化为单一正确路径的序列复制，限制了探索与泛化能力。本文提出从路径模仿转向决策理解的新范式，构建包含2.2万条轨迹的Compass-Data-22k数据集，其强化微调子集提供全景式决策视图。方法训练出真正理解如何导航的智能体。该工作属于导航策略学习，但面向视觉语言模型智能体而非空中机器人。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 模仿专家轨迹的训练范式将导航简化为路径复制，限制了智能体的探索与泛化。
method: 提出决策理解新范式，构建2.2万轨迹数据集并以强化微调训练导航智能体。
result: 智能体从单纯跟随路径转向理解导航决策，提升探索与泛化能力。
conclusion: 为导航策略学习提供新训练范式，但主要面向视觉语言模型而非无人机。
---

## Abstract
The dominant paradigm for training Large Vision-Language Models (LVLMs) in navigation relies on imitating expert trajectories. This approach reduces the complex navigation task to a sequence-to-sequence replication of a single correct path, fundamentally limiting the agent's ability to explore and generalize. In this work, we argue for and introduce a new paradigm: a shift from Path Imitation to Decision Understanding. The goal of this paradigm is to build agents that do not just follow, but truly understand how to navigate. We materialize this through two core contributions: first, we introduce Compass-Data-22k, a novel 22k-trajectory dataset.Its Reinforcement Fine-Tuning (RFT) subset provides a panoramic view of the decision landscape by annotating all feasible actions with A* geodesic distances. Second, we design a novel gap-aware hybrid reward function that dynamically adapts its feedback to decision certainty, shifting between decisive signals for optimal actions and nuanced scores to encourage exploration. Integrated into an SFT-then-RFT recipe, our CompassNav agent is trained not to memorize static routes, but to develop an internal ``compass'' that constantly intuits the direction to the goal by evaluating the relative quality of all possible moves. This approach enables our 7B agent to set a new state-of-the-art on Goal navigation benchmarks, outperforming even larger proprietary models, and achieve robust real-world goal navigation on a physical robot.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
以强化微调将导航训练从路径模仿转向决策理解。

### 2. 核心内容
主流导航智能体训练依赖模仿专家轨迹，将导航简化为单一正确路径的序列复制，限制了探索与泛化能力。本文提出从路径模仿转向决策理解的新范式，构建包含2.2万条轨迹的Compass-Data-22k数据集，其强化微调子集提供全景式决策视图。方法训练出真正理解如何导航的智能体。该工作属于导航策略学习，但面向视觉语言模型智能体而非空中机器人。

### 3. 对应检索需求
end-to-end policy learning for visual UAV navigation。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=eqcDckWHik](https://openreview.net/forum?id=eqcDckWHik)
