# ❤️ Heart Disease Prediction using Machine Learning

## 📌 Project Overview

This project was developed as part of the **InternSpark Artificial Intelligence Internship (Task 1 - ML Classification Project)**.

The objective of this project is to predict whether a patient has heart disease using supervised machine learning algorithms based on various medical attributes.

---

## 🎯 Objectives

* Perform data preprocessing and exploratory data analysis.
* Build and evaluate machine learning classification models.
* Compare the performance of multiple algorithms.
* Identify the best-performing model using evaluation metrics.

---

## 📂 Dataset

The project uses the **Heart Disease Dataset**, which contains patient information such as:

* Age
* Sex
* Chest Pain Type
* Resting Blood Pressure
* Cholesterol
* Maximum Heart Rate
* Exercise Induced Angina
* Thalassemia
* And other clinical features

**Target Variable:**

* **0** → No Heart Disease
* **1** → Heart Disease

---

## 🛠️ Technologies Used

* Python 3
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Jupyter Notebook
* Visual Studio Code
* GitHub

---

## 📊 Exploratory Data Analysis

The following visualizations were created:

* Histogram
* Box Plot
* Scatter Plot
* Bar Chart

These plots helped in understanding the distribution and relationships within the dataset.

---

## 🤖 Machine Learning Models

### Logistic Regression

* Accuracy: **81.97%**
* Precision: **68.75%**
* Recall: **64.71%**
* F1 Score: **66.67%**
* ROC-AUC Score: **76.67%**

### Random Forest Classifier

* Accuracy: **85.25%**
* Precision: **75.00%**
* Recall: **70.59%**
* F1 Score: **72.73%**
* ROC-AUC Score: **80.75%**

---

## 🔄 Cross Validation

A **5-Fold Cross Validation** was performed.

**Cross Validation Scores:**

* 0.8033
* 0.8361
* 0.7869
* 0.8667
* 0.8000

**Average Cross Validation Accuracy:**
**81.86%**

---

## 📈 Results

After comparing both models, **Random Forest Classifier** achieved better performance than Logistic Regression across all evaluation metrics.

Therefore, Random Forest was selected as the final model for heart disease prediction.

---

## 📁 Project Structure

```text
Heart-Disease-Prediction/
│
├── dataset/
├── notebook/
├── report/
├── screenshots/
├── model/
└── README.md
```

---

## 🚀 Future Improvements

* Hyperparameter tuning for better performance.
* Deploy the model using Flask or FastAPI.
* Build a web interface for real-time predictions.
* Test on larger healthcare datasets.

---

## 👩‍💻 Author

**SaaiPoojjaSrree Mogilinedi**

Artificial Intelligence Intern

InternSpark
