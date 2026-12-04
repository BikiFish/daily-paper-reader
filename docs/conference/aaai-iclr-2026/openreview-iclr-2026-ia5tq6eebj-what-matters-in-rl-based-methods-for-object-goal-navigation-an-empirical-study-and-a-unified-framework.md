---
title: What Matters in RL-Based Methods for Object-Goal Navigation? An Empirical Study and A Unified Framework
title_zh: 基于强化学习的目标导航方法中什么最重要？实证研究与统一框架
authors: "Hongze Wang, Boyang Sun, Jiaxu Xing, Fan Yang, Marco Hutter, Dhruv Shah, Davide Scaramuzza, Marc Pollefeys"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=ia5tQ6EebJ"
tags: ["query:uav-vision"]
score: 6.0
evidence: 强化学习视觉目标导航的大规模实证研究与统一框架
tldr: 目标物体导航要求机器人仅凭机载感知在未见环境中定位目标，需要语义理解、空间推理与长程规划的结合。作者对基于强化学习的各类设计选择开展大规模实证分析，并归纳出统一框架。研究揭示了真正驱动性能的关键组件。该工作为视觉导航中强化学习方法的系统化设计提供了重要参考。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 目标导航需融合语义理解、空间推理与长程规划，但强化学习设计选择缺乏统一分析。
method: 开展大规模实证研究，系统比较基于强化学习的目标导航各设计组件并归纳统一框架。
result: 明确了在未见环境中真正驱动导航性能的关键组件。
conclusion: 为视觉导航强化学习方法的组件选择与系统设计提供了实证依据。
---

## Abstract
Object-Goal Navigation (ObjectNav) is a critical component toward deploying mobile robots in everyday, uncontrolled environments such as homes, schools, and workplaces. In this context, a robot must locate target objects in previously unseen environments using only its onboard perception. Success requires the integration of semantic understanding, spatial reasoning, and long-horizon planning, which is a combination that remains extremely challenging. While reinforcement learning (RL) has become the dominant paradigm, progress has spanned a wide range of design choices, yet the field still lacks a unifying analysis to determine which components truly drive performance. In this work, we conduct a large-scale empirical study of modular RL-based ObjectNav systems, decomposing them into three key components: perception, policy, and test-time enhancement. Through extensive controlled experiments, we isolate the contribution of each and uncover clear trends: perception quality and test-time strategies are decisive drivers of performance, whereas policy improvements with current methods yield only marginal gains. Building on these insights, we propose practical design guidelines and demonstrate an enhanced modular system that surpasses State-of-the-Art (SotA) methods by 6.6% on SPL and by a 2.7% success rate. We also introduce a human baseline under identical conditions, where experts achieve an average 98% success, underscoring the gap between RL agents and human-level navigation. Our study not only sets the SotA performance but also provides principled guidance for future ObjectNav development and evaluation.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
强化学习视觉目标导航的大规模实证研究与统一框架。

### 2. 核心内容
目标物体导航要求机器人仅凭机载感知在未见环境中定位目标，需要语义理解、空间推理与长程规划的结合。作者对基于强化学习的各类设计选择开展大规模实证分析，并归纳出统一框架。研究揭示了真正驱动性能的关键组件。该工作为视觉导航中强化学习方法的系统化设计提供了重要参考。

### 3. 对应检索需求
Deep reinforcement learning and learning based motion planning approaches for visual drone navigation。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=ia5tQ6EebJ](https://openreview.net/forum?id=ia5tQ6EebJ)
