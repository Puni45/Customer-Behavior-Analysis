# Customer Shopping Behavior Analysis

An end-to-end data analytics project focused on understanding customer shopping patterns, purchase behavior, and customer segmentation using **Python, PostgreSQL, SQL, and Power BI**.

---

## 📌 Project Objective

The goal of this project is to analyze customer shopping behavior and generate actionable business insights that help businesses:

- Improve customer engagement
- Optimize marketing strategies
- Understand spending patterns
- Increase customer retention
- Enhance product positioning

---

## 🛠️ Tech Stack

- Python
- PostgreSQL
- SQL
- Power BI
- Jupyter Notebook

### Python Libraries Used
- pandas
- numpy
- sqlalchemy
- psycopg2

---

## 📂 Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── Customer_Behavior_code.ipynb
├── Customer_Behavior_Postgress.sql
├── customer_behavior_dashboard.pbix
├── Customer Shopping Behavior Analysis.pdf
├── Customer_Shopping_Behavior_Analysis.pptx
├── README.md
└── dataset/
    └── customer_shopping_behavior.csv
```

---

## 📊 Dataset Information

- Total Records: 3,900
- Total Columns: 18

### Features Include:
- Customer demographics
- Product categories
- Purchase amount
- Discounts
- Subscription status
- Shipping type
- Review ratings
- Seasonal trends

---

## ⚙️ Data Preprocessing

The dataset was cleaned and transformed using Python.

### Tasks Performed
- Data loading using pandas
- Handling missing values
- Feature engineering
- Column standardization
- Customer age grouping
- PostgreSQL integration

### Features Created
- `age_group`
- `purchase_frequency_days`

---

# 🐍 Python Workflow

## Import Libraries

```python
import pandas as pd
import numpy as np
from sqlalchemy import create_engine
```

## Load Dataset

```python
df = pd.read_csv(r"C:\Users\puniy\Downloads\customer_shopping_behavior.csv")
```

## Check Dataset

```python
print(df.head())
print(df.info())
print(df.describe())
```

## Handle Missing Values

```python
df['Review Rating'] = df.groupby('Category')['Review Rating'] \
.transform(lambda x: x.fillna(x.median()))
```

## Convert Column Names to Snake Case

```python
df.columns = df.columns.str.lower().str.replace(" ", "_")
```

## Create Age Groups

```python
bins = [18, 30, 45, 60, 100]
labels = ['Young Adult', 'Adult', 'Middle-aged', 'Senior']

df['age_group'] = pd.cut(df['age'], bins=bins, labels=labels)
```

## PostgreSQL Connection

```python
username = "postgres"
password = "your_password"
host = "localhost"
port = "5432"
database = "customer_behavior"

engine = create_engine(
    f"postgresql+psycopg2://{username}:{password}@{host}:{port}/{database}"
)
```

## Upload Data to PostgreSQL

```python
df.to_sql("customer", engine, if_exists="replace", index=False)

print("Data uploaded successfully!")
```

---

# 🗄️ SQL Business Analysis

## Revenue by Gender

```sql
SELECT gender,
SUM(purchase_amount_usd) AS revenue
FROM customer
GROUP BY gender;
```

## High-Spending Discount Users

```sql
SELECT customer_id, purchase_amount_usd
FROM customer
WHERE discount_applied = 'Yes'
AND purchase_amount_usd >
(
    SELECT AVG(purchase_amount_usd)
    FROM customer
);
```

## Top Rated Products

```sql
SELECT item_purchased,
ROUND(AVG(review_rating),2) AS average_rating
FROM customer
GROUP BY item_purchased
ORDER BY average_rating DESC
LIMIT 5;
```

## Shipping Type Comparison

```sql
SELECT shipping_type,
ROUND(AVG(purchase_amount_usd),2) AS avg_purchase
FROM customer
GROUP BY shipping_type;
```

## Subscribers vs Non-Subscribers

```sql
SELECT subscription_status,
COUNT(*) AS total_customers,
ROUND(AVG(purchase_amount_usd),2) AS avg_spend,
SUM(purchase_amount_usd) AS total_revenue
FROM customer
GROUP BY subscription_status;
```

## Customer Segmentation

```sql
SELECT
CASE
    WHEN previous_purchases = 0 THEN 'New'
    WHEN previous_purchases BETWEEN 1 AND 10 THEN 'Returning'
    ELSE 'Loyal'
END AS customer_segment,
COUNT(*) AS number_of_customers
FROM customer
GROUP BY customer_segment;
```

## Revenue by Age Group

```sql
SELECT age_group,
SUM(purchase_amount_usd) AS total_revenue
FROM customer
GROUP BY age_group
ORDER BY total_revenue DESC;
```

---

# 📈 Power BI Dashboard

The interactive dashboard includes:

- Revenue analysis
- Customer segmentation
- Subscription trends
- Product category sales
- Age-group performance
- Average purchase behavior

### Dashboard KPIs
- Total Customers
- Average Purchase Amount
- Average Review Rating
- Revenue by Category
- Sales by Age Group
- Subscription Analysis

---

# 💡 Key Business Insights

- Express shipping users spend more on average
- Loyal customers form the largest customer segment
- Subscribers contribute significant revenue
- Certain products heavily depend on discounts
- Young adults generate the highest revenue

---

# ✅ Business Recommendations

- Promote subscription benefits
- Improve loyalty programs
- Optimize discount strategies
- Target high-revenue customer groups
- Highlight top-rated products
- Focus on repeat customer retention

---

# 🚀 How to Run the Project

## 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/Customer-Shopping-Behavior-Analysis.git
```

## 2️⃣ Install Dependencies

```bash
pip install pandas numpy sqlalchemy psycopg2-binary
```

## 3️⃣ Create PostgreSQL Database

```sql
CREATE DATABASE customer_behavior;
```

## 4️⃣ Run Jupyter Notebook

```bash
jupyter notebook
```

---

# 📌 Future Improvements

- Customer churn prediction
- Recommendation systems
- Sales forecasting
- Machine learning models
- Real-time dashboards

---

# 👨‍💻 Author

## Puneeth Kumar

- GitHub: https://github.com/your-username
- LinkedIn: https://linkedin.com/in/your-profile

---

# ⭐ Conclusion

This project demonstrates a complete end-to-end data analytics workflow using:

- Python for preprocessing
- PostgreSQL for database management
- SQL for business analysis
- Power BI for visualization

The insights generated help businesses make smarter, data-driven decisions and improve customer engagement, retention, and revenue performance.
