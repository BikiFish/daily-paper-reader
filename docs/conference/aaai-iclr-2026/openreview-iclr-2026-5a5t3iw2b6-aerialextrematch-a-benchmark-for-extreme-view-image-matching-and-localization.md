---
title: "AerialExtreMatch: A Benchmark for Extreme-View Image Matching and Localization"
title_zh: AerialExtreMatch：面向极端视角图像匹配与定位的基准
authors: "Rouwan Wu, Zhe Huang, Xingyi He, Yan Liu, Shen Yan, Sida Peng, Maojun Zhang, Xiaowei Zhou"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=5a5T3IW2B6"
tags: ["query:uav-vision"]
score: 5.0
evidence: 卫星图像匹配的无人机视觉定位与感知
tldr: 针对低空无人机图像与卫星俯视图之间存在极端视角差异、现有数据集难以覆盖真实航空几何变化的问题，论文构建了AerialExtreMatch大规模高保真基准。该数据集包含约150万对由高质量三维场景渲染的合成图像，模拟多种无人机与卫星视角。它为极端视角图像匹配和无人机视觉定位提供训练与评测平台，有助于提升卫星图像引导下的定位鲁棒性。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 低空无人机图像与卫星俯视图视角差异大，现有数据集覆盖不足。
method: 构建约150万合成图像对的大规模高保真数据集，模拟多样无人机与卫星视角。
result: 为极端视角图像匹配和无人机视觉定位提供训练与评测基准。
conclusion: 支撑卫星图像引导的无人机视觉定位研究。
---

## Abstract
Image matching serves as a core component for UAV localization guided by satellite imagery. However, this task remains highly challenging due to the extreme viewpoint discrepancies between low-altitude UAV images and nadir-view satellite maps. Existing datasets primarily focus on ground-level or high-altitude UAV imagery, lacking sufficient coverage of the geometric variations typical of real aerial scenarios. To address these limitations, we introduce \textbf{AerialExtreMatch}, a large-scale, high-fidelity dataset tailored for extreme-view image matching and UAV localization. It consists of approximately 1.5 million synthetic image pairs rendered from high-quality 3D scenes, simulating diverse UAV and satellite viewpoints to enable robust training of image matching models. To support fine-grained evaluation, we construct a hierarchical benchmark with 32 difficulty levels. These are defined using three geometric criteria: overlap ratio, scale variation, and pitch difference. In addition, we collect a real-world UAV localization dataset with geo-aligned reference maps of varying visual quality. Extensive experiments involving 16 representative detector-based and detector-free methods demonstrate that models trained on AerialExtreMatch achieve substantial performance gains in both image matching and real-world localization under extreme-view conditions. The dataset and code will be released upon acceptance.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
卫星图像匹配的无人机视觉定位与感知。

### 2. 核心内容
针对低空无人机图像与卫星俯视图之间存在极端视角差异、现有数据集难以覆盖真实航空几何变化的问题，论文构建了AerialExtreMatch大规模高保真基准。该数据集包含约150万对由高质量三维场景渲染的合成图像，模拟多种无人机与卫星视角。它为极端视角图像匹配和无人机视觉定位提供训练与评测平台，有助于提升卫星图像引导下的定位鲁棒性。

### 3. 对应检索需求
visual perception and scene understanding for UAV autonomous navigation。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=5a5T3IW2B6](https://openreview.net/forum?id=5a5T3IW2B6)
