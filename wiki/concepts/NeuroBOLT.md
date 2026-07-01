# NeuroBOLT (Neuro-to-BOLD Transformer)

## Definition
**NeuroBOLT** is a deep learning architecture designed for cross-modality translation from scalp electroencephalography (EEG) signals to blood-oxygen-level-dependent (BOLD) functional Magnetic Resonance Imaging (fMRI) signals. It represents a state-of-the-art framework in [[EEG-to-fMRI Synthesis]].

## Architectural Design
NeuroBOLT operates as a Sequence-to-One regression model, mapping a 16-second window of multi-channel raw EEG to a single BOLD activation value in a specific brain parcel. The architecture consists of three core components:

1. **Spatiotemporal Stream:** Finetunes the pre-trained [[LaBraM]] foundation model on patch-tokenized EEG signals, adding spatial and temporal positional embeddings to extract representation $r_{st}$.
2. **Spectral Stream (Multi-scale Spectrograms):** Applies the Short-Time Fourier Transform (STFT) across multiple window sizes to balance time and frequency resolution. Fuses the resulting spectral embeddings, which are then processed by a low-complexity [[Linear Transformer]] encoder to extract representation $r_{sp}$.
3. **Projection Head:** Integrates the two streams via element-wise summation ($r_{st} + r_{sp}$) and passes the result through a GELU activation and a linear layer to output the predicted BOLD amplitude.

## Significance in Neuroimaging
* **Resting-State Synthesis:** NeuroBOLT is the first framework to successfully translate eyes-closed resting-state fMRI from raw EEG data, using a relatively small set of 26 EEG channels.
* **Deep Brain Mapping:** Effectively maps deep subcortical regions (like the thalamus and putamen) that are typically inaccessible using standard EEG source localization due to volume conduction.
* **Generalizability:** Models trained on resting-state data show zero-shot generalization and robust transfer to task-based datasets acquired at different sites with different scanners, proving the biological validity of the learned neural-to-hemodynamic projection.
* **Key Literature:** Introduced in [[2024 - NeuroBOLT]] by Li et al.
