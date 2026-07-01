# Laplacian Regularized Ridge Regression

## Definition
**Laplacian Regularized Ridge Regression** is a semi-supervised regression method that extends standard Ridge Regression by incorporating a manifold regularization term. This term utilizes the [[Graph Laplacian]] of both labeled and unlabeled data to enforce that the learned mapping varies smoothly along the data manifold.

## Mathematical Formulation
Given:
* Labeled training data $X \in \mathbb{R}^{n \times d}$ and associated labels $y \in \mathbb{R}^n$ (assumed to be zero-mean).
* Unlabeled training data $X_u \in \mathbb{R}^{p \times d}$.
* The combined design matrix $\hat{X} = \begin{bmatrix} X \\ X_u \end{bmatrix} \in \mathbb{R}^{m \times d}$ where $m = n + p$.
* The empirical symmetric normalized [[Graph Laplacian]] $L \in \mathbb{R}^{m \times m}$ computed over $\hat{X}$.

The objective function is defined as:
$$\min_w \|X w - y\|^2 + \lambda \|w\|^2 + \gamma w^T \hat{X}^T L \hat{X} w$$

### Term Breakdown
1. **Empirical Loss Term ($\|X w - y\|^2$):** Penalizes prediction errors on the labeled training set.
2. **Ambient Regularization Term ($\lambda \|w\|^2$):** Standard [[Tikhonov Regularization]] ($L_2$ weight decay) that prevents overfitting by penalizing large weights in the ambient space.
3. **Manifold Regularization Term ($\gamma w^T \hat{X}^T L \hat{X} w$):** Penalizes rapid changes in the predicted values $f(x) = x^T w$ along the estimated manifold. Since $f(\hat{X}) = \hat{X} w$, this term evaluates to:
   $$\mathbf{f}^T L \mathbf{f} = \frac{1}{2} \sum_{i,j=1}^{m} S_{ij} (f(x_i) - f(x_j))^2$$
   where $S_{ij}$ is the similarity between sample $i$ and sample $j$. Minimizing this term forces predictions to be similar for data points that are close on the manifold.

## Closed-Form Solution
Since the objective is quadratic in $w$, it has a closed-form solution obtained by setting the gradient with respect to $w$ to zero:
$$2 X^T (X w - y) + 2 \lambda w + 2 \gamma \hat{X}^T L \hat{X} w = 0$$
$$(X^T X + \lambda I + \gamma \hat{X}^T L \hat{X}) w = X^T y$$
$$w = (X^T X + \lambda I + \gamma \hat{X}^T L \hat{X})^{-1} X^T y$$

## Application in fMRI Analysis
In [[2009 - Augmenting Feature-driven fMRI Analyses]], this framework was used to predict stimulus features from voxel activations. 
* Labeled matrix $X$ came from brain recordings during a labeled movie run.
* Unlabeled matrix $X_u$ came from [[Resting-State fMRI]] scans.
* The closed-form solution makes it highly efficient, allowing model selection over parameters $\lambda$ and $\gamma$ via grid search.
