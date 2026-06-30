# Customer Shopping Behavior Analysis

End-to-end analysis of a retail customer shopping dataset — from data cleaning in Python, through SQL-based business analysis in PostgreSQL, to an interactive Power BI dashboard.

## 📁 Project Structure

```
.
├── notebooks/
│   └── customer_behavior_analysis.ipynb   # Data cleaning, feature engineering, load to PostgreSQL
├── sql/
│   └── customer_behavior_sql_analysis.sql # Business questions answered in SQL
├── dashboard/
│   └── customer_behavior_dashboard.pbix   # Power BI dashboard
├── data/
│   └── customer_shopping_behavior.csv     # Raw dataset
└── README.md
```

## 📊 Dataset

The dataset contains 3,900 customer transaction records with attributes including age, gender, item purchased, category, purchase amount, location, review rating, subscription status, shipping type, discount usage, previous purchases, payment method, and purchase frequency.

## 🧹 Data Cleaning & Preparation (Jupyter Notebook)

Using `pandas`, the notebook:
- Loads the raw CSV
- Standardizes column names to snake_case
- Engineers new features: `age_group` and `purchase_frequency_days`
- Removes the redundant `promo_code_used` column (found to be identical to `discount_applied`)
- Loads the cleaned dataset into a PostgreSQL database (`customer_behavior`) using `SQLAlchemy`, ready for SQL analysis

## 🗄️ SQL Analysis

The SQL script answers 10 business questions, including:

1. Total revenue by gender
2. High-value customers who used discounts
3. Top 5 highest-rated products
4. Standard vs. Express shipping spend comparison
5. Subscriber vs. non-subscriber spending behavior
6. Products with the highest discount usage rate
7. Customer segmentation (New / Returning / Loyal) by purchase history
8. Top 3 best-selling products per category
9. Subscription likelihood among repeat buyers
10. Revenue contribution by age group

## 📈 Power BI Dashboard

An interactive dashboard built on the cleaned dataset, visualizing key metrics such as revenue by gender, customer segments, top products, and spending patterns across shipping types and subscription status.

## 🛠️ Tools & Technologies

- **Python** (pandas, SQLAlchemy, psycopg2) — data cleaning & loading
- **PostgreSQL** — data storage & SQL analysis
- **Power BI** — data visualization & dashboarding

## 🚀 How to Reproduce

1. Clone this repository
2. Set up a PostgreSQL database named `customer_behavior`
3. Open `notebooks/customer_behavior_analysis.ipynb` and run the cells to clean the data and load it into PostgreSQL
   - ⚠️ Set your database credentials as environment variables rather than hardcoding them
4. Run the queries in `sql/customer_behavior_sql_analysis.sql` against the `customer` table
5. Open `dashboard/customer_behavior_dashboard.pbix` in Power BI Desktop to explore the visuals

## 📌 Key Insights

- Female customers generated higher total revenue than male customers  
- Repeat customers showed significantly higher spending patterns  
- Discounts increased purchase frequency but slightly reduced average order value  
- Standard shipping contributed more revenue than express shipping  
- A small set of products contributed a large share of total revenue  

## 📄 License

This project is for educational/portfolio purposes.
