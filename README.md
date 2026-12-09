# 🛍️ Customer Shopping Behavior Analysis

> End-to-end data analytics project using Python, PostgreSQL and Power BI to understand what customers buy, who spends the most, and how discounts and subscriptions affect sales.

---

## 📌 Overview

**Business problem:** Which products, discounts and customer groups drive sales, and where should the business focus its inventory and promotions?

**What I did:** Cleaned and explored the data in Python, answered 10 business questions with SQL in PostgreSQL, and built an interactive Power BI dashboard to present the results.

---

## 📂 Dataset

| Item | Details |
|---|---|
| **Source** | https://www.kaggle.com/datasets/iamsouravbanerjee/customer-shopping-trends-dataset |
| **Size** | [3900 rows × 19 columns] |
| **Table** | `customer` |

**Key columns:** `customer_id`, `gender`, `age_group`, `category`, `item_purchased`, `purchase_amount`, `review_rating`, `discount_applied`, `shipping_type`, `subscription_status`, `previous_purchases`

---

## 🛠️ Tools

| Purpose | Tool |
|---|---|
| Data loading, EDA and cleaning | Python (Pandas, NumPy, Matplotlib) |
| Analysis queries | PostgreSQL |
| Dashboard | Power BI |

---

## 🔄 Steps

1. **Load and explore (Python):** loaded the dataset and ran EDA on distributions, trends and relationships.
2. **Clean the data (Python):** handled missing values and duplicates, fixed data types, and created the `age_group` column.
3. **Analyze with SQL (PostgreSQL):** wrote 10 queries to answer the business questions below.
4. **Build the dashboard (Power BI):** created KPIs, charts and filters for easy exploration.

### SQL business questions

| # | Question | Techniques |
|---|---|---|
| 1 | Total revenue from male vs. female customers | `GROUP BY`, `SUM` |
| 2 | Customers who used a discount but still spent above the average | Subquery |
| 3 | Top 5 products by average review rating | `AVG`, `ORDER BY`, `LIMIT` |
| 4 | Average purchase amount: Standard vs. Express shipping | `AVG`, `IN` |
| 5 | Do subscribers spend more than non-subscribers? | `COUNT`, `AVG`, `SUM` |
| 6 | Top 5 products by share of purchases with a discount | `CASE WHEN` |
| 7 | Customer segments: New, Returning, Loyal | `CASE WHEN`, CTE |
| 8 | Top 3 most purchased products in each category | CTE, `ROW_NUMBER()` window function |
| 9 | Are repeat buyers more likely to subscribe? | Filtering, `GROUP BY` |
| 10 | Revenue contribution of each age group | `GROUP BY`, `SUM` |

Full queries: [`sql/Customer_Behavior_SQL_Queries.sql`](sql/Customer_Behavior_SQL_Queries.sql)

---

## 📈 Dashboard

![Power BI dashboard](images/dashboard.png)

**KPIs:** Number of Customers · Average Purchase Amount · Average Review Rating

**Charts:**
- % of Customers by Subscription Status (donut)
- Revenue by Category and Sales by Category
- Revenue by Age Group and Sales by Age Group

**Filters:** Subscription Status · Gender · Category · Shipping Type

---

## ✅ Results

**Key insights**
- [Which gender brings more revenue, with the numbers from Q1]
- [Top-selling products and categories, from Q8 and the dashboard]
- [Do subscribers spend more? Add average spend for each group, from Q5]
- [Which age group brings the most revenue, from Q10]
- [How discounts affect spending, from Q2 and Q6]
- [How many customers are New, Returning and Loyal, from Q7]

**Recommendations**
- Focus inventory on top-selling products
- Make promotions more targeted instead of using broad discounts
- Retain loyal customers with a rewards program

---

## ▶️ How to Run

1. **Clone the repo**
   ```bash
   git clone https://github.com/[your-username]/[repo-name].git
   cd [repo-name]
   ```
2. **Install Python libraries:** `pip install -r requirements.txt`
3. **Clean the data:** run `notebooks/eda_and_cleaning.ipynb`
4. **Run the SQL:** create a PostgreSQL database, import the cleaned data into a table named `customer`, then run `sql/Customer_Behavior_SQL_Queries.sql`
5. **Open the dashboard:** open `dashboard/Customer_behavior_Dashboard.pbix` in Power BI Desktop and refresh the data source

---

## 📫 Contact

**Nandhini Balasubramaniam**
[LinkedIn](https://www.linkedin.com/in/nandhini-balu1/) · nandhinibalasubramaniam111@gmail.com
