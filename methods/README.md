# Methods

> Beginner-friendly explanations of super-resolution methods used in X-nuclei MRI.
> Each entry includes the key idea, pros/cons, and pointers to relevant papers and code.

---

## Table of Contents

- [Classical Methods](#classical-methods)
  - [Bicubic Interpolation](#bicubic-interpolation)
  - [Guided Bilateral Filtering](#guided-bilateral-filtering)
  - [Total Variation Regularization](#total-variation-regularization)
  - [Compressed Sensing](#compressed-sensing)
  - [Dictionary Learning](#dictionary-learning)
- [Deep Learning Methods](#deep-learning-methods)
  - [Convolutional Neural Networks (CNNs)](#convolutional-neural-networks-cnns)
  - [U-Net and Encoder-Decoder Architectures](#u-net-and-encoder-decoder-architectures)
  - [Residual Networks (ResNet)](#residual-networks-resnet)
  - [Generative Adversarial Networks (GANs)](#generative-adversarial-networks-gans)
  - [Diffusion Models](#diffusion-models)
  - [Transformer-Based SR](#transformer-based-sr)
- [Algorithm Unrolling](#algorithm-unrolling)
- [Physics-Informed Neural Networks](#physics-informed-neural-networks)
- [Guided / Joint Reconstruction](#guided--joint-reconstruction)
- [Self-Supervised & Unsupervised SR](#self-supervised--unsupervised-sr)
- [Method Comparison Summary](#method-comparison-summary)

---

## Classical Methods

### Bicubic Interpolation

**What it does:**
Upsamples a low-resolution image by fitting a smooth polynomial (degree 3) through neighboring pixel/voxel values. It is the standard baseline for any SR method.

**Key idea:**
```
LR image  →  fit cubic polynomial through neighbors  →  HR image
```

**Pros:**
- Instantaneous; no training required
- Deterministic and reproducible
- Widely available (scipy, SimpleITK, etc.)

**Cons:**
- Introduces blur — cannot recover fine edges or tissue boundaries
- Does not exploit any prior knowledge of MRI physics or anatomy
- Typically 3–4 dB below deep learning methods on PSNR

**Relevant to X-nuclei:** Always use as the minimum baseline before reporting any SR method.

```python
import torch.nn.functional as F
lr_tensor = ...  # shape: [1, 1, D, H, W]
hr_bicubic = F.interpolate(lr_tensor, scale_factor=4, mode='trilinear', align_corners=False)
```

---

### Guided Bilateral Filtering

**What it does:**
Upsamples the low-resolution X-nuclei image using edge information borrowed from a co-registered high-resolution ¹H anatomical image. The filter smooths within tissue regions but preserves boundaries defined by the ¹H guide.

**Key idea:**
```
LR X-nuclei  +  HR ¹H (guide)  →  edge-aware SR
```

**Pros:**
- Simple and fast
- No training data required
- Leverages the always-available ¹H image

**Cons:**
- Can hallucinate ¹H boundaries in the X-nuclei image where no real structure exists
- Sensitive to ¹H/X-nuclei co-registration quality
- Limited resolution gain (1.5–2× practical upper limit)

**Key paper:** [Guided Interpolation for ²³Na MRI](https://doi.org/10.1016/j.neuroimage.2019.116348)

---

### Total Variation Regularization

**What it does:**
Formulates SR as an optimization problem: find the HR image that (a) is consistent with the measured LR data and (b) has minimal total variation (sum of gradient magnitudes). This promotes piecewise-constant regions with sharp edges.

**Key idea:**
```
minimize ||A·x - y||² + λ·TV(x)
    where:  x = unknown HR image
            y = measured LR k-space data
            A = MRI encoding operator (Fourier + coil sensitivities)
```

**Pros:**
- Physics-grounded (works directly in k-space)
- No training data required
- Preserves sharp edges better than bicubic

**Cons:**
- Staircase artifacts in flat regions
- Slow iterative solver (minutes per volume)
- Requires careful tuning of λ

**Key paper:** [TV for ²³Na Brain MRI](https://doi.org/10.1002/mrm.26566)

---

### Compressed Sensing

**What it does:**
Reconstructs MRI images from fewer k-space measurements than the Nyquist theorem requires, by exploiting the sparsity of MRI images in a transform domain (wavelets, finite differences). For X-nuclei, this allows acquiring high-resolution k-space from scratch with less total scan time.

**Key idea:**
```
Acquire only 20–30% of k-space (random sampling)
→ Reconstruct by solving:
   minimize ||Ψ·x||₁  subject to  ||F·x - y||₂ < ε
   where Ψ = sparsifying transform (e.g. wavelets)
```

**Pros:**
- Can achieve true resolution improvement (not just interpolation)
- Grounded in acquisition physics
- Well-understood theoretical guarantees

**Cons:**
- Requires custom pulse sequences with undersampled k-space
- Long reconstruction times (10–60 min for 3D volumes)
- Requires operator knowledge to tune

**Key papers:**
- [CS for 3D ²³Na MRI](https://doi.org/10.1002/mrm.24980)
- [CS for Dynamic ¹³C MRI](https://doi.org/10.1002/mrm.24594)

---

### Dictionary Learning

**What it does:**
Learns a dictionary of small image patches from high-resolution training data. At inference, low-resolution patches are expressed as sparse combinations of dictionary atoms, and the corresponding HR atoms are synthesized.

**Key idea:**
```
Training:   learn D_LR and D_HR from patch pairs
Inference:  solve  α = argmin ||x_lr - D_LR·α||₂ + λ||α||₁
            output: x_hr = D_HR·α
```

**Pros:**
- More expressive than TV/bilateral
- Captures X-nuclei-specific texture patterns
- Interpretable (atoms are visualizable)

**Cons:**
- Slow training (hours for large dictionaries)
- Fixed dictionary may not generalize across scanners
- Largely superseded by deep learning for quality

**Key paper:** [Dictionary Learning for ³¹P Muscle SR](https://doi.org/10.1016/j.jmr.2021.107001)

---

## Deep Learning Methods

### Convolutional Neural Networks (CNNs)

**What it does:**
A CNN maps LR image patches directly to HR patches by learning hierarchical spatial features through stacked convolutional layers trained on paired LR/HR examples.

**Architecture (SRCNN-style):**
```
LR input  →  Conv(64,9×9) → ReLU
          →  Conv(32,1×1) → ReLU
          →  Conv(1,5×5)
          →  HR output
```

**Pros:**
- Fast inference (milliseconds per volume after training)
- Easy to implement and train
- Good starting point for beginners

**Cons:**
- Limited receptive field — misses long-range anatomical context
- Tends to over-smooth textures

**Starter code:** See the U-Net template in [code/README.md](../code/README.md) as a starting point.

---

### U-Net and Encoder-Decoder Architectures

**What it does:**
A U-Net progressively downsamples (encoder) to capture global context, then upsamples (decoder) to recover spatial resolution. Skip connections pass fine spatial details from encoder to decoder.

**Architecture:**
```
Input  →  [E1] → [E2] → [E3] → [Bottleneck]
                              ↓
Output ←  [D1] ← [D2] ← [D3]
             ↑        ↑       ↑
          skip     skip    skip
```

**Pros:**
- Captures both local texture and global context
- Skip connections preserve spatial detail
- Works well for 2D and 3D volumes

**Cons:**
- More parameters → requires more training data
- 3D U-Net is memory-intensive (requires GPU with ≥16GB VRAM)

**Key paper:** [Super-Resolution Sodium MRI Using Deep Learning (U-Net)](https://doi.org/10.1002/mrm.28565)

---

### Residual Networks (ResNet)

**What it does:**
Stacks residual blocks (Conv → BN → ReLU → Conv + skip) to learn the *residual* between the upsampled LR and the HR target. Residual learning is much easier to train than direct mapping.

**Pros:**
- Stable training even with many layers
- EDSR (ResNet without BN) is a common strong baseline
- Modular — easy to scale depth/width

**Cons:**
- No perceptual sharpness without adversarial or perceptual loss
- Standard batch normalization can hurt quantitative accuracy — use instance norm or no norm for MRI

**Key paper:** [3D Residual Network SR for ²³Na Brain](https://doi.org/10.1002/mrm.29200)

---

### Generative Adversarial Networks (GANs)

**What it does:**
A generator produces SR images; a discriminator judges whether they look like true HR images. Adversarial training pushes the generator to produce perceptually sharp results rather than blurry mean-field solutions.

**Architecture:**
```
LR → Generator → SR image ─┐
                             ├→ Discriminator → Real/Fake?
          Real HR image ────┘
```

**Loss = content loss + perceptual loss + adversarial loss**

**Pros:**
- Produces sharp, visually realistic SR images
- Perceptual loss captures texture better than pixel-wise losses

**Cons:**
- Unstable training — mode collapse is a real risk
- Can hallucinate details not present in the original scan (dangerous for clinical use)
- Requires careful validation against ground truth before clinical application

**Key papers:**
- [HyperSR-GAN for ¹³C](https://doi.org/10.1002/mrm.28940)
- [GAN-Based ¹⁹F Enhancement](https://doi.org/10.1002/nbm.4800)

---

### Diffusion Models

**What it does:**
Learns to reverse a gradual noising process. For SR, the noisy HR image is iteratively denoised conditioned on the LR input, producing realistic HR samples. At inference, many denoising steps produce progressively sharper images.

**Key idea:**
```
Forward:  HR → HR + noise₁ → HR + noise₂ → ... → pure noise
Reverse:  noise → denoise (conditioned on LR) → ... → SR image
```

**Pros:**
- State-of-the-art perceptual quality
- Can produce calibrated uncertainty estimates (multiple samples)
- Does not hallucinate in the same way GANs do

**Cons:**
- Very slow inference (100–1000 denoising steps × 3D MRI → minutes per volume)
- Large model size (hundreds of millions of parameters)
- Requires large training datasets

**Key paper:** [Score-Based Diffusion Models for MRI SR](https://doi.org/10.1016/j.media.2023.102808)

---

### Transformer-Based SR

**What it does:**
Uses self-attention mechanisms to model long-range spatial dependencies across the entire volume — addressing the limited receptive field of CNNs.

**Pros:**
- Global context modeling
- Strong performance on large organs or when cross-regional relationships matter
- SwinIR adaptation achieves SOTA on several benchmarks

**Cons:**
- Quadratic complexity in sequence length → expensive for 3D
- Requires large training data to generalize
- Less interpretable than CNNs

**Key paper:** [Deep Learning for ³¹P SR (Transformer)](https://doi.org/10.1002/mrm.29700)

---

## Algorithm Unrolling

**What it does:**
Replaces a fixed iterative algorithm (e.g., ADMM, primal-dual) with a finite "unrolled" network where each network layer corresponds to one algorithm iteration. The regularization is learned from data rather than hand-tuned.

**Key idea:**
```
Classical ADMM:   x_{k+1} = prox_λ(Ax_k - b)    ← λ fixed by hand
Unrolled ADMM:    x_{k+1} = CNN_θ(Ax_k - b)      ← θ learned from data
```

**Pros:**
- Interpretable — architecture mirrors the algorithm
- Data-efficient — fewer parameters than end-to-end CNNs
- Convergence behavior is well-understood

**Cons:**
- Fixed number of iterations — cannot adaptively refine
- Architecture design requires algorithm expertise

**Key papers:**
- [Deep Unrolling for HP ¹³C Reconstruction](https://doi.org/10.1109/TMI.2022.3180056)
- [MoDL](https://doi.org/10.1109/TMI.2018.2887029)

---

## Physics-Informed Neural Networks

**What it does:**
Incorporates MRI physics (Bloch equations, signal model, noise statistics) as constraints or additional loss terms during training. This ensures the network's output is physically plausible — not just visually similar to HR images.

**Key idea:**
```
Total Loss = Data Fidelity + Physics Constraint + SR Loss
             ||F(x) - y||²    ||Bloch(x) - s||²    ||x - xHR||²
```

**Pros:**
- Quantitatively accurate T1/T2/concentration maps
- Reduces the amount of training data needed
- More trustworthy for clinical measurements

**Cons:**
- Requires domain expertise to formulate the physics constraint
- Longer training time
- Constraint formulation may not cover all scanner variability

**Key paper:** [Physics-Informed NNs for Low-SNR MRI](https://doi.org/10.1002/mrm.29500)

---

## Guided / Joint Reconstruction

**What it does:**
Exploits the high-resolution ¹H anatomical image (always acquired in clinical practice) as a spatial prior or additional input channel when reconstructing the low-resolution X-nuclei image.

**Two main paradigms:**

| Paradigm | Mechanism | Typical gain |
|----------|-----------|-------------|
| **Guided filtering** | ¹H edges define spatial smoothness | 1.5–2× |
| **Deep guided SR** | ¹H concatenated as input channel | 3–6× |

**Key consideration:** Always verify the ¹H and X-nuclei images are precisely co-registered before guided SR. Sub-voxel misalignment degrades results significantly.

**Key papers:**
- [Multi-Contrast SR via Transfer Learning](https://doi.org/10.1016/j.neuroimage.2022.119258)
- [Bayesian SR with ¹H Priors](https://doi.org/10.1109/TMI.2018.2884185)

---

## Self-Supervised & Unsupervised SR

**What it does:**
Trains SR models without paired LR/HR data — which is the realistic clinical scenario (you rarely have matched low- and high-resolution scans of the same patient).

**Approaches:**
- **Noise2Void / Noise2Self** — learns from the structure of noise in single acquisitions
- **CycleGAN** — learns unpaired LR→HR mapping using cycle consistency loss
- **Blind SR** — estimates and corrects the unknown degradation kernel

**Pros:**
- Applicable to clinical data with no paired acquisitions
- No need for expensive high-resolution ground truth

**Cons:**
- Generally lower quality ceiling than supervised methods
- Harder to validate (no ground truth to compare to)

**Key paper:** [Self-Supervised SR for ²³Na Using Noise2Void](https://doi.org/10.1016/j.neuroimage.2023.119950)

---

## Method Comparison Summary

| Method | Training Data | Inference Speed | SR Quality | Physics Accuracy | Recommended For |
|--------|--------------|-----------------|------------|-----------------|-----------------|
| Bicubic | None | Instant | Low | N/A | Baseline only |
| Guided bilateral | None | < 1s | Low–Med | N/A | Quick anatomically-informed smoothing |
| TV regularization | None | 1–5 min | Medium | Good | Iterative k-space reconstruction |
| Compressed sensing | None | 10–60 min | Medium–High | Excellent | Custom undersampled acquisitions |
| Dictionary learning | ~50 subjects | < 1s (inference) | Medium–High | Moderate | Limited data scenarios |
| CNN (SRCNN) | ~100 subjects | < 1s | High | Moderate | Beginners, 2D data |
| U-Net | ~100 subjects | 1–5s (3D) | High | Moderate | Standard SR baseline |
| ResNet (EDSR) | ~100 subjects | 1–5s | High | Moderate | Strong baseline |
| GAN-based | ~200 subjects | 1–10s | Very high (perceptual) | Low–Moderate | Visual quality; use with caution clinically |
| Diffusion model | ~500 subjects | 1–20 min | SOTA | Moderate | Best quality; uncertainty estimation |
| Algorithm unrolling | ~50 subjects | 1–10s | High | Excellent | Quantitative maps |
| Physics-informed NN | ~50 subjects | 1–10s | High | Excellent | Clinical quantification |
| Self-supervised | Clinical data | 1–10s | Medium | Moderate | No paired data available |
