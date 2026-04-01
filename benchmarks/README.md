# Benchmarks

> Standardized evaluation tables for X-nuclei MRI super-resolution.
>
> **To submit results:** Run your method on the specified dataset and split, then open a PR adding a row to the relevant table. See [Submitting New Results](#submitting-new-results) for the exact format and requirements.

---

## Table of Contents

- [Evaluation Protocol](#evaluation-protocol)
- [²³Na Brain SR Benchmark](#²³na-brain-sr-benchmark)
- [¹³C Pyruvate SR Benchmark](#¹³c-pyruvate-sr-benchmark)
- [¹⁹F Cell Tracking SR Benchmark](#¹⁹f-cell-tracking-sr-benchmark)
- [³¹P Muscle SR Benchmark](#³¹p-muscle-sr-benchmark)
- [Multi-Nucleus SR Benchmark](#multi-nucleus-sr-benchmark)
- [Metrics Reference](#metrics-reference)
- [Submitting New Results](#submitting-new-results)

---

## Evaluation Protocol

To ensure fair comparison across methods, all benchmarks follow this protocol:

### Data Splits
All datasets are split deterministically (no random seeds needed):
- 70% training / 10% validation / 20% test
- Subject-level splits (no slice-level leakage)
- Test set is held out — do not tune hyperparameters on it

### Preprocessing
```
1. Brain masking (FSL BET or equivalent)
2. ¹H/X-nuclei co-registration (ANTs SyN)
3. Intensity normalization: z-score per subject
4. Simulated LR: Gaussian blur (FWHM = native_res × scale_factor) + k-space truncation
5. Patch size: 64×64 (2D) or 32×32×32 (3D)
```

### Metrics Computed
- **PSNR** (dB) — Peak Signal-to-Noise Ratio, higher is better
- **SSIM** — Structural Similarity Index (0–1), higher is better
- **NRMSE** — Normalized Root Mean Squared Error, lower is better
- **Inference time** — median over test set; state the GPU used

### Reporting Requirements
When adding results, you must provide:
- Exact dataset version and split used
- Scale factor tested
- All metrics with mean ± std over test subjects
- Number of model parameters
- Link to code or paper

---

## ²³Na Brain SR Benchmark

**Dataset:** [OpenNeuro ds003029](https://openneuro.org/datasets/ds003029) (n=12; 8 train / 2 val / 2 test)
**Preprocessing:** Standard protocol above
**Evaluation:** 3D volume-level metrics, brain mask applied

### 4× Super-Resolution

| Method | Year | PSNR (dB) ↑ | SSIM ↑ | NRMSE ↓ | Params (M) | Inference | Code |
|--------|------|------------|--------|---------|------------|-----------|------|
| *No results yet — be the first to submit!* | | | | | | | |

### 2× Super-Resolution

| Method | Year | PSNR (dB) ↑ | SSIM ↑ | NRMSE ↓ | Code |
|--------|------|------------|--------|---------|------|
| *No results yet — be the first to submit!* | | | | | |

---

## ¹³C Pyruvate SR Benchmark

**Dataset:** To be confirmed — suggest a dataset by [opening an issue](https://github.com/istiyakamin/awesome-x-nuclei-super-resolution/issues/new)
**Special metric:** Pyruvate/Lactate (Pyr/Lac) ratio error — key metabolic biomarker accuracy

### 2× Super-Resolution

| Method | Year | PSNR (dB) ↑ | SSIM ↑ | Pyr/Lac Error ↓ | Code |
|--------|------|------------|--------|-----------------|------|
| *No results yet — be the first to submit!* | | | | | |

> **Note on Pyr/Lac Error:** Computed as mean absolute percentage error of the pyruvate/lactate ratio in tumor ROIs. For clinical applications, this is more important than PSNR.

---

## ¹⁹F Cell Tracking SR Benchmark

**Dataset:** To be confirmed — suggest a dataset by [opening an issue](https://github.com/istiyakamin/awesome-x-nuclei-super-resolution/issues/new)
**Special metric:** Detection Recall@SNR5 — fraction of cells detected at SNR threshold of 5

### 8× Super-Resolution

| Method | Year | PSNR (dB) ↑ | SSIM ↑ | Detection Recall@SNR5 ↑ | Code |
|--------|------|------------|--------|------------------------|------|
| *No results yet — be the first to submit!* | | | | | |

---

## ³¹P Muscle SR Benchmark

**Dataset:** To be confirmed — suggest a dataset by [opening an issue](https://github.com/istiyakamin/awesome-x-nuclei-super-resolution/issues/new)
**Special metric:** PCr/ATP ratio error

### 2× Super-Resolution

| Method | Year | PSNR (dB) ↑ | SSIM ↑ | PCr/ATP Error ↓ | Code |
|--------|------|------------|--------|----------------|------|
| *No results yet — be the first to submit!* | | | | | |

---

## Multi-Nucleus SR Benchmark

**Dataset:** To be confirmed
**Task:** SR across multiple nuclei simultaneously using a single model

| Method | ²³Na PSNR ↑ | ²³Na SSIM ↑ | ³¹P PSNR ↑ | ³¹P SSIM ↑ | Params (M) | Code |
|--------|------------|------------|------------|------------|------------|------|
| *No results yet — be the first to submit!* | | | | | | |

---

## Metrics Reference

| Metric | Range | Better | Notes |
|--------|-------|--------|-------|
| **PSNR** (dB) | 0–∞ | Higher | 20·log₁₀(MAX/RMSE); sensitive to global intensity |
| **SSIM** | 0–1 | Higher | Structural + luminance + contrast similarity |
| **NRMSE** | 0–∞ | Lower | RMSE / mean(HR); scale-invariant |
| **LPIPS** | 0–∞ | Lower | VGG perceptual distance; correlates with human judgement |
| **Metabolite ratio error** | 0–∞ | Lower | |ratio_SR − ratio_HR| / ratio_HR; clinically most important |
| **Detection Recall@SNR5** | 0–1 | Higher | For ¹⁹F cell tracking only |

### Computing Metrics

```python
from torchmetrics.image import PeakSignalNoiseRatio, StructuralSimilarityIndexMeasure
import torch

psnr_fn = PeakSignalNoiseRatio(data_range=1.0)
ssim_fn = StructuralSimilarityIndexMeasure(data_range=1.0)

def evaluate_sr(pred, target):
    """
    pred, target: torch.Tensor [B, 1, H, W] or [B, 1, D, H, W], normalized to [0, 1]
    """
    return {
        'psnr':  psnr_fn(pred, target).item(),
        'ssim':  ssim_fn(pred, target).item(),
        'nrmse': (torch.sqrt(((pred - target)**2).mean()) / target.mean()).item(),
    }
```

---

## Submitting New Results

To add your results, open a PR editing this file. Add a row in the format:

```markdown
| YourMethod | YEAR | XX.X ± X.X | 0.XXX ± 0.XXX | 0.XXX ± 0.XXX | X.X | Xs (GPU model) | [Paper](URL) / [Code](URL) |
```

**Requirements:**
- [ ] Results are on the exact test split specified for the benchmark
- [ ] All metrics reported with mean ± std over test subjects
- [ ] Code or paper link provided so results can be independently reproduced
- [ ] Preprocessing follows the standard protocol in this document
- [ ] If stochastic (e.g., diffusion model): report mean over 3 random seeds

Report mean ± std honestly. Do not cherry-pick the best run.
