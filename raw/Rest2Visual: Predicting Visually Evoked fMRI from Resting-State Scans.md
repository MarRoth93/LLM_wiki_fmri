## Rest2Visual: Predicting Visually Evoked fMRI from Resting-State Scans

## Chuyang Zhou

The University of Sydney chuyang.zhou@sydney.edu.au

## Daochang Liu

The University of Western Australia daochang.liu@uwa.edu.au

## Chenyu Wang

The University of Sydney chenyu.wang@sydney.edu.au

## Abstract

Understanding how spontaneous brain activity relates to stimulus-driven neural responses is a fundamental challenge in cognitive neuroscience. While task-based functional magnetic resonance imaging (fMRI) captures localized stimulus-evoked brain activation, its acquisition is costly, time-consuming, and difficult to scale across populations. In contrast, resting-state fMRI (rs-fMRI) is task-free and abundant, but lacks direct interpretability. We introduce Rest2Visual, a conditional generative model that predicts visually evoked fMRI (ve-fMRI) from resting-state input and 2D visual stimuli. It follows a volumetric encoder-decoder design, where multiscale 3D features from rs-fMRI are modulated by image embeddings via adaptive normalization, enabling spatially accurate, stimulus-specific activation synthesis. To enable model training, we construct a large-scale triplet dataset from the Natural Scenes Dataset (NSD), aligning each rs-fMRI volume with stimulus images and their corresponding ve-fMRI activation maps. Quantitative evaluation shows that the predicted activations closely match ground truth across standard similarity and representational metrics, and support successful image reconstruction in downstream decoding. Notably, the predicted maps preserve subject-specific structure, demonstrating the model's capacity to generate individualized functional surrogates. Our results provide compelling evidence that individualized spontaneous neural activity can be transformed into stimulus-aligned representations, opening new avenues for scalable, task-free functional brain modeling.

## 1 Introduction

Functional magnetic resonance imaging (fMRI) is a central neuroimaging tool for noninvasively mapping human brain function [1, 2, 3], enabling stimulus-driven neural responses to be measured across perceptual, motor, and cognitive domains with high spatial resolution. In particular, visual paradigms have revealed topographically organized representations in the cortex and hierarchical processing across visual areas [4, 5]. However, acquiring visually evoked fMRI (ve-fMRI) requires carefully synchronized experimental protocols, active subject participation, and prolonged scanning time [6, 7], posing significant barriers to large-scale or clinical deployment [8, 9, 10].

## Ziao Ji

The University of Sydney ziji4098@uni.sydney.edu.au

## Dongang Wang

The University of Sydney dongang.wang@sydney.edu.au

## Chang Xu

The University of Sydney c.xu@sydney.edu.au In contrast, resting-state fMRI (rs-fMRI) offers a task-free and widely available alternative, collected under passive conditions without stimulus delivery or behavioral demands. Despite its accessibility, rs-fMRI signals are difficult to interpret since they reflect complex mixtures of intrinsic neural fluctuations, physiological noise, and latent mental states, with no direct correspondence to external stimuli. As such, inferring functional content from rs-fMRI remains a major challenge [9, 10, 11]. Nonetheless, rs-fMRI is known to encode individual-specific and topologically stable connectivity structure [10, 12], raising the possibility that resting-state dynamics may implicitly embed taskrelevant priors that could support stimulus-conditioned activation synthesis.

While recent advances have enabled accurate decoding of visual stimuli from evoked brain activity [13, 14, 15, 16, 17, 18, 19], the inverse direction, predicting voxel-level activation from visual input, remains significantly more challenging. Existing encoding models focus exclusively on stimulus-toactivation mapping, neglecting individual brain state variability [20, 5]. Moreover, prior approaches that predict task activations from rs-fMRI typically omit visual information and operate at coarse region-level resolution [11, 21, 22, 23], limiting their capacity to synthesize fine-grained, stimulusspecific responses. These limitations leave open the question: to what extent can spontaneous and stimulus-driven brain states be jointly modeled to reconstruct individualized evoked responses?

We propose a new conditional generative formulation: synthesizing the corresponding stimulusevoked activation pattern given a resting-state fMRI volume and a visual image stimuli. This formulation enables us to probe the latent correspondence between spontaneous activity and externally driven responses, and to construct individualized ve-fMRI volumes from passive-state input. Beyond expanding the functional utility of rs-fMRI, this approach opens the door to task-free synthesis of interpretable brain activations grounded in natural image semantics.

We instantiate this formulation with Rest2Visual , a conditional generative model that synthesizes voxel-wise, stimulus-evoked activation maps from rs-fMRI and paired 2D images. Rest2Visual adopts a volumetric encoder-decoder architecture built on a 3D convolutional backbone. The encoder extracts multiscale features from resting-state volumes, while the decoder reconstructs spatially aligned ve-fMRI predictions, modulated by visual embeddings via adaptive group normalization. This architecture enables stimulus-specific semantic control over subject-specific intrinsic representations.

To train and evaluate our model, we construct a large-scale triplet dataset based on the Natural Scenes Dataset (NSD) [24], aligning each rs-fMRI volume with natural image stimuli and their corresponding ve-fMRI activation maps derived via GLM. Experiments demonstrate that Rest2Visual produces spatially accurate, semantically grounded predictions that preserve subject-specific structure and generalize well across diverse stimuli. Together, our formulation and results establish a new pathway for functional brain modeling without requiring task-based acquisition.

## 2 Related Work and Background

## 2.1 Functional MRI and Resting-State Dynamics

