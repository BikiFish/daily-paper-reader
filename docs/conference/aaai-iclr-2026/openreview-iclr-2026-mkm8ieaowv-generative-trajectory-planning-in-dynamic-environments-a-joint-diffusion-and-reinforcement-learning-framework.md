---
title: "Generative Trajectory Planning in Dynamic Environments: A Joint Diffusion and Reinforcement Learning Framework"
title_zh: 动态环境中的生成式轨迹规划：扩散与强化学习联合框架
authors: "Minjoo Kim, Soohyun Park"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=MKM8iEaowV"
tags: ["query:uav-vision"]
score: 5.0
evidence: 结合扩散与强化学习的轨迹规划并实现局部避障
tldr: 动态环境中的实时轨迹优化需同时保证安全性与能效，而静态与动态障碍共存带来挑战。作者提出结合扩散轨迹生成与深度强化学习的通用框架，将完整轨迹分解为连续子路径，使扩散模型学习局部避障与平滑性并保持全局一致。该框架在含动静障碍的环境中生成安全高效的轨迹，为学习型运动规划提供了可迁移的方法思路。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 动态环境中实时轨迹优化需兼顾安全与能效，静态与动态障碍共存增加规划难度。
method: 提出扩散生成与深度强化学习联合框架，将轨迹分解为子路径学习局部避障与平滑。
result: 在含静态与动态障碍的环境中生成安全且节能的轨迹。
conclusion: 为动态环境下的学习型轨迹规划提供了通用可迁移框架。
---

## Abstract
Real-time trajectory optimization requires planners that can simultaneously ensure safety and energy efficiency in environments containing both static and dynamic obstacles. This paper introduces a generalized framework that combines diffusion-based trajectory generation with deep reinforcement learning (DRL). The diffusion component generates diverse candidate trajectories by modeling feasible sub-paths, where a sub-path denotes a short-horizon segment aligned with receding-horizon execution. In this formulation, the entire trajectory is decomposed into consecutive sub-paths, enabling the diffusion model to learn local collision avoidance and smoothness while maintaining consistency across the fully identified path (e.g., global path and whole trajectory). The DRL component then evaluates these candidates online, selecting actions that improve safety while adapting to dynamic obstacles and maintaining energy-efficient behavior. The joint design leverages the generative diversity of diffusion and the adaptive decision-making of DRL, producing a planner that is both responsive and reliable. To assess effectiveness, the method is evaluated in unmanned aerial vehicle (UAV) path optimization scenarios with dynamic obstacles. The results demonstrate that sub-path training enhances the generalization of diffusion-based planners by linking local feasibility to global performance, and that the approach offers a practical solution for real-time UAV trajectory optimization with improved safety and efficiency.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
结合扩散与强化学习的轨迹规划并实现局部避障。

### 2. 核心内容
动态环境中的实时轨迹优化需同时保证安全性与能效，而静态与动态障碍共存带来挑战。作者提出结合扩散轨迹生成与深度强化学习的通用框架，将完整轨迹分解为连续子路径，使扩散模型学习局部避障与平滑性并保持全局一致。该框架在含动静障碍的环境中生成安全高效的轨迹，为学习型运动规划提供了可迁移的方法思路。

### 3. 对应检索需求
Deep reinforcement learning and learning based motion planning approaches for visual drone navigation。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=MKM8iEaowV](https://openreview.net/forum?id=MKM8iEaowV)
