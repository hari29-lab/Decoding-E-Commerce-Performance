# Decoding E-Commerce Performance

## Project Overview
This project analyzes Brazilian e-commerce marketplace data to understand business performance across orders, customers, products, sellers, payments, deliveries, and customer satisfaction.

The objective is to transform raw e-commerce data into meaningful business insights using Python, SQL, data cleaning, feature engineering, and exploratory data analysis.

## Project Objectives
- Analyze overall sales and order performance.
- Understand customer purchasing behavior.
- Identify top-performing product categories.
- Analyze seller and payment performance.
- Evaluate delivery performance.
- Understand customer satisfaction through review scores.
- Identify relationships between product prices and freight charges.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQL
- SQLite
- Google Colab
- DB Browser for SQLite
- Jupyter Notebook

## Datasets
The project uses the following datasets:

- Customers
- Orders
- Order Items
- Products
- Sellers
- Payments
- Reviews
- Geolocation
- Category Translation

**Note:** The cleaned geolocation dataset is not included in this repository because its file size exceeds GitHub's browser upload limit. The other eight cleaned CSV datasets are included.

## Data Cleaning and Preprocessing
- Checked missing values and duplicate records.
- Removed duplicate geolocation records.
- Handled missing review titles and messages.
- Investigated missing order timestamps.
- Handled missing product categories.
- Standardized column names.
- Validated primary and foreign key relationships.
- Checked invalid and inconsistent values.

## Feature Engineering
Created additional features to support business analysis:

- Total order value
- Delivery duration and delivery delay
- Customer order count
- Customer total spending
- Average order value
- Seller revenue
- Seller order count
- Repeat customer indicator

## Exploratory Data Analysis and Key Findings

### Business Performance
- Total product revenue: R$13,591,643.70
- Total freight value: R$2,251,909.54
- Total product revenue including freight: R$15,843,553.24
- Total orders: 99,441
- Average order value: R$160.58

### Payment Analysis
Credit card was the most commonly used payment method, accounting for approximately 73.92% of payment records.

### Delivery Analysis
The average delivery duration for delivered orders was approximately 12.56 days.

### Customer Analysis
The analysis identified 2,997 repeat customers and 93,099 one-time customers in the engineered customer dataset.

### Product Category Analysis
Health and Beauty was the highest-revenue product category, followed by Watches and Gifts.

### Correlation Analysis
The Pearson correlation between product price and freight value was approximately 0.4142, indicating a moderate positive relationship.

### Customer Satisfaction
The average customer review score was approximately 4.09 out of 5.

## Project Structure

- `Notebooks/` – Python notebooks for data cleaning, SQL-related feature engineering, and exploratory analysis.
- `Notebooks/SQL/` – SQL-related project folder.
- `Notebooks/Data/` – Supporting data folder.
- CSV files – Cleaned datasets.
- Excel file – Final data dictionary.
- PowerPoint file – Project presentation.

## Conclusion
This project demonstrates how data analytics techniques can be used to understand e-commerce marketplace performance. The analysis provides insights into sales, customer behavior, product categories, payment preferences, delivery performance, and customer satisfaction.

The findings can help businesses identify performance trends and make more informed decisions.

## Author
**GitHub:** [hari29-lab](https://github.com/hari29-lab)

## Repository
[Decoding E-Commerce Performance](https://github.com/hari29-lab/Decoding-E-Commerce-Performance)
