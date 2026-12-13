---
title: 'NavMax: Exact GPU Scoring and Simulation for NAVSIM'
summary: Exact double-precision GPU implementation of the NAVSIM-v2 simulator and EPDMS scorer. Matches the official CPU evaluator to floating-point round-off across all 12,146 navtest scenes and cuts DICE training scoring time from 80.6 h (64-core CPU) to 7.1 h (4 GPUs, 11.4× speedup).
date: 2026-12-10
tags:
  - Autonomous Driving
  - GPU Computing
  - Simulation
  - Reinforcement Learning
links:
  - type: code
    url: https://github.com/saparkhan99/NavMax
  - type: custom
    label: DICE Project Page
    url: https://saparkhan99.github.io/dice-project/
image:
  caption: 'NavMax architecture vs. the CPU NAVSIM evaluator (left) and measured scoring time per scene (right).'
---

**NavMax** is an exact, double-precision GPU implementation of the NAVSIM-v2 trajectory simulation and EPDMS scoring pipeline. It replaces CPU-bound, per-scene pickled evaluation with batched tensor operations on CUDA, making online reward computation and large-scale scorer label generation practical during policy training.

- **DICE training speedup:** Cuts joint scoring time across DICE's training (512 scenes × 705 trajectories over 2,010 steps) from **80.6 hours** on 64 CPU cores (`144.4 s/step`) down to **7.1 hours** on 4 GPUs (`12.7 s/step`, **11.4× faster**).
- **Zero-approximation parity:** Reproduces the official NAVSIM-v2 evaluator step by step in `float64` across all **12,146 `navtest` scenes** with zero metric disagreements on NC, DAC, DDC, TLC, TTC, LK, HC, and EC.
- **AlpaSim Closed-Loop Challenge:** A separate adaptation of NavMax also helped accelerate training for KAIST AXE Lab's Innovation Award-winning entry in the 2026 NVIDIA AlpaSim E2E Closed-Loop Challenge (more details coming soon).

## Exact Simulation & Metrics

NavMax executes the official NAVSIM-v2 pipeline in double precision without rasterization, distance fields, or learned approximations:

1. **Closed-loop tracking:** Eight predicted ego poses are interpolated to 41 simulation states, tracked by the same LQR controller, and propagated with the same kinematic bicycle model as the reference simulator, while other agents follow their logged trajectories.
2. **Exact geometry:** Map polygons, agent bounding boxes, and lane centerlines are read losslessly from NAVSIM's metric cache.
3. **Full EPDMS scoring:** Computes all nine metrics — **NC** (with at-fault classification), **DAC**, **DDC**, **TLC**, **EP**, **TTC**, **LK**, **HC**, and **EC** — along with the human-behavior filter and aggregate EPDMS scores.

## Parity vs. Official Evaluator

Evaluated on all **12,146 `navtest` scenes** (and verified further on 1,024 scenes with 128 candidates each), NavMax matches the official CPU evaluator to floating-point round-off (`EPDMS*` denotes EPDMS without the human-behavior filter):

| Metric | Official Evaluator | NavMax (GPU) |
| :--- | :---: | :---: |
| **EPDMS\*** | 81.328616 | 81.328617 |
| **EPDMS** | 84.708735 | 84.708737 |
| **Scenes differing (NC, DAC, DDC, TLC, TTC, LK, HC, EC)** | — | 0 scenes |
| **Largest EP difference** | — | 7.0 × 10<sup>−7</sup> |

## Speed & Scaling

Measured per-scene scoring time (ms) as a function of candidates per scene on `navtest`, and total scoring time for DICE's training timed jointly (`512 scenes × 705 trajectories` per step, `2,010 steps`; *all edges* disables the banded map check):

| Setup | 128 cand. | 512 cand. | 705 cand. | 1,024 cand. | Joint Step | Joint Training |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **CPU, 64 cores** | 38 ms | 137 ms | 303 ms | 417 ms | 144.4 s | 80.6 h |
| **1 GPU, all edges** | 106 ms | 348 ms | 447 ms | 630 ms | 231.0 s | 129.0 h |
| **1 GPU** | 42 ms | 77 ms | 97 ms | 126 ms | 50.9 s | 28.4 h |
| **4 GPUs** | **11 ms** | **20 ms** | **25 ms** | **34 ms** | **12.7 s** | **7.1 h** |

## What Makes NavMax Fast

Four design choices eliminate the CPU bottlenecks while keeping the outputs bit-identical on discrete metrics:

1. **Pre-packed GPU scene data:** Converts compressed per-scene metric-cache files into lossless tensor records once (~150 GiB for `navtrain`) and keeps them in GPU memory, eliminating repeated decompression and unpickling.
2. **1 m banded map check:** Point-in-polygon ray casting for drivable-area compliance only needs map edges whose vertical span covers the query point's height. Pre-sorting edges into 1 m horizontal bands cuts 1-GPU scoring at 705 candidates from `447 ms` to `97 ms` per scene with a bit-identical result.
3. **Zero-communication multi-GPU scaling:** Scenes in a batch are independent, so scaling from 1 GPU to 4 GPUs cuts a training step linearly from `50.9 s` to `12.7 s`.
4. **All candidates and timesteps at once:** Vectorizing across every candidate and timestep saturates GPU cores; going from 128 to 1,024 candidates per scene increases 1-GPU time from `42 ms` to `126 ms` (3×), compared to `38 ms` to `417 ms` (11×) on 64 CPU cores.
