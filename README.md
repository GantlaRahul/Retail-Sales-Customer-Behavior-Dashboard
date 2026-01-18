# Retail-Sales-Customer-Behavior-Dashboard
End-to-end retail customer behavior analysis using Python, SQL, and Power BI. Analyzes 3,900 purchase records to uncover spending patterns, customer segmentation, product performance, and subscription insights, presented through an interactive dashboard to support data-driven decisions.
---

## 📊 Customer Shopping Behavior Analysis

### 🔍 Project Overview

This project analyzes **customer shopping behavior** using transactional retail data to uncover insights into **spending patterns, customer segments, product preferences, and subscription behavior**.
The objective is to support **data-driven business decisions** through Python analysis, SQL querying, and an interactive Power BI dashboard.

---

### 📁 Dataset Summary

* **Records:** 3,900 customer purchases
* **Features:** 18 columns
* **Key Data Points:**

  * Customer demographics: Age, Gender, Location, Subscription Status
  * Purchase details: Item Purchased, Category, Purchase Amount, Season, Size, Color
  * Shopping behavior: Discounts, Purchase Frequency, Previous Purchases, Review Ratings, Shipping Type
* **Missing Values:** 37 records in the `review_rating` column

---

### 🧹 Data Cleaning & Exploratory Data Analysis (Python)

Python (Pandas, NumPy) was used for data preparation and exploration:

* Loaded and explored data using `.info()` and `.describe()`
* Handled missing review ratings using **median imputation by product category**
* Standardized column names to **snake_case**
* Feature engineering:

  * Created `age_group` bins
  * Derived purchase frequency features
* Removed redundant columns (`promo_code_used`)
* Loaded the cleaned dataset into **PostgreSQL** for SQL-based analysis

---

### 🗄️ Data Analysis Using SQL (PostgreSQL)

Business-focused SQL queries were written to answer key questions such as:

1. Revenue contribution by gender
2. High-spending customers who still used discounts
3. Top 5 products by average review rating
4. Impact of shipping type on purchase amount
5. Subscriber vs non-subscriber spending behavior
6. Products most dependent on discounts
7. Customer segmentation (New, Returning, Loyal)
8. Top products within each category
9. Relationship between repeat purchases and subscriptions
10. Revenue distribution by age group

---

### 📊 Interactive Dashboard (Power BI)

An interactive **Customer Behaviour Dashboard** was built to visualize insights:

**Key KPIs**

* Average Purchase Amount
* Average Review Rating
* Number of Customers

**Visuals Include**

* Revenue & Sales by Category
* Customer Distribution by Subscription Status
* Revenue & Sales by Age Group
* Customer Segmentation Insights
* Interactive filters for gender, category, and shipping type

---

### 💡 Business Insights & Recommendations

* Encourage **subscription adoption** through exclusive benefits
* Implement **customer loyalty programs** for repeat buyers
* Optimize **discount strategies** to protect profit margins
* Promote **top-rated and best-selling products**
* Focus marketing on **high-revenue age groups** and express-shipping customers

---

### 🛠️ Tools & Technologies Used

* **Python:** Pandas, NumPy
* **SQL:** PostgreSQL
* **BI Tool:** Power BI
* **Version Control:** Git & GitHub

---

### 📌 Project Structure

```
├── data/
├── python_analysis/
├── sql_queries/
├── powerbi_dashboard/
├── Customer Shopping Behavior Analysis.pdf
└── README.md
```

---

### 🚀 Outcome

This project demonstrates an **end-to-end data analytics workflow**, combining data engineering, business analysis, and visualization to convert raw data into actionable insights.



