# UK Biobank

## Overview
The **UK Biobank** is a large-scale biomedical database and research resource containing in-depth genetic, physical, and environmental health information from half a million UK participants aged 40–69. It features a massive neuroimaging repository with structural MRI, resting-state fMRI (rs-fMRI), and task-based fMRI (tfMRI) data.

## Imaging Acquisition Protocol
* **Hardware:** 3-Tesla Siemens Skyra scanner.
* **Scan Parameters:** Spatial resolution $2.4 \times 2.4 \times 2.4 \text{ mm}^3$, repetition time (TR) = 0.735s, echo time (TE) = 39ms.
* **Resting-State fMRI (rs-fMRI):** Scan duration of 6 minutes (490 volumes). Preprocessing includes motion correction, intensity normalization, high-pass filtering, and ICA+FIX cleanup to remove structured noise.
* **Task-based fMRI (tfMRI):** Scan duration of 4 minutes (332 volumes). Focuses on the Hariri emotion task (faces/shapes matching).

## Task Paradigms & Contrasts
During the Hariri task, participants view blocks of faces (expressing anger or fear) or simple shapes. The primary contrasts estimated include:
1. **FACES-BASELINE (denoted as FACES):** Highlights activation during face viewing compared to rest.
2. **SHAPES-BASELINE (denoted as SHAPES):** Highlights activation during shape viewing compared to rest.
3. **FACES-SHAPES:** Contrasts face viewing directly with shape viewing, isolating face-specific cognitive processing (e.g. amygdalar and fusiform activations).

## Applications in Task Prediction
In [[2025 - Predicting task-related brain activity with fMRI Transformer]], a cohort of $n = 7,038$ adult participants was extracted from the UK Biobank database. The resting-state scans were used as input to [[SwiFUN]] to predict 3D task activation maps ($z$-statistics) for the FACES, SHAPES, and FACES-SHAPES contrasts. The predicted maps successfully decoded age, sex, depressive severity (PHQ-9), and neuroticism (N-12).
