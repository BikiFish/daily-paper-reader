---
title: "GRL-SNAM: Geometric Reinforcement Learning with Differential Hamiltonians for Navigation and Mapping in Unknown Environments"
title_zh: GRL-SNAM：基于微分哈密顿量的未知环境导航与建图几何强化学习
authors: "Aditya Sai Ellendula, Yi Wang, Minh Phuong Nguyen, Chandrajit L. Bajaj"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=KcC5mwfGf0"
tags: ["query:uav-vision"]
score: 6.0
evidence: 仅依赖局部观测的未知环境导航与建图几何强化学习
tldr: 在未知环境中导航与建图通常依赖全局地图或SLAM，而仅凭局部感知完成该任务颇具挑战。作者提出GRL-SNAM几何强化学习框架，将导航与建图建模为广义哈密顿流形上的耦合动力学，把感知输入转为编码可达性与障碍的局部能量景观，并用微分策略优化逐步演化感知、规划与重构策略。该方法仅用局部观测即可实现导航与建图，为未知环境自主导航提供新范式。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 未知环境中的导航与建图需摆脱全局地图依赖，仅凭局部感知完成颇具挑战。
method: 提出几何强化学习框架，将导航建图建模为哈密顿流形上的耦合动力学并用微分策略优化。
result: 仅依赖局部传感观测即可实现未知环境中的导航与建图。
conclusion: 为未知环境下的自主导航与建图提供了新的几何强化学习范式。
---

## Abstract
We present GRL-SNAM, a geometric reinforcement learning framework for Simultaneous Navigation and Mapping in unknown environments. GRL-SNAM differs from traditional SLAM and other reinforcement learning methods by relying exclusively on local sensory observations without constructing a global map. Our approach formulates navigation and mapping as coupled dynamics on generalized Hamiltonian manifolds: sensory inputs are translated into local energy landscapes that encode reachability, obstacle barriers, and deformation constraints, while policies for sensing, planning, and reconfiguration evolve stagewise under Differential Policy Optimization. A reduced Hamiltonian serves as an adaptive score function, updating kinetic/potential terms, embedding barrier constraints, and continuously refining trajectories as new local information arrives. We evaluate GRL-SNAM on 2D deformable navigation tasks, where a hyperelastic robot learns to squeeze through narrow gaps, detour around obstacles, and generalize to unseen environments. We compare our method against local reactive baselines (PF, CBF, staged DWA), global A* references (rigid, clearance-aware), and deep RL baselines (PPO, TRPO, SAC) under identical stagewise sensing constraints. GRL-SNAM achieves strong path quality while using the minimal map coverage, preserves clearance, and generalizes to unseen layouts. This demonstrates that our Hamiltonian-structured RL framework enables high-quality navigation through minimal exploration via local energy refinement rather than global mapping.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
仅依赖局部观测的未知环境导航与建图几何强化学习。

### 2. 核心内容
在未知环境中导航与建图通常依赖全局地图或SLAM，而仅凭局部感知完成该任务颇具挑战。作者提出GRL-SNAM几何强化学习框架，将导航与建图建模为广义哈密顿流形上的耦合动力学，把感知输入转为编码可达性与障碍的局部能量景观，并用微分策略优化逐步演化感知、规划与重构策略。该方法仅用局部观测即可实现导航与建图，为未知环境自主导航提供新范式。

### 3. 对应检索需求
Vision based planning and reinforcement learning methods for unmanned aerial vehicle navigation in unknown environments。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=KcC5mwfGf0](https://openreview.net/forum?id=KcC5mwfGf0)
