# Deep Learning, LLMs & Generative AI — Interview Bible (2025–2026)

> **Level:** Basic → Intermediate → Advanced → Staff / Research  
> **Target Roles:** Deep Learning Engineer · AI / LLM Engineer · Computer Vision / NLP Scientist · ML Systems Engineer · Staff / Principal AI Engineer  
> **Coverage:** Core Math & Backprop · Architectures (CNN/RNN/Transformer/ViT/Diffusion/Flow Matching) · Post-Training & Alignment (LoRA/QLoRA/DoRA, PPO/DPO/GRPO) · Inference & Quantization · Distributed Training · War Stories · Verbatim Answer Scripts · Bar-Raiser Rubric

---

## How to Use This Guide

| Target Role | Highest-Priority Sections | Expected Depth |
|---|---|---|
| **DL Engineer (Mid/Senior)** | §§1–2, War Stories, Q&As 1–25 | Derive backprop, explain normalization/optimizers, debug training curves |
| **AI / LLM Engineer** | §2 (Transformers), §3 (Post-Training, Quantization, vLLM), Scripts | KV cache math, RoPE/GQA, LoRA vs DoRA, DPO vs GRPO, PagedAttention |
| **CV / NLP Research Scientist** | §§1–3 (ViT, Diffusion, Flow Matching, FlashAttention, Scaling Laws) | Inductive biases, mathematical proofs, loss objectives, trade-offs |
| **Staff / Principal AI** | §3 (Distributed Training, Test-Time Compute), Trap Chains, Rubric | Systems + math synthesis, failure modes at 100B+ scale, cost/latency trade-offs |

---

## Table of Contents

