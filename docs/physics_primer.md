# Physics Primer for X-Nuclei MRI

> A concise, equation-light introduction to the physics behind X-nuclei MRI and why super-resolution matters.
> For deeper study, see the [textbooks listed in tutorials](../tutorials/README.md#external-resources).

---

## 1. Nuclear Magnetic Resonance (NMR) Basics

Any nucleus with a non-zero spin (I ≠ 0) behaves like a tiny magnet. When placed in an external magnetic field **B₀**, it precesses at a characteristic frequency:

```
ω₀ = γ · B₀
```

where **γ** is the **gyromagnetic ratio** — a nucleus-specific constant.

| Nucleus | Spin | γ (MHz/T) | Relative Sensitivity |
|---------|------|-----------|---------------------|
| ¹H | 1/2 | 42.58 | 1.000 |
| ¹⁹F | 1/2 | 40.08 | 0.834 |
| ³¹P | 1/2 | 17.25 | 0.066 |
| ²³Na | 3/2 | 11.27 | 0.093 |
| ¹³C | 1/2 | 10.71 | 0.017* |
| ²H | 1 | 6.54 | 0.010 |
| ⁷Li | 3/2 | 16.55 | 0.294 |
| ³⁵Cl | 3/2 | 4.17 | 0.004 |

*¹³C has 1.1% natural abundance, further reducing effective sensitivity. Hyperpolarization can increase this 10,000-fold.

**Key insight:** Lower γ means lower resonance frequency, smaller induced voltage, and weaker signal — all else being equal.

---

## 2. Signal and Noise in MRI

The SNR of an MRI image depends on:

```
SNR ∝ γ^(7/4) · B₀^(7/4) · C · √(N_avg · T_acq) · ΔV
```

where:
- **C** — nuclear concentration in tissue (mM)
- **N_avg** — number of signal averages
- **T_acq** — total acquisition time
- **ΔV** — voxel volume

### The X-Nuclei SNR Problem

For sodium at 3T compared to proton at 3T:
- γ ratio: (11.27/42.58)^(7/4) ≈ 0.055
- Concentration ratio: (40 mM / 88,000 mM) ≈ 0.00045

**Combined SNR factor: ~0.055 × 0.00045 ≈ 1/40,000**

To recover the same SNR as ¹H with a 1mm³ voxel, sodium would need either:
- A voxel ~34× larger (≈ 3.2mm isotropic), OR
- ~1,000,000× longer scan time

This is why clinical ²³Na images have 3–8mm voxels and why SR is critical.

---

## 3. Relaxation Times

After excitation by an RF pulse, the magnetization returns to equilibrium through two processes:

**T1 (Longitudinal relaxation):** Recovery of magnetization along B₀
- Determines how quickly you can repeat the pulse (repetition time TR)
- X-nuclei T1 values are often shorter than ¹H (good: faster repetition allowed)

**T2* (Transverse relaxation):** Decay of the detectable signal
- Shorter T2* → signal decays faster → must acquire quickly
- ²³Na T2* in brain: 15–30 ms
- ¹H T2* in brain: 30–80 ms

**Quadrupolar relaxation (nuclei with spin > ½):**
Nuclei like ²³Na (I = 3/2) interact with electric field gradients in tissue, causing biexponential T2 decay. This means 60% of the signal decays very rapidly (T2_short ≈ 0.5–3 ms) — it is nearly invisible to standard sequences. Specialized ultrashort TE (UTE) or density-adapted radial sequences are required.

---

## 4. k-Space and Image Formation

MRI does not directly image space — it measures the **Fourier transform** of the spin density:

```
k-space signal:  s(k) = ∫ ρ(r) · e^(-i2π k·r) dr

Reconstructed image:  ρ(r) = FT⁻¹{ s(k) }
```

**Resolution is determined by how far k-space is sampled:**
- To achieve resolution Δx, you must sample k-space out to |k| = 1/(2Δx)
- More k-space lines = higher resolution = longer scan time

**This is the direct link to SR:** low-resolution acquisitions sample a small region of k-space. SR methods (especially CS) can be seen as intelligently extrapolating the missing high-frequency k-space content.

---

## 5. Common X-Nuclei Pulse Sequences

| Sequence | Used For | Key Feature |
|----------|----------|-------------|
| **Density-adapted radial (DA-3D-RAD)** | ²³Na | Oversamples k-space center; robust to T2* decay |
| **Twisted projection imaging (TPI)** | ²³Na | Variable density spiral; good SNR efficiency |
| **MRSI (Chemical Shift Imaging)** | ³¹P, ¹³C | Spectrally resolved; provides metabolite maps |
| **EPSI (Echo Planar SI)** | ¹³C (HP) | Fast spectroscopic imaging for dynamic HP ¹³C |
| **Radial UTE** | ¹⁹F | Very short TE; captures fast-decaying signals |
| **ISIS** | ³¹P brain | Localized spectroscopy; depth-selective excitation |

---

## 6. Why Co-Registered ¹H is Powerful

Every clinical MRI acquisition includes high-resolution ¹H anatomical imaging. This is essentially a "free" high-resolution structural prior for your X-nuclei SR:

```
¹H image (0.5–1mm):  [detailed brain anatomy, white matter, gray matter, CSF]
²³Na image (3–4mm):  [coarse sodium distribution, tissue-level contrast only]

Guided SR:  use ¹H edge map to constrain where ²³Na boundaries can be
```

The key assumption: **tissue boundaries are shared** across imaging modalities (both are from the same patient at the same time). This assumption holds well for brain and is reasonable for most other organs.

---

## 7. From Physics to Super-Resolution

Putting it all together — SR in X-nuclei MRI targets the following problem:

```
Observation model:
    y = A · x + n

    y: measured (low-resolution or undersampled) k-space data
    A: MRI encoding operator (Fourier transform × coil sensitivities × k-space mask)
    x: unknown high-resolution image (what we want)
    n: thermal noise (Gaussian)

SR goal: recover x from y, using prior knowledge about x
```

Different methods differ in how they encode "prior knowledge":
- **TV:** x has sparse gradients
- **Wavelet CS:** x is sparse in the wavelet domain
- **Dictionary:** x patches lie on a sparse manifold of learned atoms
- **CNN/U-Net:** x looks like high-resolution MRI (learned from training data)
- **PINN:** x satisfies Bloch equations and known tissue parameters
- **Guided SR:** x has boundaries aligned with the ¹H image

Understanding this unified framework helps you choose the right method for your application.
