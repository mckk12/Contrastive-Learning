# Time Series Classification: Classical ML vs Contrastive Learning (TF-C)

This repository presents a comparison between **classical machine learning methods** and a **contrastive learning approach (TF-C)** for **multivariate time series classification** using accelerometer-based gesture data.

---

## 📌 Project Summary

**Objective**
- Compare traditional ML models with TF-C on time series data
- Apply feature engineering techniques to improve performance
- Analyze and visualize time series characteristics

**Methods**
- K-Nearest Neighbors
- Random Forest
- TF-C (Time-Frequency Consistency)

---

## 📊 Datasets

| Dataset | Purpose | Description |
|------|--------|------------|
| Gesture | Training / Evaluation | 8 gesture classes, 3D accelerometer data (X, Y, Z) |
| HAR | TF-C Pretraining | Human Activity Recognition dataset (from TF-C authors) |

---

## 🧠 Feature Engineering

- **Sliding Window Statistics**
  - Mean, median, std, variance, min, max
  - Window size: 20, step: 5
- **Seasonal Decomposition**
  - Trend + seasonal components
  - Period = 39
- **Normalization**
  - Applied to selected pipelines

---

## 📈 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score

---

## 📊 Results

### Classical ML – Test Set Performance

| Model | Features | Accuracy | F1-score | Notes |
|----|--------|---------|---------|------|
| KNN | Raw | Moderate | Moderate | Sensitive to noise and scaling |
| KNN | Sliding Window | High | High | Best classical performance |
| Random Forest | Raw | High (train) | Low (test) | Overfitting observed |
| Random Forest | Seasonal Decompose | Moderate | Moderate | Improved generalization |

### TF-C Model Performance

| Model | Pretraining | Fine-tuning | Performance |
|----|------------|------------|------------|
| TF-C (Original Paper) | HAR | Gesture | Strong results reported |
| TF-C (This project) | HAR | Gesture | Below expected |


> Exact values can be found and reproduced in `classic_methods.ipynb`.
---

## 📉 Visual Results

Example figures included in the notebook and presentation:
- Time series statistics per class and dimension
- Sliding window feature distributions
- 3D gesture mean visualization
- Model performance comparison plots

(See `classic_methods.ipynb` and `Final presentation.pdf`)

---

## 🧾 Key Conclusions

- Feature engineering significantly improves classical ML performance
- Random Forests may overfit without sufficient regularization
- TF-C performance is sensitive to dataset size and hyperparameters
- Simpler models can remain competitive with proper preprocessing

---

## 📚 References

- TF-C Paper: https://openreview.net/pdf?id=OJ4mMfGKLN  
- TF-C GitHub: https://github.com/mims-harvard/TFC-pretraining/tree/main

---

## 👥 Authors

- Mateusz Budzyński  
- Maciej Ciepiela  

Supervisor: Klaudia Balcer
