# Resting-State fMRI (rs-fMRI)

## Definition
**Resting-State fMRI (rs-fMRI)** is a method of functional neuroimaging used to brain-map regional interactions that occur when a subject is not performing an explicit task. Scans are typically acquired while subjects are awake, instructed to lie still, close their eyes, and think of nothing.

## Physiological Mechanisms
* **Spontaneous BOLD Fluctuations:** Low-frequency ($<0.1 \text{ Hz}$) fluctuations in the blood-oxygen-level-dependent (BOLD) signal reflect intrinsic neural activity.
* **Metabolic Support:** These fluctuations correlate directly with local glucose metabolism and reflect spontaneous firing rather than purely vascular or physiological noise (breathing, cardiac cycles).
* **Functional Connectivity:** Temporal correlations between spatially distinct regions indicate functional network cooperation. Left/right homologue areas and language networks demonstrate high synchronization during rest.

## Core Networks
* **[[Default Mode Network]] (DMN):** A prominent network (including the medial prefrontal cortex, posterior cingulate cortex, and angular gyrus) that is active during rest and deactivated during goal-directed task performance.
* **Intrinsic vs. Extrinsic Systems:** rs-fMRI maps intrinsic networks responsible for self-monitoring and mental house-keeping, which share strong spatial similarities with extrinsic (task-driven) sensory and motor networks.

## Applications in Machine Learning
* **Manifold Estimation:** Because rs-fMRI captures the natural baseline state space of the brain, its marginal distribution is representative of task-driven states. It can be used as unlabeled data to trace the underlying low-dimensional brain state manifold under the [[Manifold Assumption]].
* **Augmenting Data-Poor Domains:** In [[2009 - Augmenting Feature-driven fMRI Analyses]], rs-fMRI was used as unlabeled data in [[Laplacian Regularized Ridge Regression]] to improve predictive accuracy for task features (motion, body, language), performing equivalently to task-specific unlabeled data.
* **Dynamic Forecasting:** In [[2025 - Autoregressive ConvLSTM Framework]], rs-fMRI sequences of [[Alzheimer's Disease]] patients from the [[ADNI]] dataset were modeled using [[ConvLSTM]] networks to perform [[fMRI Time Series Forecasting]], establishing its potential for biomarker discovery in neurodegenerative diseases.
* **Cross-Modality Synthesis:** In [[2024 - NeuroBOLT]], resting-state BOLD dynamics across 64 brain regions were reconstructed directly from multi-channel raw EEG signals using the [[NeuroBOLT]] dual-encoder transformer model. This was the first framework to demonstrate that electrophysiological signals at rest can synthesize corresponding whole-brain resting BOLD dynamics, including deep subcortical structures like the thalamus.
* **Task Activation Prediction:** In [[2025 - Predicting task-related brain activity with fMRI Transformer]], 4D rs-fMRI dynamics were used as inputs to a shifted-window transformer model ([[SwiFUN]]) to predict 3D volumetric task activation maps. The study showed that spatiotemporal representations learned from rest can successfully reconstruct active task states across large cohorts ([[UK Biobank]] and [[ABCD Study]]).
* **Conditional Task Synthesis:** In [[2025 - Rest2Visual]], resting connectivity priors were conditioned on 2D visual stimuli using a generative model ([[Rest2Visual]]) to synthesize voxel-wise task-evoked fMRI activations on the [[Natural Scenes Dataset]] (NSD), proving that spontaneous activity can be modulated by external input to reconstruct stimulus-aligned representations.
* **Regression-Based Mapping Comparison:** In [[2020 - Regression-based machine-learning task prediction]], functional connectivity features derived from rs-fMRI via [[Dual Regression]] were mapped to task maps using various machine learning algorithms, showing that ensemble methods like [[RFBag]] significantly outperform linear models.
* **Foundation Models Pre-training:** In [[2025 - Region-Aware Reconstruction Strategy]], resting-state scans from the [[ADHD-200]] dataset were used for self-supervised pre-training of the [[NeuroSTORM]] foundation model. The study demonstrated that incorporating anatomical boundaries using [[ROI-Guided Masking]] directly on 4D rs-fMRI volumes enables the model to extract highly discriminative representations for psychiatric classification.
* **Clinical Biomarkers:** Used to diagnose neuropsychiatric disorders, track aging, and map individual differences in behavioral trial-to-trial variability.
