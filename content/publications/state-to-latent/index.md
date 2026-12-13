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
  - type: slides
    url: /publications/state-to-latent/slides.pptx
image:
  caption: 'Closed-loop post-training of the planning decoder in the nuPlan state simulator.'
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
