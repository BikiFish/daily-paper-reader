---
title: Learning to Fly Camera Drones by Watching Internet Videos
title_zh: 通过观看互联网视频学习操控相机无人机
authors: "Yunzhong Hou, Liang Zheng, Philip Torr"
date: 2026
publication_date: 2026
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
pdf: "https://openreview.net/pdf?id=3FXyvGirHj"
tags: ["query:uav-vision"]
score: 8.0
evidence: 基于视觉三维位姿轨迹从视频学习相机无人机自主飞行
tldr: 相机无人机的自动拍摄控制缺乏明确奖励函数，使强化学习难以适用。作者提出模仿学习流程，从互联网视频中利用重建的三维相机位姿估计无人机轨迹，并设计基于轨迹平滑度的可扩展过滤方案。经筛选后得到9.9万条高质量轨迹用于训练控制策略。该工作为无遥操作数据条件下的无人机视觉自主飞行提供了新思路。
source: ICLR-2026-Public
selection_source: conference_retrieval
motivation: 相机无人机自动拍摄缺乏公认奖励函数，强化学习不适用且缺少遥操作飞行数据。
method: 提出模仿学习流程，从网络视频重建三维相机位姿估计无人机轨迹，并按平滑度过滤数据。
result: 过滤四分之三以上原始数据后获得9.9万条高质量轨迹，用于学习无人机控制策略。
conclusion: 展示了无需控制器输入与飞行日志即可从视频学习相机无人机自主飞行的可行性。
---

## Abstract
Camera drones offer unique perspectives and dynamic motions, yet automating their control for drone videography remains an open question. Unlike navigation or racing, there is no well-accepted reward function for human viewing experiences, making reinforcement learning approaches ill-suited. Therefore, we propose an imitation learning pipeline that learns from Internet videos by mimicking expert operations. In the absence of teleoperation data such as controller inputs and flight logs, we use reconstructed 3D camera poses to estimate camera drone trajectories. Importantly, to ensure data quality, we develop a scalable filtering scheme based on trajectory smoothness. After discarding more than three quarters of processed data, we produce 99k high-quality trajectories, making it the largest camera drone motion dataset. To evaluate this new task, we introduce an interactive evaluation environment with 38 natural scenes and 7 real city scans, and benchmark metrics at both the instance and dataset levels. As a minor contribution, we present a strong baseline named DVGFormer. Despite architectural simplicity, the proposed approach can reproduce complex cinematic behaviors such as obstacle‑aware weaving, scenic reveals, and orbiting shots, verifying the effectiveness of the proposed imitation learning formulation. Data and code are available.

---

## 论文详细总结（自动生成）

### 1. 检索相关性
基于视觉三维位姿轨迹从视频学习相机无人机自主飞行。

### 2. 核心内容
相机无人机的自动拍摄控制缺乏明确奖励函数，使强化学习难以适用。作者提出模仿学习流程，从互联网视频中利用重建的三维相机位姿估计无人机轨迹，并设计基于轨迹平滑度的可扩展过滤方案。经筛选后得到9.9万条高质量轨迹用于训练控制策略。该工作为无遥操作数据条件下的无人机视觉自主飞行提供了新思路。

### 3. 对应检索需求
vision-based navigation for aerial robots using camera imagery。

### 4. 来源与原文
- Source：ICLR-2026-Public
- OpenReview：[https://openreview.net/forum?id=3FXyvGirHj](https://openreview.net/forum?id=3FXyvGirHj)
