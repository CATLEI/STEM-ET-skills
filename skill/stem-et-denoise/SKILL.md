---
name: stem-et-denoise
description: >-
  Denoise STEM HAADF tilt series or tomograms for porous catalysts with a
  pore-protecting policy (P4). Use when SNR is low, stripes exist, or before
  quantitative mesopore analysis. Not cryoCARE-by-default (often no odd/even).
category: research
tags: [STEM, HAADF, denoising, Noise2Void, porous-catalyst]
---

# STEM-ET Denoising (pore-protecting)

## Overview

Denoise without erasing 2–10 nm mesopores. Prefer **light** denoise for quant; strong denoise only for display with dual reporting.

Scenarios: `../_shared/references/haadf-reality-scenarios.md` (D1–D7, P4, P7).  
Sensitivity template: `../_shared/assets/denoise_sensitivity_table.md`.

## When to use

- Low-dose Poisson noise (D1)
- Preparing dual-channel segmentation
- Choosing denoise strength for pore metrics

## When NOT

- Stripes/distortion uncorrected (D3) → fix align first
- Using as substitute for missing-wedge correction alone (D7)

## Decision tree

1. Distortion/stripes pending? → return to `stem-et-align`.
2. Quantitative pores? → light denoise + **mandatory** sensitivity table (P4). No table → block formal `seg-quant` diameters.
3. Display-only metal dispersion? → stronger denoise allowed; pore numbers must not be published alone.
4. Odd/even pairs available? → N2N/cryoCARE-like; else N2V / multi-frame / INR / unpaired (D4). Label method class in notes.
5. Joint with wedge filling? → ablate denoise-only / wedge-only / joint (D7).

## SOP

1. Start from QC-passed `data/aligned/`.
2. Set `denoise_scenario_ids` (e.g. `D1,P4`).
3. Run strength grid: `none | light | medium | strong` → fill sensitivity table on **pore metrics**.
4. Choose strength; write `data/denoised/{sample}_denoise-{id}.mrc`.
5. Keep undenoised aligned stack immutable for baselines.

## QC / Done

- [ ] Sensitivity table filled for pore task
- [ ] Edge/pore-wall profiles inspected
- [ ] Method class recorded (paired N2N vs unpaired vs INR)
- [ ] Artifact hash for benchmark

## Failure modes

- Strong denoise closes mesopores → false “dense” support
- Network learns scan stripes as texture
- Reporting SNR↑ while pore counts collapse
