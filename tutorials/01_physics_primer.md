# Tutorial 01: Physics of X-Nuclei MRI

**Level:** Beginner | **Format:** Reading | **Time:** ~20 minutes

---

This tutorial is a reading companion to [docs/physics_primer.md](../docs/physics_primer.md). Work through it in order — it gives you the conceptual foundation for all subsequent tutorials.

## Learning Objectives

By the end of this tutorial you will be able to:

1. Explain why X-nuclei MRI has lower SNR than ¹H MRI
2. Describe the effect of voxel size on SNR and resolution
3. Understand what k-space is and how it relates to image resolution
4. Explain why a co-registered ¹H image is useful for SR
5. State the forward imaging model that SR algorithms aim to invert

## Outline

1. [What makes a nucleus MRI-visible?](../docs/physics_primer.md#1-nuclear-magnetic-resonance-nmr-basics)
2. [Why is X-nuclei SNR so low?](../docs/physics_primer.md#2-signal-and-noise-in-mri)
3. [What are T1, T2, T2*?](../docs/physics_primer.md#3-relaxation-times)
4. [What is k-space?](../docs/physics_primer.md#4-k-space-and-image-formation)
5. [How does a typical X-nuclei scan look?](../docs/physics_primer.md#5-common-x-nuclei-pulse-sequences)
6. [Why use ¹H as a guide?](../docs/physics_primer.md#6-why-co-registered-¹h-is-powerful)
7. [The unified SR problem](../docs/physics_primer.md#7-from-physics-to-super-resolution)

## Self-Check Questions

After reading the physics primer, try to answer these:

1. Sodium (²³Na) has γ = 11.27 MHz/T and proton has γ = 42.58 MHz/T. How much weaker is the raw MRI signal from sodium relative to proton (ignoring concentration)?

2. If you double the voxel size (e.g., from 2mm to 4mm isotropic), by approximately how much does the SNR increase?
   *(Hint: SNR ∝ ΔV = voxel volume)*

3. What does it mean for an image to be "sparse in the wavelet domain"? Why might this be true for MRI?

4. What is the key assumption behind guided SR using ¹H anatomical images? When might this assumption break down?

## Answers

<details>
<summary>Click to reveal answers</summary>

**Q1:** Signal ∝ γ^(7/4). Ratio = (11.27/42.58)^(7/4) ≈ 0.055 — so about 5.5% of the proton signal, before accounting for concentration.

**Q2:** Voxel volume increases 2³ = 8× → SNR increases ~√8 ≈ 2.8×.

**Q3:** Wavelet coefficients of a natural image have most of their energy concentrated in a few large coefficients (coarse scales) with many near-zero fine-scale coefficients. MRI images of anatomy are smooth within regions and have sparse edges — this matches wavelet sparsity.

**Q4:** Tissue boundaries are co-located in ¹H and X-nuclei images. This can break down in pathology (tumors may disrupt normal ¹H/²³Na correlation), in moving organs (heart, lungs), or with misregistration.

</details>

## Next Tutorial

→ [Tutorial 02: Loading and Visualizing ²³Na Data](02_sodium_data_loading.ipynb)
