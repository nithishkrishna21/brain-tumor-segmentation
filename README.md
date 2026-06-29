<!-- Poster banner — add your converted poster image at assets/poster.png -->
<p align="center">
  <img src="assets/poster.png" alt="Project Poster" width="70%">
</p>

# Comparative Study of Automated Brain Tumor Segmentation Techniques

> A comparative study of four 3D deep-learning architectures for segmenting glioma
> sub-regions from multi-parametric MRI (BraTS 2025).

<p align="center">
  <img src="https://img.shields.io/badge/Task-3D%20Medical%20Image%20Segmentation-blue">
  <img src="https://img.shields.io/badge/Framework-PyTorch-ee4c2c">
  <img src="https://img.shields.io/badge/Dataset-BraTS%202025-success">
  <img src="https://img.shields.io/badge/Domain-Brain%20Tumor%20MRI-purple">
</p>

**Authors:** Nithish Krishna Shreenevasan · Koushik Rameshbabu · Sai Spandana Echambadi
**Affiliation:** Johns Hopkins University — Whiting School of Engineering (Deep Learning, 2025)

---

## 📋 Overview

Diffuse gliomas (stages I–III) are among the most aggressive and infiltrative brain
tumors. Their unclear boundaries, combined with variability across MRI scanners and
imaging protocols, make manual segmentation slow, subjective, and hard to scale.

This project **implements and benchmarks four 3D convolutional architectures** to
determine which best delineates tumor sub-regions on MRI, evaluating each on a common
data pipeline and a shared set of metrics (IoU, Accuracy, Dice). The headline result:
a hybrid **Attention-Inception U-Net** — combining multi-scale Inception feature
extraction with attention-gated skip connections — produces the most accurate and
balanced segmentations.

---

## 🧠 Problem Statement

Accurate segmentation of glioma sub-regions from multi-parametric MRI (mpMRI) is
critical for diagnosis, surgical planning, and outcome monitoring. The goal is an
automated system that precisely delineates four tumor sub-regions:

| Label | Sub-region | Description |
|:---:|---|---|
| 1 | **NETC** — Non-Enhancing Tumor Core | Necrosis and cystic regions |
| 2 | **SNFH** — Surrounding Non-enhancing FLAIR Hyperintensity | Edema and infiltrative malignancy |
| 3 | **ET** — Enhancing Tumor | Areas of active enhancement and tumor nodules |
| 4 | **RC** — Resection Cavity | Fluid, blood, and post-surgical remains |

**Key challenges:** infiltrative tumor boundaries, scanner/protocol variability,
preprocessing complexity (interpolation, skull-stripping), inter-rater annotation
variability, and severe class imbalance (tumor regions occupy a small fraction of each
volume).

---

## 🗂️ Dataset

The data comes from the **BraTS Lighthouse Challenge 2025** — a large multi-institutional
collection of clinically acquired mpMRI scans of patients with diffuse gliomas, including
pre- and post-treatment scans.

- **Modalities:** T1, post-contrast T1-weighted (T1Gd / T1ce), T2-weighted (T2w), T2-FLAIR
- **Preprocessing (provided):** skull-stripping, co-registration to a common template,
  resampling to isotropic **1 mm³** resolution
- **Format:** NIfTI (`.nii.gz`), named `BraTS-GLI-<SubjectID>-<TimepointCode>`
- **Annotations:** four sub-regions (NETC, SNFH, ET, RC), manually labeled by 1–4 expert
  raters and neuroradiologist-approved

> ⚠️ The BraTS dataset is **not included** in this repository (license-restricted and
> large). Request access via the official BraTS challenge and place the volumes locally;
> the data paths are configured at the top of each notebook.

### Preprocessing pipeline (as implemented)

- Three modalities (**T2-FLAIR, T1ce, T2w**) are min-max normalized per slice and stacked
  into input channels
- Each volume is center-cropped to **128 × 128 × 128** (`[27:155, 45:173, 27:155]`)
- Segmentation masks are one-hot encoded into **4 classes**
- 80 / 10 / 10 train / validation / test split

---

## 🏗️ Models

All four models are 3D fully-convolutional encoder–decoder networks trained on full
128³ volumes with a **Dice loss** and the **Adam / AdamW** optimizer (lr = 1e-4).

### 1. 3D U-Net (baseline)
A symmetric encoder–decoder with double 3×3×3 conv blocks (BatchNorm + ReLU + Dropout),
3D max-pooling, transposed-convolution upsampling, and skip connections. Establishes the
baseline for volumetric segmentation.

