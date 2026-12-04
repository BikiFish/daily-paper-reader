---
title: "Ground Slow, Move Fast: A Dual-System Foundation Model for Generalizable Vision-Language Navigation"
title_zh: 慢思快行：面向可泛化视觉语言导航的双系统基础模型
authors: "Meng Wei, Chenyang Wan, Jiaqi Peng, Xiqian Yu, Yuqiang Yang, Delin Feng, Wenzhe Cai, Chenming Zhu, Tai Wang, Jiangmiao Pang, Xihui Liu"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=GK4rznYwhn"
tags: ["query:uav-vision"]
score: 5.0
evidence: 双系统视觉语言导航模型，兼顾高层规划与底层动作执行
tldr: 现有视觉语言导航多采用端到端映射到短时动作，导致运动碎片化、延迟高且难以应对动态避障。作者提出双系统VLN基础模型DualVLN，系统2以视觉语言模型进行慢速图像推理预测中期路点，系统1以轻量扩散Transformer快速执行底层动作。该设计兼顾高层泛化推理与低层平滑控制，为可泛化的视觉导航策略学习提供新范式。
source: ICLR-2026-Accepted
selection_source: conference_retrieval
motivation: 端到端视觉语言导航映射到短时动作，导致运动碎片化、延迟高且动态避障能力弱。
method: 提出双系统VLN基础模型，VLM全局规划预测路点，扩散Transformer执行低层动作。
result: 实现高层推理与低层执行的协同，提升泛化性与动态避障表现。
conclusion: 为可泛化的视觉语言导航提供了快慢结合的双系统框架。
---

## Abstract
While recent large vision-language models (VLMs) have improved generalization in vision-language navigation (VLN), existing methods typically rely on end-to-end pipelines that map vision-language inputs directly to short-horizon discrete actions. Such designs often produce fragmented motions, incur high latency, and struggle with real-world challenges like dynamic obstacle avoidance.
We propose DualVLN, the first dual-system VLN foundation model that synergistically integrates high-level reasoning with low-level action execution. System 2, a VLM-based global planner, "grounds slowly" by predicting mid-term waypoint goals via image-grounded reasoning. System 1, a lightweight, multi-modal conditioning Diffusion Transformer policy, "moves fast" by leveraging both explicit pixel goals and latent features from System 2 to generate smooth and accurate trajectories.
The dual-system design enables robust real-time control and adaptive local decision-making in complex, dynamic environments. By decoupling training, the VLM retains its generalization, while System 1 achieves interpretable and effective local navigation. DualVLN outperforms prior methods across all VLN benchmarks and real-world experiments demonstrate robust long-horizon planning and real-time adaptability in dynamic environments.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
双系统视觉语言导航模型，兼顾高层规划与底层动作执行。

### 2. 核心内容
现有视觉语言导航多采用端到端映射到短时动作，导致运动碎片化、延迟高且难以应对动态避障。作者提出双系统VLN基础模型DualVLN，系统2以视觉语言模型进行慢速图像推理预测中期路点，系统1以轻量扩散Transformer快速执行底层动作。该设计兼顾高层泛化推理与低层平滑控制，为可泛化的视觉导航策略学习提供新范式。

### 3. 对应检索需求
end-to-end policy learning for visual UAV navigation。

### 4. 来源与原文
- Source：ICLR-2026-Accepted
- OpenReview：[https://openreview.net/forum?id=GK4rznYwhn](https://openreview.net/forum?id=GK4rznYwhn)
