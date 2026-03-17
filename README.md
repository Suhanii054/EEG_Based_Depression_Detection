# 🧠 EEG-Based Depression Detection

## 📄 Overview
This repository contains the implementation and research work for **EEG-Based Depression Detection** using machine learning and deep learning techniques.

The project focuses on analyzing electroencephalography (EEG) signals to provide an objective and data-driven approach for detecting **Major Depressive Disorder (MDD)**.

---

## 🎯 Objective
Traditional diagnosis of depression relies heavily on subjective clinical assessments. This project aims to:
- Provide **objective diagnosis support**
- Leverage **EEG signal analysis**
- Compare **Machine Learning vs Deep Learning approaches**

---

## 📊 Dataset
- **Dataset Used:** MODMA (Multi-Modal Open Dataset for Mental Disorder Analysis)
- **EEG Setup:** 128-channel EEG recordings
- **Participants:**
  - 26 with MDD
  - 29 Healthy Controls (HC)

---

## ⚙️ Methodology

### 🔹 Data Preprocessing
- Band-pass filtering  
- Notch filtering  
- Artifact removal using:
  - ICA (Independent Component Analysis)
  - CAR (Common Average Referencing)
- Signal segmentation into 2-second epochs  

---

### 🔹 Machine Learning Models
- Logistic Regression  
- Random Forest  
- XGBoost  

**Features used:**
- Time-domain features (mean, standard deviation, skewness, kurtosis, etc.)  
- Frequency-domain features (Power Spectral Density across EEG bands)  

---

### 🔹 Deep Learning Model

#### CNN-BiLSTM Hybrid Model
- CNN → Extracts spatial features from EEG channels  
- BiLSTM → Captures temporal dependencies  
- Dense layers → Final classification  

---

## 📈 Results

| Model                | Accuracy |
|---------------------|---------|
| Logistic Regression | 87.7%   |
| Random Forest       | 92.7%   |
| XGBoost             | 94.8%   |
| **CNN-BiLSTM**      | **96.2%** |

**Conclusion:**  
The CNN-BiLSTM model outperforms traditional methods by effectively capturing **spatiotemporal EEG patterns**.

---

## 🧪 Evaluation Metrics
- Accuracy  
- Precision  
- Recall  
- F1-Score  
- ROC-AUC  

---

## 🔍 Key Insights
- Deep learning models outperform traditional ML on EEG data  
- CNN-BiLSTM captures **non-linear and non-stationary patterns** effectively  
- Proper preprocessing significantly improves performance  

---

## ⚠️ Limitations
- Limited dataset size  
- Low interpretability (black-box nature)  
- Results depend on preprocessing techniques  

---

## 🚀 Future Work
- Model explainability using SHAP and Grad-CAM  
- Cross-subject validation  
- Multi-modal data integration (EEG + behavioral data)  
- Lightweight models for real-time deployment  

---

## 👩‍💻 Authors
- Suhani Acharya  
- Jalpa Patel  
- Hitarth Shah  
- Divya Jaisansaria   

---

## 📌 Conclusion
This project demonstrates that hybrid deep learning models can significantly improve depression detection using EEG signals, contributing toward more reliable and objective mental health diagnostics.

---

## ⭐ Support
If you found this project useful, consider giving it a star ⭐
