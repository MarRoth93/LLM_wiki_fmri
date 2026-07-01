# V5-MT+ Area

## Definition
The **V5-MT+ Area** (Visual Area 5 / Middle Temporal) is a highly specialized region of the extrastriate visual cortex in the primate brain. It plays a critical role in the perception of visual motion and the integration of local motion signals into global visual flow.

## Functional Characteristics
* **Motion Selectivity:** Neurons in V5/MT+ are tuned to the direction and speed of moving visual stimuli.
* **Hemodynamic Signature:** Shows strong blood-oxygen-level-dependent (BOLD) signal increases in response to moving patterns, optic flow, and dynamic visual displays compared to static images.
* **Deactivation / Negative Weights:** In studies analyzing foveal vs. peripheral representations, task-related activation in V5/MT+ can correlate with relative reductions of signal in the central foveal representations of early visual areas (V1-V3) during global flow processing.

## Validation in fMRI Regression
In [[2009 - Augmenting Feature-driven fMRI Analyses]], the motion feature in a movie stimulus was used to train regressors mapping fMRI signals to motion energy:
* **Feature Weights:** The regression weight maps successfully localized the motion processing area V5/MT+ in the subjects' brains.
* **Semi-Supervised Boost:** The localization of positive weights in V5/MT+ and negative weights in the occipital poles (representing foveal early visual areas) became significantly clearer and more robust when [[Resting-State fMRI]] data was added via [[Laplacian Regularized Ridge Regression]] (Exp C) compared to standard supervised regression (Exp A).
