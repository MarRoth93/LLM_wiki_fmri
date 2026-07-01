# ABCD Study (Adolescent Brain Cognitive Development)

## Overview
The **Adolescent Brain Cognitive Development (ABCD) Study** is the largest longitudinal study of brain development and child health in the United States, tracking nearly 12,000 children from ages 9–10 into early adulthood. It collects structural, functional, and diffusion neuroimaging alongside extensive behavioral and genetic data.

## Imaging Acquisition Protocol
* **Hardware:** 3-Tesla scanners across 21 sites.
* **Scan Parameters:** Spatial resolution $2.4 \times 2.4 \times 2.4 \text{ mm}^3$, repetition time (TR) = 0.8s, echo time (TE) = 30ms.
* **Resting-State fMRI (rs-fMRI):** Scan duration of 5 minutes (383 volumes). Preprocessed using fMRIPrep, including slice time correction, brain extraction, MNI spatial normalization, movement regressing (aCompCor), and low-pass filtering.
* **Task-based fMRI (tfMRI):** Scan duration of 4.8 minutes (362 volumes). Focuses on the Emotional N-back (EN-back) task.

## Task Paradigms & Contrasts
The Emotional N-back task evaluates working memory (0-back vs 2-back blocks) and emotional face processing (positive, negative, and neutral faces vs place/scene blocks). The contrasts include:
1. **FACES-BASELINE (denoted as FACES):** Face blocks vs baseline.
2. **PLACES-BASELINE (denoted as PLACES):** Place blocks vs baseline.
3. **FACES-PLACES:** Face blocks vs place blocks.
4. **2BACK-0BACK:** Memory load contrast.

## Applications in Task Prediction
In [[2025 - Predicting task-related brain activity with fMRI Transformer]], a cohort of $n = 4,944$ pediatric subjects was extracted from ABCD Release 2. Models like [[SwiFUN]] were trained to predict 3D task activation maps from resting scans.
* **Overcoming Noise:** Due to compliance and motion issues common in children, the actual ABCD task activation maps demonstrated low test-retest reliability ($R \approx 0.4$). SwiFUN's predicted activation maps achieved higher accuracy than test-retest reliability, demonstrating its ability to reconstruct clean task reactivity representations from noisy data.
