# Functional Connectivity

## Definition
**Functional Connectivity** is defined as the temporal correlation between spatially distinct neurophysiological events. In functional neuroimaging (such as fMRI or EEG), it describes how activity in different brain regions covaries over time, indicating functional communication and network coordination.

## Characteristics
* **Model-Free Correlation:** Unlike effective connectivity, which infers causal directions of influence, functional connectivity is statistical and typically symmetric (e.g., Pearson correlation coefficient between BOLD time series).
* **Resting-State Utility:** It is widely analyzed in [[Resting-State fMRI]] (rs-fMRI) where there are no task-driven events. Spontaneous fluctuations ($<0.1 \text{ Hz}$) reveal intrinsic functional networks.
* **Structural Correlation:** Functional connectivity correlates strongly with structural connectivity (measured via Diffusion Tensor Imaging, DTI), as long-range synchronization is mediated by white matter fiber tracts.

## Key Intrinsic Networks
Spontaneous functional connectivity reveals highly reproducible networks across subjects:
* **[[Default Mode Network]] (DMN):** Correlated regions include posterior cingulate cortex, medial prefrontal cortex, and bilateral inferior parietal lobule.
* **Task-Positive Networks:** Networks like the motor network (left/right motor cortex), language network ([[Wernicke's Area]] and Broca's area), and visual networks (including motion-sensitive [[V5-MT+ Area]] and body-selective [[Extrastriate Body Area]]) remain synchronized even during task-free rest.

## Relation to Semi-Supervised Learning
In [[2009 - Augmenting Feature-driven fMRI Analyses]], the temporal correlation structures of functional networks at rest were shown to match those during active task states (viewing natural movies). This consistency supports the [[Manifold Assumption]], allowing resting-state connectivity patterns to serve as unlabeled data to regularize supervised regressors.

## Task Activation Mapping & Fingerprints
An individual's resting-state functional connectivity fingerprint is highly predictive of how their brain activates during task performance. Under frameworks like [[ConnTask]], linear models map connectivity features (derived via dual regression from group Independent Component Analysis templates) to localized task activation maps. In newer deep learning paradigms (such as [[SwiFUN]], evaluated in [[2025 - Predicting task-related brain activity with fMRI Transformer]]), models learn spatiotemporal patterns directly from volumetric functional data rather than relying on handcrafted functional connectivity features, outperforming classic connectivity-based linear models.

In addition, resting-state functional connectivity can serve as an individualized prior in conditional brain generation models (e.g. [[Rest2Visual]] on the [[Natural Scenes Dataset]]). By modulating resting connectivity priors (like PCC-seeded correlation maps) with visual stimuli features, these models generate spatially accurate, stimulus-specific activation maps that preserve subject-specific functional boundaries.


