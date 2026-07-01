# NeuroSTORM

## Definition
**NeuroSTORM** (Neuroimaging Foundation Model with Spatial-Temporal Optimized Representation Modeling) is a state-of-the-art general-purpose foundation model for functional MRI (fMRI) analysis. It is designed to learn spatiotemporal representations directly from full-resolution 4D fMRI volumes.

## Architecture
NeuroSTORM utilizes an encoder-decoder architecture optimized to scale to high-dimensional volumetric datasets:
* **Mamba Backbone:** Leverages a Shifted-Window Mamba (SWM) backbone, which combines linear-time State Space Models (SSMs) with shifted spatial window attention. This replaces standard Transformer self-attention, enabling linear scaling with sequence length while capturing local and global brain patterns.
* **Voxel-Level Resolution:** Avoids averaging voxels into pre-defined parcels, processing full 4D MNI-space brain volumes to retain localized spatial details.
* **Pre-training Corpus:** Trained on a large-scale dataset of over 28 million functional frames from 50,000+ subjects across major public neuroimaging databases, including the [[UK Biobank]], [[ABCD Study]], and Human Connectome Project (HCP).

## Masking & Training Objectives
In its original formulation, NeuroSTORM uses three self-supervised masked autoencoding strategies:
1. **Random Voxel Masking:** Randomly selected voxels in both space and time.
2. **Random Tube Masking:** Random spatial voxels are masked consistently across all time points.
3. **Random Window Masking:** Contiguous 3D spatial blocks with randomly masked time points.

## Extensions
In [[2025 - Region-Aware Reconstruction Strategy]], the NeuroSTORM framework was extended with an atlas-based [[ROI-Guided Masking]] strategy. Rather than masking random blocks (which often include background non-brain voxels), it utilizes the [[AAL3]] atlas to selectively mask anatomically coherent regions, improving downstream ADHD classification.
