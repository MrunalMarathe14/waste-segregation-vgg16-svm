# 🗑️ Waste Segregation Model using SVM + VGG16 Feature Extraction

> A comparative ML study classifying waste into 5 categories — achieving **88% accuracy** using SVM with VGG16 feature extraction, outperforming CNN and Random Forest.

---

## 📌 Overview

Improper waste segregation is a major environmental challenge. This project builds and compares three machine learning models — **CNN**, **SVM**, and **Random Forest** — for automated image-based waste classification.

The winning approach: **VGG16 for deep feature extraction + SVM for classification**, which outperformed standalone deep learning (CNN) on this dataset.

---

## 🗂️ Waste Categories

| Category    | Recycling Notes                        |
|-------------|----------------------------------------|
| 🟫 Cardboard | High recyclability                    |
| 🟦 Glass     | Infinitely recyclable                 |
| 🔩 Metal     | Requires smelting/processing          |
| 🧴 Plastic   | Needs category-specific recycling     |
| 🗃️ Scrap     | Mixed material, hardest to recycle    |

---

## 🧠 Models Compared

| Model              | Accuracy | Precision | Recall | F1-Score |
|--------------------|----------|-----------|--------|----------|
| CNN                | 73.2%    | 0.60      | 0.68   | 0.68     |
| SVM                | 76.0%    | 0.77      | 0.75   | 0.76     |
| Random Forest      | 75.4%    | 0.73      | 0.72   | 0.73     |
| **SVM + VGG16**    | **88%**  | —         | —      | —        |

---

## 🏗️ Architecture

### 1. CNN
- 3 convolutional layers + max-pooling + dropout
- Softmax output layer
- Optimizer: Adam | Loss: Categorical Cross-Entropy | Epochs: 50

### 2. SVM
- Kernel: RBF (Radial Basis Function)
- Input: Flattened raw image pixels

### 3. Random Forest
- 100 decision trees
- Splitting criterion: Gini Impurity

### 4. SVM + VGG16 ⭐ (Best)
- **VGG16** pre-trained on ImageNet used as feature extractor
- Extracted feature maps flattened → fed into SVM (RBF kernel)
- Reduces image complexity while preserving visual patterns

---

## 📊 Dataset

- Images labeled across 5 waste categories
- **80% training / 20% testing** split
- Preprocessing:
  - Pixel normalization to `[0, 1]`
  - Augmentation: rotation, flipping, zoom (for CNN)

---

## ⚙️ Tech Stack

| Tool / Library  | Purpose                        |
|-----------------|--------------------------------|
| Python          | Core language                  |
| TensorFlow/Keras| CNN model + VGG16 feature extraction |
| Scikit-learn    | SVM, Random Forest, metrics    |
| NumPy / Pandas  | Data handling                  |
| Matplotlib      | Confusion matrix visualization |

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/waste-segregation-vgg16-svm.git
cd waste-segregation-vgg16-svm

# Install dependencies
pip install -r requirements.txt

# Run the SVM + VGG16 model
python svm_vgg16.py

# Run the CNN model
python cnn_model.py
```

---

## 📁 Project Structure

```
waste-segregation-vgg16-svm/
│
├── dataset/                  # Waste image dataset
├── models/
│   ├── cnn_model.py          # CNN architecture & training
│   ├── svm_model.py          # SVM with raw features
│   ├── random_forest.py      # RF model
│   └── svm_vgg16.py          # SVM + VGG16 (best model)
├── results/
│   ├── confusion_matrices/   # Confusion matrix plots
│   └── metrics.csv           # Model performance comparison
├── report/
│   └── AIES_Mini_Project_Report.pdf
├── requirements.txt
└── README.md
```

---

## 📈 Key Findings

- **SVM + VGG16 achieved 88% accuracy** — highest among all models tested
- CNNs underperformed due to **limited dataset size** (need large data to generalize)
- SVM handles high-dimensional feature spaces efficiently with **less compute overhead**
- RBF kernel provided effective non-linear decision boundaries for separating waste categories

---

## 🔭 Future Scope

- [ ] Hybrid CNN + SVM pipeline
- [ ] Larger & more diverse dataset collection
- [ ] Real-time deployment on edge/IoT devices (smart bins)
- [ ] Transfer learning with ResNet / MobileNet
- [ ] Multi-label classification for composite waste materials

---

## 👥 Authors


| Mrunal Marathe     | MIT World Peace University, Pune     |
| Anamika Jain       | Professor, MIT World Peace University|
