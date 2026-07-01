# Wiki Lint Report
**Date:** 2026-06-12
**Auditor:** Automated Lint Pipeline (Rules §5A–§5C)

---

## Summary Statistics

| Metric | Value |
|---|---|
| Paper pages | 7 |
| Concept pages | 38 |
| Dataset pages | 7 |
| Brainstorm pages | 0 |
| **Total pages** | **52** |
| Total wikilink occurrences | 298 |
| Unique wikilink targets | 52 |
| Orphan pages (zero inbound links) | **0** |
| Missing targets (dangling wikilinks) | **0** (post-fix) |
| Self-referencing pages | **0** |
| Min inbound links per page | **2** |

---

## Step A: Structural Integrity

### A1. Orphan Hunt
**Result:** ✅ No orphan pages found. Every `.md` file across `papers/`, `concepts/`, and `datasets/` has ≥2 inbound `[[wikilinks]]`.

### A2. Missing Concepts — Issues Found & Fixed

#### Issue 1: `[[fMRI]]` — No corresponding page
- **Occurrences:** 1 (in [[2009 - Augmenting Feature-driven fMRI Analyses]])
- **Fix:** Created `wiki/concepts/fMRI.md` — a comprehensive stub covering BOLD contrast physics, acquisition paradigms (task-based vs. [[Resting-State fMRI]]), and the role of fMRI as input/target modality across the wiki's ML literature. Densely linked to [[Functional Connectivity]], [[Default Mode Network]], [[Semi-Supervised Learning]], [[EEG-to-fMRI Synthesis]], [[fMRI Foundation Model]], [[NeuroSTORM]], [[ConnTask]], [[RFBag]], [[SwiFUN]], [[Rest2Visual]], and [[fMRI Task Activation Prediction]].

#### Issue 2: `[[Shelton et al. 2009]]` — Dangling citation-style link
- **Occurrences:** 1 (in [[MPI Movie-Viewing and Resting-State Dataset]])
- **Fix:** Replaced with a descriptive reference linking to [[Semi-Supervised KCCA]], [[Laplacian Regularized Ridge Regression]], and [[2009 - Augmenting Feature-driven fMRI Analyses]]. The Shelton et al. companion paper uses the same dataset and is discussed in the 2009 paper page.

### A3. Weak Nodes Strengthened

The following pages had only 1 inbound link before the audit. Links were added from semantically appropriate pages:

| Page | Inbound Links (Before → After) | Link Added From |
|---|---|---|
| [[V5-MT+ Area]] | 1 → 3 | [[Rest2Visual]] (concept), [[Functional Connectivity]] |
| [[NeuroBOLT]] (concept) | 1 → 2 | [[Resting-State fMRI]] |
| [[Reconstruction-Contrastive Loss]] | 1 → 2 | [[SwiFUN]] |
| [[MPI Movie-Viewing and Resting-State Dataset]] | 1 → 2 | [[Semi-Supervised Learning]] |
| [[Extrastriate Body Area]] | 2 → 3 | [[Functional Connectivity]] |

---

## Step B: Epistemic Consistency

### B1. Contradiction Check

**Result:** ✅ No contradictions found. All evaluative claims across the wiki form a consistent **chronological progression** of methodological improvement:

#### Task Activation Prediction Performance Ladder
All papers agree on this ordering (from weakest to strongest):

```
GLM / ConnTask (2020 baseline)
  < RFBag / Neural Networks (2020, non-linear ensemble)
    < SwiFUN / Swin Transformer (2025, volumetric deep learning)
```

- [[2020 - Regression-based machine-learning task prediction]]: Establishes ConnTask (GLM) as viable but limited baseline; RFBag significantly outperforms.
- [[2025 - Predicting task-related brain activity with fMRI Transformer]]: SwiFUN significantly outperforms both ConnTask and BrainVolCNN.
- The [[ConnTask]] concept page correctly documents this hierarchy without contradiction.

#### fMRI Time Series Forecasting Performance Ladder
```
Flat LSTM (baseline)
  < CNN-LSTM (intermediate)
    < ConvLSTM2D (best, SSIM=0.96)
```

- Claims in [[2025 - Autoregressive ConvLSTM Framework]], [[CNN-LSTM]], and [[ConvLSTM]] are mutually consistent.

#### Cross-Modality Synthesis
- [[NeuroBOLT]] is correctly described as "state-of-the-art" in [[EEG-to-fMRI Synthesis]] (2024).
- [[Rest2Visual]] operates in a different domain (resting-to-task visual fMRI synthesis, 2025) and does not compete with NeuroBOLT. No overlap or contradiction.

