# 🧠 Fake Review Detection using RoBERTa + GRU

## 📌 Project Overview
This project builds an **AI-powered Fake Review Detection System** using a hybrid deep learning architecture that combines **RoBERTa Transformer** with a **Bidirectional GRU** network.

The model analyzes textual reviews and predicts whether a review is:

- **0 → Fake Review**
- **1 → Genuine Review**

The system uses **hyperparameter tuning with Optuna**, **experiment tracking with MLflow**, and **deep learning with PyTorch** to achieve high accuracy and robust performance.

---

## 🎯 Objectives
- Detect deceptive online reviews automatically  
- Improve trust in e-commerce platforms  
- Build a scalable NLP deep learning pipeline  
- Implement explainable and optimized transformer-based architecture  

---

## 🏗️ Model Architecture

### 🔹 Hybrid Deep Learning Model
The architecture combines:

1. **RoBERTa Transformer**
   - Extracts contextual embeddings from review text
   - Pre-trained on large language corpus

2. **Bidirectional GRU**
   - Learns sequential patterns
   - Captures forward and backward dependencies

3. **Fully Connected Neural Network**
   - Batch Normalization
   - Dropout Regularization
   - Final Softmax Classification

---

## 📂 Dataset

Two datasets were used:

### Dataset 1
- Opspam Reviews Dataset
- Contains hotel reviews labeled as deceptive or genuine

### Dataset 2
- Deceptive Opinion Dataset
- Contains labeled deceptive and truthful reviews

---

## ⚙️ Tech Stack

### 🔹 Programming Language
- Python

### 🔹 Deep Learning Framework
- PyTorch

### 🔹 NLP & Transformers
- Hugging Face Transformers
- RoBERTa

### 🔹 Hyperparameter Optimization
- Optuna

### 🔹 Experiment Tracking
- MLflow

### 🔹 Data Processing & Visualization
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn

---

## 📦 Installation

### Step 1: Clone Repository
```bash
git clone https://github.com/yourusername/fake-review-detection-roberta-gru.git
cd fake-review-detection-roberta-gru
