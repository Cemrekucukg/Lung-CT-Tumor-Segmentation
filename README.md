# 🫁 Lung CT Tumor Segmentation

This project focuses on **lung tumor segmentation** from CT images using deep convolutional neural networks.  
It compares multiple U-Net–based architectures and analyzes how data augmentation and nested skip connections affect segmentation performance.

## 📘 Overview
The study aims to automatically segment tumor regions in lung CT scans.  
Three different models were developed and evaluated:
- **U-Net (baseline)**
- **U-Net++ (nested skip connections)**
- **U-Net with augmentation**

All experiments were implemented in Jupyter Notebooks.  
The goal was to assess the effect of architectural and preprocessing changes on segmentation accuracy.

## 📂 Dataset
- **Source:** Lung CT dataset derived from the Medical Segmentation Decathlon (MSD).  
- **Input:** 2D slices resampled from 3D CT volumes.  
- **Masks:** Binary tumor annotations.  
- **Note:** Patient data is **not included** in this repository.

Preprocessing steps:
- Normalization to \[0–1\]
- Resizing to 256×256  
- Splitting into train/validation sets (80/20)

## ⚙️ Methodology
Each model was trained using:
- **Loss function:** Dice + Binary Cross Entropy  
- **Optimizer:** AdamW (lr = 1e-4)  
- **Batch size:** 16  
- **Epochs:** up to 50 (with early stopping)  
- **Data augmentation:** rotation, shift, flip, and elastic transformations  

### Model variants
| Model | Description | Dice Score |
|--------|--------------|-------------|
| U-Net (baseline) | Standard encoder-decoder | 0.313 |
| U-Net++ | Nested skip connections | 0.001 |
| U-Net (with augmentation) | Enhanced with random transformations | **0.807** |

The augmentation-based U-Net achieved the best validation Dice coefficient.

## 🧰 Technologies
- Python  
- Jupyter Notebook  
- TensorFlow / Keras  
- NumPy, pandas  
- Scikit-learn, Matplotlib, Seaborn  

## 📁 Files
- `00_experiments_failed_attempt.ipynb` – early test version  
- `01_unet_baseline.ipynb` – base U-Net model  
- `02_unetpp_nested_skip.ipynb` – U-Net++ variant  
- `03_unet_with_augmentation.ipynb` – final version (best performance)
