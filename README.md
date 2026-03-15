***

# 👁️ Microaneurysm Segmentation using Attention U-Net

***

## 📖 Overview

This repository contains a robust deep learning computer vision pipeline designed for the detection and segmentation of microaneurysms in retinal fundus images. Identifying these tiny lesions is a critical step in diagnosing Diabetic Retinopathy. 

The pipeline leverages a ResNet34 encoder paired with a U-Net decoder and scSE attention mechanisms to accurately isolate microaneurysms. The model is engineered not only to perform well on its training domain but also to demonstrate strong zero-shot generalization on unseen datasets from different global regions.

***

## ✨ Key Features

* **Advanced Image Preprocessing:** Extracts the green channel from retinal scans and applies Contrast Limited Adaptive Histogram Equalization (CLAHE) for optimal lesion visibility.
* **High-Resolution Micro-Patching:** Employs a sliding window approach utilizing 128x128 patches with a stride of 64. This ensures large medical images are processed without losing critical, fine-grained details.
* **Dynamic Background Discard:** Intelligently addresses severe class imbalance by randomly retaining only 10% of empty background patches during training.
* **Zero-Shot Cross-Domain Inference:** The model is trained exclusively on Indian demographics but is built to generalize and evaluate raw, uncompressed scans from Chinese (DDR) and European (e-ophtha) cohorts without fine-tuning.

***

## 📊 Datasets Utilized

This project utilizes three distinct medical datasets for training, testing, and cross-domain validation:

1. **IDRiD (India):** Used as the primary dataset for training the expert model and establishing the official baseline.
2. **DDR (China):** Utilized for external zero-shot evaluation on 3.5 Megapixel images.
3. **e-ophtha (Europe):** Utilized for external zero-shot evaluation on 2.7 Megapixel images.

***

## 🧠 Model Architecture & Methodology

* **Base Architecture:** Attention-guided U-Net.
* **Encoder:** ResNet34 initialized with pre-trained ImageNet weights.
* **Attention Mechanism:** scSE (Spatial and Channel Squeeze & Excitation) to focus the model on relevant lesion features.
* **Loss Function:** A custom Hybrid Loss combining 50% Dice Loss and 50% Focal Loss to heavily penalize misses on tiny, rare anomalies.
* **Optimization:** Trained using the AdamW optimizer with Automatic Mixed Precision (AMP) for efficient GPU utilization.

***

## 📈 Quantitative Results

The following metrics represent the model's performance on the official test set, as well as its zero-shot generalization capabilities across external hospital domains.

### 🏥 1. IDRiD Baseline (Test Set)
* **Dice Score (F1):** 46.88%
* **Precision:** 48.46%
* **Recall:** 45.40%
* **IoU (Jaccard Index):** 30.61%

### 🌏 2. DDR External Domain (Zero-Shot)
* **Dice Score (F1):** 36.32%
* **Precision:** 33.68%
* **Recall:** 39.42%
* **IoU (Jaccard Index):** 22.19%

### 🌍 3. e-ophtha External Domain (Zero-Shot)
* **Dice Score (F1):** 29.56%
* **Precision:** 21.50%
* **Recall:** 47.30%
* **IoU (Jaccard Index):** 17.34%

***

## 💻 Technology Stack

* **Language:** Python
* **Deep Learning Framework:** PyTorch
* **Segmentation Framework:** Segmentation Models PyTorch (SMP)
* **Computer Vision:** OpenCV, PIL
* **Data Handling:** NumPy, Scikit-Learn

***