#### Foundation Models
- [[NeuroSTORM]] is described as "state-of-the-art" general-purpose [[fMRI Foundation Model]].
- [[2025 - Region-Aware Reconstruction Strategy]] correctly describes its extension (ROI-Guided Masking) as an improvement (+4.23% ADHD classification).
- No prior foundation model pages exist to contradict.

### B2. Potential Debate: ConnTask Specificity vs. Accuracy
- **Nuance noted:** [[ConnTask]] achieves the **highest identification success rates** (individual specificity) despite having the **lowest reconstruction accuracy**. This is documented in the ConnTask page and is not a contradiction — it reflects the precision/recall trade-off between localized linear features and global non-linear models.
- **Status:** No fix needed. Both claims are empirically supported.

---

## Step C: Gap Report

### Knowledge Gaps & Recommended Next Papers

Based on the audit, the following 5 knowledge gaps represent the most impactful areas for expanding the wiki:

#### 1. 🧠 Diffusion-Based Generative Models for fMRI
**Gap:** [[Rest2Visual]] uses a deterministic encoder-decoder. The wiki has no coverage of diffusion models (DDPM, score-based) applied to fMRI synthesis or reconstruction. Diffusion-based approaches (e.g., Brain-Diffuser, MindDiffuser) represent the current frontier in neural image reconstruction.
**Search Query:** `"diffusion model" fMRI brain decoding visual reconstruction 2024 2025`

#### 2. 🔗 Dynamic Functional Connectivity
**Gap:** [[Functional Connectivity]] currently covers only static (full-session) connectivity. Dynamic FC — windowed correlation, time-varying graph networks, and state-switching models — is a major field with direct relevance to [[fMRI Time Series Forecasting]] and [[Alzheimer's Disease]] progression tracking.
**Search Query:** `"dynamic functional connectivity" fMRI "sliding window" OR "time-varying" deep learning 2023 2024`

#### 3. 📊 BrainLM and ROI-Level Foundation Models
**Gap:** [[fMRI Foundation Model]] mentions BrainLM and Brain-JEPA as ROI-level alternatives to [[NeuroSTORM]], but neither has a dedicated concept page. Understanding their trade-offs (computation vs. spatial fidelity) would deepen the voxel-vs-ROI debate.
**Search Query:** `BrainLM "foundation model" fMRI self-supervised pre-training 2024`

#### 4. 🧪 Contrastive Learning for fMRI Representation
**Gap:** [[Reconstruction-Contrastive Loss]] is the only contrastive method documented. The broader landscape of contrastive learning in neuroimaging (SimCLR on fMRI, BrainCLIP, neural contrastive predictive coding) is absent.
**Search Query:** `contrastive learning fMRI representation "self-supervised" brain encoding 2023 2024 2025`

#### 5. 🏥 Clinical Translation & Prospective Validation
**Gap:** All 7 papers use retrospective data. There is no coverage of prospective clinical validation studies that test rest-to-task prediction in real neurosurgical planning, pre-surgical language mapping, or clinical decision support pipelines.
**Search Query:** `"resting state fMRI" "task prediction" clinical validation "pre-surgical" OR "surgical planning" 2022 2023 2024`

---

## Appendix: Full Inbound Link Distribution

| Inbound Links | Pages |
|---|---|
| 2 | fMRI, Linear Transformer, MPI Movie-Viewing and Resting-State Dataset, NeuroBOLT (concept), Reconstruction-Contrastive Loss, Structural Similarity Index, Superior Temporal Sulcus, Tikhonov Regularization |
| 3 | DiFuMo, Extrastriate Body Area, fMRI Foundation Model, HCP, LaBraM, Lateral Occipital Complex, Semi-Supervised KCCA, Wernicke's Area |
| 4 | EEG-to-fMRI Synthesis, fMRI Time Series Forecasting, Functional Connectivity, Semi-Supervised Learning, Swin Transformer |
| 5 | AAL3, ADHD-200, CNN-LSTM, Dual Regression, fMRI Task Activation Prediction, MindEye2, Natural Scenes Dataset, Rest2Visual, 2024 - NeuroBOLT, 2025 - Rest2Visual |
| 6 | ADNI, UK Biobank, 2020 - Regression-based machine-learning task prediction, 2025 - Region-Aware Reconstruction Strategy |
| 7 | ABCD Study, Graph Laplacian, NeuroSTORM, RFBag, ROI-Guided Masking |
| 8 | Alzheimer's Disease, ConnTask, Default Mode Network, Manifold Assumption, 2025 - Autoregressive ConvLSTM Framework |
| 9 | ConvLSTM, SwiFUN, 2025 - Predicting task-related brain activity with fMRI Transformer |
| 11 | Laplacian Regularized Ridge Regression |
| 15 | 2009 - Augmenting Feature-driven fMRI Analyses |
| 19 | Resting-State fMRI |
