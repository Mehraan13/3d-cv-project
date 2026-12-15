# Facial Identity Preservation in Single-Image 3D Human Reconstruction

**Project:** PS1 — Track A: Face Identity  
**Author:** Mir Mehraan Azhar  
**Enrolment No.:** MT2025716  
**Repository:** [Mehraan13/3d-cv-project](https://github.com/Mehraan13/3d-cv-project)

## Overview

This project studies how well facial identity is preserved when a clothed 3D human is reconstructed from a single RGB photograph. It uses **LHM-MINI** as the reconstruction baseline and evaluates the rendered 3D head at multiple yaw angles using face-recognition embeddings.

The project is organized around two stages:

- **E0 — Baseline reproduction:** Run the unmodified LHM-MINI pipeline, render the reconstructed head at different yaw angles, and measure identity similarity.
- **E1 — First refinement experiment:** Starting from the E0 reconstruction, optimize the colours of the head Gaussians using an ArcFace-based objective to test whether identity preservation can be improved.

> **Naming clarification:** E0 is the baseline reproduction, not an enhancement. E1 is the first experiment that attempts to improve on the baseline.

## Project objective

The central question is: **How much of a person's facial identity is retained in a 3D reconstruction generated from a single photograph, including when the reconstructed head is viewed from non-frontal angles?**

LHM-MINI predicts 20,000 coloured 3D Gaussians for each person, of which 5,000 represent the head. The model is not retrained in this project. Instead, its generated Gaussian representation is rendered from selected viewpoints and evaluated against the source photograph.

## Dataset

- **Source:** 26 portrait photographs from [Unsplash](https://unsplash.com/), used under the Unsplash License.
- **Resolution groups:** Each photograph is evaluated at its original resolution and after downscaling to widths of 540 px and 270 px.
- **Total inputs:** 78 images across the `orig`, `w540`, and `w270` groups.
- **3D ground truth:** No ground-truth 3D scans were available. The evaluation therefore measures agreement between the input photograph and rendered reconstruction, not 3D geometric error against a scan.

## Method and evaluation

### E0 — Baseline reproduction

The LHM-MINI baseline is run on all 78 image inputs using a single NVIDIA T4 GPU in Google Colab. Each reconstructed head is rendered at 11 yaw angles: 0°, ±15°, ±22.5°, ±30°, ±45°, and ±60°.

Identity similarity is computed as the cosine similarity between face embeddings extracted from the input-photo crop and the corresponding rendered-head crop. Two recognisers are used:

- **AdaFace (IR-101, WebFace4M):** The primary evaluation metric because the reconstruction and refinement are not optimized against it.
- **ArcFace:** Reported as a reference metric; it is also the identity recogniser used in the E1 optimization objective.

The evaluation includes reference controls based on a face compared with its own mirrored crop and with crops of other individuals at the same resolution. The same head-detection-based cropping procedure is applied to input photographs and rendered images.

### E1 — First refinement experiment

E1 tests a colour-only refinement of the 5,000 head Gaussians while keeping LHM-MINI frozen. The colours are optimized using Adam for 200 steps with a learning rate of `1e-2` and are clamped to `[0, 1]`.

The optimization objective combines:

1. **Identity loss:** ArcFace cosine-similarity loss at the training yaw angles of ±15° and ±30°.
2. **Photometric loss:** Mean squared pixel error between the frontal render crop and source-photo crop, resized to 64 × 64 pixels.
3. **Anchor loss:** Mean squared change in head-Gaussian colours relative to the E0 baseline.

The held-out yaw angles are ±22.5°, ±45°, and ±60°. The experiment tests three anchor weights: 0, 0.1, and 1. The purpose of E1 is to test a possible improvement over E0; its results are reported even though the tested method does not improve the primary identity metric.

## Results

### E0 — Baseline identity scores

Mean AdaFace cosine similarity for the original-resolution group (`orig`), with left and right yaw results averaged:

| Yaw | AdaFace similarity |
| ---: | ---: |
| 0° | 0.435 |
| 15° | 0.399 |
| 22.5° | 0.344 |
| 30° | 0.282 |
| 45° | 0.153 |
| 60° | 0.128 |

The frontal baseline score is **0.435**. Similarity decreases as the rendered head rotates away from the frontal view, reaching **0.128 at 60°** for the original-resolution group.

### E1 — Refinement result

The colour-only refinement increases ArcFace similarity but decreases AdaFace similarity across the evaluated views. For example, with anchor weight 0, mean AdaFace similarity changes as follows:

| Evaluation views | E0 baseline | E1 refined | Paired difference |
| --- | ---: | ---: | ---: |
| Training yaw angles | 0.341 | 0.238 | −0.102 |
| Held-out yaw angles | 0.208 | 0.134 | −0.074 |
| Frontal view | 0.435 | 0.337 | −0.098 |

The result indicates that optimizing against ArcFace alone does not produce a consistent improvement under the independent AdaFace evaluation. The experiment therefore **does not demonstrate improved facial identity preservation** over E0.

## Repository workflow

The project uses two Google Colab notebooks:

1. **E0 — Baseline reproduction notebook:** Sets up the environment, runs LHM-MINI on the 78 image inputs, records runtime and memory measurements, performs the yaw sweep, calculates ArcFace and AdaFace scores, and evaluates the reference controls. The reported outputs include baseline measurement, recogniser-score, and control CSV files, along with montage images.
2. **E1 — First refinement experiment notebook:** Uses the baseline reconstruction as its starting point, performs the colour-only head refinement, and evaluates the refined results against E0 at training, held-out, and frontal yaw angles.

Run the **E0 notebook before E1**, since the refinement experiment starts from the baseline reconstruction. Refer to the notebook contents for the specific environment setup, input paths, and execution details.

## Limitations

- The evaluation covers 26 individuals and does not include ground-truth 3D scans.
- Identity is compared against a single frontal source photograph, which limits interpretation of side-view scores.
- Head crops are detector-based and are not aligned using facial landmarks; absolute similarity scores should be interpreted with this in mind.
- Timing and GPU-memory measurements were collected in one T4 session.
- The E1 experiment evaluates colour-only refinement. Other possible improvements, such as stronger photometric constraints, spatial smoothness, or identity objectives combining multiple recognisers, were not tested.

## References and resources

- **LHM:** [aigc3d/LHM](https://github.com/aigc3d/LHM)
- **AdaFace:** [CVLFace AdaFace IR-101 WebFace4M](https://huggingface.co/minchul/cvlface_adaface_ir101_webface4m)
- **Dataset:** [Unsplash](https://unsplash.com/) — photographs used under the Unsplash License.

---

This repository accompanies the PS1 Track A project report on facial identity preservation in single-image 3D human reconstruction.
