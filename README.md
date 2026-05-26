# titanic-random-forest
🚀 Day 6 — AI Internship Journey

---

## 📌 Project Overview

This repository contains my Day 2 learning progress during my AI Internship.

I explored:
- Python for Machine Learning
- Data Preprocessing & Feature Engineering
- Handling Missing Values & Outliers
- Building a Random Forest Classifier
- Model Evaluation & Metrics

**Dataset used:**
Titanic Dataset

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Google Colab

---

## 📊 Topics Practiced

### ✅ Data Preprocessing
- Reading CSV files
- Handling null values (median imputation for Age, most-frequent for Cabin & Embarked)
- Dataset shape & statistical summary
- Dropping remaining NaN rows

### ✅ Encoding Categorical Variables
- `LabelEncoder` for Cabin
- `OrdinalEncoder` for Sex
- `LabelEncoder` for Embarked

### ✅ Outlier Treatment
- Visualizing outliers using Seaborn Boxplots
- Applying Winsorization (scipy `winsorize`) on Age, SibSp, Parch, Fare, Cabin

### ✅ Model Building
- Train-Test Split (80/20)
- Random Forest Classifier
  - `criterion='gini'`
  - `max_depth=10`
  - `n_estimators=100`

### ✅ Model Evaluation
- Accuracy Score
- Classification Report (Precision, Recall, F1-Score)
- Confusion Matrix
- Decision Tree visualization from the forest

---

## 📈 Results

| Metric | Score |
|--------|-------|
| Accuracy | **82.68%** |
| Precision (Class 0) | 0.84 |
| Precision (Class 1) | 0.81 |
| Recall (Class 0) | 0.88 |
| Recall (Class 1) | 0.76 |
| F1-Score (Macro Avg) | 0.82 |

**Confusion Matrix:**
```
[[92  13]
 [18  56]]
```

---

## 📂 Files Included

| File | Description |
|------|-------------|
| `titanic_rf.ipynb` | Google Colab notebook |
| `titanic.csv` | Dataset |
| `README.md` | Project documentation |

---

## 🎯 Internship Progress

This is Day 2 of my AI & Machine Learning journey. Building on the EDA skills from Day 1, I applied end-to-end preprocessing and trained my first classification model using Random Forest on the Titanic dataset. I will continue uploading my daily learning progress, projects, and experiments throughout the internship.

---

⭐ Connect With Me

Feel free to explore the repository and follow my learning journey.
