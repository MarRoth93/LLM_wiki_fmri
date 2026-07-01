# Linear Transformer

## Definition
A **Linear Transformer** is a variant of the standard Transformer architecture that reduces the computational complexity of the self-attention mechanism from quadratic ($O(N^2)$) to linear ($O(N)$) with respect to the sequence length $N$.

## Theoretical Principles
In a standard Transformer, self-attention computes query-key similarity via softmax:
$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{Q K^T}{\sqrt{d_k}}\right) V$$
which requires computing and storing an $N \times N$ attention matrix, leading to quadratic memory and time complexity.

The Linear Transformer replaces the softmax operator with a kernel feature map $\phi(x)$ that satisfies:
$$\text{Sim}(Q, K) = \phi(Q) \phi(K)^T$$
Using the associative property of matrix multiplication, self-attention is rewritten as:
$$\text{Attention}(Q, K, V) = \frac{\phi(Q) (\phi(K)^T V)}{\sum_i \phi(Q_i) \sum_j \phi(K_j)^T}$$
By computing $\phi(K)^T V$ first (a matrix of dimension $d \times d$), the sequence dimension $N$ is decoupled. This reduces complexity to $O(N \cdot d^2)$, which is linear in $N$ when the embedding dimension $d$ is small ($d \ll N$).

## Low-Rank Approximations
In some implementations (such as the one used in BIOT or NeuroBOLT), the softmax attention is approximated using low-rank projection matrices $E^T \in \mathbb{R}^{N \times D}$ and $F \in \mathbb{R}^{D \times N}$ (where $D \ll N$), reducing the $N \times N$ attention matrix to $N \times D$:
$$\text{Attention}(Q, K, V) = \text{softmax}\left( \frac{Q (E^T K)^T}{\sqrt{d_k}} \right) (F V)$$
This maintains high representational capacity while keeping memory and processing footprints manageable.

## Relevance in Neuroimaging & EEG
* **High Token Counts:** EEG recordings contain many channels ($C \approx 32 - 128$) sampled at high rates. Segmenting or converting them to spectral representations yields a very large number of tokens ($N = C \times n$).
* **Computational Feasibility:** In [[2024 - NeuroBOLT]], the multi-scale spectral module processes spectrogram tokens across multiple scales. Using a Linear Transformer encoder allows the network to capture complex cross-channel and cross-scale spectral dependencies without hitting GPU memory bottlenecks.
