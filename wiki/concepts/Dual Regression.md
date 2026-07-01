# Dual Regression

## Definition
**Dual Regression** is a mathematical technique used in functional neuroimaging to extract subject-specific versions of group-level spatial networks. It is primarily applied in resting-state fMRI (rs-fMRI) analyses to project group Independent Component Analysis (ICA) templates onto individual scans.

## Mathematical Procedure
Given a set of group-level spatial network templates $S \in \mathbb{R}^{V \times N}$ (where $V$ is the number of voxels/grayordinates and $N$ is the number of networks/components), and an individual subject's fMRI time-series $Y \in \mathbb{R}^{V \times T}$ (where $T$ is the number of time points):

### Step 1: Spatial Regression (Temporal Extraction)
The individual fMRI data $Y$ are regressed onto the group spatial templates $S$ to estimate the subject-specific time course associated with each network:
$$Y = S T_{\text{subject}} + E_1$$
$$T_{\text{subject}} = (S^T S)^{-1} S^T Y$$
where $T_{\text{subject}} \in \mathbb{R}^{N \times T}$ contains the extracted time course for each component, and $E_1$ is the residuals.

### Step 2: Temporal Regression (Spatial Reconstruction)
The individual fMRI data $Y$ are regressed onto the newly extracted time courses $T_{\text{subject}}$ to calculate subject-specific spatial maps representing the networks:
$$Y^T = T_{\text{subject}}^T S_{\text{subject}}^T + E_2$$
$$S_{\text{subject}} = Y T_{\text{subject}}^T (T_{\text{subject}} T_{\text{subject}}^T)^{-1}$$
where $S_{\text{subject}} \in \mathbb{R}^{V \times N}$ contains the individual spatial maps for each component, capturing subject-specific spatial shape and amplitude.

## Rationale in Machine Learning
* **Dimensionality Reduction:** Compresses continuous spatiotemporal fMRI scans into a small set of subject-specific spatial maps.
* **Connectivity Fingerprinting:** The resulting individual maps represent stable "functional connectivity fingerprints" that reflect biological differences.
* **Applications:** In [[ConnTask]] and [[2020 - Regression-based machine-learning task prediction]], Dual Regression maps were correlated with regional voxel time series to extract 100 features used to train [[RFBag]], Neural Networks, and GLMs to predict task-evoked activation.
