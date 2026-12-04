---
title: "DP-Nav: Dynamic Exploration Driven by Semantic Region Potential for Zero-shot Visual Navigation"
title_zh: DP-Nav：语义区域势能驱动的动态探索零样本视觉导航
authors: "Yijie Zeng, Zhixuan Shen, Yongjun Pu, Shengxiang Luo, Haonan Luo"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=38ioKDbyP7"
tags: ["query:uav-vision"]
score: 6.0
evidence: 零样本视觉导航策略与动态探索规划
tldr: 针对现有前沿探索方法采用固定间隔更新目标、无法动态评估区域潜力而导致路径冗余的问题，本文提出DP-Nav零样本视觉导航框架。该方法利用语义区域势能对导航中遇到的候选区域进行动态打分，并据此及时调整探索策略，同时缓解同一区域内多前沿造成的重复探索。实验表明该策略能提升目标定位与路径优化效率。其意义在于为无需训练的视觉导航提供更灵活的区域级探索决策机制。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 现有基于前沿的视觉导航策略更新目标过于静态，难以动态评估途中区域潜力，造成重复探索与路径冗余。
method: 提出DP-Nav，用语义区域势能对导航中遇到的候选区域动态打分，并据此实时调整探索目标与策略。
result: 摘要显示该方法可减少同一区域内多前沿导致的重复探索，提升目标定位与路径优化效率。
conclusion: 该工作为零样本视觉导航提供了动态区域级探索机制，可迁移到其他基于视觉感知的自主导航智能体。
---

## Abstract
Visual navigation requires the agent to autonomously navigate to a specified goal based on sequential visual perception. A key challenge is to achieve target localization and optimize the path simultaneously. However, most existing frontier-based methods rely on static navigation policies, which update the target frontiers at fixed time intervals to guide the agent's exploration. These approaches cannot dynamically assess potential regions encountered during navigation, thereby preventing timely policy adjustments. Moreover, the presence of multiple frontiers within the same region often leads to repeated exploration of identical regions, further exacerbating path redundancy and inefficiency. To address the above limitations, we propose DP-Nav, a novel dynamic navigation framework driven by the potential of semantic regions. Our approach first identifies distinct semantic regions from sequential visual perception and treats an independent semantic region as a policy unit. Furthermore, we introduce a Scoring-Screening Mechanism (SSM) that evaluates and filters these semantic regions based on their potential utility. Then SSM assigns exploration priorities to different regions, selecting the semantic region with the highest potential value for the agent's subsequent exploration. More significantly, we design a Dynamic Policy Trigger (DPT) module that enables on-demand activation of the SSM, allowing the agent to dynamically adapt its exploration policy in response to environmental changes and perceptual feedback, thereby addressing the rigidity of static policies. Extensive experiments on Object Goal Navigation, Text Goal Navigation, and Instance Image Goal Navigation across Gibson, HM3D, and MP3D datasets demonstrate that DP-Nav achieves SOTA performance and improves path efficiency by about $7\%\sim17\%$.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
零样本视觉导航策略与动态探索规划。

### 2. 核心内容
针对现有前沿探索方法采用固定间隔更新目标、无法动态评估区域潜力而导致路径冗余的问题，本文提出DP-Nav零样本视觉导航框架。该方法利用语义区域势能对导航中遇到的候选区域进行动态打分，并据此及时调整探索策略，同时缓解同一区域内多前沿造成的重复探索。实验表明该策略能提升目标定位与路径优化效率。其意义在于为无需训练的视觉导航提供更灵活的区域级探索决策机制。

### 3. 对应检索需求
end-to-end policy learning for visual UAV navigation。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=38ioKDbyP7](https://openreview.net/forum?id=38ioKDbyP7)
