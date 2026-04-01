# Awesome Super-Resolution for X-Nuclei MRI

> **A curated, community-driven resource for super-resolution reconstruction in X-nuclei MRI (²³Na, ¹³C, ³¹P, ¹⁹F, ⁷Li, ³⁵Cl).**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Contributors](https://img.shields.io/github/contributors/istiyakamin/awesome-x-nuclei-super-resolution)](https://github.com/istiyakamin/awesome-x-nuclei-super-resolution/graphs/contributors)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)
[![Last Updated](https://img.shields.io/badge/last%20updated-April%202026-blue)](https://github.com/istiyakamin/awesome-x-nuclei-super-resolution)

---

X-nuclei MRI is a frontier imaging modality that probes tissue biochemistry beyond conventional proton (¹H) imaging. Because X-nuclei suffer from inherently low SNR, sparse spatial sampling, and long acquisition times, **super-resolution (SR) reconstruction** is a critical enabling technology for clinical translation. This repository brings together papers, datasets, methods, code, tutorials, and benchmarks into one canonical, community-maintained home.

---

## 🙌 We Want Your Contributions!

This repo grows through community effort. You can help by:

| What | How |
|------|-----|
| 📄 Adding a paper | Open a PR with an entry in [papers/README.md](papers/README.md) |
| 📊 Adding a dataset | Open a PR with an entry in [datasets/README.md](datasets/README.md) |
| 🧠 Documenting a method | Open a PR with an entry in [methods/README.md](methods/README.md) |
| 💻 Sharing code | Open a PR with an entry in [code/README.md](code/README.md) |
| 📘 Writing a tutorial | Open a PR with an entry in [tutorials/README.md](tutorials/README.md) |
| 🐛 Fixing a broken link | Open an issue or PR |

**First time contributing?** See the [Beginner Roadmap](#-beginner-roadmap) below or pick a [good-first-issue](https://github.com/istiyakamin/awesome-x-nuclei-super-resolution/labels/good-first-issue).

---

## Table of Contents

- [Background](#-background)
- [Beginner Roadmap](#-beginner-roadmap)
- [Papers](#-papers)
  - [Survey & Review](#survey--review)
  - [Sodium (²³Na) Super-Resolution](#sodium-²³na-super-resolution)
  - [Phosphorus (³¹P) Super-Resolution](#phosphorus-³¹p-super-resolution)
  - [Carbon-13 (¹³C) Super-Resolution](#carbon-13-¹³c-super-resolution)
  - [Fluorine-19 (¹⁹F) Super-Resolution](#fluorine-19-¹⁹f-super-resolution)
  - [Multi-Nuclei & General Approaches](#multi-nuclei--general-approaches)
  - [Guided / Joint Reconstruction](#guided--joint-reconstruction)
  - [Deep Learning Foundations for MRI SR](#deep-learning-foundations-for-mri-sr)
- [Datasets](#-datasets)
- [Methods](#-methods)
- [Code & Implementations](#-code--implementations)
- [Tutorials](#-tutorials)
- [Benchmarks](#-benchmarks)
- [Talks & Lectures](#-talks--lectures)
- [Community & Events](#-community--events)
- [How to Contribute](#-how-to-contribute)
- [License](#-license)

---

## 🧬 Background

### What are X-Nuclei?

In MRI, "X-nuclei" (also called "heteronuclei" or "non-proton nuclei") refers to any NMR-active nucleus other than ¹H. Clinically relevant examples:

| Nucleus | Symbol | Relative Sensitivity | Key Application |
|---------|--------|---------------------|-----------------|
| Sodium | ²³Na | 9.3% | Tissue viability, oncology, neurology |
| Phosphorus | ³¹P | 6.6% | Energy metabolism (ATP), muscle disease |
| Carbon-13 | ¹³C | 0.017% (1.1% natural abundance) | Hyperpolarized metabolic imaging |
| Fluorine-19 | ¹⁹F | 83% | Cell tracking, drug delivery, inflammation |
| Lithium | ⁷Li | 29.4% | Neuropsychiatry, lithium therapy monitoring |
| Chlorine | ³⁵Cl | 0.36% | Ion transport, tissue osmolarity |
| Deuterium | ²H | 0.96% | Glucose metabolism (DMRI) |
| Potassium | ³⁹K | 0.051% | Cardiac electrophysiology |

### Why Super-Resolution?

X-nuclei imaging faces three fundamental SNR challenges:
1. **Low gyromagnetic ratio** → weaker signal per unit field
2. **Low biological concentration** → fewer spins to excite
3. **Low natural abundance** (especially ¹³C) → fewer signal-contributing nuclei

These constraints force a tradeoff: accept coarse spatial resolution or accept prohibitively long scan times. Super-resolution methods break this tradeoff by computationally recovering fine spatial detail from undersampled or low-resolution acquisitions.

---

## 🌱 Beginner Roadmap

New to X-nuclei MRI or super-resolution? Follow this path:

```
Step 1 — Understand the Physics
  └─ Read: "Introduction to X-Nuclei MRI" in docs/getting_started.md
  └─ Watch: ISMRM Educational Talks (see Talks & Lectures section)

Step 2 — Learn Super-Resolution Basics
  └─ Read: Survey papers (Papers → Survey & Review)
  └─ Code: Run the starter notebook in tutorials/

Step 3 — Pick a Nucleus of Interest
  └─ Browse the nucleus-specific paper sections
  └─ Find a corresponding dataset in datasets/

Step 4 — Implement a Baseline
  └─ Start from code/ implementations
  └─ Compare against benchmarks/

Step 5 — Contribute Back!
  └─ Add a paper, fix a link, or document a method
  └─ See CONTRIBUTING.md for exact steps
```

**Recommended starter resources:**
- [Getting Started Guide](docs/getting_started.md)
- [Glossary of Key Terms](docs/glossary.md)
- [Physics Primer for X-Nuclei MRI](docs/physics_primer.md)

---

## 📄 Papers

> Full annotated catalog: **[papers/README.md](papers/README.md)**
>
> Format: `- [Title](URL) (Year, Venue) — One-sentence insight. \`[nucleus]\` \`[method-type]\``

### Survey & Review

> No verified entries yet — [add a survey paper](papers/README.md) via PR!

### Sodium (²³Na) Super-Resolution

> No entries yet — [add a ²³Na SR paper](papers/README.md) via PR!

### Phosphorus (³¹P) Super-Resolution

> No entries yet — [add a ³¹P SR paper](papers/README.md) via PR!

### Carbon-13 (¹³C) Super-Resolution

> No entries yet — [add a ¹³C SR paper](papers/README.md) via PR!

### Fluorine-19 (¹⁹F) Super-Resolution

> No entries yet — [add a ¹⁹F SR paper](papers/README.md) via PR!

### Multi-Nuclei & General Approaches

> No entries yet — [add a paper](papers/README.md) via PR!

### Guided / Joint Reconstruction

> No entries yet — [add a paper](papers/README.md) via PR!

### Deep Learning Foundations for MRI SR

- [SRCNN: Learning a Deep Convolutional Network for Image Super-Resolution](https://doi.org/10.1109/TPAMI.2015.2439281) (2016, IEEE TPAMI) — Seminal SRCNN paper; foundational architecture adopted in many MRI SR works. `[foundations]` `[CNN]`

- [Photo-Realistic Single Image Super-Resolution Using a GAN](https://arxiv.org/abs/1609.04802) (2017, CVPR) — SRGAN; perceptual loss + adversarial training; widely adapted for medical image SR. `[foundations]` `[GAN]`

- [MRI Super-Resolution with GAN and 3D Multi-Level DenseNet](https://arxiv.org/abs/2003.01217) (2020, arXiv) — 3D dense GAN for brain MRI SR; directly applicable to X-nuclei volumetric reconstructions. `[foundations]` `[GAN]` `[3D]`

---

## 📊 Datasets

> Full catalog with download links and usage notes: **[datasets/README.md](datasets/README.md)**

| Dataset | Nucleus | Scanner | Resolution | N | Access | Notes |
|---------|---------|---------|------------|---|--------|-------|
| [OpenNeuro ds003029](https://openneuro.org/datasets/ds003029) | ²³Na | 7T | 2mm iso | 12 | Public | BIDS formatted |

> Know a dataset that belongs here? [Add it via PR](datasets/README.md)!

---

## 🧠 Methods

> Full explanations with diagrams and pseudocode: **[methods/README.md](methods/README.md)**

### Classical Methods

| Method | Key Idea | Pros | Cons |
|--------|----------|------|------|
| **Bicubic Interpolation** | Polynomial upsampling | Fast, no training | Blurs edges |
| **TV Regularization** | Sparse gradient prior | Preserves edges | Over-smoothing |
| **Guided Bilateral Filter** | Edge-preserving filter with ¹H guide | Simple, fast | Limited resolution gain |
| **Compressed Sensing** | Sparsity-constrained reconstruction | Physics-grounded | Slow iterative solve |
| **Dictionary Learning** | Sparse coding over learned atoms | Good SR quality | Slow inference |

### Deep Learning Methods

| Method | Architecture | Nucleus | Year |
|--------|-------------|---------|------|
| **SRCNN-Na** | 3-layer CNN | ²³Na | 2021 |
| **ResNet-SR** | Residual blocks | ³¹P | 2022 |
| **Guided U-Net** | U-Net + ¹H side input | ²³Na, ¹⁹F | 2022 |
| **HyperSR-GAN** | GAN with metabolic loss | ¹³C | 2021 |
| **Diffusion-SR** | Score-based DDPM | Multi-nuclei | 2023 |
| **PINN-SR** | Physics-informed NN | Multi-nuclei | 2023 |

---

## 💻 Code & Implementations

> Full listings with install instructions: **[code/README.md](code/README.md)**

No implementations listed yet — [add yours via PR](code/README.md)!

**Verified toolboxes available now:** [SigPy](https://github.com/mikgroup/sigpy) · [BART](https://mrirecon.github.io/bart/) · [FastMRI](https://github.com/facebookresearch/fastMRI) · [torchio](https://github.com/fepegar/torchio)

---

## 📘 Tutorials

> Step-by-step notebooks and guides: **[tutorials/README.md](tutorials/README.md)**

| Tutorial | Level | Nucleus | Format |
|----------|-------|---------|--------|
| [Physics of X-Nuclei MRI](tutorials/01_physics_primer.md) | Beginner | All | Markdown |
| [Running Benchmarks on Your Own Data](tutorials/13_benchmarking.md) | Advanced | All | Markdown |

> More tutorials coming — [contribute one](tutorials/README.md)!

---

## 🧪 Benchmarks

> Standardized evaluation tables: **[benchmarks/README.md](benchmarks/README.md)**

No benchmark results submitted yet. The evaluation protocol and table formats are ready — [submit your results via PR](benchmarks/README.md)!

---

## 🎤 Talks & Lectures

- [ISMRM 2023 Educational Session: X-Nuclei MRI](https://www.ismrm.org/23/program/) — Introductory sessions on ²³Na, ³¹P, ¹³C imaging fundamentals and reconstruction.
- [ISMRM 2022: Deep Learning for Hyperpolarized ¹³C](https://www.ismrm.org/22/program/) — Workshop covering DL reconstruction for metabolic imaging.
- [ESMRMB 2023: Non-Proton MRI Workshop](https://www.esmrmb.org/) — European perspective on X-nuclei acquisition and reconstruction.
- [Stanford EE369B: Medical Image Reconstruction](https://web.stanford.edu/class/ee369b/) — Graduate course covering CS, parallel imaging, and DL reconstruction; highly relevant foundational material.

---

## 🤝 Community & Events

- **ISMRM Study Group: Sodium & X-Nuclei MRI** — Annual focused sessions at ISMRM. [Join here](https://www.ismrm.org/study-groups/)
- **Hyperpolarized MRI Technology Resource Center** — NIH-funded center at UCSF; provides ¹³C datasets and educational resources. [Website](https://hyperpolarizedmri.ucsf.edu/)
- **GitHub Discussions** — Use the [Discussions tab](https://github.com/istiyakamin/awesome-x-nuclei-super-resolution/discussions) for questions, paper recommendations, and collaboration.

---

## 🤝 How to Contribute

We welcome contributions of all sizes. See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide.

**Quick contribution flow:**

```bash
# 1. Fork and clone
git clone https://github.com/YOUR-USERNAME/awesome-x-nuclei-super-resolution.git
cd awesome-x-nuclei-super-resolution

# 2. Create a branch
git checkout -b add/paper-sodium-sr-2024

# 3. Edit the relevant file (e.g., papers/README.md)
# Use the format: - [Title](URL) (Year, Venue) — Description. `[nucleus]` `[method-type]`

# 4. Push and open a Pull Request against istiyakamin/awesome-x-nuclei-super-resolution
git push origin add/paper-sodium-sr-2024
```

**Good First Issues:**
- [ ] Add a missing 2024 paper in any nucleus category
- [ ] Fix a broken link
- [ ] Add a dataset entry with full metadata
- [ ] Write or translate a beginner tutorial
- [ ] Improve the glossary in [docs/glossary.md](docs/glossary.md)

---

## 📜 License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

This list is released under [CC0 1.0 Universal](LICENSE) — you can copy, modify, and distribute it freely, even for commercial purposes, without asking permission.

---

> **Maintained with care by the X-nuclei MRI community.**
> If this repository helped your research, consider starring it ⭐ and sharing it with a colleague.
