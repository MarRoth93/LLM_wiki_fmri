# MindEye2

## Definition
**MindEye2** is a deep learning framework designed for functional MRI decoding, specifically reconstructing viewed visual stimuli (images or video) from functional brain activity recordings. 

## Architectural Principles
* **Shared-Subject Representation:** Uses a shared-subject mapping stage to align fMRI brain responses from different individuals into a joint embedding space. This allows models to be trained on large cohorts and transferred to new subjects with as little as 1 hour of scan data.
* **Dual-Path Decoding:**
  * *Low-level Retrieval:* Projects brain activity to reconstruct pixel layouts, contrast, and spatial boundaries.
  * *High-level Semantics:* Aligns brain features with CLIP space representation, using diffusion priors (such as Stable Diffusion) to synthesize high-quality, semantically accurate natural images that match the viewed stimulus.

## Application in Inversion Benchmarking
In [[2025 - Rest2Visual]], MindEye2 was used as a downstream evaluation probe:
* Instead of decoding actual task fMRI, MindEye2 was fed synthesized BOLD maps produced by [[Rest2Visual]] from task-free resting scans.
* The successfully reconstructed images proved that the synthesized BOLD maps contained coherent spatial and semantic visual representations.
