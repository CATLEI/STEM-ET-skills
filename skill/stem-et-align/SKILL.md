---
name: stem-et-align
description: >-
  Align STEM HAADF tilt series for porous catalysts: drift, scan distortion,
  high-tilt failure, metal-NP hijacking (P1), shrinkage. Use before any
  reconstruction benchmark.
category: research
tags: [STEM, HAADF, alignment, AreTomo, IMOD, porous-catalyst]
---

# STEM-ET Alignment (porous catalysts)

## Overview

Produce a QC-gated aligned tilt series. **Default branch assumes supported metals (P1): suppress metals before correlating on the support/pores.**

Full scenario cards: `../_shared/references/haadf-reality-scenarios.md` (A1–A8, P1, P5, P6, P8).  
Checklist: `../_shared/assets/align_qc_checklist.md`.

## When to use

- Raw → aligned
- Residuals large, high-tilt fails, metals look aligned but pores do not

## When NOT

- Denoise-only on already aligned data (`stem-et-denoise`)
- Benchmarking methods on different align hashes

## Decision tree

1. Metals present? → **percentile-clip / mask metals**, then correlate (P1). QC on **support edges / pore lattice**.
2. Fiducials present and not confusable with catalyst metal (P8)? → IMOD fiducial; else marker-free (CC / AreTomo-like).
3. Scan shear / warped features (A2)? → orthogonal-pair distortion correction first; if unavailable, record `distortion=uncorrected`.
4. Agglomerate (P6)? → prefer isolated particle or local ROI.
5. Pre/post size or pore density change (A5/P5)? → write `shrinkage_pct`; if large, block absolute nm claims later.
6. WBP arcs (A6)? → refine tilt axis.
7. QC fail → exploratory recon only; **do not** enter `stem-et-recon-benchmark`.

## SOP

1. Load manifest from `stem-et-data-contract`.
2. Tag `align_scenario_ids` (e.g. `P1,A3`).
3. Build metal-suppressed copy if needed; keep mask artifact.
4. Align (tool of choice); export `data/aligned/{sample}_aligned.mrc` + angles.
5. Write `residuals.csv`, optional `dropped_tilts.txt`.
6. Fill align QC checklist; compute align artifact hash for benchmarks.

## QC / Done

- [ ] Checklist complete
- [ ] Support/pore residual accepted (not metal-only)
- [ ] `shrinkage_pct` recorded
- [ ] Outputs under `data/aligned/` + logs under `results/exp_XXX/`

## Failure modes

- P1 ignored → pore walls misaligned, metals look fine
- Dropped high tilts not logged → unfair method comparison
- Mixing distortion-corrected and raw frames
