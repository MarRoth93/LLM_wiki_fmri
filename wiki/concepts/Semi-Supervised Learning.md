# Semi-Supervised Learning (SSL)

## Definition
**Semi-Supervised Learning (SSL)** is a machine learning paradigm that combines a small amount of labeled data with a large amount of unlabeled data during training. It sits between supervised learning (all data labeled) and unsupervised learning (no data labeled).

## Key Assumptions
To leverage unlabeled data to infer the conditional distribution $p(y|x)$ from the marginal distribution $p(x)$, SSL algorithms rely on specific structural properties of the data space:
1. **Smoothness Assumption:** If two points $x_1, x_2$ are close in a high-density region of the input space, their corresponding labels $y_1, y_2$ should be close.
2. **Cluster Assumption:** Data points tend to form clusters. Points in the same cluster are more likely to share the same label. (Equivalently, the decision boundary should lie in low-density regions).
3. **[[Manifold Assumption]]:** High-dimensional data lie on a lower-dimensional manifold. The target function $f(x)$ varies smoothly along this manifold.

## Core Techniques
* **Graph-Based Regularization:** Constructs a graph where nodes represent data points (labeled and unlabeled) and edge weights represent similarities. Regularization is enforced using the [[Graph Laplacian]] to penalize large label changes between highly similar nodes.
  * *Examples:* Label Propagation, [[Laplacian Regularized Ridge Regression]] (used in [[2009 - Augmenting Feature-driven fMRI Analyses]]).
* **Subspace / Canonical Correlation Analysis:** Finds shared low-dimensional subspaces between multiple views or modalities.
  * *Examples:* [[Semi-Supervised KCCA]] (applied to fMRI by Shelton et al., 2009).

## Application to fMRI
* **Scanner/Label Constraints:** fMRI datasets are naturally data-poor due to scan time limits and the manual labor of annotating complex continuous stimuli (e.g., movies).
* **Resting-State Utility:** In [[2009 - Augmenting Feature-driven fMRI Analyses]], resting-state BOLD activity was successfully used as the unlabeled component on the [[MPI Movie-Viewing and Resting-State Dataset]]. The study proved that spontaneous activity shares the same underlying manifold as task-driven activity, allowing SSL to improve regression accuracy without additional stimulus-driven scans.