Functional MRI (fMRI) noninvasively measures brain activity by detecting blood-oxygen-leveldependent (BOLD) signals. While traditional fMRI studies rely on task-based paradigms to localize stimulus-evoked responses, resting-state fMRI (rs-fMRI) captures spontaneous fluctuations in the absence of external stimuli. These intrinsic dynamics reveal large-scale connectivity structure [8, 25, 26, 27], encode stable inter-individual traits [10, 28], and correlate with task-evoked activations [11, 22]. Prior work primarily uses rs-fMRI for network-level connectivity analysis or statistical prediction. In contrast, our approach leverages rs-fMRI as a subject-specific functional prior for synthesizing stimulus-conditioned, voxel-level activation patterns.

## 2.2 Modeling Visually Evoked Brain Activity

Voxel-level modeling of visually evoked activity has a long history in computational neuroscience. Early encoding models map hand-engineered features (e.g., Gabor filters, semantic tags) to fMRI responses [5, 14]. More recent models use deep neural networks to extract hierarchical visual features that better align with cortical activations [20, 29]. The release of the Natural Scenes Dataset (NSD) [24] has enabled large-scale, subject-specific modeling of stimulus-evoked responses. These studies emphasize the sparse and localized nature of ve-fMRI, especially in early visual areas, motivating architectures capable of capturing spatial precision and individual variability.

## 2.3 fMRI-to-Image Decoding and Generative Models

A parallel research line focuses on reconstructing visual stimuli from evoked fMRI. Initial methods employed Bayesian frameworks [13], while recent works leverage latent diffusion models conditioned on brain activity [16, 19, 17, 30]. These models typically assume access to task fMRI and restrict inputs to visual cortex regions (e.g., V1-V5). While informative for evaluating the semantic content of ve-fMRI, these approaches are not applicable to resting-state settings. In this work, we use image decoding as a downstream probe to assess the representational validity of our synthesized activations.

## 2.4 Resting-to-Task Mapping and Conditional Brain Generation

Recent work explores predicting task activation from rs-fMRI [11, 22, 31, 32], revealing systematic correspondence between intrinsic connectivity and task responses. However, these efforts are typically statistical and operate at region-level granularity. More recent neural approaches attempt voxel-wise prediction from resting input [21], but lack stimulus specificity. Our work introduces a conditional generative formulation that integrates rs-fMRI with visual input to predict stimulus-aligned activations. This enables spatially resolved, subject-specific, and stimulus-conditional synthesis, bridging the gap between spontaneous and task-driven brain states.

## 3 Methods

## 3.1 Dataset Construction

We construct our dataset from the Natural Scenes Dataset (NSD) [24], which provides high-resolution 7T fMRI responses from 8 healthy adults viewing thousands of natural scene images sourced from MS COCO [33]. Let S = { s 1 , . . . , s 8 } denote the set of human participants. Subjects s 1 and s 5 each completed 18 sessions (indexed by t = 1 , . . . , 18 ) containing a resting-state run, while the remaining six participants each completed 10 sessions (indexed by t = 1 , . . . , 10 ). For each subject-session pair ( s, t ) , we extract a resting-state fMRI scan x raw ( s,t ) ∈ R T × D s × H s × W s (with T time points, and D s , H s , W s denoting the depth, height and width of the 3D brain volume for subject s , respectively), and a set of stimulus-evoked fMRI beta volumes { y raw ( s,t ) i } 750 i =1 paired with visual stimuli { v ( s,t ) i } 750 i =1 , where y raw i ∈ R D s × H s × W s and v i ∈ R 3 × 425 × 425 .

Spatial Registration. To ensure spatial alignment across subjects, all volumes are registered to MNI152 space [34] via continuous interpolation and resampled to 2 mm isotropic resolution. The spatially normalized versions are denoted as x ( s,t ) , y ( s,t ) i ∈ R D × H × W ,

<!-- formula-not-decoded -->

Resting-state processing. To obtain a subject-specific resting-state connectivity prior that captures intrinsic brain organization, we compute a seed-based GLM map from the posterior cingulate cortex (PCC), a key hub in the default mode network. We define Ω brain ⊂ { 1 , . . . , D } × { 1 , . . . , H } × { 1 , . . . , W } which denotes the set of voxels within the brain, as defined by a MNI152 whole-brain mask. Let R PCC ⊂ Ω brain denote the PCC region. For each session t , we compute the PCC mean time series r ( s,t ) ( τ ) , where τ indexes fMRI time points, by averaging the BOLD signal across all voxels in the PCC region:

<!-- formula-not-decoded -->

The denoised PCC trace ˜ r ( s,t ) is obtained by temporal bandpass filtering and convolving with the canonical hemodynamic response function (HRF). A voxel-wise GLM is then fitted:

<!-- formula-not-decoded -->

where β ( s,t ) ( v ) is the regression coefficient for voxel v . We z-score the coefficient as z ( s,t ) ( v ) = β ( s,t ) ( v ) -µ ( s,t ) σ ( s,t ) , where µ ( s,t ) and σ ( s,t ) denote the mean and standard deviation of { β ( s,t ) ( v ) } v ∈ Ω brain . The resulting map z ( s,t ) ∈ R D × H × W serves as the resting-state intrinsic function map.

Stimulus-evoked data. Each stimulus image v ( s,t ) i is associated with a beta activation map y ( s,t ) i derived via trial-level GLM. To eliminate the extreme outliers introduced by NSD's liberal masking policy, we apply the MNI152 whole-brain mask as follows ˜ y ( s,t ) i ( v ) = y ( s,t ) i ( v ) 1 Ω brain ( v ) .

Final dataset. The full data pipeline can be described as a sequence of transformations, and the final dataset is organized into triplets:

<!-- formula-not-decoded -->

