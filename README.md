# CS736: Medical Image Computing

This repository contains assignments and project work completed for the **CS736: Medical Image Computing** course. The content focuses on the mathematical implementation of image reconstruction, statistical segmentation, Bayesian denoising, and shape analysis.

---

# 🛠 Assignments Overview

## Assignment 1: Computed Tomography (CT) Reconstruction

Implementation of fundamental CT imaging algorithms from scratch.

### Topics Covered
- **Radon Transform**  
  Calculated line integrals using bilinear interpolation.

- **Filtered Backprojection (FBP)**  
  Reconstructed the Shepp–Logan phantom using:
  - Ram-Lak filter
  - Shepp-Logan filter
  - Cosine filter

- **Algebraic Reconstruction Technique (ART)**  
  Developed an iterative solver to reconstruct images from noisy projection data.

---

## Assignment 2: Brain MRI Segmentation

Application of statistical methods to segment multi-modal brain tissue.

### Topics Covered
- **Fuzzy C-Means (FCM)**  
  Implemented a modified version to account for:
  - intensity inhomogeneity
  - bias fields

- **HMRF-EM**  
  Used:
  - Hidden Markov Random Fields (HMRF)
  - Expectation-Maximization (EM)

  for spatial regularization in tissue classification.

---

## Assignment 3: Bayesian Denoising & Dictionary Learning

Probabilistic frameworks for image restoration and sparse representation.

### Topics Covered
- **MRF Denoising**  
  Evaluated:
  - Quadratic priors
  - Huber priors
  - Discontinuity-Adaptive priors

  for edge-preserving denoising.

- **Dictionary Learning**  
  Implemented \( l_p \) sparsity-promoting penalties to learn representative atoms from image patches.

- **Image Denoising**  
  Performed image reconstruction using learned dictionaries and sparsity constraints.

---

## Assignment 4: Statistical Shape Analysis

Modeling biological variation using point distribution models.

### Topics Covered
- **Procrustes Analysis**  
  Aligned cardiac and hand shapes using:
  - rotation transforms
  - similarity transforms

- **Principal Component Analysis (PCA)**  
  Analyzed dominant modes of shape variation.

- **Kernel PCA**  
  Modeled non-linear shape manifolds and implemented pre-image estimation for shape denoising.

---

# 🚀 Course Project: Medical Image Data Augmentation

## Topic
**Data augmentation using Diffusion Models to generate tumors in healthy liver CT scans**

## Objective
Developed a pipeline to synthesize realistic tumors to address data scarcity in medical imaging datasets.

## Methodology
Leveraged **Diffusion Models** to:
- learn the distribution of liver tumors
- transplant tumor structures into healthy CT volumes
- preserve anatomical realism

## Outcome
Achieved meaningful results in generating synthetic yet anatomically plausible medical images.

---

# 📋 Tech Stack

## Language
- Python

## Libraries
- NumPy
- SciPy
- Matplotlib
- OpenCV

---

# 👥 Authors

- **Rishith Gupta** — `23B1234`
- **Shivam Chaubey** — `23B1244`
