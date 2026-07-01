# Semi-Supervised KCCA

## Definition
**Semi-Supervised Kernel Canonical Correlation Analysis (SS-KCCA)** is an extension of Kernel Canonical Correlation Analysis (KCCA) that utilizes both labeled and unlabeled data to find highly correlated representations between two different datasets (views) of the same underlying phenomena.

## Core Principles
* **Canonical Correlation Analysis (CCA):** Finds linear projections of two multidimensional variables $X$ and $Y$ that maximize their mutual correlation.
* **Kernel CCA (KCCA):** Projects data into high-dimensional Reproducing Kernel Hilbert Spaces (RKHS) to find non-linear relationships.
* **Semi-Supervised Extension:** Introduces regularization terms (e.g., using the [[Graph Laplacian]]) derived from unlabeled data to ensure that the learned projections are smooth with respect to the underlying data manifold. This aligns with the [[Manifold Assumption]].

## Application in fMRI Analysis
* **Cross-Modal Mapping:** Used to find correlation mappings between fMRI voxel patterns and continuous features of visual/auditory stimuli (such as movies).
* **Baseline and Unlabeled Data:** Incorporates unlabeled fMRI runs (e.g., subjects viewing movies without feature annotations) to construct a more robust manifold of brain activations, preventing overfitting to the specific labeled dataset.
* **Context:** Highlighted in [[2009 - Augmenting Feature-driven fMRI Analyses]] and developed by Shelton et al. (2009) as a precursor/alternative framework to [[Laplacian Regularized Ridge Regression]] for modeling complex natural stimulation data in data-poor fMRI settings.