where T MNI is spatial normalization, R conn computes PCC-seeded connectivity, C mask applies the brain mask, and S HDF5 denotes structured storage.

## 3.2 Rest2Visual

Given a subject-session input pair ( s, t ) and a stimulus index i , the Rest2Visual model takes as input a resting-state connectivity map z ( s,t ) and a corresponding visual stimulus v ( s,t ) i , and predicts the associated stimulus-evoked activation map ˆ y ( s,t ) i . The model uses a standard conditional encoder-decoder topology based on 3D convolutions.

We denote the full model as a function f θ : ( z , v ) ↦→ ˆ y , parameterized by θ , and decomposed it into an image encoder E img : R 3 × H v × W v → R C to extract visual stimuli embedding, a volumetric encoder E vol : R D × H × W → R C L × D ′ × H ′ × W ′ to extracts multiscale volumetric features from x rest, and a conditional decoder D cond : R C L × D ′ × H ′ × W ′ , R C → R D × H × W to reconstructs spatially aligned output incorporating semantic modulation. The decoder integrates the image embedding at every scale via adaptive group normalization. The overall process can be formulized as:

<!-- formula-not-decoded -->

The model is trained to minimize voxel-wise prediction error between the generated activation ˆ y ( s,t ) i and the corresponding ground-truth beta volume ˜ y ( s,t ) i . We use a standard mean squared error (MSE) loss over all brain voxels:

<!-- formula-not-decoded -->

During training, each sample ( z ( s,t ) , v ( s,t ) i , ˜ y ( s,t ) i ) is independently drawn from the dataset D , and the loss is averaged over the batch. Model parameters θ are optimized to minimize L MSE across the dataset:

<!-- formula-not-decoded -->

## 4 Experiments

## 4.1 Dataset

We train our model in a cross-subject setting, where a single model is trained jointly on data from all 8 participants in the NSD. For evaluation, we construct a test set by uniformly sampling 1,000 subject-stimulus pairs from all subjects, ensuring even coverage across participants and stimuli. These samples are held out entirely from training and used exclusively for testing. The remaining samples are randomly split into 90% for training and 10% for validation. All splits include data from multiple sessions and reflect the full diversity of brain states and stimulus conditions.

For region-specific evaluations, we adopt two anatomical masks from Nilearn [35]. One full-brain mask obtained by downsampling the MNI152 brain mask to 2mm resolution, and one visual cortex mask covering areas V1-V5, derived from the Julich-Brain Cytoarchitectonic Atlas [36].

## 4.2 Baselines

To interpret the significance of our model's predictions, we introduce two non-parametric baselines that serve as reference points for assessing structural content and stimulus specificity.

Random baseline. This lower-bound baseline generates spatial Gaussian noise with the same shape and distribution as the target fMRI volume and treats it as the predicted output. It contains no task-relevant structure, spatial organization, or biological prior, and approximates the statistical profile of non-responsive voxels in GLM-processed fMRI [37, 38]. Comparing such unstructured outputs to the ground truth assesses whether our evaluation metrics can discriminate signal from background and whether models inadvertently overfit to spatial sparsity.

Resting baseline. This baseline uses the subject's own resting-state fMRI as prediction, without access to the stimulus or any learned mapping. It probes the extent to which intrinsic functional topology aligns with task-induced responses [26, 22]. If our model merely reproduces this structure, performance would match the resting baseline. Substantial improvements beyond it would indicate successful modulation of resting priors by visual input to yield stimulus-aligned predictions.

## 4.3 Evaluation

We evaluate our model's ability to reconstruct visually-evoked fMRI responses using a combination of voxel-level similarity metrics, representational structure preservation, contrast-based region analysis, and downstream decoding performance. All evaluations are conducted on held-out test samples.

Voxel-wise similarity metrics. We assess prediction accuracy using three standard voxel-level metrics: Pearson correlation, mean absolute error (MAE), and structural similarity index (SSIM). All fMRI volumes are first z -scored within the evaluation region to remove inter-volume scale variability and ensure comparability. Evaluation is performed over both the full brain volume and the visual cortex. Metrics are averaged across subjects and test stimuli, and reported in Table 1.

Representational similarity analysis (RSA). To assess whether the predicted fMRI volumes preserve the representational structure of stimulus responses, we compute representational dissimilarity matrices (RDMs) by measuring pairwise correlation distance between activation patterns across all samples. RSA is then quantified as the Pearson correlation between the upper triangular entries of the predicted and ground-truth RDMs [39]. This evaluates the extent to which the model captures inter-stimulus geometry, independent of voxel-wise alignment.

SNR and CNR in visual cortex. We further assess the signal concentration and spatial contrast of predicted activations using signal-to-noise ratio (SNR) and contrast-to-noise ratio (CNR) metrics, computed within the visual cortex ROI. SNR is defined as the mean activation within the ROI divided by its standard deviation; CNR measures the activation difference between the ROI and the background brain region, normalized by the ROI variance [40]. All fMRI volumes are normalized using z -scoring over the whole-brain mask. Higher values indicate sharper and more spatially localized activation patterns, and results are summarized in Figure 3.

Perceptual evaluation via visual decoding. To assess whether predicted ve-fMRI volumes retain meaningful visual information, we feed both predicted and ground-truth fMRI betas map into the MindEye2 decoder [17] to reconstruct stimuli images. We compare the reconstructions using a suite of similarity metrics across low-level (SSIM, AlexNet[41] layers) and high-level (Inception[42], CLIP[43], SwAV[44]) feature spaces. This quantifies the semantic alignment of predicted and ground-truth image reconstructions. Results are reported in Table 2.

