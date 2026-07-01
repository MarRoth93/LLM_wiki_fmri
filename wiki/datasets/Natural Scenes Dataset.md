# Natural Scenes Dataset (NSD)

## Overview
The **Natural Scenes Dataset (NSD)** is a massive, high-resolution functional neuroimaging database designed to bridge cognitive neuroscience and artificial intelligence. It features high-field 7-Tesla fMRI scans of subjects viewing thousands of complex, color natural scene images.

## Acquisition and Parameters
* **Scanner:** 7-Tesla Siemens Magnetom scanner.
* **Spatial Resolution:** $1.8 \text{ mm}$ isotropic resolution.
* **Cohort:** 8 healthy adult subjects.
* **Visual Stimuli:** Subjects viewed up to 10,000 distinct natural scene images selected from the MS COCO dataset, with each image presented 3 times across multiple sessions.
* **Scan Volume:** Each subject completed 30–40 scan sessions, yielding massive, subject-specific evoked BOLD activation maps.

## Data Modalities
1. **Visually Evoked fMRI (ve-fMRI):** Trial-level beta activation maps derived from a GLM, capturing localized responses to individual natural images.
2. **Resting-State fMRI (rs-fMRI):** Resting runs collected within the same sessions, providing task-free functional connectivity baselines. Subjects completed 10–18 sessions with rs-fMRI scans.
3. **High-resolution Structural MRI:** Structural scans used for surface reconstruction and spatial normalization.

## Significance in Brain Decoding and Encoding
NSD is the gold standard dataset for:
* **Encoding Models:** Mapping natural image visual features to voxel-wise brain activations.
* **Visual Decoding:** Reconstructing viewed natural scenes from visual cortex activity (e.g. V1-V5) using models like [[MindEye2]].
* **Resting-to-Task Synthesis:** In [[2025 - Rest2Visual]], NSD was used to construct a triplet dataset (resting prior, visual stimulus, evoked BOLD map) to train [[Rest2Visual]] to synthesize task-evoked activity from resting scans.
