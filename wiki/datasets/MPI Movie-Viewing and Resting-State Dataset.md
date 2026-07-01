# MPI Movie-Viewing and Resting-State Dataset

## Overview
An in-house fMRI dataset acquired by researchers at the Max Planck Institute for Biological Cybernetics and the University of Tübingen (Bartels Lab) to evaluate the alignment of brain state distributions between task-free resting states and natural movie-viewing conditions.

## Experimental Parameters
* **Cohort:** 5 healthy human volunteers.
* **Hardware:** Siemens 3T Tim Trio scanner.
* **Scan Parameters:** TR = 3.2s, voxel size $3 \times 3 \times 3 \text{ mm}^3$ (46 slices of 2.6mm width + 0.4mm gap, $64 \times 64$ in-plane resolution).
* **Length:** Each run consists of 350 time slices (volumes), lasting approximately 18.5 minutes.

## Scanning Runs (Per Subject)
1. **Labeled Movie Run:** Subject views an 18.5-minute movie clip. Continuous stimulus annotations are available.
2. **Unlabeled Movie Run:** Subject views a different 18.5-minute movie clip. No labels are provided.
3. **Resting-State Run:** Subject lies in the scanner with eyes closed and does nothing for 18.5 minutes.

## Stimulus Annotations (Labels)
The labeled movie is annotated with two classes of features:
* **Computer-Derived Features:**
  * *Temporal Contrast:* Frame-by-frame luminance changes over time.
  * *Visual Motion Energy:* The portion of temporal contrast explained by motion vector fields.
* **Human-Derived Features (Continuous average of 5 independent raters):**
  * *Color Intensity:* Subjective ratings of color vibrancy.
  * *Faces/Human Bodies:* Presence intensity of faces and human body parts.
  * *Language:* Continuous occurrence of speech and communication.

## Preprocessing Pipeline (SPM Toolbox)
1. **Slice-Time Correction:** Compensates for temporal acquisition delays between 3D volume slices.
2. **Spatial Realignment:** Corrects for minor subject head-movements.
3. **Spatial Normalization:** Normalizes coordinates to the SPM standard brain space (near MNI space).
4. **Spatial Smoothing:** Gaussian filter of 12mm Full Width at Half Maximum (FWHM).
5. **Global Scaling:** Skull-and-eye stripping followed by scaling to uniform mean intensity per slice.
6. **Temporal Filtering:** Temporal high-pass filter (cut-off at 512s) to remove low-frequency scanner drift, followed by a low-pass filter approximating the hemodynamic response function (hrf) shape to minimize acquisition noise.

## Applications
* Used in [[2009 - Augmenting Feature-driven fMRI Analyses]] to evaluate the performance of [[Laplacian Regularized Ridge Regression]] under various semi-supervised combinations.
* Also used by Shelton et al. (2009) for [[Semi-Supervised KCCA]] subspace analysis, a companion method to the [[Laplacian Regularized Ridge Regression]] approach in [[2009 - Augmenting Feature-driven fMRI Analyses]].
