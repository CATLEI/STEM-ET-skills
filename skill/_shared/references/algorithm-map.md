# Algorithm map: cryo-ET ↔ CT ↔ STEM HAADF (porous catalysts)

| Stage | cryo-ET | Medical CT | STEM HAADF (this project) |
|-------|---------|------------|-----------------------------|
| Align | IMOD fiducial / AreTomo | — | Marker-free CC + **metal-suppressed** align (P1); optional IMOD |
| Analytic recon | WBP | FBP | **WBP** baseline |
| Iterative | SIRT / SART | Hybrid IR / MBIR | **SIRT/SART**; optional **DART/TVM** for discrete pores |
| Denoise | cryoCARE (N2N odd/even) | — | Often **no odd/even**; N2V / multi-frame / INR (D4) |
| Missing wedge | IsoNet, DeepDeWedge | limited-angle CT | Same physics; **pore elongation** is critical (P3) |
| Metrics | FSC, visual | NPS, detectability | Pore metrics + metal NN + cost; texture-aware (avoid plastic over-smooth) |

## Local code you may already have
User machine may contain `IsoNet-master`, `DeepDeWedge-master`, `cryoCARE_pip-master`, `STEM-RGS`, `GENFIRE-Python-master` under `~/work/`. Skills reference **interfaces**, not a mandatory install path.

## Fair comparison rule
Same aligned (+ optional denoise) hash → all methods. Never change preprocess mid-benchmark.
