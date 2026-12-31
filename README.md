# 📊 HR Analytics: Employee Attrition & Retention Dashboard

## 📌 Project Overview
Employees are the backbone of any organization, and high employee turnover directly impacts company profits, productivity, and training costs. This project analyzes the **IBM HR Analytics Employee Attrition** dataset (1,470 employee records) using **Microsoft Excel** and **Power Query** to uncover the key drivers behind employee attrition and recommend actionable retention strategies.

---

## 🎯 Business Questions Addressed
1. **Business Unit Analysis:** Which departments and job roles face the highest attrition problem?
2. **Contributing Factors:** What key factors (OverTime, Salary, Age, Job Satisfaction) contribute most to employee turnover?
3. **Retention Strategy:** What actionable measures should the company take to retain experienced employees and reduce replacement costs?

---

## 🛠️ Tools & Data Preparation (Power Query)
* **Data Cleaning:** Removed redundant constant columns (`EmployeeCount`, `Over18`, `StandardHours`) and verified zero duplicate records using `EmployeeNumber`.
* **Data Transformation:** Mapped numerical survey codes (`Education`, `JobSatisfaction`, `WorkLifeBalance`, `PerformanceRating`) into meaningful text labels for better readability.
* **Feature Engineering:** Built custom **Conditional Columns** to group employees into **Age Groups** (`18-25`, `26-35`, `36-45`, `46+`) and **Salary Slabs** (`Low (<5K)`, `Medium (5K-10K)`, `High (>10K)`).
* **Interactive Dashboard:** Created dynamic KPI cards, multi-dimensional Pivot Tables, custom-styled Slicers (`Department`, `Gender`, `Marital Status`), and cross-visual filtering.

---

## 📈 Interactive Dashboard Preview
![HR Analytics Dashboard](dashboard.jpeg)

---

## 🧹 Data Cleaning & Transformation (Power Query)
![Power Query Steps](powerquery.jpeg)

---

## 💡 Key Insights
* **Overall Attrition:** Out of **1,470** employees, **237** left the organization, resulting in an overall attrition rate of **16.12%**.
* **High-Risk Department:** **Sales** faces the highest attrition rate at **20.6%**, followed closely by **Human Resources (19.0%)**.
* **OverTime Impact:** Employees working **OverTime** leave at a **3x higher rate (30.5%)** compared to those who do not work overtime (**10.4%**).
* **Vulnerable Demographics:** Mid-career employees in the **26–35 age group** and employees in the **Low Salary (<$5,000/month)** bracket account for the majority of turnover.

---

## 🚀 Strategic Recommendations
* **Workload & OverTime Management:** Review overtime policies and redistribute workloads in high-turnover departments like Sales to prevent employee burnout.
* **Compensation & Career Growth:** Re-evaluate entry-level salary structures and introduce clear promotion pathways for employees aged 26–35.
* **Targeted Retention Programs:** Implement mentorship, regular feedback, and engagement initiatives specifically for high-risk roles such as *Sales Representatives* and *Laboratory Technicians*.

