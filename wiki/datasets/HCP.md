# HCP (Human Connectome Project)

## Overview
The **Human Connectome Project (HCP)** is a major collaborative initiative funded by the National Institutes of Health (NIH) to map the structural and functional connections of the healthy adult human brain. It provides open-access, high spatial and temporal resolution neuroimaging data from over 1,200 healthy adult participants.

## Imaging Acquisition Protocol
* **Hardware:** Custom 3-Tesla Siemens Skyra scanner (using high-gradient coils).
* **Scan Parameters:** TR = 720ms, TE = 30ms, multiband factor = 8, spatial resolution $2 \times 2 \times 2 \text{ mm}^3$ isotropic.
* **Resting-State fMRI (rs-fMRI):** Four 15-minute runs per subject (total 1 hour, 1,200 volumes per run).
* **Task fMRI (tfMRI):** Identical resolution settings. Total scan times vary by task (~5 minutes).

## Task Paradigms & Domains
HCP scans evaluate brain activation across seven cognitive domains:
1. **Working Memory:** 2-back and 0-back tasks (contrasts: BODY, FACE, PLACE, TOOL).
2. **Motor:** Hand, foot, tongue movements (contrasts: LH, RH, LF, RF, T).
3. **Language:** Math and story auditory tasks.
4. **Social:** Visual animation tasks (theory of mind).
5. **Relational:** Shape/dimension matching.
6. **Emotion:** Threat/fear faces vs shapes (similar to UK Biobank Hariri task).
7. **Gambling:** Card decision task (reward/punishment).

## Preprocessing Pipeline
* **Minimal Preprocessing:** Includes gradient distortion correction, motion correction, field-map distortion correction, structural alignment, and registration to MNI space.
* **Denoising (FIX):** Uses ICA-based artifact removal (ICA+FIX) to clean structured non-neural signals.
* **Grayordinates (CIFTI format):** Projects cortical BOLD signals onto 2D surface meshes (left/right hemispheres) while retaining subcortical structures and the cerebellum in standard 3D voxel volume grids, yielding 91,282 grayordinates.

## Applications in Task Prediction
* Used in Tavor et al. (2016) to demonstrate that resting scans predict task activation.
* In [[2020 - Regression-based machine-learning task prediction]], a cohort of 350 HCP subjects was used to evaluate [[RFBag]], Neural Networks, and GLM models. The study used grayordinates and structural maps processed via [[Dual Regression]] to compare spatial correlation and Dice Coefficients across 25 contrasts.
