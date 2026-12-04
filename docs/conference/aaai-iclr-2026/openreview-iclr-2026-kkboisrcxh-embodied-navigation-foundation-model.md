---
title: Embodied Navigation Foundation Model
title_zh: 具身导航基础模型
authors: "Jiazhao Zhang, Anqi Li, Yunpeng Qi, Minghan Li, Jiahang Liu, Shaoan Wang, Haoran Liu, Gengze Zhou, Yuze Wu, Xingxing LI, Yuxin Fan, Wenjun Li, Zhibo Chen, Fei Gao, Qi Wu, Zhizheng Zhang, He Wang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=kkBOIsrCXh"
tags: ["query:uav-vision"]
score: 7.0
evidence: 涵盖无人机与视觉导航任务的跨具身导航基础模型
tldr: 针对现有基于视觉语言模型的导航方法局限于狭窄任务与特定具身结构的问题，本文提出跨具身、跨任务的导航基础模型NavFoM，利用八百万导航样本训练，覆盖四足机器人、无人机、轮式机器人与车辆，并统一视觉语言导航、目标搜索、目标跟踪与自动驾驶等任务。该模型在多平台多任务上展现出较强泛化能力，为通用具身导航奠定基础。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 现有基于视觉语言模型的导航方法局限于狭窄任务和特定具身结构，通用性不足。
method: 提出跨具身跨任务的导航基础模型NavFoM，用八百万导航样本统一训练多种机器人与任务。
result: 模型在四足、无人机、轮式与车辆等多平台及多类导航任务上表现出良好泛化能力。
conclusion: 该工作推动导航基础模型向跨具身、跨任务的通用具身智能方向发展。
---

## Abstract
Navigation is a fundamental capability in embodied AI, representing the intelligence required to perceive and interact within physical environments. To achieve such intelligence, recent advanced works leverage Vision-Language Models (VLMs), which demonstrate strong generalizability and possess a well-suited formulation for navigation. However, these approaches remain largely confined to narrow task settings and embodiment-specific architectures. In this work, we introduce a cross-embodiment and cross-task Navigation Foundation Model (NavFoM), trained on eight million navigation samples that encompass quadrupeds, drones, wheeled robots, and vehicles, and spanning diverse tasks such as vision-and-language navigation, object searching, target tracking, and autonomous driving. NavFoM employs a unified architecture that processes multimodal navigation inputs from varying camera configurations and navigation horizons. To accommodate diverse camera setups and temporal horizons, NavFoM incorporates identifier tokens that embed camera view information of embodiments and the temporal context of tasks.  Furthermore, to meet the demands of real-world deployment, NavFoM controls all observation tokens using a dynamically adjusted sampling strategy under a limited token length budget. Extensive evaluations on seven public benchmarks demonstrate that our model achieves state-of-the-art or highly competitive performance across different navigation tasks and embodiments without requiring task-specific fine-tuning. Additional real-world experiments further confirm the strong generalizability and practical applicability of our approach.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
涵盖无人机与视觉导航任务的跨具身导航基础模型。

### 2. 核心内容
针对现有基于视觉语言模型的导航方法局限于狭窄任务与特定具身结构的问题，本文提出跨具身、跨任务的导航基础模型NavFoM，利用八百万导航样本训练，覆盖四足机器人、无人机、轮式机器人与车辆，并统一视觉语言导航、目标搜索、目标跟踪与自动驾驶等任务。该模型在多平台多任务上展现出较强泛化能力，为通用具身导航奠定基础。

### 3. 对应检索需求
Papers central to 请帮我检索无人机导航的最新进展，使用视觉信息，规划/强化学习类方法, especially work that connects or combines: vision-based navigation for aerial robots using camera imagery; reinforcement learning methods for autonomous UAV navigation; visual perception and scene understanding for UAV autonomous navigation; vision-based obstacle avoidance for UAV navigation; end-to-end policy learning for visual UAV navigation; autonomous drone navigation with visual sensing and planning; Recent advances in UAV navigation that use visual information and reinforcement learning for autonomous flight; Vision based planning and reinforcement learning methods for unmanned aerial vehicle navigation in unknown environments; Deep reinforcement learning and learning based motion planning approaches for visual drone navigation; Sim to real visual navigation policies and obstacle avoidance for autonomous aerial robots.

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=kkBOIsrCXh](https://openreview.net/forum?id=kkBOIsrCXh)