### 2. Inception U-Net
Replaces standard conv blocks with **Inception blocks** — parallel convolutions at
kernel sizes **1×1×1, 3×3×3, 5×5×5, 7×7×7** — to capture multi-scale features
simultaneously, helping segment tumor regions of widely varying size.

<p align="center">
  <img src="assets/architectures/inception%20unet%203d.jpg" alt="3D Inception U-Net" width="70%">
</p>

### 3. Attention U-Net
Adds **grid attention gates** before each skip connection. The gates compare encoder
features against a deeper gating signal to suppress irrelevant background and emphasize
diagnostically relevant regions during upsampling.

<p align="center">
  <img src="assets/architectures/Attention%20UNet.jpg" alt="3D Attention U-Net" width="70%">
  <br>
  <img src="assets/architectures/Attention%20Block.jpg" alt="Attention Gate Block" width="45%">
</p>

### 4. Attention-Inception (AI) U-Net ⭐
The hybrid that **combines Inception blocks with grid attention gates** — multi-scale
feature extraction *and* adaptive region weighting. This is the best-performing model.

<p align="center">
  <img src="assets/architectures/Attention_Inception_UNet.drawio.png" alt="3D Attention-Inception U-Net" width="80%">
</p>

---

## 📊 Results

Evaluated on the test set across three complementary metrics — **Mean IoU** (overlap,
strict), **Accuracy** (voxel-wise correctness), and **Dice** (precision/recall balance).

| Model | IoU | Accuracy | Dice |
|---|:---:|:---:|:---:|
| 3D U-Net | 0.4133 | 0.9495 | 0.4875 |
| Inception U-Net | 0.5402 | 0.9939 | 0.6264 |
| Attention U-Net | 0.6137 | 0.9401 | 0.7027 |
| **Attention-Inception U-Net** ⭐ | **0.6153** | **0.9950** | **0.7047** |

### Qualitative results

Each row shows input MRI modalities, the predicted mask, and the ground-truth mask.

**3D U-Net**
<p align="center">
  <img src="assets/results/3D_Unet_1.jpg" width="32%">
  <img src="assets/results/3D_Unet_2.jpg" width="32%">
  <img src="assets/results/3D_Unet_3.jpg" width="32%">
</p>

**Inception U-Net**
<p align="center">
  <img src="assets/results/Inception_1.jpg" width="32%">
  <img src="assets/results/Inception_2.jpg" width="32%">
  <img src="assets/results/Inception_3.jpg" width="32%">
</p>

**Attention U-Net**
<p align="center">
  <img src="assets/results/Attention_1.jpg" width="32%">
  <img src="assets/results/Attention_2.jpg" width="32%">
  <img src="assets/results/Attention_3.jpg" width="32%">
</p>

**Attention-Inception U-Net**
<p align="center">
  <img src="assets/results/AI_1.jpg" width="32%">
  <img src="assets/results/AI_2.jpg" width="32%">
  <img src="assets/results/AI_3.jpg" width="32%">
</p>

### Key findings

- **AI U-Net wins** (Dice 0.7047, IoU 0.6153) with near-perfect mean accuracy (0.9950) —
  the multi-scale + attention combination segments heterogeneous tumor regions precisely.
- **Attention U-Net** strongly improves boundary detection (Dice 0.7027) but shows a small
  accuracy dip (0.9401), suggesting mild over-suppression of background.
- **Inception U-Net** substantially beats the baseline (Dice 0.6264 vs 0.4875), confirming
  the value of multi-scale filters for variable tumor sizes.
- **3D U-Net** tends to over-segment and miss fine boundaries, but is the simplest and most
  efficient.
- **Trade-off:** the AI U-Net's accuracy comes at higher computational cost — the optimal
  choice depends on clinical priorities (accuracy vs real-time processing).

---

## 📁 Repository Structure

