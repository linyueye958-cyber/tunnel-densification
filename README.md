# Reconstructing tunnel surfaces from sparse LiDAR scans

**Manuscript in Preparation** · 3D reconstruction · Metro infrastructure

Faster tunnel surveys yield fewer measurements per metre. Our goal is to fill gaps between scan lines while preserving narrow lining joints and local changes in shape.

## Sparse input → reconstruction → dense reference

![Ring 037, showing the same joint and floor boundary across three aligned views](ring-037.png)

In **A**, the joint remains visible between denser samples. In **B**, new points follow the lower lining edge without filling the open space below it.

## Approach

Recurring structural patterns guide where to place new samples. The measured ring determines their 3D positions through adaptive local surface fitting and bounded neural refinement. Original measurements remain unchanged.

## Selected results

- **110 rings, three-fold cross-validation.** Radial refinement lowered mean Chamfer distance from **6.237 to 5.760 mm**, improving all 110 rings relative to the uncorrected geometry at fixed candidate locations.
- **Six controlled irregular deformations** in three windows held out during detail development. Detail correction reduced mean radial displacement RMSE over affected regions by **19.4%**.

### Separate comparison on 23 rings

| Method | Mean Chamfer distance (mm) ↓ | Time per ring (s) ↓ |
|---|---:|---:|
| Adaptive local radial refinement (ours) | **5.569** | 4.578 |
| Screened Poisson + fusion | 11.831 | **2.114** |
| PU-Gaussian (PU1K) | 9.833 | 4.251 |
| POCO + projected fusion | 9.397 | 43.545 |

All methods used the same sparse inputs and dense references. This benchmark excludes detail correction. POCO used the reference point count as its output budget. Timing covers initialization, reconstruction and file output on one workstation, excluding preprocessing, template selection and evaluation.

These preliminary results cover one metro tunnel interval. Random thinning and controlled deformations do not establish field performance at higher vehicle speeds.

## Tools

Python · NumPy · SciPy · scikit-learn · PyTorch

This repository contains a research overview. Download the files together and open [index.html](index.html) locally to switch between the full ring, joint and floor-edge views. Raw scans, model weights and research code are not distributed here.
