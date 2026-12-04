---
title: "OpenFly: A COMPREHENSIVE PLATFORM FOR AERIAL VISION-LANGUAGE NAVIGATION"
title_zh: OpenFly：面向空中视觉语言导航的综合平台
authors: "Yunpeng Gao, Chenhui Li, Zhongrui You, Junli Liu, Li Zhen, Pengan CHEN, Qizhi Chen, Zhonghan Tang, Liansheng Wang, Yangpenghui, Yiwen Tang, Yuhang Tang, Shuai Liang, Songyi Zhu, Ziqin Xiong, Yifei Su, Xinyi Ye, Jianan Li, Yan Ding, Dong Wang, Zhigang Wang, Bin Zhao, Xuelong Li"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=OKm3w71ymP"
tags: ["query:uav-vision"]
score: 7.0
evidence: 面向空中视觉语言无人机导航的综合仿真与数据平台
tldr: 空中视觉语言导航以语言指令与视觉线索引导无人机，但轨迹与指令数据采集耗费大量人力，制约大规模数据集与模型发展。作者提出OpenFly综合平台，集成Unreal、GTA V、Google Earth与3D高斯泼溅四种渲染引擎构建多样仿真环境，并支持真实到仿真的渲染。该平台为空中视觉语言导航提供大规模数据与评测基础，推动该方向研究进展。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 空中视觉语言导航数据采集成本高，制约大规模数据集与强模型的构建。
method: 提出OpenFly平台，集成四种渲染引擎与3D高斯泼溅实现多样环境仿真并构建数据。
result: 提供多样仿真环境与大规模空中视觉语言导航数据及评测平台。
conclusion: 为空中视觉语言导航研究提供了数据与仿真基础设施支撑。
---

## Abstract
Aerial Vision-Language Navigation (VLN) seeks to guide UAVs by leveraging language instructions and visual cues, establishing a new paradigm for human-UAV interaction. However, the collection of VLN data demands extensive human effort to construct trajectories and corresponding instructions, hindering the development of large-scale datasets and capable models. To address this problem, we propose OpenFly, a comprehensive platform for aerial VLN. Firstly, OpenFly integrates 4 rendering engines and advanced techniques for diverse environment simulation, including Unreal Engine, GTA V, Google Earth, and 3D Gaussian Splatting (3D GS). Particularly, 3D GS supports real-to-sim rendering, further enhancing the realism of our environments. Secondly, we develop a highly automated toolchain for aerial VLN data collection, streamlining point cloud acquisition, scene semantic segmentation, flight trajectory creation, and instruction generation. Thirdly, based on the toolchain, we construct a large-scale aerial VLN dataset with 100k trajectories, covering samples of diverse scenarios and assets across 18 scenes. Moreover, we propose OpenFly-Agent, a keyframe-aware VLN model emphasizing key observations to promote performance and reduce computations. For benchmarking, extensive experiments and analyses are conducted, where our navigation success rate outperforms others by 14.0\% and 7.9\% on the seen and unseen scenarios, respectively. The toolchain, dataset, and codes will be open-sourced.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向空中视觉语言无人机导航的综合仿真与数据平台。

### 2. 核心内容
空中视觉语言导航以语言指令与视觉线索引导无人机，但轨迹与指令数据采集耗费大量人力，制约大规模数据集与模型发展。作者提出OpenFly综合平台，集成Unreal、GTA V、Google Earth与3D高斯泼溅四种渲染引擎构建多样仿真环境，并支持真实到仿真的渲染。该平台为空中视觉语言导航提供大规模数据与评测基础，推动该方向研究进展。

### 3. 对应检索需求
autonomous drone navigation with visual sensing and planning。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=OKm3w71ymP](https://openreview.net/forum?id=OKm3w71ymP)
