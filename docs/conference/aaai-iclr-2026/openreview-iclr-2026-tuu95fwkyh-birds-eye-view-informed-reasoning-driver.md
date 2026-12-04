---
title: "Bird's-eye-view Informed Reasoning Driver"
title_zh: 鸟瞰图引导的推理驾驶器
authors: "Yinuo Wang, Mining Tan, Yuanxin Zhong, Wang zhitao, Siyuan Cheng"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=TuU95FWkyH"
tags: ["query:uav-vision"]
score: 4.0
evidence: 视觉语言模型加运动规划器的视觉规划，但面向自动驾驶而非无人机
tldr: 针对规则或模仿学习运动规划在复杂长尾场景中表现不佳的问题，本文提出鸟瞰图引导的推理驾驶框架BIRDriver，将视觉语言模型与运动规划器分层结合，并把环境压缩为单帧鸟瞰图以充分发挥模型的常识推理能力。方法无需领域专用编码器与昂贵对齐，实验表明其在复杂长尾场景中提升了运动规划性能。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 规则与模仿学习规划器在复杂长尾驾驶场景中容易失效。
method: 用单帧鸟瞰图压缩环境，分层结合视觉语言模型推理与运动规划器。
result: 在复杂长尾场景中提升了运动规划表现且无需专用编码器与对齐。
conclusion: 展示视觉语言模型推理可增强视觉驱动的运动规划能力。
---

## Abstract
Motion planning in complex environments remains a core challenge for autonomous driving. While existing rule-based or imitation learning-based motion planning methods perform well in common scenarios, they often struggle with complex, long-tail scenarios. To address this problem, we introduce the Bird's-eye-view Informed Reasoning Driver (BIRDriver), a hierarchical framework that combines a Vision-Language Model (VLM) with a motion planner. BIRDriver leverages the commonsense reasoning capabilities of the VLM to effectively handle these challenging long-tail scenarios. Unlike prior methods that require domain-specific encoders and costly alignment, our approach compresses the environment into a single-frame bird's-eye-view (BEV) map, a paradigm that enables the model to fully leverage its knowledge from internet-scale pre-training. It then generates high-level key points, which are encoded and passed to the motion planner to produce the final trajectory. However, a major challenge is that standard VLMs struggle to generate the precise numerical coordinates required for such key points. We address this limitation by fine-tuning them on a composite dataset of three auxiliary types to enhance spatial localization, scene understanding, and key-point generation, complemented by a token-level weighted mechanism for improved numerical precision. Experiments on the nuPlan dataset demonstrate that BIRDriver outperforms the base motion planner in most cases on both Test14-hard and Test14-random benchmarks, and achieves state-of-the-art (SOTA) performance on the InterPlan long-tail benchmark.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
视觉语言模型加运动规划器的视觉规划，但面向自动驾驶而非无人机。

### 2. 核心内容
针对规则或模仿学习运动规划在复杂长尾场景中表现不佳的问题，本文提出鸟瞰图引导的推理驾驶框架BIRDriver，将视觉语言模型与运动规划器分层结合，并把环境压缩为单帧鸟瞰图以充分发挥模型的常识推理能力。方法无需领域专用编码器与昂贵对齐，实验表明其在复杂长尾场景中提升了运动规划性能。

### 3. 对应检索需求
Deep reinforcement learning and learning based motion planning approaches for visual drone navigation。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=TuU95FWkyH](https://openreview.net/forum?id=TuU95FWkyH)
