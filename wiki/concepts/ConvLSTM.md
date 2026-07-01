# ConvLSTM (Convolutional LSTM)

## Definition
**ConvLSTM (Convolutional Long Short-Term Memory)** is a recurrent neural network architecture designed for spatiotemporal sequence modeling. Unlike standard LSTMs, which use fully connected (dense) operations for input-to-state and state-to-state transitions, ConvLSTM embeds convolutional layers directly inside the recurrent cell structure.

## Mathematical Formulation
In a ConvLSTM cell, the inputs $X_1, \dots, X_t$, cell states $C_1, \dots, C_t$, hidden states $H_1, \dots, H_t$, and gates are 3D tensors (for 2D spatial layouts, e.g., $\text{Height} \times \text{Width} \times \text{Channels}$). 
The equations for a ConvLSTM cell at time step $t$ are:
$$i_t = \sigma(W_{xi} * X_t + W_{hi} * H_{t-1} + W_{ci} \circ C_{t-1} + b_i)$$
$$f_t = \sigma(W_{xf} * X_t + W_{hf} * H_{t-1} + W_{cf} \circ C_{t-1} + b_f)$$
$$C_t = f_t \circ C_{t-1} + i_t \circ \tanh(W_{xc} * X_t + W_{hc} * H_{t-1} + b_c)$$
$$o_t = \sigma(W_{xo} * X_t + W_{ho} * H_{t-1} + W_{co} \circ C_t + b_o)$$
$$H_t = o_t \circ \tanh(C_t)$$

where:
* $*$ denotes the 2D convolution operator.
* $\circ$ denotes the Hadamard (element-wise) product.
* $\sigma$ is the sigmoid activation function.
* $i_t, f_t, o_t$ are the input, forget, and output gates, respectively.
* $W$ terms are convolutional kernels, and $b$ terms are bias vectors.

## Advantages over Baselines
1. **Preservation of Spatial Structure:** Standard LSTMs require flattening images into 1D vectors, destroying spatial relationships. ConvLSTM retains spatial geometry through kernel convolutions.
2. **Parameter Efficiency:** Sharing weights via convolutional kernels reduces parameter sizes compared to fully connected equivalents, mitigating overfitting in high-dimensional settings.
3. **Spatiotemporal Coherence:** Unlike [[CNN-LSTM]] architectures that process space and time sequentially, ConvLSTM processes spatial features and temporal sequences simultaneously.

## Application in fMRI Analysis
In [[2025 - Autoregressive ConvLSTM Framework]], ConvLSTM2D was applied to resting-state fMRI axial slice grids ($704 \times 704$) for [[Alzheimer's Disease]] forecasting. By maintaining spatial and temporal representations jointly, it preserved localized brain network structures and generated high-fidelity forecasted brain states compared to blurred outputs from flat LSTMs.
