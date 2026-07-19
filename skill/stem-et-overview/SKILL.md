---
name: stem-et-overview
description: >-
  Router for STEM HAADF electron tomography of porous materials and supported
  metal catalysts. Use when starting a tilt-series experiment, triageing
  alignment/denoising failures, or choosing which stem-et-* skill to load.
category: research
tags: [STEM, HAADF, tomography, porous-catalyst, overview]
---

# STEM HAADF-ET Overview (porous catalysts)

## Overview

End-to-end map for **porous supports + metal NPs** imaged by STEM HAADF tomography: data contract → align → denoise → classical/DL recon → fair benchmark → segment & quantify.

**OpenScience:** run scenario triage and experiments. **Cursor:** implement CLIs and models.

Shared refs: `../_shared/references/haadf-reality-scenarios.md`, `algorithm-map.md`, `porous-catalyst-metrics.md`.

## When to use

- New sample / new session on porous catalyst ET
- “Something looks wrong” before guessing algorithms
- Planning a fair WBP/SIRT vs DL comparison

## When NOT

- Pure SPA cryo-EM single-particle (wrong domain)
- Bulk BET-only analysis with no tilt series

## Scenario → skill routing

| Symptom / goal | Load |
|----------------|------|
| Directory / metadata / naming | `stem-et-data-contract` |
| Drift, high-tilt fail, metal hijack align (P1) | `stem-et-align` |
| Noise, stripes, protect mesopores (P4) | `stem-et-denoise` |
| WBP / SIRT / SART / DART | `stem-et-recon-classical` |
| IsoNet / DeepDeWedge / custom DL | `stem-et-recon-dl` |
| Method comparison table | `stem-et-recon-benchmark` |
| Pore + metal dual-channel quant | `stem-et-seg-quant` |

## SOP

1. Confirm domain defaults (porous + HAADF + usually no odd/even pairs).
2. Fill manifest via `stem-et-data-contract`.
3. Triage with A/D/P IDs from shared scenarios.
4. Align (P1 metal-suppress if metals present) → optional denoise (P4 gate) → recon → benchmark → seg-quant.
5. Never publish absolute pore diameters without `sensitivity_denoise.md` + `sensitivity_wedge.md`.

## QC / Done

- [ ] Scenario IDs chosen and written to `results/exp_XXX/notes.md`
- [ ] Next skill named explicitly in the session

## Failure modes

- Jumping to DL recon before align QC → invalidate benchmark
- Treating BET and ET pore sizes as identical → misleading claim
