---
title: 'AXE: AlpaSim E2E Closed-Loop Challenge 2026'
summary: KAIST AXE Lab won the Innovation Award in the Physical AI AV track of the 2026 AlpaSim End-to-End closed-loop driving challenge.
date: 2026-12-11
tags:
  - Autonomous Driving
  - End-to-End Planning
links:
  - type: custom
    label: Challenge results
    url: https://nvidia-alpasime2eclosedloopchallenge2026.hf.space/
  - type: custom
    label: Technical report
    url: https://arxiv.org/abs/2611.30511
image:
  caption: 'Innovation Award certificate, 2026 AlpaSim End-to-End Challenge, Physical AI Track'
---

I was part of the **KAIST AXE Lab** team that received the **Innovation Award** in the Physical AI AV track (PAI-AV) of the **2026 AlpaSim End-to-End Closed-Loop Challenge**. The results were shared at the NeurIPS 2026 World Models in Physical AI Workshop.

Our approach is an end-to-end driving pipeline with five stages, covering:
- data curation
- HD-map auto-labelling
- imitation learning
- simulator-based reinforcement learning

For safety in closed loop, the planner is **selection-based**. It scores a fixed vocabulary of trajectory candidates for collision, drivable-area compliance and progress. Object detection and BEV segmentation filter out candidates likely to collide or leave the road. The planner then executes the best candidate that passes the filter.

The model was trained on NVIDIA NuRec and the NVIDIA PAI-AV dataset. Details are in the [technical report](https://arxiv.org/abs/2611.30511).
