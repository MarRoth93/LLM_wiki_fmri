# Swin Transformer

## Definition
The **Swin Transformer** (Shifted Window Transformer) is a hierarchical Vision Transformer backbone that computes self-attention within local, non-overlapping windows that shift in successive layers. It reduces the computational complexity of standard self-attention from quadratic to linear with respect to image size, making it suitable for dense prediction tasks like semantic segmentation and high-resolution 3D/4D medical imaging.

## Core Mechanisms
1. **Hierarchical Representation:**
   * Starts with small patch sizes and progressively merges patches in deeper layers to build a hierarchical representation, similar to convolutional neural networks (CNNs). This enables multi-scale feature extraction.
2. **Local Window Self-Attention:**
   * Standard Vision Transformers (ViTs) calculate self-attention globally across all patches, leading to quadratic complexity $O(N^2)$ with respect to patch count $N$.
   * Swin Transformer partitions the image into local, non-overlapping windows of size $M \times M$ patches. Self-attention is computed only within each local window, reducing complexity to $O(M^2 N)$, which is linear in the number of patches $N$.
3. **Shifted Window Partitioning:**
   * Computing attention only within static windows prevents communication between different windows.
   * To resolve this, Swin shifts the window partitioning scheme between consecutive layers. In layer $l$, a regular local window partition is used; in layer $l+1$, the window boundaries are shifted by $\lfloor M/2 \rfloor$ patches. This introduces cross-window connections while maintaining linear complexity.

## Application in fMRI Analysis
Functional MRI volumes contain high spatial dimensionality ($10^4 - 10^5$ voxels) across time, making standard global self-attention computationally intractable on standard GPUs.
* **4D Swin Transformer (SwiFT):** Extends the 2D Swin Transformer to 4D (3D space + 1D time), using shifted local 4D windows. This allows the network to capture spatiotemporal brain dynamics efficiently.
* **SwiFUN:** In [[SwiFUN]], a Swin Transformer backbone is combined with a U-Net decoder to extract spatiotemporal representations from [[Resting-State fMRI]] data and predict 3D task activation maps, as detailed in [[2025 - Predicting task-related brain activity with fMRI Transformer]].
