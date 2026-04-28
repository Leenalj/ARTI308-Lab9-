# 🌳 Decision Trees & Random Forest - Loan Prediction Project

## 📌 Overview

This project explores loan data from Lending Club to predict whether a borrower will fully repay their loan or not.

Using machine learning models such as **Decision Trees** and **Random Forest**, we analyze borrower features and build a classification model to assist investors in making better decisions.

---

## 📂 Dataset

The dataset contains historical loan data (2007–2010) with cleaned values.

### 🔑 Features include:

* **credit.policy** – Whether the borrower meets LendingClub criteria (1 = Yes, 0 = No)
* **purpose** – Reason for the loan (credit_card, debt_consolidation, etc.)
* **int.rate** – Interest rate of the loan
* **installment** – Monthly payment amount
* **log.annual.inc** – Log of annual income
* **dti** – Debt-to-income ratio
* **fico** – Credit score
* **days.with.cr.line** – Credit history length
* **revol.bal** – Revolving balance
* **revol.util** – Credit utilization rate
* **inq.last.6mths** – Recent credit inquiries
* **delinq.2yrs** – Past delinquencies
* **pub.rec** – Public records (bankruptcy, etc.)

### 🎯 Target Variable:

* **not.fully.paid** – Whether the loan was not fully paid (1 = Yes, 0 = No)

---

## 🔍 Exploratory Data Analysis (EDA)

Performed data visualization to understand patterns:

* Distribution of **FICO scores**
* Loan outcomes based on **credit policy**
* Count of loans by **purpose**
* Relationship between:

  * FICO score & interest rate
  * Loan status & borrower characteristics

Tools used:

* `Matplotlib`
* `Seaborn`
* `Pandas`

---

## ⚙️ Data Preprocessing

* Converted categorical variables (e.g., `purpose`) into dummy variables
* Split data into **training** and **testing** sets
* Prepared features for model training

---

## 🤖 Models Used

### 1. Decision Tree Classifier

* Simple and interpretable model
* Helps understand decision rules

### 2. Random Forest Classifier 🌲🌲🌲

* Ensemble method combining multiple trees
* Provides higher accuracy and reduces overfitting

---

## 📊 Model Evaluation

Models were evaluated using:

* **Confusion Matrix**
* **Classification Report**

  * Precision
  * Recall
  * F1-score

---

## 🛠️ Technologies Used

* Python 🐍
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 🚀 How to Run

1. Clone the repository:

```bash
git clone https://github.com/your-username/your-repo-name.git
```

2. Navigate to the project folder:

```bash
cd your-repo-name
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Run the notebook:

```bash
jupyter notebook
```

---

## 💡 Key Insights

* Higher **FICO scores** generally lead to lower interest rates
* Borrowers with certain loan purposes show higher default risk
* Random Forest performs better than Decision Trees in prediction accuracy

---

## 📎 Future Improvements

* Hyperparameter tuning
* Feature engineering
* Try advanced models (XGBoost, Gradient Boosting)
* Deploy as a web app


Dataset inspired by LendingClub historical data.
