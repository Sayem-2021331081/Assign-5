# 📊 Assignment 05: Feature Engineering, Data Preparation & Regression Modeling

This repository contains my solution for **Assignment 05**, where I cleaned a messy student dataset, performed feature engineering, prepared the data correctly, and built both **Linear Regression** and **Logistic Regression** models using Scikit-learn.

The main objective of this assignment was to follow a complete machine learning workflow while avoiding common mistakes such as **data leakage**.

---

## 📁 Dataset

**Dataset:** `student_dataset_dirty.csv`

- Rows: **10,000**
- Columns: **15**

The dataset contains student information including demographic details, attendance, study habits, subject scores, internet access, and exam results.

---

# 📌 Project Workflow

## 1. Data Cleaning

The dataset contained several real-world data quality issues, including:

- Missing values
- Duplicate Student IDs
- Incorrect data types
- Invalid numeric values
- Inconsistent categorical labels
- Extreme outliers

Cleaning steps included:

- Removed duplicate student records
- Converted numeric columns to correct data types
- Standardized inconsistent categorical values
- Fixed invalid values
- Handled missing values using different strategies
  - Median for numerical features
  - Mode for categorical features
- Treated outliers using the **IQR (Interquartile Range)** clipping method

---

## 2. Preventing Data Leakage

To follow proper machine learning practices:

- Train-Test Split was performed **before**
  - Scaling
  - Imputation
  - Feature transformation

This ensures that no information from the test set leaks into the training process.

---

## 3. Feature Engineering

Several new features were created to improve model performance.

Examples include:

- **Average_Score**
- **Study_Efficiency**
- **Attendance_Category**

Categorical variables were encoded using appropriate encoding techniques.

Numerical features were scaled using Scikit-learn scalers.

Basic feature selection was performed using correlation analysis.

---

## 4. Linear Regression

### Target Variable

`Total_Score`

The following subject scores were intentionally excluded:

- Math_Score
- Science_Score
- English_Score

Since **Total_Score is directly calculated from these subject scores**, including them would introduce target leakage and make the model unrealistic.

The Linear Regression section includes:

- Train/Test split (80:20)
- Model training
- Model evaluation
- Actual vs Predicted visualization
- Coefficient interpretation

---

## 5. Logistic Regression

### Target Variable

`Result`

The target column contained inconsistent labels such as:

- PASS
- Pass
- pass
- P
- FAIL
- Fail
- fail
- F

These labels were cleaned and converted into binary values before training.

The Logistic Regression workflow includes:

- Stratified Train/Test Split
- Class imbalance analysis
- Model training
- Performance evaluation
- Interpretation of important coefficients using log-odds and odds

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

# 📂 Repository Structure

```
Assignment05/
│
├── student_dataset_dirty.csv
├── Assignment05.ipynb
├── Assignment05.pdf
├── README.md
└── images/
    ├── actual_vs_predicted.png
    └── ...
```

---

# 📈 Machine Learning Concepts Covered

- Data Cleaning
- Missing Value Imputation
- Outlier Handling
- Feature Engineering
- Feature Scaling
- One-Hot Encoding
- Label Encoding
- Feature Selection
- Train-Test Split
- Data Leakage Prevention
- Linear Regression
- Logistic Regression
- Model Interpretation

---

# 📚 Learning Outcomes

Through this assignment, I learned how to:

- Clean messy real-world datasets
- Build a proper preprocessing pipeline
- Engineer meaningful features
- Avoid data leakage
- Train regression and classification models
- Interpret model coefficients instead of only checking accuracy
- Apply good machine learning practices using Scikit-learn

---

## 🚀 How to Run

1. Clone the repository

```bash
git clone https://github.com/your-username/Assignment05.git
```

2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Open the notebook

```bash
jupyter notebook Assignment05.ipynb
```

or open it using VS Code.

---

## 👨‍💻 Author

**Sayem Shuvo**

CSE Undergraduate  
Shahjalal University of Science and Technology (SUST)

---

> This project was completed as part of a Machine Learning coursework assignment to practice data preprocessing, feature engineering, regression modeling, and proper machine learning workflow.
