# HR Analytics – Predict Employee Attrition

## 📘 Project Overview

Employee attrition (resignation) is a major concern for organizations as it affects productivity, morale, and financial stability.
This project uses **data analytics and machine learning** to identify the key factors influencing employee attrition and to predict which employees are at a higher risk of leaving the organization.

By leveraging tools like **Python (Pandas, Seaborn, Scikit-learn)** and **Power BI**, this project provides data-driven insights and an interactive dashboard for HR teams to make informed retention decisions.

---

## 🎯 Objectives

* Perform exploratory data analysis (EDA) on HR data to identify major attrition trends.
* Build and evaluate a classification model to predict employee attrition.
* Visualize attrition metrics using Power BI dashboards.
* Explain model predictions using SHAP analysis for interpretability.
* Recommend actionable strategies to reduce attrition rates.

---

## 🧰 Tools and Technologies

| Category             | Tools/Packages Used                               |
| -------------------- | ------------------------------------------------- |
| Data Analysis        | Python, Pandas, NumPy                             |
| Data Visualization   | Seaborn, Matplotlib, Power BI                     |
| Machine Learning     | Scikit-learn (Logistic Regression, Decision Tree) |
| Model Explainability | SHAP (SHapley Additive exPlanations)              |
| Reporting            | Power BI, PDF Summary Report                      |

---

## 🧾 Dataset

* **File:** `HR-Employee-Attrition.csv`
* **Description:** Contains employee information such as demographics, job role, income, satisfaction, and attrition status.
* **Target Variable:** `Attrition` (Yes/No)

**Key Columns:**
`Age`, `Department`, `DistanceFromHome`, `Education`, `JobRole`,
`MonthlyIncome`, `JobSatisfaction`, `OverTime`, `YearsAtCompany`, `Attrition`

---

## ⚙️ Steps Involved

### 1️⃣ Data Loading and Preprocessing

* Imported CSV data into Python using Pandas.
* Checked for null values, encoded categorical columns, and normalized numeric features.

### 2️⃣ Exploratory Data Analysis (EDA)

* Explored attrition by department, salary band, and satisfaction level.
* Visualized trends using Seaborn and Matplotlib.
* Identified key factors such as overtime, monthly income, and years at company.

### 3️⃣ Model Development

* Split the data into training and test sets.
* Trained **Logistic Regression** and **Decision Tree** models.
* Evaluated using **Accuracy**, **Precision**, **Recall**, and **Confusion Matrix**.

### 4️⃣ SHAP Value Analysis

* Applied SHAP to explain how each feature contributed to attrition predictions.
* Identified top influencing features such as overtime, salary, and job satisfaction.

### 5️⃣ Power BI Dashboard

* Built an interactive Power BI dashboard including:

  * KPI cards (Total Employees, Attrition Rate, Employees Left)
  * Department-wise and Salary Band-wise Attrition Charts
  * Job Role & Education Insights
  * Slicers for Gender, Job Level, and Department filters

### 6️⃣ Insights & Recommendations

* Employees with **low income**, **high overtime**, and **limited growth** are more likely to leave.
* Recommended strategies:

  * Improve work-life balance policies
  * Introduce performance-linked incentives
  * Conduct regular satisfaction surveys
  * Strengthen internal career growth opportunities

---

## 📊 Deliverables

* ✅ **Python Notebook:** Data preprocessing, EDA, and model building.
* ✅ **Power BI Dashboard:** Interactive visualization of attrition insights.
* ✅ **Model Accuracy Report:** Evaluation metrics and confusion matrix.
* ✅ **PDF Report:** Summary including abstract, methodology, and conclusions.

---

## 📈 Results

* Best Model: **Decision Tree Classifier**
* Model Accuracy: ~84%
* Key Influencers: Overtime, Monthly Income, Job Role, and Job Satisfaction.
* Attrition Rate: Derived insights displayed on Power BI dashboard.

---

## 🧠 Key Learnings

* Data analytics provides actionable insights into HR decision-making.
* Predictive models can proactively identify at-risk employees.
* SHAP enhances model transparency and trustworthiness.
* Combining Python and Power BI bridges analytics and visualization effectively.

---

## 📂 Folder Structure

```
HR_Analytics_Attrition/
│
├── data/
│   └── HR-Employee-Attrition.csv
│
├── notebooks/
│   └── HR_Attrition_Analysis.ipynb
│
├── dashboard/
│   └── HR_Attrition_Dashboard.pbix
│
├── reports/
│   └── HR_Attrition_Report.pdf
│
└── README.md
```

---

## 🚀 How to Run

1. Clone this repository or download the files.
2. Install dependencies:

   ```bash
   pip install pandas numpy seaborn matplotlib scikit-learn shap
   ```
3. Run the Jupyter Notebook to perform analysis and build the model.
4. Open `HR_Attrition_Dashboard.pbix` in Power BI to view interactive visuals.

---

## 🏁 Conclusion

This project demonstrates how HR data can be transformed into actionable insights using data science.
By combining **predictive modeling**, **visual analytics**, and **explainable AI**, organizations can proactively manage employee retention, reduce turnover costs, and build a more motivated workforce.
