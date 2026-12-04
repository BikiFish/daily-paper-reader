---
title: "Topo-AeroVLN:  Cognitive Topological Mapping for Brain-Inspired Aerial Vision-Language Navigation"
title_zh: Topo-AeroVLN：面向脑启发空中视觉语言导航的认知拓扑地图构建
authors: "Dengyao JIANG, Taiping Zeng, Bailu Si"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=IqbCMSrz0x"
tags: ["query:uav-vision"]
score: 8.0
evidence: 结合认知拓扑地图的无人机视觉语言导航
tldr: 针对大规模环境下无人机导航依赖精细度量地图、扩展性受限的问题，本文受生物认知地图启发提出Topo-AeroVLN框架，使无人机能从俯视视角执行视觉语言导航。方法将航拍观测抽象为道路约束区域与内部语义对象，增量构建多级拓扑地图，并采用融合多模态嵌入相似度与空间包含关系的动态图更新机制。实验验证了该框架的可扩展性与导航性能。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 传统方法依赖精细度量地图，难以支撑大规模环境中的高效空中导航。
method: 将航拍观测抽象为多级拓扑地图，并用多模态相似度与空间包含动态更新图结构。
result: 实验显示该框架在大规模空中视觉语言导航中具备良好可扩展性与有效性。
conclusion: 为无人机视觉语言导航提供类脑稀疏地图建图与推理新范式。
---

## Abstract
Navigating large-scale environments remains a major challenge for autonomous agents.  Traditional methods often rely on detailed metric maps, whereas biological systems efficiently navigate using sparse, cognitive topological maps that support high-level reasoning.  We present Topo-AeroVLN, a brain-inspired framework enabling unmanned aerial vehicles (UAVs) to perform vision-and-language navigation from a top-down perspective.  Our method incrementally constructs a multi-level topological map by abstracting aerial observations into road-bounded regions and internal semantic objects.  A dynamic graph update mechanism, combining multimodal embedding similarity with spatial containment, ensures efficient and scalable map construction.  Multimodal Large Language Models (MLLMs) align natural language instructions with map vertices, supporting robust language-driven topological planning.  Experiments demonstrate strong spatial coverage and navigation performance in complex urban environments.  Topo-AeroVLN provides a generalizable, interpretable framework for UAV navigation that adapts to unseen environments without prior maps or extensive retraining.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
结合认知拓扑地图的无人机视觉语言导航。

### 2. 核心内容
针对大规模环境下无人机导航依赖精细度量地图、扩展性受限的问题，本文受生物认知地图启发提出Topo-AeroVLN框架，使无人机能从俯视视角执行视觉语言导航。方法将航拍观测抽象为道路约束区域与内部语义对象，增量构建多级拓扑地图，并采用融合多模态嵌入相似度与空间包含关系的动态图更新机制。实验验证了该框架的可扩展性与导航性能。

### 3. 对应检索需求
vision-based navigation for aerial robots using camera imagery。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=IqbCMSrz0x](https://openreview.net/forum?id=IqbCMSrz0x)
