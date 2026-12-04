---
title: "DAD-SFT: Dual Attention Distillation for Lightweight UAV Vision-Language Navigation"
title_zh: DAD-SFT：面向轻量无人机视觉语言导航的双注意力蒸馏
authors: "Hengxing Cai, Jinhan Dong, Hao Zhang, Yijie Rao, Haidong Wang, Qien Chen, Enming Liang, Agachai Sumalee, Renxin ZHONG"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=7wX5uL459y"
tags: ["query:uav-vision"]
score: 7.0
evidence: 基于双注意力蒸馏的轻量无人机视觉语言导航
tldr: 无人机视觉语言导航在自主巡检与应急救援中应用广泛，但大模型参数庞大难以部署于资源受限平台，而轻量模型性能与泛化不足。作者提出DAD-SFT框架，将跨模态注意力蒸馏融入监督微调，把大模型能力迁移到轻量模型。该方法在保持高效部署的同时提升了无人机视觉语言导航的性能与泛化能力，推动了边缘端自主飞行应用。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 大视觉语言模型难以部署在资源受限无人机上，而轻量模型性能与泛化能力有限。
method: 提出DAD-SFT框架，将跨模态注意力蒸馏融入监督微调以迁移大模型能力。
result: 在保持轻量高效部署的同时提升了无人机视觉语言导航的性能与泛化。
conclusion: 推动了视觉语言导航模型在无人机边缘设备上的实际部署。
---

## Abstract
In recent years, Unmanned Aerial Vehicle (UAV) Vision-Language Navigation (VLN) has attracted increasing attention due to its broad applications in scenarios such as autonomous inspection and emergency rescue. Large-scale Vision-Language Models (VLMs) demonstrate strong cross-modal understanding and reasoning capabilities; however, their massive parameter size and computational demands hinder their deployment on resource-constrained devices. 
Although lightweight models facilitate efficient deployment, their performance and generalization ability remain limited.
To address this challenge, we propose a Dual Attention Distillation into Supervised Fine-Tuning (DAD-SFT) framework. First, Cross-Modal Attention Distillation (CAD) is employed to guide the student model in aligning its semantic focus patterns with those of a powerful teacher model, thereby enhancing its cross-modal perception ability.
Meanwhile, we introduce a Contrastive Attention Alignment (CAA) that constructs diverse types of negative samples to strengthen the model’s discriminative capability, which in turn improves generalization under complex scenarios. 
Systematic evaluations on the CityNav benchmark demonstrate that our method consistently outperforms mainstream baselines in terms of navigation accuracy, cross-scene generalization, and deployment efficiency, showcasing strong overall performance and practical potential.
Our code is publicly available for reproducibility.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
基于双注意力蒸馏的轻量无人机视觉语言导航。

### 2. 核心内容
无人机视觉语言导航在自主巡检与应急救援中应用广泛，但大模型参数庞大难以部署于资源受限平台，而轻量模型性能与泛化不足。作者提出DAD-SFT框架，将跨模态注意力蒸馏融入监督微调，把大模型能力迁移到轻量模型。该方法在保持高效部署的同时提升了无人机视觉语言导航的性能与泛化能力，推动了边缘端自主飞行应用。

### 3. 对应检索需求
autonomous drone navigation with visual sensing and planning。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=7wX5uL459y](https://openreview.net/forum?id=7wX5uL459y)
