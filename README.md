# CNN Architectures — Build It vs Transfer It

## Overview
This repository contains our implementation of **Assignment 1: CNN Architectures — Build It vs Transfer It** for the Selected Topics in AI course.

The assignment compares training CNN architectures from scratch with transfer learning using pretrained ImageNet weights.

## Objectives
- Implement ResNet-18 and AlexNet from scratch using PyTorch.
- Apply transfer learning and different fine-tuning strategies.
- Compare training from scratch vs pretrained models.
- Evaluate the effect of dataset size on model performance.
- Analyze accuracy, training time, and trainable parameters.

## Dataset
- **Dataset:** CIFAR-10 (`uoft-cs/cifar10` from Hugging Face).
- **Training subset:** 5,000 images (500 per class).
- **Test subset:** First 2,000 images from the official test split.
- **Image size:** 64 × 64.
- **Batch size:** 64.
- **Preprocessing:** ImageNet normalization.

## Models
1. ResNet-18
2. AlexNet

Both architectures are implemented from scratch and evaluated using pretrained ImageNet weights.

## Experiments
- ResNet-18: Scratch, L0, L1, L2, L3.
- AlexNet: Scratch, A0, A1, A3.
- Dataset-size comparison: ResNet-18 using 5,000 vs 500 training images.

## Repository Structure

```text
CNN-Architectures-Assignment/
│
├── README.md
├── notebooks/
│   └── CNN_Architectures_Assignment.ipynb
│
├── reports/
│   └── Assignment_Report.pdf
│
└── results/
    ├── figures/
    └── tables/
```

## Technologies
- Python
- PyTorch
- Torchvision
- Hugging Face Datasets
- Matplotlib
- Google Colab

## Team Responsibilities

| Member | Responsibilities |
|---|---|
| Member 1 | Data preparation and shared training pipeline | Mohamed Essam 
| Member 2 | ResNet-18 implementation and experiments | Ahmed shaaban
| Member 3 | AlexNet implementation and experiments | Essam elmamdouh
| Member 4 | Dataset-size experiments, report, and notebook integration | Noby 

## Reproducibility
- Random seed: 42
- Optimizer: AdamW
- Loss function: CrossEntropyLoss
- Weight decay: 0.0001
- Epochs: 10
- Batch size: 64

## Deliverables
- One Jupyter Notebook (`.ipynb`) containing all implementations, experiments, and results.
- One PDF report (maximum 2 pages).

## Course
Selected Topics in AI — Assignment 1  
**CNN Architectures: Build It vs Transfer It**