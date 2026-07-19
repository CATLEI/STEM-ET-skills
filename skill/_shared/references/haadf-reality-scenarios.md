# STEM HAADF-ET Reality Scenarios

Domain default: **porous supports** (MCM-41, SBA-15, zeolites, mesoporous carbon) and **supported metal catalysts** (Pt/Pd/Au/Ru…).

Use these IDs in experiment logs: `align_scenario_ids`, `denoise_scenario_ids`.

---

## A — Alignment

### A1 Stage / sample drift
- **Symptoms:** ROI translates between tilts; FOV crawls at high mag.
- **Cause:** eucentric error, thermal drift, charging, membrane motion.
- **Actions:** tracking during acquisition; post cross-correlation / feature match; faster low-dose series.
- **QC:** smooth adjacent-tilt displacement curve; flag jump frames.
- **Done:** `residuals.csv` with per-tilt shifts.

### A2 STEM scan distortion (intra-frame)
- **Symptoms:** sheared/warped lattice or edges; streaking in reconstruction.
- **Cause:** raster probe position error (STEM-specific).
- **Actions:** orthogonal scan-pair distortion correction before tilt alignment.
- **Forbidden:** mix “distortion-corrected” and “raw” stacks in one benchmark.
- **QC:** straighten edges/lattice; visualize distortion field.

### A3 High-tilt alignment failure
- **Symptoms:** fail above ~±50–60°; dark thick projections.
- **Cause:** path length ↑, SNR ↓, fiducial shadowing.
- **Actions:** predict/fill fiducial gaps; local/multiscale align; drop or down-weight extreme tilts.
- **Done:** `dropped_tilts.txt`.

### A4 Thick specimen / feature pile-up
- **Symptoms:** flat contrast; marker-free fails; small fiducials vanish.
- **Actions:** ClusterAlign-style chains; isolated particle; lower mag.
- **QC:** fraction of tilt range with tracked landmarks.

### A5 Dose-induced shrinkage / deformation
- **Symptoms:** projected area change; pores collapse mid-series.
- **Actions:** record pre/post 0°; non-rigid if needed; reduce dose/time.
- **QC:** `shrinkage_pct` in acquisition log; above threshold → qualitative only.
- **Forbidden:** absolute nm pore claims without shrinkage record.

### A6 Bad tilt-axis estimate
- **Symptoms:** smearing/arcs in WBP/SIRT.
- **Actions:** tilt-axis refinement from trial reconstructions.
- **QC:** clear minimum in axis-search residual curve.

### A7 Angle error / backlash
- **Symptoms:** geometry inconsistent with nominal tilts.
- **Actions:** use encoder angles if available; note uncertainty.
- **Done:** `angles_source` in manifest.

### A8 Bright-feature hijack (general)
- **Symptoms:** correlation locks on brightest spots; support misaligned.
- **Actions:** intensity clip / mask before correlate; check support edges.
- **See also:** P1 for catalysts.

---

## D — Denoising

### D1 Low-dose Poisson noise
- **Actions:** projection-domain or joint recon+denoise; keep raw stack; log dose/px.
- **QC:** edge profiles preserved; do not report SNR alone.

### D2 High-tilt noisier than low-tilt
- **Actions:** angle-adaptive denoise strength; down-weight high tilts in recon.
- **QC:** noise vs tilt curve.

### D3 Scan stripes / jump lines
- **Actions:** fix distortion/stripes **before** learned denoise; notch filter if needed.
- **Forbidden:** train denoise network on uncorrected stripes.

### D4 No odd/even pairs (typical HAADF-STEM)
- **Actions:** multi-frame STEM; N2V; unpaired methods; INR joint; **never claim cryoCARE default**.
- **QC:** compare to undenoised WBP/SIRT; watch hallucinations.

### D5 Over-smoothing (plastic look)
- **Actions:** light denoise for quant; sensitivity grid on pore metrics; dual figures for papers.
- **Hard gate for pores:** see P4.

### D6 Metal dynamic range
- **Actions:** percentile clip; evaluate metal ROI and support ROI separately.

### D7 Denoise entangled with missing wedge
- **Actions:** ablate denoise-only / wedge-only / joint; wedge sensitivity before pore claims.

---

## P — Porous catalysts (priority)

### P1 Metal NP hijacks alignment
- **Cause:** Z-contrast NP ≫ silica walls.
- **Actions:** mask/clip metals → align on support or pore lattice; optional cosine-stretch + CC (classic catalyst workflow).
- **Forbidden:** QC only on metal peaks.
- **Done:** `metal_mask_used_for_align.flag`.

### P2 Weak support vs strong metal (dual goals)
- **Actions:** dual-channel pipeline — align on metal-suppressed copy; segment pores and metals with **different** thresholds/filters.
- **Forbidden:** one global threshold for pore+metal.

### P3 Missing wedge elongates pores
- **Actions:** report anisotropy (xy vs xz diameter); wedge-angle sensitivity; optional DART/TVM fidelity check.
- **Forbidden:** ET pore size = BET truth without caveat.

### P4 Over-denoise erases mesopores
- **Hard gate:** no `sensitivity_denoise.md` → no formal pore diameters in `seg-quant`.
- **Actions:** light denoise default; strength × pore_metrics table.

### P5 Pore collapse / NP sintering under dose
- **Actions:** pre/post 0°; dose budget; fast tilt protocol.
- **Forbidden:** compare method pore metrics across series with unrecorded shrinkage.

### P6 Agglomerate overlap
- **Actions:** isolated particle; thickness limit; subvolume; `isolation_level` in manifest.

### P7 Metal bloom / contrast inversion
- **Actions:** robust sizing; do not align on single bloom; mark nonlinear-suspect regions.

### P8 Fiducial gold confusable with catalytic Au/Pt
- **Actions:** prefer marker-free; filter fiducials by size/location; store separate lists.