```
.
├── notebooks/                         # Final (submission) model notebooks
│   ├── 3D_UNet.ipynb
│   ├── Inception_UNet.ipynb
│   ├── Attention_UNet.ipynb
│   ├── Attention_Inception_UNet.ipynb #  ⭐ best model
│   └── dev/                           # Personal working versions (differ from finals)
│       ├── 3D_UNet_dev.ipynb
│       ├── Inception_UNet_dev.ipynb
│       └── Attention_UNet_dev.ipynb
│
├── checkpoints/                       # Trained weights (git-ignored — see below)
│   └── best_inception_attention_unet.pth
│
├── docs/                              # Report, poster, presentation, LaTeX source
│   ├── DL2025_Project_info.pdf        # Project poster
│   ├── kramesh5_..._Project_Report.pdf
│   ├── Comparative Study ... .pptx
│   └── DL Project Report Latex Files.zip
│
├── assets/                            # Images used in this README
│   ├── architectures/                 # Architecture diagrams
│   ├── results/                       # Inference result figures
│   └── misc/                          # Intro / conclusion / future-scope figures
│
├── references/                        # Source papers (git-ignored — cited below)
├── archive/                           # Redundant copies kept for safekeeping (git-ignored)
├── README.md
└── .gitignore
```

> **`notebooks/dev/` vs `notebooks/`:** the `dev/` notebooks are earlier personal working
> versions and differ in their cells from the final submission notebooks (which include the
> complete evaluation/metrics code). The finals in `notebooks/` are the canonical versions.

---

## 🚀 Getting Started

The notebooks were developed in **Google Colab** (with `drive.mount`) on a CUDA GPU.

### Requirements

```bash
pip install torch torchvision torchmetrics torchinfo \
            nibabel segmentation-models-pytorch-3d \
            split-folders scikit-learn matplotlib tqdm \
            livelossplot tensorboard
```

### Running

1. Obtain the **BraTS 2025** data and place the training/validation folders locally
   (e.g. `BraTS2025-GLI-PRE-Challenge-TrainingData`).
2. Open a notebook in `notebooks/` and update the dataset paths near the top
   (`train_dataset_path`, `test_dataset_path`).
3. Run the cells top-to-bottom to preprocess, train, evaluate, and visualize predictions.

### Model weights

The trained checkpoint `checkpoints/best_inception_attention_unet.pth` (~44 MB) is
**git-ignored** to keep the repository light. To use it, keep the file locally and load it
in the Attention-Inception notebook:

```python
model = InceptionAttentionUNet(in_ch=4, out_ch=4, f=32).to(device)
model.load_state_dict(torch.load("checkpoints/best_inception_attention_unet.pth",
                                 map_location=device))
model.eval()
```

---

## 🔭 Future Work

- Integrate **transformer-based / multi-head attention** within the attention gates.
- Fine-tune the hybrid model with parameter-efficient methods (e.g. **LoRA**) on additional
  tumor datasets.
- Explore **residual Inception blocks** and residual connections within the U-Net framework.

---

## 📚 References

1. Ronneberger, Fischer, Brox. *U-Net: Convolutional Networks for Biomedical Image Segmentation.* MICCAI 2015.
2. Çiçek et al. *3D U-Net: Learning Dense Volumetric Segmentation from Sparse Annotation.* MICCAI 2016. (arXiv:1606.06650)
3. Oktay et al. *Attention U-Net: Learning Where to Look for the Pancreas.* arXiv:1804.03999, 2018.
4. Szegedy et al. *Going Deeper with Convolutions (Inception / GoogLeNet).* CVPR 2015.
5. Ravichandran et al. *3D Inception U-Net for Aorta Segmentation using CT Cardiac Angiography.* IEEE BHI 2019.
6. Qamar, Ahmad, Shen. *Hi-Net: Hyperdense Inception 3D U-Net for Brain Tumor Segmentation.* BrainLes/MICCAI 2020.
7. Rutoh et al. *GAIR-U-Net: 3D Guided Attention Inception Residual U-Net for Brain Tumor Segmentation.* J. King Saud Univ. 2024.
8. Zhou et al. *UNet++: A Nested U-Net Architecture for Medical Image Segmentation.* DLMIA/MICCAI 2018.
9. Zhang et al. *Dense-Inception U-Net for Medical Image Segmentation.* CMPB 2020.
10. Paszke et al. *ENet: A Deep Neural Network Architecture for Real-Time Semantic Segmentation.* arXiv:1606.02147, 2016.

*(Source PDFs are kept locally in `references/` and not redistributed here for copyright reasons.)*

---

## 🙏 Acknowledgements

This project would not have been possible without the help of my teammates,
**Koushik Rameshbabu** and **Sai Spandana Echambadi** — thank you for your collaboration,
ideas, and effort throughout.

Developed as a Deep Learning course project at **Johns Hopkins University, Whiting School of
Engineering**. Data courtesy of the **BraTS Lighthouse Challenge 2025**.
