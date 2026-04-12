# 🔴 Martian Surface Semantic Segmentation

### *Politecnico di Milano — Artificial Neural Networks and Deep Learning*

## Overview
Semantic segmentation model for pixel-wise classification of grayscale Mars rover images into 5 surface categories: background, soil, bedrock, sand, and big rocks. Developed as part of a competitive assignment in the ANNDL course at Politecnico di Milano, in a competition of ~800 participants.

## Dataset
The dataset was provided as part of the ANNDL course at Politecnico di Milano and is not publicly available. It consists of grayscale images of the Martian surface with pixel-wise annotations.

| Property | Value |
|----------|-------|
| Classes | 5 (background, soil, bedrock, sand, big rock) |
| Type | Grayscale images |
| Format | .npz |

### Preprocessing
Identified and removed 110 corrupted images with identical segmentation maps (depicting two UFOs unrelated to the Martian surface), using one sample as reference to filter all matching maps.

## Model Architecture — U-Net with SE Blocks and PPM
- **Encoder-Decoder**: U-Net structure with skip connections
- **Squeeze-and-Excitation (SE) blocks**: channel-wise feature reweighting for improved feature relevance
- **Pyramid Pooling Module (PPM)**: multi-scale contextual feature aggregation
- **Data augmentation**: translational transformations

## Training
- Optimizer: AdamW
- Loss: Sparse Categorical Cross-Entropy
- Metric: Mean IoU
- Callbacks: ReduceLROnPlateau, ModelCheckpoint

## Results
| Split | Mean IoU |
|-------|----------|
| Validation | 54.6% |
| Competition test | 52.7% |

Full methodology and model comparison available in [`report.pdf`](Report.pdf).

## Repository Structure
```
├── martian_surface_segmentation.ipynb
├── report.pdf
├── requirements.txt
└── README.md
```

## Authors
**Mario Peña Royuela**, Fernando Alvarez, Marc Ayllón
BSc in Mathematics — Universitat Politècnica de Catalunya (UPC)
Master's-level coursework (Erasmus) — Politecnico di Milano
