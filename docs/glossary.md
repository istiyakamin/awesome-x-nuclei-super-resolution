# Glossary of Key Terms

> Alphabetically ordered definitions for terms used throughout this repository.
> Missing a term? Open a PR or issue.

---

## A

**Acquisition matrix** — The number of k-space samples along each dimension, directly determining the spatial resolution and field of view of the reconstructed image.

**ADMM (Alternating Direction Method of Multipliers)** — An optimization algorithm that splits complex problems into simpler sub-problems; widely used for compressed sensing MRI reconstruction and algorithm unrolling.

**Algorithm unrolling** — A technique that maps a fixed iterative algorithm (e.g., ADMM) into a neural network, where each layer corresponds to one iteration and the regularization parameters are learned from data.

---

## B

**B0 field** — The main static magnetic field of an MRI scanner, measured in Tesla (T). Clinical scanners operate at 1.5T or 3T; research scanners at 7T or higher.

**BART** — Berkeley Advanced Reconstruction Toolbox; open-source software for MRI reconstruction including CS and parallel imaging.

**Bicubic interpolation** — Polynomial-based image upsampling using a 4×4 neighborhood; the standard baseline for any super-resolution method.

**BIDS (Brain Imaging Data Structure)** — A standardized format for organizing neuroimaging datasets; several X-nuclei datasets are distributed in BIDS format.

---

## C

**Chemical shift imaging (CSI) / MRSI** — A technique that acquires spatially resolved NMR spectra, enabling metabolite mapping. Used for ³¹P and ¹³C imaging.

**Compressed sensing (CS)** — A reconstruction framework that recovers images from fewer measurements than the Nyquist theorem requires, by exploiting sparsity of the image in a transform domain.

**Co-registration** — Aligning two images (e.g., ¹H and ²³Na) to the same coordinate space; a necessary pre-processing step for guided SR.

---

## D

**Dictionary learning** — A machine learning approach that learns a set of "atoms" (dictionary elements) such that signals can be represented as sparse linear combinations of those atoms.

**Diffusion model** — A generative deep learning model that learns to reverse a noise-adding process; used for high-quality image synthesis and super-resolution.

**DNP (Dynamic Nuclear Polarization)** — A technique that transfers polarization from electrons to nuclear spins, boosting ¹³C MRI signal by ~10,000×. Enables real-time metabolic imaging.

---

## E

**Echo time (TE)** — Time between RF pulse and signal acquisition; must be very short for X-nuclei with fast T2* relaxation.

**EDSR (Enhanced Deep Super-Resolution)** — A residual network architecture without batch normalization; a standard strong baseline for image SR.

---

## F

**Field of view (FOV)** — The physical extent of the imaged region in centimeters or millimeters.

**Fourier transform** — Mathematical transform relating the image domain to k-space; all conventional MRI reconstruction passes through the Fourier transform.

---

## G

**GAN (Generative Adversarial Network)** — A deep learning framework with a generator and discriminator trained adversarially; produces perceptually sharp SR images but can hallucinate.

**Gyromagnetic ratio (γ)** — A nucleus-specific constant (rad/s/T) relating the resonance frequency to the magnetic field. Higher γ → stronger MRI signal.

---

## H

**Hyperpolarization** — Enhancement of nuclear spin polarization far beyond thermal equilibrium, achieved via DNP or other methods. Enables ¹³C metabolic imaging by boosting signal ~10,000×.

---

## I

**ISMRM** — International Society for Magnetic Resonance in Medicine; the leading professional society for MRI; hosts annual conferences with X-nuclei workshops.

---

## K

**k-space** — The raw data space acquired by an MRI scanner; the Fourier transform of the image. Undersampling k-space is the basis of accelerated and CS MRI.

---

## L

**LPIPS (Learned Perceptual Image Patch Similarity)** — A deep learning-based image quality metric that correlates better with human perception than PSNR or SSIM.

---

## M

**MAP (Maximum A Posteriori)** — A Bayesian estimation approach that finds the image maximizing the posterior probability; equivalent to regularized optimization.

**MoDL** — Model-based Deep Learning; an unrolled network where a learned denoiser is shared across iterations.

**MRSI** — Magnetic Resonance Spectroscopic Imaging; see Chemical shift imaging.

---

## N

**NIfTI** — A file format (`.nii` or `.nii.gz`) widely used for storing MRI volumes in research; readable via nibabel in Python.

**NRMSE** — Normalized Root Mean Squared Error; scale-invariant version of RMSE, suitable for comparing across datasets with different intensity ranges.

**Nucleus** — An atomic nucleus with a non-zero spin that can be observed by NMR/MRI.

---

## P

**Parallel imaging** — MRI acceleration technique using multiple receiver coils (GRAPPA, SENSE); reduces scan time but also reduces SNR.

**PCr (Phosphocreatine)** — A high-energy phosphate compound detectable by ³¹P MRI; a key biomarker of muscle and cardiac energy metabolism.

**PFCE** — Perfluoro-15-crown-5-ether; a ¹⁹F-containing agent used for cell labelling in ¹⁹F MRI tracking experiments.

**PINN (Physics-Informed Neural Network)** — A neural network trained with physics equations as additional loss terms, ensuring physically plausible outputs.

**PSNR (Peak Signal-to-Noise Ratio)** — A standard image quality metric in decibels; higher values indicate greater fidelity to the reference image.

---

## Q

**Quadrupolar relaxation** — Rapid signal decay mechanism in nuclei with spin I > ½ (e.g., ²³Na, ³⁵Cl); requires ultrashort TE sequences.

**Quantitative MRI** — MRI that measures physical or physiological parameters (e.g., sodium concentration in mM) rather than arbitrary intensity units.

---

## R

**Regularization** — Additional constraints in an optimization problem that prevent overfitting or ill-posedness; examples: L1 (sparsity), TV (edge preservation), neural network priors.

**Repetition time (TR)** — Time between successive RF pulses; determines scan time and T1 contrast.

---

## S

**SNR (Signal-to-Noise Ratio)** — The ratio of signal power to noise power; the fundamental limit on X-nuclei image quality.

**SSIM (Structural Similarity Index)** — An image quality metric that measures structural, luminance, and contrast similarity; ranges from 0 to 1 (higher is better).

**SwinIR** — A transformer-based image restoration model using shifted-window self-attention; adapted for 3D MRI SR.

---

## T

**T1 relaxation** — Longitudinal relaxation time; determines how quickly magnetization recovers after an RF pulse.

**T2* relaxation** — Effective transverse relaxation time including field inhomogeneity; X-nuclei T2* values are typically very short (5–30 ms).

**Total variation (TV)** — An image regularizer that penalizes the sum of gradient magnitudes, promoting piecewise-constant images with sharp edges.

**Transfer learning** — Reusing a model trained on one task (e.g., ¹H SR) for a related task (e.g., ²³Na SR); reduces data requirements.

---

## U

**U-Net** — An encoder-decoder convolutional neural network with skip connections; the most widely used architecture for medical image segmentation and SR.

**Undersampling** — Acquiring fewer k-space measurements than required by the Nyquist theorem; enables faster scans at the cost of aliasing artifacts (removed by CS).

---

## V

**Voxel** — Volume element; the 3D counterpart of a pixel. Voxel size determines spatial resolution in MRI.

---

## X

**X-nuclei** — Any NMR-active nucleus other than proton (¹H); includes ²³Na, ³¹P, ¹³C, ¹⁹F, ⁷Li, ³⁵Cl, ²H, ³⁹K, and others.
