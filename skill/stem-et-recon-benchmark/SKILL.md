---
name: stem-et-recon-benchmark
description: >-
  Fair comparison of classical and DL tomography methods on porous catalysts.
  Use when building results tables for WBP/SIRT vs deep learning under identical
  preprocess hashes, with pore/metal task metrics and cost.
category: research
tags: [STEM, benchmark, ablation, evaluation, porous-catalyst]
---

# Reconstruction benchmark (fair compare)

## Overview

One preprocess → many methods → one metrics table. Checklist: `../_shared/assets/fair_compare_checklist.md`.

## When to use

- Paper/thesis method comparison
- Ablations (denoise on/off, wedge module on/off)

## When NOT

- Different align/denoise versions per method
- Visual-only judging

## Required metadata per row

`method`, `preprocess_hash`, `align_scenario_ids`, `denoise_scenario_ids`, `dose`, `shrinkage_pct`, `support_type`, `metal`, `time_s`, `vram_gb`

## Metrics layers

1. **Geometry / fidelity** (phantom if any): RMSE, SSIM  
2. **Task — pores:** mean diam, anisotropy, porosity, connectivity  
3. **Task — metals:** size, in-pore fraction, NN distance  
4. **Artifacts:** qualitative wedge elongation note  
5. **Cost:** wall time, peak GPU memory  

## SOP

1. Freeze aligned (±denoise) artifact; record hash.
2. Run all methods into `reconstructions/...`.
3. Same crop for figures.
4. Fill `results/exp_XXX/metrics.csv` + `ablation_table.md`.
5. Attach fair-compare checklist.

## QC / Done

- [ ] Checklist complete
- [ ] At least WBP + one iterative + optional DL
- [ ] Pore claims linked to sensitivity docs if published

## Failure modes

- Hidden preprocess changes
- Reporting only DL “beauty shots”
