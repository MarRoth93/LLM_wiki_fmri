# ADNI (Alzheimer's Disease Neuroimaging Initiative)

## Overview
The **Alzheimer's Disease Neuroimaging Initiative (ADNI)** is a multisite longitudinal study launched to define progression biomarkers for Alzheimer's Disease (AD). It provides open-access clinical data, genetic profiles, positron emission tomography (PET), structural MRI, and functional MRI (fMRI) scans.

## Focus Areas
* **Biomarker Identification:** Tracking biological changes in clinical cohorts (Healthy Control, Early Mild Cognitive Impairment, Late Mild Cognitive Impairment, and Alzheimer's Disease).
* **Disease Progression:** Defining structural atrophy trajectories, amyloid/tau deposition rates, and changes in functional connectivity networks.

## resting-state fMRI Data
ADNI's resting-state fMRI datasets are used to evaluate dynamic changes in brain activity:
* **BOLD Sequences:** Scan sessions capture spontaneous activity over several minutes (typically $140 - 200+$ time points per session).
* **Usage in Forecasting:** In [[2025 - Autoregressive ConvLSTM Framework]], rs-fMRI data from 5 AD subjects in the ADNI cohort (comprising 2,026 total 3D volumes) were reformatted into $704 \times 704$ axial slice grids. These sequences were used to train and cross-validate spatiotemporal models like [[ConvLSTM]] to forecast future brain dynamics.

## Dataset Statistics (from Alshembari et al., 2025)
A subset of ADNI fMRI data used in forecasting experiments includes:

| Subject ID | Number of fMRI Volumes |
|---|---|
| P1 | 482 |
| P2 | 482 |
| P3 | 482 |
| P4 | 369 |
| P5 | 211 |
| **Total** | **2,026** |