## 4.4 Main Quantitative Results

Table 1 reports reconstruction performance across the full brain and the visual cortex. Our model achieves the highest scores across all voxel-level and representational metrics, indicating its ability to reconstruct stimulus-evoked activation maps with high spatial and structural fidelity.

Table 1: Quantitative results on full brain and visual cortex ve-fMRI prediction (mean ± std). Our model, guided by both image stimulus and resting-state priors, achieves consistently better performance, particularly in visually responsive brain areas.

| ROI                 | Method        | Pearson Corr ( ↑ )   |   RSA ( ↑ ) | MAE( ↓ )        | SSIM ( ↑ )      |
|---------------------|---------------|----------------------|-------------|-----------------|-----------------|
| Full Brain          | Random        | 0.0000 ± 0.0020      |      0.0016 | 1.4932 ± 0.0269 | 0.6022 ± 0.0861 |
| Full Brain          | Resting       | 0.0104 ± 0.0560      |      0.5472 | 2.0633 ± 0.0741 | 0.4134 ± 0.0947 |
| Full Brain          | Ours(ns-stim) | 0.1752 ± 0.0662      |      0.1054 | 1.4750 ± 0.0720 | 0.6266 ± 0.0738 |
| Full Brain          | Ours(ns-fmri) | 0.3357 ± 0.1164      |      0.6245 | 1.8644 ± 0.2538 | 0.4952 ± 0.1080 |
| Full Brain          | Ours          | 0.3861 ± 0.1238      |      0.6523 | 1.2653 ± 0.1143 | 0.6935 ± 0.0727 |
| Visual Cortex (All) | Random        | 0.0000 ± 0.0071      |      0.0024 | 2.1384 ± 0.2180 | 0.3087 ± 0.0902 |
| Visual Cortex (All) | Resting       | 0.1068 ± 0.1020      |      0.6864 | 2.1745 ± 0.2017 | 0.2707 ± 0.1008 |
| Visual Cortex (All) | Ours(ns-stim) | 0.2788 ± 0.0961      |      0.0018 | 2.9324 ± 0.2037 | 0.3209 ± 0.0724 |
| Visual Cortex (All) | Ours(ns-fmri) | 0.6089 ± 0.1527      |      0.6864 | 2.1036 ± 0.3039 | 0.4696 ± 0.1108 |
| Visual Cortex (All) | Ours          | 0.6541 ± 0.1560      |      0.8199 | 2.0350 ± 0.2991 | 0.5077 ± 0.1147 |

Figure 1: Visual comparison between predicted visually evoked fMRI maps and the NSD-provided ground truth beta maps across multiple anatomical views.

<!-- image -->

Performance improvements are especially pronounced in the visual cortex, where stimulus-driven responses are strongest. These results validate our core hypothesis: conditioning resting-state fMRI with visual stimuli enables the model to recover sparse, localized activation patterns that reflect task-evoked neural responses. The superiority over unstructured (Random) and stimulus-agnostic (Resting) baselines further confirms that the model does not merely replicate intrinsic connectivity or background noise, but captures meaningful transformations induced by external visual input.

## 4.5 rs-fMRI Prediction and Visual Stimulus Reconstruction

We assess the quality of predicted ve-fMRI beyond voxel-level quantitative metrics by analyzing their spatial patterns, signal strength, and ability to support stimulus reconstruction. These evaluations offer insight into whether the model captures meaningful, stimulus-driven neural activity.

Anatomical consistency of predicted activation maps. Figure 1 visualizes predicted ve-fMRI activations alongside ground-truth NSD beta maps. Our predictions exhibit strong alignment with expected retinotopic patterns in early visual areas, including bilateral occipital activations. Compared to the NSD maps, our results are less noisy and demonstrate sharper spatial localization, consistent with the targeted effects of conditioning. The SNR and CNR comparison in Figure 3 further confirms our model significantly improves signal clarity and contrast over both baselines and ground truth.

Perceptual integrity of reconstructed images. To assess whether predicted ve-fMRI encodes meaningful visual content, we input both predicted and ground-truth fMRI into a pretrained visual decoder (MindEye2) to reconstruct the original stimuli. As shown in Figure 2, both sets of reconstructions retain salient visual properties such as object identity, color, and layout. Table 2 quantifies these similarities across lowand high-level feature spaces. While our predictions score slightly lower than the NSD maps, this discrepancy is expected: MindEye2 is pretrained on NSD beta maps and thus optimized for their specific statistical profile. In contrast, our model produces outputs with stronger stimulus-driven signal but weaker suppression of negative or inhibitory components, which MindEye2 was not trained to decode. Consequently, the slight drop in metrics reflects a domain gap rather than loss of semantic fidelity.

Figure 3: Ours demonstrates statistically significant SNR/CNR improvements (two-sided t-test, p &lt; 1e -4 ).

<!-- image -->

Table 2: Similarity between reconstructed images and original stimuli, using either NSD-provided ve-fMRI or our predicted ve-fMRI as input. Assessing both low-level and high-level feature spaces.

| ve-   | Low-Level     | Low-Level     | Low-Level     | High-Level    | High-Level    | High-Level    |
|-------|---------------|---------------|---------------|---------------|---------------|---------------|
| fMRI  | SSIM ( ↑ )    | Alex(2) ( ↑ ) | Alex(5) ( ↑ ) | Incep ( ↑ )   | CLIP ( ↑ )    | SwAV ( ↓ )    |
| NSD   | 0.224 ± 0.156 | 0.703 ± 0.110 | 0.555 ± 0.145 | 0.647 ± 0.116 | 0.631 ± 0.126 | 0.444 ± 0.113 |
| Ours  | 0.192 ± 0.156 | 0.673 ± 0.115 | 0.512 ± 0.141 | 0.601 ± 0.114 | 0.582 ± 0.122 | 0.496 ± 0.109 |

