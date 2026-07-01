# fMRI Foundation Model

## Definition
An **fMRI Foundation Model** is a large-scale, deep learning model trained on massive, heterogeneous functional Magnetic Resonance Imaging (fMRI) datasets using self-supervised learning. Once pre-trained, these models are designed to be fine-tuned or transferred across diverse downstream neuroimaging tasks (e.g. cognitive state decoding, psychiatric classification, and dynamic connectivity analysis) with minimal task-specific data.

## Training Paradigms
1. **Self-Supervised Learning (SSL):** Because labeled fMRI data is scarce, foundation models leverage millions of unlabeled functional frames. The core objectives are typically reconstruction-based:
   * *Masked Autoencoding (MAE):* Parts of the spatial volumes or temporal sequences are masked, and the model is trained to recover them.
   * *Autoregressive Forecasting:* Predicting future volumes from sequence history.
2. **decoding vs. Voxel-level:**
   * *ROI-level Models (e.g., BrainLM):* Voxel signals are averaged into parcellated region-of-interest (ROI) time courses before masking, which reduces computational complexity but sacrifices fine-grained spatial details.
   * *Volumetric Models (e.g., [[NeuroSTORM]]):* Process full-resolution 3D/4D spatial volumes, retaining voxel-level spatial and temporal coherence.

## Key Architectures
* **Transformers:** Utilized for temporal modeling (e.g., fMRI Transformers, SwiFT backbone) and spatial modeling (shifted-window self-attention).
* **State Space Models (SSMs):** Structured State Space Models (like Mamba) are increasingly used to process long fMRI sequences with linear-time complexity, replacing quadratic attention layers.
* **Graph Neural Networks (GNNs):** Used to model static and dynamic functional connectomes as graphs.

## Methodological Innovations
* **Masking Strategies:** Traditionally, models rely on random voxel or window masking. In [[2025 - Region-Aware Reconstruction Strategy]], the authors introduced [[ROI-Guided Masking]] using the [[AAL3]] atlas. This ensures the model reconstructs biologically coherent systems (e.g., the limbic network or cerebellum) rather than easy-to-reconstruct background voxels, yielding more robust representations for downstream classification tasks like ADHD.
