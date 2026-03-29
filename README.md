# A-IDAPS-FL: Adaptive Intelligent Distributed Attack Protection System

Machine Learning based **Intrusion Detection System** for detecting **DDoS attacks** using the **CIC-IDS2017 dataset**.

The project trains and compares **Random Forest** and **XGBoost** models to classify network traffic as **BENIGN** or **DDoS attack**.

---

## Dataset

Dataset used: **CIC-IDS2017**

File used in this project:

```
Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv
```

The dataset is **not included in this repository** due to large size.

Download from:
https://www.unb.ca/cic/datasets/ids-2017.html

---

## Dataset Summary

- Total Samples: **225,745**
- Features: **78**
- Classes: **BENIGN, DDoS**

---

## Models Used

- Random Forest
- XGBoost

Techniques used:

- StandardScaler (feature scaling)
- SMOTE (class balancing)
- Train/Test Split (80/20)

---

## Results

| Model         | Accuracy | Precision | Recall | F1 Score |
| ------------- | -------- | --------- | ------ | -------- |
| Random Forest | 99.99%   | 99.99%    | 99.99% | 99.99%   |
| XGBoost       | 99.99%   | 99.99%    | 99.99% | 99.99%   |

---

## Outputs Generated

The project generates:

- Confusion Matrix
- Performance Comparison Chart
- ROC Curve
- Saved ML Models

```
outputs/
├── 01_confusion_matrix.png
├── 02_performance_comparison.png
├── 03_roc_curve.png
├── rf_model.pkl
├── xgb_model.pkl
├── scaler.pkl
└── label_encoder.pkl
```

---

## Technologies

Python, Pandas, NumPy, Scikit-learn, XGBoost, SMOTE, Matplotlib, Seaborn.

---

## Author

**Tarkeshvar Mani**
Madan Mohan Malaviya University of Technology, Gorakhpur
