---
title: 'State-to-Latent Alignment for Closed-Loop Post-Training of End-to-End Driving Policies'
authors: [me, Abi Rahman Syamil, Joonhee Lim, Yongjae Lee, Dongsuk Kum]
date: '2026-11-01'
publication_types: ['paper-conference']
publication:
  name: "Korean Society of Automotive Engineers (KSAE) 2026 Fall Conference"
  short_name: "KSAE 2026"
summary: A post-training framework that repurposes state-to-latent alignment for closed-loop recovery training without 3DGS simulation.
featured: true
teaser: Closed-loop post-training of an end-to-end planner through state-to-latent alignment, with no 3DGS rendering. NAVSIM v2 navhard EPDMS 23.2 → 25.9 from only 17.8k closed-loop samples.
links:
  - type: pdf
    url: /publications/state-to-latent/paper.pdf
  - type: custom
    label: Proceedings
    url: https://drive.google.com/drive/folders/1uEIpXlKuWwrsonvVkFn9bvOQqvp77n0P?usp=drive_link
image:
  caption: 'Closed-loop post-training of the planning decoder via state-to-latent alignment in the nuPlan state simulator.'
abstract: >-
  End-to-end autonomous driving policies trained from human demonstrations remain vulnerable to covariate
  shift during closed-loop deployment, where small errors can lead to poorly represented states. Recent
  image-based simulation approaches address this through photorealistic reconstruction, but introduce
  substantial computational overhead. We repurpose an existing state-to-latent alignment mechanism for
  closed-loop post-training of a pretrained E2E planner. The policy interacts with a reactive state-based
  simulator, where expert supervision is selectively applied to low-quality trajectories, while human
  demonstrations are retained to limit behavioral drift. On NAVSIM v2 navhard test set, our method improves
  the LTF baseline from 23.2 to 25.9 EPDMS and performs within 0.1 points of LTF trained with the 65k-frame
  SimScale subset, while using only 17.8k additional closed-loop samples and updating only the planning
  decoder. These results demonstrate an efficient approach to improving recovery behavior under covariate shift.
---

> **Key Result:** Repurposing state-to-latent alignment for closed-loop recovery improves Latent TransFuser (LTF) on **NAVSIM v2 navhard** from **23.2 → 25.9 EPDMS (+2.7)** — matching 65k-frame 3DGS SimScale (**26.0**) within **0.1 EPDMS** using only **17.8k** state-simulator samples, **no 3DGS rendering**, and **decoder-only** updates.

## Motivation: Closed-Loop Recovery Without Image Rendering

End-to-end (E2E) driving policies trained by imitation on logged human demonstrations suffer from **covariate shift** in closed loop: small compounding errors push the ego vehicle into off-nominal states rarely seen in open-loop training data, where predictions degrade further.

Recent methods tackle this by perturbing logged trajectories and reconstructing novel camera views via **3D Gaussian Splatting (3DGS)** (e.g., SimScale, HUGSIM, RAD). While effective, per-scene 3DGS reconstruction carries heavy storage and rendering overhead. In contrast, a **state-based simulator** such as `nuPlan` runs fast, reactive multi-agent closed-loop rollouts, but outputs structured BEV map/agent states rather than images compatible with a pretrained camera encoder.

Our core idea is to **generate out-of-distribution recovery supervision directly in the planner's latent space**: a frozen **State-to-Latent Transformer** bridges structured simulator states into the pretrained E2E encoder's latent space, allowing the planning decoder to learn closed-loop recovery without synthesizing a single image.

## Three-Stage Methodology

### Stage 1: Baseline Pre-Training & State-to-Latent Alignment

First, we pre-train a camera-only **Latent TransFuser (LTF)** baseline (image encoder + GRU planning decoder) on real-world NAVSIM `navtrain` demonstrations (~103k frames). Next, following SynAD, we freeze the image encoder and train a **State-to-Latent Transformer** to map structured BEV map states from the same scenes into the encoder's `64 × 8 × 8` latent representation.

{{< media-grid class="media-grid--single" >}}
{{< tile src="stage1-pretrain.png" fit="contain" caption="Stage 1: Pre-training the image encoder and planning decoder on real driving data (left), followed by training the State-to-Latent Transformer to match frozen encoder latents from BEV map states (right)." >}}
{{< /media-grid >}}

### Stage 2: Closed-Loop OOD Sample Collection

The frozen State-to-Latent Transformer and pretrained planning decoder roll out closed-loop in the reactive `nuPlan` simulator (receding-horizon 1-step execution with IDM-reactive surrounding traffic). Whenever the predicted trajectory scores **EPDMS < 0.8**, we query **PDM-Closed** as a state expert planner to record a corrective trajectory `(map state, expert label)`, yielding **17.8k** recovery samples.

{{< media-grid class="media-grid--single" >}}
{{< tile src="stage2-collection.png" fit="contain" caption="Stage 2: Closed-loop rollout in the nuPlan simulator with selective EPDMS < 0.8 filtering and PDM-Closed expert labeling." >}}
{{< /media-grid >}}

### Stage 3: Joint Decoder-Only Post-Training

Keeping both the image encoder and the State-to-Latent Transformer frozen, we fine-tune **only the planning decoder** jointly on the 17.8k simulated recovery samples (<i>L</i><sub>CL</sub>) and real-world human demonstrations (<i>L</i><sub>IL</sub>), improving recovery under covariate shift while preventing behavioral drift.

{{< media-grid class="media-grid--single" >}}
{{< tile src="stage3-posttrain.png" fit="contain" caption="Stage 3: Joint decoder-only post-training on simulated recovery states (top branch) and real-world human demonstrations (bottom branch)." >}}
{{< /media-grid >}}

## Quantitative Results on NAVSIM v2 navhard

### Efficiency vs. Performance

{{< media-grid class="media-grid--table" >}}
{{< tile src="table_efficiency.png" fit="contain" caption="Comparison against 3DGS-based SimScale post-training: our approach matches SimScale within 0.1 EPDMS using 3.6× fewer extra samples, zero image synthesis, and decoder-only updates." >}}
{{< /media-grid >}}

### Full Metric Breakdown (navhard Stage 1 & Stage 2)

{{< media-grid class="media-grid--table" >}}
{{< tile src="table_navhard.png" fit="contain" caption="Table 1: Planning performance on NAVSIM v2 navhard (Stage 1 and Stage 2). Parentheses show EPDMS gain over the LTF baseline." >}}
{{< /media-grid >}}

## Key Takeaways & Limitations

- **Takeaway:** Closed-loop recovery does not strictly require expensive photorealistic image rendering; structured state simulation bridged via latent alignment recovers nearly the entire SimScale gain (`25.9` vs `26.0`) with **3.6× fewer** additional samples and frozen perception.
- **Limitation:** Because 2D BEV simulator states do not capture image-space variations such as lighting changes, occlusions, or sensor artifacts, state-to-latent post-training strengthens **planning recovery** rather than **perception robustness** — making generative/3DGS simulation complementary for visual OOD generalization.

## Citation

```bibtex
@inproceedings{kassymbekov2026statetolatent,
  title={State-to-Latent Alignment for Closed-Loop Post-Training of End-to-End Driving Policies},
  author={Kassymbekov, Saparkhan and Syamil, Abi Rahman and Lim, Joonhee and Lee, Yongjae and Kum, Dongsuk},
  booktitle={Korean Society of Automotive Engineers (KSAE) Fall Conference},
  year={2026}
}
```
