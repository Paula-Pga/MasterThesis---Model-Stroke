# Master's Thesis: End-to-End 3D Stroke Segmentation

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-red)
![MONAI](https://img.shields.io/badge/MONAI-1.3-purple)

## 🏥 Abstract
This project implements a complete pipeline for **Ischemic Stroke Lesion Segmentation** using a **Dynamic U-Net** architecture. The workflow integrates multimodal data fusion (NCCT + MRI), 3D volumetric preprocessing, and clinical validation metrics in a unified framework.

## 📂 Repository Structure
```text
├── notebooks/
│   └── Dynamic_Unet_Complete_Pipeline.ipynb  # MAIN FILE: Preprocessing, Training, and Validation
├── src/                # Helper scripts (if any)
├── images/             # Generated plots and qualitative results
└── README.md           # Documentation
```

## 🚀 Key Features
- **All-in-One Pipeline:** From raw DICOM/NIfTI conversion to final clinical metrics.
- **Methodology:**
  - **Preprocessing:** 2D to 3D reconstruction and spatial normalization.
  - **Model:** Dynamic U-Net with Deep Supervision and Instance Norm.
  - **Validation:** Real-time volumetric analysis vs Ground Truth.

## 📊 Results
The model demonstrates robust performance with a logarithmic correlation between lesion volume and detection sensitivity, effectively reducing False Negatives in large vessel occlusions.

## ✍️ Author
**Paula Pga** - Master's Thesis Project