Figure 2: Stimulus images (top row), reconstruction from ground truth ve-fMRI (middle row) and reconstruction from our predicted ve-fMRI (bottom row).

<!-- image -->

## 4.6 Visual Cortex Specific Evaluation

We further analyze the performance across individual visual areas V1-V5, using cytoarchitectonic ROIs from the Julich-Brain atlas [36] (Figure 5), to reveal the region-specific activation patterns captured by the model. These regions span early to mid-level visual processing: V1 encodes local edges and contrast, V2 represents texture and disparity, V3 and V4 are key for

| ROI   | Pearson Corr    |    RSA | SSIM            |
|-------|-----------------|--------|-----------------|
| V1    | 0.6029 ± 0.1727 | 0.7077 | 0.4650 ± 0.1111 |
| V2    | 0.6243 ± 0.1662 | 0.7501 | 0.4504 ± 0.1100 |
| V3    | 0.7068 ± 0.1657 | 0.8667 | 0.3845 ± 0.1422 |
| V4    | 0.6956 ± 0.1638 | 0.8635 | 0.4100 ± 0.1493 |
| V5    | 0.6345 ± 0.2075 | 0.7371 | 0.2921 ± 0.1442 |

Table 3: Evaluation across different visual areas. shape, color, and semantic content perception, while V5 specializes in motion [45, 46, 47, 48, 49].

As shown in Table 3, our model achieves high RSA and Pearson correlation in V3 and V4, reflecting strong preservation of structured stimulus-driven responses. These mid-level areas are closely tied to object perception, suggesting that the model effectively aligns resting-state priors with perceptual demands. While SSIM scores in V3 and V4 are a bit lower, this does not contradict our findings. SSIM emphasizes spatial accuracy, and the more distributed activation patterns in mid-level areas like V3 and V4 can yield lower SSIM even when functional responses are well preserved.

Overall, these results confirm that our model not only captures global brain activation patterns but also aligns with known functional specializations in the visual cortex, exhibiting the strongest effects in regions most critical for interpreting images. This highlights the model's capacity to bridge intrinsic brain dynamics with stimulus-specific processing in anatomically meaningful ways.

## 4.7 Individuality Preservation

Preserving individual-specific brain responses is central to our modeling objective, yet remains underexplored in existing ve-fMRI prediction frameworks. To assess whether our model maintains subject identity in predicted activation patterns, we evaluate inter-subject correlation matrices over the 125 shared stimuli observed by all participants (Figure 4). Each matrix entry reflects the Pearson correlation between predicted ve-fMRI responses of two subjects viewing the same set of images.

(a) Noisy resting-state input with valid stimulus (b) Noisy stimulus with valid resting-state input Figure 6: Ablation analysis of input modalities. (a) When resting-state input is replaced with noise, predictions collapse, underscoring the necessity of intrinsic functional structure for meaningful activation. (b) When visual stimuli are replaced with Gaussian noise, reconstructions become visually meaningless but spatially coherent, indicating strong reliance on resting-state priors and confirming that predicted fMRI faithfully encode stimulus information, although semantically meaningless. As shown in Figure 4, the predicted correlation matrix 4a closely resembles the ground truth 4b, particularly in its off-diagonal structure, where all values remain low. This structure confirms that our model produces individualized activation patterns that preserve subject-specific functional signatures, rather than collapsing to population-level averages. These findings support a key strength of our approach: by incorporating rs-fMRI as input, the model leverages individual-specific functional architecture to reconstruct personalized stimulus-evoked responses.

<!-- image -->

## 4.8 Ablation Study

To disentangle the contributions of the resting-state fMRI and visual stimulus inputs, we perform targeted ablations by replacing each modality with Gaussian noise and analyzing the resulting activation maps and corresponding image reconstructions.

Noisy rs-fMRI input (ns-fmri). When the resting-state input is replaced by spatial Gaussian noise while preserving the visual stimulus ( Ours(ns-fmri) ), performance deteriorates sharply across all metrics (Table 1), and the predicted fMRI patterns become spatially incoherent and biologically implausible. As shown in Figure 6, the corresponding image reconstructions are structurally chaotic and semantically meaningless. This is expected since our model learns to exploit subject-specific functional organization from resting-state fMRI to anchor spatial localization, and replacing it with noise entirely removes this inductive prior. The results clearly demonstrate that functional structure from rs-fMRI is indispensable for meaningful reconstruction.

Noisy stimulus input (ns-stimuli). In the other setting, we replace the RGB stimulus image with Gaussian noise while keeping the resting-state input intact ( Ours(ns-stimuli) ). Interestingly, although the input contains no semantic content, the reconstructed fMRI maps retain structured patterns and yield relatively high quantitative scores as shown in Table 1. As shown in Figure 6, the outputs are large homogeneous color blobs devoid of semantic structure which are visually similar to the noisy input image. This suggests that the model has learned to treat the presence of any visual stimulus as a signal to generate corresponding brain activity, even when the stimulus lacks meaningful content.

Figure 7: Stimuli images (top) and predicted reconstructions (bottom) for unseen stimulus.

<!-- image -->

Interpretation. This behavior reveals an important asymmetry: the model treats visual stimulus presence as a strong global modulator of activation patterns, while finer distinctions across stimuli rely on semantic content encoded in the RGB image. The relatively high scores for ns-stimuli should not be misinterpreted as semantic correctness. They arise because most ve-fMRI volumes share global features such as consistent activation in early visual cortex even across different stimuli[14, 20, 50].

