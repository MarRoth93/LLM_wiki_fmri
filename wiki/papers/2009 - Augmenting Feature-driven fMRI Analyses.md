---
title: "Augmenting Feature-driven fMRI Analyses: Semi-supervised Learning and Resting State Activity"
authors:
  - Matthew B. Blaschko
  - Jacquelyn A. Shelton
  - Andreas Bartels
year: 2009
venue: NIPS (Neural Information Processing Systems)
tags:
  - fMRI
  - semi-supervised-learning
  - resting-state-activity
  - manifold-regularization
  - ridge-regression
---

# Augmenting Feature-driven fMRI Analyses: Semi-supervised Learning and Resting State Activity

## TL;DR
This paper demonstrates that [[Resting-State fMRI]] activity can serve as an effective source of unlabeled data to augment feature-driven fMRI regression under a [[Semi-Supervised Learning]] framework. By leveraging the [[Manifold Assumption]] and using [[Laplacian Regularized Ridge Regression]], the authors show significant improvements in task-related activation prediction performance, establishing that spontaneous brain fluctuations at rest share a similar marginal distribution with stimulus-driven brain states.

---

## Problem
* **Data Scarcity:** Recording high-resolution functional Magnetic Resonance Imaging ([[fMRI]]) data is heavily constrained by scanner cost, availability, and physical limits on subject scanning duration, making it a data-poor domain.
* **High Dimensionality:** Traditional supervised regression struggles to find robust mappings from high-dimensional voxel spaces to continuous stimulus features (e.g., motion, language) due to overfitting and lack of sufficient labeled training samples.
* **Underutilization of Baselines:** Baseline conditions and resting scans are often discarded or analyzed separately, failing to contribute to task-related predictive models.

---

## Methodology
The authors propose utilizing resting-state scans (unlabeled data) to improve task regression via semi-supervised manifold regularization.

### 1. Experimental Design & Data Acquisition
* **Subjects:** 5 healthy human volunteers.
* **Scanner:** Siemens 3T Tim Trio (TR = 3.2s, spatial resolution $3 \times 3 \times 3 \text{ mm}^3$, 350 volumes per run).
* **Stimulus Runs (18.5 mins each):**
  * **Movie 1 (Labeled):** Subjects viewed a movie labeled with continuous computer- and human-derived features.
  * **Movie 2 (Unlabeled):** Subjects viewed a different movie without feature annotations.
  * **Resting State (Unlabeled):** Subjects were scanned with eyes closed, doing nothing.
* **Pre-processing:** Slice-time correction, spatial realignment, MNI space normalization, spatial smoothing (12mm FWHM Gaussian), high-pass filtering (cut-off 512s), and hrf low-pass filtering.
* **Stimulus Labels ($y$):**
  * **Computer-derived:** Luminance change (temporal contrast), visual motion energy.
  * **Human-derived:** Color intensity, presence of faces/human bodies, and language.

### 2. Semi-Supervised Model
* **Base Regression:** Standard Ridge Regression ([[Tikhonov Regularization]]) maps voxel activations $x_i \in X$ to label values $y_i \in \mathbb{R}$:
  $$\min_w \|X w - y\|^2 + \lambda \|w\|^2$$
* **Semi-Supervised Expansion:** Adding [[Laplacian Regularized Ridge Regression]] under the [[Manifold Assumption]] using $p_x$ unlabeled samples (total $m_x = n + p_x$ samples, design matrix $\hat{X}$):
  $$\min_w \|X w - y\|^2 + \lambda \|w\|^2 + \gamma w^T \hat{X}^T L \hat{X} w$$
  where $L$ is the symmetric normalized [[Graph Laplacian]]:
  $$L = I - D^{-1/2} S D^{-1/2}$$
  with similarity matrix $S_{ij} = \exp\left(-\frac{\|x_i - x_j\|^2}{2\sigma^2}\right)$ (bandwidth $\sigma$ set to the median distance between data points), and $D$ is the diagonal degree matrix.
* **Model Selection:** Two regularization parameters $\lambda$ (Tikhonov) and $\gamma$ (Laplacian) are selected using grid search maximizing the objective function difference between unpermuted data and randomized label permutations.

### 3. Evaluated Variants
* **Exp A:** Fully supervised ridge regression (Equation 1).
* **Exp B:** Laplacian-regularized ridge regression using *only* labeled data (Equation 2, $p_x = 0$).
* **Exp C:** Semi-supervised regression using [[Resting-State fMRI]] as unlabeled data.
* **Exp D:** Semi-supervised regression using unlabeled movie data (i.i.d. source).
* **Exp E:** Semi-supervised regression using combined resting-state and unlabeled movie data.

---

## Findings
1. **Resting State Efficacy:** Incorporating resting-state data (Exp C) consistently and significantly improved holdout prediction correlations compared to fully supervised regression (Exp A) across all subjects for motion, body, and language labels (p < 0.05, Wilcoxon signed-rank test).
2. **Marginal Distribution Alignment:** Exp C (resting-state) performed comparably to Exp D (i.i.d. unlabeled movie data). This indicates that the marginal distribution of spontaneous activity during rest is sufficiently similar to task-induced activity to accurately construct the shared brain-state manifold.
3. **No Redundancy Benefit:** Combining both unlabeled sources (Exp E) did not yield significant additional improvements over Exp C or D, suggesting that resting-state data alone can substitute for task-specific unlabeled data.
4. **Neurophysiological Validation:** Weight maps generated from regression weights matched established visual and cognitive regions:
   * **Motion feature:** Strong positive weights in [[V5-MT+ Area]] and negative weights in foveal representations of V1-V3.
   * **Human body feature:** Strong positive weights in the [[Lateral Occipital Complex]] and the [[Extrastriate Body Area]].
   * **Language feature:** Localized to the [[Superior Temporal Sulcus]] and [[Wernicke's Area]].

---

## Related Knowledge & Concepts
* **Precursor Method:** [[Semi-Supervised KCCA]] was previously applied to movie-viewing data by Shelton et al. (2009).
* **Core Theories:** [[Manifold Assumption]], [[Functional Connectivity]], [[Default Mode Network]].
* **Datasets:** [[MPI Movie-Viewing and Resting-State Dataset]].
