# 🌍 Landslide Detection using Deep Learning and Classical Machine Learning

A comprehensive comparative study on **pixel-wise landslide detection** using Deep Learning and Classical Machine Learning models on multispectral satellite imagery.

This project presents a **controlled six-stage ablation study** to evaluate the effectiveness of different architectural improvements and compares them with optimized classical machine learning techniques.

---

## 📖 Project Overview

Landslides are one of the most devastating natural disasters, causing severe damage to infrastructure and human life. Accurate and automated landslide detection using satellite imagery plays an important role in disaster management.

This project proposes an end-to-end framework for semantic segmentation of landslides using the **Landslide4Sense** dataset containing Sentinel-2 multispectral imagery and ALOS PALSAR topographic data.

The study systematically evaluates:

- Feature engineering using NDVI & NDWI
- Channel Attention mechanisms
- U-Net vs U-Net++
- Deep Learning vs Classical Machine Learning
- Ensemble Learning
- Model performance under severe class imbalance

---

## 🚀 Features

- Pixel-wise Landslide Detection
- Six-stage Controlled Ablation Study
- Deep Learning Pipeline
- Classical Machine Learning Pipeline
- NDVI & NDWI Feature Engineering
- Terrain-Focused Channel Attention
- U-Net & U-Net++ Semantic Segmentation
- Ensemble Learning
- Comprehensive Performance Evaluation

---

## 🗂 Dataset

**Dataset:** Landslide4Sense

Contains:

- 3,799 satellite image patches
- Image Size: 128 × 128
- 12 Sentinel-2 Optical Bands
- 2 ALOS PALSAR Terrain Bands
- Binary Landslide Masks

Dataset Split:

- Training: 80%
- Validation: 10%
- Testing: 10%

---

## 🛠 Tech Stack

### Programming Language

- Python

### Deep Learning

- PyTorch
- segmentation-models-pytorch

### Machine Learning

- Scikit-Learn
- Random Forest
- Logistic Regression
- LightGBM

### Data Processing

- NumPy
- Pandas
- OpenCV

### Remote Sensing

- Sentinel-2
- ALOS PALSAR
- NDVI
- NDWI

### Development Tools

- Jupyter Notebook
- Git
- GitHub

---

## 🧠 Deep Learning Models

- U-Net
- U-Net++
- ResNet50 Encoder
- SE-ResNet50
- Terrain-Focused Attention Module

---

## 📊 Classical Machine Learning Models

- Logistic Regression
- Random Forest
- LightGBM
- Soft Voting Ensemble

---

## ⚙ Methodology

1. Data Preprocessing
2. Channel-wise Normalization
3. NDVI & NDWI Feature Extraction
4. Data Augmentation
5. Multi-channel Transfer Learning
6. Deep Learning Training
7. Classical ML Training
8. Model Evaluation
9. Controlled Ablation Study
10. Comparative Analysis

---

## 📈 Evaluation Metrics

- Precision
- Recall
- F1-Score
- Mean IoU
- PR-AUC
- ROC-AUC
- Accuracy

---

## 🏆 Results

### Best Deep Learning Model

| Metric | Score |
|---------|-------|
| F1 Score | **0.7615** |
| mIoU | **0.6148** |
| Accuracy | **98.98%** |
| PR-AUC | **0.8400** |

### Best Classical ML Model

- Soft Voting Ensemble
- F1 Score: **0.7405**
- PR-AUC: **0.819**

The study demonstrates that carefully engineered classical machine learning models can perform remarkably close to sophisticated deep learning architectures while requiring significantly lower computational resources.

---

## 📂 Repository Structure

```
├── dataset/
├── notebooks/
│   └── training.ipynb
├── models/
├── results/
├── figures/
├── utils/
├── requirements.txt
└── README.md
```

---

## 💻 Installation

```bash
git clone https://github.com/yourusername/Landslide-Detection.git

cd Landslide-Detection

pip install -r requirements.txt
```

---

## ▶ Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebook and execute the cells sequentially.

---

## 🎯 Future Improvements

- Vision Transformers (ViT)
- Swin Transformer
- EfficientNet Backbone
- Explainable AI (Grad-CAM)
- Real-time Deployment
- Web-based Prediction Dashboard

---

## 👨‍💻 Authors

**Tuhin Ghosh**

B.Tech Computer Science & Engineering

Netaji Subhash Engineering College

---

## 📜 License

This project is developed for academic and research purposes.
