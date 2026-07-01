# Graph Laplacian

## Definition
The **Graph Laplacian** (also known as the Laplacian matrix) is a matrix representation of a graph that captures the relationship between its nodes and edges. In machine learning, particularly in manifold learning and [[Semi-Supervised Learning]], it is used to discretize the continuous Laplace-Beltrami operator to capture the geometric structure of a data manifold.

## Mathematical Formulation
Let $G = (V, E)$ be a weighted graph with $m$ vertices (representing data points).
1. **Similarity Matrix ($S$):** An $m \times m$ symmetric matrix where $S_{ij} \ge 0$ represents the similarity/edge-weight between node $i$ and node $j$. For continuous vectors, it is often computed using a Gaussian RBF kernel:
   $$S_{ij} = \exp\left(-\frac{\|x_i - x_j\|^2}{2\sigma^2}\right)$$
   Typically, self-loops are omitted ($S_{ii} = 0$).
2. **Degree Matrix ($D$):** A diagonal matrix where each diagonal entry represents the sum of the weights of edges connected to that node:
   $$D_{ii} = \sum_{j=1}^{m} S_{ij}$$

Depending on normalization, the Graph Laplacian takes different forms:
* **Unnormalized Laplacian ($L_{un}$):**
  $$L_{un} = D - S$$
* **Symmetric Normalized Laplacian ($L$):**
  $$L = D^{-1/2} L_{un} D^{-1/2} = I - D^{-1/2} S D^{-1/2}$$
  This normalized version is typically preferred when degree distributions vary widely across nodes, as it scales the edge weights by the degrees of their endpoints.

## Properties and Quadratic Form
* **Symmetry and Positive Semi-definiteness:** Both $L_{un}$ and $L$ are symmetric and positive semi-definite.
* **Smoothness Measure:** For any function $f: V \to \mathbb{R}$ represented as a vector $\mathbf{f} \in \mathbb{R}^m$, the quadratic form under the unnormalized Laplacian measures how much the function values vary across connected nodes:
  $$\mathbf{f}^T L_{un} \mathbf{f} = \frac{1}{2} \sum_{i,j=1}^{m} S_{ij} (f(x_i) - f(x_j))^2$$
  If $S_{ij}$ is large (nodes $i$ and $j$ are very similar), a difference in their function values $(f(x_i) - f(x_j))^2$ is heavily penalized.
* **Symmetric Normalized Smoothness:** For the symmetric normalized Laplacian $L$, the quadratic form is:
  $$\mathbf{f}^T L \mathbf{f} = \frac{1}{2} \sum_{i,j=1}^{m} S_{ij} \left( \frac{f(x_i)}{\sqrt{D_{ii}}} - \frac{f(x_j)}{\sqrt{D_{jj}}} \right)^2$$

## Use in Manifold Regularization
Under the [[Manifold Assumption]], we assume the data points lie on a low-dimensional manifold $\mathcal{M}$. The Graph Laplacian constructed from both labeled and unlabeled data acts as a discrete approximation of the Laplace-Beltrami operator on $\mathcal{M}$. Integrating $\mathbf{f}^T L \mathbf{f}$ as a regularization term in regression objectives (like [[Laplacian Regularized Ridge Regression]]) ensures that the learned function is smooth along the manifold.
