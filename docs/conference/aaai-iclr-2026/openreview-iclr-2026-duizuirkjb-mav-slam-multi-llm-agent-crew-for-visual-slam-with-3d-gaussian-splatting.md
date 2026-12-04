---
title: "MAV-SLAM: Multi-LLM-Agent Crew for Visual SLAM with 3D Gaussian Splatting"
title_zh: MAV-SLAM：基于多LLM智能体协作与3D高斯泼溅的视觉SLAM
authors: "Jian Yao, Lisha Tang, Yang Li, Danping Zou"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=duIZUIRKJB"
tags: ["query:uav-vision"]
score: 5.0
evidence: 面向MAV感知的视觉SLAM与位姿估计
tldr: 针对环境扰动造成图像退化、进而降低视觉SLAM定位精度的问题，论文提出MAV-SLAM多LLM智能体协作框架。该方法主动感知图像质量变化并自适应选择处理策略，同时结合3D高斯泼溅进行场景重建与位姿估计。摘要表明该框架能补偿次优图像质量并提升定位鲁棒性，为微型飞行器的视觉感知与定位提供了智能自适应方案。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 环境导致的图像退化会显著影响视觉SLAM的定位精度。
method: 提出多LLM智能体编排的视觉SLAM框架，自适应选择处理策略并结合3D高斯泼溅。
result: 能够补偿次优图像质量并提升定位鲁棒性。
conclusion: 为微型飞行器视觉SLAM提供智能自适应方案。
---

## Abstract
Visual Simultaneous Localization and Mapping (SLAM) reconstructs the metric structure of the physical world from sensor imagery, enabling precise robotic pose estimation. However, environmentally induced image degradation and varied image processing strategie significantly compromise localization accuracy. Intelligent SLAM systems address this challenge by autonomously perceiving dynamic perturbations and formulating adaptive processing strategies, further identifying and deploying optimal methodologies to achieve target localization objectives with enhanced metric precision. This paper introduces MAV-SLAM, a novel Multi-LLM-Agent-Orchestrated visual SLAM framework that proactively identifies and compensates for suboptimal image quality while autonomously selecting optimal depth estimation models. Specifically, we integrate a visual-language model that performs autonomous image restoration guided by image quality assessment, significantly enhancing SLAM localization performance. Furthermore, we implement a routing large language model for adaptive depth estimation, which consequently elevates the quality of 3D reconstruction via 3D Gaussian Splatting (3DGS). Rigorous evaluation across multiple benchmarks demonstrates that MAV-SLAM exhibits superior performance in both localization accuracy and 3DGS-based reconstruction fidelity, validating its effectiveness in real-world scenarios.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向MAV感知的视觉SLAM与位姿估计。

### 2. 核心内容
针对环境扰动造成图像退化、进而降低视觉SLAM定位精度的问题，论文提出MAV-SLAM多LLM智能体协作框架。该方法主动感知图像质量变化并自适应选择处理策略，同时结合3D高斯泼溅进行场景重建与位姿估计。摘要表明该框架能补偿次优图像质量并提升定位鲁棒性，为微型飞行器的视觉感知与定位提供了智能自适应方案。

### 3. 对应检索需求
visual perception and scene understanding for UAV autonomous navigation。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=duIZUIRKJB](https://openreview.net/forum?id=duIZUIRKJB)
