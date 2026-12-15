# Single-Image 3D Human Reconstruction

This project investigates facial identity preservation in single-image 3D human reconstruction using **LHM-MINI**.

## Experiments

- **E0 – Baseline:** Reproduction of the LHM-MINI pipeline, followed by multi-view rendering and facial identity evaluation.
- **E1 – Refinement:** An experiment exploring colour-only optimization of head Gaussians to improve identity preservation over the baseline.

## Methodology

- Reconstruct 3D humans from single RGB images.
- Render reconstructed heads at 11 different yaw angles.
- Evaluate facial identity using **AdaFace** and **ArcFace** cosine similarity.
- Compare results across three input resolutions.

## Notebooks

The repository contains two Google Colab notebooks:

1. `E0`: Baseline reproduction and identity evaluation.
2. `E1`: Head Gaussian colour refinement and comparison against the baseline.

Run E0 before E1.

## Key Finding

The E1 refinement increased ArcFace similarity but decreased AdaFace similarity, indicating that the attempted refinement did not improve identity preservation under the primary evaluation metric.

## Dataset

26 portrait images sourced from [Unsplash](https://unsplash.com/), evaluated at original resolution and downscaled widths of 540 px and 270 px.
