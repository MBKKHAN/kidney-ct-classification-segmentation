# Kidney CT Image Classification and Segmentation

**Course:** CSC 411 — Artificial Intelligence (Fall 2026)  
**Institution:** Bahria University Karachi Campus (BSE - 5C)  
**Instructors:** Engr. Reema Qaiser Khan (Course) & Engr. Muhammad Nauman Qureshi (Lab)

## Overview
An academic prototype web application built with **PyTorch** and **Streamlit** that takes a 2D kidney CT image, predicts one of four classes (**Normal**, **Cyst**, **Tumor**, or **Stone**), and highlights abnormal regions using a **U-Net** segmentation model trained on **CVAT**-annotated masks.

> **Disclaimer:** This project is an academic prototype for study and demonstration purposes only. Model predictions and masks must not be used for clinical or medical diagnosis.

## Proposed Pipeline & Architecture
1. **Dataset Preparation & Integrity:** Inspect image sizes, formats, class counts, and duplicates across the CT Kidney Dataset (12,446 images total); resize and normalize images, keep images paired with masks using nearest-neighbor resizing, restrict augmentations (flips/rotations) to training data, and split into **70% Train / 15% Validation / 15% Test**.
2. **Classification Model (ResNet-50):** Fine-tune a pretrained ResNet-50 network with class weighting for four-class prediction (`Normal`, `Cyst`, `Tumor`, `Stone`). Evaluated using train/validation curves, a $4\times4$ confusion matrix, accuracy, precision, recall, F1-score, and macro/average F1-score.
3. **Mask Annotation (CVAT):** Annotate **480 images** (`60` Normal with blank masks to track false positives, plus `140` each of `Cyst`, `Tumor`, and `Stone` split `70%/15%/15%` into `336` train, `72` validation, and `72` test) using mask labels:
   - `0`: Background
   - `1`: Cyst
   - `2`: Tumor
   - `3`: Stone
4. **Segmentation Model (U-Net):** Train a U-Net model with combined cross-entropy and Dice loss to segment abnormal regions. Evaluated with loss/Dice/IoU curves, per-class and mean abnormal Dice/IoU scores (excluding background), and false-marking counts on Normal scans.
5. **Streamlit Web App (`BR01`–`BR07`):** Upload and validate `JPG`/`PNG` CT images, display predicted class and confidence score, show mask and color-coded overlay for abnormal predictions, show only the original image and label for `Normal` predictions, and explain model outputs or disagreements.

## Team & Responsibilities
| Member | Enrollment # | Key Focus Areas |
| :--- | :--- | :--- |
| **Areesha Ali** | `02-131242-097` | Dataset preparation & cleaning; CVAT annotation & cross-checking; integration, testing & documentation |
| **Muhammad Bilal** (Team Lead) | `02-131242-057` | CVAT annotation & cross-checking; classification / segmentation & web app modules; integration, testing & documentation |
| **Muhammad Jawwad** | `02-131242-130` | CVAT annotation & cross-checking; model/app modules; integration, testing & documentation |

## Tech Stack
- **Language:** Python
- **Deep Learning:** PyTorch (`ResNet-50`, `U-Net`)
- **Annotation:** CVAT
- **Web Interface:** Streamlit
- **Dataset:** CT Kidney Dataset (Normal, Cyst, Tumor, and Stone — Kaggle)

## Repository Structure
```text
├── app/                  # Streamlit application (upload, inference, visualization)
├── data/                 # Split manifests / metadata (raw datasets & weights kept out of Git)
├── docs/                 # Project proposal, evaluation notes, and report materials
├── src/
│   ├── preprocessing/    # Cleaning, deduplication, resizing, splitting
│   ├── classification/   # ResNet-50 training and evaluation scripts
│   └── segmentation/     # Mask utilities, U-Net training, Dice/IoU evaluation
├── .gitignore
└── README.md
