---
name: stem-et-recon-dl
description: >-
  Deep learning reconstruction or post-processing for STEM HAADF tomography of
  porous catalysts (IsoNet, DeepDeWedge, INR, custom). Use after classical
  baselines; must declare effects on mesopores, metals, and missing wedge.
category: research
tags: [STEM, deep-learning, IsoNet, DeepDeWedge, missing-wedge]
---

# Deep learning reconstruction / post-process

## Overview

Paths:

- **A:** classical recon → denoise → IsoNet-like wedge fill  
- **B:** joint denoise+wedge (DeepDeWedge-like)  
- **C:** custom / INR / project methods (e.g. local `STEM-RGS`, `UsiNet`)

Must ablate and never skip WBP/SIRT baselines (`stem-et-recon-benchmark`).

## When to use

- Improving isotropy / SNR after classical recon
- Testing a new network on porous catalysts

## When NOT

- No classical baseline yet
- No P4/P3 sensitivity plan when claiming pore metrics

## SOP

1. State path A/B/C and training paradigm (self-supervised vs needs GT).
2. Declare whether method fills missing wedge, denoises, or both.
3. Train/infer; save weights path + config under `results/exp_XXX/`.
4. Export volume to `reconstructions/{sample}/{dl_method}/`.
5. For pores: run or schedule sensitivity (denoise strength, wedge) before quant.
6. Compare via `stem-et-recon-benchmark` on **same** preprocess hash.

## QC / Done

- [ ] Classical baseline exists on same input
- [ ] Method class + wedge/denoise flags in `recon_log.md`
- [ ] No SOTA claim without metrics table
- [ ] Hallucination check vs undenoised classical on pore walls

## Failure modes

- Pretty slices, closed mesopores
- Wedge “filled” with invented density
- Hyperparameter fishing without fixed eval protocol
