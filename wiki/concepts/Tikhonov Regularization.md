# Tikhonov Regularization

## Definition
**Tikhonov Regularization** (commonly known as $L_2$ regularization or Ridge Regression in statistics) is a method of regularization for ill-posed problems. It introduces a penalty term proportional to the square of the $L_2$ norm of the parameter vector to prevent overfitting and improve numerical stability.

## Mathematical Formulation
In a linear regression setting with design matrix $X$ and target vector $y$, the standard least-squares problem:
$$\min_w \|X w - y\|^2$$
is augmented by the Tikhonov regularization term:
$$\min_w \|X w - y\|^2 + \lambda \|w\|^2$$
where $\lambda > 0$ is the regularization parameter that controls the trade-off between fitting the training data and keeping the weights small.

## General Formulation
In a more general setting, Tikhonov regularization is formulated as:
$$\|X w - y\|^2 + \|\Gamma w\|^2$$
where $\Gamma$ is the Tikhonov matrix. When $\Gamma = \sqrt{\lambda} I$, it reduces to standard $L_2$ regularization. When $\Gamma$ is chosen as a differential operator, it penalizes high-frequency derivatives of the target function, enforcing smoothness.

## Connection to Semi-Supervised Learning
In [[Semi-Supervised Learning]], Tikhonov regularization is often combined with manifold regularization:
* **Tikhonov Term ($\lambda \|w\|^2$):** Regularizes function complexity in the ambient space (independent of data geometry).
* **Manifold Term ($\gamma w^T \hat{X}^T L \hat{X} w$):** Regularizes function smoothness along the data manifold using the [[Graph Laplacian]].
* This combination is the core of [[Laplacian Regularized Ridge Regression]], used in [[2009 - Augmenting Feature-driven fMRI Analyses]].
