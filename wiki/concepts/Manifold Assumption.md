# Manifold Assumption

## Definition
The **Manifold Assumption** is a fundamental hypothesis in machine learning and representation learning which states that real-world high-dimensional data (lying in $\mathbb{R}^D$) concentrates on or near a lower-dimensional manifold $\mathcal{M}$ of intrinsic dimension $d \ll D$.

## Theoretical Principles
* **Dimensionality Reduction:** Instead of learning functions over the entire high-dimensional ambient space $\mathbb{R}^D$, models can focus on the low-dimensional coordinate chart of $\mathcal{M}$.
* **Geodesic Smoothness:** Distances and smoothness should be measured along the manifold (geodesic distance) rather than via straight Euclidean lines in the ambient space. For example, two points might be close in Euclidean distance but far apart if they lie on different folds of a coiled manifold.
* **Manifold Regularization:** Restricts the hypothesis space by penalizing functions that vary rapidly across the manifold:
  $$\Omega(f) = \int_{x \in \mathcal{M}} \|\nabla_{\mathcal{M}} f(x)\|^2 dp(x)$$
  In practice, this is approximated discretely using the quadratic form of the [[Graph Laplacian]]:
  $$\mathbf{f}^T L \mathbf{f} = \frac{1}{2} \sum_{i,j} S_{ij} (f(x_i) - f(x_j))^2$$

## Role in Semi-Supervised Learning
In [[Semi-Supervised Learning]], labeled data points are often too sparse to resolve the geometry of $\mathcal{M}$. Adding dense unlabeled data points allows the algorithm to trace out the manifold structure $p(x)$, which helps restrict the search space for the predictor $f(x)$ mapping to labels $y$.

## Application to fMRI
* **High Voxel Dimensionality:** fMRI volumes contain tens of thousands of voxels ($D \approx 10^4 - 10^5$). However, coordinates representing physiological brain states possess much fewer degrees of freedom.
* **Continuous Trajectories:** Brain activity transitions smoothly over time, conforming to the manifold assumption (transitions between neural activation patterns are continuous and map to smooth trajectories on a manifold).
* **Cross-Condition Manifolds:** As shown in [[2009 - Augmenting Feature-driven fMRI Analyses]], the brain state manifold is shared between task-driven visual processing (movie viewing) and task-free states ([[Resting-State fMRI]]). This enables the use of rs-fMRI to estimate the manifold and regularize the regression function.
