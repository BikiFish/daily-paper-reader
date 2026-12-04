---
title: "LLM-Navi: Navigating Motion Agents in Cluttered and Dynamic Environments via LLM reasoning"
title_zh: LLM-Navi：通过大语言模型推理在杂乱动态环境中导航运动智能体
authors: "Yubo Zhao, Qi Wu, Yifan Wang, Yu-Wing Tai, Chi-Keung Tang"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=lA7V3EqWmA"
tags: ["query:uav-vision"]
score: 4.0
evidence: 基于LLM推理的动态避障与闭环重规划自主导航
tldr: 现有基于LLM的导航研究多局限于静态简单场景与有限动作空间，难以应对真实动态环境。本文提出LLM-Navi框架，将环境布局、动态智能体及其轨迹统一编码为token，从而零样本激发LLM的空间推理能力。方法支持多智能体协同、动态避障与闭环重规划，并在多样智能体与任务上展现泛化性。该工作面向地面导航场景，与空中视觉导航任务存在设定差异。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 已有LLM导航研究局限于静态简单场景和有限动作，缺乏真实动态环境下的空间推理能力。
method: 将环境、动态智能体及其轨迹统一编码为token，零样本调用LLM进行空间推理与重规划。
result: 支持多智能体协同、动态避障和闭环重规划，并在多种任务与智能体上展现泛化。
conclusion: 展示LLM零样本推理用于复杂导航的潜力，但主要面向地面而非空中场景。
---

## Abstract
We introduce **LLM-Navi**, a novel  large language model-based (LLMs) framework for autonomous navigation in dynamic and cluttered environments. Unlike prior studies constraining LLMs to simplistic, static settings with limited movement options, LLM-Navi enables robust spatial reasoning in realistic, multi-agent scenarios, achieved by uniformly encoding the environments (e.g., real-world floorplans), dynamic agents, and their trajectories as *tokens*. In doing so, we unlock the zero-shot spatial reasoning capabilities inherent in LLMs without requiring retraining or fine-tuning. LLM-Navi supports multi-agent coordination, dynamic obstacle avoidance, and closed-loop replanning, demonstrating generalization across diverse agents, tasks, and environments through text-based interactions. Our experiments show that LLMs can autonomously generate collision-free trajectories, adapt to dynamic changes, and resolve multi-agent conflicts in real time. We extend this framework to humanoid motion generation, showcasing its potential for real-world applications in robotics and human-robot interaction.  This work thus establishes a first foundation for integrating LLMs into embodied spatial reasoning tasks, offering a scalable and semantically grounded alternative to traditional methods.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
基于LLM推理的动态避障与闭环重规划自主导航。

### 2. 核心内容
现有基于LLM的导航研究多局限于静态简单场景与有限动作空间，难以应对真实动态环境。本文提出LLM-Navi框架，将环境布局、动态智能体及其轨迹统一编码为token，从而零样本激发LLM的空间推理能力。方法支持多智能体协同、动态避障与闭环重规划，并在多样智能体与任务上展现泛化性。该工作面向地面导航场景，与空中视觉导航任务存在设定差异。

### 3. 对应检索需求
vision-based obstacle avoidance for UAV navigation。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=lA7V3EqWmA](https://openreview.net/forum?id=lA7V3EqWmA)
