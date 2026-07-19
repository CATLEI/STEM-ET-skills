# Porous-catalyst metrics (ET vs bulk)

## What ET is for
- Local 3D morphology of **pores** and **metal NPs** inside a particle.
- NP location (interior pore vs external surface), nearest-neighbor distances, accessibility hypotheses.

## What ET is not
- A drop-in replacement for **BET/BJH** pore-size distributions (ensemble, model-dependent).
- A drop-in replacement for **XRD** crystallite size.

## Required reports before absolute pore claims
1. `sensitivity_denoise.md` (P4)
2. `sensitivity_wedge.md` (P3)
3. `shrinkage_pct` and total dose (P5/A5)

## Suggested quant tables
| Table | Columns (minimum) |
|-------|-------------------|
| `quant_pores.csv` | id, equiv_diam_nm, diam_xy_nm, diam_xz_nm, anisotropy, volume_nm3, connected_component |
| `quant_metals.csv` | id, equiv_diam_nm, in_pore (0/1), nn_distance_nm, on_external_surface (0/1) |

## Segmentation channels
Always produce separate labels when metals are present: `pore`, `support`, `metal` (P2).
