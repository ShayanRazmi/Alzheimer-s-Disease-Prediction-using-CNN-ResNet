<h1 align="center">
🧠 Alzheimer's Disease Prediction using CNN & ResNet
</h1>

<p align="center">
Deep Learning-Based MRI Classification for Early Alzheimer's Detection
</p>

<p align="center">
<img src="https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python">
<img src="https://img.shields.io/badge/TensorFlow-DeepLearning-orange?style=for-the-badge&logo=tensorflow">
<img src="https://img.shields.io/badge/Keras-CNN-red?style=for-the-badge&logo=keras">
<img src="https://img.shields.io/badge/ResNet-MedicalImaging-black?style=for-the-badge">
</p>

---

## 📌 Overview

This project presents a deep learning framework for early Alzheimer's disease prediction using MRI brain imaging data. The study investigates the performance of Convolutional Neural Networks (CNNs) and ResNet-based architectures for medical image classification.

The project focuses on improving classification performance under heterogeneous imaging conditions while addressing common deep learning challenges such as limited training data and overfitting.

---

## 🧠 Implemented Models

### CNN Architectures
- Two-layer CNN model
- Five-layer CNN model

### ResNet Architectures
- ResNet model with 9 residual layers
- Deep ResNet model with 64 residual layers

The models were implemented and trained using Python, TensorFlow, and Keras for MRI image classification.

---

## ⚙️ Deep Learning Pipeline

The workflow of the project includes:

✔ MRI image preprocessing  
✔ Data normalization  
✔ CNN feature extraction  
✔ Residual learning with ResNet  
✔ Model training and validation  
✔ Classification performance evaluation  

---

## 📊 Model Results

| Model | Test Accuracy |
|---|---:|
| Two-layer CNN | 98.67% |
| Two-layer Dense Network | 44.53% |
| Five-layer Dense Network | 58.28% |
| ResNet | Trained and evaluated |

The two-layer CNN achieved the strongest recorded test accuracy in the available experiments, reaching **98.67%** on the test set.

The project also investigated the impact of heterogeneous MRI data and limited dataset size on model performance and generalization capability.

---

## 📊 Visual Results

### Sample MRI Input

<img width="151" height="178" alt="MRI2" src="https://github.com/user-attachments/assets/06593ec6-6727-4e3e-a2e7-a8f1050715d2" />
<img width="151" height="178" alt="MRI" src="https://github.com/user-attachments/assets/1ea06051-6e6a-4033-ada2-9db2289d7fc7" />

---

### CNN Training Performance

<p align="center">
  <img src="figures/cnn_training_results.png" width="750">
</p>

---

### CNN Accuracy Results

<p align="center">
  <img src="figures/cnn_accuracy_results.png" width="750">
</p>

---

## 📓 Jupyter Notebook

The complete implementation and experiments are available in the notebook below:

➡️ [View Jupyter Notebook](notebook/alzheimers_cnn_resnet.ipynb)

---

## 🛠️ Technologies Used

| Category | Tools |
|---|---|
| Programming | Python |
| Deep Learning | TensorFlow, Keras |
| Computer Vision | CNN, ResNet |
| Data Processing | NumPy, Pandas |
| Visualization | Matplotlib |
| ML Utilities | Scikit-learn |
| Development | Jupyter Notebook |

---

## 📂 Repository Structure

```bash
├── notebook/
│   └── alzheimers_cnn_resnet.ipynb
│
├── figures/
│   ├── cnn_training_results.png
│   ├── cnn_accuracy_results.png
│   └── sample_mri_image.png
│
├── README.md
└── requirements.txt
```

---

## 🚀 Running the Project

Install the required libraries:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

---

## 📈 Future Improvements

- Transfer learning optimization
- Hyperparameter tuning
- Explainable AI (XAI) integration
- Larger MRI datasets
- Clinical deployment interface

---

## 👨‍💻 Author

**Shayan Razmi**  
Business Data Analyst at :contentReference[oaicite:0]{index=0}  
UBC Industrial Engineering
