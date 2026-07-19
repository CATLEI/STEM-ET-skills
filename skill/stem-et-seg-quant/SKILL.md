---
name: stem-et-seg-quant
description: >-
  Dual-channel segmentation and quantification for porous catalysts from STEM
  tomograms: pores, support, metals; pore size/connectivity; NP location and NN
  distances. Blocks absolute pore diameters without denoise and wedge sensitivity
  documents (P3/P4).
category: research
tags: [STEM, segmentation, porosity, catalyst, quantification]
---

# Segmentation & quantification (porous catalysts)

## Overview

Separate **pore / support / metal** (P2). Metrics guide: `../_shared/references/porous-catalyst-metrics.md`.

## When to use

- After a chosen reconstruction for analysis
- Comparing morphologies across methods (same preprocess)

## When NOT

- Missing `sensitivity_denoise.md` or `sensitivity_wedge.md` when stating absolute pore diameters
- Single global threshold for pore+metal

## SOP

1. Confirm preprocess + recon IDs and hashes.
2. Segment **metal** (high intensity) and **pores** (low intensity voids) with separate pipelines.
3. Separate internal pores vs exterior vacuum (pore-filling / particle mask).
4. Export:
   - `analysis/{sample}/masks/pore.*`
   - `analysis/{sample}/masks/metal.*`
   - `analysis/{sample}/masks/support.*`
   - `quant_pores.csv`, `quant_metals.csv`
5. Require or generate:
   - `sensitivity_denoise.md` (from denoise skill table)
   - `sensitivity_wedge.md` (xy vs xz diam, or simulated wedge)
6. Optional: correlate NP NN distances with stability hypotheses (literature pattern).

## QC / Done

- [ ] Three channels (or justified metal-free support-only study)
- [ ] Both sensitivity docs present for formal pore diameters
- [ ] Anisotropy reported (P3)
- [ ] Overlay figures saved

## Failure modes

- Thresholding metals into “pores”
- Publishing BET-equivalent claims from ET alone
- Ignoring bloom-inflated NP sizes (P7)

## Hard gate

If sensitivity docs are missing, agent must **refuse** definitive pore-diameter conclusions and only allow qualitative discussion or complete the docs first.
