---
title: "Autoregressive ConvLSTM Framework for fMRI Time Series Forecasting in Alzheimer’s Disease"
authors:
  - Ahmed Alshembari
  - Anima Kujur
  - Zahra Monfared
year: 2025
venue: NeurIPS 2025 Workshop on Learning from Time Series for Health (TS4H)
tags:
  - fMRI
  - ConvLSTM
  - Alzheimer-s-disease
  - time-series-forecasting
  - autoregressive-modeling
  - deep-learning
---

# Autoregressive ConvLSTM Framework for fMRI Time Series Forecasting in Alzheimer’s Disease

## TL;DR
This paper introduces an autoregressive deep learning framework utilizing **ConvLSTM2D** units to forecast future brain states in [[Resting-State fMRI]] (rs-fMRI) scans of [[Alzheimer's Disease]] (AD) patients. By embedding convolutions directly inside LSTM recurrent gates, the model preserves 2D spatial coherence and temporal dynamics. Using a custom loss function that optimizes both pixel-wise accuracy and structural fidelity, the framework achieves significant performance gains over pure LSTM and CNN-LSTM models on the [[ADNI]] dataset.

---

## Problem
* **Dynamic Information Loss:** Traditional fMRI studies rely on static connectivity that assumes stationarity, missing temporal brain dynamics. Dynamic connectivity (dFC) methods are highly sensitive to noise and constrained by window size.
* **Spatial Disruption in RNNs:** Deep learning architectures like standard LSTMs require flattening high-dimensional fMRI images into vectors, discarding spatial relationships and causing parameter inflation.
* **Naïve Hybrid Inefficiencies:** Hybrid CNN-LSTM models process spatial and temporal features sequentially, but vectorizing intermediate CNN features still compromises spatial-temporal coherence.

---

## Methodology

### 1. Data and Setup
* **Dataset:** [[ADNI]] resting-state fMRI dataset (5 AD subjects, 2,026 total 3D volumes).
* **Grid Formatting:** Each 3D volume is reformatted into a $704 \times 704$ axial slice grid, with pixel intensities normalized to $[0, 1]$.
* **Sequence Input:** A sliding window of length 10 consecutive frames ($I_j, \dots, I_{j+9}$) is used to predict the next frame ($I_{j+10}$).

### 2. ConvLSTM2D Architecture
The model uses an encoder-decoder structure:
* **Encoder:** TimeDistributed 2D convolutions (Conv2D) extract spatial features, and MaxPooling2D downsamples the representation.
* **Recurrent Core:** Two stacked [[ConvLSTM]] layers (128-256 filters, kernels size $3 \times 3$) integrate convolution directly inside the LSTM gates, preserving 2D structure.
* **Decoder:** UpSampling2D restores dimensions, and a final Conv2D layer reconstructs the output.
* **Autoregressive Generation:** Future frames are predicted iteratively by feeding previous predictions back as inputs.

### 3. Custom Multi-Objective Loss Function
The model is optimized using a weighted combination of Mean Squared Error (MSE) and [[Structural Similarity Index]] (SSIM):
$$\mathcal{L} = \alpha \text{MSE} + (1 - \alpha) (1 - \text{SSIM})$$
where $\alpha \in [0, 1]$ balances pixel-wise reconstruction with structural coherence.

### 4. Baselines
* **[[CNN-LSTM]]:** Extracts features sequentially using a 4-layer CNN, flattens the output, and feeds it into stacked LSTM layers (256 units).
* **Pure LSTM:** Downsamples frames to $44 \times 44$, flattens and embeds to a 128-D vector, processes sequences using a single LSTM(128), and reconstructs back to $704 \times 704$ via a dense-upsampling decoder.

---

## Findings

### 1. Quantitative Performance
On the reserved prediction sequence, the proposed model significantly outperformed all baselines:

| Method | MSE | MAE | SSIM | PSNR (dB) |
|---|---|---|---|---|
| Pure LSTM | 0.0294 | 0.0843 | 0.4686 | 15.3236 |
| [[CNN-LSTM]] | 0.0032 | 0.0286 | 0.7400 | 24.9910 |
| **ConvLSTM2D (Proposed)** | **0.00028** | **0.0082** | **0.9621** | **35.8921** |

### 2. Qualitative Quality
* Pure LSTM predictions appeared blurred, pixelated, and failed to capture fine-grained spatial brain structures (Fig 2d).
* ConvLSTM2D achieved sharp, high-fidelity reconstructions, preserving structural contours and localized activation patterns (Fig 2b).

### 3. Cross-Validation
5-fold cross-validation confirmed the generalizability of ConvLSTM2D across subjects, achieving an average SSIM of 0.9609 and PSNR of 35.5123 dB (Table 1).

---

## Related Knowledge & Concepts
* **Pathological Targets:** Network disruptions in [[Alzheimer's Disease]] are focused within the [[Default Mode Network]] (DMN) and the hippocampus.
* **Methodologies:** [[fMRI Time Series Forecasting]], [[ConvLSTM]], [[CNN-LSTM]], [[Structural Similarity Index]].
* **Datasets:** [[ADNI]].
