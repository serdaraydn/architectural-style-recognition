# Architectural Style Recognition from Images
### CNN-Based Image Classification with Transfer Learning

This project focuses on recognizing architectural styles from images
using Convolutional Neural Networks (CNN) and transfer learning techniques.

The study was developed as part of the **Computer Vision and Imaging Systems**
course project.

---

## 📌 Project Overview

Architectural style recognition is a challenging computer vision problem
due to similarities between styles, variations in lighting, viewpoints,
and building materials.

In this project:
- A deep learning-based image classification system was developed
- Pretrained CNN models were fine-tuned using architectural images
- Performance was evaluated using accuracy, precision, recall, F1-score,
  and confusion matrices

---

## 🧠 Model & Methodology

- **Architecture:** ResNet (Transfer Learning)
- **Framework:** PyTorch
- **Loss Function:** CrossEntropyLoss (with class weighting)
- **Optimization:** Adam Optimizer
- **Training Strategy:**
  - Two-stage fine-tuning
  - Early stopping
  - Learning rate scheduling

---

## 🏛️ Architectural Styles (Classes)

The model classifies images into **9 architectural styles**:

- 21st Century  
- Baroque  
- Classical  
- Early Christian / Medieval  
- Eclecticism  
- Modernism  
- Neoclassicism  
- Renaissance and Colonialism  
- Revivalism  

---

## 📊 Results

- **Overall Accuracy:** ~0.86 – 0.91
- **Evaluation Metrics:**
  - Precision
  - Recall
  - F1-score
- **Visual Analysis:**
  - Confusion Matrix (Raw & Normalized)
  - Correctly classified samples
  - Misclassified samples

Sample outputs are available in the `outputs/` directory.

---

## 📁 Dataset

The dataset used in this project is **not included** in this repository
due to GitHub size limitations.

- **Dataset Name:** Architectural Styles & Periods Dataset
- **Source:** Kaggle
- **Link:** https://www.kaggle.com/datasets/gustavoachavez/architectural-styles-periods-dataset

Please refer to `dataset/README.md` for details.

---

## 🚀 How to Run the Project

1. Clone the repository
2. Download the dataset from Kaggle
3. Place the dataset in the `dataset/` directory
4. Open and run:

