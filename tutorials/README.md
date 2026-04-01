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

| # | Title | Format | Runtime | Topics |
|---|-------|--------|---------|--------|
| 01 | [Physics of X-Nuclei MRI](01_physics_primer.md) | Markdown | 20 min read | NMR basics, gyromagnetic ratio, SNR, why SR matters |
| 02 | [Loading and Visualizing ²³Na Data](02_sodium_data_loading.ipynb) | Jupyter | 15 min | nibabel, NIfTI loading, slice visualization, histogram |
| 03 | [Classical SR Comparison](03_classical_sr_comparison.ipynb) | Jupyter | 30 min | Bicubic vs. guided bilateral vs. TV; PSNR/SSIM comparison |
| 04 | [Understanding the MRI Acquisition Model](04_acquisition_model.md) | Markdown | 25 min read | k-space, Fourier encoding, undersampling, noise model |

---

## Intermediate Tutorials

These tutorials assume Python proficiency and basic familiarity with PyTorch.

| # | Title | Format | Runtime | GPU | Topics |
|---|-------|--------|---------|-----|--------|
| 05 | [Training a U-Net for ²³Na SR](05_unet_training.ipynb) | Jupyter | 2–4 hr | Recommended | Data preparation, model, training loop, validation |
| 06 | [Guided SR: Fusing ¹H and ²³Na](06_guided_sr.ipynb) | Jupyter | 1–2 hr | Optional | Co-registration, multi-channel input, guided U-Net |
| 07 | [Evaluating SR Quality: PSNR, SSIM, and Beyond](07_evaluation_metrics.ipynb) | Jupyter | 1 hr | No | PSNR, SSIM, NRMSE, perceptual loss, visual evaluation |
| 08 | [Hyperpolarized ¹³C Reconstruction Pipeline](08_hp13c_pipeline.ipynb) | Jupyter | 2 hr | Recommended | Signal model, CS reconstruction, SR post-processing |
| 09 | [¹⁹F SR for Cell Tracking](09_fluorine_cell_tracking.ipynb) | Jupyter | 1–2 hr | Recommended | 3D U-Net, cell detection metrics, ¹H overlay visualization |

---

## Advanced Tutorials

These tutorials assume experience with MRI reconstruction and deep learning.

| # | Title | Format | Runtime | GPU | Topics |
|---|-------|--------|---------|-----|--------|
| 10 | [Algorithm Unrolling for ²³Na k-Space Reconstruction](10_unrolling.ipynb) | Jupyter | 3–5 hr | Required | ADMM unrolling, learned regularization, k-space data fidelity |
| 11 | [Diffusion Model SR for X-Nuclei](11_diffusion_sr.ipynb) | Jupyter | 4–8 hr | Required | Score-based DDPM, conditioning on LR image, sampling |
| 12 | [Physics-Informed SR with Bloch Constraints](12_pinn_sr.ipynb) | Jupyter | 4–6 hr | Required | Bloch equation loss, quantitative map accuracy |
| 13 | [Running Benchmarks on Your Own Data](13_benchmarking.md) | Markdown | 1 hr | Optional | Benchmark setup, fair comparison checklist, reporting |
| 14 | [Multi-Site Generalization Study](14_generalization.ipynb) | Jupyter | 3 hr | Required | Domain shift, scanner normalization, leave-one-site-out eval |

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
