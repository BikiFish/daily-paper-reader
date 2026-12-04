---
title: Plug-and-Play Label Map Diffusion for Universal Goal-Oriented Navigation
title_zh: 面向通用目标导航的即插即用标签地图扩散
authors: "Zhixuan Shen, Yijie Zeng, Shengxiang Luo, Tianrui Li, Haonan Luo"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=Dofaulr5RE"
tags: ["query:uav-vision"]
score: 5.0
evidence: 面向目标导航的扩散式BEV地图补全与障碍物标注
tldr: 目标导向导航需在探索未知环境时构建鸟瞰图并定位未观测目标，现有基于自中心语义地图的方法依赖完整地图且语义关联不一致。本文提出即插即用的标签地图扩散模型PLMD，基于去噪扩散概率模型对未观测区域补全障碍物与语义标签。方法缓解对完整地图的依赖，提升环境理解与目标定位能力。该工作属于视觉导航与建图，但面向地面机器人而非无人机。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 现有自中心语义地图方法依赖完整地图且语义关联不一致，难以支撑未知环境导航。
method: 提出基于去噪扩散概率模型的标签地图补全，为未观测区域生成障碍与语义标签。
result: 在构建BEV地图的同时补全未知区域，改善目标导向导航的环境理解。
conclusion: 为视觉导航中的地图补全提供即插即用方案，但场景为地面机器人。
---

## Abstract
In embodied vision, Goal-Oriented Navigation (GON) requires robots to locate a specific goal within an unexplored environment. The primary challenge of GON arises from the need to construct a Bird's-Eye-View (BEV) map to understand the environment while simultaneously localizing an unobserved goal. Existing map-based methods typically employ self-centered semantic maps, often facing challenges such as reliance on complete maps or inconsistent semantic association. To this end, we propose Plug-and-Play Label Map Diffusion (PLMD), which defines a novel map completion diffusion model based on Denoising Diffusion Probabilistic Models (DDPM). PLMD generates obstacle and semantic labels for unobserved regions through a diffusion-based completion process, thereby enabling goal localization even in partially observed environments. Moreover, it mitigates inconsistent semantic association by leveraging structural consistency between known and unknown obstacle layouts and integrating obstacle priors into the semantic denoising process. By substituting predicted labels for unobserved regions, robots can accurately localize the specified objects. Extensive experiments demonstrate that PLMD \textbf{(I)} effectively expands the region of unknown maps, \textbf{(II)} integrates seamlessly into existing navigation strategies that rely on semantic maps, \textbf{(III)} achieves state-of-the-art performance on three GON tasks.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向目标导航的扩散式BEV地图补全与障碍物标注。

### 2. 核心内容
目标导向导航需在探索未知环境时构建鸟瞰图并定位未观测目标，现有基于自中心语义地图的方法依赖完整地图且语义关联不一致。本文提出即插即用的标签地图扩散模型PLMD，基于去噪扩散概率模型对未观测区域补全障碍物与语义标签。方法缓解对完整地图的依赖，提升环境理解与目标定位能力。该工作属于视觉导航与建图，但面向地面机器人而非无人机。

### 3. 对应检索需求
autonomous drone navigation with visual sensing and planning。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=Dofaulr5RE](https://openreview.net/forum?id=Dofaulr5RE)
