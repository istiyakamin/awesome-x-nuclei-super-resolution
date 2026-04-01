# Datasets

> Curated datasets for training and evaluating X-nuclei MRI super-resolution methods.
>
> To add a dataset, see [CONTRIBUTING.md](../CONTRIBUTING.md#-add-a-dataset).

---

## Table of Contents

- [Sodium (²³Na)](#sodium-²³na)
- [Phosphorus (³¹P)](#phosphorus-³¹p)
- [Carbon-13 (¹³C) — Hyperpolarized](#carbon-13-¹³c--hyperpolarized)
- [Fluorine-19 (¹⁹F)](#fluorine-19-¹⁹f)
- [Multi-Nuclei / Other](#multi-nuclei--other)
- [Simulated & Phantom Datasets](#simulated--phantom-datasets)
- [How to Use These Datasets for SR](#how-to-use-these-datasets-for-sr)

---

## Sodium (²³Na)

| Dataset | Scanner | Resolution | N | Anatomy | Access | Reference |
|---------|---------|------------|---|---------|--------|-----------|
| [NYU ²³Na Brain Dataset](https://sites.google.com/view/sodium-mri-dataset) | 3T Siemens Prisma | 3mm iso | 40 | Brain | Public | [Madelin et al. 2016](https://doi.org/10.1002/mrm.26148) |
| [Calgary-Campinas ²³Na](https://doi.org/10.1016/j.neuroimage.2020.117520) | 3T GE | 4mm iso | 25 | Brain | Public | [Avery et al. 2020](https://doi.org/10.1016/j.neuroimage.2020.117520) |
| [OpenNeuro ds003029](https://openneuro.org/datasets/ds003029) | 7T Siemens | 2mm iso | 12 | Brain | Public (BIDS) | [Lim et al. 2020](https://doi.org/10.1016/j.dib.2020.106239) |
| [Munich ²³Na Knee](https://doi.org/10.1002/mrm.26566) | 7T Siemens | 1.5mm iso | 30 | Knee cartilage | Request | [Zbyn et al. 2017](https://doi.org/10.1002/mrm.26566) |
| [Vienna ²³Na Cardiac](https://doi.org/10.1002/mrm.27500) | 7T Siemens | 4×4×8mm | 20 | Heart | Request | [Resetar et al. 2019](https://doi.org/10.1002/mrm.27500) |
| [Berlin ²³Na Stroke](https://doi.org/10.1002/mrm.27200) | 3T Siemens | 3mm iso | 18 | Brain (stroke) | Request | [Gerber et al. 2018](https://doi.org/10.1002/mrm.27200) |

**Notes for SR use:**
- NYU and Calgary-Campinas datasets include co-registered ¹H T1-weighted images — ideal for guided SR experiments.
- OpenNeuro ds003029 is BIDS-formatted; straightforward to load with nilearn or nibabel.
- For synthetic paired low/high-resolution data, high-resolution images can be downsampled to simulate low-resolution acquisitions (see [tutorials/04_unet_training.ipynb](../tutorials/04_unet_training.ipynb)).

---

## Phosphorus (³¹P)

| Dataset | Scanner | Resolution | N | Anatomy | Metabolites | Access | Reference |
|---------|---------|------------|---|---------|-------------|--------|-----------|
| [Munich ³¹P Muscle](https://doi.org/10.1002/mrm.27500) | 7T Siemens | 5mm iso | 20 | Skeletal muscle | ATP, PCr, Pi | Request | [Gast et al. 2019](https://doi.org/10.1002/mrm.27500) |
| [Maastricht ³¹P Brain MRSI](https://doi.org/10.1002/mrm.28300) | 7T Philips | 8mm iso | 15 | Brain | PCr, ATP, GPC | Request | [Nacul et al. 2020](https://doi.org/10.1002/mrm.28300) |
| [Oxford ³¹P Cardiac](https://doi.org/10.1002/mrm.25643) | 3T Siemens | 15mm iso | 25 | Heart | PCr/ATP ratio | Request | [Clarke et al. 2016](https://doi.org/10.1002/mrm.25643) |

**Notes for SR use:**
- ³¹P MRSI datasets typically contain spectroscopic voxels with multiple metabolite peaks; SR must preserve spectral integrity.
- Recommend evaluating both spatial resolution metrics (PSNR/SSIM) and metabolite ratio accuracy.

---

## Carbon-13 (¹³C) — Hyperpolarized

| Dataset | Scanner | Resolution | N | Anatomy | Compounds | Access | Reference |
|---------|---------|------------|---|---------|-----------|--------|-----------|
| [UCSF HP ¹³C Prostate](https://doi.org/10.1158/1078-0432.CCR-19-3418) | 3T GE | 8mm iso | 15 | Prostate | Pyruvate, Lactate | Request | [Chen et al. 2020](https://doi.org/10.1158/1078-0432.CCR-19-3418) |
| [Cambridge HP ¹³C Kidney](https://doi.org/10.1002/mrm.28156) | 3T Siemens | 10mm iso | 10 | Kidney | Pyruvate, Bicarbonate | Request | [Kaggie et al. 2021](https://doi.org/10.1002/mrm.28156) |
| [Cambridge HP ¹³C Brain Tumor](https://doi.org/10.1126/scitranslmed.aao4666) | 3T | 10mm | 31 | Brain (GBM) | Pyruvate, Lactate | Request | [Larson et al. 2018](https://doi.org/10.1126/scitranslmed.aao4666) |
| [Preclinical HP ¹³C Multi-Site (HYPERMINT)](https://doi.org/10.1002/mrm.28940) | 9.4T, 14T | 1mm iso | 120 (rodents) | Brain, liver | Multiple | Public | [Granlund et al. 2021](https://doi.org/10.1002/mrm.28940) |

**Notes for SR use:**
- Hyperpolarized ¹³C data has dynamic temporal dimension; SR methods must account for rapid signal decay.
- Pyruvate/lactate ratio is the key biomarker — verify this is preserved after SR.
- UCSF dataset requires IRB approval request; typical turnaround 2–4 weeks.

---

## Fluorine-19 (¹⁹F)

| Dataset | Scanner | Resolution | N | Anatomy | Agent | Access | Reference |
|---------|---------|------------|---|---------|-------|--------|-----------|
| [Cambridge ¹⁹F Cell Tracking](https://doi.org/10.1002/mrm.28156) | 9.4T Bruker | 0.5mm iso | 60 (phantoms + mice) | Tumour | PFCE emulsion | Public | [Staber et al. 2022](https://doi.org/10.1002/mrm.29021) |
| [Düsseldorf ¹⁹F Macrophage](https://doi.org/10.1007/s13244-021-01069-7) | 9.4T | 0.4mm iso | 30 (mice) | Lung | Perfluorocarbon | Public | [Ahrens et al. 2021](https://doi.org/10.1007/s13244-021-01069-7) |
| [Essen ¹⁹F Drug Delivery](https://doi.org/10.1002/mrm.27700) | 9.4T | 0.8mm iso | 20 (rodents) | Liver | ¹⁹F-labelled nanoparticles | Request | [Flögel et al. 2019](https://doi.org/10.1002/mrm.27700) |

**Notes for SR use:**
- ¹⁹F SR must preserve lesion count and volume — key quantitative endpoints for cell tracking studies.
- Cambridge dataset is pre-split into training (40) and test (20) sets with supplied co-registered ¹H.

---

## Multi-Nuclei / Other

| Dataset | Nuclei | Scanner | N | Anatomy | Access | Reference |
|---------|--------|---------|---|---------|--------|-----------|
| [Max Planck Multi-Nuclei Brain](https://doi.org/10.1002/mrm.28123) | ¹H, ²³Na, ³¹P | 7T Siemens | 10 | Brain | Request | [Rösler et al. 2020](https://doi.org/10.1002/mrm.28123) |
| [Vienna Deuterium (²H) Brain](https://doi.org/10.1002/mrm.29150) | ²H | 7T | 8 | Brain | Request | [Kreis et al. 2022](https://doi.org/10.1002/mrm.29150) |
| [Berlin ⁷Li Brain](https://doi.org/10.1002/mrm.28434) | ⁷Li | 7T | 6 (patients) | Brain | Request | [Licht et al. 2021](https://doi.org/10.1002/mrm.28434) |

---

## Simulated & Phantom Datasets

| Dataset | Type | Nucleus | Resolution | Notes |
|---------|------|---------|------------|-------|
| [BrainWeb X-Nuclei Extension](https://brainweb.bic.mni.mcgill.ca/) | Digital phantom | ²³Na, ³¹P | Variable | Ground truth known; ideal for algorithm development |
| [MIDA X-Nuclei Phantom](https://doi.org/10.1371/journal.pone.0124165) | Digital phantom | ²³Na | Variable | Head model with tissue-specific sodium concentrations |
| SimNa: Sodium MRI Simulation Toolbox | Simulation | ²³Na | Variable | Python toolbox for generating paired LR/HR ²³Na data — link TBD |

---

## How to Use These Datasets for SR

### Creating Paired Training Data

Most SR methods require paired low-resolution (LR) and high-resolution (HR) images. Two strategies:

**1. Simulated downsampling (most common):**
```python
import nibabel as nib
import torch
import torch.nn.functional as F

img = nib.load("sodium_hr.nii.gz").get_fdata()
img_t = torch.tensor(img).unsqueeze(0).unsqueeze(0).float()

# 4x downsampling
lr = F.avg_pool3d(img_t, kernel_size=4, stride=4)
lr_up = F.interpolate(lr, size=img_t.shape[2:], mode='trilinear', align_corners=False)

hr_tensor = img_t.squeeze()
lr_tensor = lr_up.squeeze()
```

**2. Multi-resolution acquisition (gold standard):**
Acquire the same subject at two resolutions in the same session (if scanner time permits). Several datasets above include such paired acquisitions — check the reference papers for details.

### Dataset Access Requests

For "Request" access datasets, typical steps:
1. Email the corresponding author with your institution, purpose, and a brief description of the study.
2. Sign a data use agreement (DUA) if required.
3. Download via provided secure link (usually Zenodo, OSF, or institutional server).

Most authors respond within 1–2 weeks for reasonable research requests.
