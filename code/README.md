# Code & Implementations

> Open-source implementations of X-nuclei MRI super-resolution methods.
>
> To add a repository, see [CONTRIBUTING.md](../CONTRIBUTING.md#-add-or-update-code).
> All listed repositories must be publicly accessible. Prefer PyTorch implementations.

---

## Table of Contents

- [X-Nuclei SR Implementations](#x-nuclei-sr-implementations)
- [Toolboxes & Frameworks](#toolboxes--frameworks)
- [Utilities & Data Processing](#utilities--data-processing)
- [Starter Templates](#starter-templates)

---

## X-Nuclei SR Implementations

> No implementations listed yet. Know a public repo for X-nuclei MRI SR?
> [Open a PR](../CONTRIBUTING.md#-add-or-update-code) to add it!
>
> **Format:**
> ```
> | [repo-name](https://github.com/...) | Method | Nucleus | Framework | Notes |
> ```

---

## Toolboxes & Frameworks

Verified general-purpose MRI reconstruction frameworks applicable to X-nuclei SR:

| Tool | Description | Language | Notes |
|------|-------------|----------|-------|
| [SigPy](https://github.com/mikgroup/sigpy) | MRI signal processing; CS reconstruction, SENSE, GRAPPA | Python / PyTorch | Excellent k-space support; widely used in ¹³C CS papers |
| [BART](https://mrirecon.github.io/bart/) | Berkeley Advanced Reconstruction Toolbox; CS and parallel imaging | C + Python bindings | Production-quality CLI; widely used for ²³Na CS |
| [MRzero](https://github.com/MRsimulator/MRzero) | End-to-end differentiable MRI simulator + reconstruction | PyTorch | Useful for physics-informed training data generation |
| [FastMRI](https://github.com/facebookresearch/fastMRI) | Facebook AI Research MRI reconstruction benchmark | PyTorch | ¹H focused but architecture zoo is applicable to X-nuclei |
| [torchio](https://github.com/fepegar/torchio) | Medical image I/O, augmentation, preprocessing | PyTorch | Essential for data loading; BIDS and NIfTI support |
| [SimpleITK](https://simpleitk.org/) | Image I/O, registration, and basic processing | Python / C++ | For co-registering ¹H and X-nuclei images (ANTs, elastix) |
| [mrpro](https://github.com/PTB-MR/mrpro) | MR data processing and reconstruction | PyTorch | Raw k-space support; good for X-nuclei recon pipelines |

---

## Utilities & Data Processing

| Tool | Purpose | Notes |
|------|---------|-------|
| [nibabel](https://nipy.org/nibabel/) | NIfTI / MINC / ANALYZE file I/O | Standard MRI file handling in Python |
| [nilearn](https://nilearn.github.io/) | Neuroimaging data manipulation and visualization | Co-registration, masking, brain parcellation |
| [suspect](https://github.com/openmrslab/suspect) | MR spectroscopy processing | Useful for ³¹P and ¹³C spectral data |
| [mrd-storage](https://github.com/ismrmrd/mrd-storage-server) | ISMRMRD format tools | Standard raw MRI format; most scanners support export |

---

## Starter Templates

### Minimal 2D Guided U-Net for X-Nuclei SR (PyTorch)

```python
import torch
import torch.nn as nn

class DoubleConv(nn.Module):
    def __init__(self, in_ch, out_ch):
        super().__init__()
        self.conv = nn.Sequential(
            nn.Conv2d(in_ch, out_ch, 3, padding=1),
            nn.InstanceNorm2d(out_ch),
            nn.ReLU(inplace=True),
            nn.Conv2d(out_ch, out_ch, 3, padding=1),
            nn.InstanceNorm2d(out_ch),
            nn.ReLU(inplace=True),
        )
    def forward(self, x):
        return self.conv(x)

class UNetSR(nn.Module):
    """Minimal U-Net for 2D X-nuclei super-resolution.

    Input:  [B, C_in, H, W]
            Set C_in=2 to use a co-registered ¹H image as a second channel (guided SR).
    Output: [B, 1, H*scale, W*scale]
    """
    def __init__(self, in_channels=1, scale_factor=4, base_features=32):
        super().__init__()
        f = base_features
        self.enc1 = DoubleConv(in_channels, f)
        self.enc2 = DoubleConv(f, f * 2)
        self.enc3 = DoubleConv(f * 2, f * 4)
        self.pool = nn.MaxPool2d(2)
        self.bottleneck = DoubleConv(f * 4, f * 8)
        self.up3 = nn.ConvTranspose2d(f * 8, f * 4, 2, stride=2)
        self.dec3 = DoubleConv(f * 8, f * 4)
        self.up2 = nn.ConvTranspose2d(f * 4, f * 2, 2, stride=2)
        self.dec2 = DoubleConv(f * 4, f * 2)
        self.up1 = nn.ConvTranspose2d(f * 2, f, 2, stride=2)
        self.dec1 = DoubleConv(f * 2, f)
        self.upsample = nn.Upsample(scale_factor=scale_factor, mode='bilinear', align_corners=False)
        self.head = nn.Conv2d(f, 1, 1)

    def forward(self, x):
        x_up = self.upsample(x[:, :1])          # bicubic init for residual shortcut
        inp  = self.upsample(x)
        e1 = self.enc1(inp)
        e2 = self.enc2(self.pool(e1))
        e3 = self.enc3(self.pool(e2))
        b  = self.bottleneck(self.pool(e3))
        d3 = self.dec3(torch.cat([self.up3(b),  e3], dim=1))
        d2 = self.dec2(torch.cat([self.up2(d3), e2], dim=1))
        d1 = self.dec1(torch.cat([self.up1(d2), e1], dim=1))
        return self.head(d1) + x_up             # residual learning


# --- Training loop skeleton ---
model     = UNetSR(in_channels=2, scale_factor=4).cuda()   # 2-ch: Na + ¹H guide
optimizer = torch.optim.Adam(model.parameters(), lr=1e-4)
criterion = nn.L1Loss()

for lr_na, hr_h1, hr_na in dataloader:
    lr_na, hr_h1, hr_na = lr_na.cuda(), hr_h1.cuda(), hr_na.cuda()
    pred = model(torch.cat([lr_na, hr_h1], dim=1))
    loss = criterion(pred, hr_na)
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()
```

### Evaluation Helper

```python
from torchmetrics.image import PeakSignalNoiseRatio, StructuralSimilarityIndexMeasure
import torch

psnr_fn = PeakSignalNoiseRatio(data_range=1.0)
ssim_fn = StructuralSimilarityIndexMeasure(data_range=1.0)

def normalize(x):
    return (x - x.min()) / (x.max() - x.min() + 1e-8)

def evaluate(pred, target):
    p, t = normalize(pred), normalize(target)
    return {
        'psnr':  psnr_fn(p, t).item(),
        'ssim':  ssim_fn(p, t).item(),
        'nrmse': (torch.sqrt(((p - t) ** 2).mean()) / t.mean()).item(),
    }
```

---

> Know of an implementation that should be listed here? See [CONTRIBUTING.md](../CONTRIBUTING.md) and open a PR!