1. [Neural Network Fundamentals & Math](#1-neural-network-fundamentals--math)
   - 1.1 Perceptron, MLP & Universal Approximation
   - 1.2 Activation Functions (ReLU, GELU, SwiGLU, Sigmoid, Softmax)
   - 1.3 Backpropagation & Matrix Calculus (Step-by-Step Worked Example)
   - 1.4 Weight Initialization (Xavier / Glorot vs He / Kaiming)
   - 1.5 Normalization (BatchNorm, LayerNorm, RMSNorm, Pre-LN vs Post-LN)
   - 1.6 Optimizers (SGD, Momentum, Adam, AdamW, Lion) & Optimizer State Memory
   - 1.7 Learning Rate Schedules (Warmup, Cosine Decay, WSD)
   - 1.8 Vanishing / Exploding Gradients & Gradient Clipping
2. [Architectures Deep Dive](#2-architectures-deep-dive)
   - 2.1 Convolutional Neural Networks (CNNs)
   - 2.2 Recurrent Networks (RNN, LSTM, GRU)
   - 2.3 Transformers Deep Dive (Attention, RoPE, ALiBi, GQA/MQA, KV Cache, FlashAttention, MoE)
   - 2.4 Vision Transformers (ViT)
   - 2.5 Diffusion Models & Flow Matching
3. [LLM Post-Training, Fine-Tuning & Inference (2025–2026)](#3-llm-post-training-fine-tuning--inference-20252026)
   - 3.1 Pretraining Scaling Laws (Kaplan vs Chinchilla & Overtraining)
   - 3.2 Supervised Fine-Tuning (SFT)
   - 3.3 Parameter-Efficient Fine-Tuning (LoRA, QLoRA, DoRA)
   - 3.4 Alignment & RL: RLHF (PPO) vs DPO vs GRPO
   - 3.5 Reasoning & Test-Time Compute
   - 3.6 Quantization (FP16, BF16, FP8, INT8, INT4 GPTQ/AWQ)
   - 3.7 Distributed Training (DP/DDP, ZeRO/FSDP, TP, PP, CP)
   - 3.8 Inference Serving (vLLM PagedAttention, Continuous Batching, Speculative Decoding)
4. [38 Tiered Interview Questions & Answers](#4-38-tiered-interview-questions--answers)
5. [5 Production Deep Learning War Stories](#5-5-production-deep-learning-war-stories)
6. [10 Verbatim "60-Second vs 3-Minute" Answer Scripts](#6-10-verbatim-60-second-vs-3-minute-answer-scripts)
7. [6 Follow-Up Trap Chains](#7-6-follow-up-trap-chains)
8. [Bar-Raiser Rubric (Mid / Senior / Staff)](#8-bar-raiser-rubric-mid--senior--staff)
9. [20 Night-Before Flashcards](#9-20-night-before-flashcards)

---

## 1. Neural Network Fundamentals & Math

### 1.1 Perceptron, MLP & Universal Approximation

A **single perceptron** computes a linear separation:

$$\hat{y} = \sigma(\mathbf{w}^\top \mathbf{x} + b)$$

Without non-linear activations, composing $L$ linear layers collapses to a single linear transformation:

$$W_L(\cdots W_2(W_1 \mathbf{x} + \mathbf{b}_1) + \mathbf{b}_2 \cdots) + \mathbf{b}_L = W_{\text{eff}}\mathbf{x} + \mathbf{b}_{\text{eff}}$$

This is why a linear stack cannot solve XOR. Adding element-wise non-linearities $\phi(\cdot)$ produces a **Multi-Layer Perceptron (MLP)**:

$$\mathbf{h}^{(l)} = \phi\left(W^{(l)}\mathbf{h}^{(l-1)} + \mathbf{b}^{(l)}\right), \quad l = 1, \dots, L$$

**Universal Approximation Theorem (Cybenko / Hornik):** A feedforward network with a single hidden layer containing finitely many neurons and a non-polynomial activation function can approximate any continuous function on a compact subset of $\mathbb{R}^n$ to arbitrary precision $\epsilon > 0$.

- **Why deep beats wide in practice:** Width may require exponentially many neurons to represent compositional functions (e.g., parity, hierarchical visual features), whereas depth reuses intermediate abstractions and achieves exponentially lower parameter counts for hierarchical structure.
- **Parameter count of a linear layer** with input dim $d_{\text{in}}$, output dim $d_{\text{out}}$: $d_{\text{in}} \cdot d_{\text{out}} + d_{\text{out}}$ (omitting bias in modern LLMs like Llama saves small overhead and simplifies fused kernels).

---

### 1.2 Activation Functions

| Activation | Formula $f(x)$ | Derivative $f'(x)$ | Range | Pros / Cons & Modern Usage |
|---|---|---|---|---|
| **Sigmoid** | $\frac{1}{1 + e^{-x}}$ | $\sigma(x)(1 - \sigma(x))$ | $(0, 1)$ | Max gradient is $0.25$ at $x=0$ → severe vanishing gradient in deep nets. Not zero-centered. Used for **binary output** & **gates** (LSTM/GRU). |
| **Tanh** | $\frac{e^x - e^{-x}}{e^x + e^{-x}}$ | $1 - \tanh^2(x)$ | $(-1, 1)$ | Zero-centered (better than sigmoid), still saturates for $|x| > 3$. Used in RNN/LSTM cell state. |
| **ReLU** | $\max(0, x)$ | $\mathbb{1}[x > 0]$ | $[0, \infty)$ | Cheap, non-saturating for $x > 0$. **Dead ReLU** problem when large negative bias/LR pushes pre-activation $< 0$ permanently (grad = 0). |
| **Leaky ReLU** | $\max(\alpha x, x)$, $\alpha \approx 0.01$ | $1$ if $x>0$ else $\alpha$ | $(-\infty, \infty)$ | Fixes dead ReLU by keeping small negative slope. |
| **GELU** | $x \cdot \Phi(x) \approx 0.5x\left(1 + \tanh\left(\sqrt{\frac{2}{\pi}}(x + 0.044715x^3)\right)\right)$ | Smooth non-monotonic | $(-0.17, \infty)$ | Probabilistic gating (weights inputs by Gaussian CDF). Smooth derivative near 0. Standard in **BERT, GPT-2/3, ViT**. |
| **SiLU / Swish** | $x \cdot \sigma(x)$ | $\sigma(x) + x\sigma(x)(1-\sigma(x))$ | $(-0.28, \infty)$ | Smooth, non-monotonic, strong empirical gradient flow. Core of SwiGLU. |
| **SwiGLU** | $\text{Swish}(x W_g) \odot (x W_u)$ | Chain rule over gate & value | $(-\infty, \infty)$ | **Gated Linear Unit** used in **Llama 1–4, PaLM, Mistral, Qwen**. Uses 3 matrices ($W_g, W_u, W_d$), so hidden dim is scaled to $\frac{2}{3} \cdot 4d_{\text{model}} = \frac{8}{3}d_{\text{model}}$ to keep parameter count identical to a standard $4d$ MLP. |
| **Softmax** | $\frac{e^{z_i}}{\sum_j e^{z_j}}$ | $s_i(\delta_{ij} - s_j)$ | $(0, 1)$, sums to 1 | Shift-invariant: $\text{softmax}(z - c) = \text{softmax}(z)$. Always subtract $\max(z)$ for numerical stability! |

#### Numerically Stable Softmax & Log-Sum-Exp

```python
import torch

def stable_softmax(x: torch.Tensor, dim: int = -1) -> torch.Tensor:
    # Subtract max along dim to prevent exp(x) overflow (> 88.7 in FP32, > 11.1 in FP16)
    shifted = x - x.max(dim=dim, keepdim=True).values
    exp_x = torch.exp(shifted)
    return exp_x / exp_x.sum(dim=dim, keepdim=True)
```

> **Interview Trap:** Why does `nn.CrossEntropyLoss` take raw logits instead of softmax probabilities?  
> Combining `log_softmax` + `NLLLoss` uses the **Log-Sum-Exp trick**:
> $$\log \frac{e^{z_y}}{\sum_j e^{z_j}} = (z_y - m) - \log \sum_j e^{z_j - m}, \quad m = \max_j z_j$$
> This avoids computing `log(0) = -inf` when probabilities underflow in FP16/BF16, and the gradient simplifies cleanly to $\frac{\partial \mathcal{L}}{\partial z_i} = p_i - y_i$.

---

### 1.3 Backpropagation & Matrix Calculus (Step-by-Step)

Backpropagation is **reverse-mode automatic differentiation** applied to a scalar loss $\mathcal{L}$ using the multivariate chain rule. Reverse-mode computes the gradient with respect to *all* $P$ parameters in **one backward pass** ($\sim 2\times$ FLOPs of forward pass), whereas forward-mode requires $P$ passes.

#### Concrete 2-Layer MLP Derivation

Given batch $X \in \mathbb{R}^{B \times d}$, targets $Y \in \mathbb{R}^{B \times C}$ (one-hot):

**Forward Pass (caching activations):**
1. $Z_1 = X W_1 + \mathbf{b}_1 \quad (W_1 \in \mathbb{R}^{d \times h})$
2. $A_1 = \phi(Z_1)$
3. $Z_2 = A_1 W_2 + \mathbf{b}_2 \quad (W_2 \in \mathbb{R}^{h \times C})$
4. $P = \text{softmax}(Z_2)$
5. $\mathcal{L} = -\frac{1}{B} \sum_{n=1}^B \sum_{c=1}^C Y_{nc} \log P_{nc}$

**Backward Pass (shape-matching invariant: $\text{shape}(\nabla_T \mathcal{L}) = \text{shape}(T)$):**
1. Cross-entropy + Softmax combined:
   $$\delta_2 = \frac{\partial \mathcal{L}}{\partial Z_2} = \frac{1}{B}(P - Y) \in \mathbb{R}^{B \times C}$$
2. Output layer parameters:
   $$\frac{\partial \mathcal{L}}{\partial W_2} = A_1^\top \delta_2 \in \mathbb{R}^{h \times C}, \qquad \frac{\partial \mathcal{L}}{\partial \mathbf{b}_2} = \sum_{n=1}^B (\delta_2)_{n,:} \in \mathbb{R}^{C}$$
3. Propagate gradient into hidden activations:
   $$\frac{\partial \mathcal{L}}{\partial A_1} = \delta_2 W_2^\top \in \mathbb{R}^{B \times h}$$
4. Through element-wise activation $\phi$:
   $$\delta_1 = \frac{\partial \mathcal{L}}{\partial Z_1} = \frac{\partial \mathcal{L}}{\partial A_1} \odot \phi'(Z_1) \in \mathbb{R}^{B \times h}$$
5. First layer parameters:
   $$\frac{\partial \mathcal{L}}{\partial W_1} = X^\top \delta_1 \in \mathbb{R}^{d \times h}, \qquad \frac{\partial \mathcal{L}}{\partial \mathbf{b}_1} = \sum_{n=1}^B (\delta_1)_{n,:} \in \mathbb{R}^{h}$$

**Memory implication:** Notice we must cache $X$, $Z_1$, $A_1$, and $P$ from the forward pass to compute the backward pass. For deep Transformers, activation memory dominates unless we use **activation checkpointing** (gradient checkpointing), which drops intermediate activations during forward and recomputes them during backward — trading **+33% compute** (one extra forward pass) for **$O(\sqrt{L})$** or dramatically reduced memory.

**FLOPs rule of thumb for training:**
- Forward pass: $\approx 2ND$ FLOPs ($N$ = params, $D$ = tokens)
- Backward pass: $\approx 4ND$ FLOPs ($2ND$ for $\nabla_x$ + $2ND$ for $\nabla_W$)
- **Total per token:** $\approx 6ND$ FLOPs (plus attention $O(n^2 d)$ at long context).

---

### 1.4 Weight Initialization (Xavier / Glorot vs He / Kaiming)

If weights are initialized to **zero**, every neuron in a layer computes the same output and receives the same gradient (**symmetry problem** — they never diverge). If weights are too large, activations explode; too small, they vanish.

Consider $y = \sum_{i=1}^{n_{\text{in}}} w_i x_i$ with independent zero-mean $w_i, x_i$:

$$\text{Var}(y) = n_{\text{in}} \cdot \text{Var}(w) \cdot \text{Var}(x)$$

To preserve unit variance across layers:

| Method | Activation Assumption | Forward Variance | Balanced (Fwd + Bwd) | Distribution |
|---|---|---|---|---|
| **Xavier / Glorot** | Linear / Tanh / Sigmoid (slope $\approx 1$ at 0) | $\text{Var}(w) = \frac{1}{n_{\text{in}}}$ | $\text{Var}(w) = \frac{2}{n_{\text{in}} + n_{\text{out}}}$ | $\mathcal{U}\left(-\sqrt{\frac{6}{n_{\text{in}}+n_{\text{out}}}}, \sqrt{\frac{6}{n_{\text{in}}+n_{\text{out}}}}\right)$ or $\mathcal{N}\left(0, \frac{2}{n_{\text{in}}+n_{\text{out}}}\right)$ |
| **He / Kaiming** | ReLU / Leaky ReLU (kills half the variance!) | $\text{Var}(w) = \frac{2}{n_{\text{in}}}$ | — | $\mathcal{N}\left(0, \frac{2}{n_{\text{in}}}\right)$ (factor 2 compensates for ReLU zeroing $x < 0$) |
| **GPT-2 / Residual Scaling** | Deep residual streams | $\text{Var}(w) = \frac{1}{2L} \cdot \sigma^2_{\text{base}}$ | — | Scales residual output projections ($W_o, W_{\text{down}}$) by $\frac{1}{\sqrt{2L}}$ so residual stream variance doesn't grow linearly with depth $L$. |

---

### 1.5 Normalization Layers

Normalization stabilizes activation distributions, smooths the loss landscape, allows higher learning rates, and reduces sensitivity to weight initialization.

| Layer | Normalization Axis | Learnable Params | Train vs Eval Behavior | Best For |
|---|---|---|---|---|
| **BatchNorm** | Across **batch** (and spatial $H, W$ for CNNs), per channel $C$ | $\gamma, \beta \in \mathbb{R}^C$ | **Different!** Uses batch stats at train, exponential moving average (EMA) running stats at eval. | CNNs with large batch sizes. **Fails** with small batches, variable-length sequences, RNNs/Transformers. |
| **LayerNorm** | Across **features** $d$, per token / sample | $\gamma, \beta \in \mathbb{R}^d$ | **Identical** at train & eval. Batch-independent. | Original Transformer, BERT, GPT-2/3, ViT. |
| **RMSNorm** | Across **features** $d$, **no mean subtraction**, no bias $\beta$ | $\gamma \in \mathbb{R}^d$ only | **Identical** at train & eval. | **Modern LLMs (Llama, Mistral, Gemma, Qwen, DeepSeek)**. 10–40% faster than LayerNorm with equivalent quality. |
| **GroupNorm** | Splits channels $C$ into $G$ groups, normalizes per sample | $\gamma, \beta \in \mathbb{R}^C$ | Identical at train & eval. | Object detection / diffusion U-Nets with small batch sizes. |

$$\text{LayerNorm}(\mathbf{x}) = \frac{\mathbf{x} - \mu}{\sqrt{\sigma^2 + \epsilon}} \odot \gamma + \beta, \qquad \text{RMSNorm}(\mathbf{x}) = \frac{\mathbf{x}}{\sqrt{\frac{1}{d}\sum_{i=1}^d x_i^2 + \epsilon}} \odot \gamma$$

**Why RMSNorm works:** Empirically, the **re-scaling invariance** (controlling activation magnitude) drives nearly all of LayerNorm's stabilization benefit, while **re-centering** (subtracting $\mu$) contributes little and forces an extra reduction pass over memory.

#### Pre-LN vs Post-LN (Critical Transformer Question)

- **Post-LN (Original Vaswani 2017):** `x = LN(x + Sublayer(x))`  
  - *Problem:* Gradients near the output are well-behaved, but propagating through LayerNorm at every residual hop attenuates gradients near the embedding/early layers. Requires very careful LR warmup and often diverges at scale.
- **Pre-LN (GPT-2, Llama, modern LLMs):** `x = x + Sublayer(LN(x))`  
  - *Benefit:* Creates an **unimpeded identity highway** directly from the loss to the embeddings ($\frac{\partial x_L}{\partial x_0}$ always has an $I$ term). Trains stably even with huge depth and high LR.  
  - *Trade-off:* Representation norm grows with depth; slightly lower final quality than perfectly-tuned Post-LN at small depth — mitigated by **final RMSNorm** before the LM head and **QK-Norm** (normalizing $Q$ and $K$ before dot-product attention, used in Gemma-2/3 and ViT-22B to prevent attention logit explosion).

---

### 1.6 Optimizers & Optimizer State Memory

| Optimizer | Update Rule | Hyperparameters | Optimizer State Memory / Param (FP32) | Key Characteristics |
|---|---|---|---|---|
| **SGD** | $\theta \leftarrow \theta - \eta g_t$ | $\eta$ | 0 bytes | High variance, oscillates in ravines; good generalization in vision. |
| **SGD + Momentum** | $v_t = \beta v_{t-1} + g_t$; $\theta \leftarrow \theta - \eta v_t$ | $\eta, \beta \approx 0.9$ | 4 bytes ($v$) | Accelerates along consistent directions, dampens oscillations. |
| **Adam** | $m_t = \beta_1 m_{t-1} + (1-\beta_1)g_t$<br>$v_t = \beta_2 v_{t-1} + (1-\beta_2)g_t^2$<br>bias-correct $\hat{m}_t, \hat{v}_t$<br>$\theta \leftarrow \theta - \eta \frac{\hat{m}_t}{\sqrt{\hat{v}_t} + \epsilon}$ | $\beta_1=0.9, \beta_2=0.999$ (LLM: $0.95$), $\epsilon=10^{-8}$ | 8 bytes ($m, v$) | Per-parameter adaptive LR. **Flaw:** L2 regularization added to loss gets scaled by $1/\sqrt{v_t}$, breaking true weight decay. |
| **AdamW** | Same $\hat{m}_t, \hat{v}_t$, then **decoupled weight decay**:<br>$\theta \leftarrow \theta(1 - \eta \lambda) - \eta \frac{\hat{m}_t}{\sqrt{\hat{v}_t} + \epsilon}$ | $\eta, \beta_1, \beta_2, \lambda \in [0.01, 0.1]$ | 8 bytes ($m, v$) | **Industry standard for LLM training.** Weight decay applied uniformly regardless of gradient magnitude. Never apply decay to biases or norm $\gamma$! |
| **Lion** | $c_t = \beta_1 m_{t-1} + (1-\beta_1)g_t$<br>$\theta \leftarrow \theta(1-\eta\lambda) - \eta\,\text{sign}(c_t)$<br>$m_t = \beta_2 m_{t-1} + (1-\beta_2)g_t$ | $\beta_1=0.9, \beta_2=0.99$, lower $\eta$ ($\sim 3$–$10\times$ smaller) | **4 bytes** ($m$ only) | 50% less optimizer state memory than AdamW via `sign` update; can be slightly more sensitive to batch size/hyperparams. |

#### Exact Mixed-Precision AdamW Training Memory Formula (per parameter $\Psi$)

In standard **BF16/FP16 mixed-precision training with FP32 master weights**:
- Model weights (BF16/FP16): **2 bytes**
- Gradients (BF16/FP16): **2 bytes**
- FP32 Master weights (copy for accurate small updates): **4 bytes**
- AdamW first moment $m_t$ (FP32): **4 bytes**
- AdamW second moment $v_t$ (FP32): **4 bytes**
- **Total static memory (excl. activations):** **$16\Psi$ bytes**

> **Quick mental math:** A **7B parameter** model in mixed-precision AdamW requires $7 \times 16 = \mathbf{112\text{ GB}}$ *just for weights, grads, and optimizer states* — before a single activation token! That's why it doesn't fit on one 80 GB H100 without ZeRO/FSDP or offloading.

**Why AdamW uses $\beta_2 = 0.95$ instead of $0.999$ for LLMs:** Lower $\beta_2$ lets the second moment adapt faster to occasional loss spikes and non-stationary gradient distributions during pretraining.

---

### 1.7 Learning Rate Schedules

1. **Linear Warmup ($0 \to \eta_{\max}$ over $T_w$ steps, typically 1–5% of training):**
   - At step 0, weights are random and Adam's $v_t$ variance estimate is noisy / biased toward zero. Full LR causes early divergence or permanent attention collapse. Warmup gives Adam time to gather reliable gradient statistics before peak updates.
2. **Cosine Decay ($\eta_{\max} \to \eta_{\min} \approx 0.1\,\eta_{\max}$):**
   $$\eta_t = \eta_{\min} + \frac{1}{2}(\eta_{\max} - \eta_{\min})\left(1 + \cos\left(\pi \frac{t - T_w}{T - T_w}\right)\right)$$
   - Smoothly slows updates into flatter basins without sharp drops.
3. **WSD (Warmup–Stable–Decay):**
   - Keeps LR flat for most of pretraining, then decays rapidly (often $1/\sqrt{}$ or cosine) over the last 10–20% of tokens. **Huge advantage:** allows **continual training** from any checkpoint during the stable phase without knowing the total token budget $T$ upfront!

---

### 1.8 Vanishing / Exploding Gradients & Gradient Clipping

By the chain rule across $L$ layers:

$$\frac{\partial \mathcal{L}}{\partial \mathbf{h}^{(0)}} = \frac{\partial \mathcal{L}}{\partial \mathbf{h}^{(L)}} \prod_{l=1}^L \frac{\partial \mathbf{h}^{(l)}}{\partial \mathbf{h}^{(l-1)}}$$

- If the singular values / spectral norm of the Jacobian $\frac{\partial \mathbf{h}^{(l)}}{\partial \mathbf{h}^{(l-1)}}$ are consistently $< 1$, the product decays **exponentially** ($0.5^{50} \approx 10^{-15}$) → **vanishing gradients** (early layers stop learning).
- If consistently $> 1$, the product grows **exponentially** ($1.5^{50} \approx 6 \times 10^8$) → **exploding gradients** (`NaN` loss).

**Mitigations:**
- Residual connections ($\mathbf{h}^{(l)} = \mathbf{h}^{(l-1)} + f(\mathbf{h}^{(l-1)}) \implies J = I + J_f$)
- Normalization (LayerNorm / RMSNorm / QK-Norm)
- Proper init (He / Xavier / $\frac{1}{\sqrt{2L}}$ residual scaling)
- Non-saturating activations (ReLU/GELU/SwiGLU)
- **Global gradient norm clipping** (standard `max_norm = 1.0`):

$$\mathbf{g} \leftarrow \begin{cases} \mathbf{g} \cdot \frac{c}{\|\mathbf{g}\|_2} & \text{if } \|\mathbf{g}\|_2 > c \\ \mathbf{g} & \text{otherwise} \end{cases}$$

> **Why global norm clipping beats element-wise value clipping:** Element-wise clipping alters the *direction* of the gradient vector, whereas global L2 norm clipping preserves the exact direction while bounding step magnitude.

---

## 2. Architectures Deep Dive

### 2.1 Convolutional Neural Networks (CNNs)

CNNs encode two strong **inductive biases**:
1. **Locality:** Neighboring pixels are strongly correlated.
2. **Translation Equivariance:** Shifting an input image shifts the feature map identically (via **weight sharing** across spatial positions). Pooling adds approximate **translation invariance**.

#### Convolution Output Dimension & Receptive Field Math

Given input size $H_{\text{in}}$, kernel size $k$, padding $p$, stride $s$, and dilation $d$:

$$H_{\text{out}} = \left\lfloor \frac{H_{\text{in}} + 2p - d(k - 1) - 1}{s} \right\rfloor + 1$$

- **Parameters of a `Conv2d(C_in, C_out, k)`** (with bias): $C_{\text{out}} \cdot (C_{\text{in}} \cdot k^2 + 1)$
- **Depthwise Separable Conv** (MobileNet): Factorizes standard conv into depthwise ($C_{\text{in}} \cdot k^2$) + pointwise $1\times 1$ ($C_{\text{in}} \cdot C_{\text{out}}$), reducing compute/params by $\approx \frac{1}{C_{\text{out}}} + \frac{1}{k^2}$ ($\sim 8$–$9\times$ for $k=3$).
- **Effective Receptive Field (ERF):** Recurrent formula for layer $l$ with kernel $k_l$, stride $s_l$, and accumulated stride (jump) $j_{l-1} = \prod_{i=1}^{l-1} s_i$:
  $$r_l = r_{l-1} + (k_l - 1) \cdot j_{l-1}$$
  - *Example:* Two stacked $3\times 3$ convs (stride 1) have the same receptive field ($5\times 5$) as one $5\times 5$ conv, but fewer params ($2 \times 9C^2 = 18C^2$ vs $25C^2$) and **two** non-linearities instead of one!
  - Note: Luo et al. showed the *effective* receptive field follows a Gaussian concentrated in the center — smaller than the theoretical RF.

#### ResNet Skip Connections & Why Plain Deep CNNs Fail

Beyond ~20 layers, plain CNNs suffer a **degradation problem** (even *training* error rises — not overfitting!). Optimization is hard because fitting an identity mapping through multiple nonlinear conv layers is difficult.

ResNet reformulates layers to learn a **residual** $\mathcal{F}(\mathbf{x}) = \mathcal{H}(\mathbf{x}) - \mathbf{x}$:

$$\mathbf{y} = \mathcal{F}(\mathbf{x}, \{W_i\}) + \mathbf{x}$$

Unrolled backward gradient from layer $L$ to layer $l$:

$$\frac{\partial \mathcal{L}}{\partial \mathbf{x}_l} = \frac{\partial \mathcal{L}}{\partial \mathbf{x}_L} \left(1 + \frac{\partial}{\partial \mathbf{x}_l} \sum_{i=l}^{L-1} \mathcal{F}(\mathbf{x}_i)\right)$$

That additive **$1$** creates an unimpeded gradient highway directly to early layers (and makes ResNets behave like an **implicit ensemble** of exponentially many shallow paths of varying lengths). **Bottleneck block** (ResNet-50/101/152) uses $1\times 1$ (reduce $4\times$) → $3\times 3$ → $1\times 1$ (restore) to cut FLOPs sharply.

---

### 2.2 Recurrent Networks (RNN, LSTM, GRU)

**Vanilla RNN:** $\mathbf{h}_t = \tanh(W_{hh}\mathbf{h}_{t-1} + W_{xh}\mathbf{x}_t + \mathbf{b})$  
- **BPTT (Backpropagation Through Time)** unrolls across $T$ timesteps: $\frac{\partial \mathbf{h}_T}{\partial \mathbf{h}_k} = \prod_{t=k+1}^T \text{diag}(1 - \mathbf{h}_t^2)\, W_{hh}$.
- Repeated multiplication by $W_{hh}$ causes **exponential vanishing or exploding gradients** (if max singular value $\sigma_{\max}(W_{hh}) < 1$ or $> 1$). Cannot easily learn dependencies > 10–20 steps.

**LSTM (Long Short-Term Memory)** introduces a separate **additive cell state** $\mathbf{c}_t$ (like a temporal ResNet highway) controlled by 3 sigmoid gates:
- **Forget gate:** $\mathbf{f}_t = \sigma(W_f [\mathbf{h}_{t-1}, \mathbf{x}_t] + \mathbf{b}_f)$
- **Input gate:** $\mathbf{i}_t = \sigma(W_i [\mathbf{h}_{t-1}, \mathbf{x}_t] + \mathbf{b}_i)$, candidate $\tilde{\mathbf{c}}_t = \tanh(W_c [\mathbf{h}_{t-1}, \mathbf{x}_t] + \mathbf{b}_c)$
- **Cell state update:** $\mathbf{c}_t = \mathbf{f}_t \odot \mathbf{c}_{t-1} + \mathbf{i}_t \odot \tilde{\mathbf{c}}_t$
- **Output gate:** $\mathbf{o}_t = \sigma(W_o [\mathbf{h}_{t-1}, \mathbf{x}_t] + \mathbf{b}_o)$, hidden $\mathbf{h}_t = \mathbf{o}_t \odot \tanh(\mathbf{c}_t)$

Because $\frac{\partial \mathbf{c}_t}{\partial \mathbf{c}_{t-1}} = \mathbf{f}_t$ (additive update, no repeated $W_{hh}$ matrix multiply!), setting $\mathbf{b}_f \approx +1$ lets gradients flow long distances.

**GRU (Gated Recurrent Unit)** merges cell and hidden state into one vector $\mathbf{h}_t$ using 2 gates (**reset** $\mathbf{r}_t$ and **update** $\mathbf{z}_t$): ~25% fewer parameters than LSTM, often comparable accuracy.

**Why Transformers displaced RNNs:**
1. **Parallelization during training:** RNNs are strictly sequential ($O(T)$ serial steps); Transformers process all $T$ tokens in parallel in $O(1)$ sequential depth.
2. **Direct $O(1)$ path length** between any two tokens vs $O(T)$ hops in RNNs.
3. **Trade-off at inference:** RNNs have $O(1)$ memory per token generated (fixed state), whereas Transformers have $O(T)$ KV cache memory and $O(T^2)$ training compute — motivating modern hybrids (Mamba/SSM, Jamba, DeepSeek MLA).

---

### 2.3 Transformers Deep Dive

#### Scaled Dot-Product Attention & the $\sqrt{d_k}$ Proof

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{Q K^\top}{\sqrt{d_k}} + M\right) V$$

where $Q, K \in \mathbb{R}^{n \times d_k}$, $V \in \mathbb{R}^{n \times d_v}$, and mask $M_{ij} = 0$ (allowed) or $-\infty$ (masked, e.g., upper triangle for causal decoding).

**Proof of why we divide by $\sqrt{d_k}$:**  
Suppose components $q_i, k_i$ are independent with mean $0$ and variance $1$. Then:
$$\mathbb{E}[q^\top k] = \sum_{i=1}^{d_k} \mathbb{E}[q_i k_i] = 0, \qquad \text{Var}(q^\top k) = \sum_{i=1}^{d_k} \text{Var}(q_i k_i) = d_k$$
Without scaling, as $d_k$ grows (e.g., $d_k = 128$), logits reach $\sim \pm 3\sqrt{128} \approx \pm 34$. Softmax saturates into a near one-hot vector where $\frac{\partial \text{softmax}}{\partial z} \approx 0$ (**vanishing attention gradients**). Dividing by $\sqrt{d_k}$ restores $\text{Var} = 1$.

**Multi-Head Attention (MHA):** Splits $d_{\text{model}}$ into $h$ heads of dim $d_k = d_{\text{model}} / h$, runs attention in parallel across distinct representation subspaces, concatenates, and projects via $W_O$. Total FLOPs equal a single full-dim head while allowing heads to simultaneously track syntax, coreference, induction, and position.

**Complexity:**
- Time (training, prefill): $O(n^2 d + n d^2)$ — quadratic in sequence length $n$!
- Space (naive attention matrix): $O(n^2 h)$ — quadratic in $n$ (eliminated by FlashAttention).

#### Positional Encoding: Sinusoidal vs RoPE vs ALiBi

Self-attention is **permutation-equivariant** (a bag of tokens without positional info).

| Method | Mechanism | Relative Position? | Length Extrapolation | Modern Usage |
|---|---|---|---|---|
| **Sinusoidal (Vaswani)** | Added to input embeddings: $\sin/\cos(\text{pos}/10000^{2i/d})$ | Implicit (linear rotation matrix exists) | Weak | Original Transformer |
| **Learned Absolute** | Lookup table `pos_emb[t]` added to token | No | Hard cutoff at $L_{\max}$ | GPT-2, BERT, ViT |
| **RoPE (Rotary Positional Embedding)** | **Rotates** $Q$ and $K$ pairs in 2D planes by angle $m\theta_i$: $R_{\Theta, m}^d \mathbf{q}_m$. Dot product satisfies $(R_m \mathbf{q})^\top (R_n \mathbf{k}) = \mathbf{q}^\top R_{n-m} \mathbf{k}$! | **Exact relative distance $(n-m)$** inside dot product | Good with **NTK-aware / YaRN** frequency scaling | **Llama 1–4, Mistral, Qwen, Gemma, DeepSeek** |
| **ALiBi** | Adds static negative linear bias $-m \cdot |i - j|$ to attention logits (no position embedding added!) | **Yes** | Strong zero-shot extrapolation | MPT, Bloom, Falcon |

> **Why RoPE dominates:** It encodes *relative* position purely through orthogonal rotations (preserving vector norm!), works seamlessly with FlashAttention and KV caching (rotate $K$ once before caching), and extends cleanly from 4K → 128K+ context via **YaRN** / increased RoPE base $\theta$ (e.g., Llama-3 uses $\theta = 500{,}000$).

#### MHA vs MQA vs GQA (KV Cache Reduction)

During autoregressive decoding, **every token attends to all previous keys and values** — memory-bandwidth bound on GPUs!

| Variant | Query Heads $H_q$ | KV Heads $H_{kv}$ | KV Cache Savings | Quality vs MHA | Used In |
|---|---|---|---|---|---|
| **MHA** | $H$ | $H$ | $1\times$ | Baseline | GPT-2/3, Llama-1 |
| **MQA** (Multi-Query) | $H$ | $1$ | **$H\times$ smaller** | Slight drop, occasional instability | PaLM, StarCoder, Falcon |
| **GQA** (Grouped-Query) | $H$ | $G$ (e.g., 8) | **$(H/G)\times$ smaller** | Nearly identical to MHA | **Llama-2-70B, Llama-3, Mistral, Qwen-2.5** |
| **MLA** (Multi-Head Latent) | $H$ | Compressed latent $c_{kv}$ | **Up to $10$–$20\times$ smaller** | Matches/beats MHA | **DeepSeek-V2 / V3 / R1** |

#### Exact KV Cache Memory Formula (Master This!)

For a decoder-only Transformer with $L$ layers, $H_{kv}$ KV heads, head dim $d_h$, batch size $B$, sequence length $S$, and precision $b$ bytes/element (2 for FP16/BF16, 1 for FP8):

$$\text{KV Cache Bytes} = 2 \times L \times H_{kv} \times d_h \times S \times B \times b$$

*(The factor of $2$ is for Key + Value.)*

**Worked Example — Llama-3-70B (BF16, $b=2$):**
- $L = 80$, $H_q = 64$, $H_{kv} = 8$ (GQA 8:1), $d_h = 128$, $S = 8{,}192$, $B = 1$
- $\text{Per token KV} = 2 \times 80 \times 8 \times 128 \times 2 = 327{,}680\text{ bytes} \approx \mathbf{320\text{ KB / token}}$
- At $S = 8{,}192$ ($B=1$): $320\text{ KB} \times 8{,}192 \approx \mathbf{2.5\text{ GB}}$
- At $S = 32{,}768$ ($B=16$): $320\text{ KB} \times 32{,}768 \times 16 \approx \mathbf{160\text{ GB}}$ *(exceeds model weights of 140 GB!)*
- *Compare to MHA ($H_{kv}=64$):* Would be $8\times$ larger = **1.28 TB** — completely unservable!

#### FlashAttention (IO-Aware Exact Attention)

Standard attention is **memory-bandwidth bound (HBM)**, not compute bound: it materializes the full $N \times N$ score matrix $S = QK^\top$, writes it to slow GPU HBM, reads it back for softmax, writes $P$, reads $P$ for $PV$ → $O(N^2)$ HBM reads/writes.

**FlashAttention (Dao et al.) computes *exact* attention with NO approximation:**
1. **Tiling:** Loads small blocks of $Q, K, V$ from slow HBM (~3 TB/s on H100) into ultra-fast on-chip **SRAM** (~33 TB/s).
2. **Online Softmax (Rescaling Trick):** Tracks running row max $m(x)$ and running normalization sum $\ell(x)$ tile-by-tile, rescaling the partial output accumulator whenever a larger max is seen. Never writes the $N \times N$ matrix to HBM!
3. **Recomputation in Backward:** Does **not** save $S, P$ in HBM; recomputes them on-the-fly in SRAM using saved log-sum-exp stats ($O(N)$ memory!).
- **Result:** $O(N)$ memory instead of $O(N^2)$, **2–4× wall-clock speedup**, mathematically identical outputs.
- **FlashAttention-2:** Better work partitioning across thread blocks and sequence dim. **FlashAttention-3:** Uses H100 Hopper **TMA** (async copies), **WGMMA** warp-group ops, and **FP8** support to reach ~75% GPU utilization.

#### Mixture of Experts (MoE)

Replaces the dense FFN in each Transformer block with $E$ parallel expert FFNs and a lightweight **router (gating network)**:

$$\mathbf{y} = \sum_{i \in \text{Top-}k(G(\mathbf{x}))} G_i(\mathbf{x}) \cdot \text{Expert}_i(\mathbf{x}), \qquad G(\mathbf{x}) = \text{softmax}(\mathbf{x} W_g)$$

- **Key benefit:** Decouples **total parameter count** (capacity/knowledge) from **active FLOPs per token**!
  - *Example:* Mixtral 8x7B has ~47B total params, ~13B active/token ($k=2$ of $8$). DeepSeek-V3 has 671B total params, only 37B active/token!
- **Core challenges:**
  1. **Routing collapse / load imbalance:** Router sends all tokens to 1–2 experts. Fixed via **auxiliary load-balancing loss** $\mathcal{L}_{\text{aux}} = \alpha E \sum_i f_i P_i$ (or DeepSeek-V3's **auxiliary-loss-free bias adjustment**!).
  2. **Capacity factor & token dropping:** Limits max tokens per expert to bound compute.
  3. **Memory & All-to-All communication:** All experts must fit in VRAM even though only $k$ fire; requires **Expert Parallelism (EP)** with heavy All-to-All token dispatch/combine across GPUs.

#### Mermaid Diagram 1: Modern Decoder-Only Transformer Block + KV Cache Inference

```mermaid
flowchart TB
    X["Input Token Embedding x_t<br/>(or Residual Stream)"] --> RN1["RMSNorm"]
    RN1 --> QKV["Linear Projections<br/>W_q (H_q heads), W_k / W_v (H_kv GQA heads)"]
    QKV --> Q["Q_t"]
    QKV --> K["K_t"]
    QKV --> V["V_t"]
    Q --> ROPE_Q["Apply RoPE (pos t)"]
    K --> ROPE_K["Apply RoPE (pos t)"]
    ROPE_K --> KVC[("Paged KV Cache (HBM)<br/>Append K_t, V_t<br/>Read K_1..t, V_1..t")]
    V --> KVC
    ROPE_Q --> ATTN["FlashAttention / Scaled Dot-Product<br/>softmax(Q_t K^T / sqrt(d_k) + Causal Mask) V"]
    KVC --> ATTN
    ATTN --> WO["Output Projection W_o"]
    WO --> ADD1(("+"))
    X --> ADD1
    ADD1 --> RN2["RMSNorm"]
    RN2 --> FFN["SwiGLU FFN<br/>(or Top-k MoE Router + Experts)<br/>W_down( SiLU(x W_g) * (x W_u) )"]
    FFN --> ADD2(("+"))
    ADD1 --> ADD2
    ADD2 --> OUT["Next Layer / Final RMSNorm + LM Head"]
```

---

### 2.4 Vision Transformers (ViT)

1. **Patchification:** Splits image $H \times W \times C$ into $N = \frac{HW}{P^2}$ non-overlapping patches (e.g., $224\times 224$ with $P=16 \implies N=196$ tokens).
2. **Linear Projection:** Flattens each patch into $\mathbb{R}^{P^2 C}$ and projects to $d_{\text{model}}$ (implemented as a `Conv2d` with `kernel_size=P, stride=P`).
3. **Learnable `[CLS]` token + 1D Position Embeddings** (or 2D RoPE in modern ViTs/SigLIP).
4. Passes through standard bidirectional Transformer **Encoder** blocks (no causal mask).

- **Inductive bias vs CNNs:** ViT has **far less inductive bias** (no built-in locality or translation equivariance). On small datasets (e.g., <100K images from scratch), CNNs win. On huge datasets (JFT-300M, ImageNet-21K, LAION, DINOv2 self-supervised), ViTs scale better and outperform CNNs.
- **Hierarchical variants:** **Swin Transformer** adds shifted local window attention ($O(N)$ instead of $O(N^2)$) + patch merging for dense tasks (detection/segmentation).

---

### 2.5 Diffusion Models & Flow Matching

#### Diffusion (DDPM) — Noise Prediction
- **Forward Process (fixed Markov chain):** Gradually adds Gaussian noise over $T$ steps:
  $$q(\mathbf{x}_t \mid \mathbf{x}_0) = \mathcal{N}\left(\mathbf{x}_t; \sqrt{\bar{\alpha}_t}\mathbf{x}_0, (1 - \bar{\alpha}_t)\mathbf{I}\right) \implies \mathbf{x}_t = \sqrt{\bar{\alpha}_t}\mathbf{x}_0 + \sqrt{1 - \bar{\alpha}_t}\boldsymbol{\epsilon}$$
- **Training Objective (simplified denoising MSE):** Network $\boldsymbol{\epsilon}_\theta(\mathbf{x}_t, t, c)$ (U-Net or **DiT — Diffusion Transformer**) predicts the injected noise $\boldsymbol{\epsilon}$:
  $$\mathcal{L}_{\text{simple}} = \mathbb{E}_{t, \mathbf{x}_0, \boldsymbol{\epsilon}}\left[\|\boldsymbol{\epsilon} - \boldsymbol{\epsilon}_\theta(\mathbf{x}_t, t, c)\|_2^2\right]$$
- **Classifier-Free Guidance (CFG):** Randomly drop conditioning $c$ during training (~10%). At inference, extrapolate away from the unconditional score:
  $$\tilde{\boldsymbol{\epsilon}} = \boldsymbol{\epsilon}_\theta(\mathbf{x}_t, \emptyset) + s \cdot \left(\boldsymbol{\epsilon}_\theta(\mathbf{x}_t, c) - \boldsymbol{\epsilon}_\theta(\mathbf{x}_t, \emptyset)\right), \quad s > 1$$
  Higher $s$ increases prompt adherence at the cost of diversity/saturation.
- **Latent Diffusion (LDM / Stable Diffusion):** Runs diffusion in a compressed VAE latent space ($8\times$ spatial reduction per dim = $48\times$ smaller tensors) instead of pixel space!

#### Flow Matching / Rectified Flow (2024–2026 Standard: SD3, Flux, Sora)
Instead of curved stochastic DDPM trajectories, **Flow Matching** learns a **velocity field** $v_\theta(\mathbf{x}_t, t)$ along **straight-line interpolation paths** between noise $\mathbf{x}_0 \sim \mathcal{N}(0, I)$ and data $\mathbf{x}_1$:

$$\mathbf{x}_t = (1 - t)\mathbf{x}_0 + t\mathbf{x}_1, \qquad \mathcal{L}_{\text{FM}} = \mathbb{E}_{t, \mathbf{x}_0, \mathbf{x}_1}\left[\|v_\theta(\mathbf{x}_t, t) - (\mathbf{x}_1 - \mathbf{x}_0)\|_2^2\right]$$

- **Why Flow Matching replaced DDPM:** Straighter trajectories → dramatically fewer ODE solver steps at inference (**4–20 steps** vs 50–1000), simpler math, better scaling with DiT backbones.

---

## 3. LLM Post-Training, Fine-Tuning & Inference (2025–2026)

### 3.1 Pretraining Scaling Laws (Chinchilla vs Overtraining)

Compute budget for dense Transformer pretraining: $C \approx 6ND$ FLOPs ($N$ = parameters, $D$ = training tokens).

- **Kaplan et al. (2020):** Recommended scaling $N$ much faster than $D$ ($N \propto C^{0.73}, D \propto C^{0.27}$), leading to undertrained giant models (e.g., GPT-3 175B on only 300B tokens).
- **Chinchilla (Hoffmann et al., 2022):** Showed $N$ and $D$ should scale **equally** ($N \propto C^{0.5}, D \propto C^{0.5}$) — roughly **$D \approx 20N$ tokens**! (70B Chinchilla on 1.4T tokens beat 280B Gopher.)
- **Modern Inference-Optimal Overtraining (Llama-3, Qwen, Gemma):** Chinchilla optimizes *training* compute, ignoring *inference* cost. When serving billions of queries, a **smaller model trained far past Chinchilla** is vastly cheaper to serve!
  - *Example:* Llama-3-8B was trained on **15T tokens** ($\approx \mathbf{1{,}875\times N}$ — ~94× past Chinchilla!).

---

### 3.2 Supervised Fine-Tuning (SFT)

SFT adapts a base next-token predictor to follow instructions and adopt a chat format.

- **Completion-only loss masking:** Compute cross-entropy loss **only** on assistant response tokens (mask prompt/system tokens with `ignore_index=-100`).
- **Sequence packing:** Concatenate multiple short examples into one full context window (with **block-diagonal attention masks** so examples cannot cross-attend) to eliminate padding waste → **2–5× speedup**.
- **LIMA hypothesis ("Less Is More for Alignment"):** A small set (~1K–50K) of diverse, human-curated, high-signal demonstrations dramatically outperforms 1M noisy scraped examples.
- **NEFTune:** Adding small uniform noise to input embeddings during SFT ($\alpha / \sqrt{Ld}$) reduces overfitting to exact phrasing and boosts instruction-following benchmarks.

---

### 3.3 Parameter-Efficient Fine-Tuning: LoRA, QLoRA & DoRA

| Method | Core Idea | Math / Mechanism | Trainable Params | Trade-Offs |
|---|---|---|---|---|
| **LoRA** (Low-Rank Adaptation) | Weight updates lie in a low-rank subspace. Freeze $W_0$, train $A, B$. | $W = W_0 + \frac{\alpha}{r} B A$, where $A \in \mathbb{R}^{r \times d_{\text{in}}} \sim \mathcal{N}(0, \sigma^2)$, $B \in \mathbb{R}^{d_{\text{out}} \times r} = \mathbf{0}$ | ~0.1–2% ($r \in [8, 64]$) | **Zero inference latency** (merge $BA$ into $W_0$)! Apply to **all linear layers** (`q,k,v,o,gate,up,down`), not just `q,v`, for near-full-FT quality. |
| **QLoRA** | 4-bit frozen base + BF16 LoRA adapters | **NF4** (NormalFloat4, information-theoretically optimal quantiles for $\mathcal{N}(0,1)$ weights) + **Double Quantization** (quantizes the quant scaling constants!) + **Paged Optimizers** (offload optimizer spikes to CPU RAM) | ~0.1–2% | Fine-tune a **65B/70B model on a single 48 GB GPU**. Slightly slower training due to on-the-fly dequantization. |
| **DoRA** (Weight-Decomposed LoRA) | Decomposes $W$ into **magnitude** $m$ and **direction** $V$, applies LoRA only to direction | $W' = m \frac{V + \Delta V}{\|V + \Delta V\|_c}$ | LoRA + $d_{\text{out}}$ vector $m$ | Closer learning dynamics to full fine-tuning than vanilla LoRA; consistently outperforms LoRA at low ranks ($r=8$–$32$). Small extra compute during training (still zero at inference when merged). |

> **Interview Check:** Why initialize LoRA with $B = 0$ and $A \sim \mathcal{N}(0, \sigma^2)$ instead of both zero or both random?  
> If both are random, step 0 adds noise to the pretrained model and destabilizes loss. If both are zero, $\nabla_A = 0$ and $\nabla_B = 0$ (zero-gradient saddle!). Setting $B=0, A\neq 0$ guarantees $\Delta W = 0$ at step 0 while keeping $\nabla_B \propto A \neq 0$.

---

### 3.4 Alignment & Post-Training RL: RLHF (PPO) vs DPO vs GRPO

| Method | Models Kept in VRAM | Needs Reward Model? | Objective / Mechanism | Strengths & Weaknesses |
|---|---|---|---|---|
| **RLHF (PPO)** | **4 models** (Policy $\pi_\theta$, Ref $\pi_{\text{ref}}$, Reward $R_\phi$, Critic/Value $V_\psi$) | **Yes** | Maximize $\mathbb{E}[R_\phi(x,y)] - \beta\, \text{KL}(\pi_\theta \| \pi_{\text{ref}})$ with clipped surrogate ratio | Classic InstructGPT pipeline. Handles online exploration, **but** notoriously unstable, expensive (4 models in VRAM), sensitive to hyperparams & **reward hacking**. |
| **DPO** (Direct Preference Optimization) | **2 models** ($\pi_\theta, \pi_{\text{ref}}$) | **No** (closed-form!) | Reparameterizes optimal RLHF reward in terms of policy log-ratios on preference pairs $(y_w \succ y_l)$ | Simple binary cross-entropy loss, super stable, cheap. **Weakness:** offline; can suffer likelihood displacement (both $y_w$ and $y_l$ log-probs drop) or overfit to style/length bias. |
| **GRPO** (Group Relative Policy Optimization — DeepSeek-R1) | **2 models** ($\pi_\theta, \pi_{\text{ref}}$) | **Optional** (often rule-based verifiable rewards!) | Samples a **group of $G$ outputs** $\{o_1,\dots,o_G\}$ per prompt, computes **group-normalized advantage** $\hat{A}_i = \frac{r_i - \text{mean}(r)}{\text{std}(r)}$, **eliminates the Critic network!** | **2025–2026 standard for reasoning & math/code RL.** Cuts RL memory ~50% vs PPO. Pairs naturally with verifiable rewards (unit tests, exact math match). |

#### DPO Loss Equation

$$\mathcal{L}_{\text{DPO}}(\pi_\theta; \pi_{\text{ref}}) = -\mathbb{E}_{(x, y_w, y_l)}\left[\log \sigma\left(\beta \log \frac{\pi_\theta(y_w \mid x)}{\pi_{\text{ref}}(y_w \mid x)} - \beta \log \frac{\pi_\theta(y_l \mid x)}{\pi_{\text{ref}}(y_l \mid x)}\right)\right]$$

*Key insight:* The KL penalty $\beta$ keeps $\pi_\theta$ from drifting too far from $\pi_{\text{ref}}$ (preventing reward hacking / mode collapse into gibberish that fools a reward model).

---

### 3.5 Reasoning & Test-Time Compute (2025–2026)

Instead of only scaling *pretraining* compute, modern reasoning models (o1/o3, DeepSeek-R1, Gemini 2.5 Thinking) scale **test-time (inference) compute**:
- **RLVR (RL with Verifiable Rewards):** Train with GRPO using objective graders (math equivalence, code compilers + unit tests) rather than noisy human preference models. Models spontaneously discover **long Chain-of-Thought, self-verification, backtracking, and error correction** ("Aha moment").
- **Process Reward Models (PRM) vs Outcome Reward Models (ORM):** ORMs score only the final answer (sparse signal); PRMs score each intermediate reasoning step (dense signal, harder to label — often mined via Monte Carlo rollouts).
- **Search / Sampling at Inference:** Best-of-$N$ (majority voting / PRM-reranked), Beam Search, or MCTS. Scaling inference tokens shifts the compute budget from fixed training cost to per-query adaptive cost.

---

### 3.6 Quantization

Reducing numerical precision shrinks memory footprint **and** speeds up memory-bandwidth-bound LLM decoding.

| Format | Sign / Exp / Mantissa | Bytes | Dynamic Range | Primary Use Case |
|---|---|---|---|---|
| **FP32** | 1 / 8 / 23 | 4 | $\pm 3.4 \times 10^{38}$ | Master weights, optimizer states, numerically sensitive reductions |
| **FP16** | 1 / 5 / 10 | 2 | $\pm 65{,}504$ | Legacy mixed-precision training (requires **loss scaling** to avoid underflow!) |
| **BF16** | 1 / 8 / 7 | 2 | $\pm 3.4 \times 10^{38}$ (same as FP32!) | **Modern LLM training & serving standard.** No loss scaling needed; trades mantissa precision for huge exponent range. |
| **FP8 (E4M3 / E5M2)** | 1 / 4 / 3 or 1 / 5 / 2 | 1 | E4M3: ±448; E5M2: ±57K | H100/Blackwell native Tensor Cores (E4M3 for weights/activations forward, E5M2 for grads). **DeepSeek-V3 trained natively in FP8!** |
| **INT8** | Symmetric/Asymmetric | 1 | 256 discrete levels | Inference (SmoothQuant / W8A8) |
| **INT4** | Grouped (e.g., group=128) | 0.5 | 16 discrete levels | Inference (W4A16). **70B model fits in ~38–42 GB VRAM!** |

**Weight-Only Quantization Methods (PTQ — Post-Training Quantization):**
- **GPTQ:** Layer-by-layer second-order quantization using approximate **inverse Hessian** (Optimal Brain Quantization) to update unquantized weights and compensate for quantization error.
- **AWQ (Activation-Aware Weight Quantization):** Observes that **~1% of salient weight channels** correspond to large activation magnitudes. Scales those salient weights up before rounding (preserving them with lower relative error) and inversely scales activations. Usually beats GPTQ in speed & robustness with less overfitting to the calibration set.
- **SmoothQuant (W8A8):** Solves activation outliers (harder to quantize than weights) by mathematically migrating quantization difficulty from activations $X$ to weights $W$: $XW = (X \text{diag}(s)^{-1})(\text{diag}(s) W)$.

---

### 3.7 Distributed Training (3D/4D Parallelism)

| Strategy | What Is Split? | Communication Primitive | Best For | Memory Savings |
|---|---|---|---|---|
| **DDP** (Distributed Data Parallel) | **Data (batch)** only; full model replicated per GPU | **All-Reduce** on gradients (overlapped with backward) | Model fits on 1 GPU | None for weights/opt states |
| **ZeRO-1 / FSDP-1** | **Optimizer states** ($m, v$, FP32 master) sharded across $N_d$ GPUs | Reduce-Scatter (grads) + All-Gather (updated weights) | Medium models | ~4× optimizer reduction |
| **ZeRO-2 / FSDP-2** | **Optimizer states + Gradients** sharded | Reduce-Scatter grads | Large models | ~8× reduction |
| **ZeRO-3 / FSDP FULL_SHARD** | **Optimizer + Gradients + Model Parameters** sharded | All-Gather params on-demand per layer + Reduce-Scatter grads | Huge models, limited VRAM | **$N_d\times$ linear reduction** across everything! |
| **TP** (Tensor Parallelism, Megatron-LM) | **Matrices *within* each layer** (Column-parallel $W_q/W_k/W_v/W_{\text{up}}$, Row-parallel $W_o/W_{\text{down}}$) | **2× All-Reduce** per Transformer layer (in fwd & bwd) | **Inside 1 node** (requires ultra-fast **NVLink**, ~900 GB/s on H100!) | Splits weights **and** activations $N_t\times$ |
| **PP** (Pipeline Parallelism) | **Layers (stages)** across GPUs/nodes (e.g., layers 0–19 on GPU0, 20–39 on GPU1) | Point-to-point **Send/Recv** of activations (tiny!) | **Across nodes** (slow InfiniBand/Ethernet) | Splits weights $N_p\times$; introduces **pipeline bubble** (mitigated by **1F1B** micro-batching) |
| **CP / SP** (Context / Sequence Parallelism) | **Sequence dimension** $S$ (e.g., Ring Attention) | Ring P2P of K/V blocks | Ultra-long context (128K–1M tokens) | Splits activations & attention memory $N_c\times$ |

#### Mermaid Diagram 2: 3D Distributed Training Topology (TP × PP × DP/FSDP)

```mermaid
flowchart LR
    subgraph NODE0["Node 0 (Intra-Node NVLink 900 GB/s)"]
        direction TB
        subgraph PP0_R0["PP Stage 0 (Layers 0..19) — DP Replica 0"]
            G0["GPU 0<br/>TP Rank 0<br/>(Col/Row Slice)"] <-->|"All-Reduce<br/>(NVLink)"| G1["GPU 1<br/>TP Rank 1<br/>(Col/Row Slice)"]
        end
        subgraph PP0_R1["PP Stage 0 (Layers 0..19) — DP Replica 1"]
            G2["GPU 2<br/>TP Rank 0<br/>(Col/Row Slice)"] <-->|"All-Reduce<br/>(NVLink)"| G3["GPU 3<br/>TP Rank 1<br/>(Col/Row Slice)"]
        end
    end

    subgraph NODE1["Node 1 (Intra-Node NVLink 900 GB/s)"]
        direction TB
        subgraph PP1_R0["PP Stage 1 (Layers 20..39) — DP Replica 0"]
            G4["GPU 4<br/>TP Rank 0<br/>(Col/Row Slice)"] <-->|"All-Reduce<br/>(NVLink)"| G5["GPU 5<br/>TP Rank 1<br/>(Col/Row Slice)"]
        end
        subgraph PP1_R1["PP Stage 1 (Layers 20..39) — DP Replica 1"]
            G6["GPU 6<br/>TP Rank 0<br/>(Col/Row Slice)"] <-->|"All-Reduce<br/>(NVLink)"| G7["GPU 7<br/>TP Rank 1<br/>(Col/Row Slice)"]
        end
    end

    PP0_R0 ==>|"P2P Send/Recv Activations<br/>(InfiniBand)"| PP1_R0
    PP0_R1 ==>|"P2P Send/Recv Activations<br/>(InfiniBand)"| PP1_R1
    PP0_R0 <-.->|"ZeRO / FSDP Grad Reduce-Scatter<br/>& Param All-Gather"| PP0_R1
    PP1_R0 <-.->|"ZeRO / FSDP Grad Reduce-Scatter<br/>& Param All-Gather"| PP1_R1
```

**Pipeline Bubble Ratio:** With $p$ pipeline stages and $m$ micro-batches in GPipe / 1F1B:
$$\text{Bubble Fraction} = \frac{p - 1}{m + p - 1}$$
Keep $m \gg p$ (e.g., $m \ge 4p$) to keep GPU idle bubble $< 20\%$.

---

### 3.8 High-Throughput Inference Serving

LLM inference has **two distinct phases**:
1. **Prefill** (prompt processing): All prompt tokens processed in parallel → **compute-bound** (high Arithmetic Intensity). Dictates **TTFT (Time To First Token)**.
2. **Decode** (autoregressive generation): 1 token at a time reading all weights + entire KV cache from HBM → **memory-bandwidth-bound**. Dictates **TPOT / ITL (Time Per Output Token / Inter-Token Latency)**.

*(Modern systems like Splitwise / DistServe use **Disaggregated Prefill–Decode** so long prefills never stall latency-sensitive decode tokens!)*

#### vLLM PagedAttention & Continuous Batching
- **Problem before vLLM:** Static contiguous KV allocation wasted **60–80% of KV VRAM** via internal fragmentation (over-allocating for `max_seq_len`) and external fragmentation.
- **PagedAttention:** Borrows **OS virtual memory paging**! Splits each request's KV cache into fixed-size **blocks** (e.g., 16 tokens/block) stored non-contiguously in HBM, mapped via a logical-to-physical **block table**.
  - Waste drops to **< 4%** (only the last partially filled block).
  - Enables **copy-on-write prefix caching** (shared system prompts across thousands of requests!).
- **Continuous (Iteration-Level) Batching:** Instead of waiting for the longest sequence in a static batch to emit `<EOS>`, the scheduler injects a new request into the batch on the *very next decode step* as soon as any request finishes → **2–4× higher throughput**.

#### Speculative Decoding
Because decode is memory-bandwidth bound, verifying $K$ tokens in parallel takes nearly the **same wall-clock time** as generating 1 token!
1. A tiny **draft model** (e.g., 0.5B–1B, or **EAGLE / Medusa** draft heads) autoregressively proposes $K$ candidate tokens cheaply.
2. The large **target model** (e.g., 70B) evaluates all $K+1$ positions in **one parallel forward pass**.
3. **Rejection sampling** accepts matching tokens and resamples the first rejected token from $\text{norm}(\max(0, p_{\text{target}} - p_{\text{draft}}))$.
- **Result:** **Mathematically identical output distribution** (lossless!) with **2–3.5× decoding speedup** (scales with acceptance rate $\alpha$, typically highest on code/JSON/structured outputs).

---

## 4. 38 Tiered Interview Questions & Answers

### Basic Tier (Q1–Q10)

**Q1. Why do we need non-linear activation functions in neural networks?**  
Without non-linearities, stacking any number of linear layers collapses mathematically to a single matrix multiplication $W_{\text{eff}}\mathbf{x} + \mathbf{b}_{\text{eff}}$, which can only learn linear decision boundaries (cannot solve XOR).

**Q2. What happens if all weights in a neural network are initialized to zero?**  
**Symmetry failure:** Every neuron in a hidden layer computes the exact same activation and receives the exact same gradient on every step. All neurons remain identical forever (equivalent to a single neuron per layer).

**Q3. Why is BatchNorm not used in Transformers?**  
Sequence lengths vary per sample, batch sizes are often tiny (1–4) for long contexts, and token distributions differ wildly across positions. BatchNorm's batch-dependent stats and separate train/eval EMA statistics hurt stability. **LayerNorm / RMSNorm** normalize across features *per token*, making them completely batch-independent.

**Q4. Explain the difference between L1, L2 regularization, and AdamW weight decay.**  
L1 adds $\lambda \|\theta\|_1$ (promotes sparsity). L2 adds $\lambda \|\theta\|_2^2$ to the loss. In vanilla Adam, L2 gets divided by $\sqrt{v_t}$, weakening regularization for parameters with large historical gradients. **AdamW** decouples decay from the adaptive gradient step: $\theta \leftarrow (1 - \eta\lambda)\theta - \eta \hat{m}_t / (\sqrt{\hat{v}_t}+\epsilon)$.

**Q5. Why does `CrossEntropyLoss` accept raw logits instead of softmax outputs?**  
It fuses `log_softmax` + `NLLLoss` using the **Log-Sum-Exp trick** to avoid `exp()` overflow and `log(0)` underflow in low precision, and simplifies the gradient to $p - y$.

**Q6. What is the Dying ReLU problem?**  
If a neuron's pre-activation stays $< 0$ for all training examples (e.g., due to a huge LR update or negative bias), its gradient is permanently $0$, so it can never recover. Fixed by **Leaky ReLU, GELU, SiLU/SwiGLU**, lower LR, or proper He initialization.

**Q7. Why do we use Dropout, and how does PyTorch handle train vs eval?**  
Dropout randomly zeroes activations with probability $p$ during training to prevent co-adaptation (acts like implicit ensembling). PyTorch uses **inverted dropout**: scales surviving activations by $\frac{1}{1-p}$ during training so **eval mode is a zero-cost identity**. *(Modern LLMs trained on trillions of tokens largely set `dropout = 0.0` because they rarely repeat data.)*

**Q8. What is the difference between `model.eval()` and `torch.no_grad()`?**  
`model.eval()` toggles layer behavior (Dropout off, BatchNorm uses running stats). `torch.no_grad()` disables autograd graph construction and activation caching to save memory and speed up inference. **Always use both** during evaluation!

**Q9. How does Softmax temperature $T$ change generation?**  
$\text{softmax}(z_i / T)$: $T \to 0$ sharpens toward argmax (deterministic/greedy). $T > 1$ flattens the distribution (more randomness/creativity). $T = 1$ samples from the exact calibrated model distribution.

**Q10. Why do two $3\times 3$ convs outperform one $5\times 5$ conv?**  
Identical $5\times 5$ receptive field, **28% fewer parameters** ($18C^2$ vs $25C^2$), **28% fewer FLOPs**, and **two** non-linearities instead of one (more expressive).

---

### Intermediate Tier (Q11–Q20)

**Q11. Why do we scale dot-product attention by $1/\sqrt{d_k}$?**  
For unit-variance zero-mean $q, k \in \mathbb{R}^{d_k}$, $\text{Var}(q^\top k) = d_k$. Unscaled logits push softmax into flat saturation regions where gradients vanish. Dividing by $\sqrt{d_k}$ restores unit variance.

**Q12. Compare Pre-LN and Post-LN Transformers.**  
Post-LN (`LN(x + Sub(x))`) attenuates gradients through LayerNorm at each hop, requiring fragile warmup and hurting deep scaling. Pre-LN (`x + Sub(LN(x))`) preserves an unobstructed residual identity highway from loss to embeddings, enabling stable training of 100+ layer LLMs.

**Q13. Why is AdamW $\sim 3\times$–$4\times$ heavier in memory than model weights alone?**  
In mixed-precision training: BF16 weights ($2\Psi$) + BF16 grads ($2\Psi$) + FP32 master weights ($4\Psi$) + Adam $m_t$ ($4\Psi$) + $v_t$ ($4\Psi$) = **$16\Psi$ bytes** vs $2\Psi$ bytes for BF16 inference weights ($8\times$ total!).

**Q14. Why do modern LLMs prefer BF16 over FP16 for training?**  
BF16 keeps the **exact same 8-bit exponent range as FP32** ($\pm 3.4\times 10^{38}$), eliminating FP16's frequent overflow/underflow and removing the need for dynamic loss scaling.

**Q15. Explain gradient accumulation and one subtle bug with it.**  
Accumulating gradients across $K$ micro-batches simulates an effective batch size $B_{\text{eff}} = B_{\text{micro}} \times K$ without extra activation VRAM. **Subtle bug:** forgetting to divide loss by $K$ (which multiplies the effective gradient magnitude by $K$), or using BatchNorm (stats stay at micro-batch size).

**Q16. Why do we mask prompt tokens during SFT?**  
Using `ignore_index=-100` on prompt tokens forces the model to spend 100% of its gradient signal learning to *generate good assistant completions* rather than wasting capacity memorizing user prompts or system boilerplate.

**Q17. Compare LoRA and full fine-tuning on catastrophic forgetting.**  
LoRA constrains updates to a low-rank subspace ($\text{rank } r \ll d$), acting as a **strong structural regularizer** that preserves pretrained world knowledge better than full FT on small downstream datasets — though full FT can outperform on massive domain shifts (e.g., continual pretraining in a new language).

**Q18. Why does LSTM solve vanishing gradients better than vanilla RNN?**  
The LSTM cell state uses an **additive update** ($\mathbf{c}_t = \mathbf{f}_t \odot \mathbf{c}_{t-1} + \mathbf{i}_t \odot \tilde{\mathbf{c}}_t$) rather than repeated multiplication by $W_{hh}$, creating a gated linear highway where gradients propagate when forget gate $\mathbf{f}_t \approx 1$.

**Q19. When would you still choose a CNN over a ViT?**  
Small-to-medium datasets trained from scratch (strong locality/translation inductive biases), strict edge/mobile latency budgets (ConvNeXt / MobileNet), or ultra-high-resolution dense tasks without compute for windowed/hierarchical attention.

**Q20. Explain Classifier-Free Guidance (CFG) in diffusion models.**  
Drop text conditioning ~10% during training so one network learns both conditional and unconditional score/noise. At inference, extrapolate $\tilde{\epsilon} = \epsilon_\emptyset + s(\epsilon_c - \epsilon_\emptyset)$ with $s > 1$ to steer samples more strongly toward the prompt.

---

### Advanced Tier (Q21–Q30)

**Q21. Explain RoPE mathematically and why it replaced absolute positional embeddings.**  
RoPE applies a 2D rotation matrix $R_{\Theta, m}^d$ to pairs of dimensions in $Q$ and $K$ at position $m$. By orthogonality, $(R_m q)^\top (R_n k) = q^\top R_{n-m} k$: the attention score depends **purely on relative offset $(n-m)$**, preserves vector norms, caches cleanly in KV cache, and extends to 128K+ via YaRN/NTK scaling.

**Q22. Compute the KV cache size for a 70B GQA model ($L=80, H_{kv}=8, d_h=128$) at $B=32, S=16{,}384$ in BF16.**  
$2 \times 80 \times 8 \times 128 \times 16{,}384 \times 32 \times 2 = \mathbf{171.8\text{ GB}}$ (160 GiB) — larger than the 140 GB BF16 model weights themselves!

**Q23. How does FlashAttention achieve 2–4× speedup with *zero* approximation?**  
Standard attention is HBM-bandwidth bound from writing/reading the $O(N^2)$ attention matrix. FlashAttention tiles $Q, K, V$ into fast on-chip SRAM and uses **online softmax** (running max + sum rescaling) to compute the exact output without ever materializing the $N\times N$ matrix in HBM, recomputing it during backward.

**Q24. Compare PPO, DPO, and GRPO for LLM alignment.**  
PPO uses 4 models (policy, ref, reward, critic) for online RL — expressive but unstable & VRAM-heavy. DPO drops both reward & critic models into a closed-form offline preference loss (2 models) — simple but vulnerable to offline distribution shift. **GRPO** samples $G$ outputs per prompt and normalizes rewards *within the group* to eliminate the critic (2 models, online RL, ideal for verifiable math/code rewards).

**Q25. Explain the exact difference between GPTQ and AWQ.**  
Both are 4-bit weight-only PTQ methods. **GPTQ** uses approximate inverse Hessian updates to sequentially compensate quantization error across remaining weights. **AWQ** identifies the ~1% most salient weight channels via *activation magnitudes* and scales them up before rounding — faster, less calibration-set overfitting, stronger generalization.

**Q26. Why is Tensor Parallelism (TP) kept intra-node while Pipeline Parallelism (PP) spans inter-node?**  
TP requires **2 synchronous All-Reduce collectives per Transformer layer** inside the critical path of forward and backward — only tolerable over high-bandwidth intra-node NVLink (~900 GB/s). PP sends only small boundary activation tensors point-to-point between stages, easily hidden over slower inter-node InfiniBand.

**Q27. How does vLLM's PagedAttention cut KV cache waste from ~70% to <4%?**  
It allocates KV cache in fixed-size non-contiguous **blocks** (e.g., 16 tokens) mapped via a block table, like OS virtual memory paging. Eliminates pre-allocation for `max_seq_len` (internal fragmentation) and contiguous holes (external fragmentation), and enables **prefix caching** via copy-on-write.

**Q28. Why is Speculative Decoding mathematically lossless?**  
It runs a small draft model to propose $K$ tokens, verifies all $K+1$ in one parallel target-model forward pass, and uses **exact rejection sampling** (accept if $r < p_t/p_d$; otherwise resample from $\text{norm}(\max(0, p_t - p_d))$). The marginal distribution provably equals the target model's exact distribution!

**Q29. Explain SwiGLU's $\frac{8}{3} d_{\text{model}}$ hidden dimension.**  
Standard MLP uses 2 matrices ($W_{\text{up}}, W_{\text{down}}$) with hidden dim $4d$ → $8d^2$ params. SwiGLU uses **3 matrices** ($W_{\text{gate}}, W_{\text{up}}, W_{\text{down}}$). Setting hidden dim $h = \frac{2}{3} \cdot 4d = \frac{8}{3}d$ yields $3 \cdot d \cdot \frac{8}{3}d = 8d^2$ params — exact parameter parity!

**Q30. Why did Flow Matching replace DDPM in SD3, Flux, and Sora?**  
DDPM learns curved stochastic noise-to-data paths requiring many solver steps. Flow Matching regresses directly onto constant velocity fields along **straight-line interpolations** $\mathbf{x}_t = (1-t)\mathbf{x}_0 + t\mathbf{x}_1$, enabling high-fidelity generation in **4–20 ODE steps** instead of 50–1000.

---

### Staff / Research Tier (Q31–Q38)

**Q31. Why did Llama-3-8B train on 15T tokens when Chinchilla says 160B tokens?**  
Chinchilla optimizes *training FLOPs* for a one-off model. Production LLMs serve billions of queries, so total lifecycle cost = Training + Inference. Overtraining a smaller 8B model ~94× past Chinchilla minimizes **inference latency and $/token** at production scale while matching much larger Chinchilla-optimal models.

**Q32. How does DeepSeek's Multi-Head Latent Attention (MLA) shrink the KV cache further than GQA?**  
Instead of dropping KV heads like GQA, MLA projects hidden states into a single **low-rank compressed latent vector** $c_{kv} \in \mathbb{R}^{d_c}$ ($d_c \ll H_q d_h$) and caches *only* $c_{kv}$ (plus a small decoupled RoPE key). During attention, the up-projection matrices $W_{UK}, W_{UV}$ are **absorbed directly into $W_Q$ and $W_O$** via matrix associativity — shrinking KV cache ~10–20× while *retaining full MHA expressiveness*.

**Q33. Diagnose reward hacking in RLHF/GRPO and give 3 concrete mitigations.**  
The policy exploits flaws in the proxy reward (e.g., verbosity bias, flattering sycophancy, formatting tricks, or gaming weak unit tests). Mitigations: (1) **KL penalty** ($\beta$) anchoring to $\pi_{\text{ref}}$, (2) **verifiable/programmatic rewards** (RLVR) with held-out adversarial tests, (3) **reward ensembling / length penalty** and frequent online RM retraining.

**Q34. What is the difference between ZeRO-3 / FSDP `FULL_SHARD` and activation checkpointing?**  
ZeRO-3 shards *static state* (params, grads, optimizer states) across GPUs at the cost of All-Gather / Reduce-Scatter communication. Activation checkpointing reduces *dynamic activation memory* (which grows with batch × seq_len × layers!) by discarding intermediate activations during forward and recomputing them in backward (+33% FLOPs). Production 100B+ runs almost always combine **both**.

**Q35. Explain MoE load-balancing collapse and DeepSeek-V3's auxiliary-loss-free fix.**  
Standard MoE uses an auxiliary loss to force balanced routing, but a large aux loss weight fights the language-modeling objective and degrades quality (**interference**). DeepSeek-V3 removes the aux loss from the gradient and instead maintains a **per-expert dynamic bias term $b_i$** added only during routing selection: if an expert is overloaded, nudge $b_i$ down; if underloaded, nudge $b_i$ up. Achieves balance with zero quality degradation!

**Q36. What is Disaggregated Prefill–Decode serving and when does it win?**  
Mixing compute-bound prefills (long RAG prompts) and memory-bandwidth-bound decodes on the same GPU causes massive **inter-token latency spikes (tail ITL jitter)** whenever a long prefill enters the batch. Disaggregating them onto separate GPU pools (connected via fast RDMA/NVLink KV transfer) lets prefill maximize TFLOPs and decode maximize low-latency HBM bandwidth independently.

**Q37. How do you compute Model FLOPs Utilization (MFU) and what is "good" on H100s?**  
$$\text{MFU} = \frac{6 N \cdot (\text{tokens/sec})}{N_{\text{GPUs}} \times \text{Peak BF16 TFLOPs/GPU}}$$
(H100 SXM5 peak dense BF16 = 989 TFLOPs). **Good MFU:** 45–60% for dense LLMs (Llama-3-405B hit ~38–43% across 16K H100s); 20–35% is typical for unoptimized or heavy-MoE/small-batch runs.

**Q38. If your 70B model fits in VRAM for inference, why is single-request decode still slow?**  
At $B=1$, decode must read **all 140 GB of BF16 weights** from HBM to compute just 1 token! On an H100 (3.35 TB/s HBM3), the *theoretical physics ceiling* is $3350 / 140 \approx \mathbf{24\text{ tokens/sec}}$ (TPOT $\approx 42$ ms) even if compute were infinitely fast. To go faster: **quantize weights** (INT4/FP8 → 4× less bytes read), **tensor parallelism** (aggregate HBM bandwidth across GPUs), or **speculative decoding**.

---

## 5. 5 Production Deep Learning War Stories

### War Story 1: Sudden Loss Spike → `NaN` Explosion at Step 42,000 (Pretraining)
- **Symptom:** A 13B LLM pretraining run trained smoothly to loss `2.14`, then jumped to `6.8` → `NaN` within 3 steps.
- **Root Cause:** An unscaled FP16/BF16 attention logit outlier inside a single corrupted web document (repeating Unicode tokens) drove QK dot-product logits above `100`, causing softmax/variance instability, and the gradient norm exploded before Adam's $\beta_2 = 0.999$ could adapt.
- **Investigation:** Logged per-layer max activation norm and grad norm; replayed the exact failing micro-batch checkpoint in FP32 with `torch.autograd.detect_anomaly()`.
- **Fix:** Rewound 2 checkpoints, **skipped/quarantined the corrupted data shard**, lowered AdamW $\beta_2$ to `0.95`, added **QK-Norm** (RMSNorm on $Q$ and $K$), and enforced global grad norm clipping (`1.0`).
- **Prevention:** Automated data deduplication/anomaly filtering + Z-loss regularization ($\alpha \log^2 Z$) on final logits to penalize logit drift.

### War Story 2: Silent Dead ReLUs — Training Loss Flatlines Above Random
- **Symptom:** A 12-layer CNN/MLP audio classifier trained with zero errors and healthy-looking GPU utilization, yet validation accuracy plateaued at chance (10%).
- **Root Cause:** An aggressive learning rate combined with negative bias init pushed **94% of ReLU units permanently $< 0$** by epoch 2. Gradients flowing through those units were literally `0.0`.
- **Investigation:** Attached forward hooks logging `% zeros` per ReLU layer and gradient histogram norms per layer; saw layers 3–12 outputting all zeros.
- **Fix:** Switched to **He (Kaiming) init**, replaced ReLU with **GELU / SiLU**, added BatchNorm/LayerNorm, and reduced LR $5\times$ with 5% linear warmup.
- **Prevention:** CI sanity check: overfit a single 8-sample batch to loss `< 0.01` + track dead-neuron fraction in TensorBoard/W&B.

### War Story 3: OOM Crash During Distributed Training (Hidden Memory Leak)
- **Symptom:** 8× A100 80GB FSDP training ran fine for 300 steps, then crashed with `CUDA OutOfMemoryError` at step 312 when a longer sequence batch arrived.
- **Root Cause:** Two culprits: (1) variable-length batches with occasional `seq_len=8192` spiked **non-checkpointed activation memory** quadratically, and (2) logging code appended `loss` tensor (with autograd graph attached!) instead of `loss.item()` to a Python list!
- **Investigation:** Captured `torch.cuda.memory._snapshot()` and visualized in PyTorch Memory Viz — saw sawtooth retained tensors growing every step.
- **Fix:** Fixed `loss.item()` detach bug, enabled **FlashAttention-2** ($O(N)$ attention memory), turned on selective **activation checkpointing**, and sorted/bucketed sequences by length.
- **Prevention:** Run a synthetic **worst-case max-length batch** smoke test before launching multi-day runs.

### War Story 4: Production KV Cache Exhaustion Under Traffic Spike
- **Symptom:** A vLLM-served 70B RAG assistant ran smoothly at 30 req/s, but during peak traffic, latency jumped from 400 ms TTFT to **14 seconds** and requests began timing out.
- **Root Cause:** Users started pasting 20K-token PDFs into the prompt. Because the engine lacked aggressive prefix caching and allowed unbounded `max_tokens`, **KV cache hit 99.8% utilization**, triggering continuous **recomputation/preemption thrashing** (evicting running requests and re-prefilling them!).
- **Investigation:** Monitored `vllm:gpu_cache_usage_perc` and `vllm:num_preemptions_total`; saw preemptions spike from 0 to 120/min.
- **Fix:** Enabled **Automatic Prefix Caching (APC)** for shared system prompts/docs, moved KV cache from BF16 to **FP8** (doubling capacity!), enforced per-tenant token caps, and capped `max_num_batched_tokens` to prevent prefill starvation of decode.
- **Prevention:** Load-test with p99 long-prompt distributions (not average length!), alert when KV cache usage > 85% or preemption rate > 0.

### War Story 5: Catastrophic Forgetting After Domain Fine-Tuning
- **Symptom:** After full fine-tuning a 8B instruct model on 40K legal QA pairs, legal F1 jumped +18%, **but general instruction-following, math, and JSON tool-calling crashed -35%**.
- **Root Cause:** Too high a learning rate (`5e-5` full FT) on a narrow, repetitive dataset overwrote pretrained general reasoning representations (**catastrophic forgetting** / distribution collapse).
- **Investigation:** Ran an automated eval harness (MMLU, GSM8K, BFCL JSON schema accuracy) alongside the domain eval — immediately flagged regression.
- **Fix:** Switched to **LoRA/DoRA ($r=32$, all linear layers)** with a **lower LR** and **data replay mixing** (80% legal + 20% diverse general/instruction/JSON data). Recovered 98% of general capabilities while keeping +16% legal F1.
- **Prevention:** Always pair domain evals with a **general capability regression suite** as a mandatory release gate.

---

## 6. 10 Verbatim "60-Second vs 3-Minute" Answer Scripts

### Script 1: "How does Self-Attention work, and why $\sqrt{d_k}$?"
- **60-Second:** "Self-attention lets every token compute a weighted average of all other tokens' Values, where weights come from softmax of Query–Key dot products. Because the dot product of two $d_k$-dimensional unit-variance vectors has variance $d_k$, large $d_k$ pushes softmax into extreme flat regions where gradients vanish. Dividing by $\sqrt{d_k}$ restores unit variance and keeps gradients healthy."
- **3-Minute Expansion:** Add Multi-Head Attention (parallel subspaces for syntax/coreference/induction), causal masking for autoregressive training ($M_{ij}=-\infty$ for $j>i$), complexity ($O(n^2 d)$ compute and naive memory), and pivot directly to **FlashAttention** (SRAM tiling + online softmax eliminates the $O(n^2)$ HBM bottleneck).

### Script 2: "Explain RoPE vs ALiBi vs Absolute Positional Embeddings."
- **60-Second:** "Self-attention is permutation-equivariant, so it needs position info. Absolute embeddings add a lookup vector per index, failing past max training length. RoPE rotates $Q$ and $K$ pairs by position-dependent angles so their dot product depends strictly on *relative* distance $(n-m)$, while ALiBi simply subtracts a linear distance penalty from attention logits."
- **3-Minute Expansion:** Show norm preservation of orthogonal rotations, explain why RoPE caches cleanly in KV cache (rotate once before appending), and cover **NTK/YaRN frequency scaling** for extending Llama-3 from 8K to 128K context.

### Script 3: "Walk me through KV Caching and GQA."
- **60-Second:** "During autoregressive decoding, past tokens' Keys and Values don't change, so we cache them in GPU HBM instead of recomputing them at every step — turning $O(S^2)$ decode into $O(S)$ per token at the cost of memory. GQA cuts that memory dramatically by sharing each KV head across a group of Query heads (e.g., 8:1 in Llama-3-70B), saving 8× VRAM with almost zero quality loss."
- **3-Minute Expansion:** Write out the exact formula $2 L H_{kv} d_h S B b$, plug in Llama-3-70B numbers (~320 KB/token), contrast with MHA/MQA and **DeepSeek MLA** (low-rank latent compression + matrix absorption).

### Script 4: "What is FlashAttention and why is it faster?"
- **60-Second:** "FlashAttention computes *exact* attention with zero approximation, purely by being IO-aware. Instead of writing the huge $N\times N$ attention matrix to slow GPU HBM, it tiles $Q, K, V$ into fast on-chip SRAM and uses online softmax rescaling to compute outputs in a single fused pass — slashing memory to $O(N)$ and speeding up attention 2–4×."
- **3-Minute Expansion:** Contrast HBM vs SRAM bandwidth (~3 TB/s vs ~33 TB/s on H100), explain the running max/sum rescaling formula, backward recomputation trade-off, and mention FlashAttention-3 using Hopper TMA/WGMMA/FP8.

### Script 5: "LoRA vs QLoRA vs DoRA — which do you pick?"
- **60-Second:** "LoRA freezes base weights and learns low-rank update matrices $BA$ with $B=0$ at init — zero inference latency once merged. QLoRA stores the frozen base in 4-bit NF4 with double quantization so a 70B model fits on one 48 GB GPU. DoRA splits weights into magnitude and direction and applies LoRA only to direction, matching full fine-tuning closer at low ranks."
- **3-Minute Expansion:** Explain why applying LoRA to *all* linear layers beats attention-only (`q,v`), rank selection heuristic ($r=16$–$64$, $\alpha = 2r$), and when full FT still wins (large continual pretraining / new languages).

### Script 6: "Compare PPO, DPO, and GRPO."
- **60-Second:** "All three align LLMs after SFT while anchoring to a reference model via KL penalty. PPO runs online RL with 4 models (policy, ref, reward, critic) — flexible but unstable and VRAM-heavy. DPO drops reward and critic into a closed-form preference loss (2 models), simple but offline. GRPO samples a group of answers per prompt and normalizes rewards *within the group*, eliminating the critic for online RL — ideal for verifiable math and code reasoning."
- **3-Minute Expansion:** Write the DPO loss intuition, explain reward hacking + length bias, and connect GRPO to **DeepSeek-R1 / RLVR** and emerging chain-of-thought self-verification.

### Script 7: "How do you serve a 70B LLM at high throughput and low latency?"
- **60-Second:** "LLM serving splits into compute-bound prefill (TTFT) and memory-bandwidth-bound decode (TPOT). I'd use vLLM/SGLang with **PagedAttention** (near-zero KV fragmentation + prefix caching), **continuous batching** to keep GPUs saturated, **FP8 or AWQ INT4 quantization** to cut HBM reads, and **speculative decoding** to multiply decode speed losslessly."
- **3-Minute Expansion:** Calculate the $B=1$ decode roof (3.35 TB/s / 140 GB ≈ 24 tok/s on H100), explain TP across NVLink for aggregating HBM bandwidth, and finish with **Disaggregated Prefill–Decode** for tail-latency SLAs.

### Script 8: "How do you train a 100B+ model across hundreds of GPUs?"
- **60-Second:** "We combine **3D Parallelism**: **Tensor Parallelism (TP)** intra-node over fast NVLink to split layer matrices, **Pipeline Parallelism (PP)** inter-node with 1F1B micro-batching to split layers with small P2P activations, and **Data Parallelism (ZeRO/FSDP)** to shard optimizer states, gradients, and weights across replicas."
- **3-Minute Expansion:** Walk through the exact $16\Psi$ byte memory formula, pipeline bubble ratio $\frac{p-1}{m+p-1}$, adding **Context Parallelism** for >64K seqs, and **activation checkpointing** + FP8/BF16 mixed precision.

### Script 9: "Explain Quantization: FP8 vs GPTQ vs AWQ."
- **60-Second:** "Quantization cuts bytes per weight, directly speeding up memory-bandwidth-bound decode. **FP8** is native on H100/Blackwell for both training and serving. For 4-bit weight-only PTQ, **GPTQ** compensates rounding error via approximate inverse Hessian, while **AWQ** protects the ~1% most salient weight channels identified by activation magnitudes — usually faster and more robust."
- **3-Minute Expansion:** Contrast BF16 vs FP16 exponent range, discuss activation outliers and **SmoothQuant** for W8A8, and note group-wise quantization (`group_size=128`) as the quality sweet spot.

### Script 10: "My training loss just hit `NaN` — how do you debug it?"
- **60-Second:** "I check the exact step and gradient norm spike first. Common culprits are bad/corrupted data tokens, LR too high or missing warmup, FP16 overflow without loss scaling, or attention logit explosion. I replay the failing micro-batch in FP32 with anomaly detection to isolate the layer, quarantine the bad batch, and harden with BF16, QK-Norm, and global grad clipping."
- **3-Minute Expansion:** Discuss checking AdamW $\beta_2$ (lower to 0.95), inspecting per-layer activation norms via forward hooks, adding Z-loss on logits, and verifying checkpoint replay determinism.

---

## 7. 6 Follow-Up Trap Chains

1. **Attention Trap:** *"You said dividing by $\sqrt{d_k}$ keeps variance at 1. What if you trained in FP16 with huge sequence lengths and loss still became NaN?"* → **Answer:** Unscaled outlier embeddings/logits before softmax → **QK-Norm** (RMSNorm on Q/K) + switch to **BF16** + Z-loss.
2. **BatchNorm Trap:** *"If LayerNorm works better for Transformers, why did ResNet use BatchNorm?"* → **Answer:** ResNets run with fixed spatial $H\times W$ and large batches, where averaging across $B \times H \times W$ yields low-noise stats and preserves relative channel contrast across spatial positions (crucial for vision). LayerNorm can mix disparate spatial scales.
3. **LoRA Trap:** *"Your LoRA model beats full FT on your legal eval — should we delete full fine-tuning from our toolkit?"* → **Answer:** No! On *small* datasets, LoRA wins via low-rank regularization. When injecting massive new knowledge (new language, huge code corpus) or doing heavy alignment/RL, full FT has higher capacity and beats rank-constrained updates.
4. **KV Cache Trap:** *"If we use FlashAttention at inference, do we still need a KV cache?"* → **Answer:** **Yes!** FlashAttention optimizes the *computation* of $QK^\top V$ inside SRAM so it never materializes the $N\times N$ matrix, but during autoregressive decode you still must store past $K, V$ vectors across decode steps (otherwise you'd recompute the whole prompt every token!).
5. **Quantization Trap:** *"If INT4 cuts model size 4×, does throughput always increase 4×?"* → **Answer:** **No!** Only at small batch sizes (memory-bandwidth bound). At large batch sizes (compute bound), dequantization overhead can actually make W4A16 *slower* than FP8/BF16 Tensor Cores!
6. **Chinchilla Trap:** *"Chinchilla proved 20 tokens/param is optimal — why would anyone train an 8B model on 15T tokens?"* → **Answer:** Chinchilla minimizes *training* compute only. When serving billions of users, inference compute dwarfs training compute; overtraining a smaller model dramatically lowers serving cost and latency at fixed accuracy.

---

## 8. Bar-Raiser Rubric (Mid / Senior / Staff)

| Dimension | Mid-Level (L4) | Senior (L5) | Staff / Principal (L6+) |
|---|---|---|---|
| **Math & Core DL** | Explains activations, backprop, Adam, overfitting correctly | Derives $\sqrt{d_k}$, Pre-LN vs Post-LN, AdamW memory ($16\Psi$), Xavier/He | Connects math directly to failure modes (logit drift, spectral norm, Hessian quantization) |
| **Architectures** | Describes CNN, RNN, Transformer high-level | Explains RoPE, GQA, FlashAttention tiling, ViT vs CNN biases, Flow Matching | Designs custom trade-offs: MLA vs GQA, MoE aux-loss-free balancing, SSM hybrids |
| **Post-Training & RL** | Knows SFT vs LoRA vs RLHF conceptually | Explains QLoRA/DoRA, DPO loss, GRPO vs PPO, reward hacking | Designs end-to-end post-training recipes (data mix, RLVR, eval regression gates, test-time compute) |
| **Systems & Scale** | Knows GPU OOM fixes (smaller batch, FP16) | Calculates KV cache math, explains FSDP vs TP vs PP, vLLM PagedAttention | Budgets full cluster topology (NVLink vs IB, MFU, disaggregated prefill–decode, $/1M tokens) |
| **Debugging / Judgment** | Reacts to obvious errors (syntax, loss curve) | Systematic root-cause isolation (hooks, anomaly detection, data replay) | Prevents failure classes proactively via invariants, canary evals, and production SLOs |

---

## 9. 20 Night-Before Flashcards

1. **Linear stack without activations** → collapses to single $W_{\text{eff}}\mathbf{x}+\mathbf{b}$.
2. **Xavier vs He init** → Xavier: $\frac{2}{n_{\text{in}}+n_{\text{out}}}$ (tanh/sigmoid); He: $\frac{2}{n_{\text{in}}}$ (ReLU).
3. **RMSNorm vs LayerNorm** → No mean subtraction, no bias $\beta$; 10–40% faster, equal quality.
4. **Pre-LN vs Post-LN** → Pre-LN preserves unimpeded identity gradient highway.
5. **AdamW key fix** → Decoupled weight decay outside adaptive $1/\sqrt{v_t}$ scaling.
6. **Mixed-precision AdamW static memory** → **$16\Psi$ bytes** (2 BF16 W + 2 BF16 G + 4 FP32 W + 4 $m$ + 4 $v$).
7. **Training FLOPs rule** → **$C \approx 6ND$** (2 fwd + 4 bwd).
8. **Chinchilla rule** → **$D \approx 20N$** (training-optimal; modern models overtrain heavily for inference!).
9. **Why $1/\sqrt{d_k}$?** → Restores $\text{Var}(q^\top k) = 1$, preventing softmax saturation.
10. **RoPE core property** → $(R_m q)^\top (R_n k) = q^\top R_{n-m} k$ (exact relative position!).
11. **KV Cache formula** → **$2 \cdot L \cdot H_{kv} \cdot d_h \cdot S \cdot B \cdot b$** bytes.
12. **FlashAttention secret** → SRAM tiling + **online softmax** rescaling; exact, $O(N)$ memory.
13. **SwiGLU hidden dim** → $\frac{8}{3}d_{\text{model}}$ to match $4d$ standard MLP param count.
14. **LoRA init** → $A \sim \mathcal{N}(0,\sigma^2)$, **$B = 0$** ($\Delta W = 0$ at step 0, $\nabla_B \neq 0$).
15. **PPO vs DPO vs GRPO** → 4 models (online) vs 2 models (offline) vs **2 models (online, group-relative, no critic!)**.
16. **BF16 vs FP16** → BF16 has FP32's 8-bit exponent (no loss scaling needed).
17. **GPTQ vs AWQ** → Inverse Hessian compensation vs scaling ~1% activation-salient weight channels.
18. **TP vs PP placement** → TP intra-node (NVLink All-Reduce); PP inter-node (small P2P activations).
19. **vLLM PagedAttention** → Non-contiguous KV blocks (<4% waste) + continuous batching + prefix caching.
20. **Speculative decoding** → Draft $K$ tokens, verify in 1 parallel target pass, rejection-sample → **lossless 2–3.5× speedup**.

---
*End of Deep Learning, LLMs & Generative AI Interview Bible (2025–2026).*


---

## 10. Reference PyTorch Implementations (Interview Whiteboard & Coding Ready)

These compact, production-idiomatic PyTorch implementations cover the exact primitives interviewers ask you to code live.

### 10.1 RMSNorm & SwiGLU FFN

```python
import torch
import torch.nn as nn
import torch.nn.functional as F


class RMSNorm(nn.Module):
    """Root Mean Square Layer Normalization (Llama / Mistral / Qwen)."""

    def __init__(self, dim: int, eps: float = 1e-6):
        super().__init__()
        self.eps = eps
        self.weight = nn.Parameter(torch.ones(dim))

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # Compute variance in FP32 for numerical stability under BF16/FP16 AMP
        orig_dtype = x.dtype
        x_fp32 = x.float()
        rms = torch.rsqrt(x_fp32.pow(2).mean(dim=-1, keepdim=True) + self.eps)
        return (x_fp32 * rms).to(orig_dtype) * self.weight


class SwiGLU(nn.Module):
    """SwiGLU Feed-Forward Network with 8/3*d hidden dimension parity."""

    def __init__(self, d_model: int, multiple_of: int = 256):
        super().__init__()
        hidden = int(2 * (4 * d_model) / 3)
        # Round up to hardware-friendly multiple for Tensor Core alignment
        hidden = multiple_of * ((hidden + multiple_of - 1) // multiple_of)

        self.w_gate = nn.Linear(d_model, hidden, bias=False)
        self.w_up = nn.Linear(d_model, hidden, bias=False)
        self.w_down = nn.Linear(hidden, d_model, bias=False)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return self.w_down(F.silu(self.w_gate(x)) * self.w_up(x))
```

> **Key interview detail:** Always compute the RMSNorm reduction in **FP32**, then cast back to BF16/FP16 before multiplying by `self.weight`. Accumulating squares in FP16 easily overflows or loses precision!

---

### 10.2 Rotary Positional Embeddings (RoPE)

```python
def precompute_rope_freqs(
    head_dim: int, max_seq_len: int, base: float = 500_000.0
) -> tuple[torch.Tensor, torch.Tensor]:
    """Precompute cos/sin tables of shape [max_seq_len, head_dim // 2]."""
    assert head_dim % 2 == 0
    inv_freq = 1.0 / (base ** (torch.arange(0, head_dim, 2).float() / head_dim))
    positions = torch.arange(max_seq_len).float()
    freqs = torch.outer(positions, inv_freq)  # [S, head_dim/2]
    return torch.cos(freqs), torch.sin(freqs)


def apply_rope(
    x: torch.Tensor, cos: torch.Tensor, sin: torch.Tensor
) -> torch.Tensor:
    """
    x: [B, H, S, D]
    cos, sin: [S, D//2]
    """
    x1 = x[..., 0::2]  # even indices
    x2 = x[..., 1::2]  # odd indices
    cos = cos.unsqueeze(0).unsqueeze(0)  # [1, 1, S, D//2]
    sin = sin.unsqueeze(0).unsqueeze(0)

    # 2D rotation: (x1 + i*x2) * (cos + i*sin)
    out1 = x1 * cos - x2 * sin
    out2 = x1 * sin + x2 * cos
    return torch.stack((out1, out2), dim=-1).flatten(-2)
```

---

### 10.3 Grouped-Query Attention (GQA) with KV Cache

```python
import math


class GroupedQueryAttention(nn.Module):
    """Decoder-only GQA supporting both prefill and cached autoregressive decode."""

    def __init__(self, d_model: int, n_heads: int, n_kv_heads: int):
        super().__init__()
        assert d_model % n_heads == 0
        assert n_heads % n_kv_heads == 0

        self.n_heads = n_heads
        self.n_kv_heads = n_kv_heads
        self.n_rep = n_heads // n_kv_heads
        self.head_dim = d_model // n_heads

        self.w_q = nn.Linear(d_model, n_heads * self.head_dim, bias=False)
        self.w_k = nn.Linear(d_model, n_kv_heads * self.head_dim, bias=False)
        self.w_v = nn.Linear(d_model, n_kv_heads * self.head_dim, bias=False)
        self.w_o = nn.Linear(n_heads * self.head_dim, d_model, bias=False)

    def forward(
        self,
        x: torch.Tensor,
        cos: torch.Tensor,
        sin: torch.Tensor,
        kv_cache: tuple[torch.Tensor, torch.Tensor] | None = None,
    ) -> tuple[torch.Tensor, tuple[torch.Tensor, torch.Tensor]]:
        B, S, _ = x.shape

        q = self.w_q(x).view(B, S, self.n_heads, self.head_dim).transpose(1, 2)
        k = self.w_k(x).view(B, S, self.n_kv_heads, self.head_dim).transpose(1, 2)
        v = self.w_v(x).view(B, S, self.n_kv_heads, self.head_dim).transpose(1, 2)

        # Rotate Q and K at their absolute positions before caching K
        start_pos = kv_cache[0].shape[2] if kv_cache is not None else 0
        cos_slice = cos[start_pos : start_pos + S]
        sin_slice = sin[start_pos : start_pos + S]
        q = apply_rope(q, cos_slice, sin_slice)
        k = apply_rope(k, cos_slice, sin_slice)

        if kv_cache is not None:
            k = torch.cat([kv_cache[0], k], dim=2)
            v = torch.cat([kv_cache[1], v], dim=2)
        new_cache = (k, v)

        # Broadcast KV heads to match Q heads (zero-copy view in optimized kernels)
        k_exp = k.repeat_interleave(self.n_rep, dim=1)
        v_exp = v.repeat_interleave(self.n_rep, dim=1)

        # Scaled dot-product attention (uses FlashAttention automatically on CUDA)
        out = F.scaled_dot_product_attention(
            q,
            k_exp,
            v_exp,
            is_causal=(kv_cache is None and S > 1),
        )
        out = out.transpose(1, 2).contiguous().view(B, S, -1)
        return self.w_o(out), new_cache
```

---

### 10.4 Online Softmax (The Math Behind FlashAttention)

Given a vector split into blocks $x^{(1)}, x^{(2)}, \dots, x^{(T)}$, we can compute exact $\text{softmax}(x) V$ in **one streaming pass** without knowing the global maximum upfront:

For each new block $x^{(j)}$ with corresponding value block $V^{(j)}$:
1. Block max: $m_{\text{block}} = \max(x^{(j)})$
2. New running max: $m_{\text{new}} = \max(m_{\text{prev}}, m_{\text{block}})$
3. Rescale factor: $\alpha = \exp(m_{\text{prev}} - m_{\text{new}})$
4. New running denominator:
   $$\ell_{\text{new}} = \ell_{\text{prev}} \cdot \alpha + \sum \exp\left(x^{(j)} - m_{\text{new}}\right)$$
5. Update unnormalized output accumulator:
   $$O_{\text{new}} = O_{\text{prev}} \cdot \alpha + \exp\left(x^{(j)} - m_{\text{new}}\right) V^{(j)}$$
6. At the very end, normalize once: $O_{\text{final}} = O_T / \ell_T$.

```python
def online_attention_row(
    q: torch.Tensor,
    K: torch.Tensor,
    V: torch.Tensor,
    block_size: int = 64,
) -> torch.Tensor:
    """Exact single-query attention using FlashAttention-style online softmax."""
    N, d = K.shape
    scale = 1.0 / math.sqrt(d)
    m = torch.tensor(float("-inf"), device=q.device)
    l = torch.tensor(0.0, device=q.device)
    acc = torch.zeros(d, device=q.device)

    for start in range(0, N, block_size):
        k_blk = K[start : start + block_size]
        v_blk = V[start : start + block_size]

        scores = (k_blk @ q) * scale  # [block_size]
        m_blk = scores.max()
        m_new = torch.maximum(m, m_blk)

        alpha = torch.exp(m - m_new)
        p_blk = torch.exp(scores - m_new)

        l = l * alpha + p_blk.sum()
        acc = acc * alpha + p_blk @ v_blk
        m = m_new

    return acc / l
```

---

### 10.5 LoRA Linear Wrapper (With Exact Merge)

```python
class LoRALinear(nn.Module):
    """Wraps a frozen nn.Linear layer with trainable low-rank adapters."""

    def __init__(
        self,
        base_layer: nn.Linear,
        rank: int = 16,
        alpha: float = 32.0,
        dropout: float = 0.05,
        use_rslora: bool = False,
    ):
        super().__init__()
        self.base = base_layer
        for p in self.base.parameters():
            p.requires_grad = False

        in_f, out_f = base_layer.in_features, base_layer.out_features
        self.rank = rank
        # Standard LoRA: alpha / r; rsLoRA: alpha / sqrt(r) for high-rank stability
        self.scaling = alpha / math.sqrt(rank) if use_rslora else alpha / rank
        self.drop = nn.Dropout(dropout)

        self.lora_A = nn.Parameter(torch.empty(rank, in_f))
        self.lora_B = nn.Parameter(torch.zeros(out_f, rank))
        nn.init.kaiming_uniform_(self.lora_A, a=math.sqrt(5))

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        base_out = self.base(x)
        lora_out = (self.drop(x) @ self.lora_A.t() @ self.lora_B.t()) * self.scaling
        return base_out + lora_out

    @torch.no_grad()
    def merge_into_base(self) -> nn.Linear:
        """Zero-overhead inference: fold ΔW = scaling * B @ A into base weight."""
        delta = (self.lora_B @ self.lora_A) * self.scaling
        self.base.weight.add_(delta)
        return self.base
```

> **Note on rsLoRA (Rank-Stabilized LoRA):** At large ranks ($r \ge 64$), standard $\alpha/r$ scaling shrinks updates too aggressively and stalls learning. **rsLoRA** uses $\alpha / \sqrt{r}$, stabilizing training across ranks.

---

### 10.6 GRPO Loss (DeepSeek-R1 Style)

```python
def grpo_loss(
    log_probs: torch.Tensor,      # [B, G, T] current policy token log-probs
    old_log_probs: torch.Tensor,  # [B, G, T] rollout policy log-probs
    ref_log_probs: torch.Tensor,  # [B, G, T] frozen reference log-probs
    rewards: torch.Tensor,        # [B, G] scalar outcome/verifiable reward per completion
    mask: torch.Tensor,           # [B, G, T] 1 for completion tokens, 0 for padding
    clip_eps: float = 0.2,
    beta_kl: float = 0.04,
) -> torch.Tensor:
    # Group-relative advantage (NO critic network!)
    mean_r = rewards.mean(dim=1, keepdim=True)
    std_r = rewards.std(dim=1, keepdim=True) + 1e-6
    adv = ((rewards - mean_r) / std_r).unsqueeze(-1)  # [B, G, 1]

    # PPO-style clipped surrogate ratio
    ratio = torch.exp(log_probs - old_log_probs)
    unclipped = ratio * adv
    clipped = torch.clamp(ratio, 1.0 - clip_eps, 1.0 + clip_eps) * adv
    policy_loss = -torch.minimum(unclipped, clipped)

    # Unbiased Schulman k3 KL estimator: exp(ref - pi) - (ref - pi) - 1 >= 0
    log_ratio = ref_log_probs - log_probs
    kl = torch.exp(log_ratio) - log_ratio - 1.0

    loss_per_token = policy_loss + beta_kl * kl
    return (loss_per_token * mask).sum() / mask.sum().clamp_min(1.0)
```

> **Staff-level nuance (Dr. GRPO):** Notice standard GRPO divides by `std_r`, which over-weights easy/hard questions with tiny variance. **Dr. GRPO** removes the std division and length-normalization bias to prevent overly verbose wrong answers and improve math/reasoning efficiency!

---

### 10.7 Speculative Decoding Rejection Sampler

```python
@torch.no_grad()
def speculative_accept(
    draft_tokens: torch.Tensor,   # [K] proposed token IDs
    p_draft: torch.Tensor,        # [K, V] draft probabilities
    p_target: torch.Tensor,       # [K+1, V] target probs (parallel forward pass)
) -> list[int]:
    """Lossless acceptance loop guaranteeing exact target distribution."""
    accepted: list[int] = []
    K = draft_tokens.shape[0]

    for i in range(K):
        tok = int(draft_tokens[i].item())
        ratio = p_target[i, tok] / p_draft[i, tok].clamp_min(1e-12)
        if torch.rand(1, device=p_target.device).item() < min(1.0, ratio.item()):
            accepted.append(tok)
        else:
            # Resample from normalized residual distribution max(0, p_target - p_draft)
            residual = (p_target[i] - p_draft[i]).clamp_min(0.0)
            residual = residual / residual.sum().clamp_min(1e-12)
            accepted.append(int(torch.multinomial(residual, 1).item()))
            return accepted

    # All K accepted -> bonus token directly from target's K+1 position!
    accepted.append(int(torch.multinomial(p_target[K], 1).item()))
    return accepted
```

---

### 10.8 Numerically Safe Mixed-Precision Training Step (AMP + Grad Accum)

```python
def train_step(
    model: nn.Module,
    optimizer: torch.optim.Optimizer,
    micro_batches: list[tuple[torch.Tensor, torch.Tensor]],
    max_norm: float = 1.0,
) -> float:
    optimizer.zero_grad(set_to_none=True)  # faster & frees memory vs zeroing
    accum_steps = len(micro_batches)
    total_loss = 0.0

    for x, y in micro_batches:
        with torch.autocast(device_type="cuda", dtype=torch.bfloat16):
            logits = model(x)
            loss = F.cross_entropy(
                logits.view(-1, logits.size(-1)),
                y.view(-1),
                ignore_index=-100,
            ) / accum_steps  # CRITICAL: divide by K before backward!
        loss.backward()
        total_loss += loss.item()  # ALWAYS .item() to avoid graph leak!

    grad_norm = torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm)
    optimizer.step()
    return total_loss
```

---

## 11. Deep Mathematical Derivations (Whiteboard Favorites)

### 11.1 Softmax + Cross-Entropy Jacobian & Gradient

Let $p_i = \frac{e^{z_i}}{\sum_k e^{z_k}}$ and $\mathcal{L} = -\sum_k y_k \log p_k$ (with $\sum_k y_k = 1$).

First, the **Softmax Jacobian**:
- **Diagonal ($i = j$):**
  $$\frac{\partial p_i}{\partial z_i} = \frac{e^{z_i}\Sigma - e^{z_i} e^{z_i}}{\Sigma^2} = p_i(1 - p_i)$$
- **Off-diagonal ($i \neq j$):**
  $$\frac{\partial p_i}{\partial z_j} = \frac{0 - e^{z_i} e^{z_j}}{\Sigma^2} = -p_i p_j$$
- Combined: $\frac{\partial p_i}{\partial z_j} = p_i(\delta_{ij} - p_j)$.

Now apply the chain rule for Cross-Entropy:
$$\frac{\partial \mathcal{L}}{\partial z_j} = -\sum_i \frac{y_i}{p_i} \cdot p_i(\delta_{ij} - p_j) = -\sum_i y_i (\delta_{ij} - p_j) = -y_j + p_j \sum_i y_i = \mathbf{p_j - y_j}$$

Because $\sum_i y_i = 1$, the entire Jacobian collapses cleanly to $\mathbf{p - y}$!

---

### 11.2 Why BatchNorm Smooths Optimization (Santurkar et al.)

Classical intuition said BatchNorm reduces "internal covariate shift." Later work showed its real power is **making the loss landscape dramatically smoother (Lipschitz continuous)**:
- Bounds the magnitude of gradients AND makes the Hessian eigenvalues tighter across directions.
- That directly allows **much higher learning rates** without divergence and reduces sensitivity to initialization.

---

### 11.3 ZeRO Communication Volume vs Standard DDP

For a model with $\Psi$ parameters across $N_d$ data-parallel GPUs:

| Strategy | Communication Volume / Step | Total Memory / GPU (Static, Mixed Precision) |
|---|---|---|
| **DDP** | $2\Psi$ (Ring All-Reduce = Reduce-Scatter $\Psi$ + All-Gather $\Psi$) | $16\Psi$ |
| **ZeRO-1** (Optimizer) | $2\Psi$ (same as DDP!) | $4\Psi + \frac{12\Psi}{N_d}$ |
| **ZeRO-2** (Opt + Grad) | $2\Psi$ (same as DDP!) | $2\Psi + \frac{14\Psi}{N_d}$ |
| **ZeRO-3 / FSDP** (+ Params) | **$3\Psi$** (All-Gather $\Psi$ in fwd + All-Gather $\Psi$ in bwd + Reduce-Scatter $\Psi$ grads) | **$\frac{16\Psi}{N_d}$** |

> **Golden interview insight:** ZeRO-1 and ZeRO-2 achieve massive VRAM savings with **zero extra communication** compared to DDP! ZeRO-3 adds only **+50% communication** ($3\Psi$ vs $2\Psi$), which is easily overlapped with compute using prefetching in FSDP!

---

### 11.4 Megatron-LM Tensor Parallelism (Column → Row Trick)

A 2-layer MLP computes $Y = \text{GeLU}(X A) B$. Split $A$ **column-wise** across 2 GPUs ($A = [A_1 \mid A_2]$) and $B$ **row-wise** ($B = \begin{bmatrix} B_1 \\ B_2 \end{bmatrix}$):

1. Both GPUs receive the identical input $X$ (no sync!).
2. GPU 1 computes $Z_1 = \text{GeLU}(X A_1)$ **locally** (because GeLU is element-wise!). GPU 2 computes $Z_2 = \text{GeLU}(X A_2)$.
3. GPU 1 computes $Z_1 B_1$; GPU 2 computes $Z_2 B_2$.
4. **One single All-Reduce** sums $Y = Z_1 B_1 + Z_2 B_2$!

Why *not* Row → Column? Row-parallel first would require an All-Reduce *before* the non-linear GeLU (2× communication!). Doing **Column → Row** keeps the non-linearity completely local and needs **only 1 All-Reduce per MLP** and **1 All-Reduce per Attention block** (2 per Transformer layer).

---

### 11.5 Why Gradient Checkpointing Cuts Memory to $O(\sqrt{L})$

For an $L$-layer network where each layer stores activation size $M$:
- Without checkpointing: $O(L \cdot M)$ activation memory.
- Checkpoint every $k$ layers: store $L/k$ checkpoint activations **plus** peak $k$ activations within one recomputed segment:
  $$\text{Memory} = \left(\frac{L}{k} + k\right) M$$
- Differentiate w.r.t. $k$ to minimize: $-\frac{L}{k^2} + 1 = 0 \implies k = \sqrt{L}$ → **$\mathbf{2\sqrt{L} \cdot M}$** memory for only **1 extra forward pass** (+33% training time)!

---

## 12. Hardware Roofline, Model Sizing & Reference Cheat Sheets

### 12.1 GPU Hardware Specs for Interview Back-of-the-Envelope Math

| GPU | VRAM (HBM) | HBM Bandwidth | Peak BF16 Tensor TFLOPs | Peak FP8 TFLOPs | Ridge Point (BF16 FLOPs/byte) |
|---|---|---|---|---|---|
| **A100 80GB SXM4** | 80 GB | 2.0 TB/s | 312 | — | 156 FLOPs/B |
| **H100 80GB SXM5** | 80 GB | 3.35 TB/s | 989 | 1,979 | 295 FLOPs/B |
| **H200 141GB SXM** | 141 GB | 4.8 TB/s | 989 | 1,979 | 206 FLOPs/B |
| **B200 192GB** | 192 GB | 8.0 TB/s | ~2,250 | ~4,500 | 281 FLOPs/B |

**Arithmetic Intensity (AI) & Roofline Rule:**
$$\text{AI} = \frac{\text{FLOPs}}{\text{Bytes Transferred from HBM}}$$
- If $\text{AI} < \text{Ridge Point}$ → **Memory-Bandwidth Bound** (e.g., LLM Decode at small batch: $\text{AI} \approx 2 \cdot B$, so on H100 you stay memory-bound until $B \gtrsim 148$!)
- If $\text{AI} > \text{Ridge Point}$ → **Compute Bound** (e.g., LLM Prefill, large-batch training)

---

### 12.2 Model Memory Sizing Table (Quick Reference)

| Model Size | Inference BF16 | Inference FP8 | Inference INT4 (AWQ/GPTQ) | Training Mixed-Prec AdamW ($16\Psi$) | Min GPUs (80GB) for Training (FSDP) |
|---|---|---|---|---|---|
| **1B** | 2 GB | 1 GB | ~0.7 GB | 16 GB | 1× |
| **7B / 8B** | 14–16 GB | 7–8 GB | ~4.5–5 GB | 112–128 GB | 2× (or 1× QLoRA) |
| **14B** | 28 GB | 14 GB | ~8–9 GB | 224 GB | 4× |
| **32B** | 64 GB | 32 GB | ~18–20 GB | 512 GB | 8× |
| **70B** | 140 GB | 70 GB | ~38–42 GB | 1.12 TB | 16×–32× |
| **405B** | 810 GB | 405 GB | ~220 GB | 6.48 TB | 128×+ |

---

### 12.3 Practical Training Hyperparameter Defaults (LLM Pretraining / SFT / LoRA)

| Regime | Typical LR | Optimizer | Batch Size (tokens) | Warmup | Weight Decay | Grad Clip |
|---|---|---|---|---|---|---|
| **Pretraining (7B–70B)** | `1.5e-4` – `3e-4` | AdamW ($\beta_1=0.9, \beta_2=0.95$) | 2M – 4M tokens | 1–2% (Cosine/WSD) | `0.1` | `1.0` |
| **Full SFT** | `1e-5` – `2e-5` | AdamW ($\beta_2=0.95$–$0.99$) | 64K – 256K tokens | 3–5% | `0.01` – `0.1` | `1.0` |
| **LoRA / DoRA SFT** | `1e-4` – `3e-4` ($10\times$ higher than full!) | AdamW / Paged AdamW 8-bit | 32K – 128K tokens | 3–5% | `0.0` – `0.01` | `1.0` |
| **DPO** | `5e-7` – `5e-6` (tiny!) | AdamW ($\beta_{\text{DPO}}=0.1$) | 32–128 pairs | 5–10% | `0.0` | `1.0` |
| **GRPO (RLVR)** | `5e-7` – `1e-6` | AdamW ($G=8$–$64$, $\beta_{\text{KL}}=0.01$–$0.04$) | 32–128 prompts | 5% | `0.0` | `1.0` |

> **Why is DPO / GRPO LR 10–50× smaller than SFT?** RL/preference losses operate near the boundary of the reference policy distribution; even a slightly large step pushes log-ratios to extremes, causing reward hacking, entropy collapse, or sudden gibberish!

---

### 12.4 Modern LLM & Generative AI Evaluation Benchmarks (2025–2026)

| Category | Benchmark | What It Measures | Common Pitfall / Contamination Risk |
|---|---|---|---|
| **General Knowledge** | MMLU / MMLU-Pro | Multiple-choice academic knowledge (Pro: 10 options, harder reasoning) | Saturated/contaminated for MMLU; prefer **MMLU-Pro** |
| **PhD Science** | GPQA Diamond | Graduate-level physics/chem/bio (Google-proof) | High variance on 198 questions — report avg@k |
| **Math Reasoning** | AIME 2024/2025, FrontierMath | Olympiad-level competition math | Sensitive to pass@1 vs majority@64 |
| **Coding & Agents** | SWE-bench Verified, LiveCodeBench | Real GitHub issue PR fixes & contamination-free competitive coding | Depends heavily on agent scaffold/tools |
| **Instruction Following** | IFEval, MT-Bench, Arena-Hard | Programmatic constraint adherence & LLM-as-judge quality | Judge models show **verbosity & position bias** |
| **Human Preference** | LMSYS Chatbot Arena (Elo) | Blind pairwise human voting | Measures style/vibe as well as correctness |
| **Safety & Tool Use** | BFCL (Berkeley Function Calling), HarmBench | Structured JSON tool calls & adversarial robustness | Format drift after domain fine-tuning |

---

### 12.5 Quick Debugging Diagnostic Decision Tree

| Symptom Observed | Most Likely Root Cause | First 3 Actions to Take |
|---|---|---|
| Loss stays completely flat at $\ln(V)$ | LR too small, zero/frozen grads, wrong `ignore_index`, dead ReLUs | Print `grad_norm` per layer; overfit 1 tiny batch; verify labels aren't all `-100` |
| Train loss drops to 0, val loss explodes | Classic overfitting / data leakage | Add weight decay/dropout, more diverse data, early stopping, inspect train/val overlap |
| Loss spikes sharply → `NaN` | LR too high, bad data doc, FP16 overflow, logit explosion | Switch to BF16, clip grads (`1.0`), replay failing micro-batch in FP32, add QK-Norm |
| Training works on 1 GPU, diverges on 8 GPUs | Bug in grad accum scaling, DDP sampler missing `set_epoch()`, or sync BN | Compare single-GPU vs 8-GPU loss at step 1 with identical global batch seed |
| Inference accuracy way worse than train | Forgot `model.eval()`, wrong chat template / BOS token, bad quant calibration | Diff exact tokenized prompt IDs + logits between train & inference pipelines |
| Inference TPS slow despite low GPU compute util | Memory-bandwidth bound (small batch) or KV cache preemption | Check HBM bandwidth utilization, enable FP8/INT4, PagedAttention, speculative decode |

---

### 12.6 Final 10-Point Pre-Interview Architecture Checklist

Before any DL / AI / LLM system design interview, mentally verify you can state crisp numbers and trade-offs for all 10 items:

1. **Precision choice:** Why BF16 for training, FP8/INT4 for serving, FP32 for master weights & RMSNorm reductions.
2. **Attention stack:** GQA (or MLA), RoPE (+ YaRN for long context), QK-Norm, FlashAttention-2/3.
3. **FFN choice:** SwiGLU ($\frac{8}{3}d$) for dense models; Top-$k$ MoE with aux-loss-free balancing for sparse frontier scale.
4. **Parameter & KV math:** Write $16\Psi$ (training) and $2 L H_{kv} d_h S B b$ (KV cache) from memory with zero hesitation.
5. **Compute scaling:** $C \approx 6ND$, Chinchilla ($D \approx 20N$), and why Llama-3 overtrains $94\times$ past Chinchilla.
6. **Post-training recipe:** High-signal SFT (completion-only loss + packing) → LoRA/DoRA vs Full FT → DPO or **GRPO + RLVR**.
7. **Evaluation gates:** Pair domain evals with general regression suites (MMLU-Pro, GSM8K/AIME, BFCL JSON tool calls).
8. **Distributed topology:** TP intra-node (NVLink), PP inter-node (1F1B, bubble $\frac{p-1}{m+p-1}$), ZeRO/FSDP for sharding, CP for >64K context.
9. **Serving stack:** vLLM/SGLang (PagedAttention + continuous batching + prefix caching) + Disaggregated Prefill–Decode + Speculative Decoding.
10. **Debug instincts:** Always start with **data quality, token templates, exact reproducibility, and single-batch overfit checks** before changing architectures!

---
*End of Deep Learning, LLMs & Generative AI Interview Bible (2025–2026) — Verified Complete Edition.*


---

## 13. Multimodal, Classical CV, Speech & State-Space Models (2025–2026)

### 13.1 Contrastive Vision-Language Pretraining: CLIP & SigLIP

**CLIP (Contrastive Language-Image Pretraining)** trains an image encoder $f_I$ and text encoder $f_T$ jointly on 400M+ image–caption pairs using the symmetric **InfoNCE loss**. Given a batch of $B$ aligned pairs with L2-normalized embeddings $\mathbf{u}_i = f_I(I_i)$, $\mathbf{v}_j = f_T(T_j)$ and learnable logit temperature $\tau$:

$$S_{ij} = \frac{\mathbf{u}_i^\top \mathbf{v}_j}{\tau}, \qquad \mathcal{L}_{\text{CLIP}} = \frac{1}{2}\left[\text{CE}(S, \mathbf{I}_B) + \text{CE}(S^\top, \mathbf{I}_B)\right]$$

- **Why huge batch sizes matter (32K–64K):** Every off-diagonal entry in the batch serves as an *in-batch negative*. Larger batches provide harder negatives and sharper visual–semantic alignment.
- **SigLIP (Sigmoid Loss for Language-Image Pretraining):** Replaces the global batch softmax with **pairwise binary sigmoid cross-entropy** across every $(i, j)$ pair!
  $$\mathcal{L}_{\text{SigLIP}} = -\frac{1}{B^2}\sum_{i=1}^B \sum_{j=1}^B \log \sigma\left(y_{ij} \cdot (t \mathbf{u}_i^\top \mathbf{v}_j + b)\right), \quad y_{ij} \in \{+1, -1\}$$
  - *Advantage:* No global all-gather of similarity matrices across GPUs needed for softmax normalization → scales better at both small and huge batch sizes (used in **PaliGemma, Gemma-3, modern VLMs**).

---

### 13.2 Vision-Language Models (VLMs / MLLMs)

Two dominant architectural patterns connect vision encoders to LLMs:

| Architecture | How Vision Enters the LLM | Examples | Pros / Cons |
|---|---|---|---|
| **Connector / Projector (Early Fusion)** | ViT/SigLIP extracts patch tokens → lightweight **MLP projector / PixelShuffle / Perceiver resampler** maps them into the LLM's token embedding space, concatenated with text tokens | LLaVA, Qwen2.5-VL, InternVL, PaliGemma | Simple, reuses pretrained LLM directly, strong OCR/spatial grounding. **Cost:** high-res images emit 1,000–4,000+ visual tokens! |
| **Gated Cross-Attention (Late Fusion)** | Visual embeddings stay outside the text stream; inserted via frozen-LLM + trainable cross-attention layers interleaved every $k$ blocks | Flamingo, Llama-3.2-Vision | Keeps text token length constant (fast for long text + many images). Slightly harder to pretrain from scratch. |

**Dynamic Resolution / AnyRes Tiling:** Rather than squishing a 2000×1000 screenshot into 224×224 (destroying OCR text!), modern VLMs (Qwen2.5-VL, LLaVA-NeXT, InternVL) split high-res images into a grid of native-res crops plus a downsampled thumbnail, feeding all tiles with 2D spatial position encodings (**M-RoPE**).

---

### 13.3 Object Detection & Segmentation Essentials

| Family | Paradigm | Key Mechanism | Loss Function |
|---|---|---|---|
| **Faster R-CNN** | Two-stage | Region Proposal Network (RPN) → RoIAlign → classify + box refine | CE + Smooth L1 / GIoU |
| **YOLOv8–v11** | One-stage (Anchor-free) | Single forward pass predicts class probs + box offsets per grid cell; requires **NMS** (except YOLOv10/RT-DETR end-to-end) | BCE/Focal + CIoU + DFL |
| **DETR / RT-DETR** | Transformer Set Prediction | $N$ learnable **object queries** attend to image features; **Hungarian bipartite matching** assigns 1-to-1 ground truth (no NMS needed!) | CE + L1 + GIoU |
| **U-Net** | Encoder–Decoder Dense | Symmetric downsampling + upsampling with **channel-concat skip connections** preserving crisp pixel boundaries | CE + Dice Loss |
| **SAM / SAM-2** | Promptable Segmentation | Heavy ViT/Hiera image encoder (run once) + lightweight prompt encoder (point/box/mask) + fast mask decoder (memory bank for video in SAM-2) | Focal + Dice + IoU pred |

**Key Metrics & Traps:**
- **IoU (Intersection over Union):** $\frac{|A \cap B|}{|A \cup B|}$.
- **mAP@0.5** vs **mAP@[0.5:0.95]** (COCO): Averages AP across IoU thresholds `0.50, 0.55, ..., 0.95` — heavily rewards tight box localization!
- **Focal Loss** (for severe class imbalance, e.g., background vs tiny objects):
  $$\text{FL}(p_t) = -\alpha_t (1 - p_t)^\gamma \log(p_t), \quad \gamma \approx 2$$
  Down-weights easy negatives ($p_t \approx 0.99 \implies (1-p_t)^2 = 10^{-4}$), focusing gradients on hard positives/negatives.

---

### 13.4 State-Space Models (SSMs) & Mamba Hybrids

Transformers pay $O(S^2)$ training compute and $O(S)$ KV cache memory at inference. **Structured State-Space Models (S4, Mamba, Mamba-2)** reformulate sequence modeling as a linear recurrence with **constant $O(1)$ inference state memory** and **$O(S)$ linear training time**:

$$\mathbf{h}_t = \bar{\mathbf{A}}_t \mathbf{h}_{t-1} + \bar{\mathbf{B}}_t x_t, \qquad y_t = \mathbf{C}_t \mathbf{h}_t$$

- **Mamba's breakthrough (Selective SSM):** Earlier SSMs (S4) had fixed, input-independent $\mathbf{A}, \mathbf{B}, \mathbf{C}$ (could not selectively copy or forget tokens like attention!). Mamba makes **$\Delta_t, \mathbf{B}_t, \mathbf{C}_t$ functions of the input $x_t$**, enabling content-based gating while using a **hardware-aware parallel prefix scan** inside GPU SRAM (inspired by FlashAttention!).
- **Why pure SSMs don't replace Transformers everywhere:** Fixed-size recurrent state compresses history lossily, struggling on exact **in-context recall / needle-in-a-haystack copying** across long distances.
- **2025–2026 winning compromise — Hybrid Architectures (Jamba, Zamba, Nemotron-H):** Interleave ~70–85% Mamba/linear-attention layers with ~15–30% full GQA Transformer attention layers → **dramatically smaller KV cache** with full exact-recall fidelity!

---

### 13.5 Audio & Speech Deep Learning Basics

- **Feature representation:** Raw 16 kHz waveform → Short-Time Fourier Transform (STFT) → **Log-Mel Spectrogram** (compresses frequency to human-perceptual Mel scale and amplitude via log).
- **Whisper (Encoder–Decoder ASR):** Takes 30-second 80/128-bin log-Mel spectrogram chunks → 2 Conv1d layers → bidirectional Transformer encoder → autoregressive Transformer decoder with special task tokens (`<|transcribe|>`, `<|translate|>`, timestamps).
- **CTC (Connectionist Temporal Classification) vs Attention Seq2Seq:**
  - **CTC** outputs per-frame probabilities including a special **blank** token $\epsilon$, marginalizing over all valid alignments via dynamic programming. Fast, streaming-friendly, monotonic, **but** assumes conditional independence between frames.
  - **Attention Seq2Seq (Whisper)** models full language context (higher accuracy, handles punctuation/formatting), **but** can hallucinate loops on silence without VAD (Voice Activity Detection).

---

## 14. Two End-to-End Staff System Design Blueprints

### Blueprint A: Production 7B Enterprise Coding & PR-Review Assistant

1. **Base Model & Architecture:** Pick strong code-pretrained base (e.g., Qwen2.5-Coder-7B / Llama-3-8B class: GQA, RoPE with 64K–128K context, SwiGLU, FIM — Fill-In-the-Middle tokens `<|fim_prefix|>`, `<|fim_suffix|>`, `<|fim_middle|>`).
2. **Data Pipeline:** Deduplicate repo files (MinHash + LSH), filter auto-generated/minified/secret-leaking code, preserve **repo-level cross-file context** (pack imports + callers + target file).
3. **Post-Training Recipe:**
   - *Stage 1 (Continual Pretraining / Domain SFT):* Pack high-signal internal code + merged PR diffs + unit test fixes with completion-only loss masking.
   - *Stage 2 (RLVR with GRPO):* Execute generated patches inside sandboxed Docker runners; reward = binary unit test pass + linter pass + minimal diff penalty.
4. **Evaluation Gates:** Repo-internal held-out PR benchmark + **LiveCodeBench / SWE-bench Verified** + general JSON/tool-calling regression gate (BFCL).
5. **Serving & Latency Budget:**
   - Autocomplete (FIM, `< 150 ms` p95): INT4/FP8 quantized model on vLLM/SGLang with **prefix caching** on open file prefix + **speculative decoding** (code has very high draft acceptance $\alpha \approx 0.75$–$0.85$!).
   - Chat / PR review (long context): Separate GPU pool (**disaggregated prefill–decode**), FP8 KV cache, tenant-isolated LoRA adapters served dynamically via S-LoRA / Punica.

### Blueprint B: Self-Supervised Vision Backbone + Defect Detection on Factory Edge

1. **Label-Scarce Reality:** 10M unlabeled PCB/wafer images, only 5K labeled defect boxes.
2. **Pretraining:** Self-supervised **DINOv2** (student–teacher self-distillation with Sinkhorn centering + KoLeo regularizer + iBOT masked patch modeling) on unlabeled factory images → learns defect-sensitive local geometry without labels.
3. **Fine-Tuning & Model Compression:**
   - Attach **RT-DETR** or **YOLOv11** head for real-time localization.
   - Use **Focal Loss** + copy-paste minority defect augmentation for severe class imbalance.
   - **Distill** large ViT-L teacher → compact ConvNeXt-Tiny / MobileNetV4 student for edge deployment.
4. **Edge Inference:** Export ONNX → **TensorRT INT8 PTQ** with representative factory calibration set (< 8 ms/frame on Jetson Orin).
5. **Production Monitoring:** Track **confidence distribution drift** + shadow-log low-confidence crops for **active learning** weekly retraining loops (human-in-the-loop flywheel).

---

## 15. Quick Formula Reference Card (Print This Page)

| Concept | Exact Formula | Quick Meaning |
|---|---|---|
| **Conv2d output size** | $\left\lfloor \frac{H + 2p - d(k-1) - 1}{s} \right\rfloor + 1$ | Spatial size after convolution |
| **Receptive field** | $r_l = r_{l-1} + (k_l - 1) j_{l-1}$ | Cumulative jump $j_{l-1} = \prod s_i$ |
| **Xavier / He init** | $\frac{2}{n_{\text{in}}+n_{\text{out}}}$ / $\frac{2}{n_{\text{in}}}$ | Preserve forward/backward variance |
| **Softmax + CE grad** | $\frac{\partial \mathcal{L}}{\partial z_i} = p_i - y_i$ | Clean combined derivative |
| **Scaled dot-product** | $\text{softmax}\left(\frac{QK^\top}{\sqrt{d_k}} + M\right)V$ | Prevents logit variance $= d_k$ saturation |
| **RoPE dot product** | $(R_m q)^\top (R_n k) = q^\top R_{n-m} k$ | Pure relative position offset |
| **SwiGLU parity dim** | $h = \frac{8}{3} d_{\text{model}}$ | 3 matrices = same params as $4d$ MLP |
| **KV Cache bytes** | $2 \cdot L \cdot H_{kv} \cdot d_h \cdot S \cdot B \cdot b$ | $b=2$ for BF16, $b=1$ for FP8 |
| **Training FLOPs** | $C \approx 6ND$ | 2ND fwd + 4ND bwd |
| **AdamW static VRAM** | $16\Psi$ bytes | 2W + 2G + 4W₃₂ + 4$m$ + 4$v$ |
| **Chinchilla optimal** | $D \approx 20N$ | Training-compute optimal ratio |
| **MFU** | $\frac{6N \cdot \text{TPS}}{N_{\text{GPU}} \cdot \text{Peak TFLOPs}}$ | Cluster efficiency (45–60% strong) |
| **PP Bubble Ratio** | $\frac{p - 1}{m + p - 1}$ | Keep micro-batches $m \ge 4p$ |
| **DPO Loss** | $-\log\sigma\left(\beta \log\frac{\pi_\theta(y_w)}{\pi_{\text{ref}}(y_w)} - \beta \log\frac{\pi_\theta(y_l)}{\pi_{\text{ref}}(y_l)}\right)$ | Closed-form preference alignment |
| **GRPO Advantage** | $\hat{A}_i = \frac{r_i - \text{mean}(\mathbf{r})}{\text{std}(\mathbf{r})}$ | Critic-free online RL advantage |
| **Flow Matching Loss** | $\|v_\theta((1-t)x_0 + t x_1, t) - (x_1 - x_0)\|_2^2$ | Straight-line velocity regression |
| **Focal Loss** | $-\alpha_t (1 - p_t)^\gamma \log(p_t)$ | Focus gradients on hard examples |
| **LoRA / rsLoRA** | $W_0 + \frac{\alpha}{r}BA$ / $W_0 + \frac{\alpha}{\sqrt{r}}BA$ | Low-rank adapter ($B=0$ at init) |

---
*End of Deep Learning, LLMs & Generative AI Interview Bible (2025–2026) — Final Complete Edition.*


---

## 16. Essential Reading List (Foundational → 2026 Frontier)

| Era / Topic | Paper / System | One-Line Interview Takeaway |
|---|---|---|
| **CNN / ResNet** | *Deep Residual Learning for Image Recognition* (He et al., 2015) | Additive skip connections solve deep optimization degradation via gradient highway. |
| **Transformer** | *Attention Is All You Need* (Vaswani et al., 2017) | Replaced recurrence with parallel scaled dot-product multi-head self-attention. |
| **Normalization** | *Root Mean Square Layer Normalization* (Zhang & Sennrich, 2019) | Drops mean subtraction & bias; faster, matches LayerNorm. |
| **Positional Encoding** | *RoFormer: Enhanced Transformer with Rotary Position Embedding* (Su et al., 2021) | Relative position via norm-preserving 2D rotations inside $QK^\top$. |
| **GQA** | *GQA: Training Generalized Multi-Query Transformer Models* (Ainslie et al., 2023) | Shares KV heads across Q groups for huge KV cache savings at ~MHA quality. |
| **IO-Aware Attention** | *FlashAttention* / *FA-2* / *FA-3* (Dao et al., 2022–2024) | Exact attention using SRAM tiling + online softmax; $O(N)$ memory, 2–4× speedup. |
| **Scaling Laws** | *Training Compute-Optimal LLMs (Chinchilla)* (Hoffmann et al., 2022) | Optimal training ratio $D \approx 20N$; Llama-3 overtrains past it for inference efficiency. |
| **PEFT** | *LoRA* (2021), *QLoRA* (2023), *DoRA* (2024) | Low-rank frozen-base adapters; NF4 4-bit base; magnitude–direction decomposition. |
| **Alignment** | *InstructGPT* (2022), *DPO* (2023), *DeepSeekMath / DeepSeek-R1* (2024–2025) | PPO (4 models) → DPO (2 models, closed-form) → **GRPO + RLVR** (critic-free reasoning RL). |
| **MoE & MLA** | *Mixtral* (2024), *DeepSeek-V2 / V3* (2024–2025) | Sparse active params; low-rank KV compression (MLA); aux-loss-free expert balancing. |
| **Distributed** | *ZeRO* (Rajbhandari et al., 2020), *Megatron-LM* (Shoeybi et al., 2019) | Sharding optimizer/grads/params; intra-node Col→Row tensor parallelism. |
| **Serving** | *vLLM PagedAttention* (Kwon et al., 2023), *Speculative Decoding* (Leviathan et al., 2023) | OS-style KV paging (<4% waste) + continuous batching; lossless parallel draft verification. |
| **Quantization** | *GPTQ* (2022), *AWQ* (2023), *SmoothQuant* (2023) | Hessian compensation vs salient-channel scaling vs activation-to-weight migration. |
| **Vision** | *ViT* (2020), *CLIP* (2021), *SigLIP* (2023), *DINOv2* (2023), *SAM-2* (2024) | Patch tokens; contrastive InfoNCE vs pairwise sigmoid; SSL vision features; promptable segmentation. |
| **Generative** | *DDPM* (2020), *Latent Diffusion* (2022), *Flow Matching / Rectified Flow* (2022–2024) | Noise prediction → VAE latent space → straight-line velocity ODEs (4–20 steps). |
| **SSMs** | *Mamba* / *Mamba-2* (Gu & Dao, 2023–2024), *Jamba* (2024) | Input-selective linear recurrence ($O(1)$ state) fused into Transformer hybrids. |

---

## Final Note

When preparing from this guide:
1. **Practice derivations aloud** (especially backprop, $\sqrt{d_k}$, KV cache bytes, $16\Psi$, and LoRA $B=0$ init) — interviewers watch *how clearly you structure trade-offs*.
2. **Always pair every algorithm with its production failure mode** (e.g., Softmax → overflow; Pre-LN → norm growth; KV cache → preemption thrashing; GRPO → reward hacking).
3. **Know your numbers cold:** H100 (80 GB, 3.35 TB/s, 989 TFLOPs BF16), Llama-3-70B KV (~320 KB/token in BF16 with GQA-8), `max_norm = 1.0`, AdamW $\beta_2 = 0.95$.

*End of file — `22_Deep_Learning_Interview_Notes.md`.*
