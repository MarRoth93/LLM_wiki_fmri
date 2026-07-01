---
title: "Predicting task-related brain activity from resting-state brain dynamics with fMRI Transformer"
authors:
  - Junbeom Kwon
  - Jungwoo Seo
  - Heehwan Wang
  - Taesup Moon
  - Shinjae Yoo
  - Jiook Cha
year: 2025
venue: Imaging Neuroscience
tags:
  - fMRI
  - task-activation-prediction
  - SwiFUN
  - Swin-fMRI-Transformer
  - contrastive-learning
  - UK-Biobank
  - ABCD-study
---

# Predicting task-related brain activity from resting-state brain dynamics with fMRI Transformer

## TL;DR
This paper introduces **SwiFUN** (Swin fMRI UNet Transformer), an end-to-end volumetric deep learning framework that predicts 3D task activation maps directly from 4D [[Resting-State fMRI]] (rs-fMRI) dynamics. Utilizing shifted window-based self-attention (Swin Transformer) and a custom Reconstruction-Contrastive (RC) loss, the model learns complex nonlinear spatiotemporal patterns of brain function. Evaluated on large-scale databases—[[UK Biobank]] ($n = 7,038$) and the [[ABCD Study]] ($n = 4,944$)—SwiFUN significantly outperforms traditional connectivity-based models (ConnTask) and convolutional networks (BrainVolCNN).

---

## Problem
* **Limitations of Task fMRI:** Task-based fMRI is the gold standard for mapping functional neuroanatomy but faces clinical implementation hurdles due to participant compliance, motivation issues, and the need for strict experimental control. This is especially challenging in children, the elderly, or psychiatric cohorts.
* **Simplistic Baseline Models:** Traditional machine learning approaches (e.g., ConnTask) rely on handcrafted rule-based features like static [[Functional Connectivity]] fingerprints (dual regression matrices), which fail to capture the complex, nonlinear spatial and temporal dynamics of brain function.
* **Surface vs. Volume Processing:** Current deep learning models (e.g., BrainSurfCNN) project 3D fMRI data onto 2D cortical surfaces. This requires complex processing pipelines and discards 3D spatial adjacency relationships, making it harder to predict subcortical activity.

---

## Methodology

### 1. SwiFUN Architecture
* **Volumetric Input:** Processes raw 3D volumetric functional slices registered in standard MNI space, preserving physical 3D spatial adjacency.
* **Swin fMRI Transformer Encoder:** Employs shifted window-based multi-head self-attention ([[Swin Transformer]]) to extract spatiotemporal representations. To manage GPU memory constraints, rs-fMRI scans are partitioned into subsequences of $T = 30$ volumes, which are averaged during inference.
* **UNET Decoder:** The intermediate outputs of the Swin encoder layers are passed into a 3D U-Net decoder via skip connections, stabilizing training and generating high-resolution 3D task activation maps ($z$-statistics).

### 2. Reconstruction-Contrastive (RC) Loss
To optimize both overall prediction accuracy and subject-specific distinctiveness, the network uses a composite loss:
$$\mathcal{L}_{RC} = \mathcal{L}_{R} + \lambda \mathcal{L}_{C}$$
where:
* $\mathcal{L}_{R}$ is the Reconstruction Loss (MSE) between predicted map $\hat{x}_i$ and actual map $x_i$ for subject $i$.
* $\mathcal{L}_{C}$ is the Contrastive Loss, which penalizes similarity between subject $i$'s predicted map and other subjects' actual maps.
* $\lambda$ controls the trade-off, optimized to minimize cross-subject (off-diagonal) correlations while maintaining high same-subject (diagonal) correlations.

### 3. Dataset Benchmarks
* **[[UK Biobank]] (UKB):** $n = 7,038$ adults. Focuses on Hariri faces/shapes emotion task contrasts: SHAPES, FACES, and FACES-SHAPES.
* **[[ABCD Study]]:** $n = 4,944$ children. Focuses on Emotional $N$-back task contrasts: PLACES, FACES, FACES-PLACES, and 2BACK-0BACK.
* **Voxel Masks:** Valid voxels are restricted using Schaefer 100 cortical parcels and Harvard-Oxford structural atlases (enabling evaluation in subcortical structures), yielding 132,032 and 146,025 valid voxels respectively.

### 4. Baselines
* **[[ConnTask]]:** A GLM-based baseline mapping resting-state functional networks (extracted via ICA + dual regression) to voxel task activation.
* **BrainVolCNN:** A volumetric adaptation of BrainSurfCNN using standard 3D convolutions and pooling in a U-Net layout.
* **Test-Retest Reliability:** Set the upper performance bound (measured across repeat visits in UKB and double runs in ABCD).

---

## Findings

### 1. Overall Accuracy
SwiFUN achieved significantly higher overall prediction accuracy (diagonal correlation median) than all baselines across all contrasts:
* **Adult Cohort (UKB):** SwiFUN's prediction accuracy was on par with the test-retest reliability of actual contrast maps.
* **Pediatric Cohort (ABCD):** SwiFUN's accuracy *surpassed* test-retest reliability, demonstrating its ability to reconstruct clean, noise-free task activation maps in datasets compromised by head motion or poor participant attention.

### 2. Specificity and Trait Prediction
* **Loss Function Effects:** Training with RC loss ($\lambda = 0.34$) reduced off-diagonal correlations, achieving a higher diagonality index and Kolmogorov-Smirnov effect size ($D$) than MSE-only models.
* **Trait Decoding:** 3D task activation maps predicted by SwiFUN from resting scans successfully decoded biological and psychological traits (sex, age, depressive symptoms via PHQ-9, and neuroticism via N-12) with accuracy matching or exceeding actual task scans.
* **Head Motion Sensitivity:** Head motion in fMRI scans (especially task-fMRI scans) was strongly and negatively correlated with prediction accuracy, indicating that prediction errors often stem from noise in the ground truth task scans.

---

## Related Knowledge & Concepts
* **Techniques:** [[fMRI Task Activation Prediction]], [[Swin Transformer]], [[SwiFUN]], [[Reconstruction-Contrastive Loss]].
* **Baselines:** [[ConnTask]].
* **Datasets:** [[UK Biobank]], [[ABCD Study]].
