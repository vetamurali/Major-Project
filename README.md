# 🧠 Brain Tumor Detection Using Deep Learning (CNN)

## 📌 Overview

This project presents a deep learning-based approach for automated brain tumor detection using MRI images. A Convolutional Neural Network (CNN) is designed to classify brain MRI scans into two categories:

- Tumor
- No Tumor

The objective of this project is to assist in early detection by providing a fast and reliable automated classification system that can support medical diagnosis.

The model is trained and evaluated on a publicly available brain MRI dataset and demonstrates strong performance on unseen test data.

---

## 📂 Dataset

This project uses the **Brain Tumor MRI Dataset by Siamak Tahmasbi** available on Kaggle:

🔗 https://www.kaggle.com/datasets/siamaktahmasbi/brain-tumor-dataset

### Dataset Details

- **Total Images:** 7,023 brain MRI scans
- **Classes:**
  - With Tumor
  - Without Tumor
- **Tumor Types Included:**
  - Glioma
  - Meningioma
  - Pituitary Tumor

Although multiple tumor types exist in the dataset, this project performs **binary classification**, grouping all tumor types into a single **Tumor** class.

### Dataset Split Used in This Project

The dataset was reorganized and split into:

- 70% Training Data
- 15% Validation Data
- 15% Testing Data

This split ensures proper evaluation and helps reduce overfitting.

---

## ⚙️ Technologies Used

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

---

## 🧠 Model Architecture

The model is built using a custom Convolutional Neural Network (CNN):

- Conv2D + ReLU Activation
- MaxPooling Layers
- Dropout Layer (Regularization)
- Flatten Layer
- Dense Layer
- Output Layer (Sigmoid Activation)

### Training Configuration

- **Loss Function:** Binary Crossentropy
- **Optimizer:** Adam
- **Input Size:** 224 × 224
- **Batch Size:** 32
- Early Stopping enabled
- Model Checkpoint used for best model saving

---

## 🔄 Project Workflow

1. Dataset extraction and organization
2. Image preprocessing and normalization
3. Data augmentation (zoom, flipping)
4. Dataset splitting (Train / Validation / Test)
5. CNN model training
6. Model evaluation on unseen test data
7. Prediction on new MRI images

---

## 📊 Results

- **Test Accuracy:** 95.18%
- Stable training and validation performance
- Reduced overfitting using augmentation, dropout, and early stopping

The model successfully classifies MRI images into tumor and non-tumor categories with high reliability.

---

## 🖼️ Sample Prediction

The trained model can load new MRI images and predict whether a tumor is present or not.

Example output:


`The MRI is having a tumor`
or 
`The MRI is not having a tumor`


---

## 🚀 Future Improvements

- Multi-class tumor classification
- Transfer learning (ResNet, EfficientNet)
- Confusion matrix and ROC-AUC evaluation
- Web deployment using Streamlit or Flask
- Integration with medical decision support systems
