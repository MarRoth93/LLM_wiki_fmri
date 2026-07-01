# ConnTask

## Definition
**ConnTask** is a machine learning framework designed to predict individual task-evoked brain activation maps from resting-state fMRI data. It represents the classical baseline in [[fMRI Task Activation Prediction]].

## Methodology
Unlike deep learning models that process raw spatiotemporal fMRI volumes, ConnTask operates on extracted functional connectivity features:
1. **Functional Mode Extraction:** Group Independent Component Analysis (ICA) is performed on a training cohort to define group-level functional brain networks (components).
2. **Dual Regression:** Group templates are regressed onto each individual's resting-state fMRI data to derive subject-specific network time courses, which are then used to generate seed-to-voxel connectivity maps (correlation matrices) for each component.
3. **Linear Mapping (GLM):** Generalized Linear Models (GLMs) are trained to map the connectivity features (independent components) of specific brain parcels (e.g. from the Schaefer atlas) to the corresponding region's task activation voxels:
   $$\hat{Y}_{\text{ROI}} = \sum_k \beta_k X_k$$
   where $X_k$ represents the connectivity features for the ROI.
4. **Group Averaging:** The learned regression weights $\beta_k$ are averaged across all subjects in the training set to serve as the template for predicting task activation in unseen test subjects.

## Performance Profiles
* **High Specificity:** Because it relies on localized seed connectivity features, ConnTask is highly sensitive to individual differences, often achieving the highest identification success rates (uniquely matching predicted maps to the correct subjects).
* **Lower Reconstruction Accuracy:** Due to its linear formulation and reliance on handcrafted features, ConnTask's overall prediction accuracy (diagonal correlation median) is significantly lower than:
  * Non-linear machine learning regressors like [[RFBag]] and Neural Networks (as demonstrated in [[2020 - Regression-based machine-learning task prediction]]).
  * Deep spatiotemporal volumetric transformer models like [[SwiFUN]] (as demonstrated in [[2025 - Predicting task-related brain activity with fMRI Transformer]]).
* **High Computational Efficiency:** Despite lower accuracy, ConnTask is extremely fast to train (<1 second per subject) and requires minimal CPU/GPU resources compared to non-linear mappers, which can take up to 2 minutes of inference time per subject.

