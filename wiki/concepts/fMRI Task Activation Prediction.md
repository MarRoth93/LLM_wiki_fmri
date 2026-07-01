# fMRI Task Activation Prediction

## Definition
**fMRI Task Activation Prediction** (also referred to as rest-to-task activation prediction) is the task of predicting an individual's 3D brain activation pattern during specific cognitive tasks from their functional brain dynamics measured during task-free [[Resting-State fMRI]] (rs-fMRI).

## Biophysical Rationale
* **Shared Network Topology:** Studies have shown that the brain's functional network architecture during active task states is highly similar to its intrinsic architecture at rest. Spontaneous BOLD fluctuations share a topological map with task-evoked networks.
* **Connectivity Fingerprints:** Individual variations in resting-state connectivity (the "functional connectome fingerprint") are stable and predict how an individual's brain will react to external stimuli or cognitive challenges.

## Clinical and Practical Significance
* **Reducing Patient Burden:** Task-based fMRI requires subjects to perform complex paradigms in the scanner, which is difficult for children, the elderly, or patients with cognitive/neurodegenerative disorders (e.g. [[Alzheimer's Disease]] or schizophrenia). Task prediction allows clinical mapping of language, motor, or emotional systems from simple resting scans.
* **Pre-surgical Mapping:** Accurate prediction of task activation maps can identify functionally vital areas (such as motor or language areas) near brain tumors to minimize surgical damage.
* **Biomarker Enrichment:** Task activation maps predicted from resting scans often show higher association with individual behavioral and psychological traits (like intelligence, age, or depression) than raw resting-state connectivity fingerprints alone.

## Technical Approaches
* **GLM-based Connectivity Mapping ([[ConnTask]]):** Predicts voxel-wise task activation by mapping resting functional connectivity features (independent components via [[Dual Regression]]) from specific seed regions or parcels.
* **Non-Linear & Ensemble Mappers ([[RFBag]] / Neural Networks):** As shown in [[2020 - Regression-based machine-learning task prediction]], mapping functional connectivity features via non-linear ensemble models like Random Forest Bagging or Neural Networks significantly improves spatial correlation and Dice Coefficient overlaps compared to linear mappers.
* **Conditional Generative Models ([[Rest2Visual]]):** Reconstructs stimulus-conditioned 3D voxel-level activation maps (e.g. visually evoked fMRI) by combining resting-state functional connectivity priors (like PCC seed correlation maps) with external visual stimuli embeddings, as evaluated on the [[Natural Scenes Dataset]] in [[2025 - Rest2Visual]].
* **Surface-based Convolutional Networks (BrainSurfCNN):** Utilizes deep convolutions on 2D cortical surface meshes, though this requires complex surface registration and excludes subcortical structures.
* **Volumetric Transformers ([[SwiFUN]]):** Learns spatiotemporal features directly from 3D MNI-space functional volumes using shifted-window self-attention ([[Swin Transformer]]), predicting voxel-wise activation maps end-to-end.

## Key Performance Indicators
Models are evaluated on two main dimensions:
1. **Overall Accuracy (Diagonal Correlation Median):** Measures the correlation between a subject's predicted map and their actual task map.
2. **Individual Specificity (Diagonality Index / Identification Success Rate):** Assesses whether the predicted map uniquely identifies that subject compared to the predicted maps of other individuals.
3. **Key Literature:** Validated at scale in [[2025 - Predicting task-related brain activity with fMRI Transformer]] on [[UK Biobank]] and [[ABCD Study]] cohorts.
