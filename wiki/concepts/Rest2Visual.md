# Rest2Visual

## Definition
**Rest2Visual** is a conditional generative deep learning model designed to synthesize 3D visually evoked fMRI (ve-fMRI) activation maps from task-free [[Resting-State fMRI]] scans and a paired 2D visual stimulus. It provides a task-free alternative for voxel-level functional brain mapping.

## Model Architecture
Rest2Visual adopts a volumetric encoder-decoder topology based on 3D convolutions:
* **Image Encoder:** Extracts visual feature embeddings from input images.
* **Volumetric Encoder:** Extracts multi-scale spatiotemporal representations from resting-state functional connectivity maps.
* **Conditional Decoder:** Reconstructs spatially aligned, voxel-wise BOLD activation maps. Visual features are fused at each level of the decoder using adaptive group normalization (AdaGN) to modulate the resting-state intrinsic functional representations.
* **Loss Function:** Trained end-to-end to minimize voxel-wise Mean Squared Error (MSE) loss against trial-level GLM beta maps.

## Inputs & Preprocessing
To form the input, raw resting-state fMRI is converted into a subject-specific connectivity prior:
1. **Seed Definition:** The Posterior Cingulate Cortex (PCC), a major default mode network (DMN) hub, is selected as the seed region.
2. **GLM Mapping:** Voxel-wise regression coefficients against the PCC time course are computed and z-scored to form the 3D resting-state connectivity map ($z$).

## Validation and Applications
* **Voxel-Level Precision:** Successfully predicts retinotopic activations in visual areas V1-V5, including the motion-sensitive [[V5-MT+ Area]].
* **Individuality Preservation:** Leverages resting-state priors to ensure the synthesized activations preserve subject-specific functional boundaries rather than population averages.
* **Downstream Image Decoding:** The synthesized BOLD maps are high-fidelity enough to support downstream visual decoding using models like [[MindEye2]] to reconstruct visual stimuli.
* **Evaluation Dataset:** Validated on the [[Natural Scenes Dataset]], a high-resolution 7T [[fMRI]] dataset.
* **Key Literature:** Introduced in [[2025 - Rest2Visual]].

