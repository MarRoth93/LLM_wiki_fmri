---
title: "NeuroBOLT: Resting-state EEG-to-fMRI Synthesis with Multi-dimensional Feature Mapping"
authors:
  - Yamin Li
  - Ange Lou
  - Ziyuan Xu
  - Shengchao Zhang
  - Shiyu Wang
  - Dario J. Englot
  - Soheil Kolouri
  - Daniel Moyer
  - Roza G. Bayrak
  - Catie Chang
year: 2024
venue: NeurIPS (Neural Information Processing Systems)
tags:
  - EEG-to-fMRI-synthesis
  - cross-modality-translation
  - Resting-State-fMRI
  - LaBraM
  - multi-scale-spectrogram
  - transformer
---

# NeuroBOLT: Resting-state EEG-to-fMRI Synthesis with Multi-dimensional Feature Mapping

## TL;DR
NeuroBOLT (Neuro-to-BOLD Transformer) is a deep learning framework designed to translate multi-channel scalp electroencephalography (EEG) signals into blood-oxygen-level-dependent (BOLD) fMRI time series. By learning multi-dimensional representation maps spanning temporal, spatial, and spectral domains, the model achieves state-of-the-art accuracy in synthesizing fMRI signals from unseen resting-state subjects using only 26 EEG channels. It demonstrates strong generalization capabilities, transferring effectively to task-based settings.

---

## Problem
* **fMRI Constraints:** Although fMRI offers millimeter-scale spatial resolution of whole-brain dynamics, its clinical and research application is restricted by high operation costs, immobility, and incompatibility with metal implants.
* **EEG Ambiguity:** EEG is portable, low-cost, and has millisecond temporal resolution, but volume conduction and scalp-only electrode placement lead to high spatial ambiguity, making it hard to localize signals from deep subcortical regions.
* **Limitations of Previous Translators:** Prior EEG-to-fMRI translation models were mostly tested under simple subject-specific scenarios, limited to a few task conditions (like cued eye opening/closing), and did not map subcortical regions or generalize across different experimental sites.

---

## Methodology

### 1. Task Formulation
* **Input:** A 16-second window of multi-channel EEG ($X \in \mathbb{R}^{C \times T}$) preceding the fMRI scan time point. The 16s window captures the hemodynamic response profile without assuming a pre-defined fixed Hemodynamic Response Function (HRF) delay.
* **Output:** Reconstructed BOLD value ($\hat{Y}_{p,t}$) in a specific region of interest (ROI) $p$ at time index $t$.
* **Parcellation:** Functional brain parcellation is defined using the [[DiFuMo]] atlas ($P = 64$ regions). The study evaluates 7 representative ROIs: cuneus, Heschl's gyrus, middle frontal gyrus, anterior precuneus, putamen, thalamus, and the global signal (whole-brain average).

### 2. Dual-Encoder Architecture
NeuroBOLT processes raw EEG signals using two parallel encoding streams:
* **Spatiotemporal Representation Learning Module:**
  * Uses the pretrained EEG foundation model [[LaBraM]]-base (trained on ~2,500 hours of diverse EEG data).
  * Tokenizes EEG signals into 1-second patches (token length = 200, no overlap).
  * Adds learnable spatial positional embeddings ($SE$) and temporal positional embeddings ($TE$).
  * Feeds segment embeddings into a Transformer encoder, producing spatiotemporal representation $r_{st} \in \mathbb{R}^{d_{st}}$ via average pooling.
* **Spectral Representation Learning Module (Multi-scale Spectrograms):**
  * Processes raw EEG using Short-Time Fourier Transform (STFT) with multiple window scales $w_l = w_b \times 2^l$ where $l=0,1,2,3,4$ and base window $w_b = 0.5$ seconds.
  * FFT size matches the window length at each level $l$ to produce spectrograms balancing temporal and frequency resolution.
  * Adds trainable frequency, window, and spatial embeddings.
  * Processes the fused spectrum embeddings using a **Linear Transformer Encoder** (which replaces softmax attention with a low-rank approximation to handle high token dimensionality efficiently), producing spectral representation $r_{sp} \in \mathbb{R}^{d_{sp}}$ via average pooling.

### 3. Projection Head
* Embeddings from both streams are summed ($r_{st} + r_{sp}$) and mapped through a Gaussian Error Linear Unit (GELU) followed by a linear layer to predict BOLD amplitude.
* Optimized via Mean Squared Error (MSE) loss.

---

## Findings

### 1. Efficacy in Resting-State Translation
* NeuroBOLT is the first framework to successfully reconstruct eyes-closed resting-state fMRI from raw EEG with only 26 channels.
* **Intra-Subject Prediction:** Achieved an average Pearson correlation $R = 0.531$ across ROIs, outperforming next-best encoders BIOT ($R=0.473$) and LaBraM ($R=0.484$).
* **Inter-Subject Generalization:** Achieved $R = 0.473$ on held-out unseen subjects, significantly outperforming sequence-to-sequence translation models BEIRA ($R=0.412$) and Li et al. ($R=0.419$).
* Reconstructed subcortical dynamics in deep structures like the thalamus ($R=0.453$) and putamen ($R=0.335$).

### 2. Ablation Results
* The multi-scale spectral module is the most critical component. Removing it drops performance drastically (temporal-only encoder LaBraM achieves $R = 0.151$ vs. $R = 0.473$ for full NeuroBOLT on unseen subjects).
* Increasing multi-scale levels improves performance, with 4 levels ($l_3$) achieving the optimal balance.

### 3. Cross-Condition & Cross-Site Generalization
* **Zero-Shot Transfer:** Models trained solely on resting-state data generalized to auditory task fMRI scans collected at a different site using a different scanner/EEG setup ($R = 0.380$).
* **Fine-Tuning & Joint Training:** Pre-training on resting-state followed by task fine-tuning achieved $R = 0.418$. Joint training on both datasets reached $R = 0.420$, demonstrating the stability of the learned EEG-to-BOLD mappings.

---

## Related Knowledge & Concepts
* **Pretrained Encoders:** [[LaBraM]].
* **Evaluation Frameworks:** [[EEG-to-fMRI Synthesis]], [[DiFuMo]].
* **Computational Mechanisms:** [[Linear Transformer]].
* **Neurophysiological Context:** [[Resting-State fMRI]], [[Functional Connectivity]].
