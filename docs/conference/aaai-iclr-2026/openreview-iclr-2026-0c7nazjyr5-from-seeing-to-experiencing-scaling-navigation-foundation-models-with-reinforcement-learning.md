---
title: "From Seeing to Experiencing: Scaling Navigation Foundation Models with Reinforcement Learning"
title_zh: 从看到到体验：用强化学习扩展导航基础模型
authors: "Honglin He, Yukai Ma, Brad Squicciarini, Wayne Wu, Bolei Zhou"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=0c7nAZjyr5"
tags: ["query:uav-vision"]
score: 6.0
evidence: 用强化学习扩展导航基础模型以支持避障等交互行为
tldr: 仅用离线数据训练的导航基础模型难以推理动作后果，在城市真实导航中缺乏避障与避让行人的安全行为。作者提出Seeing-to-Experiencing框架，将离线视频预训练与强化学习结合以扩展模型能力。实验表明该框架使智能体具备反事实推理与交互式安全行为。该工作为视觉导航基础模型的能力扩展提供了新路径。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 纯离线数据训练的导航基础模型无法推理动作后果，难以在真实城市中安全避障。
method: 提出S2E框架，将离线视频预训练与强化学习结合以增强导航模型的反事实推理能力。
result: 智能体获得了交互式安全行为，可在城市导航中避障并避让行人。
conclusion: 表明强化学习可有效扩展视觉导航基础模型的能力边界。
---

## Abstract
Navigation foundation models trained on massive web-scale data enable agents to generalize across diverse environments and embodiments. However, these models, which are trained solely on offline data, often lack the capacity to reason about the consequences of their actions or adapt through counterfactual understanding. They thus face significant limitations in the real-world urban navigation where interactive and safe behaviors, such as avoiding obstacles and moving pedestrians, are critical. To tackle these challenges, we introduce the Seeing-to-Experiencing (S2E) learning framework to scale the capability of navigation foundation models with reinforcement learning. S2E combines the strengths of pre-training on offline videos and post-training through reinforcement learning. It maintains the model's generalizability acquired from large-scale real-world videos while enhancing its interactivity through reinforcement learning in simulation environments. Specifically, we introduce two innovations:
1) an Anchor-Guided Distribution Matching strategy for offline pretraining, which stabilizes learning and models diverse motion patterns through anchor-based supervision; and
2) a Residual-Attention Module for reinforcement learning, which obtains reactive behaviors from simulation environments without erasing the model’s pretrained knowledge.
Moreover, we establish a comprehensive end-to-end evaluation benchmark, NavBench-GS, built on photorealistic 3D Gaussian Splatting reconstructions of real-world scenes that incorporate physical interactions. It can systematically assess the generalizability and safety of navigation foundation models.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
用强化学习扩展导航基础模型以支持避障等交互行为。

### 2. 核心内容
仅用离线数据训练的导航基础模型难以推理动作后果，在城市真实导航中缺乏避障与避让行人的安全行为。作者提出Seeing-to-Experiencing框架，将离线视频预训练与强化学习结合以扩展模型能力。实验表明该框架使智能体具备反事实推理与交互式安全行为。该工作为视觉导航基础模型的能力扩展提供了新路径。

### 3. 对应检索需求
Deep reinforcement learning and learning based motion planning approaches for visual drone navigation。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=0c7nAZjyr5](https://openreview.net/forum?id=0c7nAZjyr5)
