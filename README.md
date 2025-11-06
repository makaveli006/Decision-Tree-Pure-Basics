# ❤️ Heart Failure Prediction using Decision Tree 🌳

## 📘 Overview

This project uses a **Decision Tree Classifier** to predict the likelihood of a heart failure event based on clinical data. It includes data preprocessing, model training, and evaluation using Python and scikit-learn.

---

## 🧠 Technologies Used

- 🐍 Python
- 📊 Pandas & NumPy
- ⚙️ Scikit-learn
- 🌲 Decision Tree Classifier

---

## 📂 Dataset

The dataset used is **heart_failure_clinical_records_dataset.csv**, containing patient health records such as:

- Age
- Anaemia
- Creatinine phosphokinase
- Ejection fraction
- Serum creatinine
- High blood pressure
- ...and more

Target variable: **`DEATH_EVENT`** (1 = death occurred, 0 = survived)

---

## ⚙️ Steps in the Project

1. 📥 **Load the dataset**
2. 🔍 **Explore and clean data** (check info & nulls)
3. ✂️ **Split data** into training and testing sets
4. 📏 **Standardize features** using `StandardScaler`
5. 🌳 **Train the model** with `DecisionTreeClassifier`
6. 🧾 **Evaluate performance** using accuracy and classification report

---

## 📈 Results

🎯 The model achieved an accuracy of around **XX%** (replace with your result).
