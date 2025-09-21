
# Customer Churn Prediction

This project focuses on predicting customer churn (whether a customer will leave the company or not) using machine learning models. The dataset used is the Telco Customer Churn dataset, which contains demographic, account, and usage details of telecom customers.

The goal is to analyze the dataset, perform feature engineering, handle class imbalance, and train different machine learning models to achieve the best possible prediction performance.


## 📌 Features

- Data Cleaning & Preprocessing

- Handling missing values and converting categorical features using Label Encoding

- Exploratory Data Analysis (EDA) with Seaborn & Matplotlib (histograms, boxplots, correlation heatmaps, countplots)

- Handling class imbalance using SMOTE

- Model training with:

  - Decision Tree

  - Random Forest

  - XGBoost

- Hyperparameter Tuning using RandomizedSearchCV

- Model Evaluation with:

  - Accuracy Score

  - Confusion Matrix

  - Classification Report (Precision, Recall, F1-score)

  - ROC AUC Score

## 📂 Dataset
The project uses the Telco Customer Churn dataset:
```bash
WA_Fn-UseC_-Telco-Customer-Churn.csv
```
You can download it from Kaggle
.
## 🛠️ Installation & Requirements

Make sure you have Python 3.7+ installed. Then, install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn xgboost
```

## ▶️ Usage
1. Clone this repository:

```bash
git clone https://github.com/Abdullah0Aslam/Customer_Churn_Prediction.git
cd Customer_Churn_Prediction

```
2. Place the dataset (WA_Fn-UseC_-Telco-Customer-Churn.csv) in the Data/ folder.

3. Run the Jupyter Notebook or Python script:
```bash
python Customer_Churn_Prediction.py
```
4. The script will:

- Preprocess the dataset

- Balance classes using SMOTE

- Train models (Decision Tree, Random Forest, XGBoost)

- Display evaluation metrics
## 📊 Model Performance
- Random Forest (with hyperparameter tuning) gave the best results.

- Metrics include:

  - Accuracy

  - Precision, Recall, F1-score

  - ROC AUC Score

## 🚀 Technologies Used

- Python

- NumPy

- Pandas

- Matplotlib

- Seaborn

- Scikit-learn
- Imbalanced-learn (SMOTE)

- XGBoost


## 🤝 Contribution

Contributions are welcome!

- Fork this repository

- Create a new branch - (feature-branch)

- Commit your changes

- Open a Pull Request

