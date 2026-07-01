---
title: "Rest2Visual: Predicting Visually Evoked fMRI from Resting-State Scans"
authors:
  - Chuyang Zhou
  - Ziao Ji
  - Daochang Liu
  - Dongang Wang
  - Chenyu Wang
  - Chang Xu
year: 2025
venue: arXiv Preprint
tags:
  - fMRI
  - Rest2Visual
  - Natural-Scenes-Dataset
  - conditional-generative-model
  - visual-cortex
  - BOLD-synthesis
---

# Rest2Visual: Predicting Visually Evoked fMRI from Resting-State Scans

## TL;DR
This paper introduces **Rest2Visual**, a conditional generative model that synthesizes voxel-wise visually evoked fMRI (ve-fMRI) activation maps from a subject's task-free [[Resting-State fMRI]] scans and a 2D visual stimulus. Built on a volumetric encoder-decoder backbone, the model uses adaptive group normalization (AdaGN) to modulate 3D resting connectivity features with 2D visual embeddings. Rest2Visual preserves individual functional architecture and generates activations that support downstream image reconstruction via visual decoders like [[MindEye2]].

---

## Problem
* **Limitations of Task fMRI:** Mapping localized stimulus-evoked BOLD responses (ve-fMRI) requires active participant compliance, complex stimulus synchronization setups, and high acquisition costs, restricting clinical scalability.
* **rs-fMRI Interpretability Gap:** Resting scans are task-free and abundant, but they represent mixtures of intrinsic neural fluctuations and noise with no direct alignment to external stimuli, making them hard to interpret.
* **Limitations of Existing Models:** Traditional encoding models map visual stimuli to brain activity but ignore individual brain state variability. Conversely, resting-to-task prediction models omit visual features and operate at coarse region-level parcellations, failing to synthesize stimulus-specific, voxel-level activation maps.

---

## Methodology

### 1. Triplet Dataset Construction
The authors leverage the [[Natural Scenes Dataset]] (NSD), which contains high-resolution 7T fMRI data from 8 subjects viewing natural MS COCO scenes:
* **Spatial Registration:** Volumes are normalized to MNI152 space at 2mm resolution.
* **Resting-State Connectivity Input ($z^{(s,t)}$):** Voxel-wise connectivity map computed via seed-based GLM from the posterior cingulate cortex (PCC), a key hub of the [[Default Mode Network]] (DMN). The PCC time course is bandpass filtered, convolved with the HRF, and regressed voxel-wise against the whole-brain MNI152 mask.
* **Evoked Target ($y_i$):** Trial-level BOLD beta maps normalized via whole-brain masking.
* **Stimulus Input ($v_i$):** Paired 2D natural images ($3 \times 425 \times 425$).

### 2. Rest2Visual Model Architecture
* **Image Encoder ($E_{img}$):** Extracts visual feature representations from image stimuli.
* **Volumetric Encoder ($E_{vol}$):** Extracts multi-scale 3D features from the 3D resting-state connectivity map ($z$).
* **Conditional Decoder ($D_{cond}$):** Reconstructs spatially aligned ve-fMRI maps ($\hat{y}$). Visual embeddings are integrated at each scale of the decoder using adaptive group normalization (AdaGN) to modulate the resting-state functional representations.
* **Loss Function:** Optimized end-to-end using voxel-wise Mean Squared Error (MSE) loss over all brain voxels:
  $$\mathcal{L}_{\text{MSE}} = \frac{1}{|\Omega_{\text{brain}}|} \sum_{v \in \Omega_{\text{brain}}} \|\hat{y}(v) - \tilde{y}(v)\|^2$$

### 3. Downstream Validation Pipeline
To verify representational integrity, synthesized activation maps are fed into a pretrained visual decoder ([[MindEye2]]) to reconstruct the viewed visual stimuli, validating whether the synthesized maps encode stimulus semantics.

---

## Findings

### 1. Spatial and Representational Accuracy
On held-out test data, Rest2Visual outperformed all baselines in reconstructing task-evoked activation maps:

| ROI | Method | Pearson Corr ( ↑ ) | RSA ( ↑ ) | SSIM ( ↑ ) |
|---|---|---|---|---|
| Full Brain | Random | 0.0000 | 0.0016 | 0.6022 |
| Full Brain | Resting | 0.0104 | 0.5472 | 0.4134 |
| **Full Brain** | **Ours (Rest2Visual)** | **0.3861** | **0.6523** | **0.6935** |
| Visual Cortex | Random | 0.0000 | 0.0024 | 0.3087 |
| Visual Cortex | Resting | 0.1068 | 0.6864 | 0.2707 |
| **Visual Cortex** | **Ours (Rest2Visual)** | **0.6541** | **0.8199** | **0.5077** |

* **Regional Localization:** The model successfully localized retinotopic activation in early visual areas (occipital lobes), achieving high correlation and Representational Similarity Analysis (RSA) metrics.
* **Sub-region Specialization:** Accuracy was highest in mid-level areas V3 ($R=0.7068$) and V4 ($R=0.6956$), which process shape and color perception.

### 2. Downstream Decoding & Image Reconstructions
Synthesized fMRI maps successfully supported downstream visual decoding via MindEye2. The reconstructed images captured correct object layouts, boundaries, and colors, matching ground truth reconstructions in low-level (SSIM, AlexNet layers) and high-level (Inception, CLIP, SwAV) spaces.

### 3. Preservation of Subject Individuality
Evaluating inter-subject correlation matrices over shared stimuli showed that Rest2Visual preserves subject-specific functional signatures and avoids collapsing to population-level average activation maps.

### 4. Modality Ablations
* **No resting-state input (ns-fmri):** Replacing $z$ with Gaussian noise collapsed reconstructions into chaotic, semantically meaningless patterns. rs-fMRI functional prior is essential for spatial anchoring.
* **No visual stimulus (ns-stim):** Replacing $v$ with noise generated functional spatial outlines in early visual areas but lacked semantic details, showing that stimulus embeddings modulate local functional details.

---

## Related Knowledge & Concepts
* **Techniques:** [[fMRI Task Activation Prediction]], [[EEG-to-fMRI Synthesis]].
* **Downstream Decoders:** [[MindEye2]].
* **Core Biological Context:** [[Resting-State fMRI]], [[Default Mode Network]], [[Functional Connectivity]].
* **Datasets:** [[Natural Scenes Dataset]].
