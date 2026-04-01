# Tutorial 13: Running Benchmarks on Your Own Data

**Level:** Advanced | **Format:** Guide | **Time:** ~1 hour

---

This guide walks you through running the standardized X-nuclei SR benchmark on your own dataset, and preparing results for submission to [benchmarks/README.md](../benchmarks/README.md).

## Prerequisites

- Completed Tutorials 05–07 (training and evaluation basics)
- A trained SR model or a baseline method to evaluate
- Access to one of the benchmark datasets (or your own held-out test set)

---

## Step 1: Set Up the Benchmark Environment

```bash
git clone https://github.com/istiyakamin/awesome-x-nuclei-super-resolution.git
cd awesome-x-nuclei-super-resolution

pip install -r requirements.txt   # torch, nibabel, torchmetrics, scipy
```

---

## Step 2: Prepare Your Data

Follow the standard preprocessing protocol from [benchmarks/README.md](../benchmarks/README.md):

```python
import nibabel as nib
import numpy as np
from scipy.ndimage import gaussian_filter

def create_lr_from_hr(hr_path, scale_factor, output_path):
    """
    Simulate low-resolution acquisition by k-space truncation.
    This is the standard LR simulation used across all benchmarks.
    """
    img = nib.load(hr_path)
    hr = img.get_fdata().astype(np.float32)

    # Step 1: Normalize
    hr = (hr - hr.mean()) / (hr.std() + 1e-8)

    # Step 2: Blur (simulate PSF of lower-resolution acquisition)
    fwhm = scale_factor * np.array(img.header.get_zooms()[:3])
    sigma = fwhm / (2 * np.sqrt(2 * np.log(2)))
    blurred = gaussian_filter(hr, sigma=sigma)

    # Step 3: Downsample via k-space truncation (crop high frequencies)
    kspace = np.fft.fftn(blurred)
    kspace_shifted = np.fft.fftshift(kspace)
    crop = [s // scale_factor for s in hr.shape]
    center = [s // 2 for s in hr.shape]
    kspace_lr = kspace_shifted[
        center[0]-crop[0]//2 : center[0]+crop[0]//2,
        center[1]-crop[1]//2 : center[1]+crop[1]//2,
        center[2]-crop[2]//2 : center[2]+crop[2]//2
    ]
    lr = np.real(np.fft.ifftn(np.fft.ifftshift(kspace_lr)))

    nib.save(nib.Nifti1Image(lr, img.affine), output_path)
    return lr
```

---

## Step 3: Run Your Method

```python
import torch
from your_model import YourSRModel   # replace with your model

model = YourSRModel().cuda()
model.load_state_dict(torch.load("your_checkpoint.pth"))
model.eval()

# Run on each test subject
results = []
for subject in test_subjects:
    lr = load_and_normalize(subject["lr_path"])
    hr_gt = load_and_normalize(subject["hr_path"])

    with torch.no_grad():
        sr = model(lr.unsqueeze(0).cuda()).squeeze().cpu()

    metrics = evaluate_sr(sr, hr_gt)
    results.append(metrics)
    print(f"Subject {subject['id']}: PSNR={metrics['psnr']:.2f} SSIM={metrics['ssim']:.4f}")
```

---

## Step 4: Compute Summary Statistics

```python
import numpy as np

psnr_vals = [r['psnr'] for r in results]
ssim_vals = [r['ssim'] for r in results]
nrmse_vals = [r['nrmse'] for r in results]

print(f"PSNR:  {np.mean(psnr_vals):.1f} ± {np.std(psnr_vals):.1f} dB")
print(f"SSIM:  {np.mean(ssim_vals):.3f} ± {np.std(ssim_vals):.3f}")
print(f"NRMSE: {np.mean(nrmse_vals):.3f} ± {np.std(nrmse_vals):.3f}")
```

---

## Step 5: Fair Comparison Checklist

Before submitting results, verify:

- [ ] Used the exact test split from [benchmarks/README.md](../benchmarks/README.md)
- [ ] Preprocessing follows the standard protocol (Step 2 above)
- [ ] Hyperparameters were tuned on the **validation set only**; test set was never seen during development
- [ ] If method is stochastic (e.g., diffusion model): report mean over 3 random seeds
- [ ] Inference time measured on a single GPU (NVIDIA A100 or equivalent); state the GPU used
- [ ] All metrics include standard deviation over test subjects (not just mean)

---

## Step 6: Submit Your Results

Open a PR to [benchmarks/README.md](../benchmarks/README.md) with your row in this format:

```markdown
| YourMethodName | 2026 | 36.2 ± 0.9 | 0.895 ± 0.017 | 0.103 ± 0.011 | 12.4 | 2.3s | [Paper](URL) / [Code](URL) |
```

Include in the PR description:
- Dataset and scale factor
- GPU used for timing
- Whether results are from a published paper or preprint
