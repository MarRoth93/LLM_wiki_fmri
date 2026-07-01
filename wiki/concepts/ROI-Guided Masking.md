# ROI-Guided Masking

## Definition
**ROI-Guided Masking** (also called Region-Aware Reconstruction or Atlas-Based Masking) is a self-supervised training strategy for neuroimaging models. During pre-training, it selectively masks spatial and temporal segments that correspond to predefined anatomical or functional Regions of Interest (ROIs), forcing the model to reconstruct biologically coherent brain structures.

## Comparison of Masking Strategies
In reconstruction-based self-supervised learning, models are trained to recover masked parts of the input. In functional MRI, three main masking paradigms are compared:

1. **Random Voxel/Patch Masking:** Voxels are selected randomly across space and time. This is standard in Masked Autoencoders (MAEs).
2. **Random Tube Masking:** Random spatial voxels are masked consistently across all time points.
3. **ROI-Guided Masking:** Predefined anatomical regions (e.g. from the [[AAL3]] atlas) are masked throughout the sequence.

## Performance Profiles
* **Reconstruction Loss vs. Semantic Learning:** 
  * Random masking often yields artificially low reconstruction loss (MSE) because it randomly masks non-brain background voxels. Background regions have static or zero signals, which are trivial to reconstruct.
  * ROI-guided masking yields higher reconstruction loss because it focuses strictly on brain tissue. However, it encourages the model to learn complex spatiotemporal dependencies within functional networks.
* **Downstream Gains:** As shown in [[2025 - Region-Aware Reconstruction Strategy]], pre-training a foundation model ([[NeuroSTORM]]) with ROI-guided masking on the cerebellum or limbic regions led to a 4.23% improvement in classification accuracy for ADHD on the [[ADHD-200]] dataset compared to random masking. This proves that removing coherent functional structures forces the model to learn more robust clinical features.
