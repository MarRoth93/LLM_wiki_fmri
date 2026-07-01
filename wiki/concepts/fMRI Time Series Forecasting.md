# fMRI Time Series Forecasting

## Definition
**fMRI Time Series Forecasting** is the task of predicting future states of functional Magnetic Resonance Imaging (fMRI) data given a history of observed brain volumes. By forecasting the spatiotemporal progression of blood-oxygen-level-dependent (BOLD) signals, models can capture the dynamic transitions of neural networks.

## Core Approaches
1. **Autoregressive (AR) Modeling:** The model generates predictions step-by-step, where predicted frames are fed back into the model to forecast subsequent steps:
   $$\hat{X}_{t+1} = f(X_t, X_{t-1}, \dots, X_{t-k})$$
2. **Spatiotemporal Deep Learning:** Models combine spatial features (representing cortical regions) and temporal patterns (representing network dynamics).
   * *Architectures:* Graph Neural Networks (GNNs), [[ConvLSTM]], [[CNN-LSTM]], and fMRI Transformers.
3. **Linear State-Space Models:** Classic dynamical systems models that predict BOLD transitions using linear autoregressive equations, though they struggle to capture the complex, non-linear dynamics of biological neural networks.

## Clinical Utility
* **Early Biomaker Discovery:** Neurodegenerative diseases like [[Alzheimer's Disease]] disrupt brain dynamics long before structural atrophy occurs. Forecasting models can detect subtle disruptions in the temporal trajectory of brain networks, such as the [[Default Mode Network]] (DMN).
* **Disease Progression Modeling:** Simulating future brain states over various horizons allows researchers to construct virtual progression trajectories for patient cohorts.
* **Brain State Simulation:** Used to study how the brain transitions between states during cognitive tasks or spontaneous rest, enabling simulated interventions.

## Methodological Challenges
* **High Dimensionality & Data Sparsity:** A single fMRI volume contains thousands of voxels, while longitudinal datasets from patient cohorts remain small.
* **Noise Accumulation:** Autoregressive forecasting is prone to error accumulation during long rollouts, where small early prediction errors amplify recursively over time.
* **Non-stationarity:** BOLD signal dynamics are highly variable, influenced by breathing, motion, scanner noise, and internal state changes.
* **Key Literature:** Evaluated in [[2025 - Autoregressive ConvLSTM Framework]] on the [[ADNI]] dataset to show the superiority of ConvLSTM architectures in preserving spatial-temporal coherence.
