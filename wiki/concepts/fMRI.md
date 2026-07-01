# Functional Magnetic Resonance Imaging (fMRI)

## Definition
**Functional Magnetic Resonance Imaging (fMRI)** is a neuroimaging technique that measures brain activity by detecting changes in blood oxygenation and flow (the hemodynamic response) that occur in close temporal correlation with neural activity. The primary signal measured is the **Blood-Oxygen-Level-Dependent (BOLD)** contrast.

## Physical Principles
* **BOLD Contrast:** Active neurons require increased oxygen delivery. The ratio of oxygenated to deoxygenated hemoglobin changes local magnetic susceptibility, altering the T2*-weighted MRI signal.
* **Spatial Resolution:** Modern scanners achieve voxel sizes of $1$–$3 \text{ mm}^3$ (up to $\sim 0.8 \text{ mm}^3$ at 7T), enabling sub-regional functional mapping.
* **Temporal Resolution:** Typical repetition times (TR) range from $0.5$–$3 \text{ s}$, constrained by the sluggish hemodynamic response function (HRF) peaking at $\sim 5$–$6 \text{ s}$ post-stimulus.

## Acquisition Paradigms
* **Task-Based fMRI:** Subjects perform controlled cognitive paradigms (motor, language, visual, emotion). Activation maps are derived via General Linear Model (GLM) contrasts between task and baseline conditions.
* **[[Resting-State fMRI]] (rs-fMRI):** Subjects rest with no explicit task. Intrinsic low-frequency BOLD fluctuations reveal [[Functional Connectivity]] networks including the [[Default Mode Network]].

## Role in Machine Learning
* **Input Modality:** fMRI volumes serve as input to supervised, semi-supervised ([[Semi-Supervised Learning]]), and self-supervised models across the wiki's literature.
* **Prediction Target:** In cross-modality synthesis (e.g., [[EEG-to-fMRI Synthesis]]), fMRI BOLD signals are the prediction targets reconstructed from EEG.
* **Foundation Model Pre-training:** Large-scale fMRI corpora provide the pre-training data for [[fMRI Foundation Model]]s such as [[NeuroSTORM]].
* **Task Activation Prediction:** Resting fMRI dynamics are mapped to task-evoked activation patterns via frameworks like [[ConnTask]], [[RFBag]], [[SwiFUN]], and [[Rest2Visual]] (see [[fMRI Task Activation Prediction]]).
