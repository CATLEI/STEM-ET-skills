---
name: stem-et-data-contract
description: >-
  Data layout, naming, and metadata for STEM HAADF tilt series of porous
  catalysts. Use when ingesting raw data, creating a new experiment folder, or
  fixing path/convention mismatches before alignment.
category: research
tags: [STEM, HAADF, data-contract, MRC, porous-catalyst]
---

# STEM-ET Data Contract

## Overview

Single source of truth for paths and metadata so align / denoise / recon stay comparable.

## When to use

- Importing a new tilt series
- Starting `results/exp_XXX/`
- Sharing data between OpenScience and Cursor

## When NOT

- Changing algorithms only (use recon skills)

## Directory layout

```text
data/raw/           # immutable
data/aligned/
data/denoised/
reconstructions/
analysis/
results/exp_XXX/
configs/
```

**Forbidden:** overwrite files under `data/raw/`.

## Naming

- `{sample}_tilt.mrc` or `.tif` stack
- `{sample}.rawtlt` / `{sample}.tlt` angles (degrees)
- `{sample}_manifest.yaml`

## Manifest fields (required)

```yaml
sample_id: ""
support_type: ""          # e.g. SBA-15, MCM-41, zeolite, mesoporous_carbon
metal: ""                 # e.g. Pt, none
pore_scale_nm: null       # expected mesopore scale if known
pixel_size_nm: null
voltage_kV: null
detector: HAADF
detector_angles: ""       # inner/outer if known
tilt_range_deg: []        # [min, max]
tilt_step_deg: null
dose_per_frame: null
dose_units: ""            # e.g. e-/A^2
total_dose: null
isolation_level: ""       # isolated | agglomerate | unknown
has_orthogonal_scan_pair: false
fiducials: none | gold | other
angles_source: nominal | encoder
```

## SOP

1. Copy raw data into `data/raw/` only.
2. Write `{sample}_manifest.yaml` (template in `assets/manifest_template.yaml`).
3. Record pre-series 0° snapshot path for shrinkage (P5).
4. Hand off to `stem-et-align`.

## QC / Done

- [ ] Raw untouched
- [ ] Manifest complete for fields above
- [ ] `results/exp_XXX/` created with `notes.md`

## Failure modes

- Missing pixel size → all nm metrics invalid
- Fiducials not declared when Au catalyst present → P8 confusion
