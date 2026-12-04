---
title: "ERPV: Enhancing Visual Reinforcement Learning with Partially Reliable Knowledge from VLMs"
title_zh: ERPV：利用视觉语言模型部分可靠知识增强视觉强化学习
authors: "Canming Xia, Peixi Peng, Guang Tan, Luntong Li, Haoran Xu, Yonghong Tian"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=ytCDRzvf5f"
tags: ["query:uav-vision"]
score: 6.0
evidence: 利用部分可靠的视觉语言模型知识增强视觉强化学习策略
tldr: 视觉强化学习从零学习控制策略时探索效率低，引入视觉语言模型先验虽有益但其动作建议并非总是可靠。作者提出ERPV方法，通过价值感知策略引导与可靠性估计两个模块甄别可信的模型知识。实验表明该方法能有效利用部分可靠先验并减少无效探索。该工作为视觉控制策略学习提供了可迁移的增强机制。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 视觉强化学习探索效率低，而视觉语言模型给出的动作先验仅部分可靠易导致过度探索。
method: 提出ERPV，设计价值感知策略引导与可靠性估计模块筛选可信的模型知识。
result: 有效利用部分可靠先验，提升了视觉强化学习的探索效率。
conclusion: 说明甄别视觉语言模型知识可靠性是增强视觉策略学习的关键。
---

## Abstract
Visual Reinforcement Learning (VRL) aims to learn optimal control policies from scratch,  a process that often suffers from low exploration efficiency. Integrating large-scale vision-language models (VLMs) offers a promising solution, as they provide rich prior knowledge about the environment. However, VLMs are only partially reliable when directly applied to VRL: the inferred actions may be wrong in certain states, and the inability to identify reliable action alignment can result in excessive exploration by the agent. We propose ERPV, a novel method that effectively enhances VRL with partially reliable knowledge from VLMs. ERPV introduces two key modules: (1) Value-aware Policy Guidance, which estimates the reliability of VLMs across different states and adaptively selects trustworthy VLM-inferred actions to guide policy learning; (2) VLMs-guided Entropy Regularization, which reduces over-exploration by comparing the confidence between VRL policy and VLMs-inferred actions. Extensive experiments show that, compared to the state of the art, ERPV achieves competitive performance in both policy effectiveness and sample efficiency under diverse, complex visual control tasks. The code has been placed in the supplementary materials.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
利用部分可靠的视觉语言模型知识增强视觉强化学习策略。

### 2. 核心内容
视觉强化学习从零学习控制策略时探索效率低，引入视觉语言模型先验虽有益但其动作建议并非总是可靠。作者提出ERPV方法，通过价值感知策略引导与可靠性估计两个模块甄别可信的模型知识。实验表明该方法能有效利用部分可靠先验并减少无效探索。该工作为视觉控制策略学习提供了可迁移的增强机制。

### 3. 对应检索需求
Deep reinforcement learning and learning based motion planning approaches for visual drone navigation。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=ytCDRzvf5f](https://openreview.net/forum?id=ytCDRzvf5f)
