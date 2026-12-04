---
title: Interpretable Brain-Inspired Representations Improve RL Performance on Visual Navigation Tasks
title_zh: 可解释的类脑表示提升视觉导航任务中的强化学习性能
authors: "Moritz Lange, Raphael C. Engelhardt, Wolfgang Konen, Laurenz Wiskott"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=j3LurXEJHs"
tags: ["query:uav-vision"]
score: 7.0
evidence: 将类脑慢特征分析表示与深度强化学习结合用于视觉导航
tldr: 视觉导航智能体需从图像流中确定自身位置与朝向，但现有方法或假设该信息已知，或缺乏合适归纳偏置而误差累积。作者将慢特征分析表示与深度强化学习智能体结合，并与卷积网络学习到的表示进行对比。实验表明该类脑可解释表示能提升视觉导航任务的表现。该工作为视觉导航策略学习提供了具有归纳偏置的特征设计思路。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 视觉导航需从图像估计自身位置与朝向，现有方法或假设已知或缺乏归纳偏置导致误差累积。
method: 将慢特征分析表示引入深度强化学习智能体，并与卷积网络学习的表示进行对比分析。
result: 类脑可解释表示在视觉导航任务中优于卷积特征，提升了强化学习性能。
conclusion: 表明具有合适归纳偏置的可解释表示对视觉导航策略学习具有重要价值。
---

## Abstract
Visual navigation requires a wide range of capabilities in an agent. A crucial one is the ability to determine the agent's own location and heading in an environment. However, existing navigation approaches either assume this information is given, or use methods that lack a suitable inductive bias and accumulate error over time. Inspired by neuroscience research, the method of slow feature analysis (SFA) overcomes these limitations and extracts agent location and heading from a visual data stream, but has not been combined with modern, deep reinforcement learning agents. In this paper, we compare SFA representations with those learned by convolutional neural networks in deep RL agents. We also demonstrate how using SFA representations can improve navigation performance. Lastly, we empirically and conceptually investigate the limitations of using SFA and discuss how they currently prevent it from being used more widely for visual navigation in RL.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
将类脑慢特征分析表示与深度强化学习结合用于视觉导航。

### 2. 核心内容
视觉导航智能体需从图像流中确定自身位置与朝向，但现有方法或假设该信息已知，或缺乏合适归纳偏置而误差累积。作者将慢特征分析表示与深度强化学习智能体结合，并与卷积网络学习到的表示进行对比。实验表明该类脑可解释表示能提升视觉导航任务的表现。该工作为视觉导航策略学习提供了具有归纳偏置的特征设计思路。

### 3. 对应检索需求
Deep reinforcement learning and learning based motion planning approaches for visual drone navigation。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=j3LurXEJHs](https://openreview.net/forum?id=j3LurXEJHs)
