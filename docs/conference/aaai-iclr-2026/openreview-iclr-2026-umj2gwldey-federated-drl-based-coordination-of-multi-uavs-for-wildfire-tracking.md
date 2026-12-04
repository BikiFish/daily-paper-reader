---
title: Federated DRL-based Coordination of Multi-UAVs for Wildfire Tracking
title_zh: 面向野火追踪的多无人机联邦深度强化学习协同
authors: "Mona Raoufi, Jun Shen, Tieling Zhang, Haoran Li"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=uMj2gwldEY"
tags: ["query:uav-vision"]
score: 7.0
evidence: 基于深度强化学习的多无人机路径规划与控制
tldr: 针对多无人机在大规模野火追踪中编队控制难、标准DDPG难以扩展到多机协调的问题，提出基于DDPG的联邦深度强化学习方法，使各无人机实时调整路径规划与控制策略。该方法应对火线非对称演化导致的间距维持难题。实验表明该策略能有效协调多机编队追踪野火。该工作为多无人机自主路径规划与控制提供了可扩展的强化学习方案。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 多无人机编队控制难以协调，标准DDPG难以扩展到多机场景。
method: 提出基于DDPG的联邦深度强化学习编队策略，实时调整路径与控制。
result: 针对不规则火线维持均匀间距，实现多机协同追踪。
conclusion: 为多无人机自主路径规划与控制提供可扩展强化学习方案。
---

## Abstract
Formation control continues to pose significant challenges in the field of multi-agent deep reinforcement learning (DRL). 
This paper presents a formation strategy for multiple UAVs engaged in large-scale wildfire tracking. The proposed approach leverages the Deep Deterministic Policy Gradient (DDPG) algorithm to enable individual UAVs to adapt their path planning and control policies in real time. Although effective for single-UAV scenarios, standard DDPG does not scale well to multi-UAV coordination. Moreover, wildfire fronts rarely evolve symmetrically, as environmental factors such as wind, terrain, and fuel conditions can accelerate fire spread in certain directions, producing irregular boundaries that complicate the maintenance of uniformly spaced formations. To address these limitations, the proposed framework integrates Federated Learning (FL) with DDPG to facilitate collaborative policy refinement without exchanging raw data, \textcolor{blue}{introducing a novel performance-weighted federated averaging scheme that prioritizes policies from UAVs demonstrating better formation stability.} \textcolor{blue}{While conventional FL uses equal-weight aggregation, our approach applies distance- and performance-based weighting to better handle the non-IID data distributions that arise from asymmetric wildfire fronts.} 
\textcolor{blue}{These asymmetries—driven by factors such as wind direction and terrain—produce irregular fire boundaries that disrupt uniform formations, making weighted aggregation essential for stable coordination.} We apply FL in a novel way to the DDPG components governing linear velocity and its corresponding control gain, both of which are critical for acceleration control and inter-UAV spacing. 
The simulation results indicate that our method, FL-DDPG, yields significantly improved formation stability—with 2.5 m average spacing variance compared to 14 m for standard DDPG—and improves the average episode reward from –355.45 to –122.21. 
\textcolor{blue}{Overall, the results underscore the importance of performance-weighted aggregation in achieving robust, decentralized coordination in complex wildfire environments.}

---

## 论文详细总结（自动生成）

### 1. 检索相关性
基于深度强化学习的多无人机路径规划与控制。

### 2. 核心内容
针对多无人机在大规模野火追踪中编队控制难、标准DDPG难以扩展到多机协调的问题，提出基于DDPG的联邦深度强化学习方法，使各无人机实时调整路径规划与控制策略。该方法应对火线非对称演化导致的间距维持难题。实验表明该策略能有效协调多机编队追踪野火。该工作为多无人机自主路径规划与控制提供了可扩展的强化学习方案。

### 3. 对应检索需求
reinforcement learning methods for autonomous UAV navigation。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=uMj2gwldEY](https://openreview.net/forum?id=uMj2gwldEY)
