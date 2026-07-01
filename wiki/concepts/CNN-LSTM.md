# CNN-LSTM

## Definition
**CNN-LSTM** is a hybrid deep learning architecture that combines Convolutional Neural Networks (CNNs) for spatial feature extraction with Long Short-Term Memory (LSTM) networks for temporal sequence modeling. It is commonly used for video analysis, visual activity recognition, and spatiotemporal sequence processing.

## Architecture Pipeline
A standard CNN-LSTM operates in a sequential, two-stage process:
1. **Spatial Feature Extraction (CNN):** Input frames $X_t$ at each time step $t$ are processed independently using a 2D CNN (often wrapped in a `TimeDistributed` layer) to extract a feature vector or low-dimensional embedding:
   $$Z_t = \text{CNN}(X_t)$$
2. **Temporal Sequence Modeling (LSTM):** The sequence of spatial embeddings $\{Z_t\}_{t=1}^T$ is flattened and fed into standard LSTM layers to model temporal transitions and correlations:
   $$H_t, C_t = \text{LSTM}(Z_t, H_{t-1}, C_{t-1})$$
3. **Output Generation:** The final hidden state $H_t$ is passed to dense/fully-connected layers to output classifications or predictions.

## Limitations in Generative Forecasting
While effective for classification tasks (where spatial details can be compressed into class labels), CNN-LSTMs face structural limitations in autoregressive generation and high-resolution sequence forecasting:
* **Spatial Disruption:** Flattening spatial feature maps $Z_t$ into vectors before feeding them into LSTMs discards the physical 2D layout. This compromises the model's ability to reconstruct spatial features.
* **Over-parameterization:** Mapping flat high-dimensional representations via fully-connected recurrent gates requires a very large number of weights, increasing computational cost and overfitting risk.
* **Separation of Space and Time:** Convolutions and recurrent steps do not interact directly, failing to capture complex spatiotemporal dynamics simultaneously.

## Application in fMRI Analysis
In [[2025 - Autoregressive ConvLSTM Framework]], a CNN-LSTM baseline (using 4 CNN layers and 2 LSTM layers) was compared to the proposed [[ConvLSTM]] model for next-frame fMRI prediction in [[Alzheimer's Disease]] patients:
* **Performance:** The CNN-LSTM achieved an intermediate reconstruction accuracy (SSIM = 0.74, PSNR = 24.99 dB), which was superior to flat LSTMs but significantly inferior to ConvLSTM2D (SSIM = 0.96, PSNR = 35.89 dB).
* **Qualitative Quality:** The predictions suffered from structural distortions and blurriness, showing the limitation of vectorizing spatial embeddings for sequence prediction.