## 4.9 Generalization Analysis

We evaluate the generalization ability of our model under two challenging settings: unseen visual stimuli and unseen subjects. These settings test whether the model captures transferable principles rather than overfitting to specific images or individuals.

Unseen Stimuli. We first assess whether the model can predict reliable activation patterns for novel images never seen during training. As shown in Table 4, performance remains strong across all metrics. Visual decoding of the predicted ve-fMRI (Figure 7) yields reconstructions that retain key semantic and structural content. These results suggest that the model learns to map generic visual features, rather than memorized image identities, into corresponding activation patterns. Despite never observing these stimuli before, the model produces brain responses that are both spatially accurate and perceptually aligned with the stimulus content.

Unseen Subject. We also assess generalization to a held-out subject by excluding all of their data during training. Performance drops notably, especially in representational similarity and voxel-level alignment, reflecting the model's dependence on subject-specific resting-state priors. This result is expected given that the NSD dataset includes only eight participants, limiting inter-subject diversity and making cross-subject generalization inherently difficult. The outcome underscores the importance of individual functional architecture in shaping accurate predictions.

Table 4: Generalization evaluation for unseen stimulus and subjects.

| Method                | Pearson         |    RSA | MAE             | SSIM            |
|-----------------------|-----------------|--------|-----------------|-----------------|
| Ours (Normal)         | 0.3861 ± 0.1238 | 0.6523 | 1.2653 ± 0.1143 | 0.6935 ± 0.0727 |
| Ours (Unseen stimuli) | 0.3804 ± 0.1243 | 0.6438 | 1.2639 ± 0.1130 | 0.6950 ± 0.0726 |
| Ours (Unseen subject) | 0.1361 ± 0.0430 | 0.2590 | 1.4714 ± 0.0485 | 0.6992 ± 0.0377 |

## 5 Discussion and Future Work

Weintroduce a new task paradigm for functional brain modeling: predicting visually evoked responses directly from resting-state fMRI and visual input. While most existing models rely solely on either visual stimuli or resting-state data, our approach integrates both, combining task-driven specificity with subject-dependent priors to reconstruct individualized evoked responses. By grounding evoked predictions in passive-state data, our approach enables functional inference without requiring active task participation, which is a property with strong potential for clinical and noncompliant populations.

Our model accurately reconstructs localized, stimulus-driven activation in early visual areas, while also preserving subject-specific response structure and can generalizes to unseen stimuli. These results support the hypothesis that resting-state features can be productively modulated by external input to yield functionally meaningful and individualized predictions.

The primary limitation is generalization across subjects. With only eight participants in the NSD dataset, the model has limited exposure to the full rage of inter-individual variability, which constrains its ability to synthesize accurate predictions for unseen brains.

Future work may extend this paradigm to time-resolved modeling, incorporate multi-modal inputs such as anatomical or diffusion imaging, or adapt it for developmental, aging, or clinical cohorts. Ultimately, our results highlight the feasibility of decoding evoked brain function from passive-state data, offering a new direction for functional mapping when task-based acquisition is infeasible.

## References

- [1] Seiji Ogawa, Tso-Ming Lee, Alan R Kay, and David W Tank. Brain magnetic resonance imaging with contrast dependent on blood oxygenation. proceedings of the National Academy of Sciences , 87(24):9868-9872, 1990.
- [2] Nikos K Logothetis. What we can do and what we cannot do with fmri. Nature , 453(7197): 869-878, 2008.
- [3] Russell A Poldrack, Jeanette A Mumford, and Thomas E Nichols. Handbook of functional MRI data analysis . Cambridge University Press, 2024.
- [4] Brian A Wandell and Jonathan Winawer. Imaging retinotopic maps in the human brain. Vision research , 51(7):718-737, 2011.
- [5] Thomas Naselaris, Kendrick N Kay, Shinji Nishimoto, and Jack L Gallant. Encoding and decoding in fmri. Neuroimage , 56(2):400-410, 2011.
- [6] Julien Dubois and Ralph Adolphs. Building a science of individual differences from fmri. Trends in cognitive sciences , 20(6):425-443, 2016.
- [7] Abigail S Greene, Siyuan Gao, Dustin Scheinost, and R Todd Constable. Task-induced brain state manipulation improves prediction of individual traits. Nature communications , 9(1):2807, 2018.
- [8] Bharat Biswal, F Zerrin Yetkin, Victor M Haughton, and James S Hyde. Functional connectivity in the motor cortex of resting human brain using echo-planar mri. Magnetic resonance in medicine , 34(4):537-541, 1995.
- [9] Stephen M Smith, Christian F Beckmann, Jesper Andersson, Edward J Auerbach, Janine Bijsterbosch, Gwenaëlle Douaud, Eugene Duff, David A Feinberg, Ludovica Griffanti, Michael P Harms, et al. Resting-state fmri in the human connectome project. Neuroimage , 80:144-168, 2013.
- [10] Emily S Finn, Xilin Shen, Dustin Scheinost, Monica D Rosenberg, Jessica Huang, Marvin M Chun, Xenophon Papademetris, and R Todd Constable. Functional connectome fingerprinting: identifying individuals using patterns of brain connectivity. Nature neuroscience , 18(11): 1664-1671, 2015.
- [11] I. Tavor, O. Parker Jones, R. B. Mars, S. M. Smith, T. E. Behrens, and S. Jbabdi. Task-free mri predicts individual differences in brain activity during task performance. Science , 352(6282): 216-220, 2016. doi: 10.1126/science.aad8127. URL https://www.science.org/doi/abs/ 10.1126/science.aad8127 .
- [12] Ru Kong, Jingwei Li, Csaba Orban, Mert R Sabuncu, Hesheng Liu, Alexander Schaefer, Nanbo Sun, Xi-Nian Zuo, Avram J Holmes, Simon B Eickhoff, et al. Spatial topography of individualspecific cortical networks predicts human cognition, personality, and emotion. Cerebral cortex , 29(6):2533-2551, 2019.
- [13] Thomas Naselaris, Ryan J Prenger, Kendrick N Kay, Michael Oliver, and Jack L Gallant. Bayesian reconstruction of natural images from human brain activity. Neuron , 63(6):902-915, 2009.
- [14] Kendrick N Kay, Thomas Naselaris, Ryan J Prenger, and Jack L Gallant. Identifying natural images from human brain activity. Nature , 452(7185):352-355, 2008.

