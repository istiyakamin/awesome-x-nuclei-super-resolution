# Getting Started with X-Nuclei MRI Super-Resolution

Welcome! This guide is written for newcomers — whether you are a physicist discovering deep learning, or a machine learning engineer encountering MRI for the first time.

---

## What is MRI?

Magnetic Resonance Imaging (MRI) is a medical imaging technique that exploits the magnetic properties of atomic nuclei. When placed in a strong magnetic field, certain nuclei can be made to resonate and emit radio-frequency signals that encode spatial information about their location and chemical environment in the body.

The most commonly imaged nucleus is **proton** (¹H), because:
- Hydrogen is the most abundant atom in the human body (water, fat)
- It has a high gyromagnetic ratio → strong signal
- Clinical ¹H MRI is fast, safe, and high-resolution

---

## What are X-Nuclei?

"X-nuclei" refers to all NMR-active nuclei *other than* proton. Key examples:

```
²³Na  (Sodium)     → tissue viability, cell integrity
³¹P   (Phosphorus) → energy metabolism (ATP, PCr)
¹³C   (Carbon-13)  → metabolism (hyperpolarized)
¹⁹F   (Fluorine)   → cell tracking, drug delivery
⁷Li   (Lithium)    → neuropsychiatry
³⁵Cl  (Chlorine)   → ion transport
²H    (Deuterium)  → metabolic imaging
```

---

## Why is X-Nuclei MRI Hard?

Three fundamental challenges make X-nuclei MRI inherently lower quality than ¹H:

### 1. Low Gyromagnetic Ratio
The gyromagnetic ratio γ determines how strongly a nucleus responds to a magnetic field. Sodium's γ is only ~26% that of proton — meaning the signal from ²³Na is intrinsically weaker.

### 2. Low Biological Concentration
- Blood sodium concentration: ~140 mM
- Brain tissue sodium: ~40–50 mM
- Compare to water proton concentration: ~88,000 mM

Fewer spins → weaker signal.

### 3. Quadrupolar Relaxation (for nuclei with spin > ½)
²³Na has spin I = 3/2. This causes rapid signal decay (T2* of ~15–30 ms in tissue vs. ~30–80 ms for ¹H), requiring ultrashort echo times and specialized pulse sequences.

### The Net Result

X-nuclei images are acquired at coarse resolution (3–10 mm voxels) compared to ¹H (0.5–1 mm). **Super-resolution is essential for clinical translation.**

---

## What is Super-Resolution in This Context?

Super-resolution (SR) in X-nuclei MRI means computationally recovering fine spatial detail from low-resolution acquisitions. There are two approaches:

**1. Acquisition-side SR (Compressed Sensing)**
Acquire a sparse subset of k-space at high nominal resolution. Reconstruct the full high-resolution image by exploiting signal sparsity. This is "true" SR — you never acquire the missing k-space lines.

**2. Post-processing SR (Deep Learning / Classical)**
Start with a low-resolution reconstructed image. Apply a learned or model-based algorithm to upsample it to higher resolution. This is faster and applicable to retrospective data.

---

## The Typical Workflow

```
Raw Scanner Data (k-space)
        │
        ▼
Standard Reconstruction (FFT + coil combination)
        │
        ▼
Low-Resolution X-Nuclei Image  ←──── Co-registered ¹H Image
        │                                    │
        └──────────────┬──────────────────────┘
                       ▼
              SR Algorithm (your work)
                       │
                       ▼
        High-Resolution X-Nuclei Image
                       │
                       ▼
        Clinical Analysis (e.g., tumor sodium, ATP maps)
```

---

## Key Terminology

| Term | Meaning |
|------|---------|
| **k-space** | The raw Fourier-domain data acquired by the MRI scanner |
| **SNR** | Signal-to-Noise Ratio — higher is better |
| **Voxel** | Volume element — the 3D equivalent of a pixel |
| **Resolution** | Size of each voxel; smaller voxel = higher resolution |
| **T1, T2, T2*** | MRI relaxation time constants that affect image contrast and acquisition speed |
| **Gyromagnetic ratio (γ)** | Nucleus-specific constant relating magnetic field to resonance frequency |
| **Compressed Sensing (CS)** | Reconstruction from incomplete (undersampled) k-space data |
| **Guided SR** | SR that uses a co-registered high-resolution ¹H image as a prior |
| **PSNR / SSIM** | Standard image quality metrics (higher is better) |
| **DNP** | Dynamic Nuclear Polarization — technique to hyperpolarize ¹³C for metabolic imaging |

---

## Your First Steps

1. **Read the physics primer** → [docs/physics_primer.md](physics_primer.md)
2. **Load a ²³Na dataset** → [tutorials/02_sodium_data_loading.ipynb](../tutorials/02_sodium_data_loading.ipynb)
3. **Run your first SR baseline** → [tutorials/03_classical_sr_comparison.ipynb](../tutorials/03_classical_sr_comparison.ipynb)
4. **Train your first deep SR model** → [tutorials/05_unet_training.ipynb](../tutorials/05_unet_training.ipynb)
5. **Compare to the benchmark** → [benchmarks/README.md](../benchmarks/README.md)

---

## Getting Help

- Open a [GitHub Discussion](https://github.com/istiyakamin/awesome-x-nuclei-super-resolution/discussions) for any questions
- Check the [Glossary](glossary.md) for unfamiliar terms
- Browse the [papers](../papers/README.md) for the scientific context behind any method
