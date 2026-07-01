# ADHD-200

## Overview
The **ADHD-200** dataset is a public collaborative dataset launched by the ADHD-200 Consortium to accelerate the translation of neuroimaging research into clinical diagnostic tools for Attention-Deficit/Hyperactivity Disorder (ADHD). It contains resting-state fMRI, structural MRI, and phenotypic data collected across multiple international sites.

## Cohort and Acquisition
* **Sample Size:** 973 participants (typically developing controls and individuals diagnosed with ADHD, ages 7–21).
* **Scanner Heterogeneity:** Data is sourced from 8 international sites with varying scanner types and protocols, making it a standard benchmark for evaluating the generalizability of neuroimaging classification models.
* **Phenotypic Variables:** Includes diagnoses (ADHD Combined type, ADHD Hyperactive/Impulsive type, ADHD Inattentive type, typically developing control), IQ scores, age, sex, and medication history.

## Standardization Preprocessing Pipeline
To resolve site differences, datasets are standardized before deep learning analysis:
1. **Anatomical Alignment:** Volumetric scans are registered to standard MNI152 template space.
2. **Spatial Resampling:** Voxel dimensions are resampled to an isotropic resolution of $2 \text{ mm} \times 2 \text{ mm} \times 2 \text{ mm}$ and cropped/padded to a uniform spatial shape of $96 \times 96 \times 96$.
3. **Temporal Normalization:** Resampling fMRI time series to a uniform repetition time (TR) of 0.8 seconds using linear interpolation.
4. **Voxel Normalization:** Z-score normalization of voxel intensities across non-background brain regions.

## Applications in Machine Learning
* **ADHD Classification:** Models predict whether a subject is a healthy control or diagnosed with ADHD from resting-state BOLD activity patterns.
* **Pre-training Benchmark:** In [[2025 - Region-Aware Reconstruction Strategy]], the ADHD-200 dataset was used to evaluate [[ROI-Guided Masking]] strategies for the [[NeuroSTORM]] foundation model. Pre-training with AAL3-derived cerebellum and limbic region masks led to an ADHD classification accuracy of 68.08% and AUCROC of 0.752, outperforming random masking baselines.