- [15] Guohua Shen, Tomoyasu Horikawa, Kei Majima, and Yukiyasu Kamitani. Deep image reconstruction from human brain activity. PLoS computational biology , 15(1):e1006633, 2019.
- [16] Yu Takagi and Shinji Nishimoto. High-resolution image reconstruction with latent diffusion models from human brain activity. In Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition , pages 14453-14463, 2023.
- [17] Paul S Scotti, Mihir Tripathy, Cesar Kadir Torrico Villanueva, Reese Kneeland, Tong Chen, Ashutosh Narang, Charan Santhirasegaran, Jonathan Xu, Thomas Naselaris, Kenneth A Norman, et al. Mindeye2: Shared-subject models enable fmri-to-image with 1 hour of data. arXiv preprint arXiv:2403.11207 , 2024.
- [18] Zixuan Gong, Guangyin Bao, Qi Zhang, Zhongwei Wan, Duoqian Miao, Shoujin Wang, Lei Zhu, Changwei Wang, Rongtao Xu, Liang Hu, Ke Liu, and Yu Zhang. Neuroclips: Towards high-fidelity and smooth fMRI-to-video reconstruction. In The Thirty-eighth Annual Conference on Neural Information Processing Systems , 2024. URL https://openreview.net/forum? id=8qu52Fl1Dt .
- [19] Paul Scotti, Atmadeep Banerjee, Jimmie Goode, Stepan Shabalin, Alex Nguyen, ethan cohen, Aidan Dempster, Nathalie Verlinde, Elad Yundler, David Weisberg, Kenneth Norman, and Tanishq Abraham. Reconstructing the mind's eye: fmri-to-image with contrastive learning and diffusion priors. In A. Oh, T. Naumann, A. Globerson, K. Saenko, M. Hardt, and S. Levine, editors, Advances in Neural Information Processing Systems , volume 36, pages 24705-24728. Curran Associates, Inc., 2023. URL https://proceedings.neurips.cc/paper\_files/ paper/2023/file/4ddab70bf41ffe5d423840644d3357f4-Paper-Conference.pdf .
- [20] Daniel LK Yamins, Ha Hong, Charles F Cadieu, Ethan A Solomon, Darren Seibert, and James J DiCarlo. Performance-optimized hierarchical models predict neural responses in higher visual cortex. Proceedings of the national academy of sciences , 111(23):8619-8624, 2014.
- [21] Peter Yongho Kim, Junbeom Kwon, Sunghwan Joo, Sangyoon Bae, Donggyu Lee, Yoonho Jung, Shinjae Yoo, Jiook Cha, and Taesup Moon. SwiFT: Swin 4d fMRI transformer. In Thirty-seventh Conference on Neural Information Processing Systems , 2023. URL https: //openreview.net/forum?id=dKeWh6EzBB .
- [22] Michael W Cole, Takuya Ito, Danielle S Bassett, and Douglas H Schultz. Activity flow over resting-state networks shapes cognitive task activations. Nature neuroscience , 19(12): 1718-1726, 2016.
- [23] Gia H Ngo, Meenakshi Khosla, Keith Jamison, Amy Kuceyeski, and Mert R Sabuncu. From connectomic to task-evoked fingerprints: Individualized prediction of task contrasts from resting-state functional connectivity. In Medical Image Computing and Computer Assisted Intervention-MICCAI 2020: 23rd International Conference, Lima, Peru, October 4-8, 2020, Proceedings, Part VII 23 , pages 62-71. Springer, 2020.
- [24] Emily J Allen, Ghislain St-Yves, Yihan Wu, Jesse L Breedlove, Jacob S Prince, Logan T Dowdle, Matthias Nau, Brad Caron, Franco Pestilli, Ian Charest, et al. A massive 7t fmri dataset to bridge cognitive neuroscience and artificial intelligence. Nature neuroscience , 25(1):116-126, 2022.
- [25] Michael D Fox, Abraham Z Snyder, Justin L Vincent, Maurizio Corbetta, David C Van Essen, and Marcus E Raichle. The human brain is intrinsically organized into dynamic, anticorrelated functional networks. Proceedings of the National Academy of Sciences , 102(27):9673-9678, 2005.
- [26] Stephen M Smith, Diego Vidaurre, Christian F Beckmann, Matthew F Glasser, Mark Jenkinson, Karla L Miller, Thomas E Nichols, Emma C Robinson, Gholamreza Salimi-Khorshidi, Mark W Woolrich, et al. Functional connectomics from resting-state fmri. Trends in cognitive sciences , 17(12):666-682, 2013.
- [27] Olaf Sporns. Contributions and challenges for network models in cognitive neuroscience. Nature neuroscience , 17(5):652-660, 2014.

