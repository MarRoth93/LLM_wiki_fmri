# SwiFUN (Swin fMRI UNet Transformer)

## Definition
**SwiFUN** (Swin fMRI UNet Transformer) is an end-to-end deep learning framework designed for volumetric functional MRI analysis. It predicts 3D task activation maps directly from 4D [[Resting-State fMRI]] scans by merging a spatiotemporal transformer backbone with a hierarchical U-Net decoder.

## Architectural Components
As illustrated in [[2025 - Predicting task-related brain activity with fMRI Transformer]], SwiFUN consists of two main sections:

1. **Swin 4D fMRI Transformer Encoder:**
   * Utilizes shifted window-based self-attention ([[Swin Transformer]]) to process 3D volumes across time.
   * Partitions the input fMRI volumes into local 3D patches. Attention is calculated within non-overlapping local windows, which are shifted in successive layers to enable cross-window connections.
   * The temporal dimension is treated as a channel dimension at the input stage to learn spatiotemporal patterns.
2. **UNET Decoder with Skip Connections:**
   * Translates low-resolution latent spatiotemporal representations back into high-resolution 3D images.
   * Employs skip connections to transfer hierarchical feature maps from the Swin encoder layers directly to the decoder. This preserves spatial details and improves training stability.
   * Sigmoid/Linear outputs generate voxel-wise task reactivity values ($z$-statistics) across the brain.

## Optimization Strategy
SwiFUN is optimized using a hybrid objective that combines reconstruction and subject-specific distinctiveness:
* **[[Reconstruction-Contrastive Loss]] (RC Loss):**
  $$\mathcal{L}_{RC} = \mathcal{L}_{\text{MSE}} + \lambda \mathcal{L}_{\text{Contrastive}}$$
  The contrastive term forces the predicted task map of a subject to be more similar to their actual task map than to those of other subjects.

## Key Performance Advantages
* **Volumetric Consistency:** Operates directly on MNI-space volumetric data. Unlike surface-based convolutional networks (like BrainSurfCNN), SwiFUN preserves 3D spatial adjacency relationships, making it capable of predicting subcortical activations (e.g. in the amygdala or thalamus).
* **Clinical/Pediatric Robustness:** In pediatric cohorts (like the [[ABCD Study]]), SwiFUN's predicted task maps surpassed the test-retest reliability of the actual task scans. This indicates that it can act as a denoising filter, reconstructing clean task reactivity maps from noisy resting scans.
