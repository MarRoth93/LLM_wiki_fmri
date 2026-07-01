# RFBag (Random Forest Bagging)

## Definition
**RFBag** (Random Forest Bootstrap Aggregation) is an ensemble machine learning algorithm used for regression and classification tasks. In functional neuroimaging, it is applied as a non-linear mapping model to predict task-evoked brain activation from resting-state connectivity features.

## Algorithmic Principles
RFBag builds upon Decision Trees by combining two main techniques:
1. **Bootstrap Aggregation (Bagging):**
   * Generates $B$ different training subsets by sampling the original dataset with replacement.
   * Trains a separate decision tree $T_b$ on each subset.
   * For regression, predictions are averaged across all trees to reduce model variance:
     $$\hat{y} = \frac{1}{B} \sum_{b=1}^{B} T_b(x)$$
2. **Random Subspace Method (Feature Bagging):**
   * At each split in a decision tree, only a random subset of features is evaluated rather than all available features. This decorrelates the trees, preventing a single highly dominant feature from making all trees structurally identical.

## Application in fMRI Task Prediction
In [[2020 - Regression-based machine-learning task prediction]], RFBag was used to map resting-state functional connectivity features to 3D task activation $z$-scores across 25 contrasts:
* **Hyperparameters:** Optimized to 100 decision trees, sampling 33 random predictors at each split, with a minimum leaf size of 5.
* **Accuracy:** Consistently out-performed the linear General Linear Model ([[ConnTask]]) and feed-forward Neural Networks (NN) in Pearson correlation ($CC$) and spatial overlap (Dice Coefficient).
* **Variance Reduction:** Because it averages predictions across multiple randomized decision pathways, it acts as a strong regularizer, preventing overfitting to scanner noise.
