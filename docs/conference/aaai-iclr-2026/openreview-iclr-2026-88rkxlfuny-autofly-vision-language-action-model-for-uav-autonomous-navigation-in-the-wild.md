---
title: "AutoFly: Vision-Language-Action Model for UAV Autonomous Navigation in the Wild"
title_zh: AutoFly：面向野外无人机自主导航的视觉-语言-动作模型
authors: "Xiaolou Sun, Wufei Si, Wenhui Ni, Yuntian Li, Dongming Wu, Fei Xie, Runwei Guan, He-Yang Xu, Henghui Ding, Yuan Wu, Yutao Yue, Yongming Huang, Hui Xiong"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=88RKxlFUNY"
tags: ["query:uav-vision"]
score: 9.0
evidence: 未知野外环境中融合视觉感知、规划与避障的端到端无人机导航
tldr: 针对真实野外探索中往往没有详细导航指令、只能提供粗粒度位置或方向引导的问题，论文提出端到端视觉-语言-动作模型AutoFly。该方法让无人机结合视觉观察与粗粒度语言引导，在未知环境中进行连续规划与自主避障。摘要表明该模型可支持野外自主导航，弥合了依赖预定义详细指令的视觉语言导航与实际户外探索之间的差距，对无人机视觉导航具有直接意义。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 真实野外探索缺少详细指令，仅有粗粒度引导，需要无人机自主规划与避障。
method: 提出端到端视觉-语言-动作模型，结合视觉观察与粗粒度语言引导进行导航。
result: 可在未知野外环境中实现连续规划与自主避障。
conclusion: 弥合详细指令视觉语言导航与真实野外自主导航的差距。
---

## Abstract
Vision-language navigation (VLN) requires intelligent agents to navigate environments by interpreting linguistic instructions alongside visual observations, serving as a cornerstone task in Embodied AI. Current VLN research for unmanned aerial vehicles (UAVs) relies on detailed, pre-specified instructions to guide the UAV along predetermined routes.  However, real-world outdoor exploration typically occurs in unknown environments where detailed navigation instructions are unavailable. Instead, only coarse-grained positional or directional guidance can be provided, requiring UAVs to autonomously navigate through continuous planning and obstacle avoidance. To bridge this gap, we propose AutoFly, an end-to-end Vision-Language-Action (VLA) model for autonomous UAV navigation. AutoFly incorporates a pseudo-depth encoder that derives depth-aware features from RGB inputs to enhance spatial reasoning, coupled with a progressive two-stage training strategy that effectively aligns visual, depth, and linguistic representations with action policies. Moreover, existing VLN datasets have fundamental limitations for real-world autonomous navigation, stemming from their heavy reliance on explicit instruction-following over autonomous decision-making and insufficient real-world data. To address these issues, we construct a novel autonomous navigation dataset that shifts the paradigm from instruction-following to autonomous behavior modeling through: (1) trajectory collection emphasizing continuous obstacle avoidance, autonomous planning, and recognition workflows; (2) comprehensive real-world data integration. Experimental results demonstrate that AutoFly achieves a 3.9\% higher success rate compared to state-of-the-art VLA baselines, with consistent performance across simulated and real environments.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
未知野外环境中融合视觉感知、规划与避障的端到端无人机导航。

### 2. 核心内容
针对真实野外探索中往往没有详细导航指令、只能提供粗粒度位置或方向引导的问题，论文提出端到端视觉-语言-动作模型AutoFly。该方法让无人机结合视觉观察与粗粒度语言引导，在未知环境中进行连续规划与自主避障。摘要表明该模型可支持野外自主导航，弥合了依赖预定义详细指令的视觉语言导航与实际户外探索之间的差距，对无人机视觉导航具有直接意义。

### 3. 对应检索需求
autonomous drone navigation with visual sensing and planning。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=88RKxlFUNY](https://openreview.net/forum?id=88RKxlFUNY)