- [28] Linda Geerligs, Mikail Rubinov, Richard N Henson, et al. State and trait components of functional connectivity: individual differences vary with mental state. Journal of Neuroscience , 35(41):13949-13961, 2015.
- [29] Haiguang Wen, Junxing Shi, Yizhen Zhang, Kun-Han Lu, Jiayue Cao, and Zhongming Liu. Neural encoding and decoding with deep learning for dynamic natural vision. Cerebral cortex , 28(12):4136-4160, 2018.
- [30] Zijiao Chen, Jiaxin Qing, Tiange Xiang, Wan Lin Yue, and Juan Helen Zhou. Seeing beyond the brain: Conditional diffusion model with sparse masked modeling for vision decoding. In Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition , pages 22710-22720, 2023.
- [31] Javier Gonzalez-Castillo, Ziad S Saad, Daniel A Handwerker, Souheil J Inati, Noah Brenowitz, and Peter A Bandettini. Whole-brain, time-locked activation with simple tasks revealed using massive averaging and model-free analysis. Proceedings of the National Academy of Sciences , 109(14):5487-5492, 2012.
- [32] Alexander D Cohen, Ziyi Chen, Oiwi Parker Jones, Chen Niu, and Yang Wang. Regressionbased machine-learning approaches to predict task activation using resting-state fmri. Human brain mapping , 41(3):815-826, 2020.
- [33] Tsung-Yi Lin, Michael Maire, Serge Belongie, James Hays, Pietro Perona, Deva Ramanan, Piotr Dollár, and C Lawrence Zitnick. Microsoft coco: Common objects in context. In Computer vision-ECCV 2014: 13th European conference, zurich, Switzerland, September 6-12, 2014, proceedings, part v 13 , pages 740-755. Springer, 2014.
- [34] Vladimir S Fonov, Alan C Evans, Robert C McKinstry, C Robert Almli, and DL Collins. Unbiased nonlinear average age-appropriate brain templates from birth to adulthood. NeuroImage , 47:S102, 2009.
- [35] Alexandre Abraham, Fabian Pedregosa, Michael Eickenberg, Philippe Gervais, Andreas Mueller, Jean Kossaifi, Alexandre Gramfort, Bertrand Thirion, and Gaël Varoquaux. Machine learning for neuroimaging with scikit-learn. Frontiers in neuroinformatics , 8:14, 2014.
- [36] Katrin Amunts, Hartmut Mohlberg, Sebastian Bludau, and Karl Zilles. Julich-brain: A 3d probabilistic atlas of the human brain's cytoarchitecture. Science , 369(6506):988-992, 2020.
- [37] Karl J Friston, Andrew P Holmes, Keith J Worsley, J-P Poline, Chris D Frith, and Richard SJ Frackowiak. Statistical parametric maps in functional imaging: a general linear approach. Human brain mapping , 2(4):189-210, 1994.
- [38] Martin A. Lindquist. The Statistical Analysis of fMRI Data. Statistical Science , 23(4):439 464, 2008. doi: 10.1214/09-STS282. URL https://doi.org/10.1214/09-STS282 .
- [39] Nikolaus Kriegeskorte, Marieke Mur, and Peter A Bandettini. Representational similarity analysis-connecting the branches of systems neuroscience. Frontiers in systems neuroscience , 2:249, 2008.
- [40] Marijke Welvaert and Yves Rosseel. On the definition of signal-to-noise ratio and contrast-tonoise ratio for fmri data. PloS one , 8(11):e77089, 2013.
- [41] Alex Krizhevsky, Ilya Sutskever, and Geoffrey E Hinton. Imagenet classification with deep convolutional neural networks. Advances in neural information processing systems , 25, 2012.
- [42] Christian Szegedy, Wei Liu, Yangqing Jia, Pierre Sermanet, Scott Reed, Dragomir Anguelov, Dumitru Erhan, Vincent Vanhoucke, and Andrew Rabinovich. Going deeper with convolutions. In Proceedings of the IEEE conference on computer vision and pattern recognition , pages 1-9, 2015.
- [43] Alec Radford, Jong Wook Kim, Chris Hallacy, Aditya Ramesh, Gabriel Goh, Sandhini Agarwal, Girish Sastry, Amanda Askell, Pamela Mishkin, Jack Clark, et al. Learning transferable visual models from natural language supervision. In International conference on machine learning , pages 8748-8763. PmLR, 2021.

- [44] Mathilde Caron, Ishan Misra, Julien Mairal, Priya Goyal, Piotr Bojanowski, and Armand Joulin. Unsupervised learning of visual features by contrasting cluster assignments. Advances in neural information processing systems , 33:9912-9924, 2020.
- [45] Daniel J Felleman and David C Van Essen. Distributed hierarchical processing in the primate cerebral cortex. Cerebral cortex (New York, NY: 1991) , 1(1):1-47, 1991.
- [46] Brian A Wandell, Serge O Dumoulin, and Alyssa A Brewer. Visual field maps in human cortex. Neuron , 56(2):366-383, 2007.
- [47] David H Hubel and Torsten N Wiesel. Receptive fields and functional architecture of monkey striate cortex. The Journal of physiology , 195(1):215-243, 1968.
- [48] Semir M Zeki. Functional organization of a visual area in the posterior bank of the superior temporal sulcus of the rhesus monkey. The Journal of physiology , 236(3):549-573, 1974.
- [49] Semir Zeki. The representation of colours in the cerebral cortex. Nature , 284(5755):412-418, 1980.
- [50] Umut Güçlü and Marcel AJ Van Gerven. Deep neural networks reveal a gradient in the complexity of neural representations across the ventral stream. Journal of Neuroscience , 35 (27):10005-10014, 2015.