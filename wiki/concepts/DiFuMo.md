# DiFuMo (Dictionaries of Functional Modes)

## Definition
**DiFuMo** (Dictionaries of Functional Modes) is a functional brain atlas and parcellation framework learned directly from millions of functional MRI (fMRI) volumes across diverse studies. It represents brain activity as a set of sparse, localized functional modes (parcels) rather than hard anatomical boundaries.

## Methodological Foundation
* **Sparse Dictionary Learning:** Unlike structural atlases (e.g., AAL or Desikan-Killiany) based on sulcal and gyral anatomy, DiFuMo uses online dictionary learning on massive fMRI datasets to identify networks of co-activating voxels.
* **Overlapping Parcellation:** By extracting continuous, soft modes, it can model overlapping functional territories, capturing the true multi-functional nature of cortical and subcortical regions.
* **Multi-scale Resolutions:** Available at multiple dimensional resolutions ($P = 64, 128, 256, 512, 1024$ modes), allowing researchers to trade off detail against statistical power.

## Advantages in Machine Learning
* **Dimensionality Reduction:** Compresses raw fMRI voxel spaces ($10^4 - 10^5$ dimensions) into a small set of regional signals ($P \approx 64 - 256$) while retaining functional variance.
* **Generalizability:** The modes are learned across huge multi-site cohorts, making them highly generalizable across subjects, scanners, and cognitive conditions.

## Application in cross-modality Translation
In [[2024 - NeuroBOLT]], the DiFuMo atlas with $P = 64$ dimensions was used to parcellate BOLD fMRI scans:
* Compressing the fMRI sequence into 64 regions of interest (ROIs).
* Models were evaluated across primary sensory areas (cuneus, Heschl's gyrus), cognitive areas (middle frontal gyrus, anterior precuneus), and subcortical nodes (thalamus, putamen) represented by specific DiFuMo modes.
