# EEG-to-fMRI Synthesis

## Definition
**EEG-to-fMRI Synthesis** (also known as EEG-to-fMRI Translation) is the process of predicting or generating high spatial resolution functional Magnetic Resonance Imaging (fMRI) BOLD signals from high temporal resolution electroencephalography (EEG) recordings. 

## Biophysical Rationale
* **Complementary Modalities:** fMRI tracks slow, localized hemodynamic BOLD responses ($1 \text{ mm}^3$ spatial, $\sim 2 \text{ s}$ temporal), while EEG records rapid postsynaptic electrical potentials ($1 \text{ ms}$ temporal, poor spatial localization due to scalp volume conduction).
* **Hemodynamic Coupling:** Neuronal firing and local field potentials elicit metabolic and vascular responses, modeled traditionally via the Hemodynamic Response Function (HRF). EEG frequency band power (e.g., alpha, beta, gamma oscillations) correlates with regional BOLD fluctuations.
* **Non-invasive Virtual fMRI:** Translating EEG to fMRI provides virtual whole-brain, deep-subcortical spatial maps without the cost, immobility, and noise of MRI scanners.

## Methodological Evolution
* **Linear Regressions:** Early models used ridge regression on predefined EEG features (power bands) combined with a fixed HRF delay to predict BOLD.
* **Sequence-to-Sequence (Seq-to-Seq):** Deep learning models mapped continuous EEG time-series to fMRI BOLD sequences, though early models were restricted to task-states and subject-specific validation (training/testing on the same subject).
* **Sequence-to-One Transformers:** State-of-the-art frameworks like [[NeuroBOLT]] extract multi-channel EEG windows preceding each BOLD point, leveraging pretrained foundation models and multi-scale spectrograms to generalize across unseen subjects and resting-state conditions.

## Key Challenges
1. **Disparate Resolutions:** Mapping millisecond electrical waves to slow, delayed hemodynamic signals (5–6s peak delay, 15s recovery).
2. **Spatial Ambiguity:** Volume conduction smears electrical fields across the scalp, making deep subcortical signals (e.g. thalamic activity) hard to resolve from EEG electrodes.
3. **Data Scarcity & Site Differences:** Synchronous EEG-fMRI datasets are small and highly sensitive to scanner gradients and muscle artifacts. Models must generalize across different EEG caps, channel layouts, and scanner settings.
