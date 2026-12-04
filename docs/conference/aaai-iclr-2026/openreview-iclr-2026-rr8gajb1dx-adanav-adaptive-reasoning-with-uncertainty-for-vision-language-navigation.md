---
title: "AdaNav: Adaptive Reasoning with Uncertainty for Vision-Language Navigation"
title_zh: AdaNav：面向视觉语言导航的不确定性自适应推理
authors: "Xin Ding, Jianyu Wei, Yifan Yang, Shiqi Jiang, Qianxi Zhang, Hao Wu, Fucheng Jia, Liang Mi, Yuxuan Yan, Weijun Wang, Yunxin Liu, Zhibo Chen, Ting Cao"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=Rr8gAjB1dX"
tags: ["query:uav-vision"]
score: 4.0
evidence: 面向视觉语言导航的不确定性自适应推理与启发式到强化学习训练
tldr: 视觉语言导航需要依据序列视觉观测跟随指令，固定步长推理既低效又次优。本文提出AdaNav框架，其核心是轻量即插即用的不确定性自适应推理模块，并引入动作熵作为策略先验，通过从启发式到强化学习的渐进训练获得难度感知推理策略。方法在长时程导航中提升时间一致性与感知动作对齐。该工作涉及视觉导航与强化学习，但场景为语言指令导航而非无人机飞行。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 固定步长推理在长时程视觉语言导航中导致次优性能和不必要计算。
method: 提出不确定性自适应推理模块，以动作熵为先验并经启发式到强化学习训练。
result: 智能体学会难度感知的推理策略，提升时间一致性与感知动作对齐。
conclusion: 为视觉导航中的高效推理提供新思路，但与无人机视觉导航设定不同。
---

## Abstract
Vision-Language Navigation (VLN) requires agents to follow natural language instructions by grounding them in sequential visual observations over long horizons. Explicit reasoning could enhance temporal consistency and perception–action alignment, but reasoning at fixed steps often leads to suboptimal performance and unnecessary computation. To address this, we propose AdaNav, an uncertainty-based adaptive reasoning framework for VLN. At its core is the Uncertainty-Adaptive Reasoning Block (UAR), a lightweight plugin that dynamically triggers reasoning. We introduce Action Entropy as a policy prior for UAR and progressively refine it through a Heuristics-to-RL training method, enabling agents to learn difficulty-aware reasoning policies under the strict data limitations of embodied tasks. Results show that with only 6K training samples, AdaNav achieves substantial gains over closed-source models trained on million-scale data, improving success rate by 20% on R2R val-unseen, 11.7% on RxR-CE, and 11.4% in real-world scenes.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向视觉语言导航的不确定性自适应推理与启发式到强化学习训练。

### 2. 核心内容
视觉语言导航需要依据序列视觉观测跟随指令，固定步长推理既低效又次优。本文提出AdaNav框架，其核心是轻量即插即用的不确定性自适应推理模块，并引入动作熵作为策略先验，通过从启发式到强化学习的渐进训练获得难度感知推理策略。方法在长时程导航中提升时间一致性与感知动作对齐。该工作涉及视觉导航与强化学习，但场景为语言指令导航而非无人机飞行。

### 3. 对应检索需求
Deep reinforcement learning and learning based motion planning approaches for visual drone navigation。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=Rr8gAjB1dX](https://openreview.net/forum?id=Rr8gAjB1dX)
