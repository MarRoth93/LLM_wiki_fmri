---
title: "Regression-based machine-learning approaches to predict task activation using resting-state fMRI"
authors:
  - Alexander D. Cohen
  - Ziyi Chen
  - Oiwi Parker Jones
  - Chen Niu
  - Yang Wang
year: 2020
venue: Human Brain Mapping
tags:
  - fMRI
  - task-activation-prediction
  - machine-learning
  - general-linear-model
  - neural-networks
  - random-forest-bagging
  - Human-Connectome-Project
---

# Regression-based machine-learning approaches to predict task activation using resting-state fMRI

## TL;DR
This paper evaluates and compares three regression-based machine learning frameworks for predicting individual 3D task activation maps from resting-state functional connectivity features: the General Linear Model ([[ConnTask]] / GLM), Feed-Forward Neural Networks (NN), and Random Forest Bootstrap Aggregation ([[RFBag]]). Evaluated on 350 subjects from the [[HCP]] dataset across 25 task contrasts, the ensemble-based RFBag model consistently and significantly out-performs both NN and GLM in prediction accuracy and spatial overlap, while evaluating subject sample scaling and ensemble averaging effects.

---

## Problem
* **Simplistic GLM Assumptions:** Traditional resting-state task mappers rely on the General Linear Model (GLM). The GLM assumes linear relationships, normal error distribution, homoscedasticity, and uncorrelated errors, none of which strictly hold true for noisy, non-linear functional brain dynamics.
* **Cognitive Domain Performance Gaps:** Mappings perform poorly on certain tasks (specifically motor tasks) compared to language or working memory. It is unclear if non-linear or ensemble machine learning models can bridge these performance gaps.
* **Data Scale Requirements:** The optimal number of training subjects required to build generalizable regression mappers was previously unexplored, with studies limited to small cohorts ($n < 100$).

---

## Methodology

### 1. Feature Extraction Pipeline
For 350 subjects in the [[HCP]] cohort:
* **Spatial Templates:** Group PCA is applied to concatenated rs-fMRI scans (1 hour per subject) to reduce dimensions to 1,000, followed by hemisphere-specific Group ICA to extract 34 symmetric components per hemisphere.
* **Voxel Features:** Individual spatial maps are extracted for each component via [[Dual Regression]] and combined with a 32-node subcortical parcellation. 
* **Parcellation:** Voxel spaces are divided into 100 random, contiguous parcels (50 per hemisphere) generated using Voronoi tessellation.
* **Connectivity Matrix:** Correlation matrices between the 100 parcel time-series yield 100 input features ($X_i$) normalized to zero-mean and unit-variance.

### 2. Regression Mapping Models
* **GLM:** A multiple linear regression mapping parcel features to voxel task activation $z$-scores ($y_i$), generating beta coefficients ($\beta$) for each parcel.
* **Feed-Forward Neural Network (NN):** A multi-layer perceptron mapping features to task maps. Hyperparameter tuning optimized the network to 1 hidden layer (size 1–50 depending on task) trained using the Resilient Backpropagation (Rprop) algorithm and tanh activations. Overfitting is controlled by averaging predictions from multiple thinned networks (an NN ensemble).
* **Random Forest Bagging (RFBag):** An ensemble method generating 100 decision trees via bootstrap aggregation, sampling 33 random predictors at each split with a minimum leaf size of 5.

### 3. Experimental Parameters
* **Training Subject Scaling:** Models were trained with 10, 20, 30, 40, 50, 100, 150, and 200 subjects (100 held out for testing; 50 for hyperparameter tuning).
* **Ensemble Averages:** Prediction averaging was tested with 1, 5, 10, 20, and 50 models.

---

## Findings

### 1. Subject and Ensemble Scaling
* **Subject Scaling Elbow:** Prediction correlation increased with training subject count up to 200. However, an elbow occurred around 30–40 subjects, indicating that relatively small databases can train stable mappers.
* **Ensemble Regularization:** Averaging multiple NN models significantly improved correlation by reducing variance, plateuing at 20 averages. RFBag (an inherent ensemble method) gained less from averaging, plateuing at 5 averages.

### 2. Quantitative Performance Comparison
A repeated-measures ANOVA on 200 training subjects demonstrated that RFBag consistently outperformed all other methods (p < 0.05, Bonferroni-corrected):

$$\text{RFBag} > \text{NN} > \text{GLM}$$

* **Prediction Accuracy (Pearson CC):** 
  * Relational and social tasks achieved the highest prediction correlations (e.g., REL: RFBag = 0.804, NN = 0.795, GLM = 0.775; TOM: RFBag = 0.794, NN = 0.786, GLM = 0.759).
  * Motor tasks performed the worst across all models (e.g., LH: RFBag = 0.544, NN = 0.521, GLM = 0.507). Machine learning models did not close the performance gap for motor tasks.
* **Spatial Overlap (Dice Coefficient):** The RFBag approach achieved significantly higher Dice Coefficients across the majority of tasks compared to NN and GLM.
* **Visual Quality:** RFBag reconstructions matched actual task maps closely, with significantly fewer spurious activations compared to GLM.

### 3. Computational Complexity Trade-off
* **GLM:** Extremely fast (<1 second training, instantaneous prediction).
* **NN/RFBag:** High computational footprint (training took 30 seconds per subject; inference took up to 2 minutes per subject for 200 training subjects). GLM remains a highly viable baseline when resources are constrained.

---

## Related Knowledge & Concepts
* **Techniques:** [[fMRI Task Activation Prediction]], [[Dual Regression]], [[RFBag]], [[ConnTask]].
* **Datasets:** [[HCP]].
