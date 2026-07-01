---
title: "Region-Aware Reconstruction Strategy for Pre-training fMRI Foundation Model"
authors:
  - Ruthwik Reddy Doodipala
  - Pankaj Pandey
  - Carolina Torres Rojas
  - Manob Jyoti Saikia
  - Ranganatha Sitaram
year: 2025
venue: NeurIPS 2025 Workshop on Foundation Models for the Brain and Body (FMBB)
tags:
  - fMRI
  - foundation-model
  - self-supervised-learning
  - NeuroSTORM
  - AAL3-atlas
  - ADHD-200
---

# Region-Aware Reconstruction Strategy for Pre-training fMRI Foundation Model

## TL;DR
This paper introduces an ROI-guided (Region of Interest) masking strategy using the **AAL3** (Automated Anatomical Labelling) atlas for self-supervised pre-training of [[fMRI Foundation Model]]s. By selectively masking semantically and anatomically coherent brain regions within full 4D fMRI volumes (instead of conventional random voxel/patch masking), the model learns more robust and clinically relevant representations. Evaluated on the [[ADHD-200]] dataset, this strategy improves ADHD classification accuracy by 4.23% over random masking.

---

## Problem
* **Limitations of Random Masking:** Standard masked autoencoders (MAEs) in functional neuroimaging apply random spatial voxel, tube, or window masking. This often masks background non-brain voxels (which are trivially easy to reconstruct, leading to deceptively low pre-training reconstruction losses) and fails to capture semantically coherent brain dynamics.
* **Loss of Voxel Resolution:** Prior fMRI pre-training models (e.g. BrainLM, Brain-JEPA) typically apply masking *after* raw voxel signals are averaged into ROI-level time series via parcellation. This sacrifices fine-grained spatial information, limiting localized reconstruction fidelity.
* **Lack of Interpretability:** Random masking does not relate to anatomical systems, making it difficult to understand which brain networks contribute to model representation and reconstruction fidelity.

---

## Methodology

### 1. ROI-Guided Masking Strategy
* **Atlas Integration:** Predefined anatomical regions are extracted using the [[AAL3]] atlas and aligned to full-resolution 4D fMRI volumes.
* **Selective Masking:** During self-supervised pre-training, entire spatiotemporal regions corresponding to anatomical domains (e.g. lobes, cerebellum, limbic regions) are masked consistently throughout the sequence (a temporal tube mask setting).
* **Volumetric Coverage:** Brain volume masked varies by region: Frontal lobe (29.06%), Parietal lobe (16.65%), Temporal lobe (14.31%), Occipital lobe (14.19%), Cerebellum (13.14%), Limbic regions (6.83%), and Subcortical structures (3.86%). 

### 2. Pre-training & Fine-tuning Framework
* **Foundation Backbone:** Utilizes [[NeuroSTORM]] (built on a Shifted-Window Mamba backbone), a model pre-trained on over 28 million fMRI frames from 50,000+ subjects.
* **Phase Decoupling:** 
  * *Pre-training:* The encoder-decoder network is trained via [[ROI-Guided Masking]] on resting scans using Mean Squared Error (MSE) reconstruction loss.
  * *Fine-tuning:* The encoder weights are frozen, and a lightweight classifier head is trained for downstream ADHD diagnosis.

### 3. Dataset & Preprocessing
* **Dataset:** [[ADHD-200]] dataset (973 subjects: typically developing controls vs. individuals diagnosed with ADHD, ages 7–21).
* **Voxel Processing:** Functional volumes are registered to MNI152 template space, resampled to 2mm isotropic voxels, cropped/padded to a spatial grid of $96 \times 96 \times 96$, and temporally normalized to TR = 0.8s.

---

## Findings

### 1. Reconstruction Loss vs. Downstream Utility
* **Deceptive Losses:** Random tube masking yielded the lowest MSE (0.0311) because it includes easy-to-reconstruct background voxels.
* **Atlas-Based Losses:** ROI-guided masking yielded higher reconstruction losses (e.g., Parietal lobe 0.0860, Frontal lobe 0.0759, Cerebellum 0.0601, Limbic 0.0455) because it forces the model to reconstruct complex biological signals.

### 2. ADHD Classification Performance
ROI-guided pre-training consistently outperformed random masking:

| Masking Strategy | Reconstruction Loss | ACC | AUCROC |
|---|---|---|---|
| Random (Voxel) | 0.0263 | 62.76% | 0.678 |
| Window (Random) | 0.0322 | 62.76% | 0.651 |
| Random (Tube) | 0.0311 | 63.82% | 0.680 |
| **Cerebellum Masked** | **0.0601** | **68.05%** | **0.720** |
| **Limbic Regions Masked** | **0.0455** | **68.08%** | **0.752** |
| **Subcortical Masked** | **0.0482** | **67.02%** | **0.685** |

* **Attribution Analysis:** Masking the limbic regions and cerebellum yielded the best classification gains (up to 4.23% ACC increase over random tube), aligning with neuroscientific literature implicating cerebellar-limbic circuits in ADHD attentional control deficits.
* **Partial Masking:** Masking only 50% of the voxels in these regions (frontal, limbic, cerebellum) failed to yield consistent improvements, indicating that whole-region semantic removal is required during pre-training.

---

## Related Knowledge & Concepts
* **Foundation Backbones:** [[NeuroSTORM]].
* **Masking Atlases:** [[AAL3]].
* **Downstream Benchmarks:** [[ADHD-200]].
* **Pre-training Paradigms:** [[fMRI Foundation Model]], [[ROI-Guided Masking]].
