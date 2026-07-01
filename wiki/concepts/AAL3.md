# AAL3 (Automated Anatomical Labelling Atlas 3)

## Definition
**AAL3** (Automated Anatomical Labelling Atlas version 3) is a standard digital atlas of the human brain, widely used to parcellate structural and functional neuroimaging scans into anatomically defined regions of interest (ROIs).

## Methodological Rationale
* **Anatomical Definition:** Unlike functional parcellation atlases (e.g. [[DiFuMo]] or Yeo networks) which are derived from BOLD signal correlations, AAL3 is based on structural sulcal and gyral anatomy.
* **Regions Covered:** Parcellates the brain into 170 regions, including detailed sub-divisions of the frontal, temporal, parietal, and occipital lobes, as well as subcortical structures (thalamus, caudate, putamen, amygdala) and cerebellar sub-regions.
* **Clinical Mapping:** Highly useful in clinical neurology and psychiatry for localizing lesions, atrophy, or functional abnormalities to specific anatomical structures.

## Application in Self-Supervised Learning
In [[2025 - Region-Aware Reconstruction Strategy]], the AAL3 atlas was used as the basis for [[ROI-Guided Masking]] in the pre-training of the [[NeuroSTORM]] foundation model:
* Spatiotemporal voxel segments within specific AAL3 domains (e.g. Frontal lobe, Cerebellum, Limbic regions) were selectively masked.
* Masking anatomically defined systems (such as the cerebellar-limbic circuits) forced the model to learn spatial and temporal relationships of coherent biological structures rather than random patterns.
