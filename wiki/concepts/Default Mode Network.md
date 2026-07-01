# Default Mode Network (DMN)

## Definition
The **Default Mode Network (DMN)** is a large-scale brain network of interacting regions that is active when a person is not focused on the outside world, such as during daydreaming, mind-wandering, self-referential thought, or remembering the past.

## Anatomical Components
Core nodes of the DMN include:
* **Medial Prefrontal Cortex (mPFC):** Associated with self-referential decisions and social evaluation.
* **Posterior Cingulate Cortex (PCC) / Precuneus:** Associated with autobiographical memory and integration of emotional/cognitive processes.
* **Bilateral Inferior Parietal Lobule (IPL) / Angular Gyrus:** Associated with semantic processing and memory retrieval.
* **Medial Temporal Lobe (Hippocampal formation):** Associated with memory consolidation and future planning.

## Functional Properties
* **Task-Induced Deactivation:** DMN metabolic activity and BOLD signals typically decrease when a subject transitions from rest to goal-directed external tasks.
* **Intrinsic Coherence:** Spontaneous low-frequency BOLD fluctuations in DMN nodes are highly correlated during resting states, forming a core network identified in [[Resting-State fMRI]].

## Relevance in Semi-Supervised Learning
In [[2009 - Augmenting Feature-driven fMRI Analyses]], the authors discuss how the DMN is active during rest for "mental housekeeping" and bodily monitoring, yet shares structural and functional boundaries with task-engaged regions. This overlap allows semi-supervised models to learn shared brain states and manifold representations from both task-active and task-free states.

## Disruption in Alzheimer's Disease
The DMN is one of the primary targets of early neurodegeneration in [[Alzheimer's Disease]]. Accumulations of amyloid-beta plaques and tau tangles lead to decreased functional connectivity and coherence within core DMN nodes.
* **Forecasting Dynamics:** In [[2025 - Autoregressive ConvLSTM Framework]], the temporal dynamics of the DMN and surrounding areas in AD patients are modeled via [[fMRI Time Series Forecasting]]. By using [[ConvLSTM]] networks to predict future BOLD frames, researchers can track network disruptions and construct biomarkers for disease progression.

