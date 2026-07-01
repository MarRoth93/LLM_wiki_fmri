# LaBraM (Large Brain Model)

## Definition
**LaBraM** (Large Brain Model) is a self-supervised foundation model designed for learning generic representation maps from large-scale multi-channel electroencephalography (EEG) data. It is developed for Brain-Computer Interface (BCI) applications and general EEG analysis.

## Key Architectures & Training
* **Scale of Pretraining:** Pretrained on approximately 2,500 hours of diverse, multi-channel clinical and cognitive EEG recordings.
* **Tokenization:** Converts continuous EEG waves into discrete patch tokens. By dividing each channel's time-series into segment windows (e.g. 1 second with no overlap), the network treats multi-channel signals as uniform 2D grids of patches.
* **Neural Architecture:** Built on a standard Transformer encoder Backbone.
* **Self-Supervised Objective:** Uses masked autoencoder (MAE) or vector-quantized token prediction tasks to reconstruct masked EEG patches, forcing the model to learn spatial (inter-channel) and temporal (intra-channel) dependencies.

## Role in EEG Translation
LaBraM acts as a robust spatiotemporal feature extractor:
* **Finetuning:** Because it has learned generic representations of brain electrical dynamics, its pre-trained weights can be loaded and finetuned on downstream tasks with small sample sizes.
* **NeuroBOLT Integration:** In [[2024 - NeuroBOLT]], the spatiotemporal module loaded pretrained LaBraM-base weights to encode 16-second EEG windows. Positional and channel spatial embeddings were added to resolve temporal-spatial details, which were then mapped to BOLD fMRI signals.
