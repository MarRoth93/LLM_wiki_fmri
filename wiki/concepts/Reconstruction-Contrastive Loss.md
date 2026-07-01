# Reconstruction-Contrastive Loss (RC Loss)

## Definition
**Reconstruction-Contrastive (RC) Loss** is a composite loss function designed for generative and translation tasks in deep learning. It balances pixel-wise (or voxel-wise) reconstruction accuracy with subject-specific uniqueness (contrastive alignment). 

## Mathematical Formulation
Given a mini-batch of $N$ samples, let $x_i$ denote the ground-truth target image for subject $i$, and $\hat{x}_i$ denote the model's prediction. The Reconstruction-Contrastive Loss is defined as:
$$\mathcal{L}_{RC} = \mathcal{L}_{R} + \lambda \mathcal{L}_{C}$$

where:
* **Reconstruction Loss ($\mathcal{L}_{R}$):** Measures the average squared difference between predictions and targets (Mean Squared Error):
  $$\mathcal{L}_{R} = \frac{1}{N} \sum_{i=1}^{N} \|\hat{x}_i - x_i\|^2$$
* **Contrastive Loss ($\mathcal{L}_{C}$):** Penalizes the model if a subject's prediction $\hat{x}_i$ is highly similar to another subject's target $x_j$ (where $i \neq j$). It drives the representations of different subjects apart:
  $$\mathcal{L}_{C} = \frac{1}{N^2 - N} \sum_{i \neq j} \max\left(0, m - \|\hat{x}_i - x_j\|^2\right)$$
  where $m$ is a margin parameter.
* **Trade-off Parameter ($\lambda$):** Balances reconstruction and contrastive objectives. 

## Rationale in Neuroimaging
In tasks like [[fMRI Task Activation Prediction]] or [[EEG-to-fMRI Synthesis]], models trained solely on Reconstruction Loss (MSE) tend to predict the group average map. Since the group average represents a safe mathematical average with lower total error across a cohort, MSE minimization discourages the model from expressing unique, subject-specific features.
* **Reducing Cross-Subject Correlation:** Incorporating $\mathcal{L}_{C}$ forces the network to minimize off-diagonal cross-subject correlations, preserving individual characteristics.
* **Applications:** Utilized in BrainSurfCNN and [[SwiFUN]] (as evaluated in [[2025 - Predicting task-related brain activity with fMRI Transformer]]) to predict individualized task maps that successfully decode psychological traits (like depressive symptoms or age) from resting-state scans.
