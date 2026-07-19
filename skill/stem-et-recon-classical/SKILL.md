---
name: stem-et-recon-classical
description: >-
  Classical STEM tomography reconstruction for porous catalysts: WBP, SIRT,
  SART, optional DART/TVM. Use after QC-aligned (optional denoise) stacks for
  baselines before deep learning.
category: research
tags: [STEM, WBP, SIRT, SART, DART, tomography]
---

# Classical reconstruction

## Overview

Fast, interpretable baselines. Map to CT: WBP≈FBP, SIRT/SART≈iterative/MBIR-like. Optional DART/TVM for discrete pore/support labels (fidelity studies on mesoporous carbon).

See `../_shared/references/algorithm-map.md`.

## When to use

- Always before claiming DL superiority
- Debugging geometry (tilt axis) via WBP

## When NOT

- Raw unaaligned data
- Replacing dual-channel segmentation logic

## SOP

1. Input: `data/aligned/` (+ optional chosen denoise); record preprocess hash.
2. Run **WBP** (quick).
3. Run **SIRT** or **SART** with documented iterations (log in `configs/`).
4. Optional: DART/TVM if discrete materials prior fits.
5. Save under `reconstructions/{sample}/{method}/`.
6. Central slices + timing/VRAM notes for benchmark.

## Suggested defaults (edit for your lab)

| Method | Notes |
|--------|-------|
| WBP | Default analytic; sensitive to noise & wedge |
| SIRT | e.g. 20–50 iter; too many → oversmooth pores |
| SART | AreTomo-style subset params if used |

## QC / Done

- [ ] Preprocess hash logged
- [ ] Volumes + `recon_log.md` (params, time)
- [ ] Visual check for tilt-axis arcs (else return to align A6)

## Failure modes

- Excess iterations erase mesopores (like P4)
- Comparing SIRT on denoised vs WBP on raw
