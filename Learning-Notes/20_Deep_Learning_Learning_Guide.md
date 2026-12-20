# Deep Learning with PyTorch: Zero to Mastery Learning Course Book

> **Style**: Tutorial / Textbook · Plain English · Everyday Analogies · Complete Runnable PyTorch Code  
> **Progression**: Absolute Beginner → Core Foundations → Intermediate Builder → Advanced Mastery  
> **Target Audience**: Developers, engineers, and aspiring ML practitioners who know basic Python and want to *genuinely understand and build* modern deep learning systems — from a single neuron all the way to Transformers, LoRA fine-tuning, and production serving.

---

## Course Overview

Deep learning can look intimidating from the outside: Greek letters, matrix calculus, massive GPUs, and rapidly changing buzzwords. This course book strips away the mystery. Every concept is introduced in three steps:

1. **Intuition first** — an everyday analogy so the idea clicks immediately.
2. **Mechanics second** — how tensors, gradients, and layers actually behave under the hood.
3. **Runnable PyTorch code third** — clean, modern code you can copy, run, break, and modify right away.

By the end of this book, you will not just be copying snippets from the internet — you will be able to design, train, debug, scale, fine-tune, and serve deep learning models with confidence.

### Prerequisites

- **Python**: Comfort with functions, classes (`class`, `__init__`), loops, list comprehensions, and basic OOP.
- **NumPy mental model**: Understanding what a 1D vector, 2D matrix, and N-dimensional array look like (shape, indexing, broadcasting).
- **High-school math**: Basic algebra, slopes/derivatives as "rate of change," and weighted averages. No formal calculus proofs required.
- **Environment**: Python 3.10+ with `torch`, `torchvision`, and optionally `matplotlib`, `tensorboard`, `transformers`, `peft`, `trl`, `bitsandbytes`, and `vllm` for later modules.

```bash
# Quick setup (pick the wheel matching your hardware at pytorch.org)
pip install torch torchvision matplotlib tensorboard
# Optional for Module 4 (Advanced LLM fine-tuning & serving)
pip install transformers datasets peft accelerate trl bitsandbytes
```

### 8-Week Study Timeline

| Week | Focus | Chapters / Modules | Milestone |
| :--- | :--- | :--- | :--- |
| **Week 1** | Tensors, devices & Autograd | Module 1 (Sections 1.1–1.4) | Train linear regression from raw tensors without `nn.Module` |
| **Week 2** | PyTorch building blocks | Module 2 (Sections 2.1–2.4) | Build custom `Dataset`, `DataLoader`, and `nn.Module` MLP |
| **Week 3** | Training discipline | Module 2 (Sections 2.5–2.8) | Add regularization, schedulers, logging & checkpoints |
| **Week 4** | Vision & Transfer Learning | Module 3 (Section 3.1) + Project 1 & 2 | Train FashionMNIST MLP & ResNet transfer classifier |
| **Week 5** | Sequences & Attention | Module 3 (Sections 3.2–3.3) | Build a Mini-Transformer block from scratch |
| **Week 6** | Performance & Tiny-GPT | Module 3 (Sections 3.4–3.5) + Project 3 | Add `bf16` AMP, profile GPU, train Tiny-GPT |
| **Week 7** | LLMs, LoRA, DPO & Scale | Module 4 (Sections 4.1–4.3) | Fine-tune a small LLM with LoRA/QLoRA, understand DDP/FSDP |
| **Week 8** | Serving, Multimodal & Mastery | Module 4 (4.4–4.6) + Modules 6 & 7 | Solve all 10 exercises & pass the mastery checklist |

### Course Learning Objectives

After completing this book, you will be able to:

- Explain neurons, layers, forward passes, loss, backpropagation, and gradient descent in plain English.
- Write clean, device-agnostic PyTorch (`cpu`, `cuda`, `mps`) using `nn.Module`, `Dataset`, and `DataLoader`.
- Diagnose and fix overfitting, underfitting, exploding/vanishing gradients, and `NaN` losses.
- Build CNNs (with transfer learning), LSTMs/GRUs, and multi-head self-attention Transformer blocks from scratch.
- Speed up training with mixed precision (`bf16`/`fp16` AMP) and pinpoint bottlenecks with the PyTorch profiler.
- Fine-tune LLMs efficiently using LoRA/QLoRA, understand DPO alignment, scale across GPUs with DDP/FSDP, and serve quantized models with vLLM.

---

## Table of Contents

