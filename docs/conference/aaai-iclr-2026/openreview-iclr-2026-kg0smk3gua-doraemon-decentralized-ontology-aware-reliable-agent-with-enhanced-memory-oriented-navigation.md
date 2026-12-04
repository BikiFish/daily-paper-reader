---
title: "DORAEMON: Decentralized Ontology-aware Reliable Agent with Enhanced Memory Oriented Navigation"
title_zh: DORAEMON：面向导航的增强记忆去中心化本体感知可靠智能体
authors: "Tianjun Gu, LinFeng Li, Chenghua Gong, Jingyu Gong, Xuhong Wang, Zhizhong Zhang, Yuan Xie, Lizhuang Ma, Xin Tan"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=kg0sMk3Gua"
tags: ["query:uav-vision"]
score: 4.0
evidence: 面向陌生环境的视觉语言模型导航与场景理解记忆
tldr: 家庭服务机器人在陌生环境中的自适应导航需兼顾底层路径规划与高层场景理解，现有视觉语言模型零样本方法存在时空不连续与记忆结构混乱等问题。本文提出DORAEMON框架，模仿人类导航构建腹侧与背侧双流结构，并设计去中心化本体感知的可靠记忆机制。方法提升任务理解与导航成功率。该工作涉及视觉感知与导航，但面向室内服务机器人而非无人机。
source: ICLR-2026-Rejected-Public
selection_source: conference_retrieval
motivation: 零样本视觉语言模型导航存在时空不连续、记忆结构混乱和任务理解不足等问题。
method: 构建模仿人类导航的腹侧与背侧双流框架，结合去中心化本体感知与增强记忆。
result: 改善场景理解与记忆组织，提升陌生环境下的导航成功率。
conclusion: 为视觉语言模型导航提供认知启发式框架，但场景为室内服务机器人。
---

## Abstract
Adaptive navigation in unfamiliar environments is crucial for household service robots but remains challenging due to the need for both low-level path planning and high-level scene understanding. While recent vision-language model (VLM) based zero-shot approaches reduce dependence on prior maps and scene-specific training data, they face significant limitations: spatiotemporal discontinuity from discrete observations, unstructured memory representations, and insufficient task understanding leading to navigation failures. We propose DORAEMON (Decentralized Ontology-aware Reliable Agent with Enhanced Memory Oriented Navigation), a novel cognitive-inspired framework consisting of Ventral and Dorsal Streams that mimics human navigation capabilities. The Dorsal Stream implements the Hierarchical Semantic-Spatial Fusion and Topology Map to handle spatiotemporal discontinuities, while the Ventral Stream combines RAG-VLM and Policy-VLM to improve decision-making. Our approach also develops Nav-Ensurance to ensure navigation safety and efficiency. We evaluate DORAEMON on the HM3D, MP3D, and GOAT datasets, where it achieves state-of-the-art performance on both success rate (SR) and success weighted by path length (SPL) metrics, significantly outperforming existing methods. We also introduce a new evaluation metric (AORI) to assess navigation intelligence better. Comprehensive experiments demonstrate DORAEMON's effectiveness in zero-shot autonomous navigation without requiring prior map building or pre-training.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
面向陌生环境的视觉语言模型导航与场景理解记忆。

### 2. 核心内容
家庭服务机器人在陌生环境中的自适应导航需兼顾底层路径规划与高层场景理解，现有视觉语言模型零样本方法存在时空不连续与记忆结构混乱等问题。本文提出DORAEMON框架，模仿人类导航构建腹侧与背侧双流结构，并设计去中心化本体感知的可靠记忆机制。方法提升任务理解与导航成功率。该工作涉及视觉感知与导航，但面向室内服务机器人而非无人机。

### 3. 对应检索需求
visual perception and scene understanding for UAV autonomous navigation。

### 4. 来源与原文
- Source：ICLR-2026-Rejected-Public
- OpenReview：[https://openreview.net/forum?id=kg0sMk3Gua](https://openreview.net/forum?id=kg0sMk3Gua)
