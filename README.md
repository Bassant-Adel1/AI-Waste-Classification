# ♻️ AI-Powered Waste Classification

An AI-based image classification system for automatically identifying and categorizing waste using Deep Learning and Transfer Learning.

## 📌 Project Overview

Waste management is a growing global challenge due to increasing waste generation and the difficulty of efficiently sorting different types of waste.

This project develops an intelligent image classification system capable of automatically classifying waste images into **9 predefined categories**.

The project compares a custom CNN trained from scratch with two Transfer Learning architectures:

- Custom CNN
- ResNet50
- EfficientNetV2B0

The models are evaluated using multiple performance metrics to identify the most effective architecture for automated waste classification.

---

## 🎯 Project Objectives

- Develop an automated waste image classification system.
- Classify waste into 9 predefined categories.
- Build a baseline CNN model from scratch.
- Apply Transfer Learning using ResNet50 and EfficientNetV2B0.
- Fine-tune the pretrained models to improve classification performance.
- Compare the models using multiple evaluation metrics.
- Select the best-performing model for the final classification system.

---

## 📊 Dataset

The project uses a waste image dataset obtained from **Kaggle**.

The dataset contains images belonging to 9 waste categories:

1. Cardboard
2. Food Organics
3. Glass
4. Metal
5. Miscellaneous Trash
6. Paper
7. Plastic
8. Textile Trash
9. Vegetation

The dataset was divided into training, validation, and testing subsets.

> The original dataset is not included in this repository due to its size. Please refer to the dataset source used in the project.

---

## 🔄 Project Pipeline

The overall workflow consists of the following stages:

1. Dataset Collection
2. Data Preprocessing
3. Data Preparation
4. Baseline CNN Training
5. Baseline Evaluation
6. Transfer Learning
7. Two-Stage Fine-Tuning
8. Final Model Evaluation
9. Model Comparison
10. Best Model Selection
11. Final Waste Classification System

---

## 🧹 Data Preprocessing

The image data was prepared before model training using the following steps:

- Image resizing to **224 × 224 pixels**
- Pixel normalization / backbone-specific preprocessing
- Label encoding
- Train / validation / test split
- Data augmentation on the training set only
- Class weight calculation to handle class imbalance
- TensorFlow `tf.data` pipeline
- Batching, caching, and prefetching

### Data Augmentation

Training images were augmented using transformations such as:

- Random horizontal flip
- Random rotation
- Random zoom
- Random translation

---

## 🧠 Models

### 1. Custom CNN

A custom Convolutional Neural Network was developed and trained from scratch as the baseline model.

The baseline model provides a reference point for evaluating whether pretrained architectures can achieve a significant improvement in classification performance.

### 2. ResNet50

ResNet50 is a pretrained deep convolutional neural network based on residual connections.

Transfer Learning was applied by initially freezing the pretrained backbone and training the classification head, followed by fine-tuning selected backbone layers.

### 3. EfficientNetV2B0

EfficientNetV2B0 is a modern convolutional architecture designed to achieve a strong balance between accuracy and computational efficiency.

The model was used as a Transfer Learning backbone and fine-tuned on the waste classification dataset.

---

## 🔧 Transfer Learning & Fine-Tuning

The Transfer Learning models were trained using a two-stage strategy.

### Stage 1 — Feature Extraction

The pretrained backbone was frozen while the newly added classification head was trained.

### Stage 2 — Fine-Tuning

Selected layers from the backbone were unfrozen and fine-tuned using a smaller learning rate.

This allows the pretrained models to adapt their learned visual features to the specific characteristics of waste images while reducing the risk of destroying useful pretrained representations.

---

## ⚙️ Training Configuration

The models were trained using TensorFlow / Keras.

Key training components included:

- Adam optimizer for the initial training stage
- AdamW optimizer during fine-tuning
- Categorical Cross-Entropy loss
- Label smoothing
- Class weights
- Early Stopping
- ReduceLROnPlateau
- Model Checkpointing

---

## 📈 Results

The final models were evaluated on the test set using Accuracy, Precision, Recall, F1-score, and AUC-ROC.

| Model | Accuracy | Macro F1 | AUC-ROC |
|---|---:|---:|---:|
| Custom CNN | 52.95% | 0.516 | 0.869 |
| ResNet50 | 87.36% | 0.883 | 0.987 |
| **EfficientNetV2B0** | **89.75%** | **0.901** | **0.991** |

### Best Model

**EfficientNetV2B0** achieved the best overall performance.

- Accuracy: **89.75%**
- Macro F1: **0.9007**
- AUC-ROC: **0.9912**

The results demonstrate the significant advantage of Transfer Learning over training a custom CNN from scratch for this dataset.

---

## 🔍 Error Analysis

The models showed different misclassification patterns across waste categories.

The most challenging category was **Miscellaneous Trash**, which contains visually heterogeneous items.

Other common confusions occurred between visually similar categories such as:

- Plastic ↔ Metal
- Food Organics ↔ Vegetation

EfficientNetV2B0 reduced several of these classification errors compared with the baseline CNN.

---

## 🏆 Model Comparison

The comparison indicates that **EfficientNetV2B0** provides the strongest overall balance between:

- Classification accuracy
- Macro F1-score
- AUC-ROC
- Model efficiency

Therefore, EfficientNetV2B0 was selected as the final model for the waste classification system.

---

## 🛠️ Technologies

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook
- Kaggle

---

## 🚀 Deployment

The trained model can be integrated into an image-based waste classification application.

The final system receives a waste image as input and predicts its corresponding waste category automatically.

---

## 👥 Project Team

Developed as a team project focusing on Artificial Intelligence, Deep Learning, and automated waste classification.

---

## 📚 Project Highlights

This project demonstrates practical applications of:

- Computer Vision
- Convolutional Neural Networks
- Transfer Learning
- Fine-Tuning
- Image Data Augmentation
- Model Evaluation
- Error Analysis
- Automated Waste Classification