- [Course Overview](#course-overview)
- [Module 1: Absolute Beginner](#module-1-absolute-beginner)
  - [1.1 Neurons and Layers: The Cooking Recipe Analogy](#11-neurons-and-layers-the-cooking-recipe-analogy)
  - [1.2 PyTorch Tensors and Devices (CPU, CUDA, MPS)](#12-pytorch-tensors-and-devices-cpu-cuda-mps)
  - [1.3 Autograd Explained Step by Line](#13-autograd-explained-step-by-line)
  - [1.4 Your First Training Loop from Scratch](#14-your-first-training-loop-from-scratch)
- [Module 2: Core Foundations](#module-2-core-foundations)
  - [2.1 `nn.Module`: Reusable Lego Bricks](#21-nnmodule-reusable-lego-bricks)
  - [2.2 `Dataset` and `DataLoader`: Feeding the Machine](#22-dataset-and-dataloader-feeding-the-machine)
  - [2.3 Activation Functions: Adding Curves to Straight Lines](#23-activation-functions-adding-curves-to-straight-lines)
  - [2.4 Loss Functions: Keeping Score](#24-loss-functions-keeping-score)
  - [2.5 Optimizers: How Weights Actually Move](#25-optimizers-how-weights-actually-move)
  - [2.6 Overfitting, Dropout, BatchNorm, and LayerNorm](#26-overfitting-dropout-batchnorm-and-layernorm)
  - [2.7 Learning Rate Scheduling](#27-learning-rate-scheduling)
  - [2.8 Logging (TensorBoard / W&B) and Saving Checkpoints](#28-logging-tensorboard--wb-and-saving-checkpoints)
- [Module 3: Intermediate Builder](#module-3-intermediate-builder)
  - [3.1 CNNs for Images and Transfer Learning with ResNet](#31-cnns-for-images-and-transfer-learning-with-resnet)
  - [3.2 Sequence Models: RNN, LSTM, and GRU](#32-sequence-models-rnn-lstm-and-gru)
  - [3.3 Attention Intuition & Mini-Transformer Block from Scratch](#33-attention-intuition--mini-transformer-block-from-scratch)
  - [3.4 Mixed Precision Training (`bf16` / AMP)](#34-mixed-precision-training-bf16--amp)
  - [3.5 GPU Profiling and Finding Bottlenecks](#35-gpu-profiling-and-finding-bottlenecks)
- [Module 4: Advanced Mastery](#module-4-advanced-mastery)
  - [4.1 Fine-Tuning LLMs with Hugging Face + LoRA / QLoRA (PEFT)](#41-fine-tuning-llms-with-hugging-face--lora--qlora-peft)
  - [4.2 DPO Overview: Direct Preference Optimization](#42-dpo-overview-direct-preference-optimization)
  - [4.3 Distributed Training: DDP vs. FSDP](#43-distributed-training-ddp-vs-fsdp)
  - [4.4 Quantization and Fast Serving with vLLM](#44-quantization-and-fast-serving-with-vllm)
  - [4.5 Multimodal / ViT and Diffusion Basics](#45-multimodal--vit-and-diffusion-basics)
  - [4.6 Debugging `NaN` Losses and Gradient Issues](#46-debugging-nan-losses-and-gradient-issues)
- [Module 5: 3 Progressive Mini-Projects](#module-5-3-progressive-mini-projects)
  - [Project 1: FashionMNIST MLP Classifier](#project-1-fashionmnist-mlp-classifier)
  - [Project 2: Transfer-Learning Image Classifier with ResNet18](#project-2-transfer-learning-image-classifier-with-resnet18)
  - [Project 3: Tiny-GPT Character Language Model from Scratch](#project-3-tiny-gpt-character-language-model-from-scratch)
- [Module 6: 10 Practice Exercises with Complete Solutions](#module-6-10-practice-exercises-with-complete-solutions)
- [Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist](#module-7-common-beginner-mistakes--self-assessment-mastery-checklist)

---

# Module 1: Absolute Beginner

## 1.1 Neurons and Layers: The Cooking Recipe Analogy

Imagine you are deciding whether to **go for a run outside**. You look at three inputs:
- Temperature ($x_1$)
- Chance of rain ($x_2$)
- Your energy level ($x_3$)

Your brain doesn't treat all three equally. You *care a lot* about rain (strong negative weight), *moderately* about energy (positive weight), and *a little* about temperature. You also have a personal baseline mood (bias): maybe you love running even when it's cold.

That is literally a **single artificial neuron**:

$$\text{score} = (w_1 x_1 + w_2 x_2 + w_3 x_3) + b$$
$$\text{output} = \text{activation}(\text{score})$$

- **Weights ($w$)**: How much each input matters (the dial you turn up or down).
- **Bias ($b$)**: The baseline nudge before looking at any input.
- **Activation**: A simple squashing/filtering rule (e.g., "if score < 0, output 0").

Now imagine a **kitchen brigade** instead of one chef:
- **Layer 1 (Prep cooks)**: Each neuron looks at raw pixels or words and detects simple ingredients — edges, bright spots, simple patterns.
- **Layer 2 (Line cooks)**: Combine simple patterns into textures, shapes, or phrases.
- **Layer 3 (Head chef / Output layer)**: Combines everything into a final decision — "cat," "dog," or "the next word is *tomorrow*."

"Deep" learning simply means **stacking many layers** so each layer builds richer abstractions on top of the previous one. Training is the process of **adjusting the weights** until the kitchen's predictions match reality.

## 1.2 PyTorch Tensors and Devices (CPU, CUDA, MPS)

A **tensor** is just an N-dimensional box of numbers — identical in spirit to a NumPy array, with two superpowers:
1. It can live on a **GPU** (NVIDIA `cuda` or Apple Silicon `mps`) for massive parallel speed.
2. It can **track math history** so PyTorch can automatically compute derivatives (Autograd).

| Rank | Name | Everyday Example | Typical PyTorch Shape |
| :--- | :--- | :--- | :--- |
| 0D | Scalar | A single loss value | `()` |
| 1D | Vector | One user's 10 features | `(10,)` |
| 2D | Matrix | Batch of 32 users, 10 features | `(32, 10)` |
| 3D | Tensor | Batch of 16 sentences, 50 tokens, 768 dims | `(16, 50, 768)` |
| 4D | Tensor | Batch of 32 RGB images, 224×224 | `(32, 3, 224, 224)` |

```python
import torch

# Device-agnostic helper: works on NVIDIA GPUs, Apple Silicon Macs, or CPUs
def get_device() -> torch.device:
    if torch.cuda.is_available():
        return torch.device("cuda")
    if hasattr(torch.backends, "mps") and torch.backends.mps.is_available():
        return torch.device("mps")
    return torch.device("cpu")

device = get_device()
print(f"Using device: {device}")

# Creating tensors
zeros = torch.zeros(2, 3)                  # 2 rows, 3 cols of 0.0
rand  = torch.randn(2, 3)                  # Standard normal random numbers
data  = torch.tensor([[1.0, 2.0], [3.0, 4.0]])

# Inspecting metadata
print(data.shape, data.dtype, data.device) # torch.Size([2, 2]) torch.float32 cpu

# Moving tensors to the accelerator (CRITICAL: operands must share a device!)
a = torch.randn(1000, 1000, device=device)
b = torch.randn(1000, 1000, device=device)
c = a @ b                                  # Matrix multiplication on GPU/CPU

# Reshaping without copying data
flat = rand.view(-1)                       # Flatten to shape (6,)
row  = rand.unsqueeze(0)                   # Add batch dim -> shape (1, 2, 3)
sq   = row.squeeze(0)                      # Remove size-1 dim -> shape (2, 3)
```

> **Tip**: Always keep `dtype=torch.float32` (or `bfloat16`/`float16` for AMP) for model weights and inputs. Integer tensors (`torch.long`) are used for class labels and token IDs.

## 1.3 Autograd Explained Step by Line

Suppose you bake a cake and it tastes way too salty. To fix it, you ask a simple question: *"If I nudged the salt up by a tiny pinch, would the cake get better or worse — and by how much?"* That number is a **gradient** (slope).

PyTorch's **Autograd** engine records every math operation you perform on tensors with `requires_grad=True` into a temporary **computation graph**. When you call `.backward()`, PyTorch walks that graph *backward* using the chain rule and writes each parameter's gradient into `.grad`.

```python
import torch

# 1. Create tensors we want PyTorch to track
x = torch.tensor(2.0)                       # Input (no gradient needed)
w = torch.tensor(3.0, requires_grad=True)   # Weight (learnable!)
b = torch.tensor(1.0, requires_grad=True)   # Bias (learnable!)

# 2. Forward pass: y = w * x + b = 3*2 + 1 = 7
y_pred = w * x + b
y_true = torch.tensor(10.0)

# 3. Measure error with squared loss: L = (y_pred - y_true)^2 = (7 - 10)^2 = 9
loss = (y_pred - y_true) ** 2
print(f"y_pred={y_pred.item():.1f}, loss={loss.item():.1f}")

# 4. Backward pass: compute dL/dw and dL/db automatically!
loss.backward()

# By hand: dL/dy_pred = 2*(y_pred - y_true) = 2*(7 - 10) = -6
#          dL/dw      = dL/dy_pred * x = -6 * 2 = -12
#          dL/db      = dL/dy_pred * 1 = -6
print(f"w.grad = {w.grad.item():.1f}")  # -12.0
print(f"b.grad = {b.grad.item():.1f}")  # -6.0

# 5. Update weights using gradient descent (move OPPOSITE the gradient)
# IMPORTANT: Wrap manual updates in torch.no_grad() so they aren't tracked!
lr = 0.05
with torch.no_grad():
    w -= lr * w.grad
    b -= lr * b.grad

# 6. CRITICAL: PyTorch ACCUMULATES gradients by default. Always clear them!
w.grad.zero_()
b.grad.zero_()

print(f"Updated w={w.item():.2f}, b={b.item():.2f}")  # w=3.60, b=1.30 (closer!)
```

Three golden rules of Autograd:
1. Only call `.backward()` on a **scalar** tensor (like `loss`).
2. Always wrap evaluation and manual weight edits in `with torch.no_grad():` (saves memory and stops graph tracking).
3. Always zero gradients before the next step — otherwise PyTorch *adds* new gradients on top of old ones.

## 1.4 Your First Training Loop from Scratch

Let's teach a raw PyTorch model (no `nn.Module`, no optimizer class) to discover the hidden rule $y = 3x + 2$ from noisy data. Every deep learning training loop — even for a 70-billion-parameter LLM — follows these exact 5 steps:

1. **Forward pass** (make predictions)
2. **Compute loss** (measure error)
3. **Zero gradients** (clear last step's slate)
4. **Backward pass** (compute gradients)
5. **Optimizer step** (nudge weights opposite the gradient)

```python
import torch

torch.manual_seed(42)

# Synthetic data: true relationship is y = 3*x + 2 + small noise
X = torch.randn(200, 1)
y = 3.0 * X + 2.0 + 0.1 * torch.randn(200, 1)

# Randomly initialize learnable parameters
w = torch.randn(1, requires_grad=True)
b = torch.zeros(1, requires_grad=True)
lr = 0.1

for epoch in range(1, 51):
    # 1. Forward pass
    y_pred = X * w + b

    # 2. Loss (Mean Squared Error)
    loss = ((y_pred - y) ** 2).mean()

    # 3. Backward pass (compute gradients)
    loss.backward()

    # 4. Update weights (step opposite the gradient)
    with torch.no_grad():
        w -= lr * w.grad
        b -= lr * b.grad

    # 5. Zero gradients for the next iteration
    w.grad.zero_()
    b.grad.zero_()

    if epoch % 10 == 0 or epoch == 1:
        print(f"Epoch {epoch:2d} | Loss: {loss.item():.4f} | w: {w.item():.3f} | b: {b.item():.3f}")
# Expect w ≈ 3.000, b ≈ 2.000 by Epoch 50!
```

Congratulations — you just trained a model from first principles!

---

# Module 2: Core Foundations

## 2.1 `nn.Module`: Reusable Lego Bricks

Managing raw `w` and `b` tensors gets messy fast when a network has millions of parameters. `nn.Module` is PyTorch's Lego-brick base class: it automatically registers all trainable parameters, moves them to GPU with `.to(device)`, and separates **training** vs. **evaluation** behavior (`.train()` / `.eval()`).

```python
import torch
import torch.nn as nn

class SimpleMLP(nn.Module):
    def __init__(self, in_features: int, hidden_dim: int, num_classes: int):
        super().__init__()  # ALWAYS call super().__init__() first!
        self.net = nn.Sequential(
            nn.Linear(in_features, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, num_classes),
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return self.net(x)

model = SimpleMLP(in_features=20, hidden_dim=64, num_classes=3)
total_params = sum(p.numel() for p in model.parameters() if p.requires_grad)
print(f"Trainable parameters: {total_params:,}")

# Test forward pass with a dummy batch of 8 samples
x = torch.randn(8, 20)
logits = model(x)  # Calls model.forward(x) plus any registered hooks
print("Output shape:", logits.shape)  # torch.Size([8, 3])
```

## 2.2 `Dataset` and `DataLoader`: Feeding the Machine

Think of `Dataset` as a **recipe book** (it knows how many items exist and how to fetch item `i`) and `DataLoader` as a **kitchen runner** (it groups items into mini-batches, shuffles them each epoch, and loads them in parallel background workers).

```python
import torch
from torch.utils.data import Dataset, DataLoader

class TabularDataset(Dataset):
    def __init__(self, features: torch.Tensor, labels: torch.Tensor):
        self.features = features
        self.labels = labels

    def __len__(self) -> int:
        return len(self.features)

    def __getitem__(self, idx: int):
        return self.features[idx], self.labels[idx]

# Dummy dataset of 1,000 samples
X = torch.randn(1000, 20)
y = torch.randint(0, 3, (1000,))

ds = TabularDataset(X, y)
loader = DataLoader(
    ds,
    batch_size=32,
    shuffle=True,       # Shuffle training data; set False for val/test!
    num_workers=0,      # Use 2-8 on Linux servers for faster disk I/O
    pin_memory=torch.cuda.is_available(),  # Speeds up CPU -> CUDA transfers
)

for batch_x, batch_y in loader:
    print(f"Batch X: {batch_x.shape}, Batch y: {batch_y.shape}")
    break
```

## 2.3 Activation Functions: Adding Curves to Straight Lines

Without activation functions, stacking 100 `nn.Linear` layers mathematically collapses into **one single straight line**. Activations bend the space so networks can learn curves, corners, and complex boundaries.

| Activation | Formula / Behavior | Where It's Used |
| :--- | :--- | :--- |
| **ReLU** | $\max(0, x)$ | Classic default for MLPs and CNNs (fast, simple) |
| **GELU** | Smooth probabilistic gating | Modern Transformers (GPT, BERT, ViT) |
| **SiLU (Swish)** | $x \cdot \sigma(x)$ | Modern LLMs (LLaMA, Mistral) and diffusion models |
| **Sigmoid** | Squashes to $(0, 1)$ | Binary classification output probability |
| **Tanh** | Squashes to $(-1, 1)$ | RNN/LSTM gates, centered bounded outputs |
| **Softmax** | Outputs sum to $1.0$ | Multi-class probability conversion (at inference) |

> **Watch out for "Dead ReLUs"**: If a ReLU neuron receives only negative inputs, its gradient is `0` forever. LeakyReLU, GELU, and SiLU keep small smooth gradients alive.

## 2.4 Loss Functions: Keeping Score

Your loss function tells the model **what "wrong" means**. Pick the wrong loss function and the model learns the wrong objective.

| Task | PyTorch Loss | Expected Input Shape | Notes |
| :--- | :--- | :--- | :--- |
| Regression | `nn.MSELoss()` | `(N, ...)` vs `(N, ...)` | Penalizes large errors heavily |
| Robust Regression | `nn.HuberLoss()` | `(N, ...)` vs `(N, ...)` | Less sensitive to outliers than MSE |
| Binary Classification | `nn.BCEWithLogitsLoss()` | Raw logits `(N,)` vs float `{0, 1}` | **Do NOT** apply sigmoid first! |
| Multi-class Classification | `nn.CrossEntropyLoss()` | Raw logits `(N, C)` vs `long` `{0..C-1}` | **Do NOT** apply softmax first! |

`BCEWithLogitsLoss` and `CrossEntropyLoss` fuse the sigmoid/softmax with the logarithm using the log-sum-exp trick, which is much faster and prevents numerical overflow/underflow.

## 2.5 Optimizers: How Weights Actually Move

If gradient descent is walking downhill in thick fog:
- **SGD** takes a step proportional to the slope right under your feet.
- **SGD + Momentum** adds a heavy bowling ball so you roll smoothly through small bumps and accelerate down steady valleys.
- **Adam / AdamW** gives *every single parameter* its own adaptive step size based on the running average of gradients (momentum) and squared gradients (variance). **AdamW** decouples weight decay properly and is the default workhorse for almost all modern deep learning.

```python
import torch.optim as optim

# AdamW: great default for Transformers, fine-tuning, and most new projects
optimizer = optim.AdamW(model.parameters(), lr=3e-4, weight_decay=1e-2)

# SGD + Momentum: often achieves slightly better peak generalization on CNNs
# optimizer = optim.SGD(model.parameters(), lr=0.01, momentum=0.9, weight_decay=5e-4)
```

## 2.6 Overfitting, Dropout, BatchNorm, and LayerNorm

Think of studying for an exam:
- **Underfitting**: You barely studied — bad on practice *and* real exam. (Fix: bigger model, train longer, higher LR.)
- **Overfitting**: You memorized the exact practice answers — 100% on training data, terrible on unseen validation data. (Fix: more data, augmentation, **regularization**.)

Key tools to stabilize and regularize deep networks:
- **Dropout (`nn.Dropout(p=0.2)`)**: Randomly turns off 20% of neurons during each training step so no single neuron becomes a crutch. Automatically disabled in `model.eval()`.
- **Weight Decay**: Gently pulls large weights toward zero to discourage overly jagged memorization.
- **BatchNorm (`nn.BatchNorm2d` / `1d`)**: Normalizes each channel across the **mini-batch**. Shines in CNNs, depends on batch size (must call `model.eval()` at test time).
- **LayerNorm (`nn.LayerNorm`)**: Normalizes across the **feature dimension of each individual sample**. Independent of batch size — the standard in Transformers and LLMs.

```python
block = nn.Sequential(
    nn.Linear(128, 128),
    nn.LayerNorm(128),
    nn.GELU(),
    nn.Dropout(0.1),
)
```

## 2.7 Learning Rate Scheduling

The learning rate (`lr`) is the **single most important hyperparameter**. Too high and loss explodes; too low and training crawls forever. Most modern runs use **warmup + cosine decay**: start tiny for a few steps so Adam's statistics stabilize, then smoothly curve down to near-zero so the model settles neatly into a flat minimum.

```python
import math
import torch.optim as optim

optimizer = optim.AdamW(model.parameters(), lr=1e-3)
total_steps = 1000
warmup_steps = 100

def lr_lambda(step: int) -> float:
    if step < warmup_steps:
        return float(step + 1) / float(max(1, warmup_steps))
    progress = float(step - warmup_steps) / float(max(1, total_steps - warmup_steps))
    return max(0.05, 0.5 * (1.0 + math.cos(math.pi * progress)))

scheduler = optim.lr_scheduler.LambdaLR(optimizer, lr_lambda)

# Inside training loop (after optimizer.step()):
# scheduler.step()
```

## 2.8 Logging (TensorBoard / W&B) and Saving Checkpoints

Never fly blind. Log **train loss, val loss, accuracy, learning rate, and gradient norm** every epoch (or every N steps).

```python
from pathlib import Path
from torch.utils.tensorboard import SummaryWriter
import torch

# TensorBoard: zero-config local dashboard (run: tensorboard --logdir runs)
writer = SummaryWriter(log_dir="runs/demo_experiment")
for step in range(5):
    writer.add_scalar("loss/train", 1.0 / (step + 1), step)
    writer.add_scalar("lr", 3e-4, step)
writer.close()

# Saving a resumable checkpoint (ALWAYS save state_dict, never pickle the whole model!)
def save_checkpoint(path: str, model, optimizer, scheduler, epoch: int, best_val_loss: float):
    Path(path).parent.mkdir(parents=True, exist_ok=True)
    torch.save({
        "epoch": epoch,
        "model_state_dict": model.state_dict(),
        "optimizer_state_dict": optimizer.state_dict(),
        "scheduler_state_dict": scheduler.state_dict() if scheduler else None,
        "best_val_loss": best_val_loss,
    }, path)

def load_checkpoint(path: str, model, optimizer=None, scheduler=None, device="cpu"):
    ckpt = torch.load(path, map_location=device, weights_only=True)
    model.load_state_dict(ckpt["model_state_dict"])
    if optimizer and "optimizer_state_dict" in ckpt:
        optimizer.load_state_dict(ckpt["optimizer_state_dict"])
    if scheduler and ckpt.get("scheduler_state_dict"):
        scheduler.load_state_dict(ckpt["scheduler_state_dict"])
    return ckpt["epoch"], ckpt["best_val_loss"]
```

> **Weights & Biases (W&B)** alternative: `wandb.init(project="my-dl-project")` → `wandb.log({"loss/train": loss, "epoch": epoch})` for shareable cloud dashboards and hyperparameter sweeps.

---
# Module 3: Intermediate Builder

## 3.1 CNNs for Images and Transfer Learning with ResNet

Flattening a `224 × 224 × 3` image into a giant 150,528-number vector throws away *where* pixels sit next to each other. A **Convolutional Neural Network (CNN)** slides tiny `3 × 3` magnifying glasses (kernels/filters) across the image:
- Early filters detect horizontal/vertical edges and colors.
- Middle filters detect corners, eyes, wheels, or fur textures.
- Deeper filters combine them into full objects.

**Transfer Learning** is the single biggest cheat code in computer vision: instead of training a CNN from random noise on 500 images, download a **ResNet** pretrained on 1.2 million ImageNet images, freeze its visual backbone, and replace only the final classification head.

```python
import torch
import torch.nn as nn
import torchvision.models as models

def build_transfer_resnet(num_classes: int, freeze_backbone: bool = True) -> nn.Module:
    # Load pretrained ResNet-18 weights
    model = models.resnet18(weights=models.ResNet18_Weights.DEFAULT)

    if freeze_backbone:
        for param in model.parameters():
            param.requires_grad = False  # Keep learned visual features intact

    # Replace final fully-connected layer (512 -> num_classes)
    in_features = model.fc.in_features
    model.fc = nn.Sequential(
        nn.Dropout(0.2),
        nn.Linear(in_features, num_classes),
    )
    return model

net = build_transfer_resnet(num_classes=5, freeze_backbone=True)
trainable = sum(p.numel() for p in net.parameters() if p.requires_grad)
print(f"Trainable head parameters: {trainable:,}")  # Only ~2,565 params!

dummy_images = torch.randn(4, 3, 224, 224)
out = net(dummy_images)
print("Logits shape:", out.shape)  # torch.Size([4, 5])
```

> **Pro tip**: After training the new head for 2–3 epochs, **unfreeze** the last ResNet block (`model.layer4`) with a 10× smaller learning rate (`1e-4` instead of `1e-3`) for fine-grained adaptation.

## 3.2 Sequence Models: RNN, LSTM, and GRU

Text, audio, and stock prices arrive **one step at a time** — order matters!
- **RNN (Recurrent Neural Network)** reads a sentence word by word, carrying a small notepad (hidden state). Problem: its notepad gets overwritten quickly, so it forgets early words (*vanishing gradients*).
- **LSTM (Long Short-Term Memory)** upgrades the notepad with a **conveyor belt** (cell state) controlled by three gates: *forget*, *input*, and *output*.
- **GRU (Gated Recurrent Unit)** is a streamlined cousin of LSTM with two gates (*reset*, *update*) — fewer parameters, often just as accurate and faster to train.

```python
import torch
import torch.nn as nn

class TextClassifierGRU(nn.Module):
    def __init__(self, vocab_size: int, embed_dim: int, hidden_dim: int, num_classes: int):
        super().__init__()
        self.embedding = nn.Embedding(vocab_size, embed_dim, padding_idx=0)
        self.gru = nn.GRU(
            input_size=embed_dim,
            hidden_size=hidden_dim,
            num_layers=2,
            batch_first=True,
            bidirectional=True,   # Read left-to-right AND right-to-left
            dropout=0.2,
        )
        self.head = nn.Linear(hidden_dim * 2, num_classes)

    def forward(self, token_ids: torch.Tensor) -> torch.Tensor:
        x = self.embedding(token_ids)             # (B, T, embed_dim)
        _, h_n = self.gru(x)                      # h_n: (num_layers*2, B, hidden_dim)
        # Concatenate final forward & backward hidden states
        feat = torch.cat([h_n[-2], h_n[-1]], dim=-1)  # (B, hidden_dim*2)
        return self.head(feat)

clf = TextClassifierGRU(vocab_size=10000, embed_dim=64, hidden_dim=128, num_classes=2)
tokens = torch.randint(1, 10000, (8, 40))  # Batch of 8 sentences, 40 tokens each
print("Sentiment logits:", clf(tokens).shape)  # torch.Size([8, 2])
```

## 3.3 Attention Intuition & Mini-Transformer Block from Scratch

Recurrent models read word-by-word in sequence, which makes long-range memory hard and prevents parallelizing across time. **Transformers** throw away recurrence completely and use **Self-Attention**.

Imagine reading the sentence: *"The trophy didn't fit in the suitcase because **it** was too big."* To understand **"it,"** every word broadcasts three vectors:
- **Query (`Q`)**: *"What am I looking for?"* (Here: a big singular object.)
- **Key (`K`)**: *"What do I contain?"* (Every other word holds up a label.)
- **Value (`V`)**: *"Here is my actual meaning if you pick me."*

We compute dot-product similarity between every `Q` and `K`, scale by $\frac{1}{\sqrt{d_k}}$ so softmax doesn't saturate, turn scores into probabilities, and take a weighted blend of `V`:

$$\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right)V$$

For **causal (decoder) models** like GPT, we apply an upper-triangular mask so token `t` can only peek at tokens `0..t`, never the future.

```python
import math
import torch
import torch.nn as nn
import torch.nn.functional as F

class CausalSelfAttention(nn.Module):
    def __init__(self, embed_dim: int, num_heads: int, dropout: float = 0.1):
        super().__init__()
        assert embed_dim % num_heads == 0, "embed_dim must be divisible by num_heads"
        self.num_heads = num_heads
        self.head_dim = embed_dim // num_heads

        # Single fused linear projection for Q, K, V (faster than 3 separate layers)
        self.qkv = nn.Linear(embed_dim, 3 * embed_dim, bias=False)
        self.proj = nn.Linear(embed_dim, embed_dim, bias=False)
        self.attn_drop = nn.Dropout(dropout)
        self.resid_drop = nn.Dropout(dropout)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        B, T, C = x.shape  # Batch, Sequence length, Embedding dim
        qkv = self.qkv(x)
        q, k, v = qkv.chunk(3, dim=-1)

        # Split channels into multiple heads: (B, num_heads, T, head_dim)
        q = q.view(B, T, self.num_heads, self.head_dim).transpose(1, 2)
        k = k.view(B, T, self.num_heads, self.head_dim).transpose(1, 2)
        v = v.view(B, T, self.num_heads, self.head_dim).transpose(1, 2)

        # Scaled dot-product attention (uses FlashAttention automatically on CUDA!)
        out = F.scaled_dot_product_attention(
            q, k, v,
            attn_mask=None,
            dropout_p=self.attn_drop.p if self.training else 0.0,
            is_causal=True,
        )

        # Recombine heads: (B, T, C)
        out = out.transpose(1, 2).contiguous().view(B, T, C)
        return self.resid_drop(self.proj(out))

class TransformerBlock(nn.Module):
    """Pre-Norm Transformer Block (GPT-2/3/LLaMA style)."""
    def __init__(self, embed_dim: int, num_heads: int, mlp_ratio: int = 4, dropout: float = 0.1):
        super().__init__()
        self.ln1 = nn.LayerNorm(embed_dim)
        self.attn = CausalSelfAttention(embed_dim, num_heads, dropout)
        self.ln2 = nn.LayerNorm(embed_dim)
        self.mlp = nn.Sequential(
            nn.Linear(embed_dim, mlp_ratio * embed_dim),
            nn.GELU(),
            nn.Linear(mlp_ratio * embed_dim, embed_dim),
            nn.Dropout(dropout),
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # Residual connections ("highways") let gradients flow cleanly through deep stacks
        x = x + self.attn(self.ln1(x))
        x = x + self.mlp(self.ln2(x))
        return x

block = TransformerBlock(embed_dim=128, num_heads=4)
x = torch.randn(2, 32, 128)  # (batch=2, seq_len=32, dim=128)
print("Transformer output:", block(x).shape)  # torch.Size([2, 32, 128])
```

## 3.4 Mixed Precision Training (`bf16` / AMP)

Every parameter stored in `fp32` uses 4 bytes. Modern NVIDIA GPUs (Ampere/Hopper/Blackwell) have Tensor Cores that chew through **`bf16` (BFloat16)** and **`fp16`** matrix multiplications **2×–4× faster** while cutting activation memory almost in half.

- **`bfloat16` (preferred on modern GPUs)**: Same exponent range as `fp32` — virtually never overflows, so no `GradScaler` needed!
- **`float16`**: Narrower range — requires `torch.amp.GradScaler("cuda")` to prevent tiny gradients from underflowing to zero.

```python
import torch

device_type = "cuda" if torch.cuda.is_available() else "cpu"
use_bf16 = torch.cuda.is_available() and torch.cuda.is_bf16_supported()
amp_dtype = torch.bfloat16 if use_bf16 else torch.float16
scaler = torch.amp.GradScaler("cuda", enabled=(device_type == "cuda" and not use_bf16))

def amp_train_step(model, x, y, criterion, optimizer):
    optimizer.zero_grad(set_to_none=True)  # Slightly faster than zeroing memory
    with torch.amp.autocast(device_type=device_type, dtype=amp_dtype, enabled=(device_type == "cuda")):
        logits = model(x)
        loss = criterion(logits, y)

    scaler.scale(loss).backward()
    scaler.unscale_(optimizer)
    torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
    scaler.step(optimizer)
    scaler.update()
    return loss.item()
```

## 3.5 GPU Profiling and Finding Bottlenecks

Never guess why training is slow — measure it! Often your expensive GPU is sitting idle waiting for the CPU to decode images or copy small batches.

```python
import torch
from torch.profiler import profile, ProfilerActivity

def quick_profile(model, sample_x, device: str = "cpu"):
    activities = [ProfilerActivity.CPU]
    if device == "cuda" and torch.cuda.is_available():
        activities.append(ProfilerActivity.CUDA)

    model.eval()
    with profile(activities=activities, record_shapes=True) as prof:
        with torch.no_grad():
            for _ in range(3):
                _ = model(sample_x)

    sort_key = "cuda_time_total" if "cuda" in device else "cpu_time_total"
    print(prof.key_averages().table(sort_by=sort_key, row_limit=10))
```

Quick optimization checklist:
1. Increase `batch_size` until GPU memory is ~75–90% utilized.
2. Set `DataLoader(..., num_workers=4, pin_memory=True, persistent_workers=True)`.
3. Enable `torch.backends.cuda.matmul.allow_tf32 = True` on Ampere+ GPUs.
4. Try `model = torch.compile(model)` (PyTorch 2.x) to fuse kernels for 1.3×–2× free speedups.

---

# Module 4: Advanced Mastery

## 4.1 Fine-Tuning LLMs with Hugging Face + LoRA / QLoRA (PEFT)

Full fine-tuning of a 7B-parameter LLM requires ~112 GB of VRAM (weights + gradients + Adam states). **LoRA (Low-Rank Adaptation)** freezes the pretrained weights $W$ and learns two tiny side matrices $A$ and $B$ such that $\Delta W = B A$, updating **< 1% of parameters**!

**QLoRA** takes this one step further: it loads the frozen base weights in **4-bit NormalFloat (NF4)** precision and keeps LoRA adapters in `bfloat16`, letting you fine-tune a 7B–8B model on a **single 16–24 GB consumer GPU**.

```python
# Requires: pip install transformers peft bitsandbytes accelerate trl datasets
# Example blueprint for QLoRA fine-tuning (run on a CUDA GPU)
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer, BitsAndBytesConfig
from peft import LoraConfig, get_peft_model, prepare_model_for_kbit_training

MODEL_ID = "Qwen/Qwen2.5-1.5B-Instruct"  # Small, strong, fast to experiment with

def load_qlora_model(model_id: str = MODEL_ID):
    bnb_config = BitsAndBytesConfig(
        load_in_4bit=True,
        bnb_4bit_quant_type="nf4",
        bnb_4bit_use_double_quant=True,
        bnb_4bit_compute_dtype=torch.bfloat16,
    )

    tokenizer = AutoTokenizer.from_pretrained(model_id)
    if tokenizer.pad_token is None:
        tokenizer.pad_token = tokenizer.eos_token

    model = AutoModelForCausalLM.from_pretrained(
        model_id,
        quantization_config=bnb_config,
        device_map="auto",
    )
    model = prepare_model_for_kbit_training(model)

    lora_cfg = LoraConfig(
        r=16,                       # Rank: higher = more capacity (8, 16, 32, 64)
        lora_alpha=32,              # Scaling factor (commonly 2 * r)
        lora_dropout=0.05,
        bias="none",
        task_type="CAUSAL_LM",
        target_modules=["q_proj", "k_proj", "v_proj", "o_proj", "gate_proj", "up_proj", "down_proj"],
    )
    model = get_peft_model(model, lora_cfg)
    model.print_trainable_parameters()
    return model, tokenizer
```

## 4.2 DPO Overview: Direct Preference Optimization

After Supervised Fine-Tuning (SFT), an LLM knows how to follow instructions, but it may still be verbose, unhelpful, or unsafe. Classic **RLHF (PPO)** trains a separate Reward Model and runs unstable reinforcement learning.

**DPO (Direct Preference Optimization)** skips the Reward Model completely. You simply hand it triples: `(prompt, chosen_response, rejected_response)`. DPO directly increases the log-probability of the **chosen** answer relative to a frozen reference model while pushing down the **rejected** answer:

$$\mathcal{L}_{\text{DPO}} = -\log \sigma\!\left(\beta \left[\log\frac{\pi_\theta(y_w|x)}{\pi_{\text{ref}}(y_w|x)} - \log\frac{\pi_\theta(y_l|x)}{\pi_{\text{ref}}(y_l|x)}\right]\right)$$

- `beta` (typically `0.1`–`0.5`) controls how tightly the model stays near the reference SFT policy.
- In Hugging Face `trl`, `DPOTrainer` wraps this entire objective in ~15 lines of code — and pairs seamlessly with LoRA so you don't even need two copies of the model in VRAM!

## 4.3 Distributed Training: DDP vs. FSDP

When one GPU isn't enough, you have two main PyTorch tools:

| Strategy | Analogy | Memory per GPU | Best For |
| :--- | :--- | :--- | :--- |
| **DDP (DistributedDataParallel)** | 4 identical chefs each cook a different batch, then average their recipe edits after every step. | Full model + optimizer on **every** GPU | Models that fit on 1 GPU (fast scaling to 2–64 GPUs) |
| **FSDP (Fully Sharded Data Parallel)** | 4 chefs split **one giant recipe book** between them — each holds 1/4 of the weights, borrowing pages briefly when needed. | ~1/N of model + gradients + optimizer | Huge models (7B–70B+) that exceed a single GPU's VRAM |

Launching DDP across 4 GPUs requires almost zero code changes — just run with `torchrun`:

```bash
torchrun --nproc_per_node=4 train_ddp.py
```

```python
import os
import torch
import torch.distributed as dist
from torch.nn.parallel import DistributedDataParallel as DDP

def setup_ddp():
    dist.init_process_group(backend="nccl")
    local_rank = int(os.environ["LOCAL_RANK"])
    torch.cuda.set_device(local_rank)
    return local_rank

# Inside train_ddp.py:
# local_rank = setup_ddp()
# model = MyModel().to(local_rank)
# model = DDP(model, device_ids=[local_rank])
# (Remember to use DistributedSampler and call sampler.set_epoch(epoch)!)
# dist.destroy_process_group()
```

## 4.4 Quantization and Fast Serving with vLLM

Training values *flexibility* (gradients); production serving values *throughput, latency, and cost per million tokens*.

- **Quantization**: Shrinks weights from `fp16` (2 bytes/param) to **INT8** (1 byte), **AWQ/GPTQ INT4** (0.5 bytes), or **FP8** (on Hopper/Blackwell). A 70B model shrinks from **140 GB** (`fp16`) to **~35–40 GB** (`INT4`) with minimal quality loss!
- **KV Cache & PagedAttention (`vLLM`)**: Naive serving wastes 60%+ of GPU memory reserving contiguous KV-cache blocks per user request. **vLLM** borrows *virtual memory paging* from operating systems (PagedAttention) and **continuous batching**, delivering **5×–20× higher throughput** than naive `model.generate()`.

```bash
# Serve any Hugging Face model with an OpenAI-compatible REST API via vLLM
pip install vllm
vllm serve Qwen/Qwen2.5-7B-Instruct \
    --dtype bfloat16 \
    --max-model-len 8192 \
    --gpu-memory-utilization 0.90
```

## 4.5 Multimodal / ViT and Diffusion Basics

Modern AI is no longer limited to one data type:

- **Vision Transformer (ViT)**: Chops an image (`224×224`) into a grid of `16×16` patches (196 patches total), projects each patch into a vector just like a word token, adds positional embeddings, and feeds them into a standard **Transformer encoder**.
- **CLIP / Vision-Language Models (VLMs)**: Train an image encoder and a text encoder together using *contrastive loss* so matching `(photo, caption)` pairs land close in the same embedding space. VLMs (e.g., LLaVA, Qwen2-VL) project ViT patch tokens directly into an LLM's input stream so you can "chat with images."
- **Diffusion Models**: Start with a clean photo, gradually add Gaussian noise over $T$ steps until it is pure TV static. Then train a U-Net or Diffusion Transformer (DiT) to **predict the noise that was added** given the noisy image, timestep $t$, and text prompt. At generation time, start from pure static and iteratively subtract predicted noise to reveal a crisp new image.

## 4.6 Debugging `NaN` Losses and Gradient Issues

When your loss suddenly prints `nan` after 200 steps, stay calm and run this systematic checklist:

1. **Enable anomaly detection** (temporarily — it's slow) to pinpoint the exact layer that produced `NaN`:
   ```python
   torch.autograd.set_detect_anomaly(True)
   ```
2. **Check inputs & labels**: Are there `NaN`/`Inf` values in your dataset? Did a `CrossEntropyLoss` label fall outside `[0, num_classes - 1]`?
3. **Check learning rate & clipping**: Halve `lr` and add `torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)`.
4. **Watch divisions & logs**: Add a tiny epsilon (`1e-6` or `1e-8`) inside `torch.log(x + 1e-8)` and denominators `a / (b + 1e-6)`. Never apply `softmax`/`sigmoid` *before* `CrossEntropyLoss`/`BCEWithLogitsLoss`.
5. **Switch `fp16` → `bf16` (or `fp32`)**: `fp16` overflows above `65,504`; `bfloat16` shares `fp32`'s huge range.
6. **Overfit ONE single batch first**: Before a 10-hour run, verify your model can drive loss to `~0.001` on a single batch of 4 samples. If it can't, there is a bug in your architecture, labels, or optimizer!

```python
# Inspect gradient norms per layer when debugging vanishing/exploding gradients
def print_grad_health(model: torch.nn.Module):
    for name, p in model.named_parameters():
        if p.grad is not None:
            norm = p.grad.data.norm(2).item()
            if torch.isnan(p.grad).any() or norm > 100 or norm == 0.0:
                print(f"[WARN] {name}: grad_norm={norm:.4e}, has_nan={torch.isnan(p.grad).any().item()}")
```

---
# Module 5: 3 Progressive Mini-Projects

Each project is self-contained, runnable, and builds directly on the previous module.

## Project 1: FashionMNIST MLP Classifier

**Goal**: Classify 28×28 grayscale clothing images (10 classes: T-shirt, Trouser, Sneaker, etc.) using a clean PyTorch MLP with validation tracking and best-checkpoint saving.

```python
import torch
import torch.nn as nn
import torch.optim as optim
from torch.utils.data import DataLoader
from torchvision import datasets, transforms

def get_device():
    if torch.cuda.is_available():
        return torch.device("cuda")
    if hasattr(torch.backends, "mps") and torch.backends.mps.is_available():
        return torch.device("mps")
    return torch.device("cpu")

class FashionMLP(nn.Module):
    def __init__(self, hidden: int = 256, dropout: float = 0.2):
        super().__init__()
        self.net = nn.Sequential(
            nn.Flatten(),
            nn.Linear(28 * 28, hidden),
            nn.LayerNorm(hidden),
            nn.GELU(),
            nn.Dropout(dropout),
            nn.Linear(hidden, hidden // 2),
            nn.LayerNorm(hidden // 2),
            nn.GELU(),
            nn.Dropout(dropout),
            nn.Linear(hidden // 2, 10),
        )

    def forward(self, x):
        return self.net(x)

def main():
    torch.manual_seed(42)
    device = get_device()

    tfm = transforms.Compose([
        transforms.ToTensor(),
        transforms.Normalize((0.2860,), (0.3530,)),  # FashionMNIST mean/std
    ])
    train_ds = datasets.FashionMNIST(root="./data", train=True, download=True, transform=tfm)
    val_ds   = datasets.FashionMNIST(root="./data", train=False, download=True, transform=tfm)

    train_loader = DataLoader(train_ds, batch_size=128, shuffle=True)
    val_loader   = DataLoader(val_ds, batch_size=256, shuffle=False)

    model = FashionMLP().to(device)
    criterion = nn.CrossEntropyLoss()
    optimizer = optim.AdamW(model.parameters(), lr=1e-3, weight_decay=1e-2)
    scheduler = optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=5)

    best_acc = 0.0
    for epoch in range(1, 6):
        model.train()
        train_loss = 0.0
        for x, y in train_loader:
            x, y = x.to(device), y.to(device)
            optimizer.zero_grad(set_to_none=True)
            loss = criterion(model(x), y)
            loss.backward()
            optimizer.step()
            train_loss += loss.item() * len(y)
        scheduler.step()

        model.eval()
        correct, total = 0, 0
        with torch.no_grad():
            for x, y in val_loader:
                x, y = x.to(device), y.to(device)
                preds = model(x).argmax(dim=-1)
                correct += (preds == y).sum().item()
                total += len(y)

        val_acc = correct / total
        avg_loss = train_loss / len(train_ds)
        print(f"Epoch {epoch} | Train Loss: {avg_loss:.4f} | Val Acc: {val_acc*100:.2f}%")

        if val_acc > best_acc:
            best_acc = val_acc
            torch.save(model.state_dict(), "fashion_mlp_best.pt")

    print(f"Done! Best Val Accuracy: {best_acc*100:.2f}%")

if __name__ == "__main__":
    main()
```

## Project 2: Transfer-Learning Image Classifier with ResNet18

**Goal**: Fine-tune a pretrained ResNet18 on any folder-organized dataset (`data/train/<class>/*.jpg` and `data/val/<class>/*.jpg`) or fall back cleanly to CIFAR-10 so it runs out of the box immediately.

```python
import torch
import torch.nn as nn
import torch.optim as optim
from torch.utils.data import DataLoader
from torchvision import datasets, models, transforms

def get_device():
    if torch.cuda.is_available():
        return torch.device("cuda")
    if hasattr(torch.backends, "mps") and torch.backends.mps.is_available():
        return torch.device("mps")
    return torch.device("cpu")

def main():
    torch.manual_seed(42)
    device = get_device()

    # ImageNet normalization statistics (required for pretrained torchvision backbones)
    mean, std = (0.485, 0.456, 0.406), (0.229, 0.224, 0.225)
    train_tfm = transforms.Compose([
        transforms.Resize((224, 224)),
        transforms.RandomHorizontalFlip(),
        transforms.ColorJitter(brightness=0.1, contrast=0.1),
        transforms.ToTensor(),
        transforms.Normalize(mean, std),
    ])
    val_tfm = transforms.Compose([
        transforms.Resize((224, 224)),
        transforms.ToTensor(),
        transforms.Normalize(mean, std),
    ])

    # Swap with datasets.ImageFolder("my_data/train", train_tfm) for custom images
    train_ds = datasets.CIFAR10(root="./data", train=True, download=True, transform=train_tfm)
    val_ds   = datasets.CIFAR10(root="./data", train=False, download=True, transform=val_tfm)

    # Use a small subset here for fast workshop runs; remove Subset for full training
    train_sub = torch.utils.data.Subset(train_ds, range(2000))
    val_sub   = torch.utils.data.Subset(val_ds, range(500))
    train_loader = DataLoader(train_sub, batch_size=32, shuffle=True)
    val_loader   = DataLoader(val_sub, batch_size=64, shuffle=False)

    model = models.resnet18(weights=models.ResNet18_Weights.DEFAULT)
    for p in model.parameters():
        p.requires_grad = False  # Phase 1: freeze backbone
    model.fc = nn.Linear(model.fc.in_features, 10)
    model = model.to(device)

    criterion = nn.CrossEntropyLoss(label_smoothing=0.05)
    optimizer = optim.AdamW(model.fc.parameters(), lr=1e-3, weight_decay=1e-2)

    for epoch in range(1, 5):
        # Phase 2: unfreeze last residual block after epoch 2 for higher accuracy
        if epoch == 3:
            for p in model.layer4.parameters():
                p.requires_grad = True
            optimizer = optim.AdamW([
                {"params": model.layer4.parameters(), "lr": 1e-4},
                {"params": model.fc.parameters(), "lr": 5e-4},
            ], weight_decay=1e-2)
            print("-> Unfroze layer4 for fine-tuning!")

        model.train()
        for x, y in train_loader:
            x, y = x.to(device), y.to(device)
            optimizer.zero_grad(set_to_none=True)
            loss = criterion(model(x), y)
            loss.backward()
            torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
            optimizer.step()

        model.eval()
        correct, total = 0, 0
        with torch.no_grad():
            for x, y in val_loader:
                x, y = x.to(device), y.to(device)
                correct += (model(x).argmax(dim=-1) == y).sum().item()
                total += len(y)
        print(f"Epoch {epoch} | Val Acc: {correct/total*100:.2f}%")

if __name__ == "__main__":
    main()
```

## Project 3: Tiny-GPT Character Language Model from Scratch

**Goal**: Build and train a complete GPT-style autoregressive Transformer from scratch using pure PyTorch, then generate brand-new text character by character!

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

# Hyperparameters (runs comfortably on CPU in ~30s or GPU in ~3s)
BLOCK_SIZE = 64
BATCH_SIZE = 32
EMBED_DIM  = 128
NUM_HEADS  = 4
NUM_LAYERS = 3
DROPOUT    = 0.1
LR         = 3e-3
STEPS      = 600

DEVICE = (
    "cuda" if torch.cuda.is_available()
    else "mps" if hasattr(torch.backends, "mps") and torch.backends.mps.is_available()
    else "cpu"
)

SAMPLE_TEXT = """To be, or not to be, that is the question:
Whether 'tis nobler in the mind to suffer
The slings and arrows of outrageous fortune,
Or to take arms against a sea of troubles
And by opposing end them. To die—to sleep,
No more; and by a sleep to say we end
The heart-ache and the thousand natural shocks
That flesh is heir to: 'tis a consummation
Devoutly to be wish'd. To die, to sleep;
To sleep, perchance to dream—ay, there's the rub!
""" * 10

class SelfAttentionHeadBlock(nn.Module):
    def __init__(self, embed_dim, num_heads, dropout):
        super().__init__()
        self.num_heads = num_heads
        self.head_dim = embed_dim // num_heads
        self.ln1 = nn.LayerNorm(embed_dim)
        self.qkv = nn.Linear(embed_dim, 3 * embed_dim, bias=False)
        self.proj = nn.Linear(embed_dim, embed_dim, bias=False)
        self.ln2 = nn.LayerNorm(embed_dim)
        self.mlp = nn.Sequential(
            nn.Linear(embed_dim, 4 * embed_dim),
            nn.GELU(),
            nn.Linear(4 * embed_dim, embed_dim),
            nn.Dropout(dropout),
        )
        self.drop = nn.Dropout(dropout)

    def forward(self, x):
        B, T, C = x.shape
        h = self.ln1(x)
        q, k, v = self.qkv(h).chunk(3, dim=-1)
        q = q.view(B, T, self.num_heads, self.head_dim).transpose(1, 2)
        k = k.view(B, T, self.num_heads, self.head_dim).transpose(1, 2)
        v = v.view(B, T, self.num_heads, self.head_dim).transpose(1, 2)
        attn = F.scaled_dot_product_attention(
            q, k, v, dropout_p=self.drop.p if self.training else 0.0, is_causal=True
        )
        attn = attn.transpose(1, 2).contiguous().view(B, T, C)
        x = x + self.drop(self.proj(attn))
        x = x + self.mlp(self.ln2(x))
        return x

class TinyGPT(nn.Module):
    def __init__(self, vocab_size):
        super().__init__()
        self.tok_emb = nn.Embedding(vocab_size, EMBED_DIM)
        self.pos_emb = nn.Embedding(BLOCK_SIZE, EMBED_DIM)
        self.blocks = nn.Sequential(*[
            SelfAttentionHeadBlock(EMBED_DIM, NUM_HEADS, DROPOUT) for _ in range(NUM_LAYERS)
        ])
        self.ln_f = nn.LayerNorm(EMBED_DIM)
        self.lm_head = nn.Linear(EMBED_DIM, vocab_size, bias=False)

    def forward(self, idx, targets=None):
        B, T = idx.shape
        pos = torch.arange(T, device=idx.device)
        x = self.tok_emb(idx) + self.pos_emb(pos)
        x = self.blocks(x)
        logits = self.lm_head(self.ln_f(x))
        loss = None
        if targets is not None:
            loss = F.cross_entropy(logits.view(-1, logits.size(-1)), targets.view(-1))
        return logits, loss

    @torch.no_grad()
    def generate(self, idx, max_new_tokens=160, temperature=0.8):
        self.eval()
        for _ in range(max_new_tokens):
            idx_cond = idx[:, -BLOCK_SIZE:]
            logits, _ = self(idx_cond)
            logits = logits[:, -1, :] / temperature
            probs = F.softmax(logits, dim=-1)
            next_tok = torch.multinomial(probs, num_samples=1)
            idx = torch.cat([idx, next_tok], dim=1)
        return idx

def main():
    torch.manual_seed(42)
    chars = sorted(set(SAMPLE_TEXT))
    stoi = {ch: i for i, ch in enumerate(chars)}
    itos = {i: ch for i, ch in enumerate(chars)}
    data = torch.tensor([stoi[c] for c in SAMPLE_TEXT], dtype=torch.long)

    model = TinyGPT(len(chars)).to(DEVICE)
    optimizer = torch.optim.AdamW(model.parameters(), lr=LR)

    for step in range(1, STEPS + 1):
        ix = torch.randint(len(data) - BLOCK_SIZE - 1, (BATCH_SIZE,))
        x = torch.stack([data[i : i + BLOCK_SIZE] for i in ix]).to(DEVICE)
        y = torch.stack([data[i + 1 : i + BLOCK_SIZE + 1] for i in ix]).to(DEVICE)

        _, loss = model(x, y)
        optimizer.zero_grad(set_to_none=True)
        loss.backward()
        torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
        optimizer.step()

        if step % 150 == 0 or step == 1:
            print(f"Step {step:3d} | Loss: {loss.item():.4f}")

    prompt = torch.tensor([[stoi["T"]]], dtype=torch.long, device=DEVICE)
    out = model.generate(prompt, max_new_tokens=160)[0].tolist()
    print("\n--- Generated Sample ---\n" + "".join(itos[i] for i in out))

if __name__ == "__main__":
    main()
```

---

# Module 6: 10 Practice Exercises with Complete Solutions

Try solving each exercise on your own before peeking at the solution!

### Exercise 1: Safe Softmax Without Overflow
**Problem**: Implement numerically stable `softmax(x)` on the last dimension without calling `F.softmax`.
```python
import torch

def stable_softmax(x: torch.Tensor) -> torch.Tensor:
    shifted = x - x.max(dim=-1, keepdim=True).values
    exp_x = torch.exp(shifted)
    return exp_x / exp_x.sum(dim=-1, keepdim=True)

print(stable_softmax(torch.tensor([1000.0, 1001.0, 1002.0])))  # No NaN!
```

### Exercise 2: Count Trainable vs. Frozen Parameters
**Problem**: Write a helper that prints total, trainable, and frozen parameter counts for any `nn.Module`.
```python
def param_summary(model: torch.nn.Module):
    total = sum(p.numel() for p in model.parameters())
    trainable = sum(p.numel() for p in model.parameters() if p.requires_grad)
    frozen = total - trainable
    print(f"Total: {total:,} | Trainable: {trainable:,} | Frozen: {frozen:,}")
```

### Exercise 3: Broadcasted Pairwise Distance Matrix
**Problem**: Given `A` of shape `(N, D)` and `B` of shape `(M, D)`, compute Euclidean distances `(N, M)` without Python loops.
```python
def pairwise_distances(A: torch.Tensor, B: torch.Tensor) -> torch.Tensor:
    return torch.cdist(A, B, p=2)  # Or: (A[:, None, :] - B[None, :, :]).norm(dim=-1)
```

### Exercise 4: Gradient Accumulation Helper
**Problem**: Simulate a batch size of 64 using micro-batches of 16 (4 accumulation steps).
```python
def train_with_accum(model, loader, criterion, optimizer, accum_steps=4, device="cpu"):
    model.train()
    optimizer.zero_grad(set_to_none=True)
    for step, (x, y) in enumerate(loader, start=1):
        x, y = x.to(device), y.to(device)
        loss = criterion(model(x), y) / accum_steps
        loss.backward()
        if step % accum_steps == 0 or step == len(loader):
            torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
            optimizer.step()
            optimizer.zero_grad(set_to_none=True)
```

### Exercise 5: Verify Gradient Flow with Autograd
**Problem**: Verify that `d/dx (x^3 + 2x)` at `x = 3.0` equals `29.0`.
```python
x = torch.tensor(3.0, requires_grad=True)
y = x**3 + 2 * x
y.backward()
assert torch.isclose(x.grad, torch.tensor(29.0)), f"Expected 29, got {x.grad}"
print("Verified gradient:", x.grad.item())
```

### Exercise 6: Manual Early Stopping Class
**Problem**: Write an `EarlyStopping` helper that triggers after `patience` epochs with no validation loss improvement.
```python
class EarlyStopping:
    def __init__(self, patience: int = 5, min_delta: float = 1e-4):
        self.patience = patience
        self.min_delta = min_delta
        self.best = float("inf")
        self.counter = 0

    def step(self, val_loss: float) -> bool:
        if val_loss < self.best - self.min_delta:
            self.best = val_loss
            self.counter = 0
        else:
            self.counter += 1
        return self.counter >= self.patience
```

### Exercise 7: Custom Residual MLP Block
**Problem**: Write a Pre-Norm residual block `y = x + Dropout(Linear(GELU(Linear(LayerNorm(x)))))`.
```python
import torch.nn as nn

class ResidualMLPBlock(nn.Module):
    def __init__(self, dim: int, expansion: int = 4, dropout: float = 0.1):
        super().__init__()
        self.block = nn.Sequential(
            nn.LayerNorm(dim),
            nn.Linear(dim, dim * expansion),
            nn.GELU(),
            nn.Linear(dim * expansion, dim),
            nn.Dropout(dropout),
        )

    def forward(self, x):
        return x + self.block(x)
```

### Exercise 8: Cosine Similarity Search
**Problem**: Given query vector `q` `(D,)` and database matrix `db` `(N, D)`, return top-k indices by cosine similarity.
```python
import torch.nn.functional as F

def topk_cosine(q: torch.Tensor, db: torch.Tensor, k: int = 5):
    q_norm = F.normalize(q.unsqueeze(0), dim=-1)
    db_norm = F.normalize(db, dim=-1)
    scores = (db_norm @ q_norm.T).squeeze(-1)
    return torch.topk(scores, k=k)
```

### Exercise 9: Causal Attention Mask Tensor
**Problem**: Create a boolean mask of shape `(T, T)` where `True` means "allowed to attend" (lower triangle including diagonal).
```python
def causal_mask(T: int, device="cpu") -> torch.Tensor:
    return torch.tril(torch.ones(T, T, dtype=torch.bool, device=device))

print(causal_mask(4))
```

### Exercise 10: LoRA Linear Layer from Scratch
**Problem**: Implement a minimal `LoRALinear` wrapper freezing `W` and learning low-rank matrices `A` and `B`.
```python
import math
import torch
import torch.nn as nn

class LoRALinear(nn.Module):
    def __init__(self, base: nn.Linear, r: int = 4, alpha: float = 8.0):
        super().__init__()
        self.base = base
        for p in self.base.parameters():
            p.requires_grad = False
        self.scale = alpha / r
        self.A = nn.Parameter(torch.empty(r, base.in_features))
        self.B = nn.Parameter(torch.zeros(base.out_features, r))
        nn.init.kaiming_uniform_(self.A, a=math.sqrt(5))

    def forward(self, x):
        return self.base(x) + (x @ self.A.T @ self.B.T) * self.scale
```

---

# Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist

## Top 10 Common Beginner Mistakes

| # | Mistake | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| 1 | Forgetting `optimizer.zero_grad()` | Wildly oscillating or exploding loss | Always call `optimizer.zero_grad(set_to_none=True)` each step |
| 2 | Calling `softmax` before `CrossEntropyLoss` | Slow convergence, stuck high loss | Pass **raw logits** directly to `CrossEntropyLoss` |
| 3 | Forgetting `model.eval()` & `torch.no_grad()` | Unstable val accuracy & OOM errors | Always switch modes during validation/inference |
| 4 | Mixing devices (`cpu` tensor + `cuda` model) | `RuntimeError: Expected all tensors...` | Move both model and batch tensors `.to(device)` |
| 5 | Using `torch.tensor()` copy inside training loop | Slow loop, broken autograd graph | Keep tensors on device; use `.clone().detach()` if needed |
| 6 | Wrong tensor shape (e.g., `(B, 1)` vs `(B,)`) | Silent broadcasting bug with MSE/BCE! | Print shapes on step 1; assert expected dimensions |
| 7 | Skipping data normalization | Loss plateaus or diverges early | Standardize inputs (mean 0, std 1) or use backbone stats |
| 8 | Saving entire model with `torch.save(model)` | Breaks when refactoring code | Always save/load `model.state_dict()` |
| 9 | Never testing on 1 tiny batch first | Wasting hours on a buggy full run | Verify loss → `~0` on a single batch before scaling |
| 10 | Ignoring validation leakage | Suspiciously "99.9%" test accuracy | Split train/val/test *before* scaling or augmentation |

## Self-Assessment Mastery Checklist

Check off each milestone honestly as you progress:

### Level 1 — Beginner
- [ ] I can explain weights, biases, activations, loss, and gradients using a plain-English analogy.
- [ ] I can create, reshape, broadcast, and move PyTorch tensors across `cpu`/`cuda`/`mps`.
- [ ] I can write a complete 5-step training loop using raw tensors and Autograd.

### Level 2 — Core Foundations
- [ ] I can subclass `nn.Module`, `Dataset`, and configure `DataLoader` cleanly.
- [ ] I know when to use MSE vs. `BCEWithLogitsLoss` vs. `CrossEntropyLoss`.
- [ ] I can diagnose underfitting vs. overfitting and apply Dropout, Weight Decay, and Norm layers.
- [ ] I use cosine LR scheduling, TensorBoard/W&B logging, and resumable `state_dict` checkpoints.

### Level 3 — Intermediate Builder
- [ ] I can fine-tune a pretrained ResNet with freeze → unfreeze staged training.
- [ ] I can build and run an LSTM/GRU sequence classifier.
- [ ] I can explain Q/K/V attention and build a causal Multi-Head Transformer block from scratch.
- [ ] I can train with `bf16`/`fp16` AMP and profile CPU vs. GPU bottlenecks.

### Level 4 — Advanced Mastery
- [ ] I can explain LoRA/QLoRA math and configure PEFT fine-tuning for an open LLM.
- [ ] I understand how DPO aligns models without a separate Reward Model.
- [ ] I know when to pick DDP vs. FSDP and how to launch distributed runs with `torchrun`.
- [ ] I understand INT4/FP8 quantization, KV caching, PagedAttention, and serving with `vLLM`.
- [ ] I can systematically debug `NaN` losses, exploding gradients, and dead layers.

---

*Happy building! Remember: the fastest way to master deep learning is to take a working script, change one hypothesis at a time, measure the result, and write down what surprised you.*
