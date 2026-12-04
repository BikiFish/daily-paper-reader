---
title: "ReDiG: Reinforced Diffusion on Graphs for Decentralized Coordinated Multi-Robot Navigation with Smooth Formation Adaptation"
title_zh: ReDiG：面向平滑编队自适应的去中心化多机器人协调导航强化扩散方法
authors: "Zihao Deng, Peng Gao, Qianhuang Li, Maggie Wigness, John G. Rogers III, Donghyun Kim, Hao Zhang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=WatS7243Zl"
tags: ["query:uav-vision"]
score: 4.0
evidence: 面向多机器人协调导航的强化学习与平滑编队自适应
tldr: 多机器人编队导航在狭窄走廊等场景需灵活调整队形，而强化学习逐步决策常导致运动抖动。作者提出ReDiG，将强化学习与图上扩散模型结合，生成平滑轨迹并实现去中心化的协调导航与队形自适应。实验表明该方法在复杂非结构化环境中能保持平滑编队适应与协调通行，为多机器人协同导航提供了兼顾平滑性与协调性的新框架。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 多机器人编队导航需适应狭窄场景，而强化学习逐步决策易产生抖动运动。
method: 提出ReDiG，将强化学习与图上扩散模型结合生成平滑轨迹并实现去中心化协调导航。
result: 在复杂非结构化环境中实现平滑的编队自适应与协调导航。
conclusion: 为多机器人协调导航提供了兼顾平滑轨迹与队形适应的强化扩散框架。
---

## Abstract
Coordinated navigation is a fundamental capability for multi-robot teams to traverse complex unstructured environments.
During navigation, robots are often required to maintain mission-specific formations, such as wedge formations for enhanced visibility and area coverage.
However, rigid formations can hinder navigation in challenging scenarios like narrow corridors, which demand formation adaptation.
Reinforcement learning (RL) is commonly used for coordinated multi-robot navigation due to its ability to learn through interaction with the environment.
However, its step-wise decision-making process often results in jerky motion.
In contrast, diffusion models generate smoother trajectories through probabilistic denoising, but rely heavily on high-quality demonstrations.
Collecting such demonstrations is challenging in multi-robot systems due to the coordination and synchronization required among individual robots.
To address these issues, we introduce a novel method named Reinforced Diffusion on Graphs (ReDiG) to enable
decentralized coordinated multi-robot navigation with smooth formation adaptation. 
Under a unified learning paradigm, ReDiG integrates:
(1) graph learning for decentralized coordination to enable formation adaptation,
(2) diffusion models for generating smooth individual robot trajectories, and
(3) online RL to refine noisy demonstrations by leveraging feedback from environment interaction, which enables robot synchronization and guides effective diffusion training.
We evaluate ReDiG through extensive experiments in both indoor and outdoor environments using physical robot teams and robotics simulations.
Experimental results show that ReDiG enables smooth formation adaptation and achieves state-of-the-art performance in coordinated multi-robot navigation within complex environments.
More details are available on the project website: https://anonymous23885.github.io/ReDiG

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向多机器人协调导航的强化学习与平滑编队自适应。

### 2. 核心内容
多机器人编队导航在狭窄走廊等场景需灵活调整队形，而强化学习逐步决策常导致运动抖动。作者提出ReDiG，将强化学习与图上扩散模型结合，生成平滑轨迹并实现去中心化的协调导航与队形自适应。实验表明该方法在复杂非结构化环境中能保持平滑编队适应与协调通行，为多机器人协同导航提供了兼顾平滑性与协调性的新框架。

### 3. 对应检索需求
reinforcement learning methods for autonomous UAV navigation。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=WatS7243Zl](https://openreview.net/forum?id=WatS7243Zl)
