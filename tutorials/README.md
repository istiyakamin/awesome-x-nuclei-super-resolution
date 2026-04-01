# Tutorials

> Step-by-step learning resources for X-nuclei MRI super-resolution.
> All notebooks are self-contained and runnable top-to-bottom.

---

## Table of Contents

- [Beginner Tutorials](#beginner-tutorials)
- [Intermediate Tutorials](#intermediate-tutorials)
- [Advanced Tutorials](#advanced-tutorials)
- [External Resources](#external-resources)
- [How to Run the Notebooks](#how-to-run-the-notebooks)

---

## Beginner Tutorials

These tutorials assume no prior X-nuclei MRI knowledge. A basic familiarity with Python and NumPy is sufficient.

| # | Title | Format | Runtime | Topics | Status |
|---|-------|--------|---------|--------|--------|
| 01 | [Physics of X-Nuclei MRI](01_physics_primer.md) | Markdown | 20 min read | NMR basics, gyromagnetic ratio, SNR, why SR matters | ✅ Available |
| 02 | Loading and Visualizing ²³Na Data | Jupyter | 15 min | nibabel, NIfTI loading, slice visualization, histogram | 🚧 Coming soon — [contribute!](../CONTRIBUTING.md) |
| 03 | Classical SR Comparison | Jupyter | 30 min | Bicubic vs. guided bilateral vs. TV; PSNR/SSIM comparison | 🚧 Coming soon — [contribute!](../CONTRIBUTING.md) |
| 04 | Understanding the MRI Acquisition Model | Markdown | 25 min read | k-space, Fourier encoding, undersampling, noise model | 🚧 Coming soon — [contribute!](../CONTRIBUTING.md) |

---

## Intermediate Tutorials

These tutorials assume Python proficiency and basic familiarity with PyTorch.

| # | Title | Format | Runtime | GPU | Topics | Status |
|---|-------|--------|---------|-----|--------|--------|
| 05 | Training a U-Net for ²³Na SR | Jupyter | 2–4 hr | Recommended | Data preparation, model, training loop, validation | 🚧 Coming soon — [contribute!](../CONTRIBUTING.md) |
| 06 | Guided SR: Fusing ¹H and ²³Na | Jupyter | 1–2 hr | Optional | Co-registration, multi-channel input, guided U-Net | 🚧 Coming soon — [contribute!](../CONTRIBUTING.md) |
| 07 | Evaluating SR Quality: PSNR, SSIM, and Beyond | Jupyter | 1 hr | No | PSNR, SSIM, NRMSE, perceptual loss, visual evaluation | 🚧 Coming soon — [contribute!](../CONTRIBUTING.md) |
| 08 | Hyperpolarized ¹³C Reconstruction Pipeline | Jupyter | 2 hr | Recommended | Signal model, CS reconstruction, SR post-processing | 🚧 Coming soon — [contribute!](../CONTRIBUTING.md) |
| 09 | ¹⁹F SR for Cell Tracking | Jupyter | 1–2 hr | Recommended | 3D U-Net, cell detection metrics, ¹H overlay visualization | 🚧 Coming soon — [contribute!](../CONTRIBUTING.md) |

---

## Advanced Tutorials

These tutorials assume experience with MRI reconstruction and deep learning.

| # | Title | Format | Runtime | GPU | Topics | Status |
|---|-------|--------|---------|-----|--------|--------|
| 10 | Algorithm Unrolling for ²³Na k-Space Reconstruction | Jupyter | 3–5 hr | Required | ADMM unrolling, learned regularization, k-space data fidelity | 🚧 Coming soon — [contribute!](../CONTRIBUTING.md) |
| 11 | Diffusion Model SR for X-Nuclei | Jupyter | 4–8 hr | Required | Score-based DDPM, conditioning on LR image, sampling | 🚧 Coming soon — [contribute!](../CONTRIBUTING.md) |
| 12 | Physics-Informed SR with Bloch Constraints | Jupyter | 4–6 hr | Required | Bloch equation loss, quantitative map accuracy | 🚧 Coming soon — [contribute!](../CONTRIBUTING.md) |
| 13 | [Running Benchmarks on Your Own Data](13_benchmarking.md) | Markdown | 1 hr | Optional | Benchmark setup, fair comparison checklist, reporting | ✅ Available |
| 14 | Multi-Site Generalization Study | Jupyter | 3 hr | Required | Domain shift, scanner normalization, leave-one-site-out eval | 🚧 Coming soon — [contribute!](../CONTRIBUTING.md) |

---

## External Resources

### ISMRM Educational Resources
- [ISMRM MR Academy](https://www.ismrm.org/mr-academy/) — Free online lectures covering MRI fundamentals through advanced reconstruction
- [ISMRM Reconstruction Challenge Data](https://sites.google.com/view/ismrm-2020-challenge/) — Benchmark datasets for MRI reconstruction

### University Courses
- [Stanford EE369B: Medical Image Reconstruction](https://web.stanford.edu/class/ee369b/) — Comprehensive graduate course; lecture notes freely available
- [MIT 6.S191: Introduction to Deep Learning](http://introtodeeplearning.com/) — Foundation DL course; covers CNNs, GANs, and sequence models

### Video Lectures
- [Introduction to Sodium MRI (ISMRM 2022)](https://www.ismrm.org/22/program/) — 90-minute educational session
- [Deep Learning for MRI Reconstruction (ESMRMB 2023)](https://www.esmrmb.org/) — Hands-on workshop recordings
- [Hyperpolarized ¹³C Metabolism Imaging (UCSF Hyperpolarized MRI TRC)](https://hyperpolarizedmri.ucsf.edu/educational-resources/) — Free educational videos

### Textbooks
- *Magnetic Resonance Imaging: Physical Principles and Sequence Design* (Brown, Cheng, Haacke et al.) — Comprehensive MRI physics reference
- *Deep Learning* (Goodfellow, Bengio, Courville) — Free online at deeplearningbook.org
- *MRI: The Basics* (Hashemi, Bradley, Lisanti) — Accessible clinical MRI introduction

---

## How to Run the Notebooks

### Option 1: Local Installation (Recommended)

```bash
# Clone the repository
git clone https://github.com/istiyakamin/awesome-x-nuclei-super-resolution.git
cd awesome-x-nuclei-super-resolution/tutorials

# Create a conda environment
conda create -n xnuclei-sr python=3.10
conda activate xnuclei-sr

# Install dependencies
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
pip install nibabel nilearn torchio torchmetrics matplotlib seaborn scikit-image sigpy

# Launch Jupyter
jupyter notebook
```

### Option 2: Google Colab

Each notebook has a "Open in Colab" badge at the top. Click it to run directly in your browser — no local installation required. GPU runtime is available for free (limited hours per day).

### Hardware Requirements

| Tutorial Level | CPU | GPU | RAM |
|---------------|-----|-----|-----|
| Beginner (01–04) | Any modern CPU | Not required | 4 GB |
| Intermediate (05–09) | 4+ cores | Optional (speeds up 5–10×) | 8 GB |
| Advanced (10–14) | 8+ cores | Required (≥ 8GB VRAM) | 16 GB |

### Data Setup

Tutorials 02–09 use the publicly available NYU ²³Na Brain Dataset and Cambridge ¹⁹F dataset. Download instructions are embedded in each notebook's first cell.

```python
# Automatic download in notebook (first cell)
import urllib.request, os

os.makedirs("data/sodium", exist_ok=True)
# Download link is provided within each notebook
```
